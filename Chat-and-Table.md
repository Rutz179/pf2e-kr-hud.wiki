# Chat & table

## Chat clock and dice
*Chat clock and dice* puts two things on the chat:
- **Clock** above the chat log: the game date and time. *Chat clock: calendar* picks the calendar: **Auto** (PF2e: the era set in PF2e's world clock; other systems: Foundry's calendar, the one the system or a module set), **Foundry calendar**, **Golarion** or **Earth (Gregorian)**. *Chat clock: 12-hour (AM/PM)* switches between 3:05 PM and 15:05.
- **Dice bar** above the chat input: d4, d6, d8, d10, d12, d20 and d%. Shift+click rolls two. On PF2e the **5** and **11** buttons roll a flat check against DC 5 (concealed etc.) or DC 11 (hidden etc.) and say success or failure.

## Whispers
The **Whisper window** button under Foundry's token controls (left). One tab per person, so you can keep several private talks open. Type and press Enter to send. The GM sees online players only, or offline players too (past conversations).

*Whisper scope* (world) decides who players can whisper:
- **GM only (default)** — a player who whispers another player also sends it to the GM.
- **Players too — the GM always sees them**
- **Players too — without the GM**

This applies to whispers typed with `/w` too.

## Shared notes
The **Shared notes window** button under Foundry's token controls, or the book button on the right of the HUD bar. A notepad everyone at the table can read and write.
- Enter posts, Shift+Enter starts a new line. Right-click an entry to edit it. Only the GM can edit other people's entries.
- An unsent draft survives a reload.
- *Gather shared notes in a journal* keeps the notes in a journal entry as you go — one per session (a pause of 8+ hours starts the next), one for everything, or off (then **Export to a journal entry** makes one each time). Clearing the chat log doesn't remove them.
- **Copy all** copies the notes to the clipboard.

## Chat messages
- *Edit sent chat lines* — right-click your own typed line → **Edit message**, or click the small pen that shows on hover. Enter saves, Shift+Enter adds a line, Esc cancels. The line is marked "(edited)". Rolls and cards can't be edited. The GM can edit anyone's typed line.
- *Group chat messages* — lines from the same speaker within a few minutes merge into one block.
- *Tidy chat portraits (round tokens for NPCs)* — NPCs with a token ring show as round tokens in chat.
- *Chat font*, *Chat font size (px)*, *Chat sidebar width (px)* and *Hide the chat input's formatting toolbar* change how the chat looks.

## Typing indicator
*Typing indicator* shows who is typing above the chat input. *Show the GM's typing too* shows the GM's typing to players. It replaces Cautious Gamemaster's Pack's version.

## Long sessions
- *Trim chat cards (less lag in long sessions)* — only the newest cards stay on the page (*Chat cards kept on the page*, default 80). Older cards come back as you scroll up. The messages themselves are not deleted. Use this or the Less Chat module, not both.
- *↓ button to the latest message* — a small button in the chat corner while you are scrolled up.

## Token tooltip
Rest the mouse on a token:
- **Distance** from your token (*Show distance on token hover*: always, only in encounters, or never — then PF2e's own label is used).
- **Health status** for tokens whose HP you can't see (usually NPCs): only a rough label such as "Lightly hurt", in a colour that darkens as HP falls. The labels and their HP percentages are settings. "Unharmed" shows only in encounters by default.

## Other helpers
- *Players list* — Foundry's connected-players box folds into a small icon. Click it to peek.
- *Minimize button on windows* — a minimize button in every window's title bar.

## Diagnostics
The **Diagnostics** settings tab → **Open diagnostics** lists problems on this computer this session, by module, with what to do: lost map graphics (WebGL), too many graphics canvases, missing files, errors, roll cards stuck hidden. **Copy report** copies it for Discord or an issue.
- *Problem alerts* warns at once when the map's graphics are lost.
- *Bring out stuck roll cards* shows roll cards still hidden after 9 seconds.
- *Let go of abandoned graphics canvases* frees canvases other modules left behind.

Next: [Other systems](Other-Systems)
