# RAINLINE: a night drift-rally game made entirely by an AI (MiniMax M4)

**Play in your browser: https://kostikoneuro.github.io/rainline-play/**
**Windows version: [Releases](https://github.com/KostiKoNeuro/rainline-play/releases/latest) (RAINLINE-v2-windows-x64.zip, 150 MB)**

SHA-256 of the zip: `75f86b00bc96e77e771654964bad1dac042978ba7727eadb9d1041cd5d4e3b13`

![Title screen](media/01-title.jpg)

RAINLINE is a 3D arcade drift-racing game on a neon street circuit in a rain-soaked port city
(**Kessel Loop**, 1.56 km). Four cars, four game modes, a storm that rolls over the city during
the race, and a seven-track soundtrack. It runs in a browser (WebGL 2) and as a Windows
program. Made with the Godot 4.7.2 engine.

| | |
|---|---|
| ![Mode select](media/02-mode-select.jpg) | ![Garage](media/03-garage.jpg) |
| ![Rain](media/04-race-rain.jpg) | ![Storm](media/05-storm.jpg) |
| ![Drift Trial](media/06-drift-trial.jpg) | ![Elimination](media/07-elimination.jpg) |

The screenshots are frames from clips in which the game drives itself (the demo mode), so the
badge "DEMO / SELF-DRIVING" is in the corner; when you play, it is not there.

## Who made it

**All of the game was made by MiniMax M4**, an AI model, working on its own in a programming
agent (MiniMax Code and, earlier, Claude Code as the harness), without a human writing code.
The human, the author of the YouTube channel "Ботанутый Костя", gave the task, tested the first version
and wrote six notes ("the controls are too hard", "no icon", "no fullscreen", "no real music",
"the interface is not like a real game", "make several modes"); the model did the rest and
checked its own work by running the game, taking screenshots and playing it with a bot. It
asked no questions during the work.

- **Version 1** (4-5 December 2026): about 13.5 hours of model work: the city, the rain, the
  wet road, the drift, the garage, the race with three rivals, the sunrise finale, a trailer.
- **Version 2** (5-6 December 2026): about 14 hours in seven steps, listed below. Every step was
  one prompt; the prompts are in [`prompts/`](prompts/), and the model's own log of what it
  changed, with numbers, is in [`notes/V2_NOTES.md`](notes/V2_NOTES.md).

| Step | What the model did | Time |
|---|---|---|
| 1 | New arcade handling model with three assist levels and nitro, borderless fullscreen, a bot that plays the game to test it (top speed 125 -> 213 km/h, spins 49 -> 0, wall hits 37 -> 0) | 121 min |
| 2 | Four new car models with textures, clear-coat paint, glass, lights, number plates and four liveries each, a garage with a turntable | 77 min |
| 3 | App icon and logo drawn in code, studio sting, title screen, animated menus, loading screen, race-start fly-by, results podium, pause menu, new HUD | 94 + 47 min |
| 4 | A seven-track soundtrack with loops, crossfades, a race playlist, volume sliders | 102 min |
| 5 | Three new modes (Time Attack with a ghost, Drift Trial, Elimination), a mode select screen, saved records | 148 min |
| 6 | The storm, bug fixes, performance work (113 fps at High in 1080p on a mid-range card), the Windows and web builds | 169 min |
| 7 | A 72-second trailer cut in code to the music, and a before/after video | 80 min |

Everything in the game except the car models and the music was made in code by the model:
the city, the track, the shaders, the HUD, the menus, the logo and icon, the liveries and every
sound effect.

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Steer | A / D or arrows | left stick, d-pad |
| Throttle / brake (reverse) | W / S or Up / Down | RT / LT |
| Handbrake (with steering it starts a drift) | Space | A, X or RB |
| Nitro (fills while you drift) | Shift or N | LB |
| Put the car back on the road | R | Y |
| Camera: chase / far / bonnet | C | Back or B |
| Pause | Esc or P | Start |
| Fullscreen / window | Alt+Enter | |
| Quit (desktop) | F10 | |

Menus work with the mouse, the keyboard and a gamepad. In the garage: A / D changes the car,
W / S the paint, Q / E the livery. In the settings you choose graphics (Low / Medium / High),
the assist level (**Arcade** is the default, **Sport**, **Pro**), volume sliders, laps and rivals.

Hold the throttle on a straight to reach top speed. Start a drift with the handbrake while
turning, steer into it to hold the angle, and let go to straighten out.

## Game modes

- **Circuit Race**: you and three rivals, 1-5 laps, the night turns to sunrise on the final lap.
- **Time Attack**: you alone against the clock and the ghost of your best lap, with split times
  at the three checkpoints.
- **Drift Trial**: two laps, 11 named drift zones with multipliers from x2 to x5, a chain that
  raises every bank, bronze / silver / gold medals at 50,000 / 150,000 / 300,000.
- **Elimination**: four cars, three laps; every time the leader crosses the line, the last car
  is out.

Each mode saves its own best results on your computer (in the browser version, in the browser).

## The storm

During a race one weather front passes over the city: steady rain, then a downpour with
lightning and thunder, a soaked road with less grip (down to 84%), and a break before sunrise.
The HUD shows the weather and the grip that is left.

## Soundtrack

Seven instrumental tracks: Neon Rain (title), Midnight Garage (menus and garage), Kessel Straight,
Harbour Burn, Wet Asphalt, Tunnel Vision (the race playlist) and Checkered Dawn (results). They
were generated for the game; the model wrote the prompts, which are all in
[`prompts/soundtrack-prompts.md`](prompts/soundtrack-prompts.md). A race shows the name of the
track on screen.

## Requirements and known problems

- **Browser version**: a current Chrome or Edge with WebGL 2 (Firefox and Safari were not tested), a keyboard (a gamepad
  also works), about 100 MB to download (the first load takes from about 7 seconds on a free machine to over a minute on a busy one; the game is built in the browser's single thread). There is no touch
  control, so it does not work on phones. It uses lighter car models and effects than the Windows
  version.
- **Windows version**: Windows 11 (tested; 10 should work), 64-bit, a graphics card with Vulkan support. The program
  is not code-signed, so Windows SmartScreen may warn: choose "More info", then "Run anyway".
- Nobody has driven it by hand except the model's bot and its tests: the handling and the grip
  in the rain were tuned with the autopilot, so tell us if it feels wrong.
- The music was never listened to by the model or the reviewer; its volume balance was set by
  measurement.
- The web version was tested in Chrome on one machine (about 80 fps; the browser version was once
  seen to hang after the title screen and not reproduced); Firefox, Safari and phones were not
  tried.
- One circuit only; the storm always follows the same pattern; the medals of the Drift Trial were
  set by the model by eye.

## Licences and credits

| Part | Origin | Terms |
|---|---|---|
| Game code, menus, shaders, logo, icon, liveries, sound effects | Written by MiniMax M4 for this project | MIT licence (see [`LICENSE`](LICENSE)). **The source code is kept in a separate private repository; this one holds the playable builds, the prompts and the notes** |
| Car models (4) | Generated with **Tripo** (text-to-3D, tripo3d.ai) from the model's text descriptions, on the author's paid account | Under Tripo's Terms of User Agreement (version of 13 November 2026, section 5.2.2): content generated on a paid plan belongs to the user, who may use, distribute and use it commercially; Tripo does not require attribution for it. Tripo may embed invisible AI-generation marks in the files; we did not remove any. The models are AI-generated and may not be eligible for copyright protection in some countries |
| Music (7 tracks) | Generated with **Suno** through the CometAPI gateway, prompts in `prompts/soundtrack-prompts.md` | Subject to Suno's terms for the account used through CometAPI; check them before reusing the tracks outside this game |
| Web interface font | Rajdhani (Indian Type Foundry) | SIL Open Font License 1.1 |
| Engine | [Godot Engine](https://godotengine.org) 4.7.2 | MIT licence; the engine's licence texts are inside the program. Made with Godot Engine |

All sponsor names and brands in the game (VESPERA, NOVA FUEL, KESSEL TYRES, HALO AUDIO, ORBIT OIL,
the shop signs and the city) are invented; no real brand appears.

## По-русски

RAINLINE: аркадная ночная гонка с дрифтом, целиком сделанная ИИ-моделью MiniMax M4: код, меню,
логотип, режимы, шторм, трейлер. Люди только поставили задачу и написали шесть замечаний.
Играть в браузере: ссылка вверху. Windows: архив в Releases (распаковать, запустить RAINLINE.exe).
Управление: WASD или стрелки, Пробел ручник (старт дрифта), Shift нитро, R вернуть на дорогу,
C камера, Esc пауза, Alt+Enter окно. Режимы: заезд, Time Attack с призраком, Drift Trial,
Elimination. Честно: руками игру ещё никто не проходил, кроме тестового бота модели.
