**CompProperties_BeserkerRage**

While mostly the same as the version in MorrowRim, this version does have additional, and slightly modified, functionality
```c#
public SkillDef manualSkill;	//defaults to melee if left null
public int manualSkillLevel = 13;
```

This will create a gizmo once the required skill level has been reached, allowing you to manually trigger the beserk rage. The other change is that the checks only occur when the pawn takes damage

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

**HediffGiver_OnCreation**

A hediff giver class that will give the pawn a hediff when created.

```xml
<HediffGiverSetDef>
   <defName>ESCP_Khajiit</defName>
      <hediffGivers>
         <li Class = "ESCP_RaceTools.HediffGiver_OnCreation">
            <hediff>ESCP_KhajiitEye</hediff>
            <partsToAffect>
               <li>Eye</li>
            </partsToAffect>
         <countToAffect>2</countToAffect>
      </li>
   </hediffGivers>
</HediffGiverSetDef>
```
