# Combat at a glance

*PF2e only. The Turn Tracker also works in other systems — see [Other systems](Other-Systems).*

## HP line
The character's name, land speed and HP (with temporary HP) sit above the quick slots, with the action pips beside them.

## Effects
Conditions and effects show as round icons above the HP bar. Helpful and harmful ones have different colours.
- A ring and a short label show the time left (*Show effect time left*).
- Hover for a card: time left, total, when it ends, and **Needs Sustain** when that applies. The card has **Edit effect** and **Send to chat**.
- **Click** a condition: +1. **Right-click**: −1. Effects with a counter work the same way.
- **Right-click** a plain effect: remove it. **Shift+click**: remove it completely, whatever its value.

When there are many icons, *When there are many effects* decides how they wrap. They never make the quick slots wider.

## Action pips
Three pips for your three actions, and a fourth for an extra action (quickened and the like). Pips lost to slowed or stunned are marked.

The pips are **For reference — never blocks an action**: nothing is refused because of them. They count by themselves:
- With **pf2e-auto-action-tracker** active, they read its log.
- Otherwise they count from chat: Strike rolls, checks made by an action, and anything used from a quick slot. A spell or feat card that is only posted to chat doesn't count.

Fix the count by hand:
- **Click** a pip: use the next action. **Right-click**: undo one.
- **Shift+click**: grant or take back the extra action.
- The undo button takes back one action; **right-click** it to undo the whole turn.

In combat a **reaction** pip (↩) sits next to them (*Show reaction next to the action pips*). Click to use it, right-click to undo. It comes back when your turn starts.

## Saves, Perception, AC, spell DC
The bar under the slots shows **AC**, **Fortitude**, **Reflex**, **Will** and **Perception**.
- Click a save or Perception to roll it.
- With *Post a DC card with saving throws* on, a save also posts a card with its DC (10 + modifier), so someone else can roll against it.
- **Spell DC** (spellcasters) posts a **Saving throw requested** card with Fortitude, Reflex and Will buttons at that DC.

## Skills window
The list button on the right of the bar opens **Skills**: every skill and its actions.
- Click a skill name for a plain check, or an action to use it. Hover for the full description.
- Chips under an action pick its variant, or the 2nd/3rd attack for attack actions.
- **Hide untrained actions** hides actions you aren't trained for.
- **Follow the Expert** (exploration) turns its effect on and off at the top.
- **Lore Skills**: choose one of the character's Lores and press **Roll**.

## Cover
The shield button on the left of the bar (also on the token's right-click HUD) sets cover:

| Level | When | Bonus |
|---|---|---|
| Lesser cover | Another creature is in the way · no action | +1 AC |
| Cover | Take Cover behind a wall, rock or tree · 1 action | +2 AC, Reflex vs area, Stealth |
| Greater cover | Take Cover while you already have cover · 1 action | +4 AC, Reflex vs area, Stealth |

It suggests a level from what is next to the token. Cover ends by itself after a number of rounds, when the token moves, or when the character uses an attack action (each a setting), and when it falls unconscious. **End cover** removes it by hand.

## Higher ground (house rule)
With *Ranged attacks from higher up* on, a ranged attack from above the target gets a circumstance bonus (default +1 per 10 ft, at most +2). It needs a targeted token and shows in the roll's breakdown. *Shooting up: the same as a penalty* adds the reverse.

## Turn Tracker
A row of portraits at the top of the screen during combat: whose turn it is, who is next, the round and initiative.
- Back-to-back copies of the same enemy fold into one portrait (×n). If the row is too long, a **+n** chip opens the rest.
- Point at a portrait and press Foundry's **Target** key (T unless you changed it) to target that token; Shift+T adds it to your targets, as on the map. A folded group targets its first visible member.
- On your turn, **End Turn** (or **End my turn**) ends it. While one of your combatants has no initiative, **Roll my initiative** appears.
- GM: **Previous turn**, **Next turn**, **Roll all initiative (no dialog)**, **Roll NPC initiative only (no dialog)**, **Begin combat**, **End combat**, and **Combat XP** (★, when [Combat XP](#combat-xp-house-rule) is on). Right-click a portrait to adjust initiative, mark defeated, or hide it from players.
- *Turn marker (under tokens)* draws rings under the current and next token (off while Combat Booster is active).
- The tracker hides itself when Carousel Combat Tracker is active.

## Reaction alerts
When something can set off a reaction — an enemy moves within reach, you are targeted, you take damage, an ally is hurt, you attempt a save — that character's player and the GM get a **Reaction Opportunity** card (and a small pop-up). Pick the reaction or **Don't react**. Using it posts "X used Y" and can roll the Strike.

**Shield Block, Intercept Attack and the champion's reactions** (Retributive Strike, Glimpse of Redemption, Liberating Step, Flash of Grandeur, Selfish Shield) are asked as soon as a targeted damage roll appears, before anyone applies it (*Ask at the damage roll*, on by default):
- The card shows who hits whom and the expected damage after resistances, weaknesses and immunities, e.g. "Goblin → Mary · would take 9". Nobody is asked when it would be 0.
- Your answer is kept as **ready**. When the damage is applied as usual, it is folded in: Shield Block blocks with the shield, Intercept Attack moves the damage to the guardian, the champion reactions give resistance. Retributive Strike rolls its Strike when you pick it.
- The reaction is spent only when it really applies. With no damage, or if nobody applies it by the next turn, the card closes and the reaction is kept. A ready answer unused for 10 minutes is dropped.
- Picked after the damage was already applied (or with the setting off, or for rolls without targets): it is fixed in place — HP given back, the shield takes its part, the guardian takes the damage — with one line in chat. Dying and similar conditions are left for you to clear.

Each character's rules: the **Reaction Settings** window — **Who should be asked?**, **Extra reactions per round**, and the triggers for each reaction. Recognized reactions come with their triggers filled in. Open it from the module's settings: select the token, then **Character HUD** tab → **Reaction settings (selected character)**.

## Sustain reminder
Casting a sustained spell puts a small **Sustain: spell** effect on the caster. At the start of their turn a card asks per spell: **Sustain** (marks 1 action on the pips) or **End** (removes the spell's effects).

## Contingency
After **Rest for the Night**, a character with Contingency is asked whether to set it for the day: the rank, the companion spell and the trigger. It becomes a reaction on the character. A typed trigger isn't watched; use **Fire now** on the ready card.

## Combat XP (house rule)
For dynamic-level games. Off by default: turn on *Combat XP (dynamic level)* in the **Turn Tracker** settings tab.

When combat starts the GM gets the **Combat XP** window (also the ★ button on the Turn Tracker).
- **Cap per PC** × the PCs = the reference line. It starts at the **Default cap** (0 = the PF2e encounter XP); **PF2e** puts in the encounter's value. XP may go past the line (shown as "+N over").
- PCs earn XP as they act, and "+5 XP" floats over their token (and over their standee in Rutz's Tactics View):
  - **Action** (5): a Strike, spell attack, or skill or Perception action that doesn't fail (a hero-point reroll that succeeds counts), something used from the HUD, a spell really cast (not one only posted to chat), **Sustain** on the sustain card, an action or feat card with an action cost, or a reaction — at most 4 a turn. Free actions don't count.
  - **Critical** (+5): your critical success, or an enemy critically failing a save against you.
  - **Support** (+5, once a turn): a successful Aid, raising another PC's HP on your turn, putting an effect on another PC, using something with the healing trait, a guardian action or reaction, a champion reaction.
  - **Final blow** (+20): the last PC to roll damage at an enemy that drops to 0 HP.
- Each PC's row has a total (hover for the breakdown) and −/+ buttons. **Log** lists every award by round; pick a character to see only theirs.
- **XP per event** (folded) changes the amounts. **Share what is left** (on by default): at the end, what is left under the cap is shared equally, with any odd XP going to those who earned least.
- When combat ends, **Award XP** opens with everyone's XP filled in. Change it, untick someone, use **Everyone N XP** or **Up to level L**, then **Award**: the XP goes onto the sheets with a table in chat. Outside combat, the macro `game.pf2eKrHud.xp()` opens **Award XP**.

Only the main GM's screen records XP; another GM sees the window read-only.

Next: [Permissions & locking](Permissions-and-Locking)
