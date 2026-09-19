# FAQ

### The interface is in English, but my game's items/moves are in Spanish. Why?

They're two different things:

- The **tool's interface** is fully translated: English, Spanish, German, French, Portuguese and Italian (selector in the sidebar).
- The **game content** comes from the BES base engine (a Spanish Essentials edition): move names, item descriptions, system dialogue… That content belongs to *your game's data* — you can edit all of it from the tool (Pokédex, Data tabs, Scripts). For the dialogue and event texts of your own project there is a dedicated tab: see [Translating Your Game](Translating-Your-Game).

### Is my project still compatible with RPG Maker XP?

Yes. Reliqui Studio edits the real Essentials project files (PBS text files, `.rxdata`, scripts) with byte-for-byte verified round-trips — no proprietary formats. Just never have both RMXP and Reliqui Studio saving at the same time: close RMXP before saving here.

### Where are my projects and backups?

- Projects live in their own folders (shown in the Projects card on Home); the installer never touches them.
- Every save first writes a timestamped backup (rotating, last 30 per file) into the app's `backups` folder.
- The **Save version** button on Home creates a Git snapshot of the whole project you can roll back to.

### How do I share my game?

**Home → Export**: your Data and Graphics get encrypted into a `Game.rgssad` (nobody can casually open your maps or scripts) and packed as a ZIP — optionally as a Windows installer. The export is verified byte-for-byte automatically.

### Can I disable Mega Evolution / Dynamax / Z-Moves / Tera?

Yes — **Home → ⚙ Game settings → Battle mechanics**, one checkbox each. See [Game Settings](Game-Settings).

### Can I make my own regional variants?

Yes — **Pokédex → 🧬 Forms**, including maps where wild Pokémon spawn with the form. See [Custom Forms](Custom-Forms).

### How do I add a new autotile?

Copy its PNG into your project's `Graphics/Autotiles` folder, then open a map and press **🧱 Tileset**
in the palette: the new file appears in the seven autotile slots, with a preview. RPG Maker XP is not
needed. See [Map Editor](Map-Editor).

### I installed a plugin that adds species and the Pokédex doesn't show them

It does as of 1.2.1. Plugins that follow the standard Essentials convention
(`pokemon_base_<plugin>.txt` / `pokemon_forms_<plugin>.txt`, like the Generation 9 Pack) are merged
into the species list, and editing one of those species writes back to the file it came from. If your
species still don't appear, check that the files are in `PBS/` and named that way.

### Does the map editor autosave?

Only if you turn it on — it ships off. **Home → 💾 Map editor autosave**, then pick an interval. It
skips saving while you are mid-stroke and switches itself off if the map changed outside the Studio.
Do not confuse it with the game's own silent autosave, which is a feature *for players*
(⚙ Game settings → Quality of life).

### Does it run on Linux/macOS?

Not officially — the installer targets Windows 10/11 64-bit. The exported *games* run wherever mkxp-z runs, but the tool itself is Windows-only for now.

### I found a bug!

Open an [issue](https://github.com/andyu19/Reliqui-Studio/issues) with what you did, what happened, and a screenshot if possible.

### Can I support the project?

Reliqui Studio is free and always will be. If you'd like to chip in, there's a [Buy Me a Coffee](https://buymeacoffee.com/andyu19) page and a [PayPal donation link](https://www.paypal.com/donate/?hosted_button_id=2KM7ZRKDRW8C8) — same ones as the 💛 button inside the app.
