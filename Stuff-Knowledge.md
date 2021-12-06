A def mod extension, combined with a Harmony patch. This lets you create pawns that can have increased knowledge of certain materials, and thus produce items of increased quality when using them.

The mod extension simply holds a list of `Knowledge`, called `stuffKnowledgeList`.

```c#
public List<string> stuffList;
public List<SkillDef> skillList;
public bool notJustStuff = false;
public bool allOrNothing = true;
public TraitDef requiredTrait = null;
public HediffDef requiredHediff = null;
public string requiredBackstory = null;
public float chance = 1f;
```

`stuffList` is a list of strings that correspond to def names. As they are strings, you don't need to worry about the actual def not being present.

`skillList` is a list of skill defs. The recipe must use one of the specified skills for it to work.

`notJustStuff ` will allow stuff knowledge to work for any recipes, not just ones that use stuff. Basically it will check everything used in the recipe, not just the stuff item.

`allOrNothing `. If set to true, then all specified trait, hediff, and backstory must be present. If set to false, then only one of the specified trait, hediff or backstory must be present. Any null trait, hediff and backstory are simply ignored either way.

And here's an example from Dunmer.

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.StuffKnowledge">
      <stuffKnowledgeList>
         <li>
            <stuffList>
               <li>MorrowRim_Glass</li>	<!-- MorrowRim Glass and Ebony -->
               <li>ESCP_RawGlass</li>	<!-- ESCP Core Resources -->
            </stuffList>
            <skillList>
               <li>Crafting</li>
            </skillList>
            <notJustStuff>true</notJustStuff>
            <requiredBackstory>ESCP_Dunmer_StuffKnowledge_GlassBackstory</requiredBackstory>
            <chance>1.0</chance>
         </li>
         ...
         <li>
            <stuffList>
               <li>MorrowRim_Bonemold</li>
               <li>ESCP_BonemoldItem</li>	<!-- MorrowRim - Simple bonemold -->
            </stuffList>
            <skillList>
               <li>Crafting</li>
            </skillList>
            <notJustStuff>true</notJustStuff>
            <requiredBackstory>ESCP_Dunmer_StuffKnowledge_BonemoldBackstory</requiredBackstory>
            <chance>1.0</chance>
         </li>
      </stuffKnowledgeList>
   </li>
</modExtensions>
```