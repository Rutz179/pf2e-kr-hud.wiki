# Quick slots

*This page describes the PF2e HUD. In other systems the bar holds items, checks and macros — see [Other systems](Other-Systems).*

## Which character is shown
The HUD at the bottom of the screen shows the token you last selected that you own. It stays when you click on empty map. With nothing selected, a player sees their assigned character.

**Pin** (the pin button on the left) keeps the current character on the HUD while you select other tokens — for example to apply effects.

## Rows and pages
- 10 slots per row.
- 1, 2 or 3 rows at a time: click the rows button on the left, or use *Quickslot rows*. This is your own choice and doesn't change anyone else's screen.
- 4 pages: click the dots on the right, turn the mouse wheel over the slots, or press **]** / **[**.

## Hotkeys
| Row | Keys |
|---|---|
| Row 1 | 1 … 0 |
| Row 2 | Shift + 1 … 0 |
| Row 3 | Alt + 1 … 0 |
| Next / previous page | ] / [ |
| Pin / close quickslot info card | T |

Change them in **Configure Controls** (*Quickslot Row 1 · 1*, *Quickslots: next page* …). A row's keys work only while that row is shown.

With *Hide Foundry's macro bar* on (default), the number keys always belong to the HUD. With it off, they go to Foundry's macro bar while no HUD is showing.

## What can go in a slot
- **Macros** — from the macro directory.
- **The character's own items** — weapons, consumables, spells, feats and actions from its sheet.
- **Strikes**
- **Skill checks** and **Perception**
- **PF2e actions** — Grapple, Demoralize, Seek, Take Cover and the rest.
- **Effects** — from any compendium. Clicking turns the effect on or off for the selected tokens.

Items from another actor can't go on a slot.

## Adding, moving and removing
The bar starts **locked**. Click the lock on the left to edit (see [Permissions & locking](Permissions-and-Locking)).
- **Drag** items, spells, feats and macros from the sheet or the macro directory onto a slot.
- **Click an empty slot** (or right-click it) for the **Add to slot** list: **Strikes**, **Skill checks** and **Actions (most used first)**, with a name search.
- **Drag a slot onto another** to swap them.
- **Right-click a filled slot**: **Change icon (this slot only)**, **Original icon**, **Show as text**, **Remove text**, **Details**, **Clear slot** (*Original icon* and *Remove text* show only when they apply).

**Show as text** puts a short word (up to 16 characters) on the slot instead of the picture, e.g. *Taunt* or *Raise a Shield*. Pick a colour (red, white, gold, blue, green, purple or **Other colour**), check the preview and press Enter or **Save**. **Remove text**, a new icon or **Original icon** brings the picture back.

## Using a slot
Click it or press its hotkey.

| Slot | What happens |
|---|---|
| Strike or weapon | A small menu with the 1st, 2nd and 3rd attack bonus (multiple attack penalty, agile included). The next attack is highlighted. Weapon actions such as draw or reload are below. Middle-click rolls the third attack at once. |
| Spell | **Cast** for each rank, focus or innate use it can spend now. **Send to chat** posts the card without spending anything. Rituals are cast from the sheet. |
| Action or feat | **Use** (like the sheet's button), **Post to chat**, **Details…** |
| Consumable | Click posts the card (with PF2e's own use button). Shift+click uses it. |
| Skill / Perception | Rolls the check. |
| Macro | Runs it. |
| Effect | Turns it on or off for the selected tokens. |

Badges show the quantity or uses left, the spell rank, the next attack bonus or the skill modifier.

A **grey** slot can't be used right now: used up, not carried, not held, or not prepared. It keeps its place and lights up again when the item comes back. A slot with a red **×** points to a deleted macro or a missing item.

## Quickslot info card
Rest the pointer on a slot for a moment and a card shows its cost, traits, rank or level, and description (*Quickslot Info Card*, *Quickslot Info Card: Delay (seconds)*). Press **T** while the card is up to pin it; then it scrolls and its links work. **T** again, **Esc** or its × closes it.

## Automatic filling
- **Fill empty slots** (GM, wand button) — puts Strikes → actions → spells into empty slots. Nothing already there moves.
- *Auto-fill NPC quickslots* — the first time the GM selects an NPC with an empty bar, it's filled the same way. Unlinked tokens share their actor's bar, so every goblin has the same slots.
- *Auto-place infused items* — infused items (alchemist) go into empty slots by themselves.

## Looking at another creature
Target a token you don't own but can observe. A small read-only panel shows its effects, HP and quick slots. Players never see this for NPCs.

Next: [Combat at a glance](Combat-at-a-Glance)
