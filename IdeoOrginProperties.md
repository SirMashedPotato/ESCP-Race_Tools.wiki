A def mod extension and Harmony patch that modifies how Ideology deity names are generated. This is meant for Ideology, specifically for use in origin `MemeDef`. 

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.IdeoOrginProperties">
      <IgnoreDuplicateDeityNames>true</IgnoreDuplicateDeityNames>
   </li>
</modExtensions>
```

Adding this to an origin `memeDef` will cause deity names to be selected sequentially, instead of randomly, which is how it works in RimWorld. Selecting deities this way will avoid any duplication that would have otherwise occurred if they were picked randomly.

Do note that this will only work if the def is set to use fixed deity names.

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.IdeoOrginProperties">
      <IgnoreDuplicateDeityNames>true</IgnoreDuplicateDeityNames>
      <RandomiseDeityName>true</RandomiseDeityName>
      <RandomiseDeityType>true</RandomiseDeityType>
   </li>
</modExtensions>
```

Alternatively you can also set it up this way. Doing so will cause deity names, and deity types, to be entirely randomised, using the fixed deity list.