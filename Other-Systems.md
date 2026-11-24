# Other systems

Rutz's HUD has every feature on **Pathfinder 2e**. In **D&D 5e**, **Dragonbane**, **Daggerheart**, **AGE System** and any other system it runs a lighter HUD; the PF2e-only parts are switched off and their settings don't show.

## What works everywhere
- [Party portraits](Party-Portraits) — seats, HP bars, speech bubbles, expressions, voice highlighting, GM portrait.
- [Turn Tracker](Combat-at-a-Glance#turn-tracker) and turn marker. Down and defeated read the system's HP.
- [Chat & table](Chat-and-Table) — chat clock and dice, whispers, shared notes, chat editing, grouping, trimming, typing indicator, token tooltip (the health status reads the system's HP), diagnostics.
- [GM palette](GM-Tools#gm-palette) (macros), clock and lighting, Polyglot languages, the minimize button.
- [Quick-slot locking and edit permissions](Permissions-and-Locking).

## The HUD
Same look and keys as on PF2e: effect icons, name and HP (with temporary HP), the system's resources, quick slots, defence numbers and a few buttons.
- **Effects** — the character's temporary effects and status conditions. Hover for the name; right-click to remove (owners).
- **Quick slots** — 10 per row, 1–3 rows, 4 pages, the same hotkeys, **Pin**, the lock and **Edit permissions (GM)**. A slot holds an item of this character, a check or a macro.
- **Checks and items** (the list button on the right) — the system's checks and the character's items. Click to roll or use, drag one onto a slot. Right-click an item for its sheet.
- Click an empty slot while editing to fill it from that list. While editing, right-click a slot to clear it; otherwise right-click opens the item's sheet.
- GM: **Fill empty slots** (wand) puts usable items (attacks, spells, features …) into the empty slots. *Auto-fill NPC quickslots* does it the first time the GM selects a creature nobody plays.
- GM: **Damage / healing** (broken heart, where the system allows it) — type an amount and press **Damage** or **Heal**. It acts on the selected tokens, or on the HUD's character when nothing is selected.

## Per system

| System | HP | Resources | Defences | Rolls and item use | GM damage |
|---|---|---|---|---|---|
| D&D 5e | HP + temporary HP | spell slots, hit dice, death saves at 0 HP (click to roll) | AC | ability checks, saving throws, skills; items are used the system's way | yes |
| Dragonbane | HP | WP, death rolls at 0 HP (shown only) | armour rating | attributes and skills; abilities, weapons and spells; the six conditions show as effects | yes |
| Daggerheart | HP left | Stress, Hope, Armor slots | Evasion (Difficulty for adversaries), damage thresholds | traits; items run their action, or post their card | no (damage thresholds stay with the system) |
| AGE System | Health | Power Points and Conviction, when the world uses them | Defense, Toughness, Armor | abilities; weapons, powers and focuses roll, other items post their card | yes |
| Any other | token bar 1 | token bar 2 | — | macros; an item on a slot opens its sheet | plain HP change |

System words (skills, conditions, resources) come from the system's own translation, so they show in English when the system has no Korean.

Party portrait bars: D&D 5e shows HP; Dragonbane, Daggerheart and AGE show HP and the first resource; any other system shows the token's bars.

## PF2e-only features (off in other systems)
- Action pips and the reaction pip; saves, Perception and spell DC on the bar; effect time rings and the effect hover card; the read-only panel for targeted creatures.
- The quickslot info card and its **T** key; **Show as text** and the slot right-click menu; infused items.
- The Skills window, roll requests, [Group check](GM-Tools#group-check), [Answer recall](GM-Tools#answer-recall).
- [Reaction alerts](Combat-at-a-Glance#reaction-alerts) and Contingency, [Sustain reminder](Combat-at-a-Glance#sustain-reminder), [Cover](Combat-at-a-Glance#cover), [Higher ground](Combat-at-a-Glance#higher-ground-house-rule), [Combat XP](Combat-at-a-Glance#combat-xp-house-rule).
- **Apply all** damage (PF2e Toolbelt), *Compendium Browser: Hide legacy*, the DC 5 / 11 flat-check buttons, and the one-time change to PF2e's condition chat card.

## Tips
- If a roll or use fails, a short warning appears ("The game system could not do that") and the console (F12) has the details; the HUD keeps working.
- sf2e counts as "any other" system.

Next: [Settings](Settings)
