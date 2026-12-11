# Porting the mod to BioShock: Legacy Edition (Steam update of 2026-12-10)

## What in the agent depends on the exe build
The agent tells builds apart by module size (`BUILDS` in agent.js). On an unknown size it now says so plainly
(agent 2026-12-11.1) and turns most things off. Per build it needs:

| Item | Old Steam 1.0.127355 | How the probe finds it on a new exe |
|---|---|---|
| Name table (GNames) | module+0x13904EC | by contents ("None", "ByteProperty") |
| Object table (GObjects) | module+0x139042C | by contents (objects whose class's class is "Class") |
| Object/class field offsets | name 0x28, class 0x30, super 0x40, children 0x5C, next 0x44, prop offset 0x74 | learned from Quest's declared fields |
| Level-tick hook | module+0x53D850 | byte signature (already in agent) |
| Engine global, vtable, Exec | 0x1375368, 0xE0DFF4, 0x4C5970 | GameEngine object in the object table -> vtable, pointer scan, FExec slot 0 |
| ProcessEvent | 0x736070 | `sub esp,0x400` prologue scan + events() live |
| Station menu (BeginWeaponUpgradeInteraction) | 0x1dbf70 | its UFunction's native body (+0xC0) |
| HUD redraw, bathysphere UI natives | by name already | nothing to port |
| Actor/Controller/Pawn/HUD field offsets | 0xF8, 0x450, 0x590, 0x71C, 0x470, Health 0x57C | by property name |
| Pawn EVE/dollars/ADAM | 0xAF8/0xAEC/0xAF4 | listed by property name to compare |
| level, loading, inGame, fontainePhase (LiveSplit paths) | 0x1386004, 0x1356680, 0x1356620 chain, 0x1356200 chain | predicted by the data shift; loadWatch() confirms loading/level. inGame and fontainePhase chains need more work (or a static diff of the two exes) |

## Riskiest pieces
- fontainePhase (the goal): a pointer chain from the autosplitter. If it can't be found again, switch goal detection to
  the GameFinished script event (version-independent).
- Bathysphere menu (patch changed its thumbstick handling) and journal/diary reading: retest once the build entry works.
- New Newspaper/Journal collectibles: port() lists their classes; possible future checks.

## Faster route if available
With both exes (new one from the game folder, old one via Steam console `download_depot 409710 409711 <old manifest>`
or a beta branch), every address can be matched statically, including the pointer chains.
