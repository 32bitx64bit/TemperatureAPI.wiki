# Temperature API (Fabric 1.20.1) — Core APIs

A lightweight library to read ambient temperature and humidity, with optional seasonal and day/night adjustments, plus a simple way to supply per-biome overrides via JSON.

- Loader: Fabric
- Minecraft: 1.20.1
- Java: 17+

Contents:
- TemperatureAPI
- HumidityAPI
- BiomeAPI (with biomes.json format and where to put it)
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

Where the data comes from (merge order):
1) Classpath resource(s): temperatureapi/biomes.json in any loaded mod jar (use this to ship defaults with your mod).
2) External config: config/temperatureapi/biomes.json (auto-created by the API if missing). This overrides classpath entries.

Important: You do NOT need any Java code to register your biomes.json. Just place it in the correct resource path.

File path in your mod:
- src/main/resources/temperatureapi/biomes.json

Schema:
- "biome" must be "biome.namespace.path" (note the leading biome. prefix).
- "temperature" is in Celsius (double).
- "humidity" is 0..100 (int).

Example file:
```json src/main/resources/temperatureapi/biomes.json
[
  { "biome": "biome.minecraft.plains",        "temperature": 22.0, "humidity": 40 },
  { "biome": "biome.minecraft.desert",        "temperature": 38.0, "humidity": 5  },

  { "biome": "biome.yourmodid.crystal_caves", "temperature": 4.0,  "humidity": 80 }
]
```

Reading custom entries manually (optional)
- You rarely need to do this, because TemperatureAPI and HumidityAPI already use BiomeAPI under the hood. But here’s how if you need to inspect values:

```java src/main/java/com/example/yourmod/UseBiomeAPI.java
package com.example.yourmod;

import gavinx.temperatureapi.api.biome.BiomeAPI;
import net.minecraft.registry.entry.RegistryEntry;
import net.minecraft.world.biome.Biome;
import net.minecraft.world.World;
import net.minecraft.util.math.BlockPos;

import java.util.Optional;

public final class UseBiomeAPI {
    public static String describe(World world, BlockPos pos) {
        RegistryEntry<Biome> entry = world.getBiome(pos);
        String key = BiomeAPI.keyFor(entry); // e.g., "biome.minecraft.plains"
        if (key == null) return "No biome key";

        Optional<BiomeAPI.CustomBiome> custom = BiomeAPI.get(key);
        return custom.map(cb ->
                "Custom: " + key + " temp=" + cb.temperature + "C humidity=" + cb.humidity + "%"
        ).orElse("No custom entry for " + key);
    }
}
```

Relevant methods (for reference):
- Optional<BiomeAPI.CustomBiome> get(String key)
- String keyFor(RegistryEntry<Biome> biomeEntry)
- Path getConfigPath()
- void setConfigPath(Path path)
- void load()  // Already called by the API at mod init


## Notes

- Units: TemperatureAPI supports Celsius and Fahrenheit; use the Unit enum, boolean flag, or unit string ("C"/"F").
- Seasonal integration: If Serene Seasons is present, TemperatureAPI includes a seasonal offset. If not present, the offset is 0.
- Day/night integration: TemperatureAPI includes a smooth diurnal offset (quantized per in-game minute) and keeps client displays synced.


## Troubleshooting

- “My biomes.json isn’t being used”:
  - Confirm the resource path is exactly src/main/resources/temperatureapi/biomes.json.
  - Ensure the biome keys start with biome. and match your registry ids (e.g., biome.yourmodid.some_biome).

- “Seasonal offset is always 0”:
  - That’s expected unless Serene Seasons is installed and detected.