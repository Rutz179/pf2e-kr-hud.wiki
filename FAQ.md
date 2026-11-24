# FAQ

**The HUD doesn't appear.**
Select a token you own. Players with nothing selected see their assigned character. Check that *Show character HUD* is on.

**My number keys don't run Foundry macros any more.**
*Hide Foundry's macro bar* is on by default, so the digits belong to the quick slots. Turn it off and the keys go to Foundry's macro bar while no HUD is showing.

**Shift+1 (or Alt+1) does nothing.**
Row 2 and row 3 keys only work while that many rows are shown. Click the rows button or change *Quickslot rows*.

**I can't put anything on my quick slots.**
The bar starts locked — click the lock on the left first. If the lock is greyed out, you don't have edit permission: only the GM, the player whose assigned character it is, and users the GM ticks can edit. See [Permissions & locking](Permissions-and-Locking).

**"Only items this character has can go on a slot."**
Items must come from the same character's sheet. Effects are the exception: they can come from any compendium.

**A slot is grey.**
It can't be used right now — used up, not carried, the weapon isn't held, or the spell isn't prepared today. It lights up again when that changes.

**Does it work outside Pathfinder 2e?**
Yes, with a lighter HUD in D&D 5e, Dragonbane, Daggerheart, AGE System and other systems. PF2e-only features are switched off there. See [Other systems](Other-Systems).

**The action pips are wrong.**
They are for reference and never block anything. Without pf2e-auto-action-tracker they count only clear cases from chat; a spell card only posted to chat doesn't count. Click a pip to add an action, right-click to undo.

**PF2e's effects panel at the top right is gone.**
*Hide PF2e's effects panel* is on by default. Effects show above the HUD's HP bar instead.

**The chat card listing conditions each turn stopped.**
PF2e only: the module turns that PF2e setting off once, when a GM first loads the world. Turn it back on in PF2e's settings; the module won't change it again.

**No party portraits.**
The GM must turn on *Show party portraits (everyone)*, and a scene must be open. Check *Hide portraits on my screen only*. Each portrait is a player's assigned character, so assign characters to users (or click one in the portrait manager). With *Only people in the Discord voice room* on, only players in the bot's voice room show.

**My portrait doesn't light up when I talk on Discord.**
The bridge must be running and **Connected** on the GM's side, and your Discord ID must be linked to your Foundry user in **Discord Voice Links**. Your voice lights the portrait of your assigned character. Foundry A/V needs no setup.

**Does the Discord bot record our voices?**
No. It receives only "started / stopped speaking" signals.

**The voice link stopped after a module update.**
An update can remove the bridge's `.env` and installed files. Run the setup wizard steps again.

**There's no Turn Tracker at the top.**
It hides itself when Carousel Combat Tracker is active. Otherwise check *Turn Tracker (top of screen)*.

**Where did the reaction settings button go?**
Select the token, open the module's settings, **Character HUD** tab → **Reaction settings (selected character)**. (A macro works too: `game.pf2eKrHud.openReactionConfig()`.)

**Do I still need pf2e-sustain-reminder or Less Chat?**
*Sustain reminder* does the job of pf2e-sustain-reminder. *Trim chat cards* does the job of Less Chat; use one of the two, not both.

**Bugs and questions:** [Issues](https://github.com/Rutz179/pf2e-kr-hud/issues) · [Discord](https://discord.gg/bB7Ca666Bv)

Next: [Home](Home)
