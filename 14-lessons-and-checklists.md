# 14. Lessons and checklists

This chapter collects the lessons that cost BunkerVR the most time. Each one says what went wrong and what to do
instead. After them come checklists you can copy into your own project. The other chapters explain the techniques in
depth; read this one before you start, and again before you release.

## Lessons that cost the most

### The view

- **Nothing may move the player's view.** A flat game's camera does many small things on its own: it slides into a
  cutscene, rolls when the player is hit, turns toward a scripted event and bobs while walking. Each is mild on a
  monitor and disorienting in a headset. Find every place the game moves the camera, and turn each one into a blink
  (a short fade to black, the move made while the view is dark, then a fade back in), a screen placed in the room, or
  nothing at all. See [08. Comfort](08-comfort.md).
- **Change the resolution calmly.** BunkerVR's first dynamic resolution changed the image size several times a
  second. On a Rift the picture seemed to lose its depth and glitch, partly because the Rift's reprojection
  (Asynchronous Spacewarp) shares the graphics card and reacted to every change. Change resolution in a few fixed
  steps, wait before stepping back up (BunkerVR waits for 1.5 s of headroom), and wait longer after a step up that had
  to be undone. BunkerVR's test runtime has no reprojection, so this could only be seen in a real headset. See
  [03. The picture in the headset](03-the-picture-in-the-headset.md) and [09. Performance](09-performance.md).
- **Smooth by time, never by frames.** A filter that keeps 90% of the last frame's value moves at a different speed
  at 72, 90 and 120 Hz, and slows down exactly when the frame rate drops. Give every smoothing a time constant in
  seconds and work out each frame's share from the frame's length.

### The body and the hands

- **Take positions on a trigger pull, never by waiting for stillness.** A calibration that waits for the player to
  hold still never knows when they are ready, and real hands are never still. Tell the player what pose to take, and
  measure it when they pull the trigger.
- **Grip offsets are world-sized.** When the game's world is scaled to the player's height, every grip offset, reach
  and limit at the hands is in game units. Multiply offsets measured in real life by the world scale, and divide game
  distances by it before comparing them with a limit in real meters.
- **Check whether your engine's matrix getters return rows or axes.** BunkerVR's engine returns rows from
  `GetRight`, `GetUp` and `GetForward`; the true axes need a matrix multiply. If a hand turns the right way around one
  axis but the wrong way around another, this is usually why.
- **When a held item looks wrong, check the hand before the item.** The game locks the item to a socket in the hand,
  and that socket moves with each item's animation. Compare the drawn hand with the real controller first.
- **Give every grip its own finger pose, and look at it from every side.** A grip that looks right from the player's
  eyes can show fingers through the handle from the side, and players notice that in videos.
- **No see-through "ghost hands".** A second, transparent hand showing where the controller really is answers a
  problem the player should not have. Fix the reason the drawn hand is in the wrong place instead.

### The frame

- **Draw both eyes in one game frame.** Drawing the left eye on one frame and the right eye on the next halves the
  rate at which each eye updates and splits moving objects into two places. Render the scene twice inside one game
  frame, and reuse for the second eye whatever cannot differ between the eyes (shadow maps, occlusion results).
- **Never create or destroy engine objects every frame.** BunkerVR's engine destroys a physics shape by searching
  every shape in the level. Remaking the hands' touch spheres each frame cost 0.54 ms in one level; keeping them and
  moving them brought that to 0.08 ms. Create objects once, move them afterwards, and load anything you will create
  later when the level loads.
- **SteamVR allowed only 16 swapchains per application in the versions BunkerVR was tested with.** A 17th panel
  silently never appeared. Keep everything except the two eye images in textures of your own and draw those into the
  eye images, instead of giving each panel a swapchain.
- **Measure on an idle PC, before and after.** Two runs of the same build can differ by 2 to 4%. A change smaller than
  that is noise: run each side more than once, and compare against the last release in the same places.

### Input

- **Press the game's keys by the character they type, not by key position.** BunkerVR first pressed keys by their
  position on a US keyboard, and players with a French (AZERTY) keyboard could not walk forward or left. Find the key
  that types the bound character on the player's keyboard layout, and press that one.
- **Keep held buttons held across pauses and menus, and release everything if the game dies.** A key that the mod
  holds down stays down in Windows after a crash. A small watcher program that releases every held key when the
  game's process ends fixes this.
- **Runtimes report the floor differently.** Through Virtual Desktop, SteamVR put the room's origin exactly on the
  floor. BunkerVR's sanity check rejected that floor, so one player was asked to measure it again every session.
  Accept a floor when the head is well above it (BunkerVR: more than 0.8 m).
- **Tracking glitches look like real movement.** On a Rift, the tracked head once jumped about 60 cm in a single
  frame. BunkerVR now treats a height change of more than 20 cm in one frame, faster than 8 m/s, as a tracking jump.
  Set limits like these from recordings of real play, so that a real fast crouch is never mistaken for a glitch.

### Mechanics

- **Follow the game's own animation for each job.** If the flat game shows the hand pulling a pin, sliding a bolt or
  winding a watch in a certain way, the VR hands do it the same way. Items that do the same job give the same result.
- **Change the method, not the numbers.** BunkerVR's fuel tap lever failed six times in the headset, each time after
  its hand pose and thresholds had been tuned again. Rebuilding it on the same grab-and-turn model the doors use fixed
  it. When a gesture keeps failing, the design is wrong, not the numbers.
- **Base each mechanic on native VR games.** Before designing an action, look at how two or three games made for VR
  handle it, and write down where each idea came from.
- **Use visual cues only where they are needed.** BunkerVR highlights only the medkit, with the game's own highlight,
  and only while hints are on. When everything glows, nothing stands out.

### The player and their settings

- **Defaults, not options.** Every option is another combination to test. Make one intended version of each core
  mechanic, and add an option only when players need a real choice. Comfort is the default, but a "No Comfort" choice
  stays for players who want it.
- **Never change the player's settings while they play.** If the game's graphics are too heavy for VR, lower them
  once, on a first install, in the main menu, and never touch them again.
- **Testers do not run your settings.** One tester saw double vision whenever they were hurt. The cause was the
  game's image-trail effect, which is on by default but had been turned off on the developer's PC long before.
  Compare a tester's settings file with the game's defaults before guessing.
- **Answer players.** Two weeks of silence on a bug that is already fixed looks the same as no fix.

### Testing and debugging

- **Read the logs before guessing.** BunkerVR's early wrong guesses all skipped the logs.
- **Trust the log over the screenshot.** In a dark screenshot, a monster created by the mod's test tool looked like
  the level's real one. A single log line ("No path nodes found") showed it had no navigation data at all: the engine
  hands that data out only when a level loads. Use the level's own objects where you can.
- **Write test notes to a log that is written to disk at once.** The game's log is written in blocks, so a test that
  looked for a line in it during a run found nothing. The mod's own log writes every line immediately.
- **Some engine objects stop updating by themselves.** A trigger area's update ran once and never again until it was
  told to stay awake. When something only works the first time, check whether the engine stopped updating it.
- **Save the headset logs before automated runs.** Every game start pushes older logs out, including the one from
  the real headset session you wanted to read.

### Shipping

- **Ship patches, not the game's files.** If the license forbids redistributing the game's scripts, ship only your own
  lines and where they go, and apply them to the player's own copy only if it is the exact version you made them for.
  See [11. Shipping a mod](11-shipping-a-mod.md).
- **Your commit email is public.** GitHub keeps commits reachable by their ID even after a force push, so rewriting
  history does not remove a leaked email address. A fresh repository did. Turn on GitHub's email privacy before the
  first push.
- **Stay free.** The best-known takedown of VR mods, Take-Two's in 2022, hit mods whose builds were offered to paying
  supporters. Keep the mod free, add a clear "not affiliated" notice, and take donations that unlock nothing.

### Working

- **One thing at a time, finished.** A change is done when its own test passes, the full test suite passes, someone
  other than its author has read it, and it has been checked in the headset. Then start the next thing.
- **Respect line endings.** The game's scripts use Windows line endings (CRLF). A tool that rewrites line endings
  turns a one-line change into a whole-file change and can break the patch that ships it.
- **Count before and after a scripted edit.** A scripted search-and-replace once misread its list of replacements and
  changed every "t" in a notes file to "h". Before trusting a scripted edit, count what you expected to change and
  check that nothing else changed.
- **Never edit a script while an automated test run is using it.**

## Checklists

### The first week of a new VR mod

- [ ] Day 1: study the game's folder: its exe, the DLLs it loads, its graphics API, its script files, its update
      history. Start a git repository that holds only the mod's own files.
- [ ] Day 1: start your notes: a page of the hooks you will need, an index of your notes, and a log entry for each
      change.
- [ ] Day 2: the proxy DLL with a log, the hooks found by byte patterns, and the watcher program
      ([02. Getting into the game](02-getting-into-the-game.md)).
- [ ] Day 2: point a test OpenXR runtime at the game, so it can run without a headset
      ([10. Testing without a headset](10-testing-without-a-headset.md)).
- [ ] Days 3-4: the picture in the headset: both eyes drawn in one frame, the game's interface on a panel, and the
      first eye image saved automatically.
- [ ] Day 5: controllers, keys pressed by layout, turning, recentering, and the first automated replay of a mechanic.
- [ ] Day 6: a direct line between the mod and the game's scripts, if it has them
      ([05. Talking to the game's code](05-talking-to-the-game.md)).
- [ ] Day 7: the first real headset session, with a list of checks to answer.

### Every change

- [ ] It does one thing.
- [ ] The static checks pass: the scripts compile against the game's API, the tripwires (searches for past mistakes)
      find nothing, and line endings are unchanged.
- [ ] Its own automated test passes in the game.
- [ ] The full suite of replays passes.
- [ ] Someone other than its author has read the diff.
- [ ] A check is written for the headset if the change affects anything the player sees or feels.
- [ ] It is committed on its own, with a message that says what changed and why.

### Before a release

- [ ] The build being packed is the player build: no debug runtime, no developer menus.
- [ ] The full suite passes on the player build.
- [ ] Performance is no worse than the last release in the same places.
- [ ] The installer's tests pass, including an update over the last release and an uninstall.
- [ ] Someone has played the player build in a headset, installed by the new installer.
- [ ] The changelog lists what was added, changed and fixed, and any controls that changed.
- [ ] The public export contains no private details: names, local paths, emails, internal notes.
- [ ] The release stays a draft until the repository is pushed, so its tag lands on the right commit.

### When a player reports a bug

- [ ] Thank them, and ask for the logs zip and a mark at the moment it happened.
- [ ] Read the logs before guessing.
- [ ] Compare their game settings with the defaults.
- [ ] Reproduce it with a test run, or by playing back the motion recorded with their mark.
- [ ] Fix it, add a replay or a tripwire so it cannot come back, and tell them which version has the fix.

## Further reading

- [Resources](resources.md): specs, tools, communities and a glossary.
- [BunkerVR's source](https://github.com/EdittheWall/BunkerVR): the mod these lessons come from.
