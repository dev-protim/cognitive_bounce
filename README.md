# Cognitive Bounce (Godot)

A 3D ball-and-paddle game that measures how fast people make decisions. It is based on the Hick–Hyman law: the more choices you have, the longer you need to react.

![The reaction panel during level 1](docs/reaction_panel.png)

Built by **Pranto Protim Roy** and **Jonayed Hossen Antor** for the course *Interactive Systems* (M.Sc. Applied Computer Science, Hochschule Schmalkalden, 2026).

## How it plays

1. Enter your name and keep the ball in play with the paddle.
2. After 20 seconds the game pauses and asks you to pick a colour.
3. The game records your reaction time and your choice, then you go on to the next level.

| Level | Colour choices | Ball speed |
|---|---|---|
| 1 | 5 | 10 |
| 2 | 9 | 11 |
| 3 | 12 | 12 |

![Gameplay](docs/gameplay.png)

## What we built

- **Levels as configuration:** each level is a `GameConfig` resource (`Configs/`), so a new one needs a new file, not new code.
- **Keyboard and touch:** the paddle works with keys on desktop and by dragging on a phone.
- **Telemetry:** paddle hits, misses, miss distance, reaction time and score are saved as an HTML report after each level.
- **Optional upload:** reports can also be sent to Google Drive through a Google Apps Script.

## What we found

In a small test, we compared playing while sitting, walking and talking. Reaction times were about 2.5 s sitting and 3.6–3.8 s walking, and reached 8.5 s while talking. They also rose with the number of choices, as the law predicts. The test was too small to draw general conclusions.

The details are in our [project report (PDF)](docs/ProjectReport.pdf).

## Run it

1. Install [Godot 4.4](https://godotengine.org/download/archive/) or later.
2. Import `project.godot` and press **F5**.

Reports are saved in Godot's user data folder under `results`.

To turn on the upload, copy `upload_config.example.cfg` to `upload_config.cfg` and enter your own script address and token. Git ignores that file. For exported builds, add `*.cfg` to the export's non-resource file filter. The token is then readable inside the build, so use one you can replace.

## Known issues

- On some phones, the paddle can move slightly outside the arena.
- The paddle does not get smaller in higher levels yet.

## Credits

Supervisor: Prof. Hartmut Seichter, PhD
