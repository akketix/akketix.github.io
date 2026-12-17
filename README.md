# dkinf — play the game

The playable build of a deterministic Dungeon Keeper homage: a browser game where a recorded
`.session.json` **is** the match, and a replay reproduces every tick hash byte-for-byte.

**Source is private.** This repository holds only the compiled build, published so the game can be played
from a browser: https://akketix.github.io/

What is here: campaign (9 missions), skirmish, Crucible, Survival, the map editor, and the tutorial.
Netplay needs the local relay and is not available on this host.

Rebuild: `npm run build` in the source repo, then copy `dist/` here.
