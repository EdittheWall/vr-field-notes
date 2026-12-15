# 02. Getting into the game

Before a VR mod can draw anything in a headset, its code has to run inside the game's process, find the engine
functions it needs, and take them over without breaking anything. This chapter covers that foundation: proxy DLLs,
logging, byte patterns that refuse to guess, hooks with MinHook and through the import table, the once-per-frame
hook, a watcher process that cleans up after a crash, crash diagnosis, and the split between developer and player
builds. None of it is VR-specific, but all of it decides whether you can debug the rest of the mod.

## The shape of the entry

Here is how BunkerVR's DLL sits inside the game, simplified. Most VR mods end up with a similar structure:

```text
 Game.exe
  |-- a library the game uses asks Windows for version.dll
  |       '--> the mod's version.dll (in the game's folder)
  |              |-- proxy: every real version.dll call forwarded to System32
  |              |-- DllMain: log opened, settings read, one import entry swapped, a set-up thread started
  |              '-- set-up thread: byte patterns found, functions hooked with MinHook
  |-- engine: camera, draw the world, draw the interface   <-- detours: head pose, stereo, panels
  |-- the frame's end (the swap to the monitor)            <-- import hook: send the eyes to the headset
  '-- the mod's watcher (a separate small exe): lets go of any key the mod holds if the game dies
```

The rest of this chapter builds each piece in that order.

## Proxy DLLs

### How they work

When a program asks for a DLL by name only, Windows searches a list of folders, and the folder the program was
loaded from comes before the system folder. A DLL with the same name placed next to the game's exe is loaded instead
of the system one. Two conditions apply:

- The name must not be on the **known DLLs** list (`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session
  Manager\KnownDLLs`). Names there, such as `kernel32.dll`, `user32.dll` and `gdi32.dll`, always come from the system
  folder.
- Your DLL must behave like the real one. The game, or a library it uses, calls functions in it, so your DLL must
  export every function the real one exports and pass each call on.

That second part is what makes it a "proxy". Chapter [01](01-choosing-a-game.md) shows how to find a usable name with
Process Monitor or `dumpbin /imports`, and the cases where Windows never looks in the game's folder at all.

### Forwarding the real exports

There are two common ways to pass the calls on:

1. **Stub functions** with the real export names. Each one loads the real DLL from the system folder (by full path)
   the first time it is called, then calls the real function. BunkerVR does this.
2. **Export forwarders** in a module-definition (`.def`) file: `GetFileVersionInfoA = other_module.GetFileVersionInfoA`.
   The linker writes a forwarder entry, and Windows resolves it when the DLL loads. The catch: `other_module` can't
   be your own DLL's name, because that would point the call back at your DLL. The usual answer is a renamed copy of
   the system DLL next to the game, which your installer then has to create on each player's PC (never ship
   Microsoft's files yourself). Some proxy generators instead forward to an absolute path such as
   `\\.\GLOBALROOT\SystemRoot\System32\version.dll`; Microsoft doesn't document this form, so test it on every
   Windows version you support.

Stubs need no extra file. Here is BunkerVR's approach, shortened:

```cpp
// version.dll that forwards every real call to the system copy.
static const char* const kNames[] = { "GetFileVersionInfoA", "GetFileVersionInfoSizeA" /* ... all 17 */ };
static FARPROC g_real[_countof(kNames)];
static INIT_ONCE g_once = INIT_ONCE_STATIC_INIT;

// Loads the real DLL by full path on the first forwarded call. Never from DllMain.
static BOOL CALLBACK LoadReal(PINIT_ONCE, PVOID, PVOID*)
{
    wchar_t path[MAX_PATH];
    UINT n = GetSystemDirectoryW(path, MAX_PATH);
    if (n == 0 || n > MAX_PATH - 16) return TRUE;
    lstrcatW(path, L"\\version.dll");
    if (HMODULE real = LoadLibraryW(path))
        for (int i = 0; i < _countof(kNames); ++i) g_real[i] = GetProcAddress(real, kNames[i]);
    return TRUE;
}

// On x64 the first four arguments travel in registers and the rest on the stack, so one stub
// with 8 pointer-sized arguments forwards any function that takes at most 8 integer or pointer
// arguments. Check the real signatures before you reuse this: floating-point arguments (passed
// in XMM registers) and structures returned by value break it. version.dll has neither.
typedef void* (*Pass8)(void*, void*, void*, void*, void*, void*, void*, void*);
#define PROXY(i, name)                                                                   \
    extern "C" void* Proxy_##name(void* a, void* b, void* c, void* d,                    \
                                  void* e, void* f, void* g, void* h)                    \
    {                                                                                    \
        InitOnceExecuteOnce(&g_once, LoadReal, nullptr, nullptr);                        \
        Pass8 real = (Pass8)g_real[i];                                                   \
        return real ? real(a, b, c, d, e, f, g, h) : nullptr;                            \
    }
PROXY(0, GetFileVersionInfoA)
PROXY(1, GetFileVersionInfoSizeA)
```

And the `.def` file gives the stubs their real exported names:

```text
LIBRARY version
EXPORTS
    GetFileVersionInfoA     = Proxy_GetFileVersionInfoA
    GetFileVersionInfoSizeA = Proxy_GetFileVersionInfoSizeA
```

List every export of the real DLL, not only the ones you saw the game call. Run `dumpbin /exports` on the system
copy and compare with yours.

### Which name suits which game

| Name | Fits | Watch out for |
|---|---|---|
| `version.dll` | Any game where something asks for it; 17 exports, all simple | Few problems; check which module asks for it and when |
| `winmm.dll` | Games using the multimedia timer or old audio APIs | Many exports to forward |
| `dinput8.dll` | Games using DirectInput 8 | A popular mod-loader name ([Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) uses it among others) |
| `dxgi.dll`, `d3d11.dll`, `d3d9.dll` | Direct3D games | Graphics injectors such as ReShade use the same names; two DLLs can't share one name |

Whichever name you choose, it decides **when** your code first runs. A DLL that the exe imports, directly or through
another DLL it imports, loads before the game's `main` starts. One that the game or a library loads later with
`LoadLibrary` loads at that later moment. Log the moment your `DllMain` runs and what the game has done by then.

> **In BunkerVR:** the game's exe imports `SDL2.dll`, and SDL2 imports `version.dll`. So the mod's `version.dll` loads
> while Windows is loading the exe's own imports, before any of the game's code runs. That early start is what lets the
> mod add its script functions before the game sets up its scripts (chapter [05](05-talking-to-the-game.md)).

### DllMain: do almost nothing

Windows calls `DllMain` while it holds the **loader lock**, a lock around all DLL loading in the process. Microsoft's
page on DLL best practices lists what is unsafe there: loading other DLLs, waiting on other threads, creating
processes, calling the registry functions, calling into `user32.dll` or `gdi32.dll`, and more. A deadlock in
`DllMain` freezes the game before its window appears, with nothing in any log.

Keep `DllMain` to:

- opening your log file and writing the first line (the page lists file reads and writes as safe);
- reading your settings from a file, not the registry;
- swapping an entry in the exe's import table if you need to be early (no code is changed, no thread is stopped);
- starting one thread for the rest of the set-up, without waiting for it. Microsoft calls creating a thread here
  risky but workable as long as you don't synchronize with it. The new thread doesn't start running its code until
  Windows releases the loader lock, so waiting for it inside `DllMain` would deadlock.

```cpp
BOOL WINAPI DllMain(HINSTANCE, DWORD reason, LPVOID)
{
    if (reason == DLL_PROCESS_ATTACH)
    {
        LogInit();                    // the log file, opened fresh for this run
        Log("MyVR loaded (version %d, %s build).", kVersion, kPlayerBuild ? "player" : "developer");
        LoadSettings();               // a text file next to the game
        InstallEarlyImportHook();     // one import-table entry swapped (see below)
        HANDLE t = CreateThread(nullptr, 0, SetupThread, nullptr, 0, nullptr);
        if (t) CloseHandle(t);        // never wait for it here
    }
    else if (reason == DLL_PROCESS_DETACH)
    {
        LetGoOfEverything();          // a normal exit: release any key or button the mod holds
    }
    return TRUE;
}
```

The set-up thread finds and hooks the engine functions. Anything that has to run on the game's own thread (OpenGL
or Direct3D calls, the script engine) waits until a hook on that thread calls it.

The `DLL_PROCESS_DETACH` branch bends the rules. Microsoft's page says the ideal detach handler at process exit is
empty, and releasing keys means calling `SendInput` in `user32.dll`. BunkerVR does it anyway, because a key left held
after the game closes is worse, and treats it as a best effort: the watcher process later in this chapter is the
safety net for every exit where this code never runs or fails.

## Start with a log file

Write the log before any feature. Every later problem starts with the question "what did the log say?", and a mod
without a good log turns every bug report into guesswork.

What a VR mod's log needs:

- **One file next to the game's exe, started fresh each run,** with the last few runs kept as numbered copies.
  Players overwrite logs by starting the game again to "check", and a single log file loses the run that mattered.
- **A timestamp with milliseconds on every line,** to line up with the game's own log and with what the player did.
- **The first lines:** the mod's version, which build (player or developer), the exe's full path, the process id,
  the settings read.
- **Every hook, found or not.** When something isn't found, the line says what the player loses: "Head tracking will
  not affect the game." That one sentence saves hours on every bug report.
- **The first frame:** the graphics API's version, the graphics card, the window size.
- **Periodic speed reports,** often at first and rarely later, so a long session doesn't fill the disk.
- **The first time of each rare event,** not every time. A message that would repeat every frame is logged once, or
  a limited number of times.
- **Thread safety.** The log is written from the game's thread, your set-up thread and any tool threads. Use a lock,
  and write each line with one `WriteFile` call and no buffer of your own, so a crash doesn't lose the last lines.

`LogInit` runs inside `DllMain`, so this version uses only kernel32 calls, the C runtime's string formatting and fixed
buffers on the stack: no heap allocation, and nothing from `user32.dll` (where `wsprintfW` lives):

```cpp
#include <strsafe.h>
static HANDLE g_file = INVALID_HANDLE_VALUE;
static CRITICAL_SECTION g_lock;

void LogInit()   // keeps the last runs as MyVR_before1.log ... MyVR_before3.log
{
    wchar_t dir[MAX_PATH], from[MAX_PATH], to[MAX_PATH];
    DWORD n = GetModuleFileNameW(nullptr, dir, MAX_PATH);   // the game's exe...
    while (n > 0 && dir[n - 1] != L'\\') --n;
    dir[n] = L'\0';                                         // ...and its folder
    for (int keep = 3; keep >= 1; --keep)
    {
        if (keep == 1) StringCchPrintfW(from, MAX_PATH, L"%sMyVR.log", dir);
        else StringCchPrintfW(from, MAX_PATH, L"%sMyVR_before%d.log", dir, keep - 1);
        StringCchPrintfW(to, MAX_PATH, L"%sMyVR_before%d.log", dir, keep);
        MoveFileExW(from, to, MOVEFILE_REPLACE_EXISTING);   // fails harmlessly when there is nothing yet
    }
    StringCchPrintfW(to, MAX_PATH, L"%sMyVR.log", dir);
    g_file = CreateFileW(to, GENERIC_WRITE, FILE_SHARE_READ, nullptr, CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr);
    InitializeCriticalSection(&g_lock);
}

void Log(const char* format, ...)
{
    if (g_file == INVALID_HANDLE_VALUE) return;
    char message[1024], line[1100];
    va_list args; va_start(args, format); vsnprintf(message, sizeof(message), format, args); va_end(args);
    SYSTEMTIME t; GetLocalTime(&t);
    int n = snprintf(line, sizeof(line), "[%02d:%02d:%02d.%03d] %s\r\n",
                     t.wHour, t.wMinute, t.wSecond, t.wMilliseconds, message);
    if (n < 0) return;
    if (n > (int)sizeof(line) - 1) n = (int)sizeof(line) - 1;   // a cut line rather than none
    EnterCriticalSection(&g_lock);
    DWORD written; WriteFile(g_file, line, (DWORD)n, &written, nullptr);
    LeaveCriticalSection(&g_lock);
}
```

### Two logs, and marks

If the game has scripts, it has its own log, where script errors and your script lines go. Know where it is (it may
be in the player's Documents folder, and it may move for custom maps or test levels), and prefix your script lines so
they are easy to find. Read both logs side by side.

A **mark** helps more than any other log feature: a button combination the player presses when something goes wrong,
which writes `MARK n` into both logs at that moment (BunkerVR also saves the eye images). Instead of "the gun did
something weird around the middle of the level", a report says "mark 3", and you go straight to the lines around it.
Chapter 12 covers [getting bug reports you can use](12-players-and-community.md#getting-bug-reports-you-can-use).

> **In BunkerVR:** `BunkerVR.log` sits in the game's folder. Developer builds keep the last 3 runs; player builds keep
> 20, because a run writes about 3 MB an hour and players often report a problem days later. The frame reports come
> every 10 seconds for the first minute of the game and of each level, then once a minute. The scripts' lines go to
> the game's own log and start with `BunkerVR`. The mark is the left thumbstick held in while the right one is
> clicked.

The lesson that cost the most here: **read the logs before guessing.** In BunkerVR's early weeks, two guesses about
bugs turned out wrong, and both had skipped the logs: one misread a screenshot, and the other undid a fix that had
been correct.

## Finding the places to hook

A VR mod needs a handful of places in the engine. The list is similar across games:

| Place | Why the mod needs it |
|---|---|
| The frame's end (swap or present) | The finished picture exists; the headset's frame loop runs from here |
| The camera's view and projection | The head's pose and each eye's own field of view go in here |
| The function that draws the world | Run it twice per frame, once per eye |
| The interface's drawing | Catch menus, hints and the HUD into a texture of their own |
| The game's clock | Run the game's logic at the headset's rate |
| The input path | Feed the game's actions from the controllers |
| The script engine's set-up | Add the mod's own script functions |
| The sound listener | Put the ears where the real head is |

How to find each one is a craft of its own, and the tools are the usual ones:

- **[RenderDoc](https://renderdoc.org/)** shows how a frame is built: which passes draw the world, which draw the
  interface, which render targets they use and in what order.
- **A debugger such as [x64dbg](https://x64dbg.com/)** lets you break on a known system or library call (the swap,
  a file open, an input read) and walk up the call stack into the engine.
- **[Cheat Engine](https://www.cheatengine.org/)** finds values in memory, such as the camera's position as you walk,
  and shows which code writes them.
- **Strings in the exe** are signposts: log messages, error texts, setting names and script function names often sit
  next to the code you are looking for.

For every place you find, write down in your notes what the function does, its arguments and return value, how you
found it, and its byte pattern. When the game updates, you will need to find each one again, and the notes turn that
from days into hours.

> **In BunkerVR:** the DLL hooks the frame's end, the game's clock, the camera and its projection, the fades to
> black, the picture's gamma correction, the sound listener, the engine's "draw a viewport" function, the sizes of the
> pictures the engine draws into, the interface's drawing, the creatures' line of sight, and the game's registration
> of its script functions.

## Byte patterns

### Why patterns, not addresses

A function's address changes with every build of the exe, and Windows may load the exe at a different base address
each run. The function's own instructions change much less: unless its source or the compiler changed, its first few
dozen bytes stay the same, apart from the addresses inside them. So instead of storing an address, the mod stores
what the start of the function looks like and searches the running exe's code for it.

### Writing a good pattern

A pattern is a string of hex bytes with `??` for "any byte". The rules:

- **Start at the function's first byte,** so the match is the address to hook.
- **Wildcard every byte that encodes an address or an offset to something else:** call targets, jumps to other
  functions, loads of global variables (RIP-relative on x64). These change whenever anything else in the exe moves.
- **Consider wildcards for stack slots that compilers shuffle,** such as where a saved register goes.
- **Make it long enough to match once.** Functions often share common openings. Thirty to sixty bytes is typical.
- **The first byte must matter,** which makes the search fast and avoids nonsense matches.
- **Search only the exe's executable sections,** not its data.

An illustration with common x64 instructions (not from any particular game):

```text
48 89 5C 24 ??          mov [rsp+??], rbx       a save slot: may move between builds
57                      push rdi
48 83 EC 40             sub rsp, 40h            keep: the frame size helps make it unique
48 8B 05 ?? ?? ?? ??    mov rax, [rip+????]     a global's address: always a wildcard
E8 ?? ?? ?? ??          call ????               a call target: always a wildcard
```

The search itself is a short loop over the code sections (BunkerVR's is in `src/pattern.cpp`, about 80 lines). It
counts **every** match, not only the first.

### Exactly once, or the feature turns itself off

The rule that keeps a pattern-based mod safe:

- **0 matches:** the game was updated, or this is a different build of the exe. The feature turns itself off.
- **More than 1 match:** the pattern isn't unique. Taking the first match could hook the wrong function and corrupt
  the game in ways that show up far away. The feature turns itself off.
- **Exactly 1:** hook it.

Either way, the log says what happened and what the player loses. A feature that is off and says so is a bug report
you can answer in minutes. A feature that hooked the wrong function is a crash nobody can explain.

Group the hooks of one feature and make them **all or nothing**: find every function first, and hook none unless
all were found. A feature with half its hooks in place is worse than one that is off.

```cpp
struct Hook { const char* name; const char* pattern; const char* otherBuild; void* detour; void** original; void* at; };

bool InstallFeature(const char* feature, const char* loss, Hook* hooks, int count)
{
    HMODULE game = GetModuleHandleW(nullptr);
    for (int i = 0; i < count; ++i)                          // find everything before hooking anything
    {
        int n = 0;
        hooks[i].at = FindPattern(game, hooks[i].pattern, &n);
        if (n == 0 && hooks[i].otherBuild)                   // the same function in another build of the exe
        {
            int m = 0;
            void* other = FindPattern(game, hooks[i].otherBuild, &m);
            if (m == 1) { hooks[i].at = other; n = 1; }
        }
        if (n != 1)
        {
            Log("%s ERROR: expected to find %s exactly once, found it %d times. %s", feature, hooks[i].name, n, loss);
            return false;
        }
    }
    MH_STATUS s = MH_Initialize();
    if (s == MH_ERROR_ALREADY_INITIALIZED) s = MH_OK;        // another feature initialized MinHook first
    int made = 0;                                            // hooks created so far
    while (s == MH_OK && made < count)
        if ((s = MH_CreateHook(hooks[made].at, hooks[made].detour, hooks[made].original)) == MH_OK) ++made;
    for (int i = 0; s == MH_OK && i < count; ++i) s = MH_QueueEnableHook(hooks[i].at);
    if (s == MH_OK) s = MH_ApplyQueued();                    // all of them switched on in one step
    if (s != MH_OK)
    {
        Log("%s ERROR: could not hook (%s). %s", feature, MH_StatusToString(s), loss);
        for (int i = 0; i < made; ++i) MH_RemoveHook(hooks[i].at);
        return false;
    }
    Log("%s: %d hooks installed.", feature, count);
    return true;
}
```

### Count your patterns before you build

Write a small tool that reads the exe from disk and counts a pattern's matches in its code sections, the same way the
mod searches in memory. Run every pattern against **every exe you support** (the Steam exe, a no-Steam exe, other
stores' builds) before each build. A pattern that matches once in one exe and twice in another is a bug waiting for
the first player with that exe.

Some features can't fail quietly, and you should know which. If the hook that adds your script functions is missing,
every script that calls them stops compiling. That failure is loud, which is better than a silent one, but plan for
it: test that build of the exe before release, not after.

> **In BunkerVR:** the DLL searches for 26 byte patterns. When the first player on the Epic version tried the mod,
> four of them found nothing, and the log named each one. One was the pattern for the script bridge (the hook that
> adds the mod's script functions), so the patched scripts that call those functions could not compile. The Epic and
> GOG exe turned out to be the no-Steam exe that Steam also installs. With that file on hand, 22 patterns matched
> once in both exes, and the other four got either a second pattern for the no-Steam build or more wildcards so that
> one pattern fits both. Each was counted in both exes before building.

## Hooking with MinHook

A **detour** overwrites the first instructions of a function with a jump to your code. The overwritten instructions
are copied to a small **trampoline** that ends with a jump back into the original function, so your detour can still
call the original. [MinHook](https://github.com/TsudaKageyu/minhook) (BSD 2-Clause) does this for x86 and x64 in a
few calls:

- `MH_Initialize()` once. Accept `MH_ERROR_ALREADY_INITIALIZED`: several parts of your mod may call it.
- `MH_CreateHook(target, detour, &original)` for each function. `original` is the trampoline to call.
- `MH_EnableHook(target)`, or `MH_QueueEnableHook` for each and then `MH_ApplyQueued()` to switch them all on
  together. MinHook suspends the process's other threads while it writes, so no thread runs half-written code.

The `InstallFeature` sample earlier in this chapter shows one easy-to-miss detail: `MH_Initialize` returns
`MH_ERROR_ALREADY_INITIALIZED` for every feature after the first. Treat that as success before going on, or every
feature but the first fails to install.

Rules for detours:

- **Match the signature exactly.** x64 Windows code nearly always uses one calling convention, so there is no
  `__stdcall` or `__thiscall` to get wrong, but the arguments must still be right: a member function's `this` comes
  first.
- **Call the original unless you mean to replace it.** Most VR hooks change an input or an output and call the
  original in between.
- **Keep detours short.** They run on the game's thread, often every frame. No file writes every frame, no waiting,
  and no locks shared with threads that might wait on the game.
- **Don't create detours inside `DllMain`.** Writing code and stopping threads under the loader lock is asking for a
  deadlock. Use the set-up thread, or a hook that runs on the game's own thread.

[Microsoft Detours](https://github.com/microsoft/Detours) (MIT) is a heavier alternative with the same idea.

## Import-table hooks

Every exe and DLL has an **import address table**: one slot per function it uses from another DLL, filled in by
Windows when the module loads. When the exe calls `SDL_GL_SwapWindow`, it jumps through its slot. Swap the address
in the slot, and that call lands in your code:

```cpp
// Redirects one function that `module` imports from `dllName`. Returns false if it isn't imported.
bool HookImport(HMODULE module, const char* dllName, const char* function, void* replacement, void** original)
{
    BYTE* base = (BYTE*)module;
    auto nt = (IMAGE_NT_HEADERS*)(base + ((IMAGE_DOS_HEADER*)base)->e_lfanew);
    auto& dir = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];
    if (dir.VirtualAddress == 0) return false;
    for (auto dll = (IMAGE_IMPORT_DESCRIPTOR*)(base + dir.VirtualAddress); dll->Name; ++dll)
    {
        if (lstrcmpiA((const char*)(base + dll->Name), dllName) != 0 || !dll->OriginalFirstThunk) continue;
        auto name = (IMAGE_THUNK_DATA*)(base + dll->OriginalFirstThunk);   // the names
        auto slot = (IMAGE_THUNK_DATA*)(base + dll->FirstThunk);           // the addresses
        for (; name->u1.AddressOfData; ++name, ++slot)
        {
            if (IMAGE_SNAP_BY_ORDINAL(name->u1.Ordinal)) continue;
            auto byName = (IMAGE_IMPORT_BY_NAME*)(base + name->u1.AddressOfData);
            if (lstrcmpA((const char*)byName->Name, function) != 0) continue;
            DWORD old;
            if (!VirtualProtect(&slot->u1.Function, sizeof(void*), PAGE_READWRITE, &old)) return false;
            *original = (void*)slot->u1.Function;
            slot->u1.Function = (ULONG_PTR)replacement;
            VirtualProtect(&slot->u1.Function, sizeof(void*), old, &old);
            return true;
        }
    }
    return false;
}
```

Import hooks have clear limits. They catch only calls from that module through that table. They miss calls from other
DLLs (each has its own table), calls through a pointer the game got from `GetProcAddress`, and delay-loaded imports
(DLLs the linker set to load on their first use), which have a table of their own. Within those limits they are the
gentlest hook there is: no code is rewritten and no thread is stopped, so they are safe in `DllMain`. By the time your
`DllMain` runs, Windows has already filled in the exe's table, so the address you save as the original is the real
one.

That makes them the tool for **being early**. If the mod has to act on the game's main thread before the game reaches
some point (setting up its scripts, say), swap the slot of a function the game's `main` calls first. The replacement
runs on the main thread at that moment, installs the detours it needs, then calls the real function.

> **In BunkerVR:** the import hooks are on `SDL_GL_SwapWindow` (the frame's end), `SDL_GetTicks` and
> `SDL_GetPerformanceCounter` (the game's clock), and `SteamAPI_Init`. The game's `main` calls `SteamAPI_Init`
> first, so its replacement installs the detour on the game's script registration before the scripts are set up
> (chapter [05](05-talking-to-the-game.md)). The no-Steam exe imports no Steam library, so there the same job goes on
> the first call to `SDL_Init`. The log proves the order: the line saying the registration function was hooked comes
> before the line saying the mod's script functions were added.

## Hooking the frame

The frame's end is the one moment each frame when the game's picture is finished and nothing new has started. A VR
mod runs the headset's frame loop from here. It hands the finished eye images to OpenXR (`xrEndFrame`), waits for the
headset's next frame (`xrWaitFrame`, then `xrBeginFrame`), and reads the head and hand poses predicted for the moment
that frame will be shown (`xrLocateViews`, `xrLocateSpace`), ready for the game's next update.

Where the frame ends depends on the graphics API:

| API | The frame's end | Usual way in |
|---|---|---|
| OpenGL | `SwapBuffers` (gdi32), `wglSwapBuffers` (opengl32), or a library's wrapper such as `SDL_GL_SwapWindow` | An import hook on whichever the exe calls |
| Direct3D 10 to 12 | `IDXGISwapChain::Present` or `Present1` | A detour on the method, its address read from the virtual table of a throwaway swap chain, or a `dxgi.dll` proxy |
| Vulkan | `vkQueuePresentKHR` | A Vulkan layer, or a detour |

```cpp
static void (*g_realSwap)(void* window);

static void HookedSwapWindow(void* window)   // the game's thread, once per frame
{
    OnFrame();                  // the first frame's log lines, the periodic speed report
    VrEndFrame();               // each eye into the headset's swapchain; panels; xrEndFrame
    TimedCall(g_realSwap, window);   // the monitor's picture; time it (see below)
    VrBeginFrame();             // xrWaitFrame, xrBeginFrame, predicted poses, controllers read
}

bool InstallFrameHook()
{
    return HookImport(GetModuleHandleW(nullptr), "SDL2.dll", "SDL_GL_SwapWindow",
                      (void*)HookedSwapWindow, (void**)&g_realSwap);
}
```

Time the game's own swap to the monitor and log it. With vertical sync on (in the game, or forced by the graphics
driver), that swap waits for the PC's monitor, and a 60 Hz monitor can hold the whole game to 60 frames a second
while the headset wants 90. No other measurement shows that time.

Chapter 03 covers what happens inside `VrEndFrame` ([the frame loop](03-the-picture-in-the-headset.md#the-frame-loop))
and why both eyes must be drawn within one game frame
([both eyes in one game frame](03-the-picture-in-the-headset.md#both-eyes-in-one-game-frame)).

## A watcher process

A VR mod presses the game's keys and mouse buttons for the player: walking, aiming, interacting (chapter
[04](04-input-and-movement.md)). It does that through Windows (`SendInput`), so a pressed key is pressed for the
**whole PC**. If the game crashes while the mod holds the right mouse button, the button stays held after the game is
gone, and the player's desktop behaves strangely until they find out why.

The mod can let go of everything at a normal exit (`DLL_PROCESS_DETACH`), but a crash, or the game being ended from
Task Manager, runs none of the mod's code. The answer is a second, tiny program:

- **Shared memory** named after the game's process id holds what the mod holds down (a bit per key, a bit per mouse
  button) and a heartbeat: the time of the mod's last frame. The mod updates it every time it presses or releases
  something, and beats once a frame.
- **The watcher** is a small exe with no window, started by the mod with the game's process id. Start it from the
  game's first frame, not from `DllMain` (creating a process under the loader lock is unsafe). If the game runs inside
  a job object (a group of processes that a launcher can end all at once), start the watcher outside it with
  `CREATE_BREAKAWAY_FROM_JOB`. That only works when the job allows it, so fall back to a plain start, which still
  covers crashes and the game being ended from Task Manager.
- **When the game ends,** the watcher sends a release for everything still held and logs the game's exit code.
- **When the game stops drawing** for a few seconds with something held (a hang, or a very long load), the watcher
  releases it and sets a flag. The mod sees the flag when it runs again, forgets what it held, and presses again
  whatever the player still wants.
- **Mark your own input.** Put a fixed value in the `dwExtraInfo` field of every input the mod and the watcher send.
  If the mod also watches the PC's keyboard and mouse with low-level hooks (BunkerVR does, to keep the PC's own
  input out of the game while the headset is in use), the hook sees that value and can tell the mod's input from the
  player's. The `LLKHF_INJECTED` flag only says that some program sent the input, not which one.

```cpp
struct WatchShared                 // named shared memory: Local\MyVR_Held_<game's process id>
{
    LONG version;
    volatile LONG mouseHeld;       // a bit per mouse button
    volatile LONG keyHeld[16];     // a bit per scan code; extended keys from 256
    volatile LONG64 beatMs;        // GetTickCount64 at the mod's last frame
    volatile LONG letGo;           // set by the watcher after a stall: the mod presses again
};

// The watcher's loop.
for (;;)
{
    DWORD w = WaitForSingleObject(game, 200);
    if (w == WAIT_OBJECT_0)                                  // the game ended, however it ended
    {
        DWORD code = 0;
        GetExitCodeProcess(game, &code);
        int released = LetGoOfAll(shared);                   // SendInput key-ups and button-ups
        Say("the game ended (exit code 0x%08lX); released %d.", code, released);
        break;
    }
    unsigned long long now = GetTickCount64();
    if (shared->beatMs > 0 && now - shared->beatMs > kStallMs && AnythingHeld(shared))
    {
        LetGoOfAll(shared);
        InterlockedExchange(&shared->letGo, 1);
    }
}
```

> **In BunkerVR:** the watcher is `BunkerVR_watch.exe` (source in `src/watch.cpp` and `src/watch_shared.h`). It
> treats the game as hung after 3 seconds without a frame, and writes `BunkerVR_watch.log` next to the game: one line
> when it starts watching, one when it lets go of anything, and one with the exit code when the game ends. That last
> line is the first thing to read in a crash report.

A second kind of watcher helps in test runs: one that shows what a hang is waiting on. This one is a thread inside
the mod's DLL. When the game's drawing thread has finished no frame for a while, the watcher thread suspends it for a
moment, copies the top of its stack, resumes it, and only then logs the return addresses it found there, each named
by its module (`ntdll.dll+...`, `yourmod.dll+...`). Do nothing while the drawing thread is suspended that could wait
for it: no logging, no memory allocation. Scanning the stack for return addresses, rather than unwinding it properly,
can also turn up stale values, so trust the addresses that repeat. If the stop passes about 10 seconds, look at every other thread's stack once too, because a hang
is usually a wait for a lock that some other thread holds. BunkerVR's test runs once caught a three-minute hang during
a level load, with the drawing thread inside the game's sound library, waiting on a lock. At the time only the drawing
thread was sampled, so which thread held that lock stayed unknown; looking at every thread is what answers that.

Test the stall path without waiting for a real hang: while the mod holds a key, suspend the game's process from a
script (`NtSuspendProcess` in `ntdll.dll`), wait past the watcher's limit, check that the key was released, then resume
the game (`NtResumeProcess`) and check that the mod presses again whatever the player still holds.

## When the game crashes

A crash leaves evidence in three places. Know all three before the first player report arrives.

1. **The exit code.** The watcher's log has it. `0` is a normal end. `0xC0000005` is an access violation (a bad
   pointer). `0xC0000409` looks like "stack buffer overrun" but usually means a **fail-fast**: the program ended
   itself on purpose, for example through `abort()` or the C runtime's checks (Raymond Chen's article under
   [Further reading](#further-reading) explains why).
2. **Windows' event log.** The Application log's "Application Error" event (ID 1000) names the faulting module and
   the offset inside it. A crash in your DLL, the game's exe, the graphics driver or the OpenXR runtime points you in
   very different directions.
3. **A crash dump.** Windows Error Reporting saves a dump of a crashed process only when its `LocalDumps` registry key
   is set (`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`). It is off by default,
   and turning it on needs administrator rights. The dumps then go to `%LOCALAPPDATA%\CrashDumps`, as small minidumps
   unless you ask for full ones. Open a dump in
   [WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) with your DLL's PDB file to see the
   stack.

```powershell
# The last day's crashes of the game: faulting module and offset, then the newest dumps.
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; Id = 1000; StartTime = (Get-Date).AddDays(-1) } |
    Where-Object { $_.Message -like '*AmnesiaTheBunker.exe*' } |
    Select-Object TimeCreated, Message | Format-List
Get-ChildItem "$env:LOCALAPPDATA\CrashDumps" -Filter 'AmnesiaTheBunker.exe.*.dmp' -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime | Select-Object -Last 3 FullName, LastWriteTime
```

Things that help:

- **Keep the PDB of every build you release.** A dump without symbols shows only offsets. Link with
  `/PDBALTPATH:%_PDB%` so only the PDB's file name goes into the DLL, not the folder you built it in.
- **Your DLL shares a name with a system DLL.** A crash "in version.dll" could be in either. The event's module path
  and the dump's module list say which.
- **`_purecall` in the C runtime** means a virtual function was called on an object that was already destroyed. In a
  mod, that is often the mod holding a pointer to an engine object the game has freed (a level change, a closed
  menu).
- **Collect everything in one step.** Players won't dig through `AppData`. BunkerVR's Setup adds a desktop shortcut
  that gathers the mod's and the game's logs, the marks, the settings and the PC's VR setup into one zip (chapter 11,
  [the logs collector](11-shipping-a-mod.md#the-logs-collector)).

## Developer builds and player builds

Keep one codebase with a compile-time switch, and build it two ways:

| | Developer build | Player build |
|---|---|---|
| Debug menus, tuning pages, test pages | Yes | No |
| Developer keys (debug views, a hand-pose tool) | Yes | No, except harmless ones such as recentering or saving the eye images |
| C runtime | The default DLLs | Linked in statically, so it runs on a PC without Visual Studio |
| Logs kept | A few runs | More runs, for reports that come days later |

The C runtime row is the trap. A Debug build of a DLL needs Microsoft's **debug** runtime DLLs, which only Visual
Studio installs, so it can't even load on a player's PC. Link the runtime in for player builds (chapter 11 covers
[the C runtime](11-shipping-a-mod.md#the-c-runtime) in detail):

```cmake
option(MYVR_PLAYER_BUILD "Build for players: no developer menu or keys, C runtime linked in" OFF)
if(MYVR_PLAYER_BUILD)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded")          # /MT; CMake 3.15 or later, before any target
endif()
add_library(myvr SHARED src/proxy.cpp src/dllmain.cpp src/version.def)
if(MYVR_PLAYER_BUILD)
    target_compile_definitions(myvr PRIVATE MYVR_PLAYER_BUILD=1)
    target_link_options(myvr PRIVATE "/PDBALTPATH:%_PDB%")   # no build folder path inside the DLL
endif()
```

In the code, a `constexpr bool kPlayerBuild` lets you write `if (kPlayerBuild) return;` instead of scattering
`#ifdef`s, and the compiler still checks both paths.

Other habits that pay off:

- **The log's first line names the build.** When a report comes in, you know at once which one the player ran.
- **Developer keys only work while the game's window is in front,** and not while Alt or Ctrl is held. Keys read
  with `GetAsyncKeyState` come from the whole PC, and Alt+F4 must close the game, not also toggle an F4 debug view.
- **Keep a copy of each build you swap into the game folder, labeled by its hash.** Swap only with the game closed,
  and check the hash afterwards. It is easy to test the wrong DLL for an hour.

> **In BunkerVR:** the `player` and `dev` CMake presets build the two (see the repository's `docs/building.md`). Both
> are compiled without optimizations (CMake's Debug configuration), the configuration every test run uses; the player
> build links the release C runtime in statically (`/MT`). The mod's own C++ work measured 0.4 to 1 ms a frame, so an
> optimized build had little to gain (chapter [09](09-performance.md)). Private test builds for a few testers add a
> third switch that ties a build to the testers' own game accounts (chapter 11,
> [builds for testers](11-shipping-a-mod.md#builds-for-testers)).

Check what each library you link does when one of its own checks fails in a debug build. A failed check in Dear ImGui
shows a message box that stops the whole game. Define `IM_ASSERT` in your ImGui configuration header to write the
failure to your log, once for each place, and carry on. BunkerVR's same header also leaves out ImGui's gamepad
support, demo windows, web links and East Asian text input, so the DLL links no extra Windows libraries for them.

## Keep the game's exe untouched

Never change the game's exe on disk. Every hook in this chapter changes code **in memory**, in the running process,
and disappears when the game closes. That gives you:

- An exe whose hash matches the store's, so you can recognize its version and players can verify their files.
- A clean uninstall: delete your files, restore any game files you patched, and the game is as it was.
- A flat game when the player wants one: rename or remove your DLL. If your mod also patches the game's scripts and
  those scripts call your DLL's functions, the scripts have to come back too (a store's "verify files" restores
  them).

Treat the game's other files the same way. Patch scripts only through exact-version patches that keep the originals
aside (chapter [05](05-talking-to-the-game.md)), and give the installer a way to put everything back (chapter
[11](11-shipping-a-mod.md)).

## Pitfalls

- **Doing real work in `DllMain`.** Loading DLLs, creating processes or hooking there can deadlock the game before
  its window opens. Swap import slots and start a thread; do the rest later.
- **Taking the first pattern match.** If a pattern matches twice, the first match may well be the wrong function.
  Count every match and accept exactly one.
- **Half a feature.** Hooking three of four functions leaves the engine in a state nobody designed. Find all first,
  then hook all or none.
- **Wildcards forgotten on addresses.** A pattern that includes a call target or a global's offset breaks on the
  next build even when the function didn't change.
- **One exe tested.** Count every pattern in every exe you support before each build.
- **A log that says "failed".** Say what failed, how many matches were found, and what the player loses.
- **Logging every frame.** A line per frame fills the disk and hides the lines that matter. Log the first time, or
  a limited number of times.
- **Keys left held after a crash.** Anything sent with `SendInput` stays pressed for the whole PC. Run a watcher.
- **Shipping a Debug build with the debug runtime.** It won't load on players' PCs. Link the runtime statically.
- **Lost symbols.** A crash dump without the matching PDB is nearly useless. Keep the PDB of every release.
- **A proxy stub that drops arguments.** The 8-argument pass-through works only for functions with at most 8
  arguments, no floating-point arguments and no structure returned by value. Check the real signatures.
- **Developer keys that fire in other programs.** Keys read from the whole PC act even when the game isn't in front.
  Check the foreground window and modifier keys.

## Checklist

- [ ] The proxy exports every function of the real DLL, checked with `dumpbin /exports`.
- [ ] The real DLL is loaded by full path from the system folder, on first use, not in `DllMain`.
- [ ] `DllMain` only opens the log, reads settings, swaps import slots and starts a thread.
- [ ] The log has timestamps, the build, the exe path, every hook's result and the first frame's details.
- [ ] The last several runs' logs are kept.
- [ ] A mark button writes the same numbered line into the mod's log and the game's log.
- [ ] Every byte pattern wildcards addresses and offsets, starts with a byte that matters, and searches code only.
- [ ] Every pattern is accepted only on exactly one match, and its feature turns off and says so otherwise.
- [ ] Each feature's hooks are installed all together or not at all.
- [ ] Every pattern has been counted in every exe you support.
- [ ] Detours are short, match their targets' signatures and call the originals.
- [ ] The frame hook ends the headset's frame and begins the next one, and the monitor's swap is timed.
- [ ] A watcher releases held keys and buttons when the game ends or hangs, and logs the exit code.
- [ ] You know where the game's crashes show up: exit code, event log, crash dumps.
- [ ] Player builds link the C runtime statically, leave out developer tools, and keep their PDBs.
- [ ] The game's exe is never changed on disk.

## Further reading

- Microsoft: [Dynamic-link library search order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
  and [Dynamic-link library best practices](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-best-practices)
- Microsoft: [Module-definition (.def) files](https://learn.microsoft.com/en-us/cpp/build/reference/module-definition-dot-def-files)
  and [EXPORTS](https://learn.microsoft.com/en-us/cpp/build/reference/exports), including forwarders
- [perfect-dll-proxy](https://github.com/mrexodia/perfect-dll-proxy), a proxy generator that forwards to the system
  DLL by absolute path
- Microsoft: [PE format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format) (sections, the import table)
- [MinHook](https://github.com/TsudaKageyu/minhook) and [Microsoft Detours](https://github.com/microsoft/Detours)
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), a proxy loader that works under many DLL
  names
- [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon),
  [Dependencies](https://github.com/lucasg/Dependencies), [x64dbg](https://x64dbg.com/),
  [RenderDoc](https://renderdoc.org/), [Cheat Engine](https://www.cheatengine.org/)
- SDL: [SDL_GL_SwapWindow](https://wiki.libsdl.org/SDL2/SDL_GL_SwapWindow); Microsoft:
  [SwapBuffers](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-swapbuffers) and
  [IDXGISwapChain::Present](https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-present)
- Microsoft: [SendInput](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput),
  [KBDLLHOOKSTRUCT](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-kbdllhookstruct),
  [Job objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) and
  [Process creation flags](https://learn.microsoft.com/en-us/windows/win32/procthread/process-creation-flags)
  (`CREATE_BREAKAWAY_FROM_JOB`)
- Microsoft: [Collecting user-mode dumps](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps)
  and [WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/)
- Raymond Chen: [STATUS_STACK_BUFFER_OVERRUN doesn't mean that there was a stack buffer overrun](https://devblogs.microsoft.com/oldnewthing/20190108-00/?p=100655)
- BunkerVR's source: [proxy.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/proxy.cpp),
  [pattern.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/pattern.cpp),
  [import_hook.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/import_hook.cpp),
  [frame.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/frame.cpp),
  [watch.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/watch.cpp),
  [log.cpp](https://github.com/EdittheWall/BunkerVR/blob/main/src/log.cpp), and
  [docs/building.md](https://github.com/EdittheWall/BunkerVR/blob/main/docs/building.md)
