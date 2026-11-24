# GM tools

## Rutz Toolkit
A toolbox tab in the scene controls on the left. Its buttons:

| Button | Who |
|---|---|
| Portrait Manager | GM — see [Party portraits](Party-Portraits#portrait-manager-gm) |
| My portrait expressions | Players |
| Toggle GM palette | GM |
| Group check | GM, PF2e |
| Answer recall | GM, PF2e |

Other Rutz modules can add their own buttons here. **Shared notes window** and **Whisper window** sit under Foundry's token controls instead, so they are always one click away (see [Chat & table](Chat-and-Table)). The Discord voice link is in the **Discord Voice** settings tab ([Party portraits](Party-Portraits#discord-setup-gm)).

## HUD bar buttons
On PF2e the bar under the quick slots has, on the left: cover, and for the GM **Roll request** (bullhorn), **Group check** and **Answer recall** (brain). On the right: shared notes, expressions (characters), skills, and the time-declaration button when Rutz's PF2e Days is active.

## Roll request
*PF2e only.* The bullhorn button on the HUD bar (GM).
1. Pick a tab: **Saving Throws**, **Skills · Perception** or **Lore**.
2. Choose a roll and press **Add**. Each row can have its own DC (empty = the **Default DC**). Saves can be **Basic**.
3. The default DC starts at the level-based DC for the party's level. Change the level or the difficulty (Easy, Hard …) and press the arrow to put the new DC in.
4. Optional: **Secret**, a **Note (optional)**.
5. **Send** posts a card with clickable PF2e checks. The window stays open for the next request.

Sending with no rows sends the roll chosen in the drop-down. **Save as macro** makes a macro of the request; it goes into the GM palette if there is an empty cell.

**Lore tab**: choose a Lore from the characters' sheets, or type a name (e.g. Sailing Lore). Each Lore row can be made easier (GM Core: applicable −2, specific −5, exactly right −10). The character needs that Lore on their sheet to roll it.

## Group check
*PF2e only.* **Rutz Toolkit → Group check**, the group button on the HUD bar, or `game.pf2eKrHud.groupCheck()`.
- Set a **Title (optional)**, one or more **Skills** (Perception too), the DC (quick buttons: the party level's DC, Easy, Hard, Very hard), **Show DC**, who is **Taking part**, and the **Target** (empty: half the participants, rounded up). **Result text (optional)** is folded.
- **Start** posts a card. Each player rolls once for their own character from the skill buttons; the GM can pick a participant who hasn't rolled (**Roll for**) and roll for them.
- Points: critical success +2, success +1, failure 0, critical failure −1. The card shows the total against the target and every roll.
- It ends the moment the total reaches the target: **Full success** if every roll so far was a success or better, otherwise **Success**. When everyone has rolled, or the GM presses **End**, short of the target: **Failure** (total 0 or more) or **Critical failure**. Then only the result and its text stay on the card.
- With the DC hidden, PF2e's roll cards hide it too (unless the world always shows DCs). A GM must be connected to record the rolls.

## Answer recall
*PF2e only.* Builds the answer to a Recall Knowledge check.
- A Recall Knowledge check card has an **Answer recall** button (GM only) that opens the window with the target, the result and who rolled. Also: the brain button on the HUD bar (an NPC on the HUD is the creature), **Rutz Toolkit → Answer recall**, or `game.pf2eKrHud.recall()` (the selected token is the creature; the crosshair button takes it again).
- **Who recalls** lists the party's characters, whoever owns them (no party: the players' characters, else every character). Opened without a card, a selected party member is picked for you. **Has Dubious Knowledge** turns a plain failure into **Failure · Dubious**.
- Results: **Crit success** (everything about each topic), **Success** (one true line per topic), **Failure** ("Nothing comes to mind."), **Failure · Dubious** (one true and one false line per topic, in random order), **Crit failure** (one false line).
- Topics (several at once): Weakness, Resistance, Immunity, Weakest save, Strongest save, Ability, Attacks, Speed · senses. **Plausible**: **Close** draws false lines from the same family as the truth, **Any** from what fits this creature.
- Only the window shows ✔ True / ✘ False. Edit any line, or 🎲 **Draw again** for one line.
- **Whisper** sends it to that character's owners and the GMs; **Post to chat** makes it public. The card has only the text. Nothing is saved on the creature.

## GM palette
**Rutz Toolkit → Toggle GM palette**. A small grid of macros, effects and conditions that act on the **selected tokens**.
- Condition: click +1, right-click −1. Effect: click to add or remove. Macro: click to run.
- Press the lock to edit: drag to move, drop to add, right-click to remove. Only macros, effects and conditions can go in (effects and conditions are PF2e items, so other systems use macros).
- Size (3 × 2 up to 6 × 2) and opacity are settings. It becomes opaque when you hover over it.

## Clock and lighting
The chat clock shows the game date and time to everyone (see [Chat & table](Chat-and-Table#chat-clock-and-dice)). For the GM it also has buttons to move time back or forward by 1 day, 1 hour or 10 minutes. Click the date to set the time (Morning, Noon, Evening, Midnight, or a time and **Go**) and **Match this scene's lighting to the time**.

*Match scene lighting to the time* sets scene darkness by the time of day; *Darkness at midnight* is the darkest it gets. If PF2e's world clock has "Sync scene darkness" on, PF2e sets the lighting instead.

## Apply all damage (PF2e Toolbelt)
*PF2e only.* With PF2e Toolbelt's target helper, a damage card gets an **Apply all** button. It applies damage to every target by its save result: critical failure double, failure full, success half, critical success none. Targets that haven't rolled their save yet are left out and named. A 3-action Heal or Harm damages the creatures it hurts and heals the rest (**Apply all damage & healing**).

## Other GM tools
- **Combat XP** — [Combat at a glance](Combat-at-a-Glance#combat-xp-house-rule).
- **Fill empty slots** and NPC auto-fill — [Quick slots](Quick-Slots#automatic-filling).
- **Edit permissions (GM)** — [Permissions & locking](Permissions-and-Locking#edit-permissions-gm).
- **Turn Tracker** controls — [Combat at a glance](Combat-at-a-Glance#turn-tracker).
- **Polyglot languages** (Chat settings tab, when the Polyglot module is on) — pick which languages the chat's language list offers. Each language shows the PCs who know it.
- *Compendium Browser: Hide legacy* (PF2e) — hides pre-remaster entries in PF2e's compendium browser.
- **Diagnostics** — the GM also sees players' reports; **Ask players** gets everyone's state now. See [Chat & table](Chat-and-Table#diagnostics).

Next: [Chat & table](Chat-and-Table)
