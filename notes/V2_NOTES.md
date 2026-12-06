# RAINLINE version 2 — build notes

One section per step. Version 1 is archived; from here on the project is changed in place.
Each section says what changed, why, the numbers, and the problems that came up.

---

## Step 1 — Arcade handling, fullscreen (5 December 2026)

The player's verdict on version 1: "the controls are extremely hard, you can't drive fast, the
drift is completely uncontrollable" and "it doesn't open fullscreen, I can see the Windows
taskbar". This step is about how the car feels to drive.

### What changed

- **The handling model was rebuilt** (`scripts/car.gd`, rewritten). It is no longer a tyre
  simulation. The steering now asks for an arc of the car's path, the tyres decide how tight
  that arc can be at the current speed, and the nose follows the path with a small slip angle.
  - Speed-sensitive steering: 36° of lock at a crawl, 6° at top speed. Keys ramp the wheel in
    (0.18 s to full at low speed, 0.33 s at speed) and it returns to centre faster than it
    goes out; a stick has a 10% dead zone and is smoothed.
  - Stable at speed: the centre of mass is 12 cm lower, downforce grows with the square of
    speed, anti-roll bars front and rear, yaw damping. Holding the throttle on a straight
    reaches top speed with no correction.
  - Drifts are a state with a direction: handbrake + steering, or a dab of brake while turning,
    starts one. Steering into it holds the angle up to the cap (38° Arcade, 45° Sport, 55°
    Pro), throttle deepens it, letting go of the wheel or steering against it lets the car
    straighten, and the front wheels counter-steer by themselves. A limiter past 112% of the
    cap means there is no snap spin.
  - Walls: a barrier takes the speed into it away and the car keeps most of its speed along
    the wall, with the nose turned to follow it. The car is put back on the road by itself
    when it is on its roof (1.2 s) or pushing against something without moving (2.5 s); R
    does the same at any time.
- **Assist levels** in the settings: Arcade (default), Sport, Pro. They change grip, drift
  angle, how quickly a slide starts by itself, how much the wall helps and how much the
  wheels counter-steer. They apply to every car in the race.
- **Nitro**: the tank fills while drifting (faster the bigger the angle) and a little all the
  time; SHIFT / N / LB burns it for 3.5 s of extra push and a higher top speed.
- **Camera and HUD**: the field of view widens with speed and with nitro, the camera lags a
  little more at speed, speed lines appear above about 140 km/h and with nitro, and a nitro
  bar sits above the help line.
- **Window**: the game starts in borderless fullscreen at the monitor's own resolution and
  covers the taskbar. Alt+Enter or the FULLSCREEN setting switches to a centred 1600x900
  window and back; the choice is saved in `settings.cfg`.
- **Autopilot playtest** (`scripts/playtest.gd`): a bot drives three laps through the same
  input path as a person (on/off steering keys, pedals, handbrake, nitro) and prints top
  speed, lap times, spins and wall hits. `-- --playtest` runs Arcade then Sport;
  `--playtest=pro`, `--playtest=wall` and `--playtest=reset` are the other checks.
- **The demo driver** (`scripts/demo_ai.gd`) was rewritten for the new car. It plans its speed
  for the corners it will slide through and pulls the handbrake at the turn-in.
- `play.bat` starts the game from a clean checkout (it runs the import step once if needed).

### Why

A beginner has to be able to finish a lap without spinning, and a good player has to be able
to hold a drift on purpose. The v1 model did neither: it had 87° slides and 49 spins in three
laps of the bot's driving. The new model gives the player direct control of the path and
treats the slide angle as something the game holds for them.

### Numbers

Bot, three laps per level, same bot on the v1 car for the "before" column. A spin is more
than 75° sideways or facing backwards; a wall hit is an impact above 1200 N·s.

| | v1 car | v2 Arcade | v2 Sport | v2 Pro |
|---|---|---|---|---|
| Top speed on the main straight | 125 km/h | **213.0 km/h** | 212.9 km/h | 212.3 km/h |
| Lap times (s) | 127.4 / 161.3 / 146.7 | 49.8 / 47.4 / 47.4 | 50.2 / 47.8 / 47.8 | 50.9 / 48.5 / 48.5 |
| Spins | 49 | **0** | 0 | 0 |
| Wall hits | 37 | **0** | 0 | 0 |
| Resets | 13 | 0 | 0 | 0 |
| Time sideways (per 3 laps) | 99.8 s | 68.3 s | 80.2 s | 92.8 s |
| Largest slide angle | 87° | 32° | 39° | 49° |

The v1 column was measured with the first version of the bot, whose plan was about 90% of
what the v1 car could do; v1 is archived, so it cannot be re-run with the final bot.

Other measurements:

- **Barrier at 23° and 102 km/h**: the car keeps 91% of its speed (92.7 km/h) and drives on.
- **Barrier at 44° and 104 km/h**: 77% kept (79.0 km/h), three touches, no reset, lap finished.
- **Auto-reset**: on its roof, back on the road after 1.21 s; pushing without moving, 2.52 s.
- **Window** (checked from outside the game with the Win32 API): at start the window is
  1920x1080, has no caption and no resize frame, and its rectangle runs from 0,0 to 1920,1082
  while the desktop work area ends at y = 1032, so it covers the taskbar. FULLSCREEN off in
  the menu and Alt+Enter both give a 1600x900 window centred on the same monitor, and both
  switch back.
- **Demo race**: a lap takes 52 s with 22 to 25 s of sliding; the player's car takes the lead
  after about 25 s and finishes first or second, within a few tenths of a second of the winner.
  The hard touches in that race (four per car) all came in pairs, two cars at the same instant
  with the same force, so they are car-to-car contacts in the pack; the player's car stayed
  within the road the whole lap.
- **Scripted keyboard player** (the demo driver's advice through real key presses, one lap
  against the rivals): 52.88 s, second by 0.23 s, 214 km/h top speed.
- **Clean checkout**: a copy without `.godot` started with `play.bat`, which ran the import
  and then the game, and a race with three rivals was driven on scripted keys.

### Problems seen on the way

- Steering was inverted in the first build (a sign error in the wheelbase), and the car crept
  during the countdown.
- The first drift model swung to the full angle on every steering correction and never
  recovered: 15 to 21 wall hits per run. Giving the drift a direction fixed it.
- The bot steered by where the nose pointed, which is wrong in a slide; it now steers by where
  the car is going.
- The demo driver started slides by braking in corners and ran wide (16 wall hits in a lap)
  because its speed plan did not allow for the lower grip of a sliding car. Braking no longer
  starts a slide for AI cars, and the plan was rebuilt around the drift corners.
- A head-on hit still stops the car; the reset then takes over after 2.5 s of pushing.
- The windowed window first opened on the second monitor (the screen origin was not added to
  the position). Fixed and checked.
- `play.bat` ended after the import step on a fresh checkout and never started the game: when
  Godot is reached through a `.cmd` wrapper, a batch file has to say `call`. Fixed and checked
  on a clean copy.
- The first version of the settings test pressed and released the same key in one frame, so
  the menu scrolled past the item it was meant to reach. That was the test, not the menu.

### Still weak

- Nobody has driven this by hand: every number comes from the bot, the demo driver and
  scripted key presses. The feel of the keyboard ramp and of the drift angle on a real
  keyboard is the thing most worth a human try.
- The gamepad has not been tried with the new handling.
- Pro is not much harder than Sport for the bot (the same three laps, one second slower).
- The demo driver runs about 10 m wide of its line in the hairpin when it is sliding.
- The first lap from a standing start reaches about 185 km/h on the main straight; the
  213 km/h figure is a flying lap with nitro.

---

## Step 2 — The cars look like cars (5 December 2026)

The player's verdict on the version 1 cars: "blurry, untextured, with no number plates: it looks
like a raw demo". This step is about how the four cars look, in the garage and in the race.

### What changed

- **Four new models** from the local Tripo service (`assets_tripo/v2_shiro`, `v2_azure`,
  `v2_brute`, `v2_piko`). Each was generated as one textured model (60,000-face limit) and then
  split into parts by the service: body, glass, lamps, interior, trim and the four wheels are
  separate nodes with their own base colour, normal and ORM textures. The wheels are still
  separate, so they spin and steer as before.
- **Materials by part** (`scripts/car_visual.gd`, `shaders/car_paint.gdshader`,
  `shaders/tyre.gdshader`). Paint: clear coat over the model's own normal and roughness maps,
  and the chosen colour replaces the model's paint colour in the texture. Glass is dark and
  see-through, chrome parts are metallic, the interior is dimmed, head and tail lamps glow,
  brake lights brighten when braking, and the tyres carry sidewall lettering
  ("KESSEL GRIP · RAINLINE · R-SPEC") with brighter rims.
- **Number plates** front and rear: "RL | RAINLINE 07" (23, 42, 88 on the other cars).
- **Liveries**: CLEAN, STRIPES, SPONSORS, NEON. They are projected on the paint from the side
  and from above, with the race number on the doors and invented sponsor names (VESPERA,
  NOVA FUEL, KESSEL TYRES, HALO AUDIO, ORBIT OIL). Q / E or LB / RB change the livery in the
  garage; the choice is saved with the car and paint, and each rival gets one.
- **Garage**: the car turns on a lit turntable while the camera walks round the other way;
  stat bars, paint swatches and a livery row are on screen.
- The old models with their textures, the test screenshots and one-off scripts were removed
  from the project. Godot keeps the textures of a model in files next to it, so each car folder
  holds `model.glb`, `parts.glb` and the extracted textures.

### Why

The v1 cars were shown as the service returned them: one flat colour per part, no glass, no
lamps, no plates. A car in a game is expected to have paint that shines, windows you can see
through, lamps that glow, plates and a livery. The handling numbers were not touched.

### Numbers

- **Cost**: 4.20 yuan per car (1.40 for the model, 2.80 for the split into parts), 16.80 yuan
  in total. The balance went from 33.25 to 16.45 yuan, of a 33.00 cap, and was read before and
  after every call.
- **Models**: 53,500 to 57,600 triangles, 30 to 37 parts each, textures up to 2048 px (the big
  panels 1024 to 2048, small parts 64 to 512).
- **Frame rate**, 3D view at 1920x1080 inside a 1280x720 window, 20 s of the demo race from
  the green light, new models against version 1:

  | Preset | Average (v1) | Average (v2) | 1% low (v1) | 1% low (v2) | Worst frame (v2) |
  |---|---|---|---|---|---|
  | Low | 191 fps | 168 fps | 125 fps | 83 fps | 17.7 ms |
  | Medium | 153 fps | 132 fps | 83 fps | 42 fps | 29.7 ms |
  | High | 129 fps | 113 fps | 62 fps | 36 fps | 31.1 ms |

  The slow frames are the first half second after the green light, with all four cars in the
  picture. A medium frame draws 577 times and 757,000 triangles (cars in the mirror image and
  in the shadow passes included).
- **Playtest** (bot, three laps per level): Arcade 213.0 km/h, 49.8 / 47.4 / 47.4 s, 0 spins,
  0 wall hits, 0 resets; Sport 212.9 km/h, 50.2 / 47.8 / 47.8 s, 0 / 0 / 0. The same as in
  step 1.
- **Clip** `video/v2_02.mp4`: 53.1 s, 1920x1080, 30 fps, with sound. 29 s of garage (every car
  in its own colours, then repainted with another livery), then 24 s of the demo race with
  the PIKO in solar yellow.
- **Clean checkout**: a copy without `.godot` started with `play.bat`; the import and a 20 s run
  took 73 s. In that copy a scripted player pressed the garage keys (next car, next paint,
  next livery, previous livery) and started a race with the car it had chosen.

### Problems seen on the way

- The first paint reference for the white car came out dark grey (it took the most common
  colour); it now takes the mean of the bright texels.
- Headlights and tail lamps were overexposed at first; their energies were cut.
- The PIKO's roof light pod sits inside the cabin in the model and glowed through the windows;
  that part is hidden and the pod on the roof is lit by a glow box instead.
- Repainting the orange and the yellow car left a pink rear quarter. The cause was not the
  repaint: the tail-lamp glow was added to every reddish texel behind the tail, and on a
  warm-coloured car that is the paint itself. The glow now skips texels that count as paint.
- Blender wrote its part renders to `C:\shots_v2` because it was given a relative path; the
  folder was removed and the tools use absolute paths.
- The scripted garage player was first run without opening the garage, so it started a race
  from the menu and proved nothing. It now runs with `--garage` and prints the car, paint and
  livery it ends on.
- The tyre lettering was mirrored on the right side of the car. It is turned round there now,
  and both sides were photographed face-on to check.
- Every start wrote a debug copy of the neon sign atlas to `shots/atlas.png` in the game folder.
  That line is gone, so the game no longer writes into its own folder.
- While cleaning up, the textures next to the new models were taken for leftovers and
  deleted. A fresh copy still worked (it imports from nothing), but the working folder reported
  273 missing textures. A forced re-import put them back; they belong to the project.

### Still weak

- Detail is uneven: small parts have small textures and are soft in a close-up, and the
  interiors are simple.
- Liveries are projected, so they stretch on wheel arches and the nose and do not follow panel
  gaps.
- The repaint works by colour: white markings baked into the paint, and lamps close to the
  paint colour, are repainted with it.
- Plates and the glow boxes for lamps painted into the body texture are placed by hand for
  each model.
- The heavier models cost about 12% of the frame rate, and the first half second after the
  start runs at about 40 fps on medium at 1080p.
- The game reports 7 leaked textures when it exits (a warning in the log).
- Nobody has driven this by hand; as in step 1, every number comes from the bot, the demo
  driver and scripted key presses.

---

## Step 3 — It looks and sounds like a game (5 December 2026)

The player's verdict on version 1: "it looks like a raw demo: no icon, it does not open fullscreen,
no real music, the interface is not like a real game (no intro, no animations)". Steps 1 and 2
took the handling, the window and the cars. This step is the presentation: the icon and the logo,
the boot sequence, the menus, the loading screen, the race start, the HUD, the pause menu and the
results.

### What was found at the start

The step had been started in an earlier session and cut off by a usage limit. Most of the code
was already there and worked; what was missing was the record of it and the clip.

- **Written and working**: `scripts/ui.gd` (loading screen, studio sting, title, main menu,
  settings, garage overlay, pause menu, results), `scripts/hud.gd` (the redesigned HUD),
  `scripts/hud_canvas.gd`, the shaders `logo`, `lens_rain` and `blur`, the logo and the icon
  drawn by `tools/make_logo.py` (`assets/logo/`, `icon.png`, `icon.ico`), the new state
  machine in `scripts/game.gd` (loading, boot, title, menu, garage, race loading, countdown,
  race, finished, results, replay), the fly-by camera before the start, the four cars racing
  behind the menus, the podium, the menu sounds and the `--autoplay=showcase` script for the clip.
- **Missing**: this section, the README, `video/v2_03.mp4`.
- **Found by testing**:
  - `--quit-after-finish` never ended a run: the results screen comes up 2.8 s after the flag,
    before the 4 s check. It now ends 1.5 s after the results appear.
  - The player's `settings.cfg` had been left by test runs at graphics HIGH, one lap, and the
    BRUTE in violet with stripes, so the game would have started on HIGH with a one-lap race. It
    is back at the defaults (medium, two laps, SHIRO in its own colours). Test runs now use
    `--settings=<name>` so they cannot touch it again.
  - A rival could never finish once the results screen was up, so its row said RACING for ever.
    The race clock now runs on the results screen too and the rows fill in with the gaps.
  - The wash behind the pause menu was so dark (75%) that the blurred game could hardly be seen;
    it is 60% now.
  - The title flyover was compared with two other framings (11 m and 42 m above the street).
    The existing 25 m one shows the street and its signs best and was kept.

### What changed in this step

- **Icon and logo**: the RAINLINE wordmark and its symbol (an italic R under three rain strokes)
  are drawn in code by `tools/make_logo.py`. `icon.ico` holds seven sizes (16 to 256 px) for the
  executable and the taskbar, `icon.png` (512 px) is the project and window icon, and the export
  preset uses the `.ico`. The logo is on the title, in the menu corner, on the loading screens
  and on the results.
- **Boot**: a black screen with the studio name (MIDNIGHT FOUNDRY) and a line of light that opens
  under it, 2.6 s, skippable; then the title: the logo pops in, the wordmark is wiped in from the
  left with a shine, the subtitle and its line draw on, and "PRESS ANY KEY" pulses over a flight
  along the street in the rain. Any key, pad button or click goes on.
- **Main menu**: RACE, SETTINGS, QUIT over the four cars racing each other, filmed by the demo
  director, with rain on the lens. The highlight slides to the selected entry, entries slide in
  and out when the screen changes, a slanted curtain with a neon edge covers the screen between
  screens, and every move, change, confirm and back has its own sound. The mouse has its own
  pointer and can do everything.
- **Settings**: graphics, assist, fullscreen, volume, laps, rivals, as before, in the new look.
- **Loading screens**: the first one shows the logo and a bar; the one before a race draws the
  circuit from the start line round the lap in step with the bar, with the stage name, the
  distance, the laps, the car and a tip that changes every 3.5 s.
- **Race start**: the camera comes down the grid from in front, passes the cars and settles
  behind the player's car, then the five lamps count down with the big number on screen.
- **HUD**: position, lap, clock, score, the running order, the minimap with the cars, a
  speedometer with a rev arc and the gear, the nitro bar, drift popups with the multiplier and
  the banked points, checkpoint and lap flashes, speed lines.
- **Pause**: the game is frozen, its picture is blurred behind the menu (RESUME, RESTART, PHOTO
  MODE, SETTINGS, QUIT TO MENU).
- **Results**: the three best cars stand on a podium in the studio with their places above them;
  the classification slides in row by row, and race time, best lap, top speed and drift score
  count up. RACE AGAIN, REPLAY and MENU.
- **Clip** `video/v2_03.mp4`: 60 s, 1920x1080, 30 fps, with sound.

### Numbers

- **Full flow in one run** (1280x720 window, mouse): loading 1.6 s, studio 2.6 s, title 4.1 s,
  menu, settings, menu, garage 5.9 s, race loading 1.6 s, fly-by and lamps 5.6 s, one lap with a
  stop in the pause menu, flag, results. No script errors.
- **Playtest** (bot, three laps per level, real key inputs): Arcade 213.0 km/h, 49.82 / 47.38 /
  47.38 s, 0 spins, 0 wall hits, 0 resets, largest slide 32 degrees; Sport 212.9 km/h, 50.16 /
  47.77 / 47.76 s, 0 / 0 / 0, 39 degrees. The same as in steps 1 and 2.
- **Keyboard player** (the AI's advice through real key events, one lap against three rivals):
  52.76 s, second by 0.36 s, 199 km/h, 12 touches with the rivals, 29.9 s sliding, 7,868 points.
- **Gamepad** (simulated pad events): the d-pad, the stick and RB changed car, paint and livery
  in the garage, A started the race, and the pad drove a full lap (49.6 s) to the results.
- **Frame rate**, 3D view at 1920x1080 inside a 1280x720 window, vsync off, no dynamic
  resolution, 20 s of the demo race from the green light, measured in this step:

  | Preset | Average | 1% low | Worst frame | Draw calls |
  |---|---|---|---|---|
  | Low | 134.8 fps | 62.5 fps | 19.5 ms | 723 |
  | Medium | 115.3 fps | 41.7 fps | 30.2 ms | 975 |
  | High | 110.7 fps | 41.7 fps | 33.8 ms | 1276 |

  In step 2 the same test gave 168 / 132 / 113 fps: the screens and the HUD cost about 400 draw
  calls on medium, 13% of the average frame rate. The target was 30.
- **Clip** video/v2_03.mp4: 1800 frames, 60.000 s, 1920x1080, 30 fps, H.264 and AAC stereo,
  87.9 MB; sound mean -19.5 dB, peak -2.5 dB.
- **Icon**: 7 sizes in `icon.ico`, 512 px `icon.png`.

### Problems seen on the way

- The output filter used while testing hid the "shot saved" lines, which looked like a run that
  took no pictures; the pictures were there.
- A run without a script on the title screen looks as if it stops at once when it is given a
  short `--quit-after-real`; it is the quit time arriving, not a crash.
- The showcase fast-forwards the middle of the lap at six times the speed (the HUD says so). The
  clip is 60 s of wall time, so the lap takes 21 s of it.
- `--quit-after-real` counts from the end of the first loading screen, so the clip needed 58.36
  to come out at 60.0 s.

### Still weak

- The title flyover is dark: from 25 m up the buildings read as flat window cards.
- The countdown number has no outline and sits on top of the car.
- The pause backdrop is a quarter-size snapshot blurred in a shader, taken one frame after the
  pause, so the HUD is not in it.
- The music is sequenced in code from baked notes; it was checked by its levels, not by ear.
- The window was not measured again from outside the game in this step (tests run at 1280x720);
  the code that opens it is unchanged from step 1.
- Everything else in "Still weak" of steps 1 and 2 still stands.

---

## Step 4 — Real music everywhere (5 December 2026)

The player asked for "real music everywhere". Until this step the music was a step sequencer
playing baked notes. It is now seven tracks made by the local music service, and the mix was
rebuilt around them.

### What changed

- **Soundtrack**: seven instrumental tracks in `assets_music/`: a title theme, a menu and
  garage loop, four race tracks of different energy and pace, and a results theme. The prompts
  and the cost of each are in the README. `scripts/music.gd` plays them on two players that
  cross-fade with equal power; `scripts/music_data.gd` is the table of loop points that
  `tools/make_loops.py` writes.
- **Seamless loops**: `tools/make_loops.py` finds the tempo and the bar grid, cuts a whole
  number of eight-bar phrases, corrects the length by a few milliseconds so that the beat of
  the second pass goes on from the first, and cross-fades the last bar into the bar before the
  loop point. The files are OGG Vorbis: an MP3 loop has decoder gaps in Godot.
- **Where the music plays**: the title theme on the title screen; the menu loop in the menu,
  the garage and behind the pause menu; a race playlist (four tracks in order, a random one to
  start with, never the same twice running, `--race-track=<name>` to force one); the results
  theme, then the menu loop again. The name of the track is on screen: a "NOW PLAYING" card
  under the standings for the first 6.5 s of a race and a small tag afterwards, and a note with
  the title on the title, menu, garage, pause and results screens.
- **Mix**: four volume sliders (master, music, SFX, engine). The music ducks 6 dB from the
  first start lamp to the green light. Behind the pause menu it goes dull (low-pass at 650 Hz,
  -3 dB) while the engine and the effects are muted and the interface sounds stay.
- **Sound**: the step sequencer and its seven baked notes are gone. The interface gained sounds
  for hover, back, a slider, the curtain between screens, the counters and their end; the
  engine a voice per car, a turbo whine, a limiter stutter, a breath on gear changes and a
  short rev in the garage.
- **Levels**: the engine bus went from -7 to -10 dB and the music bus gained 3 dB, after
  measuring that the music sat under the engine.
- **Clip** `video/v2_04.mp4`: 59 s, 1920x1080, 30 fps, with sound.

### Why

- The tracks are instrumental: a voice would fight the engine and the start lamps.
- Race tracks start at their loop point, with only the bar that leads into it, so a race does
  not open with a slow build-up. The title and menu themes keep their intros.
- The new scripts are loaded by `preload`, not by class name, so a stale or missing class
  cache cannot stop a run. The loop tool wrote a class name into the table until this step;
  that would have broken the game at the next rebuild.
- The MP3s the tracks were cut from are kept in `assets_music/source/`, which Godot ignores,
  so a loop can be rebuilt without spending again.

### Numbers

- **Cost**: 8 jobs, 1.92 USD in total; the service reports 1.92 spent of a 9.76 cap, 7.84 left.
  16 files came back, 7 are in the game; the eighth job was the first results sting, which was
  too short (below).
- **Tracks**:

  | Track | Length | Loop | Loudness |
  |---|---|---|---|
  | Neon Rain (title) | 175.1 s | from 22.94 s, 64 bars at 101.0 bpm | -16.1 LUFS |
  | Midnight Garage (menu) | 110.8 s | from 3.91 s, 48 bars at 107.6 bpm | -17.0 LUFS |
  | Kessel Straight (race) | 145.2 s | 80 bars at 133.5 bpm | -14.5 LUFS |
  | Harbour Burn (race) | 138.8 s | 80 bars at 139.3 bpm | -14.6 LUFS |
  | Wet Asphalt (race) | 166.9 s | 120 bars at 173.2 bpm | -14.5 LUFS |
  | Tunnel Vision (race) | 174.7 s | 96 bars at 132.5 bpm | -14.5 LUFS |
  | Checkered Dawn (results) | 47.4 s | plays once | -15.1 LUFS |

- **Loop seams** (`python tools/make_loops.py check`, measured on the files the game plays):
  the second pass misses the beat of the first by +11.6 ms on the title and menu loops (the
  analysis step is 5.8 ms), and by +8.7 to +16.3 ms on the four race loops. On all six the
  sample step across the loop point is below the 99th percentile of the steps in the track; on
  the title and menu loops the level on both sides is within 2 dB of the loop. The game plays
  each race track once, so their seams are never heard.
- **Cross-fades**: 1.5 s title to menu, 0.9 s into a race, 1.5 s to the next race track, 0.6 s
  to the results theme, 3.0 s back to the menu loop.
- **Playlist** (test aid `--music-test-end=4`, which starts each track in its last 4 s):
  race_a, race_b, race_c, race_d, race_a ... one every 4 s; the results theme was followed by
  the menu loop.
- **Music against the engine** in the race, default sliders, the same 8 s of the demo race
  recorded with and without music: before the change -15.3 LUFS with music and -17.1 LUFS
  without (the music about 2.9 LU under the engine and effects); after it -15.1 and -19.1 LUFS,
  which puts the music alone at about -17.3 LUFS, 1.8 LU above the engine and effects.
- **Sliders**: the scripted mouse set MUSIC from 8 to 10 (the music bus went from 1.1 to
  3.0 dB) and ENGINE from 8 to 7.
- **Clip** `video/v2_04.mp4`: 1771 frames, 59.03 s, 86.8 MB; -14.9 LUFS, peak -2.9 dBFS;
  title -18.6, menu -16.6, countdown -14.7, race -13.8, results -14.4 LUFS. Its race track is
  picked at random (this time "Wet Asphalt"); its settings visit raises MUSIC to 10 and lowers
  ENGINE to 7 with the mouse.
- **Clean checkout**: a copy without `.godot` started through `play.bat`, which ran the import
  and the game; the title theme played. No script errors in any run of this step.

### Problems seen on the way

- The first results sting came back at 9.6 s and 12.9 s although the prompt asked for about
  20 s. A second job with a prompt that described the piece section by section returned
  49.6 s and 45.2 s; the first job was thrown away.
- The service ledger shows 0.48 to 1.68 USD for the first seven jobs, because they ran at the
  same time and each row compares the usage before the job with the usage when it finished.
  The balance (1.92 USD for 8 jobs) is the figure to trust.
- The showcase's visit to the settings first clicked the wrong rows (SFX and LAPS), because
  the rows were counted from the wrong start. The mouse log now prints the slider values.
- Godot's Movie Maker ignores `--resolution` when the game sets its own fullscreen, so the
  "640x360" test recordings were 1080p.
- In a windowed run a screenshot can stall a frame for about a second, so a picture asked for
  at a given time is taken later.

### Still weak

- Nobody has listened to any of this. Between the two variants of each track the choice was
  made by measurement (length, loudness, steadiness of the tempo, the loop seam), the seams
  were checked by beat alignment, and the mix by loudness. An ear may disagree.
- The title theme opens quietly: in the clip its first seconds are at about -23 dBFS, against
  -14 for the menu loop, and the clip plays only its first 3.4 s.
- A race track plays once (2 min 19 s to 2 min 55 s), then the playlist moves on; the change
  is a cross-fade, not on the beat.
- The results theme is 47 s long, longer than most visits to the results screen; when it ends,
  the menu loop fades in.
- The balance of music and engine was tuned with default sliders on one machine.
- Behind the pause menu the low-pass keeps the bass, so the music gets dull but hardly quieter.
- Everything else in "Still weak" of steps 1 to 3 still stands, except the sequenced music,
  which is gone.
---

## Step 5 — Game modes (5 December 2026)

The brief asked for at least three new modes next to the circuit race, each with its own
rules, HUD, results and saved best scores, a mode select screen with a short animated preview
of each mode, and the records saved.

### What changed

- **Three new modes** next to Circuit Race. `scripts/modes.gd` holds their names, colours and
  rules; the logic is in `scripts/game.gd`:
  - **Time Attack**: no rivals, only the clock and the ghost of your best lap with that car.
    Each of the three checkpoints shows how far ahead of the ghost you are, or behind. It runs
    the number of laps saved in SETTINGS.
  - **Drift Trial**: two laps alone. The eleven corners of Kessel Loop are drift zones with
    names and a multiplier from ×2 to ×5 by tightness; they are drawn on the minimap. A drift
    banked inside a zone raises the chain, and every step of the chain adds 20% to the next bank
    (up to eight steps, +160%). A wall takes the chain. Bronze, silver and gold at 50,000,
    150,000 and 300,000 points.
  - **Elimination**: four cars, three laps. Each time the leader crosses the line the last car
    on the road is out; the last car standing wins.
- **HUD** (`scripts/hud.gd`): each mode has its own panel at the top instead of the lap and
  position box. Time Attack: lap, clock, best lap, the gap at each checkpoint in green or red,
  a tag over the ghost. Drift Trial: score, the medal being aimed at, the chain, the zone being
  drifted and the banked drifts as pop-ups. Elimination: how many cars are left, the running
  order with OUT rows, a red warning with the metres to safety when you are the last car and a
  green gap to the car behind when you are not. The finish banner speaks each mode's words
  (lap time, score and medal, WINNER or OUT).
- **Mode select** (`scripts/ui.gd`): four cards, each with an animated preview drawn in code
  on a small map of the circuit (four cars going round; a car chased by its ghost with a live
  gap; the drift zones lighting up one after another with the multiplier; cars dropping out
  one by one until one is left), the name, a one-line tag and the best score. The chosen card
  shows three rules and the best score in large type. Mouse, keyboard (A / D, Enter, Esc) and
  gamepad (d-pad, A, B).
- **Results**: one results screen with a different headline and figures for each mode (place
  and times; lap, splits and gap to the ghost; score, medal, best chain and zone drifts; place
  and who went out on which lap) and its own button (RACE AGAIN or TRY AGAIN).
- **Records** (`scripts/records.gd`): `records.cfg` in the user data folder, next to the
  settings. Time Attack: best lap, three splits and the ghost, for each car. Circuit Race: best
  lap of any run. Drift Trial: best score and medal. Elimination: best place, runs, wins. The
  mode select shows them on the cards.
- **Clip** `video/v2_05.mp4`: 83 s, 1920x1080, 30 fps, with sound: the mode select, each of the
  three new modes with its HUD and results screen, and the start of the circuit race.

### Why

- The modes were picked to share the one circuit and the one handling model and still ask for
  different things: Time Attack is precision against yourself, Drift Trial is rhythm and style,
  Elimination is wheel-to-wheel pressure. A police pursuit, a free roam and an endurance race
  would each have needed a second map or a second rule system for the rivals.
- The ghost is saved with the lap, so the next run is against the best lap itself and not only
  against a number.
- Drift Trial always runs two laps, so that the medals mean the same thing every time; Time
  Attack follows the LAPS setting.
- Elimination takes a car out only when the leader crosses the line: a car that is a lap down
  cannot be knocked out by accident, and the knock-out comes at a place you can see coming.
- The new scripts are loaded with `preload`, not by class name (as in step 4), so a stale
  class cache cannot stop a run.

### Numbers

- **Time Attack** (AI driver, two laps, headless): 50.62 s standing lap and 47.74 s flying lap;
  the ghost was 477 samples and was read back in the next run.
- **Drift Trial** (AI driver, two laps, headless): 468,457 points, gold, best chain 15, 15 zone
  drifts banked, 0 wall hits.
- **Elimination** (AI driver from pole, real time, headless): the player won; PIKO out on lap 1,
  BRUTE on lap 2, AZURE on lap 3; 146.1 s, 0 touches between cars.
- **Whole showcase in one window** at 1280x720: the four modes started in the order Time Attack,
  Drift Trial, Elimination, Circuit Race, each with its results screen; no script errors and no
  touches between cars.
- **Keyboard player** (real key events, 1280x720 window): Enter on RACE, D to the Time Attack
  card, Enter to start, then a lap on the keys: 52.84 s. The lap, its three splits and the
  ghost (528 samples) were saved; the records file for one car is 67 KB.
- **Gamepad player** (real pad events): A on RACE, d-pad right twice to the Drift Trial card,
  A to start, then a lap on the stick and triggers: 20,301 points, chain 2, 6 zone drifts, 5 wall
  hits (the scripted driver does not drift on purpose). Saved as the Drift Trial best.
- **Clean checkout**: a copy without `.godot` started through `play.bat`, which ran the import
  and then the game; the showcase played Time Attack, Drift Trial, Elimination and the Circuit
  Race in that order. No script errors in any run of this step.
- **Clip** `video/v2_05.mp4`: 2504 frames, 83.47 s, 1920x1080, 30 fps, H.264 and AAC stereo,
  143.4 MB; -15.8 LUFS, true peak -2.5 dBFS. In it: Time Attack 50.62 s against a 52.87 s ghost
  (NEW BEST LAP); Drift Trial 182,177 points, silver, chain x8, 7 zone drifts in one lap;
  Elimination with PIKO out on lap 1, BRUTE on lap 2 and the player on lap 3.

### Problems seen on the way

- The Elimination warning was inverted: it counted the cars ahead instead of the cars behind, so
  it showed when the player was leading. It now counts the cars behind.
- A car that went out in Elimination stayed switched off, hidden and without collision in the
  next race, so the player's car froze on the grid and the camera logged "Target and up vectors
  are colinear" every frame. Every car is now switched back on when it is placed on the grid.
- The ghost was shown and recorded in Elimination; it is now only in Time Attack and Circuit
  Race.
- The finish banner said RACE COMPLETE and a place for every mode; it is now mode-aware.
- A knock-out was triggered by any car crossing the line; only the leader's crossing counts now.
- In the scripted visit to the mode select the pointer's path from a card to START crossed the
  neighbouring card, so the wrong mode started (the fourth card started Time Attack). The script
  now clicks the chosen card.
- In the first recording of the movie the position box said P4 while the standings said 1 YOU
  (the player was put on pole for the clip, but the box was set from the number of rivals), and
  in Elimination the lap flash sat right under the danger banner while the knock-out flash
  showed through the finish banner. The box now takes the place from the grid slot, the flash
  moves below the banner in Elimination and is not drawn under the finish banner. The movie was
  recorded again.
- The first scripted gamepad walk on the mode select stopped one card short. The game moved the
  card on every d-pad press; the test aid counted the steps again on every frame and so thought
  it was done after the first. It now counts them once, in frames, so that a slow frame cannot
  swallow a step either.

### Still weak

- No person has played any of the modes. Time Attack and Drift Trial were driven once each by
  a scripted keyboard and gamepad player and otherwise by the AI; Elimination was driven by the
  AI only.
- The Drift Trial medals (50,000, 150,000 and 300,000) were chosen by the developer. The AI's
  two-lap run scored 468,457, a scripted gamepad lap 20,301, so the thresholds may be too easy
  or too hard by hand.
- The ghost is a see-through car that follows recorded positions. There is none in Drift Trial
  or Elimination.
- In Elimination the rivals do not defend their place on purpose; the knock-out is decided on
  distance covered.
- The previews on the cards are small maps drawn in code, not 3D footage.
- One circuit only: no free roam, pursuit or endurance mode.
- `video/v2_05.mp4` is a clip with a shortened start and fast-forwarded laps (see the README).
- Everything else in "Still weak" of steps 1 to 4 still stands.

---

## Step 6 — The storm, the web edition, the builds (6 December 2026)

The last step of version 2. The brief: pick the one thing that would make the game most
impressive now and do it, fix every known bug, check the performance, make sure a clean
checkout runs, build a Windows exe and a web version, write the README up, and record a clip.

### What changed

- **The storm** (`scripts/weather.gd`, `shaders/bolt.gdshader`). One weather front passes over
  the city during a race. The night starts with steady rain; the rain builds over the first
  6 to 30% of the race into a downpour; when the rain passes about 0.8 lightning starts: a bolt in
  the sky, a flash that lights the street and thunder that follows after the distance of the
  strike; on the last lap the storm breaks between 28% and 72% of the lap and the road dries
  before sunrise. The road soaks in about a second and a half (0.7 /s) and dries slowly
  (0.045 /s); every car gets the same grip, from 100% dry to 84% on a soaked road. The HUD
  has a weather widget (DRY, DRIZZLE, RAIN, DOWNPOUR, THUNDERSTORM; how wet the road is; the
  grip left) and the banners STORM FRONT and THE STORM BREAKS. The demo driver and the
  playtest bot read the grip and rebuild their speed profile when it changes.
- **The web edition** (`assets_web/`, `assets/fonts/`, `scripts/fonts.gd`,
  `tools/make_web_assets.py`, `web/rainline_shell.html`). The game runs in a browser on
  WebGL 2. A browser has no system fonts, so the interface and the neon signs use the bundled
  Rajdhani (Indian Type Foundry, SIL Open Font License 1.1); the four cars get a second set of
  models with textures capped at 512 px; the WEB profile renders at 75% resolution without
  MSAA, runs the physics at 60 steps a second, thins the rain and the smoke and draws skid
  marks only under the player's rear wheels. The page URL can carry the command-line
  switches (`index.html?demo&laps=1`).
- **Bugs fixed.**
  - A square hit on a barrier stopped the car: it now keeps 75% of its speed and drives on.
  - The countdown number was small, had no outline and sat on the car: 210 px, a dark outline,
    above the car.
  - The pause backdrop did not contain the HUD: the blurred picture now shows the game with
    its HUD, and the sharp HUD is not painted under the menu.
  - The checkpoint gates were thin: thicker posts and bar, a second bar, bigger beacons.
  - The title flyover was dark and far away: the camera flies at 14 m, lifts over the tunnel
    and the exposure is 1.2 on the title screen.
  - Dawn was too bright and flat: the neon and the signs dim with the daylight, the sun and
    the headlights were rebalanced.
  - Behind the pause menu the music kept its bass: a high-pass at 260 Hz was added.
  - The title theme opened too quietly and faded too slowly: a 0.5 s fade and a 5 dB lift over
    the first six seconds.
  - The results screen said RACING for rivals still out: they now show a live gap.
  - All cars shared one collision box: every car has its own hull (`DriftCar.set_hull`).
  - Pro was not harder than Sport: grip 13.3, drift grip 10.5, steering help 0.3.
- **Performance.** The tyre smoke in front of the camera was the cause of the slow first
  half second; it is thinned when the camera is close and at low speed, and its budget is
  now applied where the cars are made. The dynamic resolution scaler no longer raises the
  resolution again a few seconds after a drop (it waits 4 s, then 8, 16, up to 60 s). 24
  camera views along the lap are rendered behind the loading screen.
- **Builds.** `build/windows/RAINLINE.exe` with `RAINLINE.pck`, and `build/web/` (HTML, JS,
  WebAssembly, pck). `build/.gdignore` keeps the editor from importing the build outputs.
- **README.** New sections for the builds and the web edition, the storm, the WEB profile and
  the step 6 measurements; the known problems that were fixed are gone from the list.

### Why

- The storm was the one thing. The city was already a rainy neon port, but the weather never
  changed. A front that builds and breaks gives a race a shape, ties the wet road to the
  handling and gives the sunrise finale a cause.
- The square barrier hit was the most annoying known problem: one mistake ended the race.
- The web edition needs its own assets because a browser cannot read the system fonts and the
  desktop textures make the download too heavy.

### Numbers

- **Frame rate** (20 s of racing from the green light, 3D at 1920x1080 inside a 1280x720
  window, no dynamic resolution, vsync on at about 120 Hz):

  | Preset | Average | 1% low | Over 17.5 ms | Over 34 ms | Draw calls |
  |---|---|---|---|---|---|
  | High | 113.4 fps | 62.5 fps | 12 of 2214 | 3 | 1228 |
  | Medium | 122.2 fps | 83.3 fps | 11 of 2385 | 0 | 1041 |
  | Low at 1080p | 119.4 fps | 83.3 fps | 11 of 2331 | 8 | 773 |
  | Web (Compatibility, 960x540) | 80.7 fps | 35.7 fps | 58 of 1574 | 2 | 551 |

  With vsync off: 96.6, 118.0 and 127.3 fps. The smoke fix took the 1% low on High from 31.3
  to 62.5 fps.
- **Autopilot playtest** (three laps, real key inputs, weather on): Arcade 52.13 / 49.60 /
  49.70 s, Sport 52.63 / 50.10 / 50.13 s, Pro 55.67 / 53.17 / 53.07 s; no spins, no wall
  hits, no resets on any level.
- **Barrier test**: 91% of the speed kept at 24°, 82% at 43°, 75% in a square hit at
  95 km/h (58% before), five touches, no reset.
- **Windows build**: exe 109,190,144 bytes, pck 113,230,180 bytes; it started in 4.9 to 5.6 s
  and ran a demo race with no script errors.
- **Web build**: WebAssembly 39,514,754 bytes, pck 58,438,208 bytes. In headless Chrome
  (WebGL 2) it was ready in 18.5 s on the first load and 6.7 to 7.6 s afterwards, ran a demo
  race with the HUD and the storm, opened the pause menu on Escape and logged no errors.
- **Clean checkout**: a copy without `.godot` started through `play.bat`: the import ran
  first, then a demo race; ready in 5.6 s, no script errors.
- **Clip** `video/v2_06.mp4`: 2401 frames, 80.03 s, 1920x1080, 30 fps, H.264 and AAC stereo,
  121.0 MB; -14.5 LUFS, true peak -2.4 dBFS. In it: the front end (loading, title, settings,
  menu, mode select, garage), the countdown, 26 s at full speed from the green light through
  the storm front with lightning, a stop in the pause menu, the break into dawn fast-forwarded
  six times, the flag (1ST, 0:51.97; BRUTE 427 +1.97, PIKO TURBO +2.72, SHIRO RS +3.51; 188 km/h,
  38,678 drift points) and the results screen.

### Problems seen on the way

- Rendering 24 camera views behind the loading screen made the first frames slower (44 to
  52 ms), not faster. The real cause was the tyre smoke drawn over itself in front of the
  camera; the views are kept because they compile the shaders.
- The benchmark's frame-time histogram was only resized when vsync was off, so a vsync run
  printed thousands of "Out of bounds get index" errors (500 KB of log). Fixed.
- The first browser test hung after the title screen: the tab stopped answering and was
  dropped. With a deterministic run through the URL switches (`?demo&laps=1&music=0`) the
  page stayed responsive, and two later runs of the same page in the same headless browser
  were fine. The cause of the first hang was not established.
- A frame of 12 to 14 ms comes back every two seconds on this machine. It also appears in an
  empty Godot scene, so it is the machine, not the game.
- The "7 leaked textures" warning at exit did not appear in the exported Windows build.
- The first recording of the clip sat on the mode select for four minutes. The showcase script
  was written before step 5 put the mode select between the main menu and the garage, so its
  mouse never clicked a card. It now looks along the cards and clicks CIRCUIT RACE, and the
  recording ends with `--quit-after-real` because the showcase does not leave the results
  screen by itself. The clip was recorded again.

### Still weak

- Nobody has played the storm by hand. The grip on a soaked road (84%) was tuned with the
  autopilot, which stays clean on all three levels.
- The storm follows one fixed pattern in every race; a one-lap race has about ten seconds of
  thunderstorm.
- The web edition was tried in one headless Chrome on the build machine. It has not been
  tried in Firefox or Safari, on a phone or with a gamepad, and its frame rate on a real GPU
  in a browser is not measured.
- The WEB profile in the desktop's Compatibility renderer has a 1% low of 35.7 fps.
- Pro is three seconds a lap slower than Sport for the autopilot, and nobody has driven it.
- The clip fast-forwards the middle of the lap.
- Everything else in "Still weak" of steps 1 to 5 still stands.

---

## Step 7 — The trailer and the before/after (6 December 2026)

The last step of version 2. The brief: a new 60 to 75 s trailer of version 2 made in code, with the
new soundtrack, fresh captures of the new modes, the cars and the menus, and the logo; no place shown
over and over and none of the pale dawn frames that ended the step 6 clip; and a 20 to 30 s video that
puts the same moments of version 1 and version 2 next to each other. The game itself was not changed.

### What changed

- **The trailer** `trailer/rainline_trailer.mp4`. 72 s cut on the bar lines of the race music: a slow-motion
  cold open in the storm, the logo on the drop, the four cars on the turntable, the menu, mode select,
  settings and track card, the countdown with the cut on GO, then one section per mode (Circuit Race,
  Time Attack, Drift Trial, Elimination) with a feature card, twelve half-bar shots of the storm, the
  flag and the results, and the end card. It ends at night on a dark neon card.
- **Made in code** (`trailer/tools/`): `capture.ps1` records the seven captures with Movie Maker one after
  the other; `edl.py` is the edit list; `render.py` draws the picture (optical-flow slow motion, zooms,
  flashes, speed lines, feature cards, title and end card with the game's own logo); `audio.py` builds the
  mix; `check.py` checks the finished file; `build.py` runs the three in order; `compare.py` makes the
  before/after video; `music_probe.py` measures the bar grid of the soundtrack; `sheet.py` makes contact
  sheets. The captures are kept in `trailer/captures`.
- **The soundtrack of the trailer**: the title theme under the cold open, the race track "Harbour Burn"
  from its bar 28 for the whole body, the results theme under the end card, all cut on bar lines of their
  own track; the music-free game sound of every race shot under it (engine, tyres, rain, thunder, the
  countdown beeps); synthesised risers and hits; a third of a second of silence before the three big
  beats.
- **The before/after** `video/v1_vs_v2.mp4`: split screen, the archived version 1 showcase clip on the
  left and the version 2 captures on the right, five moments (title screen, garage, race start, night
  rain, tunnel) with the version 2 race music.
- **Captures** (`trailer/captures`, 1080p, 30 fps, music off, weather pinned to night rain or
  thunderstorm with `--force-dawn=0`): front end 36.0 s, garage 30.0 s, circuit race in rain 70.0 s,
  circuit race in the storm 61.0 s, Time Attack 32.0 s, Drift Trial 66.0 s, Elimination 49.0 s.
- `export_presets.cfg` excludes `trailer/*` from both builds; `trailer/.gdignore` keeps the editor from
  importing it.

### Why

- The step 6 clip was a recording of one run: it showed the same few corners, fast-forwarded the middle
  of the lap and ended in pale dawn frames. A trailer has to show the whole product in a minute, so
  every mode, every car and the front end get their own bars, and the weather is pinned to night.
- Cutting on the bar grid of the music means every cut is on a beat, and the three big moments (logo,
  GO, the storm) land on downbeats with a hit under them.
- Recording with the music off lets the game's own sound sit under the trailer music without two
  soundtracks fighting.

### Numbers

- **Trailer**: 2160 frames, 72.0 s, 1920x1080, 30 fps, H.264 and AAC stereo 48 kHz, 116.8 MB;
  -14.0 LUFS, true peak -1.8 dBFS, loudness range 5.2 LU. No black, frozen or silent spans. The last
  two seconds have a mean brightness of 40 of 255 and a mean saturation of 148 of 255: a dark neon
  card, no dawn.
- **Edit**: 42 bars of 1.7142 s (140.0 bpm, measured). 35 footage shots and two cards; 12 storm shots
  of half a bar (0.86 s). 28 of the 35 footage shots carry their own game sound (all but the garage
  and the menu shots).
- **Sync**: the logo cut is the brightest frame at 6.867 s and the kick at 6.870 s; the storm cut is at
  53.133 s and the kick at 53.160 s.
- **Mix**: in the race sections the game sound sits 9 to 11 dB under the music (it was 13 to 21 dB under
  in the first mix); the music ducks up to 3 dB under engine peaks, on average 0.3 to 1.2 dB.
- **Captures**: 344 s in total, 543 MB.
- **Time Attack ghost**: the capture was recorded against a 51.00 s ghost lap (driven at
  `--demo-pace=1.06`), so the ghost pulls away instead of sitting beside the car.
- **Before/after**: 21.9 s, 1920x1080, 30 fps, 657 frames, 18.4 MB; -14.0 LUFS, true peak -3.3 dBFS.
- **Clean checkout**: a copy of the project without `.godot`, the builds, the clips, the trailer work and
  the test screenshots (1,929 files) started through `play.bat`: the import ran first, then the game
  (ready in 7.1 s, loading, countdown, race); 71 s in all, no script errors or warnings.

### Problems seen on the way

- `--start-s` (skip to a point on the lap) does not pass checkpoints, so Elimination knocks nobody out,
  and it leaves the trackside cameras pointing at walls. Every race capture starts from the grid.
- The first Time Attack capture was against a ghost 0.7 s behind the car: the split read +0.00 and the
  ghost drove beside the car. It was recorded again against a faster ghost.
- The loading card with the track map is clean for only 0.9 s; it is played at 0.64 times speed to fill
  a bar, with a slow push-in so the card is not a still image.
- The game's "DEMO · SELF-DRIVING" badge is part of every race capture. It is masked in the race shots
  of the trailer (the strip under the nitro bar is rebuilt from the rows above and below it).
- ffmpeg's text output could not be decoded under the console code page with the Cyrillic folder names,
  and the checker asked for a raw pixel format this ffmpeg build does not have. Both fixed.
- The before/after script wrote its end card before the five segments, and its intro text overlapped
  itself. Fixed and rendered again.
- The version 1 clip does not deliver its first three seconds when it is decoded from the start, but
  does when it is sought into. The moments were picked on the seek path and checked on the frames.
- OpenCV's `imwrite` fails silently on a path with Cyrillic letters; the test images were written
  with Pillow instead.

### Still weak

- The trailer shows the game's own demo driver, not a person, and the badge that says so is masked.
- The mix was balanced by measurement, not by ear. The game sound is cut with each shot, so the engine
  note jumps at every cut.
- One corner (the TEA HOUSE corner) comes up in three sections of the trailer with different cars and
  cameras; the tunnel, the hairpin and the start grid each appear once.
- Slow motion is optical-flow interpolation of 30 fps captures, not a high-speed recording.
- The title, end and feature cards use the bundled Rajdhani font; the desktop game uses the system font.
- The before/after video uses version 1's recorded showcase clip, with its own HUD, and the moments
  were matched by hand.
- Everything else in "Still weak" of steps 1 to 6 still stands.

