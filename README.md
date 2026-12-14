# Starbase Sim

A real-time 3D simulation of a Starbase-style orbital launch site, shipped as a
**single self-contained HTML file** — no build step, no dependencies, no server
required.

**Purpose:** purely educational. It shows how a rocket base like Elon Musk's
Starbase works — the launch pad, the integration tower, the tank farm, and the
full vehicle turnaround from rollout to launch and recovery.

**Play:** open `index.html` in any modern browser. That's it.

## Features

- Full mission campaign — rollout, stacking, fueling, ignition, ascent, booster
  catch and re-stack, simulated in continuous phases
- Broadcast-style auto camera — a director cuts between shots framed like real
  launch coverage; manual control disengages it, idle brings it back
- Free flight — WASD flies where you look (gaze-fly), Q/E rise and sink,
  Shift boosts speed
- Procedural sound with speed-of-sound propagation delay and distance falloff —
  you see ignition before the thunder rolls in
- Cryo frost builds on the vehicle during fueling and sheds on ascent
- Distance-aware camera shake, collapsible UI, persistent fold state

## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit camera |
| W / A / S / D or arrows | Fly (follows your gaze) |
| Q / E | Sink / rise |
| Shift | 2.5x speed boost |
| L | Launch |
| H | Hide / show interface |
| 1-6 | Camera perspectives |
| Click panel / section headers | Fold, unfold |

## Known deviations

This is a diorama, not a survey. Deliberate simplifications, also noted
in-app under **Status → About this model**:

- **Site layout** is compressed versus the real 1:1 Starbase footprint.
- **Gulf of Mexico** sits *north* of the site (behind the pad); in reality it
  lies *east* of Starbase. Rotating it would mean rebuilding the procedural
  shoreline, so it is documented instead.
- **Phase durations** are compressed — fueling, hauls and stacking run on a
  few simulated minutes instead of real-world hours, so a full turnaround
  stays watchable in one sitting.

## Publishing on GitHub Pages

The whole app is one file. Push this repository and enable
**Settings → Pages → Deploy from a branch → `main` / (root)** —
the site is live at `https://<username>.github.io/starbase-sim/`.

## Fair notice

Fan-made simulation inspired by Starbase. Not affiliated with, sponsored by,
or endorsed by SpaceX.
