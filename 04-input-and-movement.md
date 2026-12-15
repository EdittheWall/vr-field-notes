# 04. Input and moving around

This chapter covers everything between the player's real body and the game's controls: the OpenXR action system,
which controllers to bind, how a mod drives a flat game that only understands a keyboard and mouse, walking, turning,
crouching and jumping, recentering, the floor, seated and standing play, measuring the player, tracking glitches and
haptics. Input is where a flat-to-VR mod first meets thousands of different setups (headsets, runtimes, keyboard
layouts, chairs and rooms), so most of the bugs players report in the first week are input bugs.

## The OpenXR action system

OpenXR does not let an application read "the A button" directly. The application describes what the player can do
(actions) and suggests which control on each kind of controller should feed each action; the runtime decides what
is actually bound. The pieces:

| Piece | What it is | BunkerVR |
|---|---|---|
| Action set | A named group of actions that are active together | One set, `bunkervr` |
| Action | One thing the player can do, with a type: boolean, float, 2D vector, pose, or vibration output | Hand pose, aim pose, grip squeeze, trigger, two sticks, seven buttons, two touch sensors, Index grip force, haptics |
| Subaction path | Which hand an action is read for (`/user/hand/left`, `/user/hand/right`) | Set on every per-hand action, so one action serves both hands |
| Interaction profile | A controller family, such as `/interaction_profiles/oculus/touch_controller` | Touch, Valve Index, and the simple controller |
| Suggested binding | "This action is fed by this control on this profile" | 29 bindings for Touch, 31 for Index, 4 for the simple controller |
| Action space | A pose action turned into a space you can locate, the same way you locate the head | One grip space and one aim space per hand |

The order matters. Create the action set and its actions, suggest bindings for every profile you support, then
attach the action set to the session with `xrAttachSessionActionSets`. Attaching freezes the bindings: a later
suggestion fails with `XR_ERROR_ACTIONSETS_ALREADY_ATTACHED`. Action spaces can be created before or after
attaching. Each frame, call `xrSyncActions`, then read the states with `xrGetActionStateBoolean`, `...Float` and
`...Vector2f`, and locate the hand spaces at the frame's predicted display time.

```cpp
// One action set; per-hand actions use subaction paths so one action serves both hands.
XrPath Path(const char* s) { XrPath p = XR_NULL_PATH; xrStringToPath(g_instance, s, &p); return p; }

bool MakeAction(XrActionSet set, XrActionType type, const char* name, const char* label,
                bool perHand, XrAction& out)
{
    static XrPath hands[2] = { Path("/user/hand/left"), Path("/user/hand/right") };
    XrActionCreateInfo info{ XR_TYPE_ACTION_CREATE_INFO };
    info.actionType = type;
    strncpy(info.actionName, name, XR_MAX_ACTION_NAME_SIZE - 1);  // a stable key: never rename it
    strncpy(info.localizedActionName, label, XR_MAX_LOCALIZED_ACTION_NAME_SIZE - 1);
    info.countSubactionPaths = perHand ? 2 : 0;
    info.subactionPaths = perHand ? hands : nullptr;
    return XR_SUCCEEDED(xrCreateAction(set, &info, &out));
}

// Setup: actions, then bindings for every profile, then attach (the bindings freeze here).
MakeAction(set, XR_ACTION_TYPE_POSE_INPUT,  "hand_grip",    "Hand position", true,  g_gripAction);
MakeAction(set, XR_ACTION_TYPE_FLOAT_INPUT, "grab_squeeze", "Grab",          true,  g_squeezeAction);
MakeAction(set, XR_ACTION_TYPE_VECTOR2F_INPUT, "move",      "Walk",          false, g_moveAction);
SuggestTouch(); SuggestIndex(); SuggestSimple();
MakeHandSpaces();                                 // may also come after attaching
XrSessionActionSetsAttachInfo attach{ XR_TYPE_SESSION_ACTION_SETS_ATTACH_INFO };
attach.countActionSets = 1; attach.actionSets = &set;
xrAttachSessionActionSets(g_session, &attach);
```

### Three rules that are painful to learn by accident

**One bad path spoils the whole list.** `xrSuggestInteractionProfileBindings` takes a whole list of bindings for one
profile. If any path in it is not defined for that profile (by the core specification or by an extension you
enabled), the call fails with `XR_ERROR_PATH_UNSUPPORTED` and none of the list takes effect. A typo, a path from a
newer version of the specification, a path from an extension you forgot to enable, or a runtime that does not follow
the specification to the letter can cost you the whole Touch layout. BunkerVR orders each list with the newest or
least certain controls at the end. If the runtime refuses the list, it offers shorter and shorter lists until one is
accepted, logs how many bindings were taken, and turns off the features that lost their control.

```cpp
// Newest controls last. If the runtime refuses the full list, offer shorter ones.
static const uint32_t kSizes[] = { 29, 27, 21, 19, 17, 16, 15, 13, 11, 10, 8, 4 };
for (uint32_t n : kSizes)
{
    XrInteractionProfileSuggestedBinding s{ XR_TYPE_INTERACTION_PROFILE_SUGGESTED_BINDING };
    s.interactionProfile = Path("/interaction_profiles/oculus/touch_controller");
    s.suggestedBindings = touchBindings;
    s.countSuggestedBindings = n;
    if (XR_SUCCEEDED(xrSuggestInteractionProfileBindings(g_instance, &s)))
    {
        Log("Touch: the runtime accepted %u of 29 bindings", n);
        // Features whose control was cut off are switched off, not left broken.
        g_thumbTouchBound   = n >= 27;   // thumb sensors on the stick and buttons (the thumb rests are 28-29)
        g_triggerTouchBound = n >= 21;   // the trigger's touch sensor
        g_hapticsBound      = n >= 19;
        break;
    }
}
```

Suggest each profile in its own call, so a refusal on one profile never costs you another.

**Action names are keys.** SteamVR saves a player's custom bindings under your action names. Rename an action after
release and every saved rebind for it silently stops working. For this reason BunkerVR's A-button action is still
named `holster`, from an early layout, long after A stopped drawing the revolver, and its B-button action is still
named `crouch` although B opens the inventory. Change the localized label, never the name.

**An inactive action is not a released button.** When the session loses focus (the headset's own menu or SteamVR's
dashboard is open), `xrSyncActions` returns `XR_SESSION_NOT_FOCUSED` and every action reads `isActive = false`
with a value of zero. A controller that switches off does the same for its own hand. Code that reads that zero as
"the grip opened" drops everything the player holds. See
[Held buttons, focus, pauses and crashes](#held-buttons-focus-pauses-and-crashes) below.

### Find out what you actually got

Two calls tell you what the runtime did with your suggestions. Log both:

- When `XR_TYPE_EVENT_DATA_INTERACTION_PROFILE_CHANGED` arrives, call `xrGetCurrentInteractionProfile` for each hand
  and log the profile path. A line such as "the left hand's controller is now read as
  `/interaction_profiles/oculus/touch_controller`" is the first thing to look for in a player's log.
- `xrEnumerateBoundSourcesForAction` returns zero sources for an action that has no control at all with the current
  bindings. Call it after a sync, log every such action, and adapt. BunkerVR uses it to find out whether the left
  menu button reaches the game, and changes what its in-headset controls page says when it does not.

## Which controllers to bind

> **In BunkerVR:** three profiles are suggested.
>
> | Profile | Bindings | Notes |
> |---|---|---|
> | `oculus/touch_controller` | 29 | Poses, grip and trigger values, both sticks, stick clicks, A, B, X, Y, menu, haptics, the trigger's touch sensor, and the thumb's touch on the stick, the face buttons and the thumb rest |
> | `valve/index_controller` | 31 | The same layout by position: the left A and B do Touch's X and Y, a firm press on the left trackpad is the menu button, and the handle's squeeze force starts a grab |
> | `khr/simple_controller` | 4 | Poses only, as a last resort so the hands are at least visible |

Other controllers reach a mod through the runtime's remapping. In BunkerVR's testing, PlayStation VR2 Sense
controllers work through SteamVR with the Touch bindings, so the public controls page tells those players to follow
the Touch layout by position. A Pico 4 streamed through Virtual Desktop into SteamVR plays with the same bindings,
and so does a Quest over Link or Steam Link. Valve documents the same idea for its newer hardware: when a game has no
binding for the Steam Frame controller's own profile, SteamVR looks for a binding for OpenXR's generic controller
profile, then for a Touch binding, and remaps it onto the Frame controller.

That remapping is a convenience, not a promise. The risks:

- **Vendor runtimes with their own profiles.** A headset maker's own OpenXR runtime can present its controllers
  under a profile you did not bind, with no remapping onto one you did. The player then gets hands with no buttons.
  BunkerVR binds only profiles it can test, and points players of such runtimes to SteamVR.
- **Profiles you could add.** OpenXR 1.1 made several more controller profiles part of the core specification,
  among them Meta's Touch Pro and Touch Plus, the Pico 4 and Pico Neo 3 controllers, HP's Reverb G2 controller and
  HTC's Vive Cosmos and Focus 3 controllers. Each one you add is another list the runtime can refuse on its own, so
  suggest each in its own call and test each one before a player sees it. An OpenXR runtime of your own for testing
  ([chapter 10](10-testing-without-a-headset.md)) that can present a chosen controller profile is the cheap way to
  test them. BunkerVR's test runtime runs its test suite with Touch and with Index controllers.
- **Buttons the system keeps.** On SteamVR, the left Touch controller's menu button opens SteamVR's dashboard, not
  your game's menu. BunkerVR puts the game's menu on Y as well (hold Y to recenter) and documents the menu button as
  "on SteamVR, use Y".

### The Valve Index grip

Index controllers sense each finger, so a hand resting closed around the handle reads a high grip value without any
squeeze. If the grip value alone starts a grab, Index players pick up whatever their resting hand touches. BunkerVR
binds the handle's `squeeze/force` to an action of its own. Until the force passes 0.2, a closed hand's grip value is
capped at 0.5, below the 0.6 that starts a grab. Once the grab has started, the player keeps hold for as long as the
fingers stay closed. The public controls page says it plainly: close your fingers around the handle and give it a
light squeeze.

### Thresholds with a gap

Analog grips and triggers drift and tremble. With a single threshold, a hand that rests near it grabs and drops
every few frames. BunkerVR counts a grip as pressed above 0.6 and as released only below 0.35. The same idea, called
hysteresis, recurs throughout the mod (the sticks' fire and re-arm points, the crouch depth): one threshold to go in,
a looser one to come out.

## A control scheme

Keep buttons few. A VR mod's controls are mostly hands: reach, grip, pull, push, turn. Buttons are for things the
body cannot do (walking across a level, opening the pause menu) and for the game's own systems that have no physical
form (the inventory). Meta's PC store guidelines recommend picking things up with the grip button rather than the
trigger (VRC.PC.Input.8), and players expect it in every VR game.

> **In BunkerVR (Touch controllers, from the public controls page):**
>
> | | Left controller | Right controller |
> |---|---|---|
> | Thumbstick | Move. Click: sprint | Turn. Up: jump, or stand up from a crouch. Down: crouch |
> | Grip | Grab, hold, take | Grab, hold, take |
> | Trigger | Use what the hand holds, such as the lighter | Use what the hand holds, fire |
> | X / A | X: put away what you're holding | Hold A and flick: open the revolver. Hold A with the shotgun: check its shells |
> | Y / B | Y: the game's menu. Hold Y: recenter your view | B: the inventory |
> | Menu button | The game's menu (on SteamVR, its dashboard instead: use Y) | |
>
> Everything else is done by hand: doors, drawers, wheels, ladders, ledges, keys, the guns' reloads. A small label
> at the hand says what to do until the player has done it three times.

Give each button one clear job (X always puts away what the hand holds). Change a button's meaning only where the
context is unmistakable: in BunkerVR, A and X combine and drop items only while the inventory is open. Keep a debug
chord that nobody presses by accident. In BunkerVR, holding the left stick in and clicking the right stick drops a
"mark" in the logs for bug reports, with the last two minutes of motion and a capture of both eye images.

Map every "press any button" screen to the buttons players actually press. BunkerVR's loading screens end with
"Press a button to continue...", but the game accepted only its interact button there. Only a squeeze worked, and A,
the button most players try first, did nothing. A fresh press of A or X on that screen now sends one short click of
the game's interact button.

## Driving a flat game: pressing its keys

A game with no VR code understands a keyboard, a mouse and maybe a gamepad. Unless you rewrite its input layer, the
mod has to press keys and move the mouse on the player's behalf. This is less fragile than it sounds, but it has
traps.

### Press by the character, not the key position

Windows' `SendInput` with `KEYEVENTF_SCANCODE` presses a physical key position. Many games do not read positions:
they read the character the key types on the current layout. SDL's key codes work that way, and Amnesia: The Bunker
binds its actions to them. On a French AZERTY keyboard, the position where a US keyboard has W types Z, and the
position of A types Q. A mod that presses the positions of W and A therefore sends Z and Q. This game leans on Q, so
AZERTY players of BunkerVR could not walk forward or left: pushing the stick forward did not walk, and pushing it
left tilted their head. The fix:

1. Know what the game binds each action to. BunkerVR's script bridge tells the DLL each time the game's input script
   binds a key (`cVR_KeyBound`), so rebinds made by the player are followed too. Until the first report arrives, the
   game's default bindings are used.
2. Keys that have the same position on every layout (Space, Tab, Shift, Ctrl, the arrows, the keypad, the F-keys)
   keep a fixed scan code.
3. For a key that types a character, search the keyboard's character keys for the one that types that character on
   the layout the game's window uses right now, the way SDL builds its own key map.
4. Release a key at the position where it went down, even if the layout changed in between.
5. On a layout with no such character (Russian has no Latin letters), fall back to the virtual key's position.

```cpp
// The scan code of the key that types `typed` (lower case) on `layout`, searched the way SDL maps keys.
// 0 if no character key on this layout types it.
UINT PlaceTyping(wchar_t typed, HKL layout)
{
    static const UINT kRows[][2] = { {0x02,0x0D}, {0x10,0x1B}, {0x1E,0x29}, {0x2B,0x35}, {0x56,0x56} };
    for (const auto& row : kRows)
        for (UINT scan = row[0]; scan <= row[1]; ++scan)
        {
            UINT vk = MapVirtualKeyExW(scan, MAPVK_VSC_TO_VK, layout);
            if (vk == 0) continue;
            UINT ch = MapVirtualKeyExW(vk, MAPVK_VK_TO_CHAR, layout) & 0x7FFF;  // dead keys set the top bit
            if (ch >= 'A' && ch <= 'Z') ch += 'a' - 'A';                       // letters come back upper case
            if (ch != 0 && ch == (UINT)typed) return scan;
        }
    return 0;
}

HKL GameLayout()  // the layout of the game window's thread, not the mod's (call with the game's GL context current)
{
    HWND w = WindowFromDC(wglGetCurrentDC());
    return GetKeyboardLayout(w ? GetWindowThreadProcessId(w, nullptr) : 0);
}
```

You can test this without changing the PC's own layouts. Each Windows layout is a DLL in System32 (`kbdfr.dll`,
`kbdgr.dll`, ...), and its tables can be read through its exported `KbdLayerDescriptor` function without installing
it as an input layout. BunkerVR has an internal checker that runs its position search over the US, UK, French,
Belgian, German, Swiss French, Dvorak and Russian tables and compares each result with the expected scan code.

### Mark your own input, and keep everyone else's out

Put a marker value in the `dwExtraInfo` field of everything the mod sends. A low-level keyboard and mouse hook can
then tell three sources apart: the PC's real keyboard and mouse, the mod, and other programs that inject input.

> **In BunkerVR:** the PC's own keyboard and mouse are kept out of the game while it is played in the headset, so a
> knock of the mouse does not swing the view. This is the **Keyboard and Mouse** option, off by default; Ctrl+F12
> switches it at any time. Alt combinations, the Windows keys and F1 to F12 still get through. Input injected by
> other programs (SteamVR's laser mouse, Steam's controller emulation) is kept out too while the headset has the
> game in focus, so the controllers drive the game through the mod alone.

### Key combinations other software listens for

The keys you press are seen by more than the game. Steam's overlay opens on Shift+Tab by default. BunkerVR's sprint
is the game's Left Shift and its inventory is Tab, so pressing B while sprinting opened Steam's overlay, which cannot
be seen in the headset and takes the keys the controllers press. In BunkerVR's testing, releasing Shift in the same
frame as Tab went down was not enough: the overlay appears to check Tab once per presented frame and to judge Shift
by the key messages the game's window has already read. BunkerVR keeps the two keys apart by 150 ms and three input
updates, ends a sprint before the inventory's Tab, and, if the overlay is open anyway, closes it with B by sending
Steam's own Shift+Tab, one key every 150 ms.

Also check what the game itself does with a held key. In this game, Tab held for 0.4 seconds is the health check, so
the mod's Tab is a tap of at most 150 ms however long B is held.

### Toggles become holds

Flat games often let players choose between "toggle" and "hold" for sprint, aim, crouch and use. With hands, holds
are natural and toggles fight the mod's own logic. While VR runs, BunkerVR reads all of the game's accessibility
toggles as holds and hides those options. It does not rewrite the player's saved values, so flat play keeps them.

### Turning by the mouse

If the game turns with the mouse, a smooth turn is a stream of mouse movement counts. Two problems follow. First, the
game's mouse smoothing and sensitivity decide the turning speed, which you do not control. Second, while the game
uses the mouse for something else, mouse turning does nothing; in this game, the mouse swings a door the hand holds.
In those moments BunkerVR turns the character through its body script instead, at a speed it measures from the
player's own smooth turns. Once a turn has stopped, it compares the mouse counts it sent with how far the game's
camera turned, moves its stored value a third of the way toward that result, and saves it. Turning speed then stays
the same whether or not a hand holds a door.

## Held buttons, focus, pauses and crashes

A mod that presses keys for the player holds some of them down for seconds at a time: the walking keys, a mouse
button while aiming, a grab. Every way the game can stop listening is a way to leave a key stuck or to turn a held
grip into a dropped item. These are the cases BunkerVR found and fixed in its own code:

| Case | What went wrong | The rule |
|---|---|---|
| The game's window is no longer in front | The left mouse button stayed down for the whole PC; carried things dropped | Release every key and button the moment the window is not in front; leave the hands' state alone |
| The headset's own menu opens | Actions read inactive, which looked like both hands opening: an armed grenade dropped at the player's feet | While the session is not focused, freeze the hands. When focus returns, a hand that opened in the meantime lets go quietly: no throw, no put-down |
| A squeeze in a paused menu with no hand pointing | It clicked whatever menu button the cursor last rested on | The play code presses nothing while the game is paused |
| X still held as the inventory opens | It dropped the selected item | A press counts in a context only if it began there |
| A held to leave the pause menu | The character jumped as the game resumed | The same: a fresh press after any menu |
| The other hand points at a menu | The first hand dropped what it carried | Change only the pointing hand's state |
| A click lands on another window: SteamVR's status window (players can set it to stay on top), or the dashboard's laser mouse while the session is visible but not focused | The game's window was no longer in front, and from then on none of the mod's input reached the game | While the headset has focus, bring the game's window back to the front after 0.4 s (unless the PC's own mouse or keyboard was used in the last 5 s, or Steam's overlay is open), and check which window is under the pointer before each click |
| The game crashes or is killed | Nothing of the mod runs any more, so held keys stay down for the whole PC | A watcher process outside the game |

The last row needs a second program, because a crash runs none of your cleanup code. BunkerVR starts
`BunkerVR_watch.exe` beside the game. The DLL writes what it holds (each key and mouse button) into shared memory,
and the watcher waits on the game's process handle. When the game ends, however it ends, the watcher sends a key-up
for everything still held and logs the exit code. If the game draws no frame for a while with something held (a hang
or a long load), the watcher lets go too and tells the mod, which presses again whatever it still wants once the game
runs again.

```cpp
// The watcher's core: wait for the game, then let go of whatever the mod still holds.
int wmain(int argc, wchar_t** argv)
{
    DWORD pid = (DWORD)_wtoi(argv[1]);
    HANDLE game = OpenProcess(SYNCHRONIZE | PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
    WatchShared* held = OpenSharedHeld(pid);          // a file mapping the DLL writes into
    while (WaitForSingleObject(game, 500) == WAIT_TIMEOUT)
        if (NoFrameFor(held, kStallMs) && AnythingHeld(held)) LetGoAll(held, /*tellMod*/ true);
    LetGoAll(held, false);                              // the game ended, normally or not
    DWORD code = 0; GetExitCodeProcess(game, &code);
    Log("the game ended, exit code 0x%08X", code);
    return 0;
}
```

## Walking

The left thumbstick walks (this chapter calls it "the stick" from here on). Three decisions shape how walking feels.

**Which way is forward.** "Forward" is either where the player looks, or where the left controller points, so that
the player can look around while walking. BunkerVR offers both (Movement Direction: Head or Left Controller). Two
details:

- A head looking far down has almost no horizontal forward direction. BunkerVR takes the head's forward direction
  laid flat and adds the head's up direction in proportion to how far the head tips, so the walking direction stays
  known while the player watches their feet.
- A controller pointing nearly straight up or down has no useful direction either; BunkerVR falls back to the head.

**Analog speed.** Pressing W, A, S and D gives eight directions, all at full speed. BunkerVR still presses those keys,
because the game's own rules about when the player may move depend on them; each key goes down when the stick's
direction leans at least 0.38 toward it. The mod also hands the exact push to the game's player script, which walks
by it: in any direction, and slowly for a small push. The dead zone is a quarter of the stick's travel, because a worn
stick can rest about 0.17 off its center when nobody touches it. The first dozen walk starts of each session are
logged with the raw stick value, so a drifting stick shows up in a player's log.

**The character turns under the player.** In this game the character turns only with the right stick. A player who
has turned their real body and walks "forward" is, to the game, walking sideways: the legs play the sideways
animation, and the game's sideways speed is lower (running: 5.25 m/s forward, 3.4 sideways, 2 backward), which bends
the path. So while the stick walks, BunkerVR's body script turns the character toward where the head faces, at most
about 140 degrees a second, and the DLL turns its own "straight ahead" by the same amount in the same update. The
view, the hands and what they hold do not move; only the character's hips come round under the player.

Sprint is a click of the left stick. It stays on until the stick is released, so the player does not have to keep the
stick pressed in while pushing it, and a second click stops it. A real duck ends a sprint, as the game's own crouch
does.

Measure the game's own acceleration too. Flat games ramp walking up and slide to a stop, and in a headset the player
feels that as motion they did not ask for. Compare speeds in real meters per second, dividing the game's speeds by the
world scale. In BunkerVR the game accelerates at 8 m/s per second and brakes at 11, so a sprint slides about 1.25 m
after the stick is released; much quicker starts and stops in VR are planned. Meta's locomotion guidance asks for
accelerations that are brief and infrequent, gives about 1.4 m/s for walking and 2.8 m/s for running as reference
speeds, and asks for crouch transitions that are "brief but not instant".

## Turning

> **In BunkerVR:** Turn Style is Smooth or Snap. Snap Turn Angle is 30, 45, 60 or 90 degrees. Smooth Turn Speed has
> four steps, from Slow to Very Fast. No turning is accepted while a knockdown, a kill or a death plays.

- **Snap:** a push past 0.6 of the stick's travel is one step, and the stick must come back under 0.3 before the
  next. The body script carries out the turn: it turns the body, the hands and anything held together, in the same
  update. Tell the scripts explicitly whether a turn is a snap; do not guess it from the turn's size. A smooth turn
  queued across a late frame can reach 16 degrees in one update, and a rule such as "more than 7 degrees means a snap"
  then treats it as a snap and leaves a held item an update behind the hand.
- **Smooth:** a dead zone of 0.2, then an eased start so small pushes turn slowly. Clamp the time step (BunkerVR
  uses 50 ms at most) so the first frame after a pause does not lurch.
- **Comfort:** a vignette (darkened edges of the view) while the stick moves or turns the player is covered in
  [chapter 8](08-comfort.md). The rule that matters here: never darken for the player's own real movement, only for
  movement the sticks cause.

## Recentering

Recentering makes the player's current position and facing the new "straight ahead": the yaw and the horizontal
position the head is measured from. Players need it after sitting down, after turning their chair, and whenever the
runtime's own tracking shifts.

> **In BunkerVR:** hold Y (the left B on Index), or the left menu button where it reaches the game, for 600 ms. A
> short press opens the game's menu instead; the menu opens when the button is released, so the two never collide.
> The recenter works the same way whatever triggers it (the held button, the mod's menu, the headset's own Reset
> View, the headset picked up at the start). The view fades to black over 150 ms and is recentered while it is
> black; both controllers buzz briefly; the view stays black for 300 ms while the body settles, then clears over
> 250 ms.

Things to get right:

- **Follow the system's Reset View.** Meta requires that Reset View in its menu reset both the position and the
  orientation (VRC.PC.Input.3). The runtime announces such a recenter with
  `XR_TYPE_EVENT_DATA_REFERENCE_SPACE_CHANGE_PENDING` for the LOCAL space. A center the mod kept in the old space is
  then wrong by the same amount. When BunkerVR sees that event, it recenters at once behind a black view.
- **Do not take the height from the head at the moment of recentering.** A player who recenters while leaning or
  reaching would be too high or too low for the rest of the level. BunkerVR puts the view at the measured eye height
  above the floor every time (see [Measuring the player](#measuring-the-player)).
- **Tell the scripts.** BunkerVR exposes a recenter count. When it changes, the body script fits the body to the
  player again, and the game's body stays where it is in the level, so a recenter never walks the character back
  through a doorway.

## The floor and the play area

Two of OpenXR's reference spaces (the coordinate systems that poses are given in) matter here:

- **LOCAL:** a gravity-aligned space whose origin is where the runtime last set it: at start-up or a calibrated zero,
  or at the head's leveled pose at the last recenter. It makes no promise about where the floor is.
- **STAGE:** the play area, with its origin on the floor at the area's center, if the runtime offers one.

OpenXR 1.1 also made the `LOCAL_FLOOR` space part of the core specification (it came from the `XR_EXT_local_floor`
extension); BunkerVR does not use it. Whichever space you use, do not trust the floor height blindly. BunkerVR
measures everything in LOCAL and treats STAGE's floor only as a candidate:

- **The Rift's play area floor can be tens of centimeters off.** BunkerVR has seen it nearly 40 cm too low, with a
  seated head 157 to 158 cm above it.
- **Virtual Desktop's SteamVR output puts the room's zero on the floor**, with the head about 1.6 m above it. An early
  rule, "a play area near the room's zero is not a floor", refused that correct floor, and the player was asked to
  measure it again every session.
- **The rule that holds now:** believe the play area's floor when it is more than 30 cm below LOCAL's zero or, on
  SteamVR, when the head is more than 0.8 m above it; then keep believing it for as long as it stays put.

When the play area cannot be trusted, ask the player to touch the floor: rest a controller on it and pull its
trigger. The controller's grip point sits about 5 cm above the floor when the controller lies on it. BunkerVR saves
the touched floor as an offset from the play area's floor and applies it in every later session.

Save that offset per headset, because an offset measured on one headset is wrong on another. A Rift floor saved
38.5 cm above its play area's floor, added to the correct SteamVR play area of another headset, put the floor far too
high, and the game crouched the player at once. BunkerVR keys the saved floor by the runtime's name and the system's
name, keeps one other headset's floor aside, and swaps it back when that headset returns.

Check where the game's main menu puts the camera, too. A menu scene made for a flat camera often holds it at a fixed
height, so a standing player's real floor sits far below the scene's floor.

> **In BunkerVR:** the game's menu camera stands 94 cm above the menu room's floor, which would sink a standing player
> to the chest. While the menu runs, the mod puts the room's floor at the player's real floor every frame, recenters
> the player through a short fade to black when they walk too far from the middle (so they cannot walk into the
> scenery), and keeps the menu still in front of the room's middle. Leaving the menu, the view is centered afresh for
> the level.

## Seated and standing

Support both. Meta's design guidance says seated play should be supported unless it is fundamentally incompatible
with the game's design, and that players should be able to choose early in the experience, such as in a tutorial.
The two modes differ in more than height:

| | Standing | Seated |
|---|---|---|
| View height | The real floor is the game's floor: the eyes are where they really are | The seated eye height is mapped to the character's standing eye height |
| Height source | The floor, at every recenter | A seated eye height measured once by touching the floor while seated, never re-measured automatically |
| Crouching | The real crouch is the whole crouch: the game counts the player as crouched (slower, quieter, smaller) but neither poses the body nor lowers the view | A small duck (12 cm by default) triggers the game's own crouch, which lowers the view |
| Body slots | Holster at the hip | Holster moved to suit a seated body |

> **In BunkerVR:** Play Mode (Seated, Standing) and Height Offset (-20 to +20 cm) are on the Player page;
> **Recalibrate** runs Player Setup again.

## Crouching, real and by stick

**Real crouching** compares the neck's height with where the neck is when the player is upright, which BunkerVR
works out from the measured eye height above the floor. Measure from the neck, not the eyes: when a player nods to
look at their own body, the eyes swing forward and down by 10 cm or more while the neck stays put. BunkerVR's neck
point, the point the head nods about, is 7.5 cm below and 8 cm behind the eyes. Looking down also rounds the
shoulders, so the mod asks for up to 7 cm more depth the steeper the look. It also uses two thresholds: a drop past
the crouch depth counts as crouched, and the player counts as standing again only when the drop is back under 60% of
the depth.

The head's orientation in OpenXR is a unit quaternion in a right-handed, y-up space where the head looks along its
own -z axis. The world height of a point given in head coordinates is the second row of the rotation matrix applied
to that point, which is what `NeckHeight` computes for the point (0, -0.075, +0.0805):

```cpp
// Crouch from the neck, with a gap between going down and coming up.
float NeckHeight(const XrPosef& head)  // 7.5 cm below and 8 cm behind the eyes, turned with the head
{
    const XrQuaternionf& q = head.orientation;
    return head.position.y - 0.075f * (1 - 2 * (q.x * q.x + q.z * q.z))    // the head's up, height part
                           + 0.0805f * 2 * (q.y * q.z - q.w * q.x);         // the head's back (+z), height part
}

void UpdateDuck(const XrPosef& head)
{
    float depth = g_seated ? g_duckSeated : g_duckStanding;     // 0.12 m and 0.30 m by default
    float drop = g_uprightNeckHeight - NeckHeight(head);        // floor + measured eye height - 0.075
    float lookDown = std::clamp(2 * (head.orientation.y * head.orientation.z
                                   - head.orientation.w * head.orientation.x), 0.0f, 1.0f);  // 0 level, 1 straight down
    depth += 0.07f * lookDown;                                  // shoulders round when looking down
    if (drop > depth) g_ducked = true;
    else if (drop < depth * 0.6f) g_ducked = false;             // hysteresis: no flicker at the edge
}
```

> **In BunkerVR:** Crouch Depth is Shallow, Normal or Deep: 20, 30 or 45 cm standing, and 8, 12 or 18 cm seated.
> The settings page suggests Shallow for players who find crouching difficult. Physical Crouch can be switched off;
> the stick always works.

**The stick crouch** is for seated players and anyone who cannot or does not want to bend. Pull the right stick down
to crouch (the game's crouch is a toggle, so the next pull stands up), or push it up to stand when crouched. Two
details stop false crouches and jumps:

- Only a deliberate vertical push counts: past 0.75, with the sideways part under 0.3. The stick re-arms once it is
  back under 0.4.
- Nothing counts for 150 ms after the stick was pushed sideways. A stick let go after a turn springs past its center,
  and without this wait every hard turn could end in a crouch or a jump.

Neither is sent while the game is paused or the inventory is open, where the same keys do other jobs (in this game,
Space combines items there).

## Jumping

With the right stick up and the player not crouched, BunkerVR sends a 120 ms tap of the game's jump key. Jumping is
always on: it is part of how the game is played, not a comfort choice. A one-time hint at the right hand explains it,
because no player guesses "stick up" for a jump on their own.

## Measuring the player

### World scale from the player's own height

The game's character has a fixed eye height; players do not. If one real meter is one game meter, a short player
sees door handles at chest height and a tall one stoops through the level. Scale the world instead:

    world scale = character's eye height / player's real eye height

> **In BunkerVR:** the soldier's eyes are 1.838 m above his feet, so a player whose eyes are 1.60 m above the floor
> gets a world scale of about 1.15: their real floor is his floor, and things are where their hands expect them.
> Standing eye heights from 1.35 to 2.10 m are accepted, giving scales from about 1.36 down to 0.88. A player who
> would rather not stand up can type in their height instead; their standing eye height is then taken as 0.936 of
> it, an adult average. World Scale in the menu then adjusts the calibrated value by -10% to +10%.

World scale multiplies head movement and the distance between the eyes together, so a bigger scale makes the player
bigger and the world smaller. It also changes the size of everything measured at the hands, which is the subject of
a whole section in [chapter 6](06-body-and-hands.md#grip-offsets-are-world-sized).

### Take positions on a trigger pull

Early versions of BunkerVR's setup waited for the player to hold still, then took the measurement. In the headset
this felt unclear and slow: nothing showed when the measurement would happen, and on a Rift with a seated player, a
hand at the hip kept losing tracking, so the wait dragged on with no explanation. The rule now: **every position is
taken on a fresh trigger pull**, and a pull that cannot be used says why.

- The head's measurement comes from the steady, level stretch leading up to the pull: the head within 25 degrees of
  level and within 2 cm of where the stretch began, for at least 10 frames (about 0.1 s). A pull without such a
  stretch is refused with "Hold your head level and still, then pull the trigger again."
- A pull that also clicks a menu button is not a measurement.
- Feedback: a refused pull gets a short, soft buzz (0.25 s) and the reason on the page; a measurement taken gets two
  short buzzes; a measurement that fails outright gets one long buzz and the reason.
- The start-up page never gives up by itself; it waits for the pull.

```cpp
// A measurement taken on a fresh trigger pull, from the steady stretch leading up to it.
void UpdateMeasureEyes(const XrPosef& head, bool pulled)
{
    float eyes = NeckHeight(head) + 0.075f;                 // a nod does not change it
    bool level = fabsf(SinPitch(head)) < 0.42f;             // within 25 degrees of level
    if (!level || g_count == 0 || fabsf(eyes - g_first) > 0.02f) { g_first = eyes; g_sum = 0; g_count = 0; }
    if (level) { g_sum += eyes; ++g_count; }
    if (!pulled) return;
    if (!level || g_count < 10) { Refuse("Hold your head level and still, then pull the trigger again."); return; }
    float eyeHeight = float(g_sum / g_count) - g_floorY;
    if (eyeHeight < 1.35f) { Refuse("Stand up straight, then pull the trigger again."); return; }
    SetWorldScale(1.838f / eyeHeight);
    BuzzTwice();                                            // taken
}
```

The same rule applies to the places on the body. BunkerVR's Player Setup takes the place of the holster, the ammo
pouch and the flashlight from where the player's hand is when they pull its trigger, measured from the neck along the
direction the player faces. It uses the menu's facing rather than the head's, because players turn their head to look
at their own hip.

> **In BunkerVR:** Player Setup runs on the first start, in the main menu's room: seated or standing, the floor, the
> player's size, the seated height if seated, then the holster, pouch and flashlight. Every later start only asks
> whether to keep what is saved ("Welcome Back"). Player Setup can be run again from the menu at any time, and an
> undo restores everything as it was when the game started.

## Tracking glitches

Tracking fails in two ways, and in both cases your game receives numbers that look believable.

### A hand that loses tracking

When a controller leaves the sensors' view, the runtime either stops reporting its position or keeps estimating it
from the controller's own motion (the position is flagged as valid but not tracked). Estimated positions drift, then
jump back when the controller is seen again.

> **In BunkerVR:** a hand whose position is lost, or only estimated, is held where it was last tracked, in room
> coordinates, so it moves with the character as the sticks walk and turn it. Its orientation still follows the
> controller if the runtime knows it. What it holds stays held. Once tracked again, it glides back over twice the
> time it was lost, between 90 and 250 ms. On a Rift, such spells last 25 to 110 ms.

Allow for runtimes that never set the "tracked" flag. BunkerVR treats an estimated position as lost only after that
controller has been reported as tracked at least once; otherwise, on a runtime that never sets the flag, the hands
would stay frozen forever.

### A head that jumps

Sometimes the runtime finds the headset again in the wrong place, tens of centimeters off, all in one frame, and
stays there. On a Rift, BunkerVR saw the head and both controllers jump 60 to 65 cm higher in one frame, which left
the view about half a meter above the body. The Oculus runtime's own log showed that its sensor calibration had
changed mid-session. Recentering cannot fix this, because the view's height comes from the floor.

The fix moves the room instead of the view. A step in the head's height that no real head can make is taken to be
the tracking's fault, and the room (BunkerVR's LOCAL space, created again with an offset) is moved by the same amount.
The head, the hands, the center and everything else kept in room coordinates stay where they were. The view holds
still for that frame; it is never moved.

```cpp
// A height step no real head makes is the tracking: move the room by it, not the view.
const float kJumpLeast = 0.20f, kJumpSpeed = 8.0f;      // meters in one frame, and m/s
void WatchTrackingJump(XrSpaceLocation& head, XrTime time)
{
    float y = head.pose.position.y;
    double frameMs = (time - g_prevTime) / 1.0e6;                  // XrTime counts nanoseconds
    float least = std::max(Now() < g_settleUntil ? 0.08f : kJumpLeast, kJumpSpeed * float(frameMs / 1000.0));
    bool judged = g_havePrev && frameMs > 0 && frameMs <= 100.0   // a hitch: anything could have happened
               && Now() >= g_quietUntil                            // session start, or right after Reset View
               && HeadTrackedWithinMs(500) && !PlayAreaMoved(0.02f);
    float step = y - g_prevY;
    if (judged && fabsf(step) >= least && MoveLocalSpaceBy(step))
    {
        head.pose.position.y -= step;  y -= step;
        g_settleUntil = Now() + 250.0;                             // first answers after a jump wander: watch closer
    }
    g_prevY = y; g_prevTime = time; g_havePrev = true;
}
```

The thresholds come from data, not guesses. Across 123 recordings of real play, the fastest real head moved at 3.5
to 4.1 m/s, and the biggest real one-frame step was 7.8 cm. A jump must be at least 20 cm in one frame and faster
than 8 m/s, twice the speed of a fast duck. That wide margin means a real fast crouch is never mistaken for a glitch;
if your filter ever swallows a real movement, the player feels the floor drop away. Do not lower such limits without
scanning recordings again, and leave out recordings from automated test runs, which hold the head perfectly still for
hundreds of frames.

Only the height is judged. A sideways jump is put right by recentering.

When a Rift player reports the view at the wrong height, read the Oculus runtime's own logs in
`%LOCALAPPDATA%\Oculus\` (`Service_*.txt`) and search them for "Sensor moved" and "CamCal". In BunkerVR the error
survived game restarts, and touching the floor in the mod's Player Setup put it right. Before you judge a head height
from a log, ask whether the player sat or stood: a head 157 cm up looks like a standing player and was a seated one.

Expect the runtime to keep such an error without telling you: no reference-space change event arrived, and the play
area did not move. In BunkerVR the error survived even a run of the Rift's sensor setup, and stayed until the floor was
set again in the Oculus software. Once a player fixes the runtime's floor, a floor the mod saved during the error is
wrong by the same amount the other way, so tell players to measure the mod's floor again after fixing the runtime's.

## Haptics as a vocabulary

OpenXR's haptics are simple: a vibration output action per hand, and `xrApplyHapticFeedback` with an
`XrHapticVibration` (a duration in nanoseconds, a frequency in Hz or `XR_FREQUENCY_UNSPECIFIED`, and an amplitude from
0 to 1). One detail of the specification shapes everything: a new haptic event on a controller interrupts and
replaces the one still running there.

The design problem is consistency. A mod adds pulses one feature at a time, each with its own numbers, until the
player cannot tell a "yes" from a "no". Meta's haptics guidance says what a mod otherwise learns the hard way: keep
patterns consistent so players learn them, synchronize each one with a sound or something seen, never play one
without a matching cue, keep them short with rests in between, and let the player adjust or mute them.

Treat pulses as words. BunkerVR's most-used ones:

| Word | Pulse | Used for |
|---|---|---|
| Hover tick | 15 ms at 0.35, at most one per 60 ms | The menu pointer crossing a button |
| Press | 25 ms at 0.6 | A menu press landing |
| Arrival tick | 15 ms at 0.25, at most once per 0.3 s per place | A hand arriving at a body slot that can act |
| Acts | 50 ms at 0.6 | A body slot doing something on a squeeze |
| Refused | 30 ms at 0.3 | A squeeze with nothing to do: never meet a squeeze with nothing |
| Can take | Two 20 ms ticks at 0.3, 90 ms apart | The hand touching something it can take hold of |
| Done | Two 80 ms pulses at 0.6, 200 ms apart, both hands | A measurement taken |
| Failed | One 500 ms pulse at 0.6 | A measurement that could not be taken |
| Recentered | 50 ms at 0.5, both hands | The view recentered behind the black |
| Blow | 150 ms at 0.8, at most one per 0.4 s | A hit during a knockdown |

Two more patterns:

- **The game's own rumble.** The game asks for gamepad rumble when shells land nearby, on a hard landing and for a
  trap. BunkerVR passes it to both hands at 60% strength and for at most 0.5 s, only in normal play, and never over a
  pulse the mod is already playing on that hand, which the rumble would cut short.
- **Protect the important pulse.** When the player is hit, a directional impact pulse tells them which side the blow
  came from. A knockdown's even buzz, requested a frame later, would replace it, so pulses requested during the impact
  wait until it ends.

> **In BunkerVR:** Controller Vibration has four steps from Off to Strong (no pulses, half strength, as designed, and
> one and a half times). Every pulse goes through one function, which applies that setting.

Meta's haptic system patterns give shapes worth copying: success is two distinct pulses over about 175 ms, rising,
and a warning inverts it, two pulses over about 150 ms. The hardware differs, so test on each controller: Meta advises
the Rift's Touch 320 Hz resonant mode for lighter, sharper actions and its 160 Hz mode for heavier, blunter ones;
Quest 2 has a narrowband linear resonant actuator and Quest 3 and 3S a wideband voice-coil motor. The OpenXR
specification lets a runtime clamp a pulse's duration and frequency, and Meta's Android runtime does not support
changing the frequency through the simple haptics API. Before adding ambient feedback such as a heartbeat, route
every pulse through one mixer with priorities and a strength budget, and let ambient feedback tell only what the game
already tells (a heartbeat driven by the game's own tension, never by a monster's hidden position).

## Pitfalls

- **One unsupported binding path** voids a profile's whole list. Put the newest controls last and back off to
  shorter lists; suggest each profile in its own call.
- **Renaming an action** breaks players' saved SteamVR rebinds. Keep names, change labels.
- **Reading `isActive == false` as zero** drops held items when the system menu opens. Freeze the hands until focus
  returns.
- **Pressing keys by their US position** breaks AZERTY, QWERTZ and Dvorak players. Press the position that types the
  bound character on the game window's current layout, and release it where it went down.
- **Shift+Tab, Alt combinations and long holds** mean something to other software or to the game. Check every
  combination and duration the mod can produce.
- **No cleanup on a crash** leaves a key held for the whole PC. Run a watcher process.
- **Presses carried into a menu** drop, combine or jump. A press counts only in the context it began in.
- **Guessing snap turns by size** fails on late frames. Pass an explicit flag.
- **Stick spring-back** after a turn fires a crouch or a jump. Require a vertical push and wait 150 ms after any
  sideways push.
- **Crouch measured at the eyes** crouches the player whenever they look down. Measure at the neck, with hysteresis.
- **Height taken from the head at recenter time** leaves players too high or too low for the rest of the level. Use
  the measured eye height above the floor.
- **Trusting the play area's floor** fails on several runtimes. Believe it only when it is clearly below the head;
  otherwise have the player touch the floor. Save it per headset.
- **Waiting for stillness** to take a measurement feels broken. Take it on a trigger pull, and say why when a pull is
  refused.
- **A tracking-jump filter tuned by feel** swallows real fast crouches. Set its limits from recordings, with margin.
- **Grip value alone** makes Index players grab with a resting hand. Use the squeeze force to start a grab.
- **A haptic pulse per feature** turns into noise. Name the pulses and reuse them.

## Checklist

- [ ] Actions with stable names; bindings suggested per profile in separate calls, newest last with a back-off,
      before attaching.
- [ ] The current interaction profile and any unbound actions logged.
- [ ] Touch and Index bound, the simple controller as a fallback; the game's menu reachable on SteamVR.
- [ ] Analog presses with separate press and release thresholds.
- [ ] "Press any button" screens answer the buttons players actually press.
- [ ] Keys pressed by the bound character on the game window's layout, released where they went down; bindings
      followed when the player changes them.
- [ ] The mod's own input marked; PC input and other programs' injected input kept out while playing, with a key to
      switch it back.
- [ ] Every key combination and hold duration the mod can produce checked against the game and against overlays.
- [ ] Hands frozen while unfocused; every key released when the window is no longer in front; the game's window
      brought back after a stray click; presses tied to the context they began in.
- [ ] A watcher process releases everything if the game dies.
- [ ] Walking by head or by hand, analog, with a dead zone sized for worn sticks.
- [ ] Smooth and snap turning; snap turns explicitly flagged; time steps clamped.
- [ ] Hold-to-recenter behind a fade; the system's Reset View followed; height from the floor, not from the moment.
- [ ] Floor from STAGE only when believable; touch-the-floor fallback; saved per headset.
- [ ] Seated and standing modes, chosen early; seated height measured once.
- [ ] Real crouch from the neck with hysteresis; stick crouch and jump that ignore spring-back.
- [ ] World scale from the player's eye height; every measurement taken on a trigger pull, with a reason when
      refused.
- [ ] Lost hands held in place and glided back; a head-jump filter with limits from recordings.
- [ ] A named haptic vocabulary, one entry point, and a strength setting.

## Further reading

- [OpenXR 1.1 specification](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html) (Khronos): the
  "Path Tree and Semantic Paths" chapter (its "Interaction Profile Paths" section) and the "Input and Haptics"
  chapter (its "Suggested Bindings" section).
- [xrSuggestInteractionProfileBindings reference page](https://registry.khronos.org/OpenXR/specs/1.1/man/html/xrSuggestInteractionProfileBindings.html)
  and [xrApplyHapticFeedback reference page](https://registry.khronos.org/OpenXR/specs/1.1/man/html/xrApplyHapticFeedback.html).
- [OpenXR 1.1 promoted extensions](https://registry.khronos.org/OpenXR/specs/1.1/man/html/XR_VERSION_1_1.html):
  `LOCAL_FLOOR` and the newer controller profiles.
- [OpenXR Tutorial, chapter 4: Interactions](https://openxr-tutorial.com/windows/opengl/4-actions.html): action sets,
  actions and bindings step by step.
- [OpenXR SDK source](https://github.com/KhronosGroup/OpenXR-SDK-Source) (Khronos, GitHub): the loader and the
  `hello_xr` sample.
- [Steam Frame input](https://partner.steamgames.com/doc/steamhardware/steamframe/input) (Valve): the Frame controller
  profile and SteamVR's fallback to generic and Touch bindings.
- [Locomotion comfort and usability](https://developers.meta.com/horizon/design/locomotion-comfort-usability/) and
  [Locomotion best practices](https://developers.meta.com/horizon/design/locomotion-best-practices/) (Meta): seated
  play, crouch transitions, snap turns, vignettes.
- [Haptics: best practices](https://developers.meta.com/horizon/design/haptics-best-practices/) (Meta).
- [VRC.PC.Input.1](https://developers.meta.com/horizon/resources/vrc-pc-input-1/),
  [VRC.PC.Input.3](https://developers.meta.com/horizon/resources/vrc-pc-input-3/) and
  [VRC.PC.Input.8](https://developers.meta.com/horizon/resources/vrc-pc-input-8/) (Meta): take no input while the
  headset is off or the system menu is open (recommended); Reset View must reset position and orientation (required);
  pick things up with the grip button (recommended).
- [MapVirtualKeyExW](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-mapvirtualkeyexw) and
  [KEYBDINPUT](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-keybdinput) (Microsoft): layouts,
  scan codes, `KEYEVENTF_SCANCODE` and `dwExtraInfo`.
- [SDL_Keycode](https://wiki.libsdl.org/SDL2/SDL_Keycode) (SDL wiki): why an SDL game reads characters by layout.
- [BunkerVR's public controls](https://github.com/EdittheWall/BunkerVR/blob/main/docs/controls.md) and
  [settings](https://github.com/EdittheWall/BunkerVR/blob/main/docs/settings.md) pages, and its
  [source](https://github.com/EdittheWall/BunkerVR/tree/main/src) (`vr.cpp`: "Hand controllers", "Walking and turning
  with the thumbsticks", "The keys the controllers press for the game").

Next: [05. Talking to the game](05-talking-to-the-game.md).
