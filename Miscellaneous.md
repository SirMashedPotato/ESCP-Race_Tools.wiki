
**CompProperties_BeserkerRage**

While mostly the same as the version in MorrowRim, this version does have additional, and slightly modified, functionality

[https://github.com/SirMashedPotato/MorrowRim/wiki/Making-use-of:-CompProperties_BeserkerRage](Original documentation here)

**CompProperties_TurnToThing**

This is a comp that simply adds a gizmo, which will destroy the current thing and turn it into another. By default the original thing will require full health, but this can be disabled by adding in `requiresFullHealth = false`

```xml
<comps>
   <li Class="ESCP_RaceTools.CompProperties_TurnToThing">
      <thingDef>ESCP_BosmerPlant_Door</thingDef>
      <texPath>Things/Building/Door/ESCP_BosmerPlant_Door_MenuIcon</texPath>
      <label>transform into door</label>
      <desc>transform this wall into a door</desc>
   </li>
</comps>
```

