# Party portraits

## Seats
Six seats, three on each side of the map:

| Left | Right |
|---|---|
| PC1 · Top left | PC2 · Top right |
| PC3 · Middle left | PC4 · Middle right |
| PC5 · Bottom left | PC6 · Bottom right |

Each player's portrait is their **assigned character**, in user-list order. With the Discord voice link on and *Only people in the Discord voice room* ticked (default), only the players in the bot's voice room get a seat. If the bot is in no room, everyone shows.

The **GM portrait** (if the GM picked one) takes the last free seat — usually bottom right — while the GM is logged in. It never pushes a player out.

Portraits don't block the map: clicks go through to the canvas, except on your own portrait (Away) and, in combat, on every portrait (see below). On a short screen they shrink so they don't overlap.

## What a portrait shows
- The picture: the character's own **Portrait picture** if one is set (see [Expressions](#expressions)), else the actor portrait or the token art (*Portrait image source*). For actor portraits, a square transparent 512×512 image works best.
- The name and an **HP bar**: green, yellow at 50% or less, red at 25% or less. Temporary HP shows as an extra layer. Who sees the numbers: *Portrait HP numbers* (default: owners and GM only). The GM portrait has no bars.
- The portrait **lights up** while that player talks or chats. Others stay slightly grey (*Dim idle portraits*).
- **Speech bubbles** — a plain chat line shows next to the portrait for a few seconds (*Chat speech bubbles*). Rolls and item cards make no bubble. GM lines typed without a token show on the GM portrait.

## In combat
The portrait whose turn it is lights up and gets a ring. Click any portrait to move your view to that character's token. GM: Ctrl+click moves everyone's view.

## Away
Click your own portrait to mark yourself **Away**. Everyone sees the sign. Speaking or pressing a key clears it.

## Portrait manager (GM)
**Rutz Toolkit → Portrait Manager**, or the **Party Portraits** settings tab → **Assign PC seats (portrait manager)**.
- **Show party portraits to everyone**, **Chat speech bubbles** and **Only people in the Discord voice room**. The line below says who is shown right now.
- **Player characters** — one row per player. Click a picture to make it that player's character (Foundry's assigned character); the portrait follows it. **+** (*Pick from other characters*) shows characters the player doesn't own. The mask button opens that character's expressions.
- **GM portrait** — pick a character with **+**, or drop any world actor from the sidebar on the GM's row. The × turns it off, the mask button opens its expressions and framing. It is saved on the GM user, not as Foundry's assigned character, so the GM's rolls and macros don't change.
- If characters were fixed to seats in an older version, a note appears with **Clear them**.
- **Edit layout (drag · wheel to resize)** — drag portraits anywhere and resize them with the mouse wheel. Double-click a portrait to open its sheet. **Lock layout** (the same button) ends editing. **Default positions** puts them back.

A player can hide the portraits on their own screen only: *Hide portraits on my screen only*, or the key **Hide/show party portraits on my screen** (no key by default; set one in **Configure Controls**).

## Expressions
Open **Expressions · Token Images** from the mask button on the HUD bar, **Rutz Toolkit → My portrait expressions** (players), or the portrait manager (GM). Press **Save** at the bottom to keep changes.
- **Portrait picture** — a picture used only for the party portrait; the sheet's picture stays as it is. Empty: the usual picture. Expressions still win while one is on.
- **Portrait framing** — drag the preview to move the picture, wheel to zoom (0.3–4×). **Size** and **Turn** sliders, **Flip**, **Reset**. It applies to the expression pictures too.
- **Expressions** — pictures, each with a keyword (**Add an expression** for another row). Write **@keyword** in chat (e.g. `@smile`) to switch the portrait. `@default` goes back to the normal portrait. Sending only the keyword changes the expression without posting a message.

The same window has **Token Image Presets**: other token pictures (webm videos too) and sizes, up to 12. Only the saved presets are listed; **Add a token image** adds a row, × removes one. Switch them from the **Change token image · size** button on the token's right-click HUD. A preset with an **HP%** switches by itself when HP drops to that percentage or below.

## Voice highlighting
- **Foundry A/V** — if your table uses Foundry's own audio/video chat, the speaker lights up with no setup.
- **Discord** — needs a small bridge bot in your voice channel. It receives only Discord's "started / stopped speaking" signals; it never records or decodes anyone's voice. One GM's screen receives the signals and passes them to everyone, so players set up nothing.

A voice lights the portrait of that user's assigned character (the GM's: the GM portrait).

### Discord setup (GM)
The **Discord Voice** settings tab → **Open setup wizard**. The **Discord Voice Setup Wizard** has four steps:
1. **Setup type** — **On my PC (local hosting)** (Windows, one .bat file) or **On a server such as Oracle (pm2 + Caddy)**.
2. **Discord bot** — create a bot in the Discord Developer Portal, paste its token, invite it (View Channels · Connect), and copy the server ID and voice channel ID. The token only builds the files and is never saved in the world.
3. **Create files** — on a PC: save `start-voice-bridge.bat` inside the module folder and double-click it (it needs Node.js; the first run takes 1–2 minutes). Keep its window open during the session. On a server: run the SSH lines one at a time and add the Caddy lines shown.
4. **Check connection** — the status turns **Connected**.

Then link people with **Open link manager** (**Discord Voice Links**, also **Link Discord ↔ Foundry users** in the settings tab): ask each person to speak, find their ID under **Recent voice signals**, press **+** and pick the Foundry user.

- **Voice Channel** lists the channels the bot can see: listen in one, move, or **Leave**. **Follow the GM's room** moves the bot with the GM (the GM's Discord ID must be in the list).
- Rows can be grouped in team tabs (**Add team**); **This room = team's** opens the window on that team when the bot is in its room.
- Between sessions, press **Leave** to take the bot out of the channel.
- A module update can remove the bridge's `.env` and installed files. If the link stops after an update, run the wizard steps again.
- **Start over** clears the wizard entries, bridge address and connection key, and turns the voice link off. User links stay.

Next: [Quick slots](Quick-Slots)
