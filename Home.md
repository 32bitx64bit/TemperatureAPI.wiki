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

Purpose:
- Allows developers to add blocks to dynamically change the environments temperature.
- Uses raycasts (Updated every 80 ticks, otherwise uses cache) to detect if block are in way and blocks temperature from going through walls.

Methods:

- void register(Block block, double deltaC, int range)
- void register(BlockThermalAPI.Provider provider)
- double temperatureOffsetC(World world, BlockPos atPos)

Nested types:

- class BlockThermalAPI.ThermalSource
- interface BlockThermalAPI.Provider

Examples:

Static provider (Constant heat source)
```java src/main/java/com/example/yourmod/UseBlockThermalAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.BlockThermalAPI;
import net.fabricmc.api.ModInitializer;
import net.minecraft.block.Blocks;

public class RegisterCampfireHeat implements ModInitializer {
    @Override
    public void onInitialize() {
        // Warm 6°C within 6 blocks as an example
        BlockThermalAPI.register(Blocks.CAMPFIRE, 6.0, 6);
        // If you use SOUL_CAMPFIRE, maybe weaker:
        BlockThermalAPI.register(Blocks.SOUL_CAMPFIRE, 3.0, 5);
    }
}
```
Dynamic Provider (I.e when lit)
```java src/main/java/com/example/yourmod/UseBlockThermalAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.BlockThermalAPI;
import net.fabricmc.api.ModInitializer;
import net.minecraft.block.Blocks;
import net.minecraft.state.property.Properties;

public class RegisterCampfireHeatDynamic implements ModInitializer {
    @Override
    public void onInitialize() {
        BlockThermalAPI.register((world, pos, state) -> {
            if (!state.isOf(Blocks.CAMPFIRE)) return null;
            if (!state.contains(Properties.LIT) || !state.get(Properties.LIT)) return null;
            return new BlockThermalAPI.ThermalSource(6.0, 6);
        }, 6); // important: hint the max range so the scanner searches far enough
    }
}
```
Using "FLOOD_FILL" over "LINE_OF_SIGHT" (Line of sight is default if nothing is selected) 
```java src/main/java/com/example/yourmod/UseBlockThermalAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.BlockThermalAPI;
import net.fabricmc.api.ModInitializer;

public class RegisterHeaterWithFlow implements ModInitializer {
    @Override
    public void onInitialize() {
        // Example: a strong heater that flows through doors/vents
        BlockThermalAPI.register((world, pos, state) -> {
            if (!state.isOf(MyBlocks.HEATER)) return null;
            boolean on = state.getOrEmpty(MyBlockStateProperties.POWERED).orElse(false);
            if (!on) return null;
            return new BlockThermalAPI.ThermalSource(+8.0, 10, BlockThermalAPI.OcclusionMode.FLOOD_FILL);
        }, 10);
    }
}
```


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