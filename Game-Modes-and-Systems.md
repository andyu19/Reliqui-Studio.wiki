# Game Modes & Systems

Optional systems you switch on from **Home → ⚙ Game settings**. Each one writes its own section into
the project's scripts, so turning a system off leaves the rest of the game alone.

## 🐾 Follower Pokémon

The first Pokémon in your party walks behind the player — on foot, on the bike, while surfing or
diving, and through teleports.

Options: what happens when the Pokémon is fainted, whether the player can talk to it, and a switch
that hides it when you need it gone (cutscenes, indoors, wherever).

Sprites are copied into the project automatically the first time you enable it, so there is nothing
to install by hand.

## 👀 Visible overworld encounters

Wild Pokémon roam the map and you decide whether to approach, the way Let's Go and Legends Arceus
do it.

Per map you choose whether visible encounters **coexist** with random ones or **replace** them, and
globally you set how many spawn at once, how often they appear, how far they wander from their spawn
point, how long they stay before despawning, and whether they show up on water.

## 💀 Nuzlocke mode

A full ruleset, not just a reminder:

- **One capture per zone**, counted by map or by region, as you prefer.
- **Fainted Pokémon are gone for good.**
- **Mandatory nicknames** on capture.
- **Mandatory shiny captures** (a shiny always counts, even in a burnt zone).
- A **memorial list** of everything you lost.

Your own events can read and steer it: `pbNuzlocke?` to check whether the mode is on,
`pbNuzlockeBurnZone` and `pbNuzlockeFreeZone` to mark a zone as used or free it again (handy for
gift Pokémon and story events), and `pbNuzlockeGraveList` for the memorial.

## 📋 Pokédex tasks

Legends Arceus-style research objectives: *see*, *catch* or *evolve* a given species a number of
times, with an optional reward when the task completes. Tasks are defined per species and shown in
the Pokédex.

## 🌍 Regional forms per map

Part of the [forms system](Custom-Forms): list the map IDs where a species spawns already wearing a
form, and wild encounters there use it. That is all a regional variant needs — no Ruby handlers.

## 🛠 Quality of life

Small toggles, same settings screen:

- **Forget HM moves** like any other move.
- **Show EVs** button in the summary screen, with a one-click reset to 0.
- **PC boxes from the pause menu** (hidden in the Safari Zone and the bug-catching contest).
- **Silent autosave** while the player walks: at most once every N minutes, and only at safe moments
  — never mid-battle or mid-event. 0 turns it off. *(This is the game's autosave. The map editor has
  its own, separate one — see [Map Editor](Map-Editor).)*

## ⚔ Battle mechanics toggles

Turn Mega Evolution, Z-Moves, Dynamax or Terastallization off for the whole game with a checkbox:
the button disappears in battle for the player and for rivals alike.
