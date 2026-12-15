# 09. Performance

A flat game that drops from 60 to 50 frames a second feels a little worse. A VR game that misses its frame time drops to half the headset's rate, and the player's eyes and stomach notice at once. This chapter covers the frame budget, where the time goes in a VR mod, how to tell whether the CPU or the GPU is late, how to measure without fooling yourself, the trims that worked in BunkerVR (with numbers), the mistakes that cost time, the game's logic rate, reprojection, dynamic resolution, graphics defaults, the runtime's own cost, and why you want a slow PC in your test set.

A mod has less room than a native VR game: the engine was built for one view at monitor rates, and most of its cost is out of your reach. That makes measuring more important, not less.

## The frame budget

| Headset refresh | Frame time | At half rate |
|---|---|---|
| 72 Hz | 13.9 ms | 27.8 ms (36 fps) |
| 80 Hz | 12.5 ms | 25.0 ms (40 fps) |
| 90 Hz | 11.1 ms | 22.2 ms (45 fps) |
| 120 Hz | 8.3 ms | 16.7 ms (60 fps) |
| 144 Hz | 6.9 ms | 13.9 ms (72 fps) |

The frame time is the whole budget for the CPU's work (logic, submitting both eyes' draw calls, the mod's own work, the runtime's calls) and for the GPU's work (both eyes, plus whatever the mod draws). The CPU and GPU run partly in parallel, so each side must fit into the frame time on its own. Neither gets all of it:

- **The compositor shares the GPU.** Lens correction, reprojection and overlays run on the same graphics card. A timer inside your app does not see that work, so the app's own GPU budget is less than the frame time. Valve's Adaptive Quality treats 90% of the frame as the danger mark; BunkerVR's dynamic resolution steps down when its average passes 88%.
- **A missed frame costs a whole frame or more.** Most runtimes respond to repeated late frames by dropping the app to half rate and making up the frames in between (see [Reprojection](#reprojection-asw-and-motion-smoothing) below).

> **In BunkerVR:** on the Rift CV1, the Meta runtime drops the game to 45 frames a second as soon as frames are regularly late. So a room that misses 11.1 ms by a little looks as bad as one that misses it by a lot. The reverse also holds: small savings can pay off all at once, when they bring a room under the line. In BunkerVR's logs, the runtime climbed back to 90 only once frames at 45 were comfortably inside 11.1 ms, not when they were at 11.0.

## Why "VR costs twice the flat game" is wrong, and right

The common estimate is that VR doubles the cost, because there are two eyes. The estimate is too high in one way and too low in another.

**What does not double:**

- The game's logic, physics, enemy behavior, animation, scripts and sound run once per frame, not once per eye.
- The flat interface is drawn once.
- Shadow maps of lights that did not change between the eyes can be reused.
- Occlusion answers from the first eye can serve the second.

**What doubles, or worse:**

- Culling, submitting draw calls and shading pixels happen once per eye.
- **Pixels:** a headset at its recommended size has far more pixels than a monitor. Two Rift CV1 eyes at 1344 x 1600 are 4.3 million pixels, against 2.1 million for one 1080p screen.
- **Frames:** 90 a second instead of 60, and none of them may be late.
- **New work:** the runtime's compositor, the runtime's own CPU calls, and everything the mod adds (body, arms, hands, panels, the monitor view).

Multiply pixels by frames, and a Rift at 100% asks for about three times the pixels per second of a 1080p screen at 60. Drawing the eyes with a covering view (chapter 3, [Each eye's projection](03-the-picture-in-the-headset.md#each-eyes-projection)) adds more. SteamVR's recommendation for a Quest 3S on the development PC (1868 x 1996 per eye) is about 70% more pixels than the Rift's.

> **In BunkerVR:** after the reuse described below, the right eye costs less CPU time than the left: 1.35 ms for the right eye and the interface against 2.1 ms for the left eye, in a lit hub on the development PC's test runtime. In play on a Rift, the CPU's frame at one location broke down like this:
>
> - the game's own update: 5.3 to 6.2 ms;
> - submitting the left eye: 1.7 to 2.1 ms;
> - the right eye and the interface: 1.0 to 1.4 ms;
> - the mod's handing of the frame to the headset: about 1.2 ms, of which the runtime's `xrEndFrame` took 0.54 to 0.62 ms.
>
> That adds up to about 10.5 to 11 ms against the Rift's 11.1. The game's own update is the largest part, and most of it is the engine's (physics, animated objects, the levels' scripts); the mod's own scripts are about 1.5 ms of it.

## CPU-bound or GPU-bound

Before changing anything, find out which side is late. A smaller picture does nothing for a CPU-bound frame except make it blurrier, and trimming script work does nothing for a GPU-bound frame.

### Measure both sides every frame

- **CPU work per frame:** take timestamps on the game's thread around each part of the frame: the logic update, each eye's draw submission, your own end-of-frame work, the runtime's calls. Leave out the time spent blocked in `xrWaitFrame`: that is waiting, not work.
- **GPU work per frame:** use GPU timestamps at the same points (`GL_ARB_timer_query` on OpenGL, core since OpenGL 3.3; `D3D11_QUERY_TIMESTAMP` with a `D3D11_QUERY_TIMESTAMP_DISJOINT` query on Direct3D 11). Read them back several frames later and never wait for them, or the measurement itself stalls the pipeline.

```cpp
// GPU timestamps without stalls: a ring of 8 query sets. Each set is read
// right before it is reused, 8 frames after it was written, and is never waited for.
const int kFrames = 8, kMarks = 7;               // marks: 0 = world start ... 6 = mod's end
GLuint q[kFrames][kMarks];                       // from glGenQueries at startup
bool used[kFrames][kMarks];
int slot = 0;

void BeginFrameTimers() {                         // once per frame, before the world
    slot = (slot + 1) % kFrames;
    ReadSlot(slot);                               // the oldest set, from 8 frames ago
    memset(used[slot], 0, sizeof(used[slot]));
}
void Mark(int m) {
    glQueryCounter(q[slot][m], GL_TIMESTAMP);     // when all earlier GPU work is done
    used[slot][m] = true;
}
void ReadSlot(int s) {
    GLuint64 t[kMarks];
    for (int m = 0; m < kMarks; ++m) {
        if (!used[s][m]) return;
        GLint ready = 0;
        glGetQueryObjectiv(q[s][m], GL_QUERY_RESULT_AVAILABLE, &ready);
        if (!ready) return;                       // never wait: skip this frame
        glGetQueryObjectui64v(q[s][m], GL_QUERY_RESULT, &t[m]);
    }
    RecordGpuMs((t[kMarks - 1] - t[0]) / 1e6);    // nanoseconds to milliseconds
}
```

`glQueryCounter` records the GPU's clock once all the commands before it have finished. The span from the first mark to the last is the GPU's working time only while the CPU hands over work faster than the GPU finishes it. In a CPU-bound frame the GPU sits idle between groups of commands, and the span includes that idle time. Read the GPU numbers next to the CPU numbers, never on their own.

Look for the engine's own profiler before building one. Many engines keep their named timing scopes in the shipped
exe ("UpdatePhysics", "Culling", "ShadowMap"), feeding a profiler that is switched off. Hook the begin and end calls,
add up the time by name on the main thread, and log the largest parts with your other timing lines. Set a flag while
each eye is drawn, and the same table shows what the second eye costs that the first does not.

> **In BunkerVR:** the engine passes about 900 such marks a frame, so the hooks time only while the timing lines are
> on. The per-eye table showed the right eye's culling waiting 1.27 ms for the left eye's occlusion queries (0.017 ms in
> the left eye), which led to the largest saving in the table below.

### Classify each late frame

Count a headset frame as late when it starts more than one and a half headset frame times after the one before. For each late frame, look at the frame before it:

```cpp
void OnHeadsetFrame(double gapMs, double periodMs, double cpuWorkMs, bool waitedForGpu) {
    bool late = gapMs > 1.5 * periodMs;
    bool cpuOver = cpuWorkMs > periodMs;          // the CPU alone took longer than a frame
    if (cpuOver) ++cpuOverFrames;
    if (late && !cpuOver) ++lateNotCpu;           // the GPU, the compositor, or a wait
    if (late && waitedForGpu) ++lateAfterGpuWait;
}
```

Log these counts every 10 seconds, with the average time of each part. Late frames come in runs, so for the first late frame of each run, also log the parts of the frame before it: the logic update and how many logic steps it ran, each eye, the mod's work, and the rest. That one log line has explained more stutter in BunkerVR than any other.

The runtimes' own tools give a second opinion: the performance HUD in the Oculus Debug Tool for the Meta runtime, and SteamVR's frame timing graph (from its developer settings).

> **In BunkerVR:** the development PC (GTX 1660 Super, Rift CV1) was CPU-bound in play at the resolution it was mostly tested at. The GPU had 7 to 8 ms of work against 11.1 ms, and the runs of late frames began after the CPU had worked past the frame time, almost never after a wait for the GPU. (Drawing each eye at the Rift's full recommended density, added in release 2.11, brought the GPU closer to its limit too: about 9.2 ms at 100%.) A tester's PC (Core i7-8700, RTX 2070, PlayStation VR2 through SteamVR) at high graphics settings was the opposite: GPU-bound, held at 45 frames a second most of the time, and at 30 and 22.5 in the trenches (a half, a third and a quarter of 90). Same mod, opposite problem. You need both kinds of PC in your test set.

## Measuring properly

Most wrong conclusions in BunkerVR's performance work came from bad comparisons, not bad code. These are the rules that came out of it:

1. **The same scene, the same spot, the same activity.** Use a fixed start point in a fixed level, keep enemies away, and time a still half minute and a walking one. Use the game's own save or teleport system so that every run starts in the same place.
2. **Warm up first.** The first visit to a level after a while is far more uneven than later visits, because the level's files are not yet in memory. Throw away the first run.
3. **Use an idle PC.** Other programs working in the background added about 0.6 ms a frame to BunkerVR's benchmarks. Close everything you can.
4. **Know your noise.** Identical runs of the same build differ by 2 to 4% in some parts. Two rounds of one build differed by up to 0.1 ms a frame, and consecutive runs by up to 0.2 ms. One run does not prove a change smaller than that.
5. **A/B in one session.** Put every speed change behind a switch, and turn it on and off in turn in the same run, a minute each. Do not compare today's number with a table from last week.
6. **Compare builds on the same day, on the same PC.** If today's numbers look worse than an old table, build the old version again and time both now.
7. **Compare against the last release before every release,** with the same scenes and the same kind of build (the player build that players install, not your developer build).
8. **Count before guessing.** Time the suspected part on its own first. An explanation that sounds right but was not measured is a guess.
9. **Never write files on the game's thread during play.** Logging is fine if it is buffered and written elsewhere; a synchronous save is a stall.

> **In BunkerVR:** shadow quality was once tested in the order 2, 1, 0, and the trenches went from 80.7 to 88.0 frames a second. Repeated in the order 2, 1, 2, there was no gain at all: the first setting had run on a cold level. Another time, the lighter levels measured 1 to 1.5 ms slower than in a table made a week earlier, and a bisection across dozens of changes looked necessary. Building the old version and timing both on the same day showed that the current code was 0.27 ms faster: the difference was the PC's state on the two days, not the mod. Before releases 2.10 and 2.11, each new player build was timed against the previous release's player build at the same two spots (for example 8.87 and 8.82 ms against 8.84 and 8.79 ms): equal within the spread.

A small comparison script pays for itself. This one reads frame-time lines from two logs and prints the mean and spread of each:

```powershell
# Compare-Runs.ps1: mean and spread of "FRAME <ms>" lines in two logs.
param([string]$Before, [string]$After, [string]$Pattern = 'FRAME ([0-9.]+)')
function Get-Stats([string]$Path) {
    $values = Select-String -Path $Path -Pattern $Pattern |
        ForEach-Object { [double]$_.Matches[0].Groups[1].Value }
    $mean = ($values | Measure-Object -Average).Average
    $sd = [math]::Sqrt(($values | ForEach-Object { ($_ - $mean) * ($_ - $mean) } |
        Measure-Object -Average).Average)
    [pscustomobject]@{ File = $Path; Count = $values.Count
        MeanMs = [math]::Round($mean, 3); SpreadMs = [math]::Round($sd, 3) }
}
$a = Get-Stats $Before; $b = Get-Stats $After
$a, $b | Format-Table
"Difference: {0:N3} ms ({1:N1}%)" -f ($b.MeanMs - $a.MeanMs), (100 * ($b.MeanMs - $a.MeanMs) / $a.MeanMs)
```

A thread sampler (chapter [02](02-getting-into-the-game.md#a-watcher-process) describes one for hangs) works for frame
time too: sample the game's thread for a few seconds in the slow place and count where it spends its time. In
BunkerVR a short sampling run found the right eye's light setup waiting for occlusion results still on the GPU, which
led to one of the largest trims in the table below. Count only the instruction pointer's samples: a scan of the stack
also picks up stale return addresses.

Keep any measuring code that waits for the GPU out of player builds. In BunkerVR, a timing check called `glFinish`
four times every 450 frames, only to write one log line, and players got a short stutter every five seconds. It now
runs in the developer build only. Measure GPU time with timer queries read a few frames later, never with a finish.

### Test runtimes and real headsets

A test runtime that runs the real game without a headset (chapter 10) makes benchmarks repeatable, but it is not a headset:

- It has no compositor sharing the GPU, and no reprojection.
- Its `xrEndFrame` costs almost nothing; a real runtime's does not.
- In the two places measured both ways, the Rift's whole frame came out 2 to 3.5 ms slower than the test runtime's.

> **In BunkerVR:** about 8 ms a frame on its own test runtime (the pretend headset) matched the edge of the Rift's 11.1 ms. The test runtime was used to rank all 35 start points of the game's 10 levels (about 25 minutes per pass) and to A/B each change, and the Rift to confirm the results. The worst place, the opening No Man's Land, measured about 11 ms on the test runtime; only three areas were safely under 8.

## The trims that worked

Every change below was measured before and after at the same spot. The numbers are CPU milliseconds per frame on the development PC, unless the table says otherwise.

| Change | Before | After | What it teaches |
|---|---|---|---|
| Both eyes drawn inside one game frame, instead of the eyes taking turns | - | Second eye about 0.9 ms CPU and 3 ms GPU, in a test map | The foundation: the logic runs once, and every later reuse depends on it |
| First try: the right eye keeps its own list of occlusion queries, instead of waiting for the left eye's queries that are still on the GPU (replaced the next day, see below) | Frame 10.1 ms | 8.8 ms | Look for waits, not only for work |
| The right eye takes the left eye's occlusion answers from the same frame | Right eye and interface 2.72 ms | 1.35 ms | The second eye can be cheaper than the first |
| The right eye's budget for refreshing shadow maps set to zero, so it is lit from the maps the left eye made moments before | Shadow maps up to 2 ms a frame for both eyes | Not measured on its own | Spend per-frame budgets once per frame, not once per eye |
| At most one logic update per headset frame | 40 late frames a minute | 16 | Catch-up updates turn a small miss into a big one |
| At half rate, the logic at half rate too, with one physics step per frame | Physics 1.27 to 1.32 ms, update 5.8 | Physics 0.75 to 0.98, update 5.1 | Match the game's step to the headset's |
| The arms' collision spheres kept from frame to frame, instead of created eight times a frame (about 85 microseconds each) | Arms 2.06 ms | 1.22 ms | Never create or destroy physics shapes every frame |
| The spheres still created and destroyed for the hands' touch test, the buttons and a lock's fingertip, kept too | Hand touch 0.54 ms (one room) | 0.08 ms | Check every code path, not only the first one you find |
| The arms' bones found once, instead of looked up by name about 400 times a frame | About 0.1 ms saved | Within run-to-run noise | Cache lookups by name, but do not claim a gain smaller than the noise |
| The fingers' pose kept and applied again when its inputs are unchanged | Hand and fingers 0.21 ms | 0.075 ms | Skip work whose inputs did not change |
| The arms' second solve each frame skipped when its inputs are exactly the same as the first's | Second pass 0.21 ms | 0.086 ms | The same idea for a costlier step; with real movement, about half of the second solves are skipped |
| A list of the level's pick-ups made once a second, and the room in front measured every third update | Body script part 0.20 ms (0.28 in a hub) | 0.15 (0.18) | Not everything needs to run every frame |
| The 72 models the hands create during play preloaded with the level | 25 late frames during one dressing wrap | None while winding | Load from disk at load time, never during play |

> **In BunkerVR:** on the Rift, after the two occlusion fixes, a small room ran at 90 standing still (891 to 896 headset frames per 10 seconds) and mostly at 90 while walking. A busy hub improved from 458 to 507 headset frames per 10 seconds to 472 to 781, still often at half rate. The heaviest areas can still drop to half rate on the development PC, and BunkerVR's changelog lists that as a known issue. Be honest about what is left.

### What the right eye can share, and what it cannot

The largest single gains came from the second eye. The rule: reuse results that cannot differ between two views 6 cm apart, but never skip a step that also has side effects.

> **In BunkerVR:** an experiment let the right eye replay the left eye's list of what to draw, and skip its own culling. It saved about 1.1 ms a frame and crashed the game after a minute: an object listed for the left eye was destroyed before the right eye drew it. The occlusion queries also went out of step from the first frame, with tens of thousands of "failed to start occlusion query" errors, because the skipped culling pass was also what fetched the query results. The experiment was removed. Never keep pointers to the engine's objects across drawings, and never skip a step without knowing everything it does.

Give the second eye the first eye's occlusion queries from the frame before, rather than queries of its own. Its own
queries removed the wait, but the engine's culling grew cautious with them and drew extra shadow maps.

> **In BunkerVR:** with its own list the right eye cut the frame from 10.1 to 8.8 ms, but after a level change it drew
> about 1 ms of shadow maps the left eye did not. The shipped version hands the right eye the left eye's queries from
> the frame before: long finished on the GPU, and still paired with the left eye's marks the way the game pairs them.

Native VR engines save processor time on the second eye in three ways: one culling pass for both eyes with a frustum
that holds both (Unity's single-pass stereo, the Oculus SDK's combined-eye frustum, multiview rendering), shadow maps
drawn once for both eyes, and fewer animation updates for things nobody sees (Unreal's update-rate optimization). In a
mod, drawing the shadow maps once is usually within reach. A combined cull needs the engine's own culling to run once
with a wider view and still fetch the second eye's occlusion answers; skipping the second cull instead crashed
BunkerVR (above).

## What was not worth it

Knowing what not to chase saves as much time as the trims:

- **A guess that was not measured.** A theory that some lights were drawn twice because the engine marked them "always changed" turned out to be wrong: there were no such lights in the places measured, and the times with the change on and off were identical.
- **Lower shadow quality** on a CPU-bound PC: no gain, and the images looked nearly the same (see the cold-level trap above).
- **A smaller picture** on a CPU-bound PC: softer, not faster.
- **Removing the GL error checks and state guard** around runtime calls: they cost 0.004 ms and 0.042 ms a frame. They stay.
- **Fewer calls from the scripts into the mod:** 79 a frame sounded like many, and they cost 0.05 ms.
- **An optimized build for speed alone:** the mod's own C++ work took 0.4 to 1 ms a frame, so the most an optimizer could save was about half a millisecond. BunkerVR's player build is unoptimized, with Microsoft's C runtime linked in statically so it needs no debug DLLs on the player's PC (chapter 11, [Optimized or not](11-shipping-a-mod.md#optimized-or-not)). An optimized build would have needed its own full round of checks for that half millisecond.
- **Long stalls blamed on streaming:** stops of 200 to 430 ms looked like the game loading things as the player moved. Recording what the game opened during each stop found no long stop during play. They came at the game's start, at level loads, when the test tools moved the player to another spot, and once from the mod saving a test recording (344 ms). Find the cause before fixing it.

## Never create or destroy per frame

Engines are not built for things that appear and disappear every frame. Creating a physics shape, an entity or a particle system is often far more expensive than updating one, and destroying one can be worse.

> **In BunkerVR:** the hands' touch test created small collision spheres and destroyed them again every frame. In most levels that cost little; in one room the touch test cost 0.54 ms, all of it outside the parts that were being timed. The engine's destroy call searched a list of every shape in the level to find the one to remove. Keeping the spheres from frame to frame and moving them brought the touch test down to 0.08 ms.

The rule: anything the mod needs every frame is created once (at level load, or the first time it is needed), and after that it is moved, shown or hidden.

## Preload what will be made

The same applies to loading. Anything the mod creates during play (an item's parts, a prop, a sound) should be loaded with the level, not on first use. Loading from disk on the game's thread during play takes milliseconds, and those milliseconds land on whichever frame happens to need them.

> **In BunkerVR:** a dressing (the bandage's or the medkit's) is made of 32 slices that appear one by one as the player wraps it. Each slice was loaded from disk when it first appeared, taking 6 to 14 ms each while the game was streaming in other models: 25 late frames in one wrap. Loading the 72 models the hands can create together with the level removed the late frames while winding. The mod also logs any slow creation ("made ... in N ms"), so a new one shows up in the next log.

## Smooth by time, not by frames

A mod has to work at 45 frames a second (reprojected), at 72, at 90 and at 120. Any smoothing written as "move 10% of the way each frame" behaves differently at each rate, and it changes exactly when the frame rate drops, which is when players notice most.

Write smoothing with a time constant:

```cpp
// Follow `target` with time constant `tau` seconds, the same at any frame rate.
float Follow(float current, float target, float dtSeconds, float tau) {
    if (dtSeconds > 0.1f) dtSeconds = 0.1f;           // a stall should not make it jump
    float share = tau > 0.001f ? 1.0f - expf(-dtSeconds / tau) : 1.0f;
    return current + (target - current) * share;
}
```

The same goes for velocities, timers, "held for N frames" conditions and anything counted per update. A throw speed estimated from the last few frames' positions must be divided by the real elapsed time. A gesture that must be held "for 10 frames" lasts twice as long at 45 as at 90: write it in milliseconds. Chapter 6 shows the same rule for the body ([Smoothing by time, not frames](06-body-and-hands.md#smoothing-by-time-not-frames)).

> **In BunkerVR:** release 2.10 made the arms, body and legs behave the same at 45 and 90 frames a second, and made the physics handles of doors, drawers, levers and wheels follow the hand as closely at low frame rates as at high ones. Before that, a sprint at low frame rates left the hands lagging behind.

## The game's logic rate

Many games step their logic and physics at a rate tied to the monitor, or let the logic run extra steps in one frame to catch up after a slow frame. Both work badly with a headset.

- **Match the logic rate to the headset.** A game stepping its logic at 120 Hz while the headset runs at 90 does a third more logic work per frame than it needs.
- **Allow at most one logic update per headset frame.** Catch-up logic is the classic trap: a frame that runs 1 ms over makes the next frame run a second update, which makes that frame 7 ms over, which makes the next one late too. Let the game lose that sliver of time instead.
- **Halve the logic rate when the headset halves its rate.** At 45 frames a second, one logic update covers 22 ms, and a physics engine whose longest step is 1/60 s needs two physics steps for it. Those frames cost more, which keeps the runtime from climbing back to 90. At half rate, run one logic update per frame with one physics step, and switch back with hysteresis.

> **In BunkerVR:** the game stepped its logic at the monitor's rate; at 120 Hz that took about 12 ms of each frame in a real level, while the GPU had time to spare. The mod sets the game's logic rate to the headset's and allows at most one update per frame (in one room, late frames dropped from 40 to 16 a minute). It halves the logic rate once 7 of the last 10 headset frames were late, and returns to full rate once no more than 2 of 10 were. At half rate the physics went from two steps a frame to one: the physics from 1.27 to 1.32 ms down to 0.75 to 0.98 ms, and the whole update from 5.8 to 5.1 ms.

Games apply their own settings again at moments you do not choose. In BunkerVR, the game set its logic rate back to the monitor's rate at every level load, and set its V-Sync from the saved setting every time settings were applied. Check values like these regularly while VR runs and put yours back, instead of setting them once at the start. (BunkerVR checks the logic rate twenty times a second and V-Sync once a second.)

## Reprojection: ASW and Motion Smoothing

When an app misses frames, the runtime makes up the missing ones. This is called reprojection:

- **Meta's Asynchronous Spacewarp (ASW)** on PC drops the app to half the refresh rate (45 on a 90 Hz Rift) and generates every other frame from the previous ones. It is on by default and engages by itself when it is needed.
- **SteamVR's Motion Smoothing** does the same for headsets that SteamVR drives itself. Valve's announcement disabled it for Rift and Windows Mixed Reality headsets, which handle dropped frames their own way.
- **Rotational reprojection** (timewarp) turns a finished frame to match the head's latest rotation at the last moment before it is shown. A frame shown twice, because the next one was late, is turned this way too.

For a mod, reprojection is both a safety net and a source of confusion:

- **It hides problems.** A game at a steady 45 with ASW looks acceptable while standing still. Moving objects, hands and the edges of panels show artifacts (wobble, doubling) that players describe only vaguely. Read the logs for the actual rate.
- **It distorts measurements.** The reprojection work runs on the same GPU, so the app's measured GPU time jumps when it engages. A controller driven by GPU time (dynamic resolution) can end up chasing its own tail.
- **It can hide the real refresh rate.** Do not trust `predictedDisplayPeriod` to give the headset's refresh rate while frames are being made up. On the Rift, the Meta runtime kept reporting the 90 Hz period while ASW held the game at 45, so BunkerVR detects half rate from the late frames themselves. Budget against the headset's real refresh (the shortest period seen this session), so that a runtime reporting the longer period at half rate never loosens your own limits.
- **It is hard to get out of.** On the Rift, the runtime returned to full rate only once the half-rate frames were well inside the full-rate budget.
- **Test runtimes do not have it.** Anything that interacts with reprojection must be checked on a real headset.

For a diagnostic run on the Meta runtime, set the Oculus Debug Tool's Asynchronous Spacewarp setting to Disabled (and back to Auto afterwards). The game then runs as fast as it can instead of locking to 45, which shows the real frame rate.

Give the runtime depth if you can. OpenXR's `XR_KHR_composition_layer_depth` chains an `XrCompositionLayerDepthInfoKHR`
to each eye's projection view, and Khronos' runtime inventory lists the extension for Meta's PC runtime. Meta's guide to
ASW 2.0 says its positional timewarp relies mainly on depth buffers, and that without depth the runtime reverts to the
older ASW 1.0. Whether depth submitted through OpenXR feeds ASW 2.0 the same way is not documented, so measure it on a
Rift before relying on it. Take the depth from the engine's own depth target after the world is drawn, with the near
and far planes of the projection the mod builds. BunkerVR submits no depth yet.

## Dynamic resolution

Dynamic resolution trades sharpness for frame rate on GPU-bound frames. Chapter 3 covers the rendering side ([Dynamic resolution, calmly](03-the-picture-in-the-headset.md#dynamic-resolution-calmly)): draw into part of the swapchain image and tell the compositor which part with `imageRect`. The controller that decides when to change the resolution is where mods go wrong.

The established starting point is Valve's Adaptive Quality, from Alex Vlachos's GDC 2016 talk and The Lab's renderer:

- Measure GPU time each frame.
- Drop two quality levels at once when the last frame took more than 90% of the frame time, or when it took more than 85% and the trend predicts the next one will pass 90%.
- Raise one level after three frames in a row under 70%.
- Space the levels so that each step changes the pixel count by about 15% (about 7% per axis), and keep the lowest level near 80% resolution.

BunkerVR started with these rules and found them too twitchy on a Rift with ASW.

> **In BunkerVR:** the first controller passed every check on the test runtime, then swung between 81% and 100% several times a second on a Rift at 100% scale. In the headset the picture seemed to lose its depth and glitch. At 100% the Rift's GPU time measured about 9.2 ms even with frames on time; at 87% it was about 6.1 ms, a larger drop than the 24% fewer pixels explain. Spacewarp shares the GPU when frames run late and stops when they are on time, so the measured time swung far more than the pixel count did. The shipped controller is deliberately calm.

The shipped rules:

| Rule | Value |
|---|---|
| Steps (per axis) | 100%, 93%, 87% and 81% of the player's own Resolution Scale; each step draws about 13% fewer pixels than the one above it (Valve's 15% step, counted upward) |
| GPU time | From the start of the world to the end of the mod's drawing, from GPU timestamps read about 8 frames late; averaged over 8 frames |
| Budget | The headset's shortest frame time this session, so half rate does not loosen it |
| Down two steps | The 8-frame average is over 100% of the budget |
| Down one step | The average is over 88%, or over 80% with 3 or more late frames in the last second |
| Gap before a step down | At least 300 ms since the last change |
| Up one step | At least 1.5 s since the last change, every one of the last 8 frames under 70%, and the next step predicted (from its pixel count) to stay under 80% |
| Hold after a step down | No climb for 2 s. The hold doubles after each failed climb (a step down within 4 s of a step up), up to 32 s, and returns to 2 s after 20 s with no step down |
| CPU-bound frames | No one-step drop while the CPU is the side that is late (3 or more frames in the last second whose CPU work alone took longer than the frame time); only the two-step drop, when the GPU alone takes the whole frame |
| Ceiling and floor | Never above the player's own setting; never below 81% |

A sketch of the controller, called once per frame with the 8-frame average and the slowest of those 8 frames (`kSteps` holds 1.0, 0.9325, 0.8696 and 0.8109):

```cpp
void UpdateDynamicResolution(double avgGpuMs, double slowestGpuMs, double budgetMs,
                             int lateLastSecond, bool cpuLate, double nowMs) {
    if (nowMs - lastDownMs > 20000.0) holdMs = 2000.0;             // calm for 20 s: short holds again
    bool downOk = nowMs - lastChangeMs >= 300.0;
    if (downOk && avgGpuMs > 1.00 * budgetMs)                      { StepDown(2, nowMs); return; }
    bool slow    = avgGpuMs > 0.88 * budgetMs;
    bool missing = avgGpuMs > 0.80 * budgetMs && lateLastSecond >= 3;
    if (downOk && (slow || missing)) {
        if (cpuLate) return;                     // a smaller picture would not help
        StepDown(1, nowMs);
        return;
    }
    if (step > 0 && nowMs >= holdUntilMs && nowMs - lastChangeMs >= 1500.0 &&
        slowestGpuMs < 0.70 * budgetMs) {
        double r = kSteps[step - 1] / kSteps[step];                  // per-axis ratio, about 1.07
        if (avgGpuMs * r * r < 0.80 * budgetMs) { --step; lastUpMs = nowMs; lastChangeMs = nowMs; }
    }
}
void StepDown(int n, double nowMs) {
    if (nowMs - lastUpMs < 4000.0) holdMs = std::min(holdMs * 2.0, 32000.0); // the climb failed
    holdUntilMs = nowMs + holdMs;
    step = std::min(step + n, kStepCount - 1);
    lastChangeMs = lastDownMs = nowMs;
}
```

With these rules, the Rift at 100% (about 9.2 ms of GPU time, under the 88% line of 9.8 ms) stays at 100%, and in the headset it looked right. A later fix made the step hold in a CPU-limited area instead of dropping to 81% for nothing. On the test runtime, a Quest 3-sized image (1868 x 1996 per eye) cost 9.6 ms of GPU time at 100% against an 11.1 ms frame. The first rules settled it at 81% (about 7.8 ms) and kept it there, since 87% did not fit under their lower limits. Under the shipped rules, 9.6 ms is also under the 88% line, so the step there changes only if frames are actually missed.

General rules for anything that changes the picture by itself: wide hysteresis, holds measured in time, backing off after a failed climb, a check that it does not swing (count the changes per minute in the log), and a look in a real headset before it ships.

## Graphics settings: once, on first install

A tempting fix for slow PCs is to lower the game's graphics settings automatically when frames run late. BunkerVR built exactly that, and removed it.

Players need to stay in control of their own settings. Settings that change by themselves during play look like bugs, override choices the player made on purpose, and make bug reports hard to read ("my shadows keep changing"). The version that shipped works like this:

- **On a first install only,** the game's graphics are set once to lighter values recommended for a headset.
- **Only in the main menu,** never during play.
- **Only lowering,** never raising anything the player had set lower.
- **Never again:** a flag in the mod's settings file records that it was done. A settings file from an older version, without the flag, counts as done, so updates never touch the player's graphics. An unreadable settings file also counts as done, since the choice could never be remembered.
- **Logged** in one line, and listed in the public settings documentation.

> **In BunkerVR:** the first install turns off ambient occlusion, world reflections, refraction and film grain, sets shadow detail to medium and sun shadows to two slices, and turns ground tessellation off. The tester's RTX 2070 that was held at 45 frames a second (and at 30 and 22.5 in the heaviest area) was running high graphics settings with all of these on. Since release 2.11, the mod applies the headset-recommended values again after the game's own graphics auto-detect runs. Chapter 11 covers the same feature from the installer's side ([First-start settings: lighter graphics, once](11-shipping-a-mod.md#first-start-settings-lighter-graphics-once)).

The same principle applies to any "smart" adjustment: make it a one-time default, a visible option or a tip. Dynamic resolution is the one automatic adjustment worth keeping, because it changes nothing the player set and stays at or below their own Resolution Scale.

## The runtime's own cost

The runtime's calls are not free, and they cost different amounts on different runtimes:

- **`xrEndFrame` does real work on some runtimes.** It may copy each layer's image, synchronize with the GPU, or wait.
- **Its cost grows with what you send.** More layers, bigger layers and full-size eye images cost more.
- **A test runtime hides it completely.**

> **In BunkerVR:** on the Rift, the Meta runtime's `xrEndFrame` took about 0.5 to 0.65 ms of the game's thread per frame in play, and 0.1 to 0.4 ms in the main menu. It was the largest single part of the mod's own cost there; on the test runtime it took no measurable time. The mod's whole step of handing the frame to the headset took 1.2 to 1.8 ms on the Rift in different sessions, against about 0.6 ms on the test runtime. Ideas not yet tried: fewer layers per frame, and moving the submission off the game's thread. On SteamVR the mod sends the two eye images only, in a single projection layer (chapter 3, [SteamVR's 16 swapchains](03-the-picture-in-the-headset.md#steamvrs-16-swapchains)).

Early in development, the Rift also showed the CPU time for handing the eyes over growing when the GPU was busy: 4.1 to 5.2 ms on the Rift against 2.5 ms on the test runtime. A CPU measurement can contain a wait for the GPU hidden inside a runtime or driver call. If a CPU part grows with GPU load, look there.

## A weak-GPU reference machine

The developer's PC is one data point, and usually a well-tuned one. Keep at least one weaker machine in your test set, or a tester with one who sends logs.

What to collect from it:

- The runtime, headset, refresh rate and recommended resolution (from your own log).
- The game's graphics settings, from the game's own settings file. Testers run the game's defaults, which are often the heaviest (chapter 12, [Testers run the game's defaults; you don't](12-players-and-community.md#testers-run-the-games-defaults-you-dont)).
- CPU, GPU, driver version, monitor refresh rate, Windows' hardware-accelerated GPU scheduling and Game Mode, the power plan, and any overlays and frame limiters that are running. A log collector that gathers all of this into one zip file saves a round of questions per report (chapter 11, [The logs collector](11-shipping-a-mod.md#the-logs-collector)).
- The runtime's own settings: supersampling, motion smoothing, refresh rate.
- Your per-part timing lines, so you can see whether the CPU or the GPU is late without asking.

> **In BunkerVR:** the reference machine was a tester's Core i7-8700 with an RTX 2070 and a PlayStation VR2 through SteamVR, with Motion Smoothing off. It showed what the development PC could not: a GPU-bound game at high graphics settings, which led directly to the lighter first-install graphics. Another tester's headset first ran at 60 frames a second against its 90 Hz; every frame was on time once SteamVR itself switched to 60 Hz. The cause was not in the mod's logs, which is a reason to collect the runtime's settings too.

## Pitfalls

- **Treating 45 fps with ASW as "fine":** players feel the artifacts and describe them only vaguely. Read the actual rate in the logs.
- **Lowering the resolution on a CPU-bound frame:** blurrier, not faster. Classify frames before reacting.
- **Counting the `xrWaitFrame` wait as work:** profilers show it as the biggest block, but it is idle time.
- **Reading GPU timestamps as pure GPU work in a CPU-bound frame:** the span includes the time the GPU waited for commands. Read it next to the CPU numbers.
- **Comparing against an old table:** the PC's own state changes from day to day. Build the old version again and time both on the same day.
- **Benchmarking a cold level:** the first visit is far more uneven. Warm up and throw the first run away.
- **Benchmarking a busy PC:** background programs added about 0.6 ms a frame. Close everything you can.
- **Believing one run:** the noise is 2 to 4% in some parts. Repeat, and A/B in one session.
- **Catch-up logic updates:** one slow frame becomes several. Allow at most one update per headset frame.
- **Two physics steps per frame at half rate:** half-rate frames cost more, so the runtime rarely climbs back to full rate. Step once per frame at half rate.
- **Creating or destroying shapes and entities every frame:** some engines search every shape to destroy one. Create once and move it.
- **Loading on first use during play:** milliseconds of disk access on a random frame. Preload with the level.
- **Smoothing per frame:** behavior changes when the frame rate drops. Use time constants.
- **Keeping engine pointers across the two eye drawings:** objects are destroyed in between. Reuse results, not pointers.
- **Skipping a step for the second eye without knowing all it does:** the skipped culling also fetched query results. Read the code before skipping.
- **Trusting `predictedDisplayPeriod` at half rate:** it may not show the headset's real refresh. Budget against the shortest period seen this session.
- **A twitchy dynamic resolution:** the picture swims and reprojection gets worse. Average, hold, back off, and look in a real headset.
- **Changing the player's graphics during play:** it looks like a bug and overrides their choices. Lower them once, on first install only.
- **Settings set once at start:** the game applies its own again at level loads and on every options apply. Check and correct them regularly.
- **Trusting a test runtime for compositor costs:** no reprojection, no compositor load, and an `xrEndFrame` that costs almost nothing. Confirm on real headsets.
- **Writing files on the game's thread during play:** one save caused a 344 ms stall. Buffer, and write elsewhere.

## Checklist

- [ ] The frame budget for every refresh rate you support is written down, with the compositor's share left free.
- [ ] CPU time per part is logged every 10 seconds; the `xrWaitFrame` wait is counted separately.
- [ ] GPU time comes from timestamps read back several frames later, never waited for.
- [ ] Late frames are counted and classified (CPU over, GPU wait, other), and the first of each run is logged with its parts.
- [ ] Benchmarks use a fixed spot, a warm level, an idle PC and repeated runs, and the noise level is known.
- [ ] Every speed change sits behind a switch and is A/B tested in one session.
- [ ] Each release is timed against the previous release's player build at the same spots.
- [ ] The game's logic rate matches the headset's; there is at most one logic update per frame; the logic halves when the headset halves.
- [ ] Settings the game applies again by itself (logic rate, V-Sync) are checked and corrected while VR runs.
- [ ] Nothing is created or destroyed per frame; everything created in play is preloaded with the level.
- [ ] All smoothing, timers and velocity estimates use real elapsed time.
- [ ] The second eye reuses only results that cannot differ; no engine pointers are kept across drawings.
- [ ] Dynamic resolution (if any) averages, holds, backs off after failed climbs, ignores CPU-bound frames, budgets against the shortest frame time, and was watched in a real headset.
- [ ] Graphics defaults are applied once on a first install, in the main menu, only lowering, and logged; never during play.
- [ ] The runtime's own call times (`xrEndFrame`) are measured on each runtime you support.
- [ ] A weak-GPU PC or tester is in the test set, and their logs include hardware, runtime settings and game settings.
- [ ] The public changelog states where the mod still drops to half rate.

## Further reading

- [Valve: Advanced VR Rendering Performance (Alex Vlachos, GDC 2016)](https://www.gdcvault.com/play/1023522/Advanced-VR-Rendering): Adaptive Quality, budgets, and measuring every stage
- [Valve: The Lab's renderer](https://github.com/ValveSoftware/the_lab_renderer): the Adaptive Quality implementation
- [Meta: Asynchronous SpaceWarp (PC)](https://developers.meta.com/horizon/documentation/native/pc/asynchronous-spacewarp/): how the Rift drops to 45 with ASW, and the Debug Tool's settings
- [Meta: Asynchronous Spacewarp announcement](https://developers.meta.com/horizon/blog/asynchronous-spacewarp/)
- [Introducing SteamVR Motion Smoothing](https://steamcommunity.com/games/250820/announcements/detail/1705071932992003492)
- [Meta: Tech Note: Asymmetric Field of View FAQ](https://developers.meta.com/horizon/blog/tech-note-asymmetric-field-of-view-faq/): the pixel cost of symmetric views
- [GL_ARB_timer_query](https://registry.khronos.org/OpenGL/extensions/ARB/ARB_timer_query.txt): GPU timestamps on OpenGL
- [XR_META_performance_metrics](https://registry.khronos.org/OpenXR/specs/1.1/man/html/XR_META_performance_metrics.html): an OpenXR extension for reading a Meta runtime's performance counters
- [xrWaitFrame](https://registry.khronos.org/OpenXR/specs/1.1/man/html/xrWaitFrame.html): frame pacing in the OpenXR specification
- In this guide: [03. The picture in the headset](03-the-picture-in-the-headset.md), [08. Comfort](08-comfort.md), [10. Testing without a headset](10-testing-without-a-headset.md), [12. Players and community](12-players-and-community.md), [14. Lessons and checklists](14-lessons-and-checklists.md)
