**RoleRequirement_RaceMulti**

This lets you create ideo roles that can only be given to specific races.

```xml
<li Class="ESCP_RaceTools.RoleRequirement_RaceMulti">
    <races>
        <li>ESCP_DunmerRace</li>
        <li>ESCP_AshlanderRace</li>
        <li MayRequire="SirMashedPotato.ESCP.Chimer">ESCP_ChimerRace</li>
    </races>
 </li>
```

**RoleRequirement_PsychicSensitivity**

This lets you create ideo roles that can only be given to pawns that have a high enough psychic sensitivity.

```xml
<li Class="ESCP_RaceTools.RoleRequirement_PsychicSensitivity">
    <sensitivity>1.5</sensitivity>
 </li>
```