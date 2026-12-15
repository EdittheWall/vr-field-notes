# 10. Testing without a headset

Every VR change has to be tried by a person wearing a headset, and that person's time is the scarcest resource on the project. This chapter describes a test pyramid, from checks that cost a second to checks that cost a tester's evening, and what each layer catches and misses. Most of it is about the layer that made the biggest difference for BunkerVR: a pretend headset. That is an OpenXR runtime of your own that the real, unmodified game runs with, driven by scripts that move the head and hands, press buttons and save an image of each eye.

BunkerVR's test tools (the pretend headset, its run harness, the replays, motion playback, the benches, the in-headset test list, the script checker and the script tests) are internal and not published. This chapter describes them as designs you can rebuild for your own game.

## Why headset time is the bottleneck

A flat mod can be tested by starting the game and looking. A VR mod needs someone to put the headset on, find the right place in the game, do the thing, take the headset off and describe what happened. The round trip takes minutes and depends on one person being free, and the person who wrote the code learns what broke only afterwards, from the logs. On a VR mod, checking the work takes longer than writing it. The aim of this chapter is to move checking off the headset, so that:

- most breakage is caught before anyone puts the headset on;
- headset time goes to what only a person can judge: comfort, feel, and how things look up close;
- every problem a person reports comes with enough data to reproduce it without them.

> **In BunkerVR:** the mod was built in hundreds of small changes, each committed on its own. Every change runs the cheap layers, which take seconds. Merges into the main branch and releases also wait for the expensive layers: the whole suite of 62 replays (automated PASS/FAIL runs of single mechanics) takes about 27 minutes with the pretend headset, and then a person checks the change in the headset.

## The pyramid at a glance

| Layer | When it runs | Cost | Catches | Misses |
|---|---|---|---|---|
| 1. Static checks | Every change | Seconds | Scripts that do not build, numbers and names that disagree across files, line-ending damage, C++ that does not compile | Anything about behavior |
| 2. Unit tests | Every change to script functions or standalone C++ | Seconds | Wrong maths, NaN, edge cases, file parsing | Anything that needs the engine running |
| 3. Pretend headset runs | Before every merge and release | Minutes to an hour | Broken mechanics, crashes, script exceptions, view jumps, bad placement, frame-time growth | Comfort, feel, compositor behavior, real tracking noise |
| 4. In-headset test list | After each build, by a person | A minute per check | Feel, look, comfort | Rare cases |
| 5. Testers | Before a release | Days | Other headsets, PCs, play styles | Nothing is cheap to fix by then |

Run the cheap layers on everything. When something slips through to a more expensive layer, ask whether a cheaper one could have caught it, and add that check.

## Layer 1: static checks

### A script checker on the game's real API

If the game runs gameplay scripts, a script that does not build is the most common and most expensive mistake, because games often fail quietly: they log an error and run without that script. Build a checker that compiles every script outside the game:

1. Embed the same script engine, at the version the game uses.
2. Register every function and type the game gives its scripts, as stand-ins that do nothing. Some games ship a listing of their script API (Amnesia: The Bunker has one in its game folder); otherwise, collect the declarations from the game's own scripts.
3. Register the mod's own script functions from a list, and keep that list in step with the C++ table that registers them in the game. A second small check compares the two.
4. Build each root script the way the game does: on its own, with what it includes.
5. Print errors in the game's format and return the error count as the exit code.

```cpp
// The core of a script checker (simplified): each root script built on its own.
#include <angelscript.h>
#include "scriptbuilder.h" // AngelScript's CScriptBuilder add-on
#include <cstdio>
#include <string>
#include <vector>

static int g_errors = 0;

static void OnMessage(const asSMessageInfo* m, void*)
{
    if (m->type != asMSGTYPE_ERROR) return; // the game's own scripts give many warnings
    std::printf("%s (%d, %d) : ERR : %s\n", m->section, m->row, m->col, m->message);
    ++g_errors;
}

static void StandIn(asIScriptGeneric*) {} // nothing runs: only the compile is checked

int CheckRoots(const std::vector<std::string>& roots, const std::vector<std::string>& declarations)
{
    g_errors = 0;
    asIScriptEngine* engine = asCreateScriptEngine();
    engine->SetMessageCallback(asFUNCTION(OnMessage), nullptr, asCALL_CDECL);
    RegisterValueTypes(engine); // vectors, matrices, strings: sizes and operators by hand
    for (const std::string& d : declarations) // the game's listing, then the mod's list
        engine->RegisterGlobalFunction(d.c_str(), asFUNCTION(StandIn), asCALL_GENERIC);
    for (const std::string& root : roots)
    {
        CScriptBuilder builder;
        builder.SetIncludeCallback(IncludeAsTheGameDoes, nullptr); // the game's rules for #include
        builder.StartNewModule(engine, "check");
        builder.AddSectionFromFile(root.c_str());
        builder.BuildModule(); // errors arrive in OnMessage
        engine->DiscardModule("check");
    }
    engine->ShutDownAndRelease();
    return g_errors; // the exit code
}
```

The sketch registers only global functions. The game's listing also declares classes and their methods, which a real checker registers the same way, with `RegisterObjectType` and `RegisterObjectMethod` and stand-ins. By default, `CScriptBuilder` looks for an `#include` file relative to the file that includes it; if the game resolves includes differently (HPL3 can also find a script by its file name alone), give the builder an include callback that does what the game does. Because a failed registration makes AngelScript refuse every later build, a mistake in your stand-ins shows up as errors rather than passing silently.

Two things make a checker trustworthy:

- **Calibrate it.** It must reproduce the game's exact output for a known-bad file and report zero errors on the game's untouched scripts. Where it reports an error that the game does not, the gap is in your stand-ins: list it as a known false error or fix the checker, never the script.
- **Prove its coverage.** Plant a fault in each kind of file and confirm that it is reported. A checker that silently skips files is worse than none, because people believe its zero.

> **In BunkerVR:** the checker was built after a script declared a vector parameter as `&inout`, which the engine refuses for that type; the game dropped the script, and the player's whole body vanished in the headset. The checker uses the game's own AngelScript version and API listing, and expects 0 errors across 191 files (with about 1,200 warnings, most of them in the game's own scripts). Its first version compiled only 155 files: scripts whose class derives from a class in another file were never treated as roots, so edits to them were only ever compiled by the game. A planted fault exposed the gap. A few of the game's level scripts give one known false error each, and "exactly one" is written down as their expected result.

### Tripwires: past mistakes that must never come back

Some mistakes no compiler sees, because two files must agree on a number or a name: a script command number handled in two places, a menu action number reused, a hint key spelled differently in the C++ and in the scripts. Each file looks fine on its own.

A tripwire is a check written from a real past fault and run with every static check, so that this kind of fault fails loudly if it ever appears again. Write one each time something slips through that a text search could have found.

```powershell
# Tripwire: a script command number handled by two branches. The first branch
# takes it and the second never runs, with no error anywhere.
param([string]$Game)
$seen = @{}; $problems = 0
Get-ChildItem -Recurse -Filter *.hps (Join-Path $Game 'script') | ForEach-Object {
    $lines = [IO.File]::ReadAllLines($_.FullName)
    for ($i = 0; $i -lt $lines.Count; $i++) {
        foreach ($m in [regex]::Matches($lines[$i], 'alCommand\s*==\s*(\d+)')) {
            $n = [int]$m.Groups[1].Value
            $here = "$($_.Name) line $($i + 1)"
            if ($seen.ContainsKey($n)) { "TRIPWIRE: command $n at $($seen[$n]) and at $here"; $problems++ }
            else { $seen[$n] = $here }
        }
    }
}
"=== tripwires: $problems problem(s)"
if ($problems -gt 0) { exit 1 }
```

> **In BunkerVR:** a new test command was given the number that the shotgun's shoulder holster already used. The test's branch came first and took the number, and the shotgun silently stopped going onto the shoulder until a headset test found it. The tripwires now check script command numbers (handled twice, never handled, sent but unhandled), menu action numbers, hint keys against the hint table, and option numbers against the C++ that serves them: about 3,400 checks, ending in one line that must report zero problems. Each rule was proved on a planted fault before it was trusted.

Tripwires work on logs too. The replays described below fail on any game log line containing the integer that the game's scripts print for NaN: a NaN in a camera or bone matrix shows up there before anyone sees a broken view.

### Line endings, and other cheap guards

Game script folders often mix line endings. BunkerVR's game scripts are CRLF, its C++ and notes are LF, and a few game files contain both. A tool that rewrites line endings (a stream editor, an editor's save option, git's `autocrlf`) turns a one-line change into a whole-file diff. Count line endings byte by byte, and compare each changed file with its last commit. Store files byte for byte in git: with `* -text` in `.gitattributes`, git converts nothing, whatever `core.autocrlf` says. Do not judge line endings by grepping for a trailing carriage return in a Unix-like shell on Windows: depending on the tools, that counts every line as CRLF.

```powershell
function Get-LineEnds([string]$Path) {
    $b = [IO.File]::ReadAllBytes($Path); $crlf = 0; $lf = 0; $cr = 0
    for ($i = 0; $i -lt $b.Length; $i++) {
        if ($b[$i] -eq 10) { if ($i -gt 0 -and $b[$i - 1] -eq 13) { $crlf++ } else { $lf++ } }
        elseif ($b[$i] -eq 13 -and ($i + 1 -ge $b.Length -or $b[$i + 1] -ne 10)) { $cr++ }
    }
    [pscustomobject]@{ File = $Path; CRLF = $crlf; LF = $lf; LoneCR = $cr }
}
```

Three more guards cost seconds:

- **A compile check.** Compile the changed C++ files with the build's exact flags into a scratch folder before the full build. This finds errors without touching the installed DLL, even while the game runs (the full build cannot replace a DLL that the game has loaded).
- **A list check.** Compare the mod's table of script functions with the list the checker uses.
- **A state check.** If the install can be switched between the flat game and the VR mod, confirm which state it is in before a build, a run or a commit. Testing the flat game's scripts and calling it a pass wastes a whole run.

## Layer 2: unit tests on the real scripts

The checker proves that the scripts build. Unit tests prove the maths in them, and they run on the mod's real script files, not on a port.

Build the test runner on top of the checker. Where the checker's stand-ins do nothing, the runner's stand-ins are real: vectors, matrices, quaternions and the maths library, implemented to behave exactly as the engine's do. That match matters more than anything else in the runner:

- the matrix layout (BunkerVR's engine stores matrices row by row, with the translation in elements 3, 7 and 11);
- which accessors return rows and which return axes (in that engine, `GetRight`, `GetUp` and `GetForward` return rows, so the true axes come from multiplying the matrix by a unit vector);
- the quaternion's storage order (x, y, z, w), and the length below which the engine leaves a vector unnormalized.

Tests are written in the game's script language and `#include` the mod's scripts. Every function named `Test...` runs with a fresh copy of the file's globals. Anything a test reaches that the runner does not implement returns zero and is listed under the test's result, so you can tell when a test went somewhere the stand-ins do not cover.

```angelscript
// tests/test_lean.hps: runs outside the game, on the mod's real body script.
#include "custom/helpers/helper_mymod_body.hps"

void TestUprightAtRest()
{
	cVector3f vLean = MyMod_LeanFor(cVector3f(0.2f, -0.25f, 0.4f), 0.70f);
	CheckNear(vLean, cVector3f(0, 0, 0), 0.001f, "hands at rest: no lean");
}

void TestLeanFollowsFarReach()
{
	cVector3f vLean = MyMod_LeanFor(cVector3f(0.2f, -0.05f, 0.85f), 0.70f);
	Check(vLean.z > 0.02f, "a reach past the arm's length leans the body forward");
	Note("lean " + vLean.z);
}
```

Rules that came from using it:

- **Test the runner first.** A file of hand-worked results for its own vectors, matrices and quaternions runs before everything else. If it fails, no other result counts.
- **Run the tests on every change to a script function or constant**, not only on maths changes. Removing a constant once broke a test file's build, and nobody saw it until the tests ran again.
- **A failing test can be wrong.** Read the function's own comment before calling a failure a bug: one function deliberately leaves a turn alone at exactly 90 degrees, and its first test expected otherwise.
- **Know your engine's NaN.** In BunkerVR's engine, script comparisons with NaN cannot be trusted, so NaN is detected by converting the value to an integer and comparing it with the minimum integer.

> **In BunkerVR:** 156 tests run outside the game in seconds. One came from the replays: a creature's kill animation turned the game's camera to NaN on its fourth frame. The engine eased the camera between two orientations that faced almost the same way but lay on either side of the 180-degree yaw wrap, so their quaternions came out nearly opposite. The engine takes the arc cosine of the quaternions' dot product without clamping it to -1..1, and the player's bones carry the body's world scale (about 1.16), which made one quaternion about 8% too long and pushed the dot product out of range. The test reproduces the logged numbers with the engine-exact interpolation and checks the fix.

### C++ without the game

Keep the files that hold logic free of OpenXR and OpenGL, and they can be tested on their own: compile the file with a small test program that defines stand-ins for whatever it calls from the rest of the mod. BunkerVR tests its grips file parser this way (68 checks), and tests its motion recorder, test list and menu page together. The hand-pose tool, a Dear ImGui window, is driven by a script that clicks widgets by label through ImGui's test engine and saves images of the window.

One trap: if two .cpp files each define a struct with the same name, that breaks C++'s one-definition rule. The compiler-generated member functions, such as the copy constructor, have the same name in both files, the linker keeps only one of them, and the program then runs the other file's code and crashes. Keep file-private types in an anonymous namespace.

## Layer 3: a pretend headset

### Three ways to stand in for the player

| Approach | How | For | Against |
|---|---|---|---|
| A. A real headset on the desk | The mod plays recorded movement instead of reading the controllers; the headset's proximity sensor is bypassed | The real compositor and timing | The headset must stay plugged in and awake |
| B. A simulator runtime | An OpenXR runtime with no hardware | The game's whole path runs; nothing to plug in | Must support your graphics API and be scriptable |
| C. No headset software | The mod draws the eyes into its own images and skips OpenXR | Runs anywhere | Tests stand-ins, not the path players use |

For option A on a Rift, the Oculus Debug Tool's Bypass Proximity Sensor Check keeps the headset running without being
worn; it returns to off when the Oculus software restarts.

BunkerVR chose B, with a runtime of its own: the game runs unchanged, the mod runs its normal OpenXR path, and nothing in the PC's VR setup changes.

### What the public simulators offer

Check these yourself, because both change often. At the time of writing:

- **Meta XR Simulator** is an OpenXR runtime for Windows and macOS. Its current documentation makes it the PC's active runtime with a toggle in its window; the documentation for its older 1.x versions also described choosing it for a single process with `XR_RUNTIME_JSON`. Its Session Capture records head and controller input to a file and replays it, and an unattended replay can be started from its settings file. A replay gives no pass or fail: the documentation leaves the verdict to your harness, from the exit status and the logs. The documentation lists Vulkan, Direct3D 11 and Direct3D 12 on Windows and says that OpenGL is not supported; a public forum report against version 1.77 shows an OpenGL app refused at `xrCreateInstance` because `XR_KHR_opengl_enable` is not offered, while the same app's Direct3D 11 path worked. If your game uses Direct3D or Vulkan, try the simulator before building your own runtime.
- **Monado** is an open-source OpenXR runtime. It supports OpenGL, Vulkan, Direct3D 11 and Direct3D 12 clients, a "remote" driver whose devices are moved from a separate GUI, and a keyboard-and-mouse "qwerty" driver. Its main platform is Linux; its site says that on Windows mostly the simulated headset and controller drivers are usable. Its compositor needs the OpenGL driver to offer a memory-sharing extension (its README says Intel's Linux OpenGL driver lacks it), so you have to try whether its Windows OpenGL path works with your game and graphics card. BunkerVR did not try it.

Neither simulator, as documented, offered everything BunkerVR's tests needed at once: an OpenGL game on Windows, head and hands set from a script while the game runs, an image of either eye on command, and behaving like a specific runtime on command (SteamVR's swapchain limit, a lost session, a refused frame). A runtime of your own does exactly what your tests need, and it is less work than it sounds.

### How the loader finds a runtime

An OpenXR program links the OpenXR loader, which finds the runtime through a JSON manifest:

- On Windows, the path of the active runtime's manifest is in the registry under `HKEY_LOCAL_MACHINE\SOFTWARE\Khronos\OpenXR\1`, value `ActiveRuntime`. Changing it changes every OpenXR program on the PC, so do not change it for tests.
- The `XR_RUNTIME_JSON` environment variable overrides the registry for one process. The loader ignores it in an elevated (administrator) process, because a normal user's process could have set it.
- A relative `library_path` in the manifest is relative to the manifest's folder, but a bare file name is searched for on the system's library path. Write `./` in front of the file name.

```json
{
    "file_format_version": "1.0.0",
    "runtime": {
        "name": "Pretend headset",
        "library_path": "./pretend_xr.dll"
    }
}
```

Setting the variable in your shell does not help when a store client starts the game: the game inherits the client's environment, not yours. Instead, set it inside the mod, before its first OpenXR call, when a note file asks for a test run. The mod carries its own copy of the loader (a flat game has none), so nothing about the game's install matters.

```cpp
// Before the first OpenXR call. The loader reads XR_RUNTIME_JSON for this process
// only, so nothing on the PC changes, and a game started by Steam still gets it.
static bool UsePretendRuntimeIfAsked(const std::wstring& modFolder)
{
    std::wstring note = modFolder + L"start_pretend_headset.txt";
    std::wstring manifest = modFolder + L"tools\\pretend\\pretend_xr.json";
    if (GetFileAttributesW(note.c_str()) == INVALID_FILE_ATTRIBUTES) return false;
    if (GetFileAttributesW(manifest.c_str()) == INVALID_FILE_ATTRIBUTES) return false;
    if (!SetEnvironmentVariableW(L"XR_RUNTIME_JSON", manifest.c_str())) return false;
    Log("VR: a run with the pretend headset."); // the harness waits for this line
    return true;
}
```

### The smallest runtime that works

A runtime is a DLL that exports `xrNegotiateLoaderRuntimeInterface` and gives the loader an `xrGetInstanceProcAddr` that answers every function name the game asks for. Start with a table of names, return `XR_ERROR_FUNCTION_UNSUPPORTED` for the rest, and log every name you refuse: that log is your to-do list.

```cpp
#define XR_USE_GRAPHICS_API_OPENGL
#define XR_USE_PLATFORM_WIN32
#include <windows.h>
#include <openxr/openxr.h>
#include <openxr/openxr_platform.h>
#include <openxr/openxr_loader_negotiation.h>
#include <cstring>

#define NAMED(f) { "xr" #f, (PFN_xrVoidFunction)f }
static const struct { const char* name; PFN_xrVoidFunction fn; } kTable[] = {
    NAMED(CreateInstance), NAMED(GetSystem), NAMED(CreateSession), NAMED(WaitFrame),
    NAMED(BeginFrame), NAMED(EndFrame), NAMED(LocateViews), NAMED(CreateSwapchain),
    // ... about fifty in all for a typical game
};

static XrResult XRAPI_CALL GetProc(XrInstance, const char* name, PFN_xrVoidFunction* out)
{
    if (std::strcmp(name, "xrGetInstanceProcAddr") == 0) { *out = (PFN_xrVoidFunction)GetProc; return XR_SUCCESS; }
    for (const auto& e : kTable)
        if (std::strcmp(e.name, name) == 0) { *out = e.fn; return XR_SUCCESS; }
    Log("not offered: %s", name);
    *out = nullptr;
    return XR_ERROR_FUNCTION_UNSUPPORTED;
}
```

This lookup is simplified. When the instance is `XR_NULL_HANDLE`, a strict runtime answers only the functions an application may call before it has an instance (`xrCreateInstance`, `xrEnumerateInstanceExtensionProperties` and `xrEnumerateApiLayerProperties`) and refuses other names with `XR_ERROR_HANDLE_INVALID`.

The negotiation function must check what the loader offers: the structures' types, versions and sizes, and the ranges of loader interface versions and OpenXR API versions it accepts. If the runtime supports nothing in those ranges, it returns `XR_ERROR_INITIALIZATION_FAILED`:

```cpp
#define MAJOR_MINOR(v) XR_MAKE_VERSION(XR_VERSION_MAJOR(v), XR_VERSION_MINOR(v), 0)

extern "C" __declspec(dllexport) XrResult XRAPI_CALL xrNegotiateLoaderRuntimeInterface(
    const XrNegotiateLoaderInfo* info, XrNegotiateRuntimeRequest* request)
{
    const XrVersion ours = XR_MAKE_VERSION(1, 0, 0);   // the OpenXR version this runtime implements
    if (!info || !request
        || info->structType != XR_LOADER_INTERFACE_STRUCT_LOADER_INFO
        || info->structVersion != XR_LOADER_INFO_STRUCT_VERSION || info->structSize != sizeof(*info)
        || request->structType != XR_LOADER_INTERFACE_STRUCT_RUNTIME_REQUEST
        || request->structVersion != XR_RUNTIME_INFO_STRUCT_VERSION || request->structSize != sizeof(*request)
        || info->minInterfaceVersion > XR_CURRENT_LOADER_RUNTIME_VERSION
        || info->maxInterfaceVersion < XR_CURRENT_LOADER_RUNTIME_VERSION
        || MAJOR_MINOR(info->minApiVersion) > ours || MAJOR_MINOR(info->maxApiVersion) < ours)
        return XR_ERROR_INITIALIZATION_FAILED;
    request->runtimeInterfaceVersion = XR_CURRENT_LOADER_RUNTIME_VERSION;
    request->runtimeApiVersion = ours;                 // within the loader's range, as required
    request->getInstanceProcAddr = GetProc;
    return XR_SUCCESS;
}
```

This is for a 64-bit DLL. A 32-bit build also needs a `.def` file, so that the exported name stays undecorated for the loader's `GetProcAddress`.

| Group | Pretend behavior |
|---|---|
| Instance and system | Offer only the graphics extension the game needs; report one stereo headset with plausible limits |
| Session states | Step through READY, SYNCHRONIZED, VISIBLE and FOCUSED with events from `xrPollEvent`; on command go to VISIBLE (headset menu open), STOPPING (headset off) or LOSS_PENDING |
| Spaces | Keep each space's pose; `xrLocateSpace` composes them; report positions as tracked |
| Views | Two eyes 6.5 cm apart around the scripted head, with a real headset's field of view (BunkerVR copies a Rift CV1's from the mod's own log) |
| Actions | Store paths and bindings; answer button, trigger, stick and pose queries from the control file |
| Swapchains | OpenGL textures made in the game's context (below) |
| Frame loop | `xrWaitFrame` paces at 90 frames a second; `xrEndFrame` validates the layers and saves images |
| Haptics | Log each vibration with its hand and duration, so tests can check them |

> **In BunkerVR:** the pretend runtime is one C++ file of about 1,500 lines that answers about fifty OpenXR functions. The loader unloads a runtime when its instance is destroyed and loads it again for the next instance, so the runtime would forget its earlier objects. Instead, the runtime pins itself in memory when it loads, so that it can refuse handles from an earlier instance the way a real runtime does.

### OpenGL swapchains and images of each eye

In BunkerVR the mod calls the runtime on the game's render thread with the game's OpenGL context current, so a swapchain can be a ring of ordinary textures. (The `XR_KHR_opengl_enable` specification only promises that the context is not current on another thread during those calls; a runtime meant for any application would make it current itself.) `xrCreateSwapchain` makes three textures with `glGenTextures` and `glTexImage2D`, with every mip level the application asked for; `xrAcquireSwapchainImage` hands out the next index; `xrReleaseSwapchainImage` remembers it as the last finished image. At `xrEndFrame`, when the control file asks for an image, read back that image for the eye wanted.

```cpp
// In xrEndFrame, when an image is wanted: the eye's last finished image.
// (GL_PIXEL_PACK_BUFFER and PFNGLBINDBUFFERPROC come from glext.h.)
static std::vector<unsigned char> ReadEye(const Swapchain* chain)
{
    std::vector<unsigned char> pixels((size_t)chain->width * chain->height * 4);
    auto bindBuffer = (PFNGLBINDBUFFERPROC)wglGetProcAddress("glBindBuffer");
    GLint packBuffer = 0, packAlignment = 4, texture = 0;
    glGetIntegerv(GL_PIXEL_PACK_BUFFER_BINDING, &packBuffer); // if the game left one bound,
    glGetIntegerv(GL_PACK_ALIGNMENT, &packAlignment);          // glGetTexImage would write into it
    glGetIntegerv(GL_TEXTURE_BINDING_2D, &texture);
    if (bindBuffer) bindBuffer(GL_PIXEL_PACK_BUFFER, 0);
    glPixelStorei(GL_PACK_ALIGNMENT, 1);
    glBindTexture(GL_TEXTURE_2D, chain->images[chain->lastReleased]);
    glGetTexImage(GL_TEXTURE_2D, 0, GL_RGBA, GL_UNSIGNED_BYTE, pixels.data());
    glBindTexture(GL_TEXTURE_2D, (GLuint)texture);             // leave the game's state as found
    glPixelStorei(GL_PACK_ALIGNMENT, packAlignment);
    if (bindBuffer) bindBuffer(GL_PIXEL_PACK_BUFFER, (GLuint)packBuffer);
    return pixels; // bottom row first, as in a .bmp file; the harness converts it with ffmpeg
}
```

Restore every piece of OpenGL state you change: the game does not expect a runtime to touch its bindings. For a Direct3D game the same design uses D3D textures and a copy to a staging texture. An eye image is not shaped like the view through the lens: scale it to the lens's proportions before judging a shape, and read raw pixel values when measuring brightness, because brightening a dark image for viewing also lifts its blacks.

### Scripted head, hands and buttons

Drive the runtime with a text file that holds the whole state. The runtime reads it again whenever its write time changes (checking at most every 50 ms), so a test changes one line and the head moves.

```text
ease 0.3                                     the moves' time constant, in seconds
floor -1.2                                   the play area's floor, below the head's rest position
head 0 0 0 30 -10 0                          x y z (m; x right, y up, -z ahead) yaw pitch roll
left -0.2 -0.47 -0.25 0 0 0
right 0.15 -0.25 -0.40 0 0 0
value /user/hand/right/input/squeeze/value 1
vec /user/hand/left/input/thumbstick 0 1
shot 7 holster_check                         an image, once per new number
rate 45                                      behave like a headset that fell back to half rate
lose 2 session                               once per new number: the session is lost
```

Design choices that mattered:

- **Ease toward targets, with a speed limit.** Each frame, an eased move covers a share of the distance left, so with a short time constant the first frame can be faster than any head: a one-meter move with a 0.05-second ease went 22 cm in one frame. Cap the head's vertical speed at a human figure (BunkerVR uses 5 m/s) unless a test turns the cap off.
- **Number one-time commands,** so that reading the file again never repeats an image or a lost session.
- **Pace the frame loop.** `xrWaitFrame` waits for the next 90 Hz tick and does not make up for late frames.
- **Behave like other runtimes.** BunkerVR's runtime can act like SteamVR: its name, its eye image size, its limit of 16 swapchains per game (the 17th refused with `XR_ERROR_LIMIT_REACHED`, as a tester's log showed), and its habit of failing swapchain creation when an OpenGL error was left waiting. It can also present Valve Index controllers instead of Oculus Touch. Each of these came from a real report and became a replay variant.
- **Validate like a strict runtime.** Refuse a frame whose poses are not finite numbers or whose quaternions are not unit length, and refuse handles from an earlier session. A runtime that accepts anything hides bugs that a real one exposes.
- **Simulate failures:** runtime not running, no headset ready, headset off, headset menu open, session lost, instance lost, one frame refused. Otherwise recovery code runs only when something goes wrong for a player.

When the test runtime falls back to half rate, do it the way a real runtime does: keep reporting the full refresh rate
and deliver frames late. In BunkerVR, a test runtime that reported 45 Hz as its own rate never set off the mod's
half-rate path, and the game's logic stayed at its own 120 Hz. Reporting 90 Hz and running at 45 reproduced the Rift's
fallback.

### Remote commands, reports and timings

The runtime moves the body, but tests also need to steer the game. Give the mod a command channel that exists only in a pretend run: a text file of numbered lines that the mod checks ten times a second, acting on each line whose number is higher than the last one it acted on.

| Command | What the mod does |
|---|---|
| `jump map=... start=... give=... spawn=...` | Loads a level at a start spot, gives items, places things ahead |
| `script <n>` | Runs a numbered test command in the scripts (a report, a state set up) |
| `mark <words>`, `say <words>` | Writes a marker into the logs, so a test can find its own lines |
| `menu <n>`, `page <n>` | Presses a button of the mod's menu, opens a menu page |
| `set key=value` | Changes a setting or a drawing switch for this run only |
| `timings <words>` | Logs the frame-time breakdown now, then every 10 seconds for a minute |

The scripts print state on request: a report line with the eyes, feet and palms, the player's state, how dark the view is, and what each hand holds. Parse numbers with a pattern that accepts only number characters. Open the mod's log with read-write sharing so you can read it while the game writes to it. Expect the game's own log to be locked and written in bursts while the game runs, and read it after the game closes.

The pretend runtime costs almost nothing, so pretend frame times are lower than a headset's. They are still good for comparisons once calibrated against real numbers.

> **In BunkerVR:** about 8 ms of pretend frame time corresponded to the edge of the Rift's 11.1 ms budget. These costs exist only with a real runtime: the Rift runtime's own `xrEndFrame` took about 0.5 ms of the game's thread, and the mod's handing over of each frame took 1.4 to 1.8 ms on the real runtime against 0.6 ms with the pretend one.

You can measure the delay from a pose to the image directly. Tilt the head pose by a large angle for one chosen headset
frame a few frames ahead, capture the eye image of each frame around it, and find the first one that differs: the
offset is the number of frames between handing the game a pose and seeing it. Keep this in the developer build, since
it tilts a frame in the headset. In BunkerVR the capture once sat on F9, a common recording hotkey, and in player
builds it wrote three 10 to 20 MB bitmaps on the game's thread and tilted one frame by about 26 degrees; it is now
developer-only and works only with the game's window in front.

## The run harness

A harness starts the game, waits for it, steers it, saves images, stops it and puts everything back. Most of its code is the last part, because the game writes files that belong to the player.

**Start:**

1. Refuse to start if the game is running. If the last run was never put back, put it back first.
2. Keep copies of every file a run can change: the mod's settings, grips and hint counts, and the game's own stats files (deaths, play time). Keep dated copies of the settings too.
3. Refuse to start if the settings file looks like a pretend run's rather than the player's.
4. Write a marker that says a put-back is pending, then write the test body's calibration into the settings.
5. Write the note file that asks for the pretend runtime, and launch the game through the Windows shell (`explorer.exe steam://rungameid/<appid>`), not as a child process of your tool.
6. Wait for the game's process, then for the mod's log line confirming the pretend runtime.

**Stop:**

1. Ask the window to close, and kill the process after 30 seconds. Wait until every game process is gone.
2. Release any mouse button or key still held down.
3. Remove the note, put each kept file back and check each one by hash. Clear the pending marker only when all of them match.

```powershell
# Waits for a new line containing $Words in a log the game holds open.
function Wait-LogLine([string]$Log, [string]$Words, [int]$Seconds = 60) {
    $from = if (Test-Path $Log) { (Get-Item $Log).Length } else { 0 }
    $until = (Get-Date).AddSeconds($Seconds)
    while ((Get-Date) -lt $until) {
        try { $s = [IO.File]::Open($Log, 'Open', 'Read', 'ReadWrite,Delete') } catch { Start-Sleep -m 200; continue }
        try {
            if ($s.Length -gt $from) {
                $s.Position = $from
                $bytes = New-Object byte[] ($s.Length - $from)
                $n = $s.Read($bytes, 0, $bytes.Length)
                $text = [Text.Encoding]::GetEncoding(28591).GetString($bytes, 0, $n)
                foreach ($line in ($text -split "`r?`n")) { if ($line.Contains($Words)) { return $line } }
                $from += [Math]::Max(0, $text.LastIndexOf("`n") + 1) # only whole lines are done
            }
        } finally { $s.Close() }
        Start-Sleep -Milliseconds 200
    }
    return $null
}
```

> **In BunkerVR:** each safeguard came from a run that went wrong. A run once saved the mod's defaults over the player's settings, and the stop step did not notice; since then the copies are dated, the start step refuses a pretend settings file, and the stop step says plainly when a file was not put back. A run stopped while the mod held the right mouse button (to aim a revolver) left the button held for the whole PC; the stop step now releases held input, and the mod starts a small watcher process that releases everything if the game ends or stops drawing for three seconds. A game started as a child of the tool once ran inside the tool's process group: when the tool's host application updated itself, Windows closed the group, and with it the game client and a game in progress.

**Images of the monitor need desktop duplication.** To capture what the PC's screen shows (the monitor view, a message box, the pause menu), use Windows' desktop duplication API, for example through ffmpeg's `ddagrab` input. Windows often presents a borderless game window straight to the screen, and `CopyFromScreen` or `PrintWindow` then return old images.

**A fixed test body.** Every run uses the same calibration (eye height, seated or standing, holster places), written in at the start and taken out at the stop. Tests written against one body fail against another: when the player recalibrated standing, three replays failed, because the pretend head rests at a seated height.

## Replays: PASS or FAIL for each mechanic

A replay is a short script that does what a player does with one mechanic and checks what the mod and the game report back. Run them all in one game session and get a report: PASS or FAIL for each replay, each failed check with its reason, and an image of each replay's key moment. Each replay has a name and a line saying what it shows, **Want** patterns (game log lines it must produce, each with what it means), **Never** patterns, and a **Do** block that moves the head and hands, presses buttons, waits on the mod's live log and makes checks as it goes. The helpers in this example (`HandTo`, `Squeeze`, `WaitSeen` and the rest) belong to the harness:

```powershell
[pscustomobject]@{
    Name = 'hip'; What = 'the revolver drawn from the hip holster and put back'
    Want = @( (W 'took the revolver from the hip' 'the draw happened') )
    Never = @( (W 'ERROR: Exception' 'a script failed') )
    Do = {
        $from = ModLineCount
        HandTo right $holsterAt; Squeeze right 1
        Check ($null -ne (WaitSeen $from 'holds: revolver' 3)) 'the right hand holds the revolver'
        HandTo right $rest.right; Squeeze right 0
        Check (-not (WaitSeen $from 'dropped: revolver' 2)) 'the revolver was not dropped'
        HandTo right $holsterAt; Squeeze right 1; Squeeze right 0
        Check ($null -ne (WaitSeen $from 'holstered: revolver' 3)) 'it went back into the holster'
        PictureOf 'replay_hip'
    } }
```

The suite around the replays:

- **Each replay writes its name into the game's log** as it starts, so its lines can be told apart after the game has closed.
- **Some patterns apply to every replay:** the NaN integer, and any script exception not on a list of the game's own known errors (each entry read and confirmed to be the game's, not the mod's).
- **Fingerprint the player's saves before and after.** A test must never change them; BunkerVR also turns saving off after a test jump.
- **Run variants:** as SteamVR, as SteamVR with Index controllers, with exactly a tester's build, and with each game executable (BunkerVR runs the suite against both the Steam exe and the no-Steam exe that other stores ship).
- **Look-only replays** save images for a person to judge (arm poses, a grip from every side) and run only when named.

> **In BunkerVR:** 62 replays run in one game in about 27 minutes: arriving at a level, walking, ducking, crouching, the menu, every holster and body slot, grabbing and throwing, a door bolt, a valve wheel, the bandage, the medkit, the gas mask, a grenade's pin, the ladder, knockdowns, creature kills from behind and in front, an absorbed tracking jump, and a check that no other replay saw a false tracking jump. The first suite found creature kills turning the camera's numbers to NaN.

Rules that keep a suite honest:

- **Replays share one game.** End every replay in a clean state: empty hands, menu closed, standing. One replay that left an item in the hand spoiled the next five.
- **Wait for lines counted from a marker,** never for a fixed time or for any matching line: an earlier replay's line once matched and passed a replay that had not run.
- **Widen thin margins.** A check that passes by millimeters fails on a slow run, and teaches you to ignore failures.
- **Read the failures together before hunting a bug.** Many input replays failing at once usually means that the game lost the foreground window or another program was running. A suite once passed only 52 of 58 because another game was started during it.

Two records help tell a busy PC from a broken mod. Steam's `logs\content_log.txt` records every game it starts ("App
Running"), so it shows whether another game ran during a suite. And Windows' idle time (`GetLastInputInfo`) sees only
the PC's own keyboard and mouse, not a player in a headset: before starting a run on a PC that looks idle, check that
the game is not already running.

## The player's motion, recorded and played back

Scripted moves are clean: straight lines, a still head, one hand at a time. Players are not. Record what the headset tells the mod.

```cpp
// One frame of the motion recorder: 224 bytes, no padding, read by offset.
struct MotionFrame
{
    double timeMs;            // the mod's clock
    long long displayTime;    // the runtime's predicted display time, ns
    MotionPose head;          // position (m, room) + orientation (x, y, z, w): 7 floats
    MotionPose grip[2];       // the palms: 0 left, 1 right
    MotionPose aim[2];        // where each controller points
    float gripValue[2];
    float triggerValue[2];
    float moveStick[2];
    float turnStick[2];
    float straightAhead[4];   // the last recenter: x, y, z, yaw
    unsigned buttons;         // A, B, X, Y, menu, stick clicks, touches
    unsigned flags;           // tracked bits per hand, paused, menu open, cutscene
    short rightItemKind, leftItemKind;   // what each hand holds
    unsigned frameNumber;
    float spare;
};
static_assert(sizeof(MotionFrame) == 224, "the file format");
```

- **Keep a ring buffer of the last two minutes.** At 90 frames a second that is 10,800 frames, about 2.4 MB.
- **Save it on a mark or a failed check**, with an image of each eye and of the interface, on a thread other than the game's. A mark is a two-stick chord the tester can press without looking; both logs get the same mark number.
- **Read it back** with a small tool that says what the hands did: speeds, lost tracking, gaps between frames, when the menu was open.
- **Play it back through the pretend headset** in real time, standing with the recording's body calibration: head, palms, grip buttons, triggers and sticks, but not the buttons that open menus.

Use playback first on any report that comes with a mark. It tells you whether the report reproduces before you guess at a cause, and the same two minutes can be played against each attempted fix. Expect the view to trail the recorded head by several centimeters on fast movements (3 to 14 cm in BunkerVR's playback): that is the playback's own lag, not a bug.

> **In BunkerVR:** three reports from the Rift (the view rising on ducks, bent legs, a hump at the shoulder) could not be told apart with scripted moves. Playing the marks back showed which ones reproduced; the shoulder's matched the mark's own image almost exactly. Another report would not reproduce until the mark's left-eye image showed two open hands pushing a barrel, where every test had used one. Look at the mark's image before you write the test.

## Benches and A/B comparisons

A frame-time question gets a measured answer:

- **Same place, same minute.** Jump to a fixed spot, keep creatures away, stand still facing ahead, let the level settle, then time a fixed stretch.
- **A/B by switch.** Put the change behind a run-only switch and time it on and off in turn, over several rounds.
- **Warm up first.** The first visit to a level after a while is far more uneven than later visits; it once gave a false result for a shadow setting.
- **Use an idle PC.** Background work added about 0.6 ms a frame. Treat differences under 2 to 4% as noise; BunkerVR's 10-second timing reports varied by about 0.3 ms with nothing changed.
- **Compare images too.** When a speed change must not change the image, compare both eyes' images with the switch on and off. BunkerVR uses ffmpeg's PSNR and treats about 30 dB and up as the same image apart from small differences; a missing object drops it well below that.
- **Time each release against the last.** Build the last release from its commit, time both builds at the same places, then time today's build again to see the drift between runs. Put the developer build back afterwards, checked by hash.

> **In BunkerVR:** before 2.10 was released, its player build was timed against 2.09's at two spots: 8.87 and 8.82 ms a frame against 8.84 and 8.79 at one, and 10.03 against 9.90 ms on average at the other, about the spread between two rounds. An earlier slowdown that looked like the mod's fault turned out to be the PC's, once an old build was timed again on the same day.

## Level tours

Every scripted jump, teleport and start spot is a place where a VR player can end up inside a wall, because a VR player rarely stands at the middle of the play area. Tour them all: jump to every start spot of every level with the head away from the room's middle (and once at the middle). Then read where the feet are relative to the spot, whether the view is over the body, and how dark the view is (if your mod darkens the view inside geometry), and save an image. List a level's own events at a spot (a scripted fall, a cutscene) separately from placement faults. If the game waits for a button press on its continue screen after a death, press it, or every later jump is refused: one unattended tour lost two hours that way.

> **In BunkerVR:** the tour covers 45 start spots in ten levels, with the head 64 cm off center. The first tour found that a jump within a level read the head at its old place for one frame: the view flashed dim after 32 of the 45 jumps, and the body landed up to 98 cm off the spot. After the fix, all 45 arrivals were within 11 cm, with no darkening. A quicker tour visits every spot and checks that the jump arrives, the stick walks and turns, the hands are by the body, the image is not black, and no script errors appear.

Tour every interactable object too. Have the pretend hand reach for and squeeze every pick-up, handle and button in every level, and log what it could not take and why.

> **In BunkerVR:** the first such tour found 51 interactions with no solid body at all, only an invisible trigger area: stand-ins for handles, the wall maps and the detonator's push. The hands' touch test found only solid bodies, so without a fix the game could not have been finished in VR. Everything else the tour could not take was inside a closed drawer or refused by a full inventory, which is what the flat game does too.

## The in-headset test list

When a person does test, make their time count. Put the checks inside the headset, so the tester never takes it off to read a list or write an answer. A text file holds the checks, one per line:

```text
# id | where to go | what to do and what to look for | reasons for a fail (up to 5)
hip.1 | map=trenches.hpm start=Start_Gate give=Revolver | Draw the revolver from the hip, then put it back without looking. | Hand passed through it; Wrong place; Fell out
ladder.2 | map=maintenance.hpm start=Start_Begin | Climb the ladder up and down. Does the view ever move by itself? | View moved; Hands slipped; Could not get on
```

- **Each check has a jump:** one button takes the tester to the level and start spot, with items given and things placed.
- **Three answers:** Pass, Fail, or Skip when the check could not be tried. A Fail asks why, with up to five reason buttons written for that check, plus "I'll say it after". Nothing can be typed in a headset, so write good reasons.
- **A Fail saves evidence:** a mark, the last two minutes of motion and both eye images (about 27 MB per fail).
- **Answers are kept** with their time in a results file, keyed by id. A changed check gets a new id, so an old answer never counts for it.
- **Check the list file with a tool:** each check's words fit the page, and every level, start spot, item and button it names exists. Make the tool fail if the list holds more checks than the headset page can show: once the list grew past that cap, and the oldest checks silently vanished from the headset.
- **Do not take a Pass on trust.** Compare the answers with the logs. In the first session some checks passed that could not have been done, because a jump bug had blocked them.
- **Keep the list short.** Take checks off once they pass. When unanswered checks pile up, stop adding work and reset to a short list of the riskiest ones.

## Testers last

Testers find what nobody on the project can: other headsets, other PCs, other ways of playing. They are also the slowest layer, so they should see only builds that passed everything above. Give them builds that cannot be passed on and a one-click way to collect their logs, and read their game settings before anything else, because a tester on different game settings can look like a mod bug. Chapter [11](11-shipping-a-mod.md) covers tester builds, and chapter [12](12-players-and-community.md) covers players' reports.

## Practical rules for pretend runs

- **Ask before starting the game on someone else's PC.** A run takes over the screen, and the store client shows the account as playing.
- **Leave the PC alone during a run.** In BunkerVR's pretend runs the mod sends the game no input while the game's window is not in front, so any use of the PC makes input replays fail; one run with the PC in use failed seven of them. Your own tools count: do not start another program that opens a window while a run is going.
- **Save the headset logs before any run.** The mod keeps only a few older logs, and a run in a test map rewrites that map's game log. Recordings survive, but logs do not, and a headset session's logs are the only record of what the tester did.
- **Never edit scripts during a run.** The game can read scripts again when a level loads, so part of the run tests the old code and part the new, and the report describes neither.
- **Test jumps leave no trace and start clean.** Turn off achievements and saving after any debug jump: an achievement a test unlocks is real on the player's account. Reset effects and health on arrival. In BunkerVR a jump out of a dream sequence left its smoke on in every later level, and a hurt player met a hint card that paused the game and held up the next jump for four minutes. Scripted runs must also press through the game's own pausing pop-ups, or a level change never comes.
- **Gate every run on the static checks.** A script that does not build makes every replay fail.
- **If a run is stopped partway, put everything back at once** and start no more runs that session: a stopped run usually means someone needed the PC.
- **After every run, read the stop step's whole output** and diff the player's settings file. Do not pipe the stop step into a "first N lines" filter: in PowerShell that ends the pipeline early and can stop the put-back partway.
- **Run the whole suite before every merge, on every build the change affects:** developer and player builds, and each game executable.

### What a pretend headset cannot show

- **Comfort.** Whether a motion makes someone sick can only be learned in a headset.
- **The compositor.** Reprojection (ASW on Meta's runtime, Motion Smoothing on SteamVR) and the runtime's share of the graphics card. In BunkerVR a dynamic-resolution feature passed every pretend check, then on the Rift swung between 81% and 100% several times a second, and the image lost its depth.
- **Real tracking.** A pretend head is perfectly still. A standing-still test of the legs passed in every pretend run and never on the Rift; tests of standing still now give the pretend head a few millimeters of sway and tremor.
- **Real head geometry.** A pretend head turns about the eyes; a real head pitches about the neck. Do not judge body height or leg fit from a pitched pretend head.
- **Small things up close.** A 3 cm ring on a grenade's pin cannot be judged from images. Check such placements by numbers read back from the bones, and leave the look to a person.

## Pitfalls

- **A checker that skips files.** People believe its zero. Prove its coverage with a planted fault in each kind of file.
- **Changing the PC's active OpenXR runtime for tests.** That changes every VR program. Set `XR_RUNTIME_JSON` inside the one process.
- **A bare file name in the runtime manifest.** It is searched for on the system path, not beside the manifest. Write `./name.dll`.
- **Expecting a shell variable to reach a store-launched game.** It does not. Set it inside the mod, when a note file asks.
- **A negotiation function that accepts any offer.** Check the loader's structure versions and version ranges, and refuse what the runtime cannot do.
- **A pretend runtime that accepts anything.** Validate poses, handles and layers as a strict runtime does.
- **Touching the game's OpenGL state.** Save and restore every binding, and unbind any pixel-pack buffer before reading back.
- **Fixed sleeps in tests.** Wait for a new log line counted from a marker.
- **Live checks on the game's own log.** It may be locked and buffered. Check the mod's log during the run, and the game's log after it.
- **A test body that follows the player's calibration.** Write a fixed test calibration in, and put the player's back afterwards.
- **Input left held after a killed game.** Release held keys and buttons in the stop step, and run a watcher that does it if the game dies.
- **Launching the game from your tool's process tree.** Launch it through the shell.
- **A test written from a report without the mark's image.** The player may be doing it differently.

## Checklist

- [ ] A script checker builds every script with the game's script engine and API; its coverage is proved with planted faults.
- [ ] A tripwire exists for every cross-file mistake that has happened once.
- [ ] Line endings are counted byte by byte against the last commit; git stores files byte for byte.
- [ ] Changed C++ is compile-checked with the build's flags before the full build.
- [ ] Unit tests run on the real scripts with engine-exact maths; the runner tests itself first.
- [ ] Logic files have no OpenXR or OpenGL and are tested outside the game.
- [ ] A pretend runtime is chosen per process with `XR_RUNTIME_JSON`, set inside the mod when a note file asks.
- [ ] The runtime checks the loader's offer, paces frames, validates layers, saves either eye's image on command and simulates failures.
- [ ] The harness keeps, puts back and hash-checks every file a run changes, releases held input and launches the game through the shell.
- [ ] Every mechanic has a PASS/FAIL replay; the whole suite runs before every merge on every affected build.
- [ ] Marks and failed checks save two minutes of motion and both eye images, and recordings can be played back.
- [ ] Each release is timed against the last one on an idle PC.
- [ ] Every start spot and scripted jump has been toured with the head off center, and every interactable object has been tried by the pretend hand.
- [ ] Checks are answered inside the headset, with reasons as buttons; the list file is checked by a tool.
- [ ] Headset logs are copied aside before any pretend run.
- [ ] Comfort, compositor behavior and small details are checked by a person in the headset.

## Further reading

- [OpenXR specification](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html): every function a runtime answers, the session state machine, and the threading rules of `XR_KHR_opengl_enable`.
- [OpenXR loader design](https://registry.khronos.org/OpenXR/specs/1.1/loader.html): runtime manifests, `XR_RUNTIME_JSON`, the active-runtime registry key; and the reference page for [xrNegotiateLoaderRuntimeInterface](https://registry.khronos.org/OpenXR/specs/1.1/man/html/xrNegotiateLoaderRuntimeInterface.html).
- [OpenXR-SDK-Source](https://github.com/KhronosGroup/OpenXR-SDK-Source): the loader's source, and `hello_xr`, a small app to try a new runtime with before trying a game.
- [OpenXR conformance tests](https://github.com/KhronosGroup/OpenXR-CTS): how real runtimes are tested.
- [OpenXR runtime extension support](https://github.khronos.org/OpenXR-Inventory/runtime_extension_support.html): which runtime offers which extension, as reported by vendors.
- [Meta XR Simulator](https://developers.meta.com/horizon/documentation/native/xrsim-intro/), its [Session Capture](https://developers.meta.com/horizon/documentation/native/xrsim-session-capture) and [automated testing](https://developers.meta.com/horizon/documentation/native/xrsim-native-automated-testing/).
- [Meta forum: Meta XR Simulator does not support OpenGL](https://communityforums.atmeta.com/openxr-development-129/meta-xr-simulator-does-not-support-opengl-while-sdk-does-172178).
- [Monado](https://monado.freedesktop.org/) and its [remote driver how-to](https://monado.pages.freedesktop.org/monado/howto-remote-driver.html).
- [AngelScript](https://www.angelcode.com/angelscript/), the script engine HPL3 games use, and its [script builder add-on](https://www.angelcode.com/angelscript/sdk/docs/manual/doc_addon_build.html), for a checker and a test runner.
- [Dear ImGui](https://github.com/ocornut/imgui) and its [test engine](https://github.com/ocornut/imgui_test_engine), for driving tool windows from a script.
- Chapter [09](09-performance.md) on measuring frame time, chapter [11](11-shipping-a-mod.md) on builds and testers, and chapter [14](14-lessons-and-checklists.md) for all the checklists in one place.
