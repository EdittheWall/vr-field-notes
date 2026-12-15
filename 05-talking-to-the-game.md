# 05. Talking to the game's code

A full VR port has two halves that must talk all the time: the DLL that knows about the headset and the controllers,
and the game's own gameplay code that knows about doors, guns and the player's body. This chapter covers how the two
exchange data: adding your own functions to the game's script engine, why that beats the workarounds mods tend to
start with, how to keep those functions checked, and how to change the game's script files without shipping them,
without touching the game's own lines and without mangling their line endings. It ends with what to do when a game
has no scripts at all.

## Two halves and one rule

In a scripted game, a VR mod settles into two halves:

- **The DLL** (C++) owns what the engine can't do: the headset, the eye images, the controllers, panels in the room
  (flat quads that show 2D images such as menus), and timing.
- **The scripts** (written in the game's own script language) own what the player does: the body, the arms, the
  hands, every item, every door.

BunkerVR's rule between them: **the DLL measures and draws, the scripts decide.** A hand's pose comes from the DLL;
what that hand is touching, holding and doing is decided in the scripts. The DLL never decides that a door opens, and
the scripts never talk to OpenXR.

That rule fixes what has to cross the boundary:

| Direction | What crosses | Examples |
|---|---|---|
| DLL to scripts, on request | Measurements and state | A hand's pose, how far a grip button or trigger is pressed, whether the headset is on, a setting's value |
| Scripts to DLL, as news | What the game knows | "This hand is at a key: show its hint here", "the player was hit from the left", "rumble now" |
| DLL to scripts, as commands | Actions only the scripts can do | "Spawn this item for a test", "a mark was pressed" (a mark is the bug-report button chord) |
| Scripts to DLL, for diagnosis | Timings and notes | "This part of the update started", "write these three numbers to the log" |

The rest of this chapter is about making those crossings direct, typed, checked and cheap.

## The workaround BunkerVR started with

In its first week a mod knows little about the game's script engine, but it has already hooked the camera. That
makes a tempting channel: hide messages in a camera value that scripts can set and the mod's hook reads.

BunkerVR's first channel worked like this:

- A script set the camera's **roll** to an impossible value, a code from 7000 to 7199 (no real roll ever reaches
  values in the thousands), and asked the camera for its matrix.
- The mod's hook on the camera's matrix rebuild saw the code.
- **News** from the script travelled in the camera's position, which the script then restored.
- **Answers** from the mod came back in the matrix's translation, with the first number set to 12345 to mark it as
  an answer.

A question looked like this in outline:

```angelscript
// The old channel, in outline (illustration): a question hidden in the camera's roll.
float VRAskTheMod(cCamera@ apCam, float afCode)
{
    float fRoll = apCam.GetRoll();
    apCam.SetRoll(afCode);                       // e.g. 7019: a value no real roll reaches
    cVector3f vAnswer = apCam.GetMatrix().GetTranslation();   // the mod's hook wrote the answer here
    apCam.SetRoll(fRoll);
    if (vAnswer.x != 12345.0f) return -1.0f;     // no answer: the mod isn't running, or the code is unknown
    return vAnswer.y;
}
```

The channel shipped in the first days and carried the mod a long way. It also got worse with every feature:

- **Every message needed a number,** plus sending code in a script and reading code in the hook. When the direct
  line was planned, scripts sent such messages from 114 places, with 57 codes written out in 18 script files and
  more computed in code.
- **Only floats travelled,** about three at a time. Booleans, integers and text had to be encoded as floats.
- **News had a freshness window.** The mod couldn't tell "the script stopped sending" from "the script hasn't run
  yet this frame", so news counted as fresh for 0.4 seconds, and timing bugs followed.
- **Every message rebuilt the camera's matrix,** which cost time and had side effects of its own.

> **In BunkerVR:** the old channel still exists and still carries much of the per-frame data, including the hand and
> palm poses, which arrive as matrices. The plan moves one family of messages at a time, and removes each old
> message only after its direct replacement has been seen working in a test.

If you are starting a new mod, skip this stage and build the direct line in the first week.

## The direct line: your own script functions

Most script engines let the host program add native functions: AngelScript has `RegisterGlobalFunction`, Lua has
`lua_pushcfunction` and `lua_setglobal`, and others have their equivalents. The game uses this to give its scripts
the engine's functions. Your mod can use it too, and then a script calls your C++ like any of the game's own
functions:

```angelscript
// From the script side, the mod's functions look like the game's.
if (cVR_Active())
{
    float fSqueeze = cVR_HandSqueeze(1);         // 0 left, 1 right; 0 to 1
    if (fSqueeze > 0.8f && cVR_HintWanted("key_turn"))
        cVR_Hint(1, "key_turn", vKeyPos.x, vKeyPos.y, vKeyPos.z);
}
```

Answers come back at once, as `int`, `float`, `bool` or any other type the engine knows. There is one C++ function
per message, and there is no freshness window, because a call either happens in this update or it doesn't.

### When to register

The window for registering is narrow:

- **After** the game has created its script engine and registered its own functions. Before that there is no engine
  to register with.
- **Before** the game compiles any script that calls yours. A script that calls an unknown function fails to compile.

The safest moment is directly after the game's own registration. Find the game function that registers the last
group of its script functions, detour it, call the original first, then add yours:

```cpp
static void* (*g_realRegister)(void* handler);
static bool (*g_realSteamApiInit)();

static void* HookedRegister(void* handler)        // the game's main thread, during start-up
{
    void* result = g_realRegister(handler);       // the game's own functions first
    RegisterOurFunctions(EngineFrom(handler));    // then the mod's, once per engine
    return result;
}

// Swapped into the exe's import table from DllMain. The game's main calls it first, on the
// main thread, before it sets up its scripts: the right moment to install the detour above.
static bool HookedSteamApiInit()
{
    HookRegisterFunction();                       // byte pattern, exactly one match, MinHook
    return g_realSteamApiInit();
}
```

Installing the detour early enough is a problem of its own. Chapter 02's
[import-table hooks](02-getting-into-the-game.md#import-table-hooks) describe the method: in `DllMain`, where it is
safe, swap the import-table entry of a function that the game's `main` calls before it sets up its scripts. The
replacement then installs the detour on the game's own thread, at the right moment, with no race. Log both steps, so
the log proves the order: the "hooked" line must come before the "added" line.

### Reaching the engine

The registration function the game calls usually receives an object from which the script engine can be reached.
Which field leads there differs per game; find it once with a debugger and write it down. Then guard it:

- **Check the pointer before you use it.** The entries you will call in the engine's virtual table must point into
  the game's own module. If they don't, log it and add nothing.
- **Call the engine through its public interface.** AngelScript's engine is an abstract C++ interface, and its header
  is public. Compile against the header of the **same AngelScript version** the game uses, with the same compiler
  family, and calls such as `engine->RegisterGlobalFunction(...)` go through the engine's virtual table as the
  game's own calls do.
- **Use the calling convention the game uses.** Unless AngelScript was compiled with `AS_MAX_PORTABILITY` (which
  allows only the generic calling convention, `asCALL_GENERIC`), it calls plain C functions directly when they are
  registered with `asCALL_CDECL`, and that is what the game's own registrations use.

```cpp
struct ScriptFunction { const char* declaration; asSFuncPtr function; };

static int   ScriptVersion()                      { return kVersionHundredths; }
static float ScriptHandTrigger(int hand)          { return VrGetTrigger(hand); }
static void  ScriptRumble(float amount, float s)  { VrRumble(amount, s); }

static const ScriptFunction kFunctions[] = {
    { "int cVR_Version()",                                 asFUNCTION(ScriptVersion) },
    { "float cVR_HandTrigger(int alHand)",                 asFUNCTION(ScriptHandTrigger) },
    { "void cVR_Rumble(float afAmount, float afSeconds)",  asFUNCTION(ScriptRumble) },
};

void RegisterOurFunctions(asIScriptEngine* engine)
{
    static asIScriptEngine* done = nullptr;
    if (!engine || engine == done) return;                   // once per engine
    asUINT before = engine->GetGlobalFunctionCount();
    int added = 0;
    for (const ScriptFunction& f : kFunctions)
    {
        int r = engine->RegisterGlobalFunction(f.declaration, f.function, asCALL_CDECL);
        if (r < 0) Log("SCRIPT FUNCTIONS ERROR: could not add \"%s\" (AngelScript's answer %d).", f.declaration, r);
        else ++added;                                        // r >= 0 is the new function's id
    }
    asUINT after = engine->GetGlobalFunctionCount();
    done = engine;
    Log("SCRIPT FUNCTIONS: %d of %d added (global functions %u -> %u)%s.", added, (int)_countof(kFunctions),
        before, after, after == before + (asUINT)added ? "" : " -- NOT the count expected");
}
```

The global function count before and after is a cheap proof that the functions went into the engine the scripts use.

Treat any negative answer as serious. In AngelScript a failed registration does not only skip that one function: the
engine marks its whole configuration as failed, and every script it builds afterwards stops with "Invalid
configuration. Verify the registered application interface." (AngelScript 2.31's source, error
`asINVALID_CONFIGURATION`). One mistyped declaration therefore takes all of the game's scripts down with it. Try each
new declaration in a test build first, and make the log line impossible to miss.

> **In BunkerVR:** the game is HPL3 with AngelScript 2.31.0. The mod detours the game's function that registers its
> `cLux_` script functions, the last of its registration steps, and adds its own right after. The detour is installed
> from the replacement for `SteamAPI_Init`, or for `SDL_Init` in the exe without Steam. The first proof added two
> functions, `cVR_Version()` and `cVR_Active()`; the mod's log said "2 of 2 added", and a test level's script wrote
> the version it got back into the game's log. The mod now registers 52 functions, and nearly 60 script files
> call them.

### Kinds of calls

BunkerVR's functions fall into a few kinds, and a new mod will need most of them:

| Kind | BunkerVR's functions | Notes |
|---|---|---|
| Is the mod running? | `cVR_Version()`, `cVR_Active()`, `cVR_Running()` | `Active`: the head is tracked now and the cutscene screen is not up. `Running`: VR is on for this run, even while loading |
| Hands | `cVR_HandSqueeze(int)`, `cVR_HandTrigger(int)` | 0 left, 1 right; values from 0 to 1. Poses still come through the old channel (above) |
| Hints | `cVR_Hint(int, key, x, y, z)`, `cVR_HintWanted(key)`, `cVR_HintUsed(key)`, `cVR_HintCarried(int)` | The script says where a hint belongs; the DLL draws it and counts its uses |
| Feedback | `cVR_Rumble(float, float)`, `cVR_Hurt(float, int, x, y, z)` | The game's own gamepad rumble, felt in the controllers; the direction of a hit, for the indicator at the edge of the view |
| Settings and state | `cVR_ComfortOn()`, `cVR_HeadsetAway()`, `cVR_QuitAsked()` | The DLL owns the settings and the OpenXR session; the scripts ask |
| Input news | `cVR_KeyBound(action, primary, secondary)` | The game's key bindings, so the DLL presses the keys the player bound |
| Once only, and events | `cVR_RecommendedGraphicsOnce()`, `cVR_NewGame()` | `RecommendedGraphicsOnce`: true once ever, remembered in the mod's settings file. `NewGame`: a new game began, so the hints start over |
| Layout news | `cVR_InterfaceRoom(float)`, `cVR_MenuRoom(float)`, `cVR_ComfortRing(float)` | The scripts know the level; the DLL places the panels and draws the comfort ring |
| Diagnosis | `cVR_TimeMark(int)`, `cVR_Note(int, float, float, float)`, `cVR_Say(text)` | Timing sections and notes in the mod's log, which has timestamps and, unlike the game's log, can be read while the game runs |

A few designs worth copying:

- **For state the DLL owns, let the scripts ask.** The DLL knows when the headset comes off; the menu script asks
  `cVR_HeadsetAway()` each update and pauses the game the way its own pause button does. The DLL never reaches into
  the game's menus.
- **News with a place.** `cVR_Hint(hand, key, x, y, z)` says "this hand is at the thing this hint is for, here in the
  world". The script knows the object; the DLL knows how to draw a label in a headset.
- **Route the game's own calls.** The game already asks for a gamepad rumble at the right moments. One added line in
  the game's rumble helper also calls `cVR_Rumble`, and every rumble in the game reaches the controllers.
- **Let the scripts tell you what the game knows about input.** When the game's input script loads the player's key
  bindings, it reports each one with `cVR_KeyBound`, so the DLL presses the key the player actually bound
  (chapter [04](04-input-and-movement.md)).

### The mod's options in the game's own menu

Put the mod's options where players already look for them: a page in the game's own Options menu, drawn by the game's
menu code in the game's own style, with one line under each option saying what it does. The menu script reads and
writes each value through the mod's functions, and the DLL keeps the values in its own settings file, so the game's
saved settings and flat play are untouched. Keep tuning pages, test lists and item spawning in a separate menu that
only the developer build has.

> **In BunkerVR:** Options > VR has five pages (Player, Comfort, Movement, Accessibility, System). Their labels are
> added to the game's English text file, and the values are saved in `BunkerVR_settings.txt` next to the game.

### Commands from the DLL to the scripts

Calling into a script from C++ is possible in most engines, but you have to know which script object to call, on
which thread, and at which moment. A simpler pattern is a **queue the scripts poll**: the DLL queues numbered
commands, and the main gameplay script takes one each update and acts on it.

```angelscript
// The body script's update, in outline: take the DLL's next command, if any.
void VRDoCommands()
{
    int lCommand = cMyVR_TakeCommand();          // 0: nothing queued
    if (lCommand == 0) return;
    if (lCommand >= 1000) { VRMarkHere(lCommand - 1000); return; }   // a mark was pressed
    if (lCommand >= 20 && lCommand < 60) { VRDoTestCommand(lCommand); return; }
    VRDoItemCommand(lCommand);
}
```

A test tool can push the same numbers from outside the game, which makes every command scriptable (chapter
[10](10-testing-without-a-headset.md#remote-commands-reports-and-timings)).

> **In BunkerVR:** command numbers 4 to 19 belong to the items, 20 to 59 to the developer menu's test pages, a few
> numbers above that to single jobs (a jump that has arrived, holsters, test reports), and 1000 plus n is mark n. The
> commands still travel through the old channel; `cMyVR_TakeCommand` above shows what a direct version looks like. A
> check script makes sure that every command number is handled exactly once and that none is sent without a handler.

### Types across the boundary

- **`int`, `float`, `bool` and `double`** pass as they are.
- **Vectors** pass as references (`const cVector3f &in`, `cVector3f &out`), which arrive on the C++ side as a
  pointer to three floats. Or pass three floats, as `cVR_Hint` does.
- **Strings are a trap.** The game's string type is often `std::string`, laid out the way the game's compiler and
  build settings lay it out, and your DLL's `std::string` may differ. With Microsoft's C++ library, a build that uses
  the debug C runtime (`/MDd` or `/MTd`, the default for a Debug configuration) adds a debugging pointer to every
  string: 40 bytes on 64-bit Windows instead of the release layout's 32. Read the game's strings through a struct
  that matches the game's layout. When you hand a string back, return a const reference to a string the mod keeps
  alive, and never let the game free memory the mod allocated.

```cpp
// MSVC's std::string on 64-bit Windows with the release C runtime: the layout the game's code reads.
struct GameString
{
    union { char inside[16]; const char* outside; };   // the text itself if it fits in 15 chars, else a pointer
    size_t size;                                        // length, without the terminating zero
    size_t capacity;                                    // over 15: the text is outside
};
static_assert(sizeof(GameString) == 32, "the game's std::string is 32 bytes");

static const char* GameStringText(const GameString* s)
{
    return s->capacity >= sizeof(s->inside) ? s->outside : s->inside;
}
```

- **Objects and handles:** avoid them at first. A function that takes an engine object (a camera, an entity) works,
  but your code then depends on that object's layout and lifetime.

### Names

Give the mod's functions a prefix that nothing else uses. A native function with the same name and parameters as an
existing script function makes the scripts fail to compile.

> **In BunkerVR:** the game's own native functions start with prefixes such as `cLux_`, `cMath_` and `cScript_`, and
> the mod's own script helpers already started with `BunkerVR_`. So the mod's native functions start with `cVR_`, a
> prefix used nowhere in the game's scripts or in its API listing.

### Threads, pausing and reloading

- **Script calls run on the game's thread.** Your native functions run inside the game's update, on its main thread.
  Data the DLL gathers in its frame hook on the same thread (the predicted poses, the controllers' state) is ready
  when the update runs, with no locks. Only data from other threads (tools, a pose editor) needs a lock.
- **Paused means stale.** Find out which script callbacks run while the game is paused. In HPL3, modules' `Update`
  stops while a menu or a pausing inventory is open, but `OnGui`, `OnDraw` and `OnAction` keep running, so news sent
  from `Update` goes stale. Send what a paused screen needs from a callback that still runs.
- **Reloading scripts keeps your functions.** They belong to the engine, not to a script module, so a script reload
  in a developer build doesn't remove them.
- **Scripts that call your functions need your DLL.** Without it they don't compile. Ship the scripts and the DLL
  together, and when the player goes back to the flat game, restore both.
- **Guard for VR, not for the DLL.** Once a script calls `cVR_` functions, the DLL is always there when that script
  runs. What can be missing is VR itself: no headset, a lost session, the cutscene screen. Every VR branch checks
  `cVR_Active()` or the script's own VR check, and the flat game's behavior stays intact behind it.

### Moving from an old channel

If you already have a workaround channel, move it over one family of messages at a time:

1. **A proof:** two functions that change nothing else (a version, "is the mod active"), seen in the log.
2. **Notes and timing:** no behavior depends on them.
3. **Plain questions:** numbers only.
4. **News:** keep the DLL's own timing logic as it is; only the way the numbers arrive changes.
5. **Matrices and poses:** last, because they touch the camera and the most code.

Keep each old message until its replacement has been seen working in a test, then remove both sides of it in one
change.

## Keep a checked list of the mod's functions

Script errors show up late: at the first start, in the game's log, often as a level that loads without its scripts.
A checker that compiles the scripts outside the game catches them before you start the game at all.

### A script checker

This is how BunkerVR's internal tooling does it (these tools are not in the public repository):

- **Compile every script the game compiles,** outside the game, with the same AngelScript version (2.31.0 for the
  Bunker, from AngelScript's public SDK).
- **Register the game's API from its own listing.** The Bunker ships a file declaring the script functions and
  classes the engine registers; the checker registers those declarations with stand-in functions that do nothing.
- **Register the mod's functions from a second list,** written in the same format.
- **Print errors in the game's own format,** and calibrate: every untouched original script must give 0 errors, and a
  known-bad file must give exactly the game's error. Filter the few known false errors by name.
- **Prove that it reaches the file you changed.** A checker that silently skips files is worse than none. BunkerVR's
  once skipped scripts whose classes derive from classes in other scripts, so edits to those were only ever compiled
  by the game. After the fix, a call to a missing function planted in such a file proved that the checker reached it.

The case that justified the checker: a script once declared a vector parameter as `&inout`, which the engine refuses
for that type. The script didn't compile in the game, and the player's whole body vanished. A checker would have
caught it in a second. Chapter [10](10-testing-without-a-headset.md#a-script-checker-on-the-games-real-api) shows the
core of one.

### Two lists that must agree

The DLL's table of functions and the checker's list are two copies of the same truth. A small script compares them:

```powershell
# Are the mod's script functions the same in the C++ table and in the checker's list?
$cpp = [IO.File]::ReadAllText("src\scriptfuncs.cpp")
$api = [IO.File]::ReadAllText("checker\mod_api.hps")
function Normal([string]$d) { ($d -replace '\s+', ' ' -replace '\s*;\s*$', '').Trim() }

$table = [regex]::Match($cpp, 'kFunctions\[\]\s*=\s*\{(.*?)\n\};', 'Singleline').Groups[1].Value
$inCpp = @([regex]::Matches($table, '\{\s*"([^"]+)"') | ForEach-Object { Normal $_.Groups[1].Value })
$inApi = @(($api -split "`n") | Where-Object { $_ -notmatch '^\s*//' -and $_ -match '\(' } | ForEach-Object { Normal $_ })

$missing = @($inCpp | Where-Object { $inApi -notcontains $_ })
$extra = @($inApi | Where-Object { $inCpp -notcontains $_ })
$missing | ForEach-Object { "Given to the game but not in the checker's list: $_" }
$extra | ForEach-Object { "In the checker's list but not given to the game: $_" }
if ($inCpp.Count -gt 0 -and $missing.Count -eq 0 -and $extra.Count -eq 0) { "OK: the same $($inCpp.Count) functions."; exit 0 }
exit 2
```

### Tripwires

Every mistake that once cost time becomes a pattern that a script searches for: a command number handled twice or
never, a hint key that a script uses but the DLL's hint table lacks, a menu row the DLL doesn't handle. BunkerVR runs
these tripwires at the end of every script check. They are cheap, and they stop the same mistake from coming back
(chapter [10](10-testing-without-a-headset.md#tripwires-past-mistakes-that-must-never-come-back)).

## Write gameplay in the game's own language

When the game has scripts, write the VR gameplay as scripts too. The reasons add up:

- **The game's own tools are there:** physics, entities, animation, sound, saving, and its states for holding,
  aiming and interacting.
- **Your code sits next to the code it changes.** A VR branch in the door's own script follows the door's own logic,
  sounds and lock.
- **Items that do the same job get the same result,** because they run through the same game code. Follow the game's
  own animation for each job (chapter [07](07-mechanics-by-hand.md#follow-the-games-own-animation)).
- **Reloading is fast.** BunkerVR's developer build reloads the scripts from its menu without restarting the game.

What stays in C++: anything per-pixel or heavy per frame, the headset and controllers, panels and overlays, timing,
and the few engine behaviors scripts can't reach. In BunkerVR, for example, an engine hook makes the creatures test
their line of sight from the real head's height, because no script decides it.

Structure the script side to keep the game's files readable:

- **Put most of the mod's code in files of its own** (BunkerVR's are named `helper_bunkervr_*.hps`).
- **Keep edits inside the game's files small:** a VR branch where the game's own code would act, calling into the
  mod's helpers.
- **Share state between scripts through the engine's global variables,** with a prefix (BunkerVR's are
  `BunkerVR_*`), rather than through more native functions.

### Keep the mod out of the game's saves

Engines often save whatever scripts create, because the game's own broken planks and cut padlocks must still be there
after a load. Objects the mod creates for VR then end up in the player's saves too.

> **In BunkerVR:** a review of the code found that a save made with a VR-only dressing on the arm, the medkit's
> dropped bag or the gas mask in the hand would bring them back after loading, hanging in the air with nothing to
> move them. The mod now marks every object it creates as not saved (`SetScriptableIsSaved(false)` in HPL3's
> scripts), marks script variables that only matter for the moment as `[nosave]`, and on entering each level removes
> any such leftovers by name, because saves made with older versions may still hold them.

### Know what each game function really does

Keep a notes page of what each game function you rely on really does, and look there first when something surprises
you. Several of BunkerVR's bugs came from functions that do less than their names say:

- A character's yaw setter only stores the value, so a forward direction read straight after is still the old one,
  and a check for a turn gone the wrong way never fired.
- Destroying an entity only marks it, so it is still found by name for a while, and a new one made with the same name
  in that update gives two.
- A force added to a physics body lasts one game update.
- Some line-of-sight queries answer later, through a script callback, not in the call.
- Loading the last save does nothing when there is none, which left a game-over screen black for good.

### Calls every frame can flood the game's log

A check written for one player action may write an error line each time it answers no. Read the game's log after
adding any per-frame call, use a quiet version of the check or keep its answer for a moment, and skip per-frame calls
while the level is not active (a game over, a load).

> **In BunkerVR:** asking the game's "will this item fit" check every frame for pick-ups near a hand wrote "Didn't add
> item type 'Fuel' - it wouldn't fit" 533 times in one session, and a per-frame body call failed 86 times during each
> death screen. The mod's own failures need the same care: a swapchain that failed to be created every frame wrote 90
> to 180 lines a second, until it was retried once a second instead.

## Patching the game's script files

### Why not ship the files

The game's scripts belong to the studio, and most EULAs forbid redistributing them. A standard unified diff doesn't
solve this: it carries **context lines**, copies of the game's own text around each change. Ship a format that
carries only your own lines.

### An exact-version patch format

BunkerVR's patch format (described at the top of `tools/BunkerVRPatch.cs` in the public repository, under the MIT
License) is line-based and carries no game text at all. An illustration:

```text
BunkerVR patch 1
file script/props/Prop_Example.hps
from <SHA-256 of the game's file, 64 hex digits> 32898
to <SHA-256 of the mod's file> 34115
=14
+// BunkerVR: a VR hand takes hold of the handle within this distance (meters).
+const float gfVRHandleReach = 0.25f;
+
=339
-3
+		// BunkerVR: the hand's own unlatch, in place of the game's three lines above.
+		VRHandleUnlatch(lHand);
end
```

- `file` is the path inside the game's folder. Paths containing `..` or `:`, or starting with `/`, are refused.
- `from` and `to` give the SHA-256 hash and the size in bytes of the game's original and of the mod's result.
- `=n` keeps the next n lines of the original, `-n` drops the next n, and `+line` inserts one line exactly as
  written, line ending included. A `\` line right after a `+` line means that the inserted line has no line ending
  (the file ends there).
- `end` keeps the rest of the original.
- Lines are counted by `\n`, and a `\r` before it belongs to the line, so CRLF and LF files both come out byte for
  byte.

Applying a patch takes little code (a sketch; the real one is the C# file above):

```cpp
// Applies a patch to the game's file. Refuses a file of another version, and checks the result.
std::vector<char> Apply(const std::vector<char>& original, const Patch& patch)
{
    if (original.size() != patch.fromSize || Sha256(original) != patch.fromSha256)
        throw PatchError(patch.file + " is not the version this patch was made for");
    std::vector<Line> lines = SplitKeepingEndings(original);   // each line with its own '\n' or "\r\n"
    std::vector<char> out;
    size_t at = 0;
    for (const Step& step : patch.steps)
    {
        if (step.kind != Step::Insert && step.count > lines.size() - at)
            throw PatchError("the patch runs past the end of " + patch.file);
        if (step.kind == Step::Keep)   { Append(out, lines, at, step.count); at += step.count; }
        if (step.kind == Step::Drop)   { at += step.count; }
        if (step.kind == Step::Insert) { out.insert(out.end(), step.bytes.begin(), step.bytes.end()); }
    }
    Append(out, lines, at, lines.size() - at);                 // "end": the rest of the original
    if (out.size() != patch.toSize || Sha256(out) != patch.toSha256)
        throw PatchError("the result is not the mod's " + patch.file);
    return out;
}
```

What this buys:

- **The repository holds no game file,** only your lines and line counts.
- **A patch applies only to the exact file it was made from.** After a game update, or with another mod's changes in
  the file, the installer stops and changes nothing, instead of producing a broken mix.
- **The result is checked before it is written,** so a damaged patch can't produce a damaged script.
- **The installer keeps the originals aside** and puts them back on uninstall (chapter
  [11](11-shipping-a-mod.md#ship-patches-not-the-games-files)).

Make each patch from the untouched original and your edited file, with a tool that proves the new patch rebuilds
your file exactly. Keep the untouched originals privately (on a private branch, or in a folder outside the
repository), and add a game file to them **before** you first edit it.

> **In BunkerVR:** the public repository's `patches` folder holds about 90 patches. `tools/update_patches.ps1`
> rewrites the patch of every game file you changed and proves each one; its `-Add` option records a game file's
> untouched original before you edit it. `tools/install_dev.ps1` always applies the patches to the originals it keeps
> aside, so installing again over an older build works.

### The mod's texts in the game's language file

Keep the mod's player-facing words in one source file of your own, and generate the game's language-file entries from
it. The language file is one of the game's files, shipped as a patch, and hand edits to it get lost or break the patch.
One list also gives translators a single file to work from. BunkerVR writes its texts into the game's English language
file with a script, and that file is never edited by hand.

### Keep the game's own lines byte-identical

Your patch is only as small and as safe as your discipline in the files:

- **Add lines; replace whole game lines only when you mean to.** Never reformat, re-indent or "tidy" the game's
  code. A changed space in a game line is a changed line in your patch.
- **Mark the mod's lines.** Start the first comment of every block you add inside a game file with `BunkerVR:` (or
  your mod's name). Anyone reading the file, including you in three months, can tell mod code from game code at a
  glance.

```angelscript
	// BunkerVR: in VR the hand opens the door by its handle; the flat game's push stays below.
	if (cVR_Active() && VRDoorHeldByHand(mpDoor))
	{
		VRUpdateDoorByHand(mpDoor, afTimeStep);
		return;
	}
	// (the game's own lines continue unchanged here)
```

- **Prove it before each commit.** For every game file, the game lines that your working copy removes or replaces
  (the `-` lines of a zero-context diff against the original) must be exactly the lines that the committed mod
  removes or replaces. Any other change to a game line, even in whitespace, is a mistake. BunkerVR's internal tools
  run this check on the public export.

### Line endings

Line endings break mods quietly. A file whose every line changed from CRLF to LF looks identical in an editor, and
it produces a patch that rewrites the whole file.

> **In BunkerVR:** the game's scripts are CRLF, and a few of them mix in some bare-LF lines. The mod's notes, C++ and
> build files are LF. Once, Git Bash's `sed -i` rewrote every CRLF in the largest script to LF in a single command.
> An editing tool caused smaller damage: it emptied lines that held only whitespace, dropped a trailing space from a
> game line, and turned a mixed file into an all-CRLF one.

Defenses:

- **Tell git to store the bytes as they are.** With `* -text` in `.gitattributes`, git never converts line endings
  on commit or checkout, whatever `core.autocrlf` is set to on the computer that clones the repository. Setting
  `core.autocrlf` to `false` as well does no harm.
- **Never run tools that rewrite files on the game's scripts:** no `sed -i`, no formatters, no "fix line endings on
  save".
- **Count line endings byte by byte** after edits, and compare with the original. Don't let text tools tell you: in
  Git Bash, a `grep` for a trailing carriage return once counted every line of an LF file as CRLF.

```powershell
# Line endings of a file, counted byte by byte: CRLF, bare LF, and lines ending in a space.
param([string]$Path)
$b = [IO.File]::ReadAllBytes($Path)
$crlf = 0; $lf = 0; $space = 0
for ($i = 0; $i -lt $b.Length; $i++) {
    if ($b[$i] -ne 10) { continue }
    if ($i -gt 0 -and $b[$i - 1] -eq 13) { $crlf++; $before = $i - 2 } else { $lf++; $before = $i - 1 }
    if ($before -ge 0 -and $b[$before] -eq 32) { $space++ }
}
'{0}: {1} CRLF, {2} bare LF, {3} ending in a space' -f $Path, $crlf, $lf, $space
```

- **Read every removed line before committing.** Run `git diff -U0` and look at each `-` line: each must be one you
  meant to change.

The patch format above counts lines by `\n` and keeps any `\r` inside the line, so it carries mixed files exactly as
they are.

## New models in the game's own format

A mod sometimes needs models the game does not have, such as a bandage dressing that grows round the arm. If the game
draws only compiled models, write yours in that format, starting from one of the game's own files of the same kind
and keeping its header.

> **In BunkerVR:** the released game draws only its compiled `.msh` models; a `.dae` file beside one is used only to
> look the name up. The dressing wound on the forearm is 32 slices, each a small model of its own, shown one by one.
> One missing number in the file layout shifted every triangle by one corner, which gave a checkerboard of holes that
> looked like culling, shadow acne or z-fighting and cost five test runs. Triangles face the side from which their
> corners run clockwise.

Check a new model in the hand from several sides, and brighten dark test pictures before judging it.

## When a game has no scripts

The direct-line idea still applies: one typed call per message, registered or hooked in one place, logged, and
checked. What changes is where the gameplay code lives.

| The game | Where your gameplay goes | Tools |
|---|---|---|
| Unreal Engine | Lua or C++ mods that reach the game's objects through Unreal's reflection; UEVR plugins | [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), [UEVR](https://github.com/praydog/UEVR) and its plugin API |
| Unity (Mono or IL2CPP) | C# plugins that patch the game's methods at run time | [BepInEx](https://github.com/BepInEx/BepInEx) or [MelonLoader](https://github.com/LavaGang/MelonLoader), with [Harmony](https://github.com/pardeike/Harmony); [UUVR](https://github.com/Raicuparta/uuvr) for the VR side |
| A Lua-scripted engine | Your C functions pushed into the game's Lua state, then Lua scripts as above | The Lua C API; a hook on a function that receives the game's `lua_State` |
| Compiled C++ only | C++ in your DLL, calling the game's functions and reading its objects | A debugger, [ReClass.NET](https://github.com/ReClassNET/ReClass.NET) to map the game's classes, byte patterns for every function |

The last row is the hard one. Every mechanic becomes C++ written against classes you mapped by hand, every
function you call needs a byte pattern, and every game update can move all of them. Plan for several times the work
of a scripted game, keep the scope small, and keep notes of every class layout you rely on.

## Pitfalls

- **Messages hidden in another value.** A camera roll or any other carrier needs a code per message, carries only
  floats, and grows timing bugs. Register real functions from the start.
- **Registering too late.** Scripts that call your functions fail to compile if the game compiled them first. Add
  your functions right after the game's own registration, and log the order.
- **Registering twice.** If the registration function runs again, or the game creates a second script engine, adding
  the same functions to the same engine fails (AngelScript answers `asALREADY_REGISTERED`), and in AngelScript any
  failed registration makes every later script build fail. Register once per engine and remember which engine.
- **A name clash.** A native function with the name and parameters of an existing script function breaks
  compilation. Use a prefix nobody uses.
- **Strings across builds.** A build against the debug C runtime lays out `std::string` differently from the game's
  release build. Read the game's layout explicitly, and never let the game free your memory.
- **News from a paused update.** Callbacks that stop while the game is paused leave the DLL with stale data. Send
  what paused screens need from callbacks that keep running.
- **A checker that skips files silently.** Plant a fault in the file you changed and make sure the checker reports it.
- **Two lists drifting apart.** The DLL's function table and the checker's list must match; compare them on every
  change.
- **Shipping the game's files, or diffs with context.** Both carry the game's text. Ship line counts and your own
  lines only, with hashes of the exact original.
- **Reformatting game lines.** Every touched game line grows the patch and hides the real changes. Touch game lines
  only on purpose.
- **Line-ending rewrites.** `sed -i`, git's `autocrlf` and editors' save options can rewrite a whole CRLF file. Store
  bytes as they are and count line endings after every edit.
- **Forgetting the flat game.** Every VR branch sits behind a VR check, and the flat path stays as the game had it.
- **Trusting every function in the script API.** A listed function is not a promise that every object implements it.
  In BunkerVR, asking a collision shape for its sub-shapes was a pure virtual call for the shapes the game really uses,
  and the game crashed as soon as a hand grabbed a drawer. Try each new engine call on the objects you will really
  pass it, in a test map, and keep a list of calls that are off limits.

## Checklist

- [ ] The DLL and the scripts have a clear split: the DLL measures and draws, the scripts decide.
- [ ] The mod's functions are registered in the game's script engine, after the game's own and before any script
      compiles.
- [ ] The log shows the hook's line before the registration's line, the global function count before and after,
      and any failed registration.
- [ ] Every function name has the mod's own prefix, unused anywhere in the game.
- [ ] Strings crossing the boundary use the game's own layout, and memory never changes owner.
- [ ] Commands from the DLL go into a queue that a script polls each update.
- [ ] A script checker compiles every script outside the game, with the game's API listing and the mod's list.
- [ ] The checker has been shown to catch a planted fault in the files you changed.
- [ ] A script compares the DLL's function table with the checker's list.
- [ ] Past mistakes are tripwires that run with every check.
- [ ] Every VR branch in a game script checks that VR is active and leaves the flat game intact.
- [ ] Objects and variables the mod creates for VR are kept out of the game's saves.
- [ ] Mod lines inside game files are marked with the mod's name in a comment.
- [ ] Patches carry only the mod's lines, line counts, and SHA-256 hashes of the original and the result.
- [ ] The untouched originals of every patched file are kept privately, recorded before the first edit.
- [ ] A check proves that no game line changed except on purpose.
- [ ] Git stores the scripts byte for byte (`* -text`), and line endings are counted after edits.

## Further reading

- AngelScript: [the library](https://www.angelcode.com/angelscript/),
  [registering a function](https://www.angelcode.com/angelscript/sdk/docs/manual/doc_register_func.html) and
  [the engine interface](https://www.angelcode.com/angelscript/sdk/docs/manual/classas_i_script_engine.html)
  (`RegisterGlobalFunction` and its return codes)
- Git: [gitattributes](https://git-scm.com/docs/gitattributes) (the `text` attribute and line endings)
- [MinHook](https://github.com/TsudaKageyu/minhook), for the detour on the game's registration
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) and [UEVR](https://github.com/praydog/UEVR)
  ([documentation](https://docs.uevr.io/)) for Unreal Engine games
- [BepInEx](https://github.com/BepInEx/BepInEx), [MelonLoader](https://github.com/LavaGang/MelonLoader),
  [Harmony](https://github.com/pardeike/Harmony) and [UUVR](https://github.com/Raicuparta/uuvr) for Unity games
- [ReClass.NET](https://github.com/ReClassNET/ReClass.NET), for mapping a game's classes in memory
- BunkerVR's source: [scriptfuncs.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/scriptfuncs.cpp) (the
  registration and every function),
  [BunkerVRPatch.cs](https://github.com/EdittheWall/BunkerVR/blob/main/tools/BunkerVRPatch.cs) (the patch format),
  [docs/building.md](https://github.com/EdittheWall/BunkerVR/blob/main/docs/building.md) (working on the scripts and
  the patches), and [docs/how-it-works.md](https://github.com/EdittheWall/BunkerVR/blob/main/docs/how-it-works.md)
