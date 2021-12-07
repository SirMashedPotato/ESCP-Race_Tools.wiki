A def mod extension, combined with a Harmony patch, which give you increased control over where faction settlements will spawn. Do note that it can have a noticeable impact on the time world generation takes.

If a suitable tile is not found within the number of iterations (specified in the mod settings menu), then control will be deferred to RimWorld.

```c#
//determines the chance a settlement actually follows the defined rules
public float chance = 1f;
//if not null, faction bases can only spawn on biomes with on of these keywords in their defName. Case sensitive
//Probably don't mix this with dis/likedBiomeList
public List<string> biomeKeyWords;
//range for temperature, only settle on tile if temperature is within range
public bool useTemperatureRange = false;
public float temperatureRangeMin;
public float temperatureRangeMax;
//range for elevation, only settle on tile if elevation is within range
public bool useElevationRange = false;
public float elevationRangeMin;
public float elevationRangeMax;
//range for swampiness, only settle on tile if swampiness is within range
public bool useSwampinessRange = false;
public float swampinessRangeMin;
public float swampinessRangeMax;
//range for Rainfall, only settle on tile if rainfall is within range
public bool useRainfallRange = false;
public float rainfallRangeMin;
public float rainfallRangeMax;
//list of strings corresponding to biome defNames, only settle if tile biome is listed
public List<string> likedBiomeList;
//list of strings corresponding to biome defNames, only settle if tile biome is not listed
//dislikedBiomeList doesn't need MayRequire or a patch for biomes from other mods
public List<string> dislikedBiomeList;
//list of strings corresponding to hilliness levels, only settle if tile biome has a listed hilliness
public List<Hilliness> requiredHillLevels;
public List<Hilliness> disallowedHillLevels;
//catch all for ocean, lake and river. Used in cases where the faction just wants water, but doesn't care what type
public bool requiresWater = false;
//only settle if tile is coastal, lakeside, has rivers or has roads
public bool onlyCoastal = false;
public bool onlyLakeside = false;
public bool onlyRiver = false;
public bool onlyRoad = false;
//ignores biome selection weight
public bool IgnoreBiomeSelectionWeight = true;
```

And some examples of it in use

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.SettlementPreference">
      <chance>0.9</chance>
      <likedBiomeList>
         <li>MorrowRim_Ashlands</li>
         <li>MorrowRim_BlightedAshlands</li>
         <li>MorrowRim_VolcanicAshlands</li>
         <li>MorrowRim_AshSwamp</li>
         <li>MorrowRim_Grazelands</li>
      </likedBiomeList>
      <IgnoreBiomeSelectionWeight>true</IgnoreBiomeSelectionWeight>
   </li>
</modExtensions>
```

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.SettlementPreference">
      <chance>1.0</chance>
      <useTemperatureRange>true</useTemperatureRange>
      <temperatureRangeMin>0</temperatureRangeMin>
      <temperatureRangeMax>45</temperatureRangeMax>
      <useRainfallRange>true</useRainfallRange>
      <rainfallRangeMin>500</rainfallRangeMin>
      <rainfallRangeMax>2000</rainfallRangeMax>
   </li>
</modExtensions>
```