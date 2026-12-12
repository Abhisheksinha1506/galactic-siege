# Galactic Siege — Tribute

![Concept art: Laser, cannon and frost turrets hold four glowing lanes against a tide of invading ships.](docs/concept-art.svg)

## Overview

Galactic Siege is a Nintendo DS game preserved as a single ROM —
GS0.7.756.nds, about 4.2 MB — whose filename carries version
0.7.756, marking it as a prototype-stage build. The space and
combat implied by the title, plus the word "siege", suggest
wave-defense or assault gameplay, but the generated archive
documentation confirms nothing else: no controls, characters,
items, levels, or win conditions are known.

This project is a fan tribute that interprets "siege" as a
lane-based tower defense: waves of invading ships cross four
lanes toward your base while you spend kill-earned credits on
turrets. It is an original invention, not a recreation.

## Features

- **Lane siege defense** — enemies spawn at the left edge and
  march right along four lanes toward your base.
- **Three turret types** — laser (cheap, fast fire), cannon
  (slow, area splash), and frost (slows enemies it hits).
- **Credit economy** — every kill pays a bounty; you start with
  $120 and must out-earn the waves.
- **Placement rules** — turrets go only in the build zone,
  spaced apart and clear of the lanes; invalid clicks explain
  why.
- **Escalating waves** — eight waves mixing drones, fighters,
  capital ships, and swarms with HP scaling per wave.
- **Base integrity** — 20 hit points; enemies that reach the
  base chew through it, and zero means game over.
- **Score and kill tracking** — bounties double as score.

## How to Play / Controls

- **Keys 1, 2, 3** — select laser, cannon, or frost turret
- **Click the top-right buttons** — same selection by mouse
- **Click the build zone** — place the selected turret
- **Mouse** — hover shows the selected turret's range ring
- **ENTER** — start or restart

## Getting Started

Open `game/index.html` in a modern browser — no build step, no
dependencies. The simulation is DOM-free:
`node game/tests/smoke.js` verifies placement rules, wave
spawning, kills, and both end states headlessly.

## Game Content

The starfield backdrop scrolls slowly while four dashed lanes
cross the screen. Drones are fast and weak, fighters tankier,
capital ships slow and dense, and swarms arrive in numbers.
Frost turrets slow anything they tag, cannons splash clusters,
and lasers shred single targets cheaply. Because placement is
permanent, early game is about coverage — late game is about
focus fire on capitals before they breach.

## Project Structure

```
game/
  index.html        — canvas shell
  js/data.js        — lanes, base, turrets, enemies, waves
  js/sim.js         — waves, targeting, projectiles, economy
  js/render.js      — starfield, lanes, entities, HUD
  js/game.js        — selection + placement input, menus
  tests/smoke.js    — 14-check headless suite
docs/               — build plan, known issues, playtest notes
wiki/               — design documentation pages
```

## Roadmap / Known Issues

One subtlety worth knowing: enemy projectiles do not exist — this
is a pure defense sim where only your turrets shoot, which keeps
the balance question on placement rather than dodging. Bases take
damage per enemy type (swarm 1, fighter 1, capital 3), so letting
a capital through hurts three times a drone.

Balance notes from the smoke suite: the opening $120 comfortably
buys two lasers or one cannon plus a laser, which is enough to
survive wave one while establishing the kill economy. Wave HP
scales fifteen percent per wave, so late capitals need focused
fire — the frost cannon combo handles that. The seven-second
intermission between waves is the only breathing room for
repositioning strategy, since placement cannot be undone.

Known gaps: the original ROM is opaque — tower defense is one of
two plausible readings (the other being an assault shooter).
There are no upgrades or refunds; wave compositions are
randomized rather than fixed; enemies choose lanes at random.
Future work could add sell/upgrade, hero units, boss waves,
multiple maps, and the assault mode the title might actually
have been.

## Background

GS0.7.756 is exactly the kind of artifact the preservation
scene exists for: a mid-development DS ROM with a evocative
title and nothing else. "Siege" is the only story it tells —
and this tribute runs with it.

## Credits

Fan tribute created by the game-factory pipeline. Galactic
Siege and all related marks remain the property of their
respective owners. No original assets are distributed.

## Disclaimer

This is an unofficial fan-made tribute for preservation and
educational purposes. It is not affiliated with the original
developers or publishers. All trademarks belong to their owners.

## License

MIT License — see LICENSE.
