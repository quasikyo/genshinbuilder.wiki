## Characters
- [Character Scaling](https://genshin-impact.fandom.com/wiki/Level_Scaling/Character)

## Weapons
- [Detailed Weapon Scaling](https://genshin-impact.fandom.com/wiki/Level_Scaling/Weapon)
  - [Base ATK Simplified](https://genshin-impact.fandom.com/wiki/Weapons/Base_Attack_Scaling)
  - [Substat Simplified](https://genshin-impact.fandom.com/wiki/Weapons/Sub_Stat_Scaling)

#### Base ATK
`base * levelMultiplier + ascensionValue`
- `base`: the base value of the stat, stored in the database
- `levelMultiplier`: level-specific multiplier, calculated according to linear/quadratic regression factors stored in the database
- `ascensionValue`: additional value to add based on rarity and ascension phase, specific values stored in database

Level multipliers are difficult not just because they change depending on the level (what leads to an increase per level), but also on the weapon type. The following list matches weapon types to the appropriate labels in [this data dump](https://github.com/Dimbreath/GenshinData/blob/master/ExcelBinOutput/WeaponCurveExcelConfigData.json).
- 23, 33, 39 -> `GROW_CURVE_ATTACK_101`
- 38 -> `GROW_CURVE_ATTACK_104`
- 40 -> `GROW_CURVE_ATTACK_102`
- 41 -> `GROW_CURVE_ATTACK_204`
- 42 -> `GROW_CURVE_ATTACK_201`
- 44 -> `GROW_CURVE_ATTACK_202`
- 45 -> `GROW_CURVE_ATTACK_203`
- 44b -> `GROW_CURVE_ATTACK_304`
- 46 -> `GROW_CURVE_ATTACK_301`
- 48 -> `GROW_CURVE_ATTACK_302`
- 49 -> `GROW_CURVE_ATTACK_303`

Although they are separated by rarity, it is ultimately the weapon type the denotes how it scales. E.g., Sword of Descension is a 4-star weapon but classed as type 39, a type typically used for 3-star weapons.

#### Substat
`base * ascensionLevelMultiplier`
- `base`: the base value of the stat, stored in the database
- `ascensionLevelMultiplier`: level-specific multiplier, calculated according to linear/quadratic regression factors stored in the database

Substats follow the pattern of using a level multiplier, but these are much simpler; they start at level 1, only change every 5th level, and are the same across all weapons regardless of type or rarity.

## Artifacts
- [All Artifact Values](https://docs.google.com/spreadsheets/d/1sYQrV5Yp_QTVEKMLWquMu0mDgHhOO_Rh2LfcWdS_Eno)
  - [Main Stat Artifact Scaling](https://genshin-impact.fandom.com/wiki/Artifacts/Scaling)