RAINLINE version 2 - step 3 of 7. Version 1 (your current game) is archived separately, so you may change this project freely in place (same folder, same scripts). The player's wish for the whole of v2 is a real, polished product, not a demo. House rules, as before: run, screenshot, play, fix; ONE Godot window at a time at most 1280x720 while testing, close it at once; do not ask questions, decide yourself; NEVER kill processes you did not start (no taskkill by image name, no Stop-Process by name); keep `docs/V2_NOTES.md` updated with one short section per step (what changed, why, numbers, problems you saw) - it is used to tell the story of the project. Keys are not available and not needed.

The player: "the interface is not like a real game at all, there is no intro, no animations". Make it feel like a shipped game:
- An app icon (Windows .ico and the project icon) and a logo you design in code — the RAINLINE wordmark plus a symbol; use them in the window title bar, taskbar, exe and menu.
- Boot sequence: short studio logo sting, then an animated title screen (city flyover in the rain, logo reveal, "press any key").
- Main menu with motion: animated transitions between screens, hover/select animations and sounds, a background that lives (cars passing, rain on the camera).
- Loading screen with tips, race start camera fly-by and countdown animation, a results screen with animated counters and a podium, pause menu that blurs the game.
- HUD redesign: clean speedometer with rev bar and gear, position, lap, drift score popups, nitro bar, minimap.
Everything must work with mouse, keyboard and gamepad. Record `video/v2_03.mp4` (60 s): from launch through intro, menus, garage, race start to results.

When done, finish with a short final message: what changed, the measurable numbers, what is still weak. Make sure `play.bat`-style launching (`godot --path .`) still works from a clean checkout.
