# 11. Shipping a mod

A mod that runs on your PC is not yet a mod that runs on a stranger's PC. This chapter covers what changes between the two: the build you hand to players, the version number, how you deliver changes to the game's own files without redistributing them, the installer, the logs players send back, the public repository and the release itself. BunkerVR went through this three times in public (2.09 "Stand-To", 2.10 "Steady Hands" and 2.11 "Visual Improvement"), and most sections below describe a trap it fell into or only narrowly avoided.

## Player builds and developer builds

You need two builds from one source. The developer build has everything that helps you work: a debug menu, test maps, hotkeys that teleport you or spawn items, the debug C runtime and extra logging. The player build has none of that, and it has to run on a PC that has never had Visual Studio installed. Chapter [02](02-getting-into-the-game.md#developer-builds-and-player-builds) introduces the split; this section covers what it takes to ship it.

| | Developer build | Player build |
|---|---|---|
| Developer menu, test pages, hotkeys | Yes | No |
| C runtime | The debug DLLs are fine | The retail runtime, linked in statically |
| Old logs kept | A few runs | More runs, so one bug report covers days of play |
| Debug-info path written into the DLL | Full path | File name only |
| Who gets it | You | Players, through the installer |

### One switch, decided at build time

Make the difference a build option, not a setting. A player can find and flip a setting; a build option is fixed when you compile. Keep one source tree and one set of code paths, and let the switch decide what gets compiled in.

```cmake
cmake_minimum_required(VERSION 3.21)  # 3.15 or newer sets policy CMP0091 to NEW, which the runtime choice below needs
project(mymod VERSION 1.0 LANGUAGES C CXX)

option(MYMOD_PLAYER_BUILD "Build for players: no developer tools, C runtime linked in" OFF)
if(MYMOD_PLAYER_BUILD)
    # Applies to every target created after this line.
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded")      # /MT: the retail runtime, linked in
endif()

add_library(mymod SHARED src/dllmain.cpp src/vr.cpp)

if(MYMOD_PLAYER_BUILD)
    target_compile_definitions(mymod PRIVATE MYMOD_PLAYER_BUILD=1)
    target_link_options(mymod PRIVATE "/PDBALTPATH:%_PDB%")  # no build folder path in the DLL
endif()
```

In C++, turn the define into a constant instead of wrapping whole blocks in `#ifdef`:

```cpp
#ifdef MYMOD_PLAYER_BUILD
constexpr bool kPlayerBuild = true;
#else
constexpr bool kPlayerBuild = false;
#endif

void OnKey(int key)
{
    if (key == VK_F11 && !kPlayerBuild) OpenPoseTool();  // dropped from the player build by the compiler
}
```

Both branches are compiled in both builds, so a change that breaks developer-only code still fails the player build. An optimized build drops the dead branch from the binary; an unoptimized one may keep its code, but the branch can never run.

Write the build type into the first line of your log. When a player's log arrives, the first thing you need to know is which build you are reading.

> **In BunkerVR:** the `player` and `dev` CMake presets differ by one cache variable, `BUNKERVR_PLAYER_BUILD`. In the player build, a press of Y opens the game's own pause menu instead of the mod's developer menu, the developer function keys do nothing, the test maps never open, and the log starts with "BunkerVR loaded, the player build (version 2.11)". The player build keeps the last 20 runs' logs (a run writes about 3 MB an hour); the developer build keeps three. See `CMakeLists.txt`, `CMakePresets.json` and `src/player_build.h` in the public repository.

### The C runtime

Code built with Microsoft's compiler depends on the C and C++ runtime libraries. A compiler flag picks one of four versions:

| Flag | Runtime | What the player's PC needs |
|---|---|---|
| `/MDd` | Debug, as DLLs (`ucrtbased.dll`, `vcruntime140d.dll`, `msvcp140d.dll`) | The debug DLLs, which Microsoft does not allow you to redistribute. In practice only Visual Studio installs them. |
| `/MTd` | Debug, linked in | Nothing, but Microsoft's license does not allow you to distribute debug builds either |
| `/MD` | Retail, as DLLs | The Visual C++ Redistributable, the same version as your toolset or newer |
| `/MT` | Retail, linked in | Nothing beyond Windows itself |

A new Visual Studio project, or a CMake build in the Debug configuration, uses `/MDd`. That build works on every PC you test on, because each of them has Visual Studio. On a player's PC, Windows cannot find the debug DLLs and refuses to load your DLL. If the game imports your DLL by name, as it does with a proxy DLL, the game itself fails to start, with a message naming the missing file. Microsoft's license terms also forbid redistributing the debug DLLs, so shipping them beside your DLL is not an option.

For a mod DLL, `/MT` is the simplest answer: the DLL no longer depends on what the player has installed. Two consequences to know:

- Every object file and static library linked into one DLL must use the same runtime option. A library that sets its own runtime property overrides the global setting (the OpenXR SDK's loader target does this), so set the property on that target too.
- A statically linked runtime has its own heap and its own state in each module. Never free memory across a DLL boundary that your module did not allocate, and never pass runtime objects such as `FILE*` across it.

> **In BunkerVR:** for weeks during development the mod was built only as Debug with `/MDd`, and its DLL needed `MSVCP140D`, `VCRUNTIME140D` and `ucrtbased`. It could not have run on any tester's PC. The player preset now sets `CMAKE_MSVC_RUNTIME_LIBRARY` to `MultiThreaded` and also sets the runtime on the OpenXR loader target, which the Khronos SDK otherwise configures for itself. The small watcher program that ships beside the DLL always links its runtime statically. The player build's DLL needs only Windows' own DLLs.

### Check the imports before every release

Do not trust the preset name. Read what the binary actually imports. `dumpbin /dependents` (available in any Visual Studio developer prompt) lists the DLLs an image imports from. `dumpbin /imports` also lists the functions, and shows delay-loaded imports in a section of their own.

```powershell
# Run in a Developer PowerShell for VS, where dumpbin is on the PATH.
$debugRuntime = 'ucrtbased.dll', 'vcruntime140d.dll', 'vcruntime140_1d.dll', 'msvcp140d.dll'
foreach ($file in 'out\build\player\mymod.dll', 'out\build\player\mymod_watch.exe') {
    $deps = dumpbin /nologo /dependents $file |
        Where-Object { $_ -match '^\s+\S+\.dll\s*$' } | ForEach-Object { $_.Trim().ToLower() }
    $debug = @($deps | Where-Object { $debugRuntime -contains $_ })
    $redist = @($deps | Where-Object { $_ -like 'vcruntime*' -or $_ -like 'msvcp*' })
    if ($debug.Count) { throw "$file imports the debug runtime: $($debug -join ', ')" }
    if ($redist.Count) { Write-Warning "$file needs the VC++ Redistributable: $($redist -join ', ')" }
    "{0}: {1}" -f (Split-Path $file -Leaf), ($deps -join ', ')
}
```

A clean player build lists only Windows' own DLLs, such as `kernel32.dll`, `user32.dll`, `opengl32.dll` and `advapi32.dll`. `dumpbin` does not show DLLs your code opens with `LoadLibrary`; check those by hand.

Then check that the file in your installer is the file you checked. Hash the DLL you built, hash the copy in the installer's staging folder, and compare the two. Finally, run the player build once and read its first log line.

> **In BunkerVR:** before the 2.11 Setup was published, the release check confirmed four things. The player build's CMake cache had the player switch on and the testers' copy lock off. The DLL imported no debug runtime (the developer build needs `MSVCP140D`, `VCRUNTIME140D` and `ucrtbased`). The DLL in Setup's staging folder was that build, byte for byte. And a run of the player build logged "the player build (version 2.11)".

### Other things that end up in a binary

- **Your folder names.** By default the linker writes the full path of the `.pdb` file into the DLL, and that path often contains your Windows user name. `/PDBALTPATH:%_PDB%` writes the file name only.
- **Fonts.** A font installed on your PC may not be on the player's, and you may not be allowed to redistribute it. BunkerVR's studio card is set in Bodoni MT, which comes with Microsoft Office, so the player build carries the card as a finished image, stored as a resource in the DLL.
- **Strings.** Anyone can read every log message and menu label in the binary. Keep them neutral: no names, no notes to yourself.
- **Developer data.** Test maps, test lists and tuning pages stay out of the installer.

### Optimized or not

Optimization is a separate question from which runtime you link. BunkerVR's released builds are unoptimized (CMake's Debug configuration) with the retail runtime linked in. The mod's own C++ work measured 0.4 to 1 ms a frame, so an optimized build would save about half a millisecond at most, and switching would need a full round of checks of its own. An optimized build is the normal choice. If you ship an unoptimized one, do it on purpose and measure the cost (chapter [09](09-performance.md)).

## Versioning

Keep the version in one place and let everything else read it from there.

> **In BunkerVR:** `project(BunkerVR VERSION 2.11 ...)` in `CMakeLists.txt` is the only place the version is written. CMake turns it into a define for the DLL, which logs it at start and hands it to the game's scripts as 211. The Setup build script reads it for the installer's file name, its window and its entry in Windows' Installed apps, and the system report in the logs zip repeats it. The bug report form asks for the version and says where to find it.

Rules that keep versions useful:

- **Bump the version before every build that leaves your PC**, even one sent to a single tester. If two different builds can carry the same number, the logs no longer tell you what you are reading.
- **Two-digit minor versions need care.** CMake keeps the leading zero of "2.08" as "08", and C reads a number with a leading zero as octal, so `08` and `09` do not compile. BunkerVR computes `major * 100 + minor` with CMake's `math(EXPR)` and passes the result as a plain integer.
- **Record which game version you built against.** BunkerVR's Setup build takes the game's exe and stores its SHA-256 hash. Setup compares that hash with the player's exe and, when they differ, shows "This version of the game hasn't been tested with BunkerVR."
- **"Update" means "run the new installer over the old one".** Saves and settings stay. Say so in the release notes every time.
- **Names are optional, and they help.** "Steady Hands" is easier to talk about in a post than "2.10". Keep the number as the real identifier.

## Ship patches, not the game's files

### Why

The game's files belong to its publisher. Most end-user license agreements forbid redistributing them; Amnesia: The Bunker's EULA lists the game's scripts among Frictional Games' content, which it forbids copying or distributing. A mod that works by editing the game's scripts, as BunkerVR does with about 90 of them, cannot ship edited copies.

There is also a practical reason. Takedown notices go after files that belong to someone else, and if your public repository and your installer contain none, there is nothing to point at. VR mods have been taken down before: in 2022, Take-Two sent a DMCA notice against Luke Ross's VR mods for Grand Theft Auto V, Red Dead Redemption 2 and Mafia: Definitive Edition, which he distributed through Patreon. Stay free, ship no game files, and keep a clear disclaimer.

### The format

A patch should carry only your own lines and instructions for where they go. BunkerVR's format is line-based text:

```text
BunkerVR patch 1
file script/player/Player.hps
from 3f9a...e1 48211
to b07c...42 50967
=412
+    // BunkerVR: the hands' update, once per frame while VR runs.
+    if (cVR_Active()) VRUpdateHands(afTimeStep);
=88
-3
+    VRDrawHints();
end
```

The file name, hashes and lines here are illustrative. `=412` keeps the next 412 lines of the original, `-3` drops the next three, a `+` line inserts one line exactly as written, and `end` keeps the rest of the original. The header names the exact original by SHA-256 hash and size, and the exact result the same way. A carriage return before the newline counts as part of the line, so files with Windows line endings come out byte for byte. The reader refuses paths that contain `..` or a drive letter, or that start with a slash. The full description and a reference implementation are in `tools/BunkerVRPatch.cs` in the public repository.

### Apply only to the exact original

Three rules make patches safe:

1. Apply a patch only to the file whose hash matches its `from` line.
2. Check the result against its `to` hash before writing it.
3. If a file matches neither (because the game was updated, or something else changed it), stop the install before anything is written, with a message that says so.

If the file in place is your own older version, patch the original you set aside at the first install, not the file in place.

### Prove that nothing of the game leaks

A patch can carry the game's text without anyone intending it. If you move a block of the game's code, a line diff records the move as lines dropped in one place and the same lines inserted in another, and the inserted lines are the game's text. BunkerVR's export refuses to publish when:

- any published file is byte-identical to one of the game's files;
- the folder of the mod's own files holds a file the game also has (that file has to be a patch instead);
- any patch inserts more than 12 consecutive lines that also appear in the game's original.

To make and check patches you need the game's untouched files. Keep them in a private branch, fetched fresh with the store's "verify files" feature, and never publish that branch.

## The installer

A DLL mod with patched scripts is not a drag-and-drop zip. Patches have to be applied, the originals kept, and an update has to remove files the new version no longer has. Players should not have to run PowerShell. BunkerVR's goal for its release was that a stranger could install it in five minutes.

> **In BunkerVR:** BunkerVR Setup is one Win32 program of about 3.5 MB. The 2.11 payload of 312 files is packed inside it with Windows' own LZMS compression, and each entry is checked against its SHA-256 hash as it is unpacked. The same program installs, updates, uninstalls (Windows' Installed apps starts it with `/uninstall`) and collects logs (`/logs`). Its source is in `installer/` in the public repository.

### Finding the game

Look where each store records its installs, and let the player pick a folder if none is found.

| Store | Where the install folders are |
|---|---|
| Steam | Steam's own folder is the value `SteamPath` in `HKCU\Software\Valve\Steam`. Every library is a `"path"` entry in `steamapps\libraryfolders.vdf`. In each library, `steamapps\appmanifest_<appid>.acf` names the game's folder under `steamapps\common` (`"installdir"`). |
| Epic Games Store | One JSON manifest per game in `%ProgramData%\Epic\EpicGamesLauncher\Data\Manifests\*.item`, with the folder in the field `"InstallLocation"`. |
| GOG | One registry key per game under `HKLM\SOFTWARE\WOW6432Node\GOG.com\Games` (or the same path without `WOW6432Node`), with the folder in the value `path`. |

A sketch of the Steam search (the helpers that read the registry and Steam's text files are not shown):

```cpp
std::wstring FindSteamCopy()
{
    std::wstring steam = RegString(HKEY_CURRENT_USER, L"Software\\Valve\\Steam", L"SteamPath");
    std::replace(steam.begin(), steam.end(), L'/', L'\\');          // stored with forward slashes
    std::vector<std::wstring> libraries = { steam };                // its own library first
    for (const std::wstring& p : VdfValues(steam + L"\\steamapps\\libraryfolders.vdf", "path"))
        libraries.push_back(p);                                     // VDF escapes '\' as "\\"
    for (const std::wstring& lib : libraries)
    {
        std::wstring dir = AcfValue(lib + L"\\steamapps\\appmanifest_1944430.acf", "installdir");
        if (dir.empty()) dir = L"Amnesia The Bunker";
        std::wstring folder = lib + L"\\steamapps\\common\\" + dir;
        if (IsGameFolder(folder)) return folder;                    // the exe and the script folder
    }
    return L"";
}
```

None of these locations is a documented interface. They are what the launchers write today, so read them defensively: a missing key, an unreadable file or a malformed line means "not found here", never a crash. Before using a candidate folder, check that it really is the game (its exe and a folder only the game has). BunkerVR also falls back to Steam's own uninstall entry for the game (`...\Uninstall\Steam App 1944430`, value `InstallLocation`) and, if everything fails, asks the player to choose the folder.

Find out early whether other stores ship the same executable. Amnesia: The Bunker's Epic and GOG releases run the same file as the `AmnesiaTheBunker_NoSteam.exe` that Steam installs beside its own exe (confirmed by comparing SHA-256 hashes), so Epic and GOG support could be built and tested on a Steam copy. 2.11 added both. At the 2.11 release no player had yet confirmed it on a real Epic or GOG copy, and the release notes say so.

### Use the player's store's words

Once you know which store a folder came from, use that store's words in every message. BunkerVR recognizes a Steam copy by Steam's own DLL in the folder, and an Epic or GOG copy by finding the folder in that launcher's list of installs.

| Store | How to get the game's own files back |
|---|---|
| Steam | Right-click the game, then Properties, Installed Files, "Verify integrity of game files" |
| Epic Games Store | The game's menu (three dots), then Manage, Verify |
| GOG | In GOG Galaxy, the game's settings menu beside Play, then Manage installation, Verify / Repair |

### Installing without breaking anything

The installer changes files the player cannot easily replace by hand. Every write has to be undoable until the whole job has succeeded.

1. **Refuse to start** while the game is running.
2. **Keep the game's own version** of every file you are about to replace, once, in a backup folder. On later updates, keep that first backup: it is the game's original.
3. **Copy the current file into an undo folder** for this run before changing it.
4. **Write beside, then swap.** Write the new file as `name.new`, flush it to disk, then rename it over the old one. On the same volume the rename replaces the file in one step, so a crash leaves either the old file or the complete new one, never a half-written file under that name.
5. **Read back** what you wrote and compare its hash.
6. **On any failure, roll back** every change of this run, newest first, and remove the folders you created.
7. **Write the manifest last**, the same way (beside, then swap). Delete the undo folder only after that.

```cpp
bool WriteFileAtomic(const std::wstring& path, const std::vector<unsigned char>& data)
{
    std::wstring temp = path + L".new";
    HANDLE f = CreateFileW(temp.c_str(), GENERIC_WRITE, 0, nullptr, CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr);
    if (f == INVALID_HANDLE_VALUE) return false;
    DWORD written = 0;
    bool ok = WriteFile(f, data.data(), (DWORD)data.size(), &written, nullptr) && written == data.size()
              && FlushFileBuffers(f);
    CloseHandle(f);
    if (ok) ok = MoveFileExW(temp.c_str(), path.c_str(), MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH);
    if (!ok) DeleteFileW(temp.c_str());
    return ok;
}

bool InstallAll(const std::vector<Entry>& entries, UndoLog& undo)
{
    for (const Entry& e : entries)
    {
        if (!undo.Keep(e.path)) { undo.RollBack(); return false; }       // copy of the current file, if any
        if (!WriteFileAtomic(GamePath(e.path), e.data) || Sha256OfFile(GamePath(e.path)) != e.sha256)
        {
            undo.RollBack();                                            // newest change first
            return false;
        }
    }
    if (!WriteManifestAtomic(entries)) { undo.RollBack(); return false; }
    undo.Discard();
    return true;
}
```

Clear the read-only attribute before replacing a file, and turn Windows' error codes into plain messages: "The drive is full. Free some space and try again." helps a player more than "error 112".

Write the mod's own files at run time with the same care: settings, learned hints, saved measurements. Tell "not
found" apart from "could not open": a file locked by an antivirus scan and read as empty resets the player's progress,
and the next save overwrites the real file. Count a one-time action as done only after its save succeeded, or an
unwritable folder repeats it at every start. Match keys only at the start of a line, and hold every value you read to
its range.

> **In BunkerVR:** a review found the hints file truncated in place, a settings save that could fail with no log line
> (it would have lowered the graphics and asked for calibration again at every start), and a `seated=` key that a
> hand-edited file could match inside `duck_seated=`.

### The manifest

Record exactly what you installed, so that updates and uninstalls know which files are yours. BunkerVR's `manifest.txt` holds the version, the folders Setup created, and one line per file: whether it replaced a game file or added a new one, and the hash it should have.

```text
BunkerVR install manifest (BunkerVR Setup; do not edit)
version=2.11
dir=entities/bunkervr
file=replaced|<sha256>|script/player/Player.hps
file=added|<sha256>|version.dll
```

### Updating and uninstalling

An update is an install over an existing install, plus these cases:

| The file now | What an update does |
|---|---|
| The game's original (the store restored it) | Patch it again |
| The older mod version | Patch the original kept in the backup |
| An unknown version | Stop. Nothing changes. Say the game may have been updated. |
| Only the old mod version had it, and it replaced a game file | Restore the game's original |
| Only the old mod version had it, and it was the mod's own file | Delete it |

An uninstall restores every game file the mod replaced (unless the store has changed it since), and removes the mod's own files, its logs and settings, the folders it made, the Installed apps entry and any shortcuts. Saves are never touched. Say that in the installer's window, because players worry about it: "Your saves won't be affected, and uninstalling restores the original game files."

### Windows' Installed apps entry

Players look for an uninstaller in Windows' settings. Register one under `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<YourMod>`. A per-user key needs no administrator rights. Fill in `DisplayName`, `DisplayVersion`, `Publisher`, `DisplayIcon`, `InstallLocation`, `UninstallString`, `EstimatedSize` (in kilobytes), `NoModify` and `NoRepair`.

The uninstall command has to point at a program that still exists after the player deletes the download. BunkerVR copies Setup into `%LOCALAPPDATA%\BunkerVR\` and points the entry there. `CopyFile` carries the download's "came from the internet" mark (the `Zone.Identifier` alternate data stream) over to the copy, and Windows would show a security warning every time the copy starts, so Setup deletes that stream from its copy. When an uninstall finishes, Setup starts a short command that deletes the copy's folder once Setup has closed.

### Refuse your own development folder

If you develop inside the game's folder, your own installer can overwrite your work. BunkerVR Setup refuses any game folder that is a git repository (a `.git` folder, or a `.git` file in a linked worktree), with the message "This is BunkerVR's development folder: Setup leaves it as it is." To play a release build on the same PC, swap only the DLL and the watcher by hand, and keep a copy of each build's files, checked by hash.

### When the game updates or its files are verified

A game update, or the store's "verify files" feature, restores the game's own scripts and leaves your DLL in place. The DLL then runs against scripts that know nothing about it. Detect that at start and stop cleanly.

> **In BunkerVR:** at start, the DLL reads one of the scripts it patches and looks for the mod's own script functions. A store replaces every changed file at once, so one file is enough to tell. If the script is the game's own, VR does not start and the game runs flat. A message box says that the game's own files have been restored by an update or a file check, that the player should run BunkerVR Setup again, and that if Setup says the game was updated, BunkerVR needs an update too. The README and the bug form say the same. Setup then either patches the restored files again or, if they are a new version, refuses and says so.

### Ask for administrator rights only when needed

Many game folders can be changed without administrator rights. If the folder cannot (folders under `Program Files` are protected by default), say so before starting ("Windows will ask for permission to change the game's folder."). Then start a second copy of the installer with the `runas` verb and an argument that runs the chosen job at once. Do not mark the whole installer as requiring administrator rights.

### SmartScreen

An unsigned exe downloaded from the internet gets Microsoft Defender SmartScreen's "Windows protected your PC" page. SmartScreen builds reputation for files and for signing certificates. An unsigned exe starts with none, and every new version is a new file. Players can continue with **More info**, then **Run anyway**. Code signing usually costs money, and SmartScreen can still warn until the certificate has built reputation. The SignPath Foundation signs open-source projects free of charge if they meet its terms (an OSI-approved license without commercial dual-licensing, no proprietary components, an actively maintained project that has already released, multi-factor sign-in for the team, manual approval of each release, and a code signing policy on the project's home page). BunkerVR ships unsigned. The README and every release page carry one line that names the warning and the two clicks, so players expect the page instead of being alarmed by it.

### Test the installer against stand-in game folders

Never test an installer on your real game folder. Build a stand-in: a folder with the game's exe and the game's own files exactly as the store installs them. Run the real installer against it, drive its window, and compare every file's hash before and after. A sketch of such a test, with its helper functions left out:

```powershell
$game = Reset-StandIn "$test\game"                    # the game's files, byte for byte as installed
$before = Hashes $game
$env:MYMOD_SETUP_TEST_NO_STEAM = '1'                  # hide this PC's own Steam copy
$env:MYMOD_SETUP_TEST_EPIC_MANIFESTS = "$test\epic"   # a manifest whose InstallLocation is the stand-in
$s = Start-Setup                                      # the real exe; returns the window
Check ($s.Status -match 'Epic Games') 'found through the Epic manifest and named'
Check (SameHashes $before (Hashes $game)) 'opening it changed nothing'
Press-Install $s
Check (Installed-Matches $game $expected) 'every file patched into exactly the mod''s version'
```

Test-only environment variables point the store lookups at stand-in manifests and registry lists; players never set them. BunkerVR's Setup test (one of its internal tools, not published) runs 105 checks for 2.11, among them:

- install: every game file patched into exactly the mod's version, each original kept byte for byte, files the mod does not touch left alone, the undo folder gone, the Installed apps entry and its version, the logs shortcut;
- a second install changes nothing;
- an update over an older install: a dropped file removed, a game file that only the old version replaced restored, a file the store restored patched again;
- a game file of an unknown version: refused, with the folder left as it was;
- a failing write (a file held open): everything restored;
- uninstall: the game exactly as it was, nothing left behind, and gone from Installed apps;
- the development folder refused and unchanged;
- the logs zip and its contents;
- Epic and GOG stand-ins (42 of the checks): each found without being told where, named as its store, installed, reinstalled and uninstalled.

The test also saves a picture of each page of the installer's window, so the wording and layout get reviewed too.

If the installer draws its window with Direct2D, draw through a DC render target. In BunkerVR's Setup, a window (HWND)
render target presented nothing while the monitor was asleep, so automated pictures of the pages and unattended test
runs came out blank.

## The logs collector

A bug report without logs is a guess. Make collecting the logs one double-click, and put everything in one file the player can attach.

> **In BunkerVR:** Setup puts a **BunkerVR Logs** shortcut on the desktop. It writes one zip to the desktop, named with the date and time:

```text
BunkerVR logs <date> <time>.zip
  system.txt   Windows version, processor, graphics card and driver, each screen's refresh rate,
               GPU scheduling, Game Mode, power plan, the OpenXR runtime and layers, frame limiters
               and overlays running, DLLs in the game folder, the game exe's hash, an install check
  mod\         the mod's logs, its settings and hints files, Setup's own log, the install manifest
  marks\       the newest 10 marks of the last two weeks: images of both eyes and the interface as
               JPEGs, and two minutes of head, hand and button motion
  game\        the game's logs and its user settings file
  steamvr\     SteamVR's logs for the game, its own logs from the last two weeks, its settings
  crashes\     at most two of the game's crash dumps from the last week
  events.txt   Windows' crash and hang reports for the game, the mod and SteamVR, last 14 days
```

Design points:

- **No personal files.** Collect only named logs and settings from known folders, and say so on the bug form: players will not attach a zip they cannot trust.
- **Keep it small.** A mark's images are saved as bitmaps of about 8 MB each and converted to JPEG for the zip; crash dumps are capped at two.
- **Build it, then move it.** Make the zip in a temporary folder and move the finished file to the desktop, so a half-written file never appears there.
- **Check the install.** Compare every file in the manifest with its hash and list what is missing or changed. That tells you at once whether a store update or another program has changed the mod's files.
- **Log what the installer did**, with Windows' own error text, and put that log in the zip.

Chapter [12](12-players-and-community.md#a-mark-button) covers the "mark" button and how to read what comes back.

## First-start settings: lighter graphics, once

VR draws every frame twice, at a higher frame rate than the flat game. Players arrive with the game's own settings, often at a high preset. You can help without taking control away from them:

- Lower the heaviest settings **once**, on a first install only: when the mod's settings file does not exist yet (the installer ships none).
- Treat a settings file from an older version that lacks the "done" marker as done. An update never touches graphics the player already has.
- Apply the change only in the main menu, never during play.
- Never change the player's settings while they play, even if the frame rate falls.

> **In BunkerVR:** a tester with an RTX 2070 at the game's high default settings was held at 45 frames a second. On a first start, BunkerVR turns off SSAO, world reflections, refraction and film grain, lowers the shadow resolution, the sun's shadow slices (to 2) and the terrain detail, saves the game's settings, and writes one line to the game's log. A first attempt turned settings down during play whenever frames fell behind. It was removed before release, because a game that changes its own settings mid-play takes control away from the player. 2.11 also applies the recommended settings again after the game's own graphics auto-detect runs.

## Builds for testers

Before a public release you may want a few testers on private builds. If those builds must not spread, tie each one to a tester:

- Each tester's copy carries that tester's Steam account numbers, signed with a private key that never leaves your PC.
- At start, the DLL checks that Steam's own DLLs carry Valve's signature, asks Steam which account is signed in, and closes the game with a message if it is not one of the tester's accounts.
- The tester's installer refuses to install while another account is signed in.
- Each copy is stamped, so a leaked copy can be traced to the tester it was made for.
- No tester's name appears in anything the testers see; the installer shows only the version.

Be honest about the limits, with yourself and with your testers. Anyone who patches the DLL gets past the check, and a lent Steam account passes it. Losing the signing key means issuing every tester a new build. Keep the lock's source out of the public repository; BunkerVR's public CMake file mentions the option and says that its source is not included.

Private builds ship your patched scripts as text, comments included. If testers must not see development notes, blank
the comments with the script language's own tokenizer, keeping every line and column so error positions still match.
Then compile every script both ways and compare every error and warning line; on any difference, ship the originals.
Keep change numbers and quotes out of log messages too: those ship whatever you do.

## The public repository

### Two repositories

Your development history is full of things that should not be public: testers' account numbers, the game's original files, notes to yourself, test tools that load private data. Keep development in a private repository and generate the public one from it.

> **In BunkerVR:** an export script (an internal tool, not published) takes the committed state of the private repository and writes the public tree: the README, changelog, docs and issue templates from a `public` folder; `src/` without the testers' copy lock; `third_party/`; the installer's source; the patch format; the mod's own game files; and one patch for each game file the mod changes, each proven to rebuild the mod's file exactly. Then it checks the result and exits with an error if any check fails.

The export's checks:

- no file is one of the game's files, or contains a long run of their lines (see above);
- no private patterns: development history markers, Steam account numbers (`7656119` followed by ten digits), testers' names, local paths (your Windows user folder, OneDrive, your game library), private note file names, placeholders left in templates, anything of the copy lock;
- every relative link in the published Markdown points at a file that exists.

```powershell
$patterns = [ordered]@{
    'a Steam account' = '\b7656119\d{10}\b'
    'a local path'    = '(?i)\\users\\[^\\]+\\|onedrive'
    'a placeholder'   = '@@[A-Z_]+@@'
}
foreach ($f in Get-ChildItem $out -Recurse -File | Where-Object { $_.FullName -notlike '*\.git\*' }) {
    $text = [IO.File]::ReadAllText($f.FullName)
    foreach ($k in $patterns.Keys) {
        foreach ($m in [regex]::Matches($text, $patterns[$k])) { Problem "$($f.Name): $k ('$($m.Value)')" }
    }
}
```

If your README is also edited on GitHub's website, fetch the public repository before every export and copy those edits back into the private repository first. Otherwise the export overwrites them.

### One commit per version

Players and other modders read the public history, so make it a list of versions: one commit per release, named after it ("BunkerVR 2.11"). Changes made before a release are folded into that release's commit; after a release, new work becomes the next version's commit. A small page-only fix between versions (a donation link, a typo in the README) can be a commit of its own.

### Comments in published code

Once code is public, its comments are read by people who have never seen your project's history. Before its first public release, BunkerVR rewrote every comment, about 17,000 comment lines, and checked mechanically that nothing but comments had changed. The rules it follows:

- Say what the code does and why, in the present tense. Keep units, ranges and cross-references.
- Write traps as facts or warnings ("Don't X: it does Y"), not as stories.
- Leave out history (dates, "was 0.8", "now", "no longer"), anyone's names or words, how something was found, and references to private notes and tools.
- Mark the mod's additions inside the game's own script files (`// BunkerVR: ...`), so a reader can tell mod code from the game's.

Before:

```cpp
// Changed this again after the tester's crash on Tuesday. Was 0.25, too twitchy.
// Ask about the Index later.
const float kReleaseDelay = 0.4f;
```

After:

```cpp
// Seconds a hand must stay open before a held item drops. Shorter delays drop items
// when the grip sensor flickers on some controllers.
const float kReleaseDelay = 0.4f;
```

### Your email address in commits

Every commit records an author email address, and anyone can read it in a public repository. GitHub offers a no-reply address for this. Set it in git for command-line commits, and in GitHub's email settings turn on **Keep my email addresses private** (which also covers commits made on the website) and **Block command line pushes that expose my email**.

Do this before the repository is public, and check the existing history. Rewriting history afterwards does not hide an address: GitHub keeps commits that were overwritten by a force push reachable by their SHA, and the repository's activity view lists every force push, with the commit it replaced.

> **In BunkerVR:** the public repository was first prepared as a private repository. To remove a personal email address from an edit made on GitHub's website, its history was squashed to one commit and force-pushed. The old commit was still reachable by its SHA, and the force push was listed in the repository's activity view, so making that repository public would have published the address. The fix was to rename the old repository (which stays private) and create a fresh public repository from the clean history, pushed for the first time with no force push. Check the activity view (or `gh api repos/<owner>/<repo>/activity`) before any repository goes public.

## Writing the README

The README is the first thing most players read. Write it the way a modder describes their own port, in plain words,
without hype; players trust a page less when it reads like a generic product synopsis. An order that works:

1. A row of badges (download, status, videos, donations), then a short gameplay clip.
2. One short paragraph on what the mod is.
3. What you need, with a table of headsets, each with a two- or three-word status such as "Works well", "Being
   tested" or "Not tested yet".
4. Installing in three steps, plus one line for the SmartScreen warning and one for updating.
5. The controls table.
6. A feature list in short noun phrases, in the words VR players use (manual reloading, IK arms, body holsters,
   physics-based throwing, snap and smooth turning, comfort vignette).
7. What's next, reporting a bug, building from source, how it works, credits, the disclaimer and the license.

Keep the full controls and every setting on pages of their own in `docs/`, and leave out captions under clips and
explanations a player does not need.

## Releasing on GitHub

### The order

1. Run your release checks: the developer build is current, the player build passes the import and hash checks, the automated tests pass (chapter [10](10-testing-without-a-headset.md)), the frame rate is at least as good as in the last release, the export reports no problems, and the installer test passes.
2. Play the player build yourself, installed by the new installer, as a player would.
3. Create the release as a **draft**, with the installer attached and the notes written. Review the page as it will appear.
4. **Push first**: the private repository, then the public one.
5. **Then publish** the draft, naming the commit the tag goes on.

```powershell
gh release create v2.11 --draft --title "BunkerVR 2.11: Visual Improvement" `
    --notes-file release_notes_2.11.md "BunkerVR-Setup-2.11.exe"
# ...review the draft, push both repositories...
gh release edit v2.11 --draft=false --latest --target <sha of the "BunkerVR 2.11" commit>
(Get-FileHash "BunkerVR-Setup-2.11.exe" -Algorithm SHA256).Hash.ToLower()
```

A draft's tag does not exist until the draft is published; until then GitHub gives the draft an "untagged" address. If you publish from the website before pushing, GitHub creates the tag on the commit the target branch points at, which is still the previous release.

Before the first public release, run one larger check than usual: two independent reviews of every change since the
last checked state (one for the DLL, one for the scripts), and a checklist written from the OpenXR specification,
Meta's PC VR requirements (VRCs) and Valve's Steamworks notes, even though a mod goes on neither store.

> **In BunkerVR:** that check added pausing when the headset is taken off, the headset's own Quit closing the game, a
> start-up check for game scripts a store had restored, and the game's gamma on the monitor view and the cutscene
> screen. It also caught graphics being lowered on an update, and the finale's cable sinking through the floor in one
> run of four.

### Checksums

GitHub computes a SHA-256 digest for every uploaded release asset and shows it next to the asset. Put the same value at the bottom of your release notes, and compare it with your local file after uploading. A mismatch means you uploaded a different build from the one you tested.

### Release notes

On BunkerVR's release pages, GitHub showed every line break in the notes as a break, so write each paragraph on a single line. A shape that works for a mod:

```markdown
**One or two sentences: what this release is about.**

## Installing or updating
1. Download **BunkerVR-Setup-2.11.exe** below.
2. Run it and click **Install**. Updating: run it over your current install; saves and settings are kept.
3. Start the game as usual.

Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**.

## What's new in 2.11
### Added
- **Ledge climbing.** Grip a ledge's edge with an empty hand to hang from it and pull yourself up.
### Changed
### Fixed
- Fixed grenades thrown by hand not counting in the game's statistics.
### New controls
| Action | Input |
|---|---|
| Light the lighter | Hold the trigger. Release to close it |

## What's next
## Found a bug?
---
SHA-256 of BunkerVR-Setup-2.11.exe: `...`
BunkerVR is a free fan project, not affiliated with Frictional Games. You need your own copy of the game.
```

### The changelog

Keep a `CHANGELOG.md` in the repository with every release, newest first, using the categories from keepachangelog.com: Added, Changed, Deprecated, Removed, Fixed and Security (most releases need only the first few). Give each version its number, name and date. Start each bullet with a bold phrase a player can scan, then the facts: numbers where they help ("out at 5.5 cm", "after 1.5 s") and no hype words. End each release with a controls table for anything new to learn, because that is what players look for first.

Write for players, plainly. BunkerVR's changelog for 2.11 opens with the release's one big fact (out of early access, the first full release), then the update instruction, then the three lists. Every line in its "Fixed" list starts with "Fixed", one fix per line.

Draft the release notes while headset checks are still open, and keep a small table beside the draft: each pending
check, the changelog line it covers, and the words to cut if it fails. Every line must be true of the code and the
test runs; drop or soften any line a headset check contradicts.

> **In BunkerVR:** the 2.11 draft had four such lines: the storage box centered in view, the tick as a hand reaches a
> ledge, the grating fix and wall maps found by looking, each with the words to remove on a fail.

## Licenses and the disclaimer

- **Pick a license for your own code.** BunkerVR uses MIT: anyone may use the code as long as the copyright and license notice stays with it. choosealicense.com explains the options.
- **Keep third-party licenses.** Every library you ship keeps its own license, and most require you to include its text. BunkerVR ships the OpenXR loader (Apache 2.0, with JsonCpp inside it under MIT), MinHook (BSD 2-Clause), Dear ImGui (MIT) and the DejaVu fonts, with their license texts in `docs/licenses`.
- **Say what the license does not cover.** BunkerVR's license section states that it covers the mod's own code only, not Amnesia: The Bunker or any of Frictional Games' content.
- **Add a clear disclaimer** to the README and every release page: the mod is a free fan project, not affiliated with, endorsed by or sponsored by the game's studio; the game and its content belong to the studio; players need their own copy; and the mod is not for sale.

## Donations without perks

If you take donations, keep them donations. Nothing in the mod may depend on paying: no early builds for supporters, no exclusive features, no supporter-only downloads. Paid access is what brought takedowns on others, and Nexus Mods' rules forbid mods that require payment to unlock and early-access builds restricted to paying supporters.

> **In BunkerVR:** donations go through a Ko-fi page, with memberships and the shop turned off. The README's Support section says the mod is free and always will be, and that nothing is locked behind a tip. A `.github/FUNDING.yml` file containing `ko_fi: <name>`, together with the Sponsorships option in the repository's settings, gives the repository page a Sponsor button.

Chapter [12](12-players-and-community.md#getting-found) covers where to announce a release once it is out.

## Pitfalls

- **Narrow-character file functions.** A player's game folder can hold characters outside the system code page, and
  `GetModuleFileNameA`, `CreateFileA` or `fopen` then fail to open the file. Use the wide versions everywhere, not only
  in the installer: a review found BunkerVR's loaders for the game's fonts, the bullet images and the screen effects
  still on the narrow ones.
- **Shipping the debug runtime.** Every PC you test on has Visual Studio, so a `/MDd` build always works for you. Check the imports with `dumpbin /dependents` before every release.
- **A library with its own runtime setting.** A fetched dependency can set its own runtime; set it on every target you link.
- **Trusting the preset name.** Check the build cache, the imports, the installer's copy by hash, and the first log line.
- **Your user name in the DLL.** The default PDB path includes your folders. Link with `/PDBALTPATH:%_PDB%`.
- **One version number for two builds.** Bump the version before anything leaves your PC.
- **`08` in C.** Pass a computed integer, not the minor version's text.
- **Shipping edited copies of the game's files.** Ship patches tied to the original's hash.
- **A moved block of game code.** It becomes the game's own text inside your patch. Check for long runs of the game's lines.
- **Patching whatever file is there.** Apply a patch only to the exact original, and refuse anything else before writing.
- **Writing in place.** Write beside, flush, rename over, read back, and roll back everything on any failure.
- **An uninstaller that lives in the download.** Copy it somewhere permanent and remove its download mark.
- **Your installer on your development folder.** Refuse a folder that is a git repository.
- **A game update that leaves your DLL running against the game's scripts.** Detect it at start and tell the player to run the installer again.
- **Testing the installer on your real game.** Use stand-in folders with the store's files, and compare hashes.
- **Claiming store support you have not seen.** Stand-ins prove the installer's logic, not the store. Say what is not yet confirmed.
- **Changing graphics settings during play.** Lower them once, on a first install, in the main menu.
- **Rewriting history to hide an email address.** Force-pushed commits stay reachable. Set up email privacy first; if an address has already leaked, start a fresh repository.
- **Publishing a draft before pushing.** The tag lands on the old commit. Push, then publish with `--target`.
- **Perks for donors.** Keep every download and feature free.

## Checklist

- [ ] The player build is a build option, not a setting; the first log line names the build and the version.
- [ ] `dumpbin /dependents` shows no debug runtime and no VC++ Redistributable DLLs (or you ship the Redistributable).
- [ ] The DLL in the installer matches the checked build by hash.
- [ ] `/PDBALTPATH:%_PDB%` is set; no local paths, names or private notes in strings.
- [ ] The version is bumped and written in one place only.
- [ ] No game file ships; every change to a game file is a patch with the original's and the result's hashes.
- [ ] The export checks pass: no game files, no long runs of game lines, no private patterns, no broken links.
- [ ] The installer finds every supported store, refuses unknown game versions, backs up, rolls back and uninstalls cleanly.
- [ ] The installer refuses your development folder and a running game.
- [ ] The mod detects restored game files at start and tells the player what to do.
- [ ] The installer test passes on stand-in folders for every store.
- [ ] The logs collector makes one zip with no personal files.
- [ ] You played the player build, installed by the new installer.
- [ ] Commits use the no-reply address; the repository's activity view shows no force push over private data.
- [ ] One public commit for this version; README edits made on GitHub copied back first.
- [ ] Draft release reviewed; both repositories pushed; published with `--target`; the checksum matches.
- [ ] The changelog and release notes use Added / Changed / Fixed, with a controls table and the update instruction.
- [ ] MIT (or your choice) for your code, third-party license texts included, the disclaimer on the README and the release page.
- [ ] Donations, if any, unlock nothing.

## Further reading

- BunkerVR's public repository: [github.com/EdittheWall/BunkerVR](https://github.com/EdittheWall/BunkerVR) (`docs/building.md`, `installer/`, `tools/BunkerVRPatch.cs`, `tools/install_dev.ps1`)
- Microsoft: [/MD, /MT, /LD (Use runtime library)](https://learn.microsoft.com/en-us/cpp/build/reference/md-mt-ld-use-run-time-library)
- Microsoft: [Determine which DLLs to redistribute](https://learn.microsoft.com/en-us/cpp/windows/determining-which-dlls-to-redistribute)
- Microsoft: [DUMPBIN /DEPENDENTS](https://learn.microsoft.com/en-us/cpp/build/reference/dependents)
- Microsoft: [/PDBALTPATH (Use alternate PDB path)](https://learn.microsoft.com/en-us/cpp/build/reference/pdbaltpath-use-alternate-pdb-path)
- CMake: [CMAKE_MSVC_RUNTIME_LIBRARY](https://cmake.org/cmake/help/latest/variable/CMAKE_MSVC_RUNTIME_LIBRARY.html) and [policy CMP0091](https://cmake.org/cmake/help/latest/policy/CMP0091.html)
- Microsoft: [MoveFileExW](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw)
- Microsoft: [Windows Installer properties for the Uninstall registry key](https://learn.microsoft.com/en-us/windows/win32/msi/uninstall-registry-key)
- Microsoft: [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- Steam Support: [Verify Integrity of Game Files](https://help.steampowered.com/en/faqs/view/0C48-FCBD-DA71-93EB)
- Epic Games Store Support: [How do I verify game files in the Epic Games Launcher?](https://www.epicgames.com/help/en-US/c-Category_EpicGamesStore/c-EpicGamesStore_LauncherSupport/how-do-i-verify-game-files-in-the-epic-games-launcher-a000084923)
- GOG Support: [My game data is corrupt. How can I repair my game?](https://support.gog.com/hc/en-us/articles/360003930017-My-game-data-is-corrupt-How-can-I-repair-my-game)
- GitHub Docs: [Managing releases in a repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- GitHub CLI: [gh release create](https://cli.github.com/manual/gh_release_create) and [gh release edit](https://cli.github.com/manual/gh_release_edit)
- GitHub Changelog: [Releases now expose digests for release assets](https://github.blog/changelog/2025-06-03-releases-now-expose-digests-for-release-assets/)
- GitHub Docs: [Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)
- GitHub Docs: [Blocking command line pushes that expose your personal email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address)
- GitHub Docs: [Using the activity view to see changes to a repository](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/using-the-activity-view-to-see-changes-to-a-repository)
- GitHub Docs: [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- GitHub Docs: [Displaying a sponsor button in your repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/displaying-a-sponsor-button-in-your-repository)
- [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)
- [choosealicense.com: MIT License](https://choosealicense.com/licenses/mit/)
- Nexus Mods: [Donation options and guidelines](https://help.nexusmods.com/article/77-donation-options-guidelines)
- Road to VR: [Take-Two's DMCA notice to Luke Ross](https://roadtovr.com/luke-ross-vr-mods-gta-red-dead-take-two-dmca-notice/)
