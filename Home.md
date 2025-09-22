# Temperature API (Fabric 1.20.1) — Core APIs
A lightweight library to handle temperature related needs.

- Loader: Fabric
- Minecraft: 1.20.1
- Java: 17+

Contents:
- TemperatureAPI (Stable)
- HumidityAPI (stable)
- BiomeAPI (with biomes.json format and where to put it) (Stable)
- BodyTemperatureAPI (passive body temp change, with wetness and resistances) (Stable)
- SoakedAPI (10s wetness when in water or in the rain) (Stable)
- TemperatureResistanceAPI (simple heat/cold comfort expansion) (Unstable)
- BlockThermalAPI (Dynamic heating / cooling via a block) (experimental) 
- Notes and troubleshooting

## TemperatureAPI
What it gives you:
- A formatted string like “20.0°C” or “68.0°F”.
- Values include:
  - Custom biome overrides provided via BiomeAPI (if any)
  - Seasonal offset (if Serene Seasons is installed)
  - Diurnal (day/night) offset

Methods:
- String getTemperature(World world, BlockPos pos, TemperatureAPI.Unit unit)
- String getTemperature(World world, BlockPos pos, boolean fahrenheit)
- String getTemperature(World world, BlockPos pos, String unit)
- String getTemperature(PlayerEntity player, TemperatureAPI.Unit unit)
- String getTemperature(PlayerEntity player, boolean fahrenheit)
- String getTemperature(PlayerEntity player, String unit)

Unit enum:
- TemperatureAPI.Unit { CELSIUS, FAHRENHEIT }

Example: show a simple HUD line or chat line
```java src/main/java/com/example/yourmod/UseTemperatureAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.TemperatureAPI;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.util.math.BlockPos;
import net.minecraft.world.World;

public final class UseTemperatureAPI {
    public static String hudLine(PlayerEntity player) {
        return "Temp: " + TemperatureAPI.getTemperature(player, TemperatureAPI.Unit.CELSIUS);
    }
    public static String at(World world, BlockPos pos) {
        return TemperatureAPI.getTemperature(world, pos, "F"); // "F"/"FAHRENHEIT" or "C"/"CELSIUS"
    }
}
```

## HumidityAPI
What it gives you:
- A formatted string like “40%”, or
- A numeric int 0..100

Methods:
- String getHumidity(World world, BlockPos pos)
- String getHumidity(PlayerEntity player)
- int getHumidityValue(World world, BlockPos pos)
- int getHumidityValue(PlayerEntity player)

Example:
```java src/main/java/com/example/yourmod/UseHumidityAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.HumidityAPI;
import net.minecraft.entity.player.PlayerEntity;

public final class UseHumidityAPI {
    public static String hudLine(PlayerEntity player) {
        return "Humidity: " + HumidityAPI.getHumidity(player); // e.g., "55%"
    }
    public static int numericHumidity(PlayerEntity player) {
        return HumidityAPI.getHumidityValue(player); // 0..100
    }
}
```

## BiomeAPI
Purpose:
- Provide (or read) custom per-biome temperature (Celsius) and humidity (0..100).
- API automatically loads your contributions from a JSON resource file and merges them with user config.

Important: You do NOT need any Java code to register your biomes.json. Just place it in the correct resource path.
You can check if it was successfully loaded in logs, and can check if the properties took correctly via /temperatureapi biome 

File path in your mod:
- src/main/resources/assets/[MODNAME]/temperatureapi/biomes.json

Schema:
- "biome" must be "biome.namespace.path" (note the leading biome. prefix).
- "temperature" is in Celsius (double).
- "humidity" is 0..100 (int).

Example file:
```json src/main/resources/temperatureapi/biomes.json
[
  { "biome": "biome.minecraft.plains",        "temperature": 22.0, "humidity": 40 },
  { "biome": "biome.minecraft.desert",        "temperature": 38.0, "humidity": 5  },
  { "biome": "biome.yourmod.crystal_caves", "temperature": 4.0,  "humidity": 80 }
]
```


## BodyTemperatureAPI
Purpose:
- Compute passive body temperature rate-of-change (°C/s) from ambient temperature, humidity, player resistances, and soaked status.
- Provide simple integration helpers to advance a stored body temperature.

Comfort model (defaults):
- Comfort band: 13.0°C .. 30.0°C
- Below comfort: cools down; the colder it is, the faster it cools.
- Above comfort: heats up; the hotter it is, the faster it heats (extra boost if humidity > 50%).
- Within comfort: relax gently toward normal (36.6°C).

Wetness (Soaked) integration:
- When soaked:
  - In cold ambient (below comfort), cooling accelerates (1.8x).
  - In hot ambient (above comfort), heating is reduced (0.6x).
- Soaked is automatically considered in PlayerEntity overloads.

Methods (selection):
- double computeRateCPerSecond(World world, BlockPos pos)
- double computeRateCPerSecond(PlayerEntity player)
- double computeRateCPerSecond(PlayerEntity player, double currentBodyTempC)
- double computeRateCPerSecond(double ambientC, int humidityPercent)
- double advanceBodyTemp(World world, BlockPos pos, double currentBodyTempC, double dtSeconds)
- double advanceBodyTemp(PlayerEntity player, double currentBodyTempC, double dtSeconds)

Example: compute passive rate and advance a custom temp value
```java src/main/java/com/example/yourmod/UseBodyTemperatureAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.BodyTemperatureAPI;
import net.minecraft.entity.player.PlayerEntity;

public final class UseBodyTemperatureAPI {
    // For mods that track their own body temp (if not using the builtin state)
    public static double integrate(PlayerEntity player, double currentC) {
        double dt = 1.0 / 20.0; // per tick
        return BodyTemperatureAPI.advanceBodyTemp(player, currentC, dt);
    }
}
```

Tip:
- The API includes a simple internal store (BodyTemperatureState) and keeps it up to date server-side. If you have your own character system, you can ignore that and just call the API methods.

## SoakedAPI
What it gives you:
- A simple per-player “soaked” timer (in seconds), refreshed when:
  - A) The player is touching or submerged in water.
  - B) The player is under open sky while it’s precipitating (rain or snow).
- Default duration: 10 seconds (refreshed to at least this value on trigger).
- BodyTemperatureAPI uses soaked to adjust passive body temperature (freeze faster in cold, cool down faster in heat).

Server-authoritative:
- On the logical client, isSoaked returns false and getters return 0. Use server context to query or modify.

Methods:
- boolean isSoaked(PlayerEntity player)           // server only (client returns false)
- double getSoakedSeconds(PlayerEntity player)    // server only (client returns 0)
- void setSoakedSeconds(PlayerEntity player, double seconds) // clamp >= 0
- void addSoakedSeconds(PlayerEntity player, double addSeconds)

Examples:
- HUD snippet (server-only context)
```java src/main/java/com/example/yourmod/UseSoakedAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.SoakedAPI;
import net.minecraft.server.network.ServerPlayerEntity;

public final class UseSoakedAPI {
    public static String status(ServerPlayerEntity player) {
        return SoakedAPI.isSoaked(player)
            ? "Soaked (" + String.format("%.1f", SoakedAPI.getSoakedSeconds(player)) + "s)"
            : "Dry";
    }
}
```

- Extend soaked duration from your own event (e.g., a splash mechanic)
```java src/main/java/com/example/yourmod/AddWetness.java
package com.example.yourmod;

import gavinx.temperatureapi.api.SoakedAPI;
import net.minecraft.server.network.ServerPlayerEntity;

public final class AddWetness {
    public static void onSplash(ServerPlayerEntity player) {
        // Add 3 extra seconds on top of whatever is left
        SoakedAPI.addSoakedSeconds(player, 3.0);
    }
}
```

## TemperatureResistanceAPI
Purpose:
- Compute a player’s heat/cold comfort expansion (in °C) from equipment plus optional providers.
- Expands comfort band:
  - heatC increases COMFORT MAX
  - coldC lowers COMFORT MIN (more cold-tolerant)

Built-in item NBT tags (optional):
- "tempapi_heat_tier": 1..5 (positive tiers)
- "tempapi_cold_tier": -1..-5 (negative tiers)
- Tier → °C: 1 → 2°C, 2 → 4°C, 3 → 8°C, 4 → 12°C, 5 → 16°C

Methods:
- TemperatureResistanceAPI.Resistance computeTotal(PlayerEntity player)
  - fields: double heatC, double coldC
- void registerProvider(ResistanceProvider provider)
  - provider: Resistance get(PlayerEntity player)
- double tierToDegrees(int tier)

Example: show resistance summary
```java src/main/java/com/example/yourmod/UseResistanceAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.TemperatureResistanceAPI;
import net.minecraft.entity.player.PlayerEntity;

public final class UseResistanceAPI {
    public static String describe(PlayerEntity player) {
        TemperatureResistanceAPI.Resistance r = TemperatureResistanceAPI.computeTotal(player);
        return "Resist: +" + r.heatC + "°C heat, +" + r.coldC + "°C cold";
    }
}
```

## BlockThermalAPI 

Overview
- Purpose: Let mods declare blocks that warm or cool nearby positions.
- Units:
  - deltaC: degrees Celsius (+ warms, - cools)
  - range: full-strength radius in blocks
  - dropoff: optional per-source attenuation beyond range (cosine curve), capped at 15 blocks
- Occlusion:
  - FLOOD_FILL (default): flows through passable spaces; shortest-path steps used for distance
  - LINE_OF_SIGHT: straight raycast; Euclidean distance used
- Defaults for new ThermalSource:
  - Occlusion: FLOOD_FILL
  - Dropoff: enabled
  - Dropoff length: 7 blocks (clamped to 15)
  - Curve: cosine

How attenuation works
- Full strength within range
- Beyond range, if dropoffBlocks > 0:
  - t = distanceOverDropoff / dropoffBlocks, clamped to [0..1]
  - weight = cos(t * PI/2)
  - contribution = deltaC * weight
- FLOOD_FILL uses shortest passable path steps; LOS uses Euclidean distance

Registering constant sources

Default behavior (FLOOD_FILL + cosine dropoff(7))
```java ExampleDefaults.java
import gavinx.temperatureapi.api.BlockThermalAPI;

public class ExampleDefaults {
    public static void register() {
        // Heater: +5°C full strength up to 5, cosine dropoff over 7, FLOOD_FILL occlusion
        BlockThermalAPI.register(MyBlocks.HEATER, +5.0, 5);

        // Air Conditioner: -6°C full strength up to 4, cosine dropoff over 7, FLOOD_FILL occlusion
        BlockThermalAPI.register(MyBlocks.AC, -6.0, 4);
    }
}
```

Static source (no dropoff)
```java ExampleStatic.java
import gavinx.temperatureapi.api.BlockThermalAPI;

public class ExampleStatic {
    public static void register() {
        // Static within range: dropoffBlocks = 0
        BlockThermalAPI.register(MyBlocks.STATIC_HEATER, +3.0, 6,
                BlockThermalAPI.OcclusionMode.FLOOD_FILL, 0);
    }
}
```

Custom dropoff length and occlusion
```java ExampleCustomDropoff.java
import gavinx.temperatureapi.api.BlockThermalAPI;

public class ExampleCustomDropoff {
    public static void register() {
        // Lamp: +2.5°C up to 6; LOS occlusion; cosine dropoff over 12 (clamped to 12 if <= 15)
        BlockThermalAPI.register(MyBlocks.LAMP, +2.5, 6,
                BlockThermalAPI.OcclusionMode.LINE_OF_SIGHT, 12);
    }
}
```

Dynamic providers (compute per block state)
- Use a provider when your source depends on BlockState, power, fluids, etc.
- Important: maxRangeHint should include your possible (range + dropoff) so the scanner searches far enough.

```java ExampleProvider.java
import gavinx.temperatureapi.api.BlockThermalAPI;
import net.minecraft.block.BlockState;
import net.minecraft.state.property.Properties;
import net.minecraft.util.math.BlockPos;
import net.minecraft.world.World;

public class ExampleProvider {
    public static void register() {
        // Provide a generous hint that includes range + max dropoff
        BlockThermalAPI.register((World world, BlockPos pos, BlockState state) -> {
            if (state.isOf(MyBlocks.SMART_HEATER)) {
                boolean powered = state.get(Properties.POWERED);
                double deltaC = powered ? 7.0 : 3.0;
                int range = powered ? 6 : 3;
                int dropoff = powered ? 10 : 5; // clamped to 15
                return new BlockThermalAPI.ThermalSource(
                        deltaC, range,
                        BlockThermalAPI.OcclusionMode.FLOOD_FILL,
                        dropoff, BlockThermalAPI.FalloffCurve.COSINE
                );
            }
            return null;
        }, 16 /* maxRangeHint: include range + potential dropoff */);
    }
}
```

Minimal static helper
```java ExampleStaticHelper.java
import gavinx.temperatureapi.api.BlockThermalAPI;

public class ExampleStaticHelper {
    public static void register() {
        // Convenience: static source (no dropoff), FLOOD_FILL occlusion
        var ts = BlockThermalAPI.ThermalSource.staticSource(+4.0, 5);
        BlockThermalAPI.register(MyBlocks.RADIATOR, ts.deltaC, ts.range, ts.occlusion, ts.dropoffBlocks);
    }
}
```

Reading temperatures (includes blocks + seasons + diurnal)
```java ExampleRead.java
import gavinx.temperatureapi.api.TemperatureAPI;
import net.minecraft.util.math.BlockPos;
import net.minecraft.world.World;

public class ExampleRead {
    public static String at(World world, BlockPos pos) {
        return TemperatureAPI.getTemperature(world, pos, TemperatureAPI.Unit.CELSIUS); // "20.0°C"
    }
    public static double atC(World world, BlockPos pos) {
        return TemperatureAPI.getTemperatureCelsius(world, pos);
    }
    public static String forPlayer(net.minecraft.entity.player.PlayerEntity player) {
        return TemperatureAPI.getTemperature(player, "F"); // "68.0°F"
    }
}
```

Best practices
- Choose occlusion to match the source:
  - FLOOD_FILL for things that “flow” through openings (default)
  - LINE_OF_SIGHT for direct radiant sources
- Pick dropoff per source:
  - 0 for static; otherwise 1–15 for cosine falloff distance
- Negative deltaC works the same as positive (cooling vs heating)
- Dynamic providers: set maxRangeHint to the max of (range + dropoff) you’ll ever return
- Performance:
  - Results cached per (world, pos) for about 80 ticks
  - Flood-fill shortest paths cached per source/budget for about 80 ticks

API reference (essentials)
- Register constant source:
  - register(Block block, double deltaC, int range)
  - register(Block block, double deltaC, int range, OcclusionMode occlusion)
  - register(Block block, double deltaC, int range, OcclusionMode occlusion, int dropoffBlocks)
- Dynamic provider:
  - register(BlockThermalAPI.Provider provider, int maxRangeHint)
  - Provider returns new ThermalSource(deltaC, range, occlusion, dropoffBlocks, FalloffCurve.COSINE)
- Occlusion modes: LINE_OF_SIGHT, FLOOD_FILL
- Falloff curve: COSINE (current)

Notes
- dropoffBlocks is clamped to 15; larger values are treated as 15
- influence radius = range + dropoffBlocks; used for searching and occlusion budgets
- Deprecated registerDropoff(...) overloads are no-ops for falloff; use the new per-source parameters instead

## Notes
- Units: TemperatureAPI supports Celsius and Fahrenheit; use the Unit enum, boolean flag, or unit string ("C"/"F").
- Seasonal integration: If Serene Seasons is present, TemperatureAPI includes a seasonal offset. If not present, the offset is 0.
- Day/night integration: TemperatureAPI includes a smooth diurnal offset (quantized per in-game minute) and keeps client displays synced.
- Body temp + soaked: Player-based BodyTemperatureAPI calls automatically account for resistances and soaked status on the server.

## Troubleshooting
- “My biomes.json isn’t being used”:
  - Confirm the resource path is exactly src/main/resources/temperatureapi/biomes.json.
  - Ensure the biome keys start with biome. and match your registry ids (e.g., biome.yourmodid.some_biome).
- “Seasonal offset is always 0”:
  - That’s expected unless Serene Seasons is installed and detected.
- “Soaked is always false on client”:
  - SoakedAPI is server-authoritative. Query or modify from server-side context; client-side returns false/0 by design.
- “Standing under glass while raining doesn’t soak me”:
  - Correct. The system checks for open sky (world.isSkyVisible above the player) to avoid indoor false positives.