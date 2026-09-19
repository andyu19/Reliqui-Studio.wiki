# Quests

The **Data → 🧭 Quests** tab builds the quest log that players open from the pause menu, so you stop
tracking "is this quest active" with a wall of switches.

## Anatomy of a quest

- **ID** — the short name your events use to refer to the quest. This is the one thing you type into
  event scripts, so keep it stable once the quest is live.
- **Name and description** — what the player reads in the log.
- **Stages, in order** — the steps of the quest. The log shows the player the stage they are on;
  earlier ones read as done.

## From your events

A quest moves forward from your own events — start it, advance it to a stage, finish it — using the
quest's ID. The point is that the log, the ordering and the pause-menu screen are already built: an
event only has to say which quest and which stage.

## Hiding the log until you're ready

The whole quest journal sits behind a switch. While that switch is off the menu entry doesn't exist,
so you can ship a build with half-written quests and nobody sees them. Turn it on when the feature
is ready.

## Tips

- Give each quest an ID you can read at a glance (`museum_theft`, not `q07`).
- Write the stages as what the *player* has to do next, not as internal flags.
- The project **health check** (Home) flags quests referenced from events that no longer exist.
