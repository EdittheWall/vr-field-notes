# 01. Choosing a game

This chapter helps you judge a flat PC game before you spend months on it. A stereo picture in a headset can take a
weekend; a port where every mechanic is done by hand takes months of steady work. Which one you end up with depends
more on the game than on you. The questions below decide whether you can get code into the game at all, whether you
can reach its gameplay code, whether your work survives the next game update, and whether you can share the result
without legal trouble. The chapter ends with a scoring sheet you can fill in for any candidate.

## What a VR port asks of a game

Every PC VR mod does some part of the same four jobs:

1. **Get code into the game.** A DLL the game loads, and hooks (redirections of the game's functions into your own
   code) on the functions that matter (chapter [02](02-getting-into-the-game.md)).
2. **Render an image for each eye from the game's camera** at the headset's frame rate, with the head's tracked pose
   added, and put the game's interface somewhere readable (chapter [03](03-the-picture-in-the-headset.md)).
3. **Replace the mouse and keyboard** with tracked controllers: walking, turning, triggering the game's actions
   (chapter [04](04-input-and-movement.md)).
4. **Rebuild the mechanics for hands:** picking things up, opening doors, aiming, reloading, climbing (chapters
   [06](06-body-and-hands.md) and [07](07-mechanics-by-hand.md)).

The first three jobs look much the same from game to game. The fourth is where projects stall, and how hard it is
depends almost entirely on how the game is built.

Decide early which level of conversion you are aiming for:

| Level | What the player gets | What you have to reach in the game |
|---|---|---|
| Stereo screen | A 3D picture on a virtual screen, gamepad play | The frame and the camera |
| Head tracked | Look around in 3D, gamepad or mouse for everything else | The camera's pose, the projection, the interface |
| Motion controls | Aim and point with controllers; actions still on buttons | The input path, the aim direction |
| Full port | A body and hands; every mechanic done by hand | The gameplay code itself |

BunkerVR is a full port: the revolver is reloaded one round at a time, the shotgun is pumped by hand, the wrench is
cranked, and ladders are climbed hand over hand. That level is only realistic when you can reach the gameplay code,
which is the second question below.

> **In BunkerVR:** the mod has two halves. **The DLL**, about 37,000 lines of C++, handles the headset, the eye
> images, the controllers and the menus in the room. **The scripts**, about 47,000 lines of the mod's own AngelScript
> spread over the game's own script files and a few files of the mod's, rebuild the player's body, hands and every
> item. One rule divides the work between them: the DLL measures and draws, and the scripts decide.

## Question 1: Can you get in?

### A DLL the game loads from its own folder

When a Windows program asks for a DLL by name only, Windows searches a list of places in order, and the folder the
program was started from comes before the system folder (see Microsoft's page on the DLL search order under
[Further reading](#further-reading)). A file with the right name placed next to the game's exe is loaded in place of
the real one. That file is a **proxy DLL**: it passes every call on to the real DLL in the system folder and runs your
code as well. Chapter [02](02-getting-into-the-game.md) shows how to build one.

Three things decide whether this works for a given game:

- **The game, or one of the DLLs it ships, must ask for a DLL by name that isn't already in the game's folder.**
  Common names are `version.dll`, `winmm.dll`, `dinput8.dll` and `dxgi.dll`.
- **The name must not be a "known DLL".** Windows keeps a list of them in the registry
  (`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs`). Names on the list always load
  from the system folder, so a proxy with one of those names is never used. `kernel32.dll` and `user32.dll` are on
  it; `version.dll`, `winmm.dll`, `dinput8.dll` and `dxgi.dll` are not, on current Windows.
- **The request must search the game's folder.** A program can load a DLL with flags that search only the system
  folder (`LoadLibraryEx` with `LOAD_LIBRARY_SEARCH_SYSTEM32`), and a DLL with the same name that is already loaded
  is reused without any search. Neither case ever sees a proxy.

How to check a candidate in ten minutes:

- Run [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) with a filter on the
  game's process name and on paths ending in `.dll`, then start the game. Every `NAME NOT FOUND` result inside the
  game's own folder is a DLL that Windows looked for there first, and each one is a candidate proxy name.
- Or list the exe's imports with `dumpbin /imports` (it comes with Visual Studio) or the
  [Dependencies](https://github.com/lucasg/Dependencies) tool. Look at the imports of the DLLs the game ships too,
  because the request can come from one of them.

| Name | Usually loaded by | Notes |
|---|---|---|
| `version.dll` | Many programs and libraries, for file version information | Small: 17 exports. A good first choice. |
| `winmm.dll` | Games that use the multimedia timer or old audio calls | Many exports to forward. |
| `dinput8.dll` | Games that use DirectInput 8 for input | Few exports; a classic mod-loader name. |
| `dxgi.dll` | Direct3D 10, 11 and 12 games | Shared with graphics tools such as ReShade: expect conflicts. |
| `d3d9.dll`, `d3d11.dll` | Direct3D games of that version | The same conflict risk as `dxgi.dll`. |

If no name works, the fallback is a small launcher that starts the game and injects the DLL. It is less friendly for
players: they have to start the game from your launcher instead of from their store, and antivirus programs look
harder at injectors. A proxy that loads when the game starts from Steam, Epic or GOG as usual is worth some effort to
find.

> **In BunkerVR:** the game's exe imports `SDL2.dll`, and SDL2 imports `version.dll`. The game's folder has no
> `version.dll`, so the mod is a `version.dll` placed next to the exe. It passes all 17 of the real DLL's functions on
> to the copy in `System32`, then starts the mod. Players start the game from their store's launcher as before.

### The graphics API

The mod has to hand the headset an image for each eye, and OpenXR (the standard API for PC VR headsets) accepts images
from a fixed set of graphics APIs, each through its own OpenXR extension. The images go into **swapchains**: small
rings of textures that the OpenXR runtime (the headset's software, such as SteamVR or the Meta runtime) creates in your
graphics API for you to draw or copy into.

| Game's API | OpenXR extension | What to expect |
|---|---|---|
| OpenGL | `XR_KHR_opengl_enable` | The swapchain images are ordinary OpenGL textures, so the game's frame can be copied straight into them. Watch the rules about which context and thread make the calls. |
| Direct3D 11 | `XR_KHR_D3D11_enable` | The most common case in PC games, and the best covered by existing tools and examples. |
| Direct3D 12 | `XR_KHR_D3D12_enable` | Works, with more to manage: command queues, resource states, fences. |
| Vulkan | `XR_KHR_vulkan_enable2` | Works; a Vulkan layer is a clean way in. |
| Direct3D 9 and older | none | Each eye has to be copied into a texture of an API that OpenXR accepts. More work, more latency. |

The API matters less than the way the game builds its frame. Open a frame in [RenderDoc](https://renderdoc.org/) and
look for:

- **One main camera pass** that you can run twice, once per eye. Games that draw the world in several passes from
  different cameras, or bake the camera into many places, are harder.
- **The interface drawn separately** from the world. If menus, hints and the HUD are painted over the 3D picture, you
  need to catch them in a texture of their own so you can show them on a **panel**: a flat rectangle placed in the
  room.
- **Screen-space effects** (blur, film grain, lens dirt, vignettes) that will look wrong or make players sick in a
  headset. Note them now; you will want to turn some of them off.

> **In BunkerVR:** the game draws with OpenGL through SDL2, so the eye images are ordinary OpenGL textures that the mod
> copies into the headset's swapchains through `XR_KHR_opengl_enable`. The engine draws the world through one "draw a
> viewport" function, which the mod runs twice per frame, once per eye. The game's interface is drawn into a texture
> of its own and shown on a panel in the room.

### 64-bit, DRM wrappers and anti-cheat

- **64-bit or 32-bit.** Most current games are 64-bit. If yours is 32-bit, check early that the OpenXR runtimes your
  players use can load into a 32-bit process, before you build on it.
- **DRM wrappers.** Some store builds wrap the exe so that its code is encrypted on disk and unpacked when the game
  starts. Steam's wrapper adds a section named `.bind` to the exe. A wrapped exe can still be hooked at run time,
  after it has unpacked itself, but you can't search the file on disk for code, and the wrapper may change with each
  store update.
- **Anti-cheat and online play.** Anti-cheat systems treat injected DLLs as cheats. Leave multiplayer games with
  anti-cheat alone: players can lose their accounts.

> **In BunkerVR:** the Bunker is a 64-bit, single-player game, and neither of its two exes has a DRM wrapper: the code
> is plain, both on disk and in memory.

## Question 2: Is the gameplay reachable?

This question decides the size of the project. In a full port, the player's body, every item and every interaction
change, and where that code lives decides how you can change it:

| Where the gameplay lives | How you reach it | Relative effort |
|---|---|---|
| Text scripts shipped with the game (AngelScript, Lua, Squirrel, others) | Edit the scripts; add your own functions to the script engine | Lowest |
| An official modding SDK or editor | The SDK's own APIs | Low to medium |
| Unreal Engine | [UEVR](https://github.com/praydog/UEVR) for the picture and input; [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) or UEVR plugins for gameplay | Medium |
| Unity | [UUVR](https://github.com/Raicuparta/uuvr), [BepInEx](https://github.com/BepInEx/BepInEx) or [MelonLoader](https://github.com/LavaGang/MelonLoader) with [Harmony](https://github.com/pardeike/Harmony) patches in C# | Medium |
| Compiled C++ only | Find each gameplay function in the exe, hook it, rebuild the game's classes by hand | Several times the work of a scripted game |

Scripts help in ways that add up over a whole project:

- **You write VR behavior in the game's own language,** with the game's own functions for physics, entities,
  animation, sound and saving. A door that you open by hand is still the game's door, with its sounds, its lock and
  its save state.
- **Your changes sit next to the game code they change,** so you can follow the game's own logic for each job
  instead of guessing at it from the outside.
- **Scripts reload without restarting the game,** in engines that support it. Trying a change in seconds instead of
  minutes adds up over thousands of changes.
- **A game update breaks fewer of your hooks,** because most of your work isn't tied to the exe's machine code.

Signs that a game's gameplay is reachable:

- Script files in the game folder (`.lua`, `.as`, `.nut`, `.hps` and the like), readable as text.
- A file listing the script API, a developer console, a debug menu, or a modding wiki.
- Editors shipped with the game, or Steam Workshop support.
- Community mods that change behavior, not only textures and models.

> **In BunkerVR:** the Bunker runs on HPL3, Frictional Games' engine. Its gameplay ships as AngelScript text: close
> to 300 script files for the player, items, menus and effects, plus a script for each level. The player's movement,
> the player's states (holding an item, aiming, interacting with a door) and every item are scripts. The game ships a
> list of its script API, and Frictional's level, model and material editors sit in the game's folder next to a Steam
> Workshop uploader. AngelScript also lets the host program register native functions for scripts to call, so the
> mod adds its own (chapter [05](05-talking-to-the-game.md)).

### Source code and fan ports

Open-source games, official source releases and fan-made PC ports are the easiest way in: with the source you change
the renderer and the input directly instead of hooking them. Look for VR code already in the project before you write
any; some ports carry an experimental OpenXR mode that nobody has tried in a headset. Run it as it is and read its log
first. Check two more things: a port's own updater can replace your modified exe, and a port built for gamepads may
use buttons that motion controllers do not have (shoulder buttons to change pages), so its menus need a pointer and a
panel that stays still in the room.

### Same engine, more games

Code written for one game carries over to other games on the same engine. A second game on the same engine can reuse
the camera hooks, the stereo drawing, the interface capture, the bridge to the scripts and much of the body code. A
game on a different engine reuses the method, the testing tools and the lessons, but little of the code. If you plan
to make more than one VR mod, give extra points to an engine that several good games share.

Across engines, more carries over than it seems: the test runtime (add swapchains for the next game's graphics API),
the core of the test harness, the motion recorder and its reader, the in-headset test list, the watcher and the logs
collector, the helper that presses keys by keyboard layout, the OpenXR session, swapchain and recovery code (only the
graphics binding changes), the pattern finder and import hooks, the exact-version patch format and installer, the
public export with its comment checks, and the notes templates. Lift each piece into a kit with its own tests when you
choose the next game, not before: finish the current mod first.

## Question 3: Is the exe stable?

Hooks on the game's own functions find them by **byte patterns**: short runs of a function's machine-code bytes,
searched for in the running game (chapter [02](02-getting-into-the-game.md)). A pattern holds as long as the
compiler produces the same bytes for that function, and any game update can break some of them.

Things to check:

- **Update history.** How often has the exe changed in the last year? A game in early access or active development
  will break your hooks every few weeks. A game whose updates have slowed to a trickle is a better base.
- **Store builds.** Steam, Epic and GOG may ship different exes. Compare them by SHA-256 hash (`Get-FileHash` in
  PowerShell). Some Steam installs also include a second exe that doesn't use Steam's library, and it may be the same
  file the other stores sell.
- **Your plan for an update.** You will need patterns that turn their feature off when they no longer match, script
  patches that refuse to apply to a changed file, and a way to tell players what happened. The next chapters cover
  each of these.

Before you choose, take a quick look at each exe. This PowerShell script prints the machine type, the sections (a
`.bind` section means Steam's DRM wrapper; `code` marks executable ones) and the hash:

```powershell
# PeInfo.ps1 -Exe <path>: machine type, sections and SHA-256 hash of an exe or DLL.
param([string]$Exe)
$Exe = (Resolve-Path $Exe).Path                      # .NET does not follow PowerShell's current folder
$b = [IO.File]::ReadAllBytes($Exe)
$pe = [BitConverter]::ToInt32($b, 0x3C)              # e_lfanew: where the "PE\0\0" signature starts
$machine = [BitConverter]::ToUInt16($b, $pe + 4)
$sections = [BitConverter]::ToUInt16($b, $pe + 6)
$optSize = [BitConverter]::ToUInt16($b, $pe + 20)    # size of the optional header
switch ($machine) { 0x8664 { '64-bit (x64)' } 0x14C { '32-bit (x86)' } default { 'machine 0x{0:X}' -f $machine } }
$table = $pe + 24 + $optSize                         # the section table: 40 bytes per section
for ($s = 0; $s -lt $sections; $s++) {
    $h = $table + $s * 40
    $name = [Text.Encoding]::ASCII.GetString($b, $h, 8).TrimEnd([char]0)
    $flags = [BitConverter]::ToUInt32($b, $h + 36)
    $code = if ($flags -band 0x20000000) { 'code' } else { '' }   # IMAGE_SCN_MEM_EXECUTE
    '{0,-8} {1}' -f $name, $code
}
(Get-FileHash $Exe -Algorithm SHA256).Hash
```

Run it on each store's exe and on any second exe in the folder. Matching hashes mean one set of patterns covers both.

> **In BunkerVR:** the Bunker's exe did not change during the mod's development, so its byte patterns held. The Steam
> folder also holds `AmnesiaTheBunker_NoSteam.exe`, and its SHA-256 hash matches the one published for the Epic and
> GOG releases' exe: it is the same file. That meant Epic and GOG support could be built and tested on a Steam copy.
> Of the mod's 26 byte patterns, 22 matched exactly once in both exes; the other four needed a second pattern or
> more wildcards for the no-Steam exe. BunkerVR 2.11 "Visual Improvement" added that support. At its release, no
> player had yet confirmed it on their own Epic or GOG copy.

## Question 4: Is there demand?

A VR mod is a lot of work to do for an empty room. Signs that players want one:

- **The game's own forums.** Search the Steam discussions for "VR". Threads asking for VR, months or years old, are
  the clearest signal.
- **Mod directories.** [UnflatVR](https://unflatvr.com/) lists over a thousand VR mods for flat games at the time of
  writing, with grades, install guides and review videos. If your game has no VR mod listed there, or only a weak
  one, there is room for yours.
- **The Flat2VR community.** The [Flat2VR Discord](https://www.flat2vr.com/) is where VR modders and players meet, and
  VR-mod channels on YouTube show which games people want.
- **Genre fit.** First-person games with slow pacing and physical objects (horror, immersive sims, exploration) gain
  the most from hands in VR. Fast third-person action, strategy, and games built around a mouse cursor gain less and
  need more redesign.

Search GitHub, UnflatVR and the Flat2VR Discord for existing VR projects for the game. If one exists, read its README
to see what it offers, then decide whether you can do something clearly better. Never copy code from another mod
unless its license allows it in yours: GPL-licensed code can't go into an MIT-licensed mod without putting the whole
mod under the GPL.

> **In BunkerVR:** before the mod existed, seven threads on the game's Steam forum had asked for VR or for a 6DoF
> mode (head tracking of both position and rotation, "six degrees of freedom"). The game is first-person horror built
> around physical items (a revolver, a shotgun, a lighter, a wrench, fuel cans, keys and fuses), which is close to
> ideal for hands.

## Question 5: The studio, money and the law

This section is practical experience, not legal advice. When in doubt, ask a lawyer where you live.

### The studio's stance

Look at how the studio treats mods:

- Does it ship editors, a modding SDK or Workshop support?
- Does it run or support mod contests?
- Has it ever sent takedowns to mods? What kind, and why?
- Does its license (EULA) say anything about mods and about redistributing the game's files?

A studio that ships its tools and celebrates mods is a safer partner than one that has never said a word.

> **In BunkerVR:** Frictional Games ships its editors with the game, runs mod jams for its HPL engines (the Frictional
> Mod Jam 2026 among them), and released the source code of Amnesia: The Dark Descent under GPL-3.0.

### Money

The clearest precedents in VR modding involve one modder. In July 2022, Take-Two sent a DMCA notice over Luke Ross's
VR mods for GTA V, Red Dead Redemption 2 and Mafia: Definitive Edition, and he took them down. He distributed his mods
through Patreon, to paying supporters. In January 2026, CD Projekt had his Cyberpunk 2077 VR mod taken down, and that
dispute turned on the Patreon paywall, which the studio's fan content guidelines forbid. Whatever the merits of each
case, money tied to access is what puts a mod of someone else's game in a publisher's sights. Mod sites draw the same
line: Nexus Mods' donation rules forbid paywalled mods and early access for paying supporters.

The safe rule:

- **The mod is free, for everyone, always.** No paid builds, no early access for supporters, no features locked
  behind a tip.
- **Donations are fine when they buy nothing.** A Ko-fi or similar link that says "thank you", with no perks.
- **Don't sell anything that contains the game's content.**

> **In BunkerVR:** the mod is free and MIT-licensed. Its README links a Ko-fi page for donations only and says that
> nothing is locked behind a tip. Ko-fi's memberships and shop stay off.

### The game's files

Most EULAs forbid redistributing the game's files, and a mod that edits scripts is tempted to ship edited copies of
them. Don't. Ship **patches** instead: files that hold only your own lines plus instructions on where they go. The
installer applies them on the player's PC to the files the player already owns, and only when those files are the
exact version the patch was made for. Chapter [05](05-talking-to-the-game.md) describes such a format, and chapter
[11](11-shipping-a-mod.md) the installer that applies it.

Keep the same rule in your public repository: no game files, no game assets, no extracted text. If you keep the
game's original files for your own work (you will need them to make patches), keep them in a private branch or a
private repository.

> **In BunkerVR:** the public repository holds no file from the game. Its `patches` folder holds about 90 patches,
> each with SHA-256 fingerprints of the exact game file it applies to and of the result. Setup applies them on the
> player's PC, and when a file is a different version it refuses and changes nothing.

### A clear disclaimer

Say plainly what the mod is and isn't, on the front page of the repository and on the release page. A template:

```text
<Mod name> is a free fan project. It is not affiliated with, endorsed by or sponsored by <Studio>.
<Game> and everything in it belong to <Studio>. You need your own copy of the game,
and the mod is not for sale.
```

Call the mod "unofficial" in its title or tagline. Don't use the studio's logo as your own, and never hide the game's
own logos and credits inside the game.

## Question 6: What does the scope really mean?

A full port means every mechanic the game has, done by hand, in every level. Before you commit, play the game flat
from start to finish with a notebook and list:

- **Every interaction:** each item, each kind of door, drawer, lever, valve, lock, ladder, switch and puzzle.
- **Every forced camera moment:** knockdowns, deaths, cutscenes, scripted slides and turns, camera shakes. Each one
  can make players sick in a headset and needs a plan (chapter [08](08-comfort.md)).
- **Every screen:** menus, inventory, map, notes, the HUD, subtitles, hints.
- **Every place the game assumes a mouse:** aiming, dragging, rotating objects, menus.

Then count. Each distinct mechanic becomes a small project of its own: study how the game does it flat, design the
hand version, build it, give it a test station, try it in the headset, and polish it. Items that do the same job
share work: if the game has five kinds of key, they should all turn the same way.

> **In BunkerVR:** the list ran to dozens of mechanics: a revolver reloaded round by round, a pump shotgun, grenades
> with a pin pulled by the other hand, throwing anything, doors, drawers, levers, wheels and hatches moved by hand,
> keys, fuses and combination locks, a wrench, two-handed bolt cutters, fuel poured from a can, a lighter, a watch to
> wind, a gas mask pulled over the face, a bandage wrapped around the forearm, a medkit, holsters on the body, ladders
> and ledges climbed hand over hand, and knockdowns, deaths and cutscenes made comfortable. The mod went from nothing
> to a full-game port in about two months. The first public release, 2.09 "Stand-To", came partway through, and
> 2.10 "Steady Hands" and 2.11 "Visual Improvement" followed.

If the list is too long for the time you have, choose a smaller target on purpose: a lower level of conversion from
the table at the top of this chapter, or a full port that ships with fewer mechanics that all work. A mod where half
the items work by hand and the other half still need a mouse feels broken. A mod with fewer, finished features feels
solid.

## Why the Bunker was a good candidate

Put together, the Bunker answered almost every question well:

- **Getting in:** SDL2 asks for `version.dll`, which isn't a known DLL; no DRM wrapper; 64-bit.
- **The picture:** OpenGL, which OpenXR accepts directly; one function draws the world, so it can run once per eye;
  the interface can be caught separately.
- **The gameplay:** AngelScript text for the player, the items and the levels, with the API listed, and a script
  engine that accepts native functions from the host program.
- **Stability:** an exe that did not change during development, and a single exe shared by the Epic and GOG releases.
- **Demand and fit:** repeated requests on the game's forum; first-person horror with physical items.
- **The studio:** a long record of supporting mods.
- **Scope:** a known, finite list of mechanics, though a long one.

## A scoring sheet

Score each row from 0 to 3. Gameplay reach counts twice, because it decides the size of the project more than
anything else. The last column shows how the Bunker scored.

| Criterion | 0 | 1 | 2 | 3 | The Bunker |
|---|---|---|---|---|---|
| Entry point | No proxy name works; injection only | A proxy name, but shared with common tools | A free proxy name, found with Process Monitor | A free proxy name that loads before the game's own code runs | 3 |
| Graphics API and frame | D3D9 or older, world and UI mixed | D3D12 or Vulkan, complex frame | D3D11 or OpenGL, UI drawn over the world | D3D11 or OpenGL, one world pass, UI separable | 3 |
| Gameplay reach (x2) | Compiled C++ only | Unreal or Unity with universal tools | Official SDK or partial scripting | Gameplay in text scripts with a host API | 3 x 2 |
| Exe stability | Early access, frequent updates | Updates every few months | Rare updates | No exe update for a long time | 3 |
| Store builds | Different exes per store, with DRM wrappers | Different exes, no wrappers | Two exes, patterns mostly shared | One exe, or byte-identical across stores | 2 |
| Demand | Nobody asked | A few requests | Forum threads asking for VR | Many requests, no good VR mod yet | 3 |
| Genre fit | Cursor-driven or fast third-person | Mixed | First-person with some physical play | First-person, slow, physical objects | 3 |
| Studio stance | Takedowns of free mods | Silent | Tolerates mods | Ships tools, runs mod contests | 3 |
| Scope | Huge, many systems | Large | Medium | Compact, known list of mechanics | 2 |

The maximum is 30, and the Bunker scored 28. A game below about 15 will be a long fight, so be sure you want it.
Between 15 and 22, look hard at the lowest rows: a single zero (no entry point, anti-cheat, a studio that sends
takedowns) can rule a game out on its own. Above 22, start building.

## Pitfalls

- **Choosing by love alone.** A favorite game with compiled-only gameplay and a hostile publisher costs years. Score
  it first, then decide with open eyes.
- **Skipping the second exe.** The no-Steam exe or another store's build often differs in a few functions. Hash every
  exe you mean to support and count your patterns in each before you build.
- **Promising a full port before listing the mechanics.** Play the game through with a notebook first; the list is
  always longer than you remember.
- **Shipping edited copies of the game's files.** Ship patches that hold only your lines and check the exact version
  by fingerprint.
- **Tying money to access.** No paid builds, no supporter-only early access, no perks for donations.
- **Copying another mod's code.** Read other projects' READMEs for ideas; take code only when its license allows it
  in yours.
- **Picking a proxy name another tool uses.** Graphics injectors and overlays often take `dxgi.dll` or `d3d11.dll`;
  if yours does too, players can't run both.
- **Modding a game with anti-cheat.** Players can lose their accounts. Leave it alone.

## Checklist

- [ ] Process Monitor shows at least one DLL the game looks for in its own folder, and it isn't a known DLL.
- [ ] The graphics API has an OpenXR binding, or you have a plan to copy each eye into one that does.
- [ ] A RenderDoc capture shows how the world and the interface are drawn.
- [ ] The exe is 64-bit (or you have checked 32-bit runtime support), with no DRM wrapper or a plan for one.
- [ ] You know where the gameplay lives: scripts, an SDK, Unreal or Unity, or compiled code.
- [ ] Every store's exe has been hashed and compared.
- [ ] The game's update history is known, and you have a plan for the next update.
- [ ] Players have asked for VR for this game.
- [ ] You have searched for existing VR mods of the game and read their READMEs.
- [ ] You know the studio's record with mods and what its EULA says about its files.
- [ ] The mod will be free, with donations buying nothing.
- [ ] Your distribution plan ships patches, never the game's files.
- [ ] A disclaimer is written for the README and the release page.
- [ ] Every mechanic, forced camera moment and screen of the game is listed.
- [ ] The scoring sheet is filled in, and the lowest rows are understood.

## Further reading

- Microsoft: [Dynamic-link library search order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
- Microsoft Sysinternals: [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon)
- [Dependencies](https://github.com/lucasg/Dependencies), a modern Dependency Walker
- Microsoft: [PE format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format) (the headers and section
  table the script above reads)
- [RenderDoc](https://renderdoc.org/), a frame debugger for D3D11, D3D12, OpenGL and Vulkan
- Khronos: [The OpenXR specification](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html) (the graphics
  binding extensions) and the [OpenXR SDK](https://github.com/KhronosGroup/OpenXR-SDK)
- [AngelScript](https://www.angelcode.com/angelscript/), the script language HPL3 uses
- [UEVR](https://github.com/praydog/UEVR) and its [documentation](https://docs.uevr.io/), for Unreal Engine games
- [UUVR](https://github.com/Raicuparta/uuvr), a universal VR mod for Unity games
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS), [BepInEx](https://github.com/BepInEx/BepInEx),
  [MelonLoader](https://github.com/LavaGang/MelonLoader) and [Harmony](https://github.com/pardeike/Harmony)
- [Rai Pal](https://github.com/Raicuparta/rai-pal), a manager for universal game mods
- [UnflatVR](https://unflatvr.com/), a directory of VR mods for flat games
- The [Flat2VR Discord](https://www.flat2vr.com/), and [Flat2VR Studios](https://www.flat2vrstudios.com/), which
  makes official, licensed VR ports of flat games
- Road to VR: [Take-Two's 2022 takedown of Luke Ross's VR mods](https://roadtovr.com/luke-ross-vr-mods-gta-red-dead-take-two-dmca-notice/)
  and [CD Projekt's 2026 takedown of his Cyberpunk 2077 mod](https://roadtovr.com/luke-ross-cyberpunk-pc-vr-mod-dmca-takedown/)
- Nexus Mods: [donation options and guidelines](https://help.nexusmods.com/article/77-donation-options-guidelines)
- Frictional Games: [Frictional Mod Jam 2026](https://frictionalgames.com/2026-05-frictional-mod-jam-2026-what-is-reality/)
  and the [Amnesia: The Dark Descent source code](https://github.com/FrictionalGames/AmnesiaTheDarkDescent)
- BunkerVR: [the repository](https://github.com/EdittheWall/BunkerVR) and
  [how it works](https://github.com/EdittheWall/BunkerVR/blob/main/docs/how-it-works.md)
