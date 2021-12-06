This is used in conjunction with a specific `thingClass`, and will cause the plant to turn into the specified def upon reaching maturity.

```xml
<ThingDef ParentName="ESCP_BuildingPodBase">
   <defName>ESCP_BosmerPlantPod_Wall</defName>
         <label>wall pod</label>
         <description>A special pod, planted by a skilled Bosmer. Rapidly grows in size, eventually forming into a sturdy wall.\n\nCan be turned into a door, once fully formed.</description>
         <descriptionHyperlinks>
            <ThingDef>ESCP_BosmerPlant_Wall</ThingDef>
            <ThingDef>ESCP_BosmerPlant_Door</ThingDef>
         </descriptionHyperlinks>
         <plant>
            <sowMinSkill>10</sowMinSkill>
         </plant>
         <modExtensions>
            <li Class="ESCP_RaceTools.PlantProperties">
         <matureInto>ESCP_BosmerPlant_Wall</matureInto>
      </li>
   </modExtensions>
</ThingDef>
```

With `<thingClass>ESCP_RaceTools.PlantBuildingPod</thingClass>` being found in the `abstract` `ESCP_BuildingPodBase` `ThingDef`.