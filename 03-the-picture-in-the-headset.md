# 03. The picture in the headset

This chapter covers everything between "the game draws a frame" and "the player sees a steady 3D world": OpenXR from a mod's point of view, the session and its states, swapchains, the frame loop, each eye's projection, the head pose in the game's camera, drawing both eyes in one game frame, the game's interface in the room, the monitor view, and resolution. Players judge this part of a VR mod in the first ten seconds. If the depth is wrong, the picture swims or the text is blurry, nothing else in the mod gets a fair chance.

The examples use OpenGL, because Amnesia: The Bunker draws with OpenGL. Where Direct3D 11, Direct3D 12 or Vulkan work differently, the text says so.

## How a VR frame reaches the eyes

A flat game draws one image and hands it to the window. A VR game does four things every frame:

1. It asks the runtime (the VR software on the PC) when the next frame will be shown, and where the eyes will be at that moment.
2. It draws one image per eye, each from that eye's position and with that eye's own field of view, into images the runtime owns (swapchain images).
3. It hands the runtime those images, together with the pose and field of view each one was drawn with (composition layers).
4. The runtime's compositor corrects for the lenses, reprojects the images to the head's latest pose, adds its own overlays and shows the result.

A flat game can do only part of step 2: it draws one image from one camera. The mod's job is to make it do all four. The compositor does much of the hard work (lens distortion, last-moment reprojection), but only if you give it accurate poses, times and image rectangles.

## The loader and the runtime

OpenXR has two halves:

- **The loader** (`openxr_loader.dll`) is a small library that you ship with your mod or link into it. Your code calls the loader, and the loader forwards each call to the active runtime.
- **The runtime** is the VR software installed on the player's PC: SteamVR, the Meta Quest Link app (which is also the Rift's runtime), Virtual Desktop's own runtime (VDXR) and others. Each implements OpenXR in its own way.

On Windows, the loader reads the active runtime from the registry value `ActiveRuntime` under `HKEY_LOCAL_MACHINE\SOFTWARE\Khronos\OpenXR\1`. Each runtime's settings have a button that claims it ("set as active OpenXR runtime" or similar). If the environment variable `XR_RUNTIME_JSON` is set, the loader uses the runtime manifest file it names and does not look in the registry at all. An environment variable belongs to one process (and the processes it starts), so this is how you point one run of the game at a test runtime without touching the player's setup. The loader ignores the variable in a process running as administrator, so test with the game started normally.

What this means for a mod:

- **The runtime differs from player to player.** A Quest player may come in through the Meta runtime over Link, through SteamVR over Steam Link, or through Virtual Desktop's runtime. Each has its own extensions, bugs and performance. Log the runtime's name and version (`xrGetInstanceProperties`) and the headset's name (`xrGetSystemProperties`) at every start. Most runtime-specific bug reports cannot be understood without that line.
- **Not every runtime supports every graphics API.** Check the runtime's extension list with `xrEnumerateInstanceExtensionProperties` before you create the instance. If the active runtime cannot work with your game's graphics API, tell the player so in plain words.
- **Runtimes start slowly.** SteamVR started together with the game can take many seconds to answer. A Quest that is not yet connected over Link makes `xrGetSystem` return `XR_ERROR_FORM_FACTOR_UNAVAILABLE` until it is. Do not block the game's thread while you wait.

> **In BunkerVR:** connecting runs on its own thread while the game keeps going. If the headset is not ready, the mod calls `xrGetSystem` again every 2 seconds for up to 60 seconds. If no runtime answers, if the runtime does not support OpenGL games, or if no headset is ready in time, a message box tells the player which of these happened and what to do (start SteamVR or the Link app, set it as the active OpenXR runtime, turn on Link). The game then starts flat instead of failing. The rest of the setup needs the game's OpenGL context, so it runs on the game's thread once the connection is made.

## Instance, system and the graphics binding

The spec fixes the order of the setup: instance, system, view configuration, graphics requirements, session, reference spaces. The sketch below leaves out error handling and the extension check.

```cpp
// Define XR_USE_PLATFORM_WIN32 and XR_USE_GRAPHICS_API_OPENGL before including
// <openxr/openxr_platform.h>, or the OpenGL types below are missing.

// On any thread: connect and find the headset.
XrInstanceCreateInfo ci{XR_TYPE_INSTANCE_CREATE_INFO};
strcpy(ci.applicationInfo.applicationName, "MyGameVR");
ci.applicationInfo.apiVersion = XR_MAKE_VERSION(1, 0, 0);
const char* exts[] = { XR_KHR_OPENGL_ENABLE_EXTENSION_NAME };
ci.enabledExtensionCount = 1;
ci.enabledExtensionNames = exts;
xrCreateInstance(&ci, &instance);

XrSystemGetInfo si{XR_TYPE_SYSTEM_GET_INFO};
si.formFactor = XR_FORM_FACTOR_HEAD_MOUNTED_DISPLAY;
xrGetSystem(instance, &si, &systemId);          // retry on FORM_FACTOR_UNAVAILABLE

// On the game's render thread, with its GL context current:
PFN_xrGetOpenGLGraphicsRequirementsKHR getReq = nullptr;
xrGetInstanceProcAddr(instance, "xrGetOpenGLGraphicsRequirementsKHR",
                      (PFN_xrVoidFunction*)&getReq);
XrGraphicsRequirementsOpenGLKHR req{XR_TYPE_GRAPHICS_REQUIREMENTS_OPENGL_KHR};
getReq(instance, systemId, &req);               // required before xrCreateSession

XrGraphicsBindingOpenGLWin32KHR gl{XR_TYPE_GRAPHICS_BINDING_OPENGL_WIN32_KHR};
gl.hDC = wglGetCurrentDC();                     // the game's own device context
gl.hGLRC = wglGetCurrentContext();              // and its own GL context
XrSessionCreateInfo sci{XR_TYPE_SESSION_CREATE_INFO};
sci.next = &gl;
sci.systemId = systemId;
xrCreateSession(instance, &sci, &session);
```

If you skip the graphics requirements call, `xrCreateSession` fails with `XR_ERROR_GRAPHICS_REQUIREMENTS_CALL_MISSING`.

The graphics binding is the one place where the game's graphics API shows. The runtime has to share images with the game's device or context, so you bind to the game's own, not to one you create.

| API | Extension | The binding gives the runtime | Swapchain images are | Notes for a mod |
|---|---|---|---|---|
| OpenGL (Windows) | `XR_KHR_opengl_enable` | the game's `HDC` and `HGLRC` | GL texture names | The runtime uses the game's context inside session creation, the swapchain calls, `xrBeginFrame` and `xrEndFrame`; the context must not be current on another thread during those calls, so make them on the game's render thread. The runtime assumes the system's default GPU and refuses a context on another one (`XR_ERROR_GRAPHICS_DEVICE_INVALID`). Formats are GL internal formats (`GL_SRGB8_ALPHA8`, `GL_RGBA8`). |
| Direct3D 11 | `XR_KHR_D3D11_enable` | the game's `ID3D11Device` | `ID3D11Texture2D*` | The requirements call returns the LUID of the adapter the headset is on and a minimum feature level; the game's device must be on that adapter. Formats are DXGI values. |
| Direct3D 12 | `XR_KHR_D3D12_enable` | the game's `ID3D12Device` and an `ID3D12CommandQueue` | `ID3D12Resource*` | After `xrWaitSwapchainImage`, a color image is in `D3D12_RESOURCE_STATE_RENDER_TARGET`; your commands must put it back in that state before `xrReleaseSwapchainImage`. |
| Vulkan | `XR_KHR_vulkan_enable2` | instance, physical device, device, queue family and index | `VkImage` | This extension requires the instance and device to be created through the runtime (`xrCreateVulkanInstanceKHR`, `xrCreateVulkanDeviceKHR`), and a mod does not create them. The older `XR_KHR_vulkan_enable` instead lists the instance and device extensions the runtime needs; a mod can add them by hooking the game's `vkCreateInstance` and `vkCreateDevice`. |

For a Direct3D game the usual hook point is the swapchain's `Present`, and the game's device can be reached from the swapchain. For OpenGL it is the buffer swap (`SwapBuffers`, or `SDL_GL_SwapWindow` in an SDL game).

### OpenGL traps

OpenGL has no device object, so the runtime works in the game's own context or in a context shared with it. Four things went wrong in practice:

- **The runtime changes GL state.** Save the state you care about (bound framebuffers, viewport, blending, scissor, `GL_FRAMEBUFFER_SRGB`, bound textures and programs) before your own work and the runtime's calls, and restore it afterwards. Also check that the game's context is still current afterwards, and make it current again if not.
- **A GL error the game left pending can make the runtime's call fail.** SteamVR's OpenXR runtime reads `glGetError` after its own GL calls and fails on an error that was already waiting; its log for the game then shows `SXR_GL_CHECK` lines. Call `glGetError` until it returns `GL_NO_ERROR` before every OpenXR call that touches GL, and log what you removed, so the game's own errors are not blamed on the mod.
- **Clearing the errors is not always enough: retry swapchain creation.** On SteamVR's OpenGL path, creating a swapchain sometimes failed with `XR_ERROR_RUNTIME_FAILURE` while no error was waiting in the game's context. SteamVR's own log blamed an error on a GL call that cannot produce it: the error was left over from SteamVR's own earlier work. The failed call clears that error, so an immediate retry works, while a retry a second later can fail again. Retry a refused swapchain a few times at once (BunkerVR retries up to four times), and never give up on a panel for the rest of the run after one failure.
- **OpenGL counts rows from the bottom.** The OpenGL extension makes the bottom-left corner the origin of a swapchain image; Direct3D and Vulkan count from the top-left. Anything that crops, copies or places a rectangle has to agree on which end is row 0. Write the rectangle maths once and test it with an image that is not symmetric top to bottom.

> **In BunkerVR:** the mod's work at the start and end of each frame runs inside a guard. The guard records the game's GL state, clears pending errors, runs the work, restores the state, and makes the game's context current again if the runtime switched it. Measured cost: about 0.004 ms a frame for the error checks and 0.042 ms for the state guard. Both stay: the failures they prevent cost far more.

Unbind any pixel buffer before creating swapchains (`glBindBuffer(GL_PIXEL_UNPACK_BUFFER, 0)`, and the pack buffer
too), and give the game's bindings back afterwards: a runtime that fills its new images reads from a bound one. When a
pending error is the cause, SteamVR's log for the game shows `SXR_GL_CHECK: error:0x501 ... glGenTextures` and "Failed
to create opengl swapchain image", and the call returns `XR_ERROR_RUNTIME_FAILURE`, so no menu or panel ever appears.
The Meta runtime does not check, so the fault shows only on SteamVR.

## The session and its states

After `xrCreateSession`, the session moves through a series of states. The runtime announces each change with an `XR_TYPE_EVENT_DATA_SESSION_STATE_CHANGED` event, which you receive from `xrPollEvent`. Poll once per frame, before `xrWaitFrame`, and keep calling it until it reports no more events (`XR_EVENT_UNAVAILABLE`). Keep polling while the session is idle too: that is how you learn it is ready again.

| State | Meaning (from the spec) | What a mod does |
|---|---|---|
| `IDLE` | The state after `xrCreateSession`, and again after `xrEndSession` | Keep polling events; use as little as possible. |
| `READY` | The runtime is ready for the app to begin the session and start its frame loop | Call `xrBeginSession` with the stereo view configuration, start the frame loop, and switch off the game's own vsync. |
| `SYNCHRONIZED` | The frame loop is in step with the runtime, but nothing is shown | Keep the loop running and avoid heavy GPU work (`shouldRender` is false). |
| `VISIBLE` | Frames are shown, but the app gets no input (a dashboard or system menu is open) | Keep drawing; treat the controllers as idle; pause the game after a short delay. |
| `FOCUSED` | Frames are shown and the app gets input | Normal play. |
| `STOPPING` | The runtime wants the frame loop to stop (on some runtimes this is what taking the headset off does) | Stop drawing, release every key and button you are holding down for the game, call `xrEndSession`, and turn the game's vsync back on so it does not spin at hundreds of frames a second. |
| `LOSS_PENDING` | The runtime can no longer use this session (for example, the headset was unplugged) | Destroy the session and everything made with it; try to connect again later. |
| `EXITING` | The runtime wants the app to end its XR experience, usually because the player chose Quit in the runtime's menu | Destroy the session. The spec asks an app without a non-VR mode to end its process; a mod has the flat game to fall back on, but players expect Quit to quit. |

```cpp
void PollEvents() {
    for (;;) {
        XrEventDataBuffer ev{XR_TYPE_EVENT_DATA_BUFFER};   // type and next must be reset for every call
        if (xrPollEvent(instance, &ev) != XR_SUCCESS) break; // XR_EVENT_UNAVAILABLE: no more events
        if (ev.type == XR_TYPE_EVENT_DATA_SESSION_STATE_CHANGED) {
            auto* s = (XrEventDataSessionStateChanged*)&ev;
            focused = s->state == XR_SESSION_STATE_FOCUSED;
            switch (s->state) {
            case XR_SESSION_STATE_READY:        BeginSession(); SetGameVsync(false); break;
            case XR_SESSION_STATE_STOPPING:     running = false; ReleaseHeldInput();
                                                xrEndSession(session); SetGameVsync(true); break;
            case XR_SESSION_STATE_LOSS_PENDING: ScheduleReconnect(); break;
            case XR_SESSION_STATE_EXITING:      AskGameToQuit(); break;
            default: break;
            }
        } else if (ev.type == XR_TYPE_EVENT_DATA_REFERENCE_SPACE_CHANGE_PENDING) {
            auto* c = (XrEventDataReferenceSpaceChangePending*)&ev;
            if (c->referenceSpaceType == XR_REFERENCE_SPACE_TYPE_LOCAL)
                RecenterBehindBlack();           // the player used the runtime's own "reset view"
        } else if (ev.type == XR_TYPE_EVENT_DATA_INSTANCE_LOSS_PENDING) {
            ScheduleReconnect();
        }
    }
}
```

Do not count on `EXITING` arriving. In BunkerVR's tests, choosing Exit in SteamVR ended the game's process outright,
with no `EXITING` state and no message. Save settings and anything else the player changes at the moment it changes,
not at exit, so an abrupt end loses nothing.

### Headset off, dashboard up, session lost

Players take the headset off mid-game, open the SteamVR dashboard or the Meta menu, unplug a cable, or restart SteamVR while the game runs. Each of these needs a defined response:

- **Headset off or system menu open:** pause the game, as native VR games do. Do not pause on every brief loss of focus; wait a quarter of a second first.
- **Session lost:** hold the head and hands where they were, release every input the mod is holding down for the game, pause, and destroy everything you made with the runtime (swapchains, spaces, actions, session, instance). Then try to connect again every few seconds. When the new session starts, recenter behind a moment of black: the new session's room origin is not the old one.
- **Frame calls failing:** one failed `xrWaitFrame` or `xrEndFrame` is a dropped frame, not a lost session. Count consecutive failures, and treat only a long run of them, or `XR_ERROR_SESSION_LOST` or `XR_ERROR_INSTANCE_LOST`, as a loss.
- **Invalid numbers in a layer:** if any layer's pose, size or field of view is NaN or infinite, or a quaternion has zero length, the runtime rejects the whole frame (for a bad pose, with `XR_ERROR_POSE_INVALID`) and the player sees a frozen image. Check every layer before `xrEndFrame`, drop a bad one, renormalize quaternions that are slightly off unit length, and log it.

> **In BunkerVR:** the headset counts as "away" when the session has stopped, or has not had focus, for more than 250 ms; the scripts then open the game's pause menu. After a loss the mod retries every 3 seconds for up to 3 minutes, and allows at most 5 losses in one run. Failing frame calls count as a loss after 90 in a row that span at least 2 seconds. If VR cannot come back, the game continues flat and a message box tells the player. The runtime's own "Reset view" (`REFERENCE_SPACE_CHANGE_PENDING` for the local space) recenters the mod's view too, behind a moment of black. On `EXITING` the game closes through its own exit.

Check every place where the mod holds the game back for the headset, and make each one let go when VR fails.

> **In BunkerVR:** a studio card that waits for the headset held back the main menu, and a failure while it waited
> would have left the menu black for good. A failed session also stopped counting as "away", so the game did not
> pause, the runtime's Quit no longer closed it, and walking keys stayed held until the watcher released them 3 s
> later. Every hold now needs a running session, and any failure during play releases input, pauses the game and
> tells the player.

## Swapchains

A swapchain is a small ring of images that the runtime owns. Each frame you acquire one image (`xrAcquireSwapchainImage`), wait until it is free (`xrWaitSwapchainImage`), draw or copy into it, and release it (`xrReleaseSwapchainImage`). Create the eye swapchains once and keep them: recreating them is slow and, on some runtimes, unreliable.

### Size: ask, never hard-code

`xrEnumerateViewConfigurationViews` returns `recommendedImageRectWidth` and `recommendedImageRectHeight` for each eye. That size is the runtime's idea of full quality on this headset; treat it as 100%. It already includes two things:

- **Extra pixels for the lens.** The compositor's lens correction stretches the middle of the image, so the image needs more pixels than the display panel to stay sharp there.
- **The player's own resolution setting** in SteamVR or the Meta app, where the runtime has one.

> **In BunkerVR:** the Rift CV1 recommends 1344 x 1600 per eye for its 1080 x 1200 displays, about 1.24 x 1.33 times the display. For a Quest 3S on the development PC, SteamVR recommended 1868 x 1996 in one session and 2000 x 2140 in another. SteamVR picks its default resolution from the graphics card, so the same headset gets different numbers on different PCs, and the number can change. Log the recommendation at every start.

### Format and color encoding

Call `xrEnumerateSwapchainFormats` and take the first format on your own preference list that the runtime offers. The important choice is sRGB or linear:

- **Most games' final image is already gamma-encoded,** because it was made for a monitor. Copy it into an sRGB-format swapchain image **with sRGB conversion off during the copy** (`glDisable(GL_FRAMEBUFFER_SRGB)`), so the stored bytes are the game's bytes. The runtime reads the image as sRGB, which matches.
- **Choose the blending space on purpose** when you blend new things into the image (a panel, a vignette). With conversion on, OpenGL blends in linear light, which is physically correct. With it off, it blends the encoded values, which makes soft edges and fades come out darker.
- **Copy both eyes the same way.** Drivers differ in how they treat a draw or a copy into an sRGB image, so two eyes that reach their swapchains by different routes can end up at different brightness.

> **In BunkerVR:** the mod picks `GL_SRGB8_ALPHA8` when the runtime offers it, and `GL_RGBA8` otherwise. Two players, one on the Meta runtime with an AMD card and one on Virtual Desktop's runtime, reported one eye brighter than the other. At the time, on every runtime but SteamVR, the right eye was drawn straight into the headset's sRGB image while the left eye went through an extra copy. Since release 2.10 both eyes take the same route on every runtime (first into a plain texture of the mod's, then copied across). That is expected to fix it; at the time of writing, no affected player has confirmed it.

### The game's final color pass

Many engines apply the player's gamma, brightness and contrast in the very last step, while drawing the finished frame into the window. If you take the eye images from an earlier render target (and you will; see below), that step has not happened yet. Apply the same correction yourself when you copy into the swapchain, or the player's Gamma setting does nothing in the headset. The monitor view needs it too.

### imageRect

Each projection view you pass to `xrEndFrame` names a swapchain and an `imageRect`: the part of the image that holds that eye's view. This lets you draw into part of a larger image and tell the runtime which part. The spec's page on `XrSwapchainSubImage` gives two warnings:

- **The rectangle's origin depends on the graphics API.** For OpenGL it is the image's bottom-left corner; for Direct3D and Vulkan, the top-left.
- **The compositor may bleed in pixels from outside the rectangle,** for example through mipmapping. Keep a clean border around it.

If you are unsure whether every runtime gets the origin right, center the rectangle vertically in the image. Then both conventions name the same rows.

## The frame loop

Each headset frame is a fixed sequence of calls: `xrWaitFrame` (wait for the runtime's go-ahead), `xrBeginFrame`, the drawing, then `xrEndFrame` with the finished layers. A mod hooks this onto the game's own frame:

```cpp
static XrView views[2] = {{XR_TYPE_VIEW}, {XR_TYPE_VIEW}};  // type must be set for xrLocateViews

// Hooked at the game's swap: finish the frame the game has drawn, then start the next.
void OnGameSwap() {
    EndHeadsetFrame();                               // xrEndFrame with the eye images and panels
    BeginHeadsetFrame();
}

void BeginHeadsetFrame() {
    PollEvents();
    if (!running) return;
    XrFrameState fs{XR_TYPE_FRAME_STATE};
    if (XR_FAILED(xrWaitFrame(session, nullptr, &fs))) { FrameCallFailed(); return; }
    if (XR_FAILED(xrBeginFrame(session, nullptr)))   { FrameCallFailed(); return; }
    displayTime  = fs.predictedDisplayTime;          // when this frame will be on the displays
    shouldRender = fs.shouldRender;

    XrViewLocateInfo li{XR_TYPE_VIEW_LOCATE_INFO};
    li.viewConfigurationType = XR_VIEW_CONFIGURATION_TYPE_PRIMARY_STEREO;
    li.displayTime = displayTime;
    li.space = roomSpace;
    XrViewState vs{XR_TYPE_VIEW_STATE};
    uint32_t n = 0;
    xrLocateViews(session, &li, &vs, 2, &n, views);  // each eye: pose and fov
    posesValid = (vs.viewStateFlags & XR_VIEW_STATE_POSITION_VALID_BIT) &&
                 (vs.viewStateFlags & XR_VIEW_STATE_ORIENTATION_VALID_BIT);  // if not, keep the last pose
    LocateHandsAt(displayTime);                      // the same moment for the controllers
    frameOpen = true;
}
```

The points that matter:

- **`xrWaitFrame` paces the game.** It blocks until the runtime wants the next frame. While VR runs, the headset sets the frame rate, not the monitor.
- **Turn off the game's vsync while the headset runs.** If the game also waits for the monitor, the two waits fight and the headset stutters. Games apply vsync again from their settings (on every options apply), so check the swap interval regularly and switch it off again. A driver's forced vsync or a 60 Hz monitor can still hold the game to 60 frames a second; log the monitor's refresh rate so you can see it.
- **Locate everything for `predictedDisplayTime`.** The head, both eyes and both hands should be predicted for the same moment, before the game's logic update reads them. Waiting at the game's swap means the poses are fresh when the next update starts.
- **When `shouldRender` is false,** skip the drawing but still call `xrBeginFrame` and `xrEndFrame`, with no layers.
- **Every `xrBeginFrame` needs exactly one `xrEndFrame`.** Track an "open frame" flag, and never return early in a way that leaves a frame open.
- **Run the game's logic at the headset's rate.** A game that steps its logic at the monitor's rate (60, 120 or 144 Hz) does the wrong amount of work per headset frame. Chapter 9 covers this in [The game's logic rate](09-performance.md#the-games-logic-rate).

## Each eye's projection

A headset eye's view is asymmetric: each eye sees further outward than inward, and often further down than up. OpenXR gives the four edges as angles (`XrFovf`: `angleLeft`, `angleRight`, `angleUp`, `angleDown`, in radians, with left and down negative). Build the projection matrix from their tangents, not from one vertical field of view and an aspect ratio. This function gives the same matrix as `XrMatrix4x4f_CreateProjectionFov` in the OpenXR SDK's `xr_linear.h`:

```cpp
// Column-major projection from an OpenXR fov.
// zeroToOne: depth 0..1 (Direct3D, Vulkan); otherwise -1..1 (OpenGL).
// Vulkan's clip space also points Y down: there xr_linear.h uses h = d - u.
void ProjectionFromFov(float m[16], const XrFovf& fov, float n, float f, bool zeroToOne) {
    float l = tanf(fov.angleLeft), r = tanf(fov.angleRight);
    float d = tanf(fov.angleDown), u = tanf(fov.angleUp);
    float w = r - l, h = u - d;
    memset(m, 0, 16 * sizeof(float));
    m[0]  = 2.0f / w;
    m[5]  = 2.0f / h;
    m[8]  = (r + l) / w;          // the off-center shift across
    m[9]  = (u + d) / h;          // and up and down
    m[11] = -1.0f;
    if (zeroToOne) { m[10] = -f / (f - n);       m[14] = -(f * n) / (f - n); }
    else           { m[10] = -(f + n) / (f - n); m[14] = -(2.0f * f * n) / (f - n); }
}
```

That is the easy part. The hard part is the engine:

- **Many engines only describe a symmetric view** (a vertical field of view and an aspect ratio), and they use those two numbers in more places than the projection matrix: frustum culling, light volumes, fog, water, and rebuilding positions from the depth buffer. If you replace only the projection matrix with an off-center one, culling drops objects at one edge and lights land in the wrong place.
- **The safe first step is a covering view.** Give the game's camera a symmetric view wide enough to cover both eyes (the widest angle of either eye in each direction). Set it through the camera's own field-of-view and aspect fields, so that everything derived from them stays consistent. Then cut each eye's real, asymmetric view out of that image.
- **The cost is pixels.** A covering view draws pixels that no lens shows. Meta's tech note on asymmetric fields of view gives the numbers for a Rift: 1344 x 1600 per eye with the asymmetric view against 1535 x 1776 with a symmetric one, a 22% reduction in filled pixels for the asymmetric view. BunkerVR's own estimate for a Quest 3 is about a third (not measured).
- **True off-center views come later,** once you know every place in the engine that assumes a symmetric view. Check them with a pixel-for-pixel comparison: draw the same eye pose both ways and compare the two images. A light, fog or water surface out of place shows up as a difference.

```cpp
// The covering view: the widest tangent of either eye in each direction.
// Assumes both displays face straight ahead (see canted displays below).
float across = 0, upDown = 0;
for (int i = 0; i < 2; ++i) {
    across = std::max({across, tanf(-views[i].fov.angleLeft), tanf(views[i].fov.angleRight)});
    upDown = std::max({upDown, tanf(views[i].fov.angleUp),  tanf(-views[i].fov.angleDown)});
}
float verticalFov = 2.0f * atanf(upDown);    // into the game camera's own fields
float aspect      = across / upDown;
```

> **In BunkerVR:** the engine's camera takes a vertical field of view and an aspect ratio. Each frame the mod sets those two fields to the covering view (88 x 96 degrees on a Rift CV1) and cuts each eye's lens view out of the result. The engine's deferred lights, fog and water rebuild positions from the symmetric field of view, so an off-center projection would put them in the wrong place unless each of them were given the eye's four edges. That work is planned, not shipped.

**Canted displays.** Use each eye's full orientation from `xrLocateViews`, not only its position. Some headsets (Pimax's among them) angle each display outward, and a mod that assumes the two eyes look in parallel draws both of them wrong there. If you draw a covering view, make it wide enough for the widest lens angle of either eye after that rotation. BunkerVR does this, but it was not tested on a canted headset before release.

Also log `fovMutable` from `xrGetViewConfigurationProperties`: the spec describes it as whether the application can change the field of view. The spec allows a projection layer to carry a different view or field of view from the one `xrLocateViews` returned, and the runtime then maps it onto the display. Submitting the view you really drew (the cut-out's own angles) is always correct.

## The head pose in the game's camera

A first-person game owns its camera. In VR you split that ownership:

- **The game keeps the body:** where the player stands and which way the body faces. Stick movement and stick turning change these through the game's own controls.
- **The headset adds the head on top:** the eye's offset from a reference point (set when the player recenters) and the head's full rotation.

The usual way in is the engine's "build the view matrix" function. Let the game build its matrix as usual. Take the game's camera position and yaw from it, with the game's own pitch and roll removed so the camera is level. Combine that with the eye pose, and write the inverse as the view matrix:

```
view = inverse( gameCameraLevel  x  eyePoseFromReference )
```

Details that cost time when they are missed:

- **Force a rebuild every frame, for every eye.** Engines cache the view matrix and rebuild it only when the game moves the camera. In VR the head never stops moving. Mark the view as changed the first time the engine asks for it in each frame.
- **Turn about the head, not about the room's origin.** When the thumbstick (the stick, from here on) turns the game's camera, the play area turns around its center, and a player standing a meter from the center is swung sideways. Move the reference point the other way by the same turn, so the head stays where it was in the game world.
- **One frame, one pose.** Both eyes, both hands and anything placed relative to the head must use the poses located for the same `predictedDisplayTime`.
- **Give the camera the eye's position, not only its view matrix.** Engines decide parts of the lighting from the camera's own position. A deferred renderer, for example, draws a light differently when the camera is inside the light's reach. In BunkerVR, with only the view matrix replaced, the same corridor wall came out lit or dark depending on where the player's real head stood. Put each eye's position into the camera while that eye's world is drawn, and put the game's own position back afterwards.
- **Answer pose questions from one camera per frame.** If scripts or engine code ask for a hand's place while the
  second eye is being drawn, the camera then sits at that eye, and an answer built from it moves held things between
  the eyes. Build such answers from a level camera at one fixed place for the whole frame. In BunkerVR, hand and palm
  answers come from the game's camera made level, and while the right eye is drawn, from where the left eye's camera
  was.
- **Move the sound listener with the real head.** If your view adds the head's offset after the game builds its
  camera, the game's listener stays at the camera. It follows turns, nods and tilts but not a lean, and with the body
  following the head it stays at the play area's middle while the player walks around the room. In BunkerVR a 30 cm
  lean left the ears where they were, and a tester noticed the sound not changing as they walked about; a hook on the
  engine's listener now puts it at the real head's middle.

### World scale

The game's character has a fixed eye height; the player does not. World scale is the ratio between real meters and game meters for everything the headset measures: multiply the head's offset, and with it the distance between the eyes, by the scale. A higher scale makes the player larger, so the world looks smaller.

Set it from the player's own height, so the player's eyes are where the character's eyes are:

```
worldScale = characterEyeHeight / playerEyeHeight
```

> **In BunkerVR:** the soldier's eyes are 1.838 m above his feet. Measuring the player's standing eye height sets the calibrated scale from that ratio, and the World Scale option offers the calibrated value plus or minus 10% in 5% steps (chapter 4, [World scale from the player's own height](04-input-and-movement.md#world-scale-from-the-players-own-height)). Everything the hands do is measured at the same scale, so offsets for held items are in game meters: a limit given in real meters has to be divided by the scale (chapter 6, [Grip offsets are world-sized](06-body-and-hands.md#grip-offsets-are-world-sized)).

## Both eyes in one game frame

There are three ways to get two eyes out of a game that draws one view per frame. BunkerVR tried all three.

| Method | How | Result |
|---|---|---|
| Eyes take turns | Even frames draw the left eye, odd frames the right | Each eye updates at half the headset's rate. Anything that moves relative to the head (carried objects, animated things, the world while turning) is in a different place in each eye, so its depth is wrong. Not acceptable. |
| Two game frames per headset frame | Draw the left eye, hold the game's clock, draw the right eye | The game's frame pacing is uneven (in testing it drew between 90 and 164 frames a second with its frame limiter off), the pairs reach the headset unevenly, and the picture flickers. |
| **Stereo in one game frame** | Hook the engine's "draw a viewport" function and call it twice inside one frame, once per eye, moving the camera in between | Logic, physics, scripts and the flat interface run once, and both eyes show exactly the same moment. This is how games with built-in VR work. |

With stereo in one frame, the steps inside the game's frame are:

1. Draw the world for the left eye.
2. Copy the left eye image out of the engine's render target into a texture of your own.
3. Move the camera to the right eye and mark its view as changed.
4. Draw the world again.
5. Copy the right eye image when the frame ends.

> **In BunkerVR:** the first test, in a small test map, ran at 90 frames a second with both eyes drawn every frame. The second eye cost about 0.9 ms of CPU time and 3 ms of GPU time, and 3.3 to 4 ms of each 11.1 ms frame were left over. The depth of moving and carried things was steady, and lights and shadows did not flicker.

### What the second eye can reuse

The right eye sees nearly the same scene from 6 cm away. Some work cannot differ between the two eyes, and skipping it in the second pass is the largest saving available (chapter 9 has the numbers in [The trims that worked](09-performance.md#the-trims-that-worked)):

- **Shadow maps of lights that did not change.** An engine that refreshes a few shadow maps each time it draws a view spends that budget twice a frame. Give the second eye a budget of zero, and it is lit from the maps the first eye made moments before.
- **Occlusion answers.** An engine that asks the GPU which objects are hidden, and reads the answers the next time it draws, will make the second eye wait for the first eye's queries, which are still on the GPU. Let the second eye use the first eye's answers.
- **Everything outside the drawing:** logic, physics, animation, scripts, sound and the interface.

What the second eye cannot skip: its own culling pass (which may also fetch data the engine needs later), view-dependent effects, and anything that keeps state from one drawing to the next. Never keep pointers to the engine's objects across the two drawings: an object can be destroyed in between.

### Per-eye screen effects

Screen-space effects were written for one centered view:

- **Film grain and noise** generate different noise in each eye, so the two eyes disagree on every pixel of it. BunkerVR keeps the game's Film Grain off in VR.
- **Vignettes, blood overlays and lens effects** centered on the image's middle are off-center in an asymmetric eye. Redraw them per eye around the eye's own optical center, or replace them (chapter 8, [Screen effects that work flat but not in VR](08-comfort.md#screen-effects-that-work-flat-but-not-in-vr)).
- **The game's own dynamic resolution** fights yours. Switch it off in VR and use your own (below).

## The game's interface in the room

A flat game paints its HUD, menus and subtitles over the 3D view. In a headset, that HUD would be glued to the face at screen depth, which is uncomfortable and often unreadable at the edges. Capture it into a texture of its own instead, and show that texture on a panel: a flat rectangle placed in the room.

### Capturing it

Find the engine's interface pass, the last stage of the frame after the 3D world and the post effects. While it runs, send anything the game draws "to the screen" into your own framebuffer instead:

```cpp
static GLuint hudFbo, screenTarget;
static bool redirecting = false;

void HookedRenderInterface(void* scene, void* viewport, float dt) {
    GLint current = 0;
    glGetIntegerv(GL_DRAW_FRAMEBUFFER_BINDING, &current);
    screenTarget = (GLuint)current;            // what the game calls "the screen" right now
    glBindFramebuffer(GL_FRAMEBUFFER, hudFbo);
    ClearOncePerFrame(hudFbo);                 // transparent, once per frame
    redirecting = true;
    RealRenderInterface(scene, viewport, dt);  // the game draws its HUD into our texture
    redirecting = false;
    glBindFramebuffer(GL_FRAMEBUFFER, screenTarget);
}

// Installed over the game's glBindFramebuffer entry point (GLEW function pointer, import table).
void APIENTRY BindFramebufferWrapper(GLenum target, GLuint fb) {
    if (redirecting && fb == screenTarget) fb = hudFbo;
    RealBindFramebuffer(target, fb);
}
```

"The screen" is not always framebuffer 0. An engine may draw into an off-screen target and copy that to the window later, so record whatever is bound when the interface pass starts. Then check the alpha channel of the result. An OpenXR quad layer uses its texture's alpha only when you set `XR_COMPOSITION_LAYER_BLEND_TEXTURE_SOURCE_ALPHA_BIT`, and it expects premultiplied alpha unless you also set `XR_COMPOSITION_LAYER_UNPREMULTIPLIED_ALPHA_BIT`.

Find out how the game draws its fade to black. Many engines draw it as a multiply over the finished flat image, so it
darkens the window and nothing else. An interface captured on a transparent background gets no fade, and a screen built
from the world image shows what the flat game keeps dark. Read the fade's amount every frame and apply it to your eye
images, panels and screens yourself.

> **In BunkerVR:** the cutscene screen first showed scenes the flat game hides behind black. The mod now reads the
> game's fade each frame and darkens the screen by it.

### Placing it

Different parts of the interface want different placements:

| Part | Placement | BunkerVR's values |
|---|---|---|
| Menus, inventory, map, pause | A panel in front of the player that stays still in the room and glides back in front when the player turns far away. It never moves while a controller points at it. | 1.5 m away and 1.8 m wide by default (Menu Distance: 1.0, 1.5 or 2.2 m; Menu Size: 1.4, 1.8 or 2.4 m); glides back when it is more than about 35 degrees off to the side, 45 cm nearer or further, or 40 cm higher or lower |
| Subtitles and captions | A strip below eye level that stands still and follows only once the player looks well away, in the style of Half-Life: Alyx's subtitles | 2.2 m away, or nearer when a wall is closer (never nearer than 0.9 m, always the same size to the eye); follows once the look is more than 10 degrees away, stands still again once the head has turned slower than 15 degrees a second for 0.3 s |
| Hint card | The same behavior, above the subtitles, where the game puts its hint box | 0.9 times the size of the panel's image to the eye |
| Loading screens, words on black | The whole interface on a big panel, with the eyes black | 2.5 m away |
| Cutscenes | A cinema screen in a dark room, held still in the room | 3.4 m wide at 2.6 m; moved back in front only after the head has looked more than 60 degrees away for 1.5 s; the change to and from it happens behind black |

Practical rules:

- **Cut the interface by region instead of redrawing it.** One captured image can feed several layers, each a rectangle of it. Copy each region into its own small texture rather than pointing a layer at a sub-rectangle of a shared one: that avoids any doubt about which end the runtime counts rows from.
- **Text never floats behind a wall.** Text drawn 2 m away while a wall stands 1 m in front of the player appears inside or behind the wall, which is hard on the eyes. Measure the room in front of the player and bring the panel nearer, scaled so that its size to the eye stays the same.
- **Mipmaps on panels** stop thin strokes from shimmering when a panel is small or far away.
- **Loading means black eyes.** While the game draws no 3D world, the last image it drew would hang frozen in front of the eyes. Show black and the interface panel instead.
- **Paused means the last world stays up.** When the game is paused with a menu, keep the last pair of eye images behind the panel instead of going black.
- **Center the content in the game's own layout, not by moving the panel.** A flat layout may be off-center for a reason that no longer applies in VR. BunkerVR's journal fills the right two-thirds of the screen, because the flat game shows a raised hand in the left third. Moving the whole panel to put the book in front left everything the game draws at the screen's middle (subtitles, hints, an opened photo) off to one side. The mod instead shifts the book inside the inventory script, using the game's own layout maths, so that the book's middle is the panel's middle.
- **A single missing frame is not loading.** If the game now and then produces no fresh world image during play, submit the last pair again for up to a few frames; the runtime reprojects them to follow the head. Going black for one frame shows as a flash.

> **In BunkerVR:** hint text at the hand is about 1.2 to 1.6 degrees tall per line. A soft glow behind the text, and a hint that shrank after 4 seconds, were both tried and removed after headset testing: the plain version looked better and more like the game.

Size text in degrees of view, not in pixels. Microsoft's typography guidance gives about 0.35 to 0.4 degrees as the
minimum legible size at 2 m and 0.6 to 0.75 degrees as comfortable; its comfort guidance keeps most content 1 m or
farther away, with comfortable focal distances of about 1.25 to 2.5 m. For running text, a 2023 review of reading in VR
(Kilpelainen and Hakkinen) cites about 1.2 to 1.3 degrees as comfortable and 0.8 to 0.9 degrees as a minimum. Meta's
caption guidance places captions about 1 m away at the top or bottom of a 40-degree field of view, on a background box,
at about 32 characters a row and two rows, with sizes from 50% to 200%. BunkerVR's hint lines at the hand come to about
1.2 to 1.6 degrees each.

Small labels that face the player need care too. Turn each one to face the eyes with its rows along the head's own
left and right, kept level, with the head's roll left out. Do not turn it by its bearing from the head seen from above:
for a label below the head and close to the body (a hip pouch, a chest slot), that bearing is a small sideways gap,
and the label ends up on its side. BunkerVR's hint labels and bullet counter are turned this way, and are left out when
nearer than a minimum distance or further than 3 m.

### Pointing at it

Most flat games' menus expect a mouse. The simplest way to use them in VR is a laser pointer from the controller that moves the game's own cursor. It has several traps:

- **Move the cursor with input your own filter lets through.** If the mod blocks the PC's real mouse while the player is in the headset (chapter 4, [Mark your own input, and keep everyone else's out](04-input-and-movement.md#mark-your-own-input-and-keep-everyone-elses-out)), `SetCursorPos` looks like the real mouse to that filter. Use absolute `SendInput` moves that carry the mod's own mark instead.
- **Hide the game's own cursor in VR,** and draw the pointer's beam and dot as layers in front of the panel (BunkerVR puts them 4 mm in front). Drawn into the eye images behind a solid panel, the dot disappears.
- **A press must not become a drag.** The controller tips a little as the trigger is pulled, so a slow press can end a few centimeters from where it began, and the game reads a drag. Hold the cursor still where the trigger went down until the pointer's ray has moved about 2 degrees (about 5 cm on a panel 1.5 m away), keep it there for 100 ms after the release, and treat a press held still for more than about half a second as a drag only.

> **In BunkerVR:** the game's own focus sound for each menu button also triggers a short 15 ms tick in the pointing hand, so the hand feels each button it crosses.

Two more points about the pointer:

- **The cursor cannot leave the desktop.** Windows keeps its cursor on the screens, so if the game's window is larger
  than the desktop, part of the menu is out of the pointer's reach. Players raise the game's resolution to sharpen the
  headset image, so compare the window with the screens at start and tell the player when it does not fit. In
  BunkerVR one player's window was 6144 x 3240 on a 1680 x 1050 main screen, and nothing in the main menu could be
  pressed.
- **Offer smoothing for hand tremor** as an accessibility option, so a shaking hand can still hit small buttons.

## SteamVR's 16 swapchains

Every panel you show as its own quad layer needs its own swapchain. SteamVR's OpenXR runtime refused the game's 17th swapchain with `XR_ERROR_LIMIT_REACHED`, in the SteamVR versions BunkerVR was tested with. A mod adds panels one at a time (the menu, a pointer made of several pieces, labels for each hand, a counter, a subtitle strip, a cutscene screen), and the limit arrives quietly: the 17th panel never shows, and nothing else complains.

> **In BunkerVR:** the mod had exactly 16 swapchains when a tester's SteamVR log showed the refusal: the eyes (2), the game's panel, the studio card, the pointer (6), the menu, a hint label, the cutscene screen, the subtitle strip, the hint card and the bullet counter. The 17th, the left hand's hint label, never appeared. By then the mod was already drawing every panel into the eye images itself on SteamVR, for an earlier reason: on SteamVR's OpenGL path, panels that came and went had shown each other's images, and a panel smaller than an earlier one failed to show. The fix for the limit was to stop asking SteamVR for those panels' swapchains at all. On SteamVR the mod now keeps every image except the eyes in its own GL textures and draws each panel into the eye images in perspective from each eye, in layer order, as a compositor would. SteamVR receives the two eye swapchains only. Other runtimes, such as the Meta runtime, keep real quad layers, which are sharper because the compositor samples the panel's own texture.

The general rule: **keep everything but the eyes in textures you own,** and decide per runtime whether to submit them as layers or draw them into the eyes. If you draw them in, keep the eye swapchains at the runtime's recommended size so that panel text stays sharp, and never recreate an eye swapchain at another size on SteamVR. When something stops showing, count the swapchains in the runtime's log (SteamVR logs each one it creates in its `xrclient` log for the game).

## The monitor view

The monitor view is what the game's window on the PC shows while the headset is in use. Left alone, it shows raw material: one eye image squashed into 16:9, or a flicker between the eyes, and no interface. Streamers, video makers and anyone watching over the player's shoulder see that. Compose a proper spectator view instead:

- **Take the left eye image** and crop it to the window's shape, so nothing is squashed.
- **Steady it.** Raw head motion is hard to watch. A camera that follows the eye's direction with a lag set by a time constant, and keeps the horizon level, is much easier to watch. It must never run off the edge of the eye image.
- **Draw every panel into it in perspective,** from where the left eye was when its image was drawn. Panels placed from a later head pose slide and swell against the room behind them.
- **Anything shown only in the headset is missing from recordings.** If you add a label, a pointer, a counter or a hint, draw it in the monitor view too. Recordings are how most people first see your mod.
- **Loading screens fill the window,** as in the flat game, instead of showing a black room with a small panel.
- **Apply the game's gamma, brightness and contrast** to the monitor view as well.

> **In BunkerVR:** by default the steady spectator view follows the head with a 0.3 s time constant, shows a 70 degree width and keeps the horizon level. Spectator Smoothing and Spectator Field of View options let players who stream adjust it. Hint labels at the hands, the menu pointer and the bullet counter are all drawn in the monitor view as the headset shows them.

## Matching the game's look

Anything the mod draws should look as if the original studio made it. Players notice a font or a glow that the game never uses, and it makes the whole mod feel bolted on.

- **Use the game's fonts, read from the player's own game files at run time.** Do not ship the game's fonts.
- **Copy the nearest thing the game already draws.** Before drawing a label, find out how the game draws its own hints (font, color, shadow) and match it.
- **No light the game would not have:** no glowing outlines, holograms or bright interface colors in a dark game.
- **Dark stays dark.** Never brighten the picture beyond the player's own Gamma setting; anything drawn in the world dims with the world around it.

> **In BunkerVR:** the first object labels used the menu's typewriter font, an amber button name and a soft dark glow, and they looked cartoonish next to the game's own hints. They were redrawn the way the game draws its hints: its hint font (Work Sans Medium), white, with a thin black shadow at half strength, and nothing else.

Put information on things before you put it on a panel: rounds show in the cylinder, fuel in the can, health as blood
on the hands, a note as paper in the hand. Text is the last resort. Before calling a new visual done, take an image of
it in a dark place and a lit one beside the game's nearest equivalent, check its colors against the game's own, check
in the log where its sound played, and name its buzz in your haptic vocabulary (chapter
[04](04-input-and-movement.md#haptics-as-a-vocabulary)). BunkerVR's bullet counter at the pouch stays as a translation
of the game's own on-screen count, in the game's hint lettering.

## Resolution

### Each eye at the headset's own pixel density

Drawing at the window's size and cropping each eye out of it is the quick path, and it loses detail without any sign. The window is 16:9, while a headset eye is taller than it is wide. Crop an eye from a 1920 x 1080 image and you get a wide, short rectangle stretched over a tall eye.

> **In BunkerVR:** before release 2.11, each eye was cut from the 1920 x 1080 window: a 1672 x 973 cut-out against the 1344 x 1600 the Rift asks for. Vertically, the headset got 61% of the resolution it asked for, at any Resolution Scale, because the engine scaled its image back to the window's size before the mod saw it. Raising the scale cost GPU time and gave the headset nothing.

The fix has three parts:

1. **Work out the density the runtime asks for:** the recommended pixels divided by the eye's span in tangent units, horizontally and vertically. Use the larger value of the two eyes.
2. **Size the engine's own render target** to the covering view at that density, so the pixels are square. Do it through the engine's own path for applying settings, so that the engine rebuilds its targets itself, and give the game's own size back when VR stops.
3. **Take each eye straight from that render target,** pixel for pixel. That leaves one resampling step in total (the compositor's) instead of two. Stretching an image and then letting the compositor stretch it again blurs it.

```cpp
// The engine's image size for a covering view at the runtime's density.
float across = 0, upDown = 0, densA = 0, densU = 0;
for (int i = 0; i < 2; ++i) {
    float l = tanf(-views[i].fov.angleLeft), r = tanf(views[i].fov.angleRight);
    float u = tanf(views[i].fov.angleUp),    d = tanf(-views[i].fov.angleDown);
    across = std::max({across, l, r});
    upDown = std::max({upDown, u, d});
    densA  = std::max(densA, recommendedWidth  / (l + r));   // pixels per tangent unit
    densU  = std::max(densU, recommendedHeight / (u + d));
}
int width  = 2 * (int)floorf(across * densA * scale + 0.5f);   // even pixels
int height = 2 * (int)floorf(upDown * densU * scale + 0.5f);
// Apply again only if either changed by more than 1%: the reported angles wobble slightly.
```

> **In BunkerVR:** on the Rift CV1, 1344 x 1600 over each eye's 79.6 x 89.7 degrees gives an engine image of 1544 x 1776 at 100%, and each eye's cut-out is exactly 1344 x 1600. The game's Resolution Scale now means a share of the headset's recommended size. On the development PC (GTX 1660 Super, measured on the test runtime in a small room), this cost about 0.9 ms more GPU time a frame at 100% than the old window-sized path. With a Quest-sized recommendation through SteamVR (1868 x 1996 per eye, the test runtime acting as SteamVR), GPU time went from 5.3 to 9.2 ms a frame. That is why dynamic resolution shipped in the same release.

The GPU cost of image size on the same PC, before the change (both eyes plus the mod's own drawing, standing still, on a test runtime instead of a headset):

| Pixels per eye | A small room | A large lit hub |
|---|---|---|
| 1440 x 810 | 4.4 ms | 5.0 ms |
| 1920 x 1080 | 4.8 ms | 6.8 ms |
| 2400 x 1350 | 6.3 ms | 9.7 ms |
| 2880 x 1620 | 8.2 ms | 13.3 ms |
| 3840 x 2160 | 13.2 ms | 20.8 ms |

Drawing one eye's world cost about 0.7 ms per million pixels in the small room and 1.1 ms in the hub, plus about 0.5 ms that did not depend on size.

Two side effects follow once the engine's image has the headset's taller shape:

- **The window gets black bars.** The engine's own copy to the 16:9 window now letterboxes, and everything that reads
  the window (the monitor view, a cutscene screen, the flat view with the headset off) gets the bars too. Stretch that
  copy over the whole window while the mod sizes the image.
- **Rows may be counted from the other end.** A smaller dynamic image drawn at the top of its target, in OpenGL's
  bottom-up rows, shows as a picture shifted up with strips of older frames below. BunkerVR's first try was shifted
  336 rows (1776 - 1440); the mod now copies the drawn part to a corner before using it.

### Dynamic resolution, calmly

When the GPU cannot keep up, drawing fewer pixels is better than dropping frames. The established design is Valve's Adaptive Quality, from Alex Vlachos's GDC 2016 talk and The Lab's renderer:

- **Allocate the swapchain once, at the largest size.** Draw smaller into part of it and tell the compositor which part with `imageRect`. Never recreate swapchains to change resolution.
- **Measure GPU time with timer queries** that are read back a frame or more later, never waited for.
- **Step down quickly, step up slowly.** Valve drops two levels when the last frame took more than 90% of the GPU budget (or is predicted to), and raises one level only after three frames under 70%.
- **Set a floor and a ceiling.** Valve's talk advises raising the lowest resolution to about 80%, because text in the world is very hard to read at its 65% minimum. Never go above the player's own setting.

The trap is the word "slowly". A controller that changes the image often, even if each change is correct on its own, is worse than a lower fixed resolution.

> **In BunkerVR:** the first dynamic resolution passed every check on the pretend headset (BunkerVR's own test runtime, described in chapter 10, [Layer 3: a pretend headset](10-testing-without-a-headset.md#layer-3-a-pretend-headset)). On a Rift it then swung between 81% and 100% several times a second, and in the headset the picture seemed to lose its depth and glitch. The Rift's Spacewarp shares the GPU, so the measured GPU time changed far more than the pixel count did. A picture that changes size several times a second most likely also confused Spacewarp. The test runtime has neither effect. The shipped controller (steps of 100, 93, 87 and 81% per axis, averages, holds and back-off) is in chapter 9, [Dynamic resolution](09-performance.md#dynamic-resolution). The smaller image sits in the middle of the eye image vertically, so both row-origin conventions name the same rows.

On SteamVR, where the mod draws the panels into the eyes, the eye swapchains stay at the recommended size. There the smaller image is stretched over the whole eye instead of being sent with an `imageRect`.

### Later gains

- **A true off-center projection for each eye** (above): Meta's 22% fewer pixels on a Rift, and by BunkerVR's estimate about a third fewer on a Quest 3, for the same sharpness.
- **The hidden-area mesh** (`XR_KHR_visibility_mask`): mask out, with the stencil buffer, the pixels the lens never shows, on any GPU. Valve measured a 17% fill-rate saving with it on the HTC Vive (GDC 2015); the share differs per headset.

Check which GPU savings your graphics API can use at all. Several well-known ones are out of reach for an OpenGL
game: NVIDIA's lens-matched shading (through VRWorks, with a compositor layer of its own), NVIDIA's VRSS (Direct3D 11
games only) and OpenXR Toolkit's foveated rendering (Direct3D only, and no longer developed). On OpenGL, NVIDIA's
`GL_NV_shading_rate_image` extension offers variable-rate shading on Turing and later cards.

## Pitfalls

- **Eyes taking turns, one per frame:** moving things get the wrong depth. Draw both eyes inside one game frame.
- **Drawing at the window's size:** the headset gets a fraction of its vertical resolution, and no setting fixes it. Size the engine's render target to the runtime's density.
- **Hard-coding a resolution:** it is wrong for every other headset and ignores the player's runtime setting. Ask with `xrEnumerateViewConfigurationViews`.
- **Replacing only the projection matrix with an off-center one:** culling and lighting still use the symmetric view. Use a covering view first, and go off-center only after finding every symmetric assumption.
- **Blocking the game's thread while the runtime starts:** the game window stops responding for many seconds. Connect on a separate thread.
- **One NaN in one layer:** the runtime rejects the whole frame. Validate every layer before `xrEndFrame`.
- **Pending GL errors before an OpenXR call:** SteamVR fails its own call. Clear `glGetError` first, and retry a refused swapchain at once.
- **The runtime changing GL state or the current context:** the game draws wrongly afterwards. Guard and restore around every runtime call.
- **Two eyes copied by different routes:** one eye is brighter on some drivers. Use one route for both.
- **Eye images taken before the game's final color pass:** the Gamma setting does nothing in the headset. Apply the correction yourself.
- **Game vsync left on:** two waits fight and the headset stutters. Switch it off while the headset runs, and keep switching it off.
- **The game's own film grain, dynamic resolution or noise effects:** different noise in each eye, or two resolution controllers fighting. Switch them off in VR.
- **A 17th swapchain on SteamVR:** the panel silently never shows. Keep everything but the eyes in your own textures.
- **A frozen last frame during loading:** the world hangs in front of the eyes. Show black and the interface panel.
- **Headset-only drawings:** missing from every recording. Draw them in the monitor view too.
- **A dynamic resolution that reacts frame by frame:** the picture swims, and Spacewarp makes it worse. Average, hold, back off after failed climbs, and test on a real headset.
- **Trusting a test runtime for anything the compositor touches:** reprojection and the compositor's GPU load are missing there. Confirm in a real headset, and read the player's log after their first try.

## Checklist

- [ ] The runtime's name and version, the headset's name, the recommended size and each eye's angles are logged at startup.
- [ ] Connecting does not block the game's thread; every failure tells the player what to do, and the game still starts flat.
- [ ] The graphics requirements call runs before `xrCreateSession`, and the binding uses the game's own context or device.
- [ ] GL state, the current GL context and pending errors are handled around every runtime call; refused swapchains are retried.
- [ ] Every session state has a response: READY begins, STOPPING ends and releases held input, LOSS_PENDING reconnects, EXITING ends VR (and usually the game).
- [ ] Taking the headset off and opening system menus pause the game after a short delay.
- [ ] A lost session is torn down and retried, and the view is recentered behind black when it returns.
- [ ] Every layer is checked for NaN, infinity and zero-length quaternions before `xrEndFrame`.
- [ ] The swapchain format is chosen from the runtime's list; sRGB handling is the same for both eyes.
- [ ] The game's final color correction (gamma, brightness, contrast) is applied to the eyes and the monitor view.
- [ ] Head, eyes and hands are located for the same `predictedDisplayTime`, before the game's logic update.
- [ ] The game's vsync is off while the headset runs and back on when it stops.
- [ ] Each eye uses its own field of view and full orientation; if the engine needs a symmetric view, a covering view is drawn and each eye is cut out of it.
- [ ] The view matrix and the camera's position are set every frame for every eye; stick turning turns about the head.
- [ ] World scale comes from the player's measured height and applies to head and hands alike.
- [ ] Both eyes are drawn inside one game frame; the second eye reuses only what cannot differ.
- [ ] Per-eye noise, film grain and centered screen effects are handled.
- [ ] The interface is captured into its own texture and placed in the room; text never sits behind a wall.
- [ ] Loading shows black plus the panel; a pause keeps the last world; short gaps submit the last pair again.
- [ ] The menu pointer moves the cursor with input the mod's own filter lets through, and a slow press never becomes a drag.
- [ ] The swapchain count stays far below 16 on SteamVR.
- [ ] The monitor view is cropped, steadied and level, and shows every panel and label the headset shows.
- [ ] Anything the mod draws uses the game's own fonts, colors and shadows.
- [ ] Each eye is drawn at the runtime's recommended density and copied pixel for pixel.
- [ ] Dynamic resolution, if any, uses holds and hysteresis, and has been watched in a real headset.

## Further reading

- [The OpenXR 1.1 specification](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html) (Khronos)
- [OpenXR loader design and operation](https://registry.khronos.org/OpenXR/specs/1.1/loader.html): how the loader finds the active runtime, and `XR_RUNTIME_JSON`
- [OpenXR SDK source](https://github.com/KhronosGroup/OpenXR-SDK-Source): the loader, the headers, `xr_linear.h` and the `hello_xr` sample
- [XrSessionState](https://registry.khronos.org/OpenXR/specs/1.1/man/html/XrSessionState.html), [xrWaitFrame](https://registry.khronos.org/OpenXR/specs/1.1/man/html/xrWaitFrame.html) and [XrSwapchainSubImage](https://registry.khronos.org/OpenXR/specs/1.1/man/html/XrSwapchainSubImage.html) reference pages
- [XR_KHR_opengl_enable](https://registry.khronos.org/OpenXR/specs/1.1/man/html/XR_KHR_opengl_enable.html)
- [Meta: Tech Note: Asymmetric Field of View FAQ](https://developers.meta.com/horizon/blog/tech-note-asymmetric-field-of-view-faq/)
- [Meta: Rendering to the Rift](https://developers.meta.com/horizon/documentation/native/pc/dg-render/)
- [Valve: Advanced VR Rendering Performance (Alex Vlachos, GDC 2016)](https://www.gdcvault.com/play/1023522/Advanced-VR-Rendering)
- [Valve: Advanced VR Rendering (Alex Vlachos, GDC 2015)](https://media.steampowered.com/apps/valve/2015/Alex_Vlachos_Advanced_VR_Rendering_GDC2015.pdf): the hidden-area mesh and its 17% saving
- [Valve: The Lab's renderer, with Adaptive Quality](https://github.com/ValveSoftware/the_lab_renderer)
- [UEVR](https://github.com/praydog/UEVR): an open-source flat-to-VR injector for Unreal Engine games, worth reading for its OpenXR and Direct3D handling
- In this guide: [04. Input and movement](04-input-and-movement.md), [06. Body and hands](06-body-and-hands.md), [08. Comfort](08-comfort.md), [09. Performance](09-performance.md), [10. Testing without a headset](10-testing-without-a-headset.md)
