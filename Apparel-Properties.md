A def mod extension, combined with a Harmony patch. This lets you create apparel that protects against specified thoughts. It's intended for weather, but probably works for other thoughts too.

As a note, this doesn't remove the thought if it is already present, it just prevents the pawn from gaining it.

```c#
public List<ThingDef> linkedApparel; 
public int requiredItems = -1;
public List<string> negatedThoughts;
```

`linkedApparel`
This sets apparel that is also required to be worn in order to protect against the thought/s.

`requiredItems`
This sets the number of the specified items that need to be worn, to protect against the thought/s. Leaving it as -1 will require all specified apparel. Note that this will include the apparel def the mod extension is added to. 

`negatedThoughts`
Simply a list of the thoughts that are negated. As it's a list of strings you can include thought def names from other mods without any issues.

```xml
<modExtensions>
   <li Class="ESCP_RaceTools.ApparelProperties">
      <linkedApparel>
         <li>MorrowRim_BonemoldGahJulan_Helmet</li>
      </linkedApparel>
      <negatedThoughts>
         <li>MorrowRim_ashCovered</li>
      </negatedThoughts>
   </li>
</modExtensions>
```