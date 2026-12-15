# Empower Anywhere

A Gladius mod for Xbox PC. When you cast **Empower Self** (Ursula's and Valens's
`CastleGreyskull` skill), you no longer have to move the cursor back onto the caster.
Press A on any square and the caster still gets the buff. Cost, duration and the buff itself
(`supercharge`) are unchanged.

Close the game. From this folder, run `gmm install .`, then `gmm launch`.
To remove it, close Gladius and run `gmm uninstall empower-anywhere`.

## What to test

1. In battle, pick Empower Self with Ursula or Valens. The whole map should highlight as valid.
2. Move the cursor to an empty square a few tiles away and press A. The caster should play the
   empower animation without turning, and should get the buff. Check the status icon and the
   faster recharge.
3. Repeat on an enemy and on an ally. Only the caster should get the buff.
4. Press A immediately, without moving the cursor. The buff should apply as it does in the unmodded game.

## How it works

[patches/skills.toml](patches/skills.toml) makes two changes to each `CastleGreyskull` entry in
`data/config/skills.tok`:

| Line added | Why |
|---|---|
| `SKILLRANGE: 32, "Square"` + `SKILLTARGETCONDITION: "any square"` | The unmodded entry has no range, so the caster's own square is the only target. These allow any square on the map. |
| `SKILLEFFECTRANGE: 0, "SourceSquare"` | Centers the effect on the caster, not on the chosen square. |
| `SKILLATTRIBUTE: "dontface"` | Keeps the caster from turning toward the chosen square, as Satyr's Crowd Pleaser does. |

The game parses `skills.tok` as text (`default.xbe` loads `$d\Config\skills.tok`). The
`skills_*.bin` sidecars aren't referenced by name, so they're left unchanged.
