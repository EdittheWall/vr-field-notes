# Resources

Specs, tools and places that help when making a VR mod, followed by a glossary of the terms this guide uses. Every
link here was checked when the guide was written.

## OpenXR

- [OpenXR 1.1 specification](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html): the reference for
  every call, structure and extension.
- [OpenXR overview at Khronos](https://www.khronos.org/openxr/): what OpenXR is and who supports it.
- [OpenXR SDK](https://github.com/KhronosGroup/OpenXR-SDK): the loader and headers to build against.
- [OpenXR SDK Source](https://github.com/KhronosGroup/OpenXR-SDK-Source): the loader's source, the API layer
  examples and `hello_xr`, a small complete OpenXR program.
- [OpenXR Tutorial](https://openxr-tutorial.com/): a step-by-step walk through a first OpenXR application, for
  several graphics APIs.
- [OpenXR Toolkit](https://github.com/mbucchia/OpenXR-Toolkit): an API layer with upscaling and performance overlays;
  useful for seeing how API layers sit between a game and the runtime.

## Getting into a game

- [MinHook](https://github.com/TsudaKageyu/minhook): a small x86/x64 function hooking library (BSD 2-Clause).
- [x64dbg](https://x64dbg.com/): an open-source debugger for Windows programs.
- [RenderDoc](https://renderdoc.org/): captures a frame and shows every draw call, texture and buffer. The fastest
  way to learn how a game draws.
- [Cheat Engine](https://cheatengine.org/): finds values in a running game's memory (the camera's position, the
  player's health) and what writes them.
- [AngelScript](https://www.angelcode.com/angelscript/): the scripting language Amnesia: The Bunker's gameplay is
  written in; its manual covers registering native functions.

## Universal VR injectors (for Unreal and Unity games)

- [UEVR](https://github.com/praydog/UEVR): VR for most Unreal Engine 4 and 5 games without per-game code.
- [UUVR](https://github.com/Raicuparta/uuvr): the same idea for Unity games.

Even when an injector works for your game, the work in chapters 06 to 08 (a body, mechanics by hand, comfort) is
still per game.

## Testing

- [Monado](https://monado.freedesktop.org/): an open-source OpenXR runtime. Reading its code helps when writing a
  pretend headset of your own ([10. Testing without a headset](10-testing-without-a-headset.md)).

## Media and game assets

- [ffmpeg](https://ffmpeg.org/): turns a player's bug video into frames and contact sheets
  (`-vf "fps=2,scale=480:-1,tile=4x3"`, then a closer sheet of the seconds that matter), and brightens dark game
  images for viewing (`-vf eq=gamma=1.8`). Its `ddagrab` input captures the monitor (chapter 10).
- [vgmstream](https://vgmstream.org/): decodes game sound banks ffmpeg cannot read, such as FMOD's FSB5 banks with
  Vorbis audio inside (`vgmstream-cli -s <subsong> -o out.wav bank.fsb`).

## Design

- [Meta: Locomotion, comfort and usability](https://developers.meta.com/horizon/resources/locomotion-comfort-usability/):
  comfort research and guidance for moving the player.
- [Steamworks: SteamVR](https://partner.steamgames.com/doc/features/steamvr): Valve's notes for VR games on Steam.

## Shipping and community

- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/): the Added / Changed / Fixed format BunkerVR's changelog
  follows.
- [GitHub Discussions](https://docs.github.com/en/discussions): a forum inside a repository, as this guide uses.
- [awesome-flat2vr](https://github.com/jrejaud/awesome-flat2vr): a list of flat games playable in VR and the mods
  that do it.
- [BunkerVR](https://github.com/EdittheWall/BunkerVR): the mod this guide comes from. Its `src` folder, installer
  and patch format are public under the MIT License.

## Glossary

| Term | Meaning |
|---|---|
| **6DoF** | Six degrees of freedom: position (x, y, z) and rotation (yaw, pitch, roll) tracked for the head and each hand. |
| **Action set** | OpenXR's way of describing input by meaning ("grab", "turn") rather than by button; the runtime maps each action to buttons per controller. |
| **API layer** | A DLL the OpenXR loader puts between an application and the runtime; it can watch or change every call. |
| **ASW / motion smoothing** | Reprojection by the runtime: when the game misses a frame, the runtime makes one from the last frame and the newest head pose. |
| **Blink** | A short fade to black and back, used to hide a move of the view the player didn't make. |
| **Byte pattern** | A sequence of bytes in the game's exe, with wildcards, that identifies one function so the mod can find it in any build where that code is unchanged. |
| **Composition layer** | One picture handed to the runtime in `xrEndFrame`: a projection layer (the two eye images) or a quad layer (a flat panel), which the runtime's compositor combines. |
| **Detour** | A hook that overwrites the start of a function with a jump to the mod's code; a trampoline lets the mod still call the original. |
| **Dynamic resolution** | Rendering the eyes at a lower resolution while the GPU can't keep up, and back up when it can. |
| **FOV (per eye)** | The four angles (left, right, up, down) each eye sees; usually asymmetric, so each eye needs its own projection. |
| **Eye image** | The picture rendered for one eye and handed to the runtime through that eye's swapchain. |
| **Hook** | Redirecting a function in the game so the mod's code runs before, after or instead of it. |
| **Hysteresis** | Two thresholds instead of one (for example, a grip counts as closed above 0.6 and open again only below 0.35), so a value resting near the line does not flicker between states. |
| **IK (inverse kinematics)** | Solving joint angles (shoulder, elbow, wrist) so a hand ends where the controller is. |
| **Interaction profile** | OpenXR's name for a controller type (Oculus Touch, Valve Index, the simple controller) and its buttons. |
| **IPD** | Interpupillary distance: the distance between the eyes; the runtime puts it into each eye's pose. |
| **Loader** | `openxr_loader.dll`: finds the active OpenXR runtime and forwards the application's calls to it. |
| **Mark** | A button combination the player presses when something goes wrong; it writes the same numbered line into every log and saves the eye images and the last two minutes of motion. |
| **Monitor (spectator) view** | What the PC's window shows while the headset is in use; what recordings and streams capture. |
| **Panel / quad** | A flat rectangle in the 3D room that shows a 2D picture, such as the game's menu or a cutscene. |
| **Player build** | The build players install: no developer menus, runtime libraries linked in. The developer build has the tools. |
| **Predicted display time** | The moment, given by `xrWaitFrame`, at which the frame being drawn will be shown; head and hand poses are predicted for that moment. |
| **Pretend headset** | BunkerVR's own test OpenXR runtime: it feeds scripted head and hand poses to the real game and saves each eye image on request. |
| **Proxy DLL** | A DLL named like one the game loads (`version.dll`, `dxgi.dll`), placed in the game's folder so the game loads the mod, which forwards the real functions. |
| **Recenter** | Making the player's current position and facing the new forward and center. |
| **Reference space** | An OpenXR coordinate system poses are measured in: VIEW (follows the head), LOCAL (a fixed origin the runtime chooses, usually where the head was at start or at the last view reset) or STAGE (the play area, with its origin on the floor). |
| **Replay** | An automated run of one mechanic in the real game with the pretend headset, ending in PASS or FAIL. |
| **Runtime** | The program that talks to the headset: SteamVR, the Meta (Oculus) runtime, Virtual Desktop's VDXR. |
| **Snap turn / smooth turn** | Turning by fixed steps, or continuously, with the thumbstick. |
| **Swapchain** | A ring of textures the application draws into and hands to the runtime each frame. |
| **Time constant** | How quickly a smoothed value follows its target, in seconds; each frame moves it `1 - exp(-dt / tau)` of the remaining way, so it behaves the same at any frame rate. |
| **Tripwire** | An automated search for a mistake made once before (a number used twice, a name spelled two ways), run with every check so it cannot return. |
| **Vignette** | Darkening the edges of the view while moving or turning, to reduce motion sickness. |
| **World scale** | How big the game's world feels; set from the player's real height so a door handle is where their hand expects it. |
