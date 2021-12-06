A def mod extension, combined with a thing comp. This will spawn in some additional pawns when a pawn with this mod extension is created.

For this to work, the `raceDef` of the pawn kind requires the `ESCP_RaceTools.CompProperties_BeastMasterInit`, while the `pawnKindDef` will use `ESCP_RaceTools.BeastMaster`.

**The comp (ThingDef)**

```xml
<modExtensions>
   <comps>
      <li Class="ESCP_RaceTools.CompProperties_BeastMasterInit">
      </li>
   </comps>
</modExtensions>
```
Literally just add that.

**The mod extension (PawnKindDef)**

```c#
//controls how many are spawned in
public int maxNumberOfPawns = 5;
public float maxTotalCombatPower = 120f;
//list of strings for potential spawns
public List<string> pawnKinds;
//adds the specified hediff to any spawned pawns
public HediffDef hediffToAdd;
public float hediffToAddSeverity = 1f;
//causes spawned animals to bond to the master, set to false if Humanlike races are potential spawns
public bool bond = true;
```
And in xml

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.BeastMaster">
      <maxNumberOfPawns>1</maxNumberOfPawns>
      <maxTotalCombatPower>160</maxTotalCombatPower>
      <pawnKinds>
         li>Bear_Grizzly</li>
         <li>Warg</li>
         <li MayRequire="SirMashedPotato.MorrowRim.Trolls">MorrowRim_TrollForest</li>
      </pawnKinds>
      <bond>true</bond>
   </li>
</modExtensions>
```

When a pawn with this mod extension is created, they will spawn in some of the specified `pawnKinds`, selected randomly until either `maxNumberOfPawns` or `maxTotalCombatPower` has been reached. The pawns will be given the faction, lord, and duty of the master.

`bond` will bond the animal to the master. This is nice to keep enabled as it can cause a mental break when either one of the pawns dies.

`hediffToAdd` will add the specified `hediff` to the spawned pawns, and `hediffToAddSeverity` will set the initial severity of the `hediff`.

**ESCP_BeastMasterTraining**

This is a `hediff` given to any pawns spawned through this comp. It simply provides a way for the player to easily find a pawns master.