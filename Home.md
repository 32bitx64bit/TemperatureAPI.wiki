TemperatureAPI

What it returns: A formatted string like "20.0°C" or "68.0°F"
Adjustments: Includes custom biome values (if present) and built-in environmental adjustments under the hood
Methods:
String getTemperature(World world, BlockPos pos, TemperatureAPI.Unit unit)
String getTemperature(World world, BlockPos pos, boolean fahrenheit)
String getTemperature(World world, BlockPos pos, String unit)
String getTemperature(PlayerEntity player, TemperatureAPI.Unit unit)
String getTemperature(PlayerEntity player, boolean fahrenheit)
String getTemperature(PlayerEntity player, String unit)
Unit enum: TemperatureAPI.Unit { CELSIUS, FAHRENHEIT }
Example usage:

UseTemperatureAPI.java

Create file

`package com.example.yourmod;`

`import gavinx.temperatureapi.api.TemperatureAPI;`
`import net.minecraft.entity.player.PlayerEntity;`
`import net.minecraft.util.math.BlockPos;`
`import net.minecraft.world.World;`

`public final class UseTemperatureAPI {`
    `public static String hudLine(PlayerEntity player) {`
        `return "Temp: " + TemperatureAPI.getTemperature(player, TemperatureAPI.Unit.CELSIUS);`
    `}`

    `public static String at(World world, BlockPos pos) {`
        `return TemperatureAPI.getTemperature(world, pos, "F"); // "F", "FAHRENHEIT", "C", "CELSIUS"`
    `}`
`}`


HumidityAPI

What it returns: Either:
String like "40%"
Or numeric int 0..100
Methods:
String getHumidity(World world, BlockPos pos)
String getHumidity(PlayerEntity player)
int getHumidityValue(World world, BlockPos pos)
int getHumidityValue(PlayerEntity player)
Example usage:

UseHumidityAPI.java

Create file

`package com.example.yourmod;`

`import gavinx.temperatureapi.api.HumidityAPI;`
`import net.minecraft.entity.player.PlayerEntity;`

`public final class UseHumidityAPI {`
    `public static String hudLine(PlayerEntity player) {`
        `String humidity = HumidityAPI.getHumidity(player); // e.g., "55%"`
        `return "Humidity: " + humidity;`
    `}`

    `public static int numericHumidity(PlayerEntity player) {`
        `return HumidityAPI.getHumidityValue(player); // 0..100`
    `}`
`}`


BiomeAPI

Purpose: Supply or read custom per-biome temperature (Celsius) and humidity (0..100)
Where values come from:
Classpath resource: temperatureapi/biomes.json from any mod (good for shipping defaults)
External config: config/temperatureapi/biomes.json (auto-created; overrides classpath entries)
Data class:
BiomeAPI.CustomBiome { String key, double temperature, int humidity }
Key format: "biome.namespace.path" (note the biome. prefix)
Methods (you’ll typically only need these if you want to read or provide custom values directly):
Optional<BiomeAPI.CustomBiome> get(String key)
String keyFor(RegistryEntry biomeEntry)
Path getConfigPath()
void setConfigPath(Path path)
void load() // called by the API at mod init; you typically don’t need to call it
Provide custom values in your mod (resource):

biomes.json

Create json file at src/main/resources/temperatureapi/biomes.json and add your own biome.

Example json :
[
  { "biome": "biome.minecraft.plains", "temperature": 22.0, "humidity": 40 },
  { "biome": "biome.minecraft.desert", "temperature": 38.0, "humidity": 5 },

  { "biome": "biome.yourmodid.crystal_caves", "temperature": 4.0, "humidity": 80 }
]
Read a custom biome entry (only if you need to handle it yourself; TemperatureAPI/HumidityAPI already use these under the hood):

UseBiomeAPI.java

Create file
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
