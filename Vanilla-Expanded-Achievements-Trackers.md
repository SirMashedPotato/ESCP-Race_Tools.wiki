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

An item tracker that utilises a def list, allowing anything specified within `defList` to count towards the count.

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

A item tracker that utilises a thing category, allowing anything that is part of the category to count towards the count.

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