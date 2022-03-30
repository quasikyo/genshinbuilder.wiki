## Characters
- [Character Scaling](https://genshin-impact.fandom.com/wiki/Level_Scaling/Character)

#### Base Stats
The base stats (HP, ATK, DEF) are calculated as:
`base * levelMultiplier + ascensionValue * ascensionValueFactor`
- `base`: the base value of the stat, stored in the database
- `levelMultiplier`: level-specific multiplier, calculated according to linear/quadratic regression factors stored in the database
- `ascensionValue`: a set value that gets added to the stat based on the character, stored in the database
- `ascensionValueFactor`: a factor used to get the actual amount added to the stat based on the character's ascension, stored in the database
  - ascension 0 -> `0`
  - ascension 1 -> `38 / 182`
  - ascension 2 -> `65 / 182`
  - ascension 3 -> `101 / 182`
  - ascension 4 -> `155 / 182`
  - ascension 6 -> `1`

Level multipliers are difficult not just because they change depending on the level (what leads to an increase per level), but also on the character rarity. The following list matches character rarity to the appropriate labels in [this data dump listing unrounded level multipliers](https://github.com/Dimbreath/GenshinData/blob/master/ExcelBinOutput/AvatarCurveExcelConfigData.json).
- 4-star -> `GROW_CURVE_(HP|ATTACK)_S4`
- 5-star -> `GROW_CURVE_(HP|ATTACK)_S5`

#### Ascension Stat
`ascensionBase * ascensionMultiplier`
- `ascensionBase`: the base value of the character's ascension stat
- `ascensionMultiplier`: increases the ascension stat based on the character's ascension
  - ascension 0 -> `0`
  - ascension 1 -> `0`
  - ascension 2 -> `1`
  - ascension 3 -> `2`
  - ascension 4 -> `2`
  - ascension 5 -> `3`
  - ascension 6 -> `4`

## Weapons
- [Detailed Weapon Scaling](https://genshin-impact.fandom.com/wiki/Level_Scaling/Weapon)
  - [Base ATK Simplified](https://genshin-impact.fandom.com/wiki/Weapons/Base_Attack_Scaling)
  - [Substat Simplified](https://genshin-impact.fandom.com/wiki/Weapons/Sub_Stat_Scaling)

#### Base ATK
`base * levelMultiplier + ascensionValue`
- `base`: the base value of the stat, stored in the database
- `levelMultiplier`: level-specific multiplier, calculated according to linear/quadratic regression factors stored in the database
- `ascensionValue`: additional value to add based on rarity and ascension phase, specific values stored in database

Level multipliers are difficult not just because they change depending on the level (what leads to an increase per level), but also on the weapon type. The following list matches weapon types to the appropriate labels in [this data dump listing unrounded level multipliers](https://github.com/Dimbreath/GenshinData/blob/master/ExcelBinOutput/WeaponCurveExcelConfigData.json).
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

#### Main Stat
`base * (1 + level * statMultiplier)`
- `base`: the base value of the stat, stored in the database
- `level`: the level of the artifact copy
- `statMultiplier`: a multiplier that differs depending on artifact rarity and the stat type, stored in the database

#### Substats
Substats are calculated relatively simply; the database keeps a record of each increase, so calculating the total substat value is done just by summing up the values in the records.
