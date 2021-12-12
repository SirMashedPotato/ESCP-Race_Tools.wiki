A def mod extension, combined with two Harmony patches. It allows you to make pawns resistant to hypothermia and heatstroke, or even make them gain a different hediff instead.

```c#
/hypothermia
public bool completeHypothermiaResistance = false;
public bool hypothermiaResistant = false;   //just enables the hypothermia switch
public bool frostbiteResistant = false;    //prevents any actual damage from the cold
public HediffDef hypothermiaDef;
//heatstroke
public bool completeHeatstrokeResistance = false;
public bool heatstrokeResistant = false;   //just enables the heatstroke switch
public bool heatburnResistant = false;    //prevents any actual damage from the heat
public HediffDef heatstrokeDef;
//expectations
public bool modifiedExpectations = false;
public int expectationOffset = -1;
```

`completeHypothermiaResistance` and `completeHeatstrokeResistance` will simply skip the pawn entirely.

And in the ThingDef, taken from `ESCP_FalmerRace`.

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.RaceProperties">
      <hypothermiaResistant>true</hypothermiaResistant>
      <frostbiteResistant>true</frostbiteResistant>
      <hypothermiaDef>HypothermicSlowdown</hypothermiaDef>
   </li>
</modExtensions>
```