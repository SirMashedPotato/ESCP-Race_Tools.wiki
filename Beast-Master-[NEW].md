A modified version of the old beast master code, likely offering comparatively better performance, though at the cost of requiring Humanoid Alien Races. Specific details are gone over in the [OLD] page.

The race def no longer requires `ESCP_RaceTools.CompProperties_BeastMasterInit`, so best to remove it if updating, as you'll likely end up with double spawns from besat master pawns.

Instead, the functionality has been moved to the HAR backstory def, which forces the beast master hediff, which spawns in the pawns. Note that the mod extension is still required.

You will need to override the pawns backstory, as shown below. The included generic backstory can be used, or you can create new ones.

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.BeastMaster">
      <maxNumberOfPawns>1</maxNumberOfPawns>
      <maxTotalCombatPower>160</maxTotalCombatPower>
      <pawnKinds>
         <li>Bear_Grizzly</li>
         <li>Warg</li>
         <li MayRequire="SirMashedPotato.MorrowRim.Trolls">MorrowRim_TrollForest</li>
      </pawnKinds>
      <bond>true</bond>
   </li>
</modExtensions>
   backstoryFiltersOverride>
      <li>
         <categoriesAdulthood>
            <li>ESCP_BeastMaster</li>
         </categoriesAdulthood>
      </li>
</backstoryFiltersOverride>
```

If you wish to use your won backstories, you will either need to inherit from `ESCP_BeastmasterBackstoryBase`, or implement the below `forcedHediffs` field, including the forced `ESCP_HiddenBeastMaster` hediff.

```xml
<AlienRace.BackstoryDef Name="ESCP_BeastmasterBackstoryBase" Abstract="True">
      <slot>Adulthood</slot>
      <spawnCategories>
         <li>ESCP_BeastMaster</li>
      </spawnCategories>
      <forcedHediffs>
         <li>ESCP_HiddenBeastMaster</li>
      </forcedHediffs>
</AlienRace.BackstoryDef>
```