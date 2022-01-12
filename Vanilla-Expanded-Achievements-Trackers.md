**Mashed_VanillaAchievementsExpanded.BuildingTracker_WithDefList**

A building tracker that utilises a def list, allowing anything specified within `defList` to count towards the count.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>ESCP_AchievementDunmer_AshPit</defName>
   <label>Not For Playing In</label>
   <description>Build any Ash Burial Pit</description>
   <bgtexPath>Achievements/ESCP_AchievementBackgroundDunmer</bgtexPath>
   <tab>ESCP_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.BuildingTracker_WithDefList">
      <defList>
         <li>ESCP_AshBurialPit</li>
         <li>ESCP_AshBurialPit_Round</li>
         <li>ESCP_AshBurialPit_Small</li>
      </defList>
      <count>1</count>
   </tracker>
   <texPath>Achievements/ESCP_AchievementDunmer_AshPit</texPath>
   <points>5</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.HediffTracker_WithDefList**

A hediff tracker that utilises a def list, allowing anything specified within `defList` to count towards the count.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>ESCP_AchievementDunmer_AncestorKnowledgeMaster</defName>
   <label>Passing on, and then Passing on Knowledge</label>
   <description>Have pawns gain ancestral knowledge a total of 25 times</description>
   <bgtexPath>Achievements/ESCP_AchievementBackgroundDunmer</bgtexPath>
   <tab>ESCP_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.HediffTracker_WithDefList">
      <defList>
         <li>ESCP_DunmerAncestralHealing</li>
         <li>ESCP_DunmerAncestralGuidance</li>
         <li>ESCP_DunmerAncestralProtection</li>
         <li>ESCP_DunmerAncestralSight</li>
         <li>ESCP_DunmerAncestralWisdom</li>
      </defList>
      <count>25</count>
   </tracker>
   <texPath>Achievements/ESCP_AchievementDunmer_AncestorKnowledgeMaster</texPath>
   <points>10</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.ItemCraftTracker_WithDefList**

An item craft tracker that utilises a def list, allowing anything specified within `defList` to count towards the count.

```xml
<AchievementsExpanded.AchievementDef>
      <defName>MorrowRim_AchievementTelvanni_CraftAetherial</defName>
      <label>Aetherial Crafter</label>
      <description>Create an aetherial stave or aetherial sentinal crystal</description>
      <bgtexPath>Achievements/MorrowRim_AchievementBackgroundTelvanni</bgtexPath>
      <tab>Telvanni_AchievementsTab</tab>
      <tracker Class="Mashed_VanillaAchievementsExpanded.ItemCraftTracker_WithDefList">
      <defList>
         <li>MorrowRim_SentinalCrystalAetherial</li>
         <li>Telvanni_StaveAetherialBasic</li>
         <li>Telvanni_StaveAetherialBlast</li>
         <li>Telvanni_StaveAetherialCharged</li>
         <li>Telvanni_StaveAetherialFocused</li>
         <li>Telvanni_StaveAetherialPrismatic</li>
         <li>Telvanni_StaveAetherialPulse</li>
         <li>Telvanni_StaveAetherialRapid</li>
      </defList>
      <count>1</count>
   </tracker>
   <texPath>Achievements/MorrowRim_AchievementTelvanni_CraftAetherial</texPath>
   <points>15</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.ItemCraftTracker_WithThingCategory**

An item craft tracker that utilises a thing category, allowing anything that is part of the category to count towards the count.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>MorrowRim_AchievementTelvanni_LegendaryElixir</defName>
   <label>Legendary Elixir</label>
   <description>Create a legendary quality elixir of any kind</description>
   <bgtexPath>Achievements/MorrowRim_AchievementBackgroundTelvanni</bgtexPath>
   <tab>Telvanni_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.ItemCraftTracker_WithThingCategory">
      <thingCategory>MorrowRim_Elixir</thingCategory>
      <quality>Legendary</quality>
      <count>1</count>
   </tracker>
   <texPath>Achievements/MorrowRim_AchievementTelvanni_LegendaryElixir</texPath>
   <points>10</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.PawnNamedTracker**

A pawn joined tracker that only counts pawns that join if they have a specified name, and are of a specified race. Any null values will simply be ignored.

```c#
public ThingDef key = null;
public int value = 1;
public string firstName = null;
public string lastName = null;
public string nickName = null;
```

```xml
<AchievementsExpanded.AchievementDef>
   <defName>ESCP_AchievementImperialNamedSeptim</defName>
   <label>One of a Dynasty</label>
   <description>Recruit a member of the Septim Dynasty</description>
   <bgtexPath>Achievements/ESCP_AchievementBackgroundImperial</bgtexPath>
   <tab>ESCP_AchievementsTab</tab>
      <tracker Class="Mashed_VanillaAchievementsExpanded.PawnNamedTracker">
      <key>ESCP_ImperialRace</key>
      <lastName>Septim</lastName>
   </tracker>
   <texPath>Achievements/ESCP_AchievementImperialNamedSeptim</texPath>
   <points>25</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.PawnNamedTracker_WithList**

A pawn joined tracker that utilises a list, allowing you to define multiple pawns that are required.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>ESCP_AchievementImperialBloodmoonRivals</defName>
   <label>Raven Rock Rivals</label>
   <description>Have an Imperial called Falco and an Imperial called Carnius in your colony</description>
   <bgtexPath>Achievements/ESCP_AchievementBackgroundImperial</bgtexPath>
   <tab>ESCP_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.PawnNamedTracker_WithList">
      <namesList>
         <li>
            <key>ESCP_ImperialRace</key>
            <firstName>Carnius</firstName>
         </li>
         <li>
            <key>ESCP_ImperialRace</key>
            <firstName>Falco</firstName>
         </li>
      </namesList>
   </tracker>
   <texPath>Achievements/ESCP_AchievementImperialBloodmoonRivals</texPath>
   <points>25</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.ResearchTracker_WithTab**

A research tracker that is given a `researchTabDef`, and will only complete when all the research on that tab has been completed.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>MorrowRim_AchievementTelvanni_ResearchArchmagister</defName>
   <label>Archmagister Researcher</label>
   <description>Complete all Telvanni research</description>
   <bgtexPath>Achievements/MorrowRim_AchievementBackgroundTelvanni</bgtexPath>
   <tab>Telvanni_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.ResearchTracker_WithTab">
      <researchTabDef>Telvanni_Tab</researchTabDef>
   </tracker>
   <texPath>Achievements/MorrowRim_AchievementTelvanni_ResearchArchmagister</texPath>
   <points>75</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.FactionDefeatTracker**

A settlement defeat tracker, that tracks defeating factions. If `def` is left blank, defeating any faction will count.

```xml
<AchievementsExpanded.AchievementDef>
      <defName>ESCP_AchievementDunmer_DefeatForgotten</defName>
      <label>Soon to be Forgotten... Again</label>
      <description>Defeat a Forgotten Great House faction</description>
      <bgtexPath>Achievements/ESCP_AchievementBackgroundDunmer</bgtexPath>
      <tab>ESCP_AchievementsTab</tab>
      <tracker Class="Mashed_VanillaAchievementsExpanded.FactionDefeatTracker">
         <def>ESCP_DunmerGreatHouseForgotten</def>
         <count>1</count>
      </tracker>
      <texPath>Achievements/ESCP_AchievementDunmer_DefeatForgotten</texPath>
   <points>25</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.KillTracker_WithList**

A kill tracker, that uses a def list. You can use either `raceDefList` or `kindDefList`.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>ESCP_AchievementSpriggan_KillFirst</defName>
   <label>Anger the Forest</label>
   <description>Kill your first spriggan of any kind</description>
   <bgtexPath>Achievements/ESCP_AchievementBackground</bgtexPath>
   <tab>ESCP_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.KillTracker_WithList">
      <raceDefList>
         <li>ESCP_Spriggan</li>
         <li>ESCP_Spriggan_Anima</li>
         <li>ESCP_Spriggan_Bog</li>
         <li>ESCP_Spriggan_Burnt</li>
         <li>ESCP_Spriggan_EarthMother</li>
         <li>ESCP_Spriggan_Matron</li>
         <li>ESCP_Spriggan_Parasol</li>
         <li>ESCP_Spriggan_Thorni</li>
         <li>ESCP_Spriggan_Tundra</li>
      </raceDefList>
      <count>1</count>
   </tracker>

   <texPath>Achievements/ESCP_AchievementSpriggan_KillFirst</texPath>
   <points>10</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.KillTracker_WithList**

A kill tracker, that uses a def list. You can use either `raceDefList` or `kindDefList`.

```xml
<AchievementsExpanded.AchievementDef>
   <defName>ESCP_AchievementSpriggan_KillFirst</defName>
   <label>Anger the Forest</label>
   <description>Kill your first spriggan of any kind</description>
   <bgtexPath>Achievements/ESCP_AchievementBackground</bgtexPath>
   <tab>ESCP_AchievementsTab</tab>
   <tracker Class="Mashed_VanillaAchievementsExpanded.KillTracker_WithList">
      <raceDefList>
         <li>ESCP_Spriggan</li>
         <li>ESCP_Spriggan_Anima</li>
         <li>ESCP_Spriggan_Bog</li>
         <li>ESCP_Spriggan_Burnt</li>
         <li>ESCP_Spriggan_EarthMother</li>
         <li>ESCP_Spriggan_Matron</li>
         <li>ESCP_Spriggan_Parasol</li>
         <li>ESCP_Spriggan_Thorni</li>
         <li>ESCP_Spriggan_Tundra</li>
      </raceDefList>
      <count>1</count>
   </tracker>

   <texPath>Achievements/ESCP_AchievementSpriggan_KillFirst</texPath>
   <points>10</points>
</AchievementsExpanded.AchievementDef>
```

***

**Mashed_VanillaAchievementsExpanded.PawnHediffTracker**

A recruitment tracker that checks for a specific hediff, and optionally severity.

```xml
<AchievementsExpanded.AchievementDef>
      <defName>ESCP_AchievementMaormer_MaormerLeviathan</defName>
      <label>Cold Blooded Monster</label>
      <description>Recruit a Maormer Leviathan</description>
      <bgtexPath>Achievements/ESCP_AchievementBackgroundMaormer</bgtexPath>
      <tab>ESCP_AchievementsTab</tab>
      <tracker Class="Mashed_VanillaAchievementsExpanded.PawnHediffTracker">
         <key>ESCP_MaormerRace</key>
         <hediff>ESCP_MaormerLeviathanHediff</hediff>
         <minSeverity>1</minSeverity>
      </tracker>

      <texPath>Achievements/ESCP_AchievementMaormer_MaormerLeviathan</texPath>
      <points>25</points>
</AchievementsExpanded.AchievementDef>
```