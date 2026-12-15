# 08. Comfort

A flat game moves its camera all the time: it slides you onto ladders, turns you toward a scream, shakes the view at an explosion, bobs it as you walk and plays death scenes through your eyes. On a monitor these add drama. In a headset each one is motion the inner ear does not feel, and that mismatch is what makes people sick. This chapter goes through each of those camera habits and what to do about each one, then the settings policy that decides who controls comfort: the player, never the game.

## Why a flat game's camera hurts in VR

When the eyes see the body move and the inner ear feels nothing, many people get dizzy or nauseous. The player's own head movement is always comfortable, because both senses agree. Movement the player starts with a thumbstick is tolerable for most, and comfort tools make it better. Movement the player did not start, did not expect and cannot stop is the worst. Microsoft's comfort guidance singles out vertical motion the player did not start, and Meta's locomotion guidance advises keeping acceleration brief and infrequent; in BunkerVR's testing, a rolled view was as bad as any of them.

Flat games use exactly that last kind of movement for storytelling. A camera that is also a narrative tool becomes a liability once it is strapped to someone's face.

The rule that follows, and the one every section of this chapter applies:

**The head belongs to the player.** Nothing turns, rolls, tilts or slides the view. Whatever the game does to its camera becomes a blink (a quick fade to black and back, with the move made in the dark), a screen in the world, or a sound and a buzz.

> **In BunkerVR:** this rule was learned the hard way. The game's ladder slid the player onto it over 1.25 to 1.6 s, turned them half round when they got on from the top, rolled the view up to 14 degrees and played full-body climbing animations. Every part of it disoriented in the headset. It was replaced by a blink, and the rule has applied to every game camera move since.

## Inventory every camera move the game makes

Before fixing anything, list every way the game moves its camera. Search the scripts for camera position and rotation calls, look-at calls, shakes, field-of-view changes and full-body animation calls, and play through with an eye on each. Then decide one answer per habit.

| The game's habit | Where it shows up | The VR answer |
|---|---|---|
| Slides into position | Ladders, ledges, interactions that align the player | A blink; place and turn the player in the dark |
| Forced looks and turns | A scripted look at a character, a scream, a reveal | Left out; a sound draws the eye instead |
| Roll and tilt | Ladder exits, falls, stumbles | Roll kept at 0 |
| Camera shake | Explosions, the monster's roar, shells | A haptic pulse in the hands |
| Walking bob and breathing sway | Every step, standing still | Reduced or removed |
| Field-of-view zoom | Focus moments, aiming | Nothing: the headset's field of view is fixed |
| Sway effects | Gas, after a blast | Left out with comfort on |
| Crouch and crawl camera drops | The game lowering the eye height | 1:1 with the real head, or a blink |
| Step-up snaps | Stairs, small ledges | The game's vertical motion smoothed; the real head never |
| Camera smoothing on moves | Body placed with easing over several frames | Off for moves driven by the hands |
| Full-body scenes | Using items, climbing, story moments | Rebuilt as hand mechanics, or the cinema screen |
| Knockdowns and deaths | The monster's attacks, falls | A comfort mode, a raw mode and a screen mode |
| Aim assist | Turning the body toward targets | Off while VR runs |

> **In BunkerVR:** each row was found by reading the scripts or by a tester feeling it. The forced look in the prologue (the game turns your view toward your friend over 1 to 3 s) would have turned the whole world round the player; it is left out in VR. Camera shakes became buzzes. The game's aim assist, which turned the body and tilted the camera toward targets while a gun was aimed, was a forced turn for anyone who had it switched on; it is read as off while VR runs.

## The blink

The blink is the main tool of this chapter: when the game must move the player (onto a ladder, over a ledge, to a scripted spot), do the move while the view is dark. A blink is short enough to read as a blink, not a loading screen, and it removes every frame of motion the player did not make.

Timings that have shipped:

- Gunheart's teleport: fades to black over 75 ms, then back in over 150 ms.
- BunkerVR's ladder and ledge blinks: dark over 0.1 s, the player placed, clearing over 0.15 s.
- BunkerVR's knockdown blinks: black for 0.15 s, then clearing over 0.2 s.

What to do while it is dark:

1. Move the body to where the game wants it.
2. Turn the game's camera so the target (the ladder, the ledge) is ahead of where the real head faces, not ahead of where the game camera faced. The player may be looking anywhere.
3. Keep roll at 0.
4. Skip the game's full-body animation; the player's tracked body stays as it is.
5. Fade the interface along with the eye images. Hint labels, counters and pointers left bright float in the black and break the illusion.

```cpp
// A blink: darken, do the move in the dark, clear. Time-based, so the same at
// 45 and 90 Hz. Darkness is drawn over both eyes and over every overlay.
struct Blink {
    enum Phase { Idle, Darkening, Dark, Clearing } phase = Idle;
    float t = 0, outTime = 0.10f, holdTime = 0.0f, inTime = 0.15f;
    std::function<void()> moveInDark;   // place the body, face the target, roll 0

    void Start(std::function<void()> move) {
        if (phase == Dark) { move(); return; }       // already black: move now
        moveInDark = move;
        if (phase == Idle || phase == Clearing) {    // darken from where it is
            float d = Darkness();                    // read before changing phase
            phase = Darkening; t = d * outTime;
        }
    }
    float Darkness() const {
        switch (phase) {
            case Darkening: return t / outTime;
            case Dark:      return 1.f;
            case Clearing:  return 1.f - t / inTime;
            default:        return 0.f;
        }
    }
    void Update(float dt) {
        t += dt;
        if (phase == Darkening && t >= outTime)  { phase = Dark; t = 0; if (moveInDark) moveInDark(); }
        if (phase == Dark && t >= holdTime)      { phase = Clearing; t = 0; }
        if (phase == Clearing && t >= inTime)    { phase = Idle; t = 0; }
        SetEyeDarkness(Darkness());
        SetOverlaysVisible(Darkness() < 0.5f);   // nothing floats bright in the black
    }
};
```

> **In BunkerVR:** the ladder's blink also fixed a second, hidden problem. The game moved the body with its camera smoothing on (the camera follows over about ten frames), so while the hands climbed, the view trailed the body and a held hand slid on its rung. For any move driven by the player's hands, place the camera directly.

## Make the game's own moves 1:1, or hide them

Not every camera move is a story beat. Many come from the game's movement code: crouching lowers the eye, crawling lowers it further, stairs lift it step by step. For each, choose: follow the real head 1:1, or hide the change in a blink.

> **In BunkerVR:**
> - **Standing play:** the view is always the real head. In the game's crawl (hiding places, crawlspaces) only the game's collision body shrinks; the view stays where the real head is.
> - **Seated play:** a 12 cm real duck triggers the game's full crouch, which drops the view about five times as far as the head moved. With comfort on, that drop happens in a blink, held while the view still moves faster than 0.3 m/s, for at most 1 s. The crawl's drop of 0.55 m over half a second, and the rise out of it, happen in a blink too.
> - **Stairs:** the engine lifts the camera at each step. Only the game's vertical motion is smoothed (a 0.1 s spring), never the real head's.
> - **Sways:** the tunnels' gas sway and the sway after a blast are left out with comfort on.
> - **One trap:** after the crouch blink was added, every stand-up from a standing player's own real duck blinked too, though the view never moved, because one flag was cleared before the comfort code looked at it. Test the player's own motion as well as the game's.

## The comfort vignette

A comfort vignette darkens the edges of the view during artificial movement, the movement the player makes with the sticks while standing still. In a study at Columbia University (Fernandes and Feiner, IEEE 3DUI 2016), narrowing the field of view during such movement let participants stay in VR longer and feel more comfortable, and most of them did not notice it. Meta's locomotion guidance recommends vignettes too. The vignette should react to the movement that causes the trouble (stick walking, sprinting, smooth turning) and never to the player's own movement in the room.

> **In BunkerVR:** the movement vignette closes while the sticks move or turn the player: up to three quarters of its range by how far the stick is pushed when walking, all of it when sprinting, and by the stick's push when smooth turning. It reacts only while the game's camera really moves (faster than 0.2 m/s), so a stick pushed against a wall opens it again. It closes over 0.25 s and opens over 0.4 s. Strengths: Off, Weak (clear to about 49 degrees off the middle of the view), Medium (about 38) and Strong (about 24). New players start on Weak; a settings file from before the option existed keeps it off, so an update never changes how an existing player's game feels. It is not drawn on ladders, where the hands climb, or in menus.

```cpp
// How closed the movement vignette should be this frame (0 open, 1 fully closed
// before the strength scales it). Only stick-driven motion counts.
float VignetteTarget(const Sticks& s, float cameraSpeed, bool inPlay, bool smoothTurn) {
    if (!inPlay) return 0.f;
    float want = 0.f;
    bool reallyMoving = cameraSpeed > 0.2f;              // a push into a wall moves nothing
    if (s.movePushed && reallyMoving)
        want = s.sprinting ? 1.f : 0.75f * Min(Length(s.move), 1.f);
    if (smoothTurn && fabsf(s.turnX) > 0.2f)
        want = Max(want, Min((fabsf(s.turnX) - 0.2f) / 0.8f, 1.f));
    return want;
}

// Eased by time: quick to close, slower to open.
float shown = 0.f;
void UpdateVignette(float target, float dt, int strength /*0..3*/) {
    static const float kStrength[4] = { 0.f, 0.4f, 0.7f, 1.f };
    float rate = target > shown ? dt / 0.25f : dt / 0.4f;
    shown += Clamp(target - shown, -rate, rate);
    DrawEdgeRing(shown * kStrength[strength]);           // same ring in both eyes
}
```

Draw the ring in each eye's own projection, centered on that eye's view direction, so it reads as one ring in the world rather than two misaligned ones.

## Turning: smooth and snap

Snap turning (instant steps) avoids most turning discomfort. Smooth turning feels more natural to experienced players. Offer both, with a choice of snap angles and smooth speeds. Meta's guidance on locomotion preferences recommends offering snap steps of 30, 45 and 90 degrees, and the Game Accessibility Guidelines give snap turns in 30-degree steps as an example of comfortable turning. The input side of turning is in [Turning](04-input-and-movement.md#turning).

> **In BunkerVR:** Turn Style offers Smooth and Snap; snap steps of 30, 45 (the default step), 60 and 90 degrees; smooth speeds from Slow to Very Fast. New players start on smooth turning with the weak movement vignette. Snap turning is the more comfortable start for most people, so starting on smooth turning is a choice to make on purpose, with a vignette and a clear menu option to switch.

Traps in how a mod turns:

- **Smooth turns that go through the game's mouse** inherit the game's mouse sensitivity and smoothing: the turn ramps in, runs on after the stick is released, and slows wherever the game slows looking (conversations, the monster nearby). And when a hand holds something with the game's grab, the game may use the mouse for that, so the turn has to take another path, at another speed.

  > **In BunkerVR:** each plain smooth turn made through the game's mouse is measured (mouse steps sent against how far the camera turned), and the other turning path then turns at that same rate, so a turn feels the same whether a hand holds something or not.

- **Turning during a scripted animation** turns the animation with it. In BunkerVR a stick turn with a grip button held during a kill turned the character, and the monster's kill with it, away from the monster. Stick turning is off while a knockdown, kill or death plays.
- **A snap turn moves the hands' recent positions,** which reads as a fast sideways swing. Clear the hand-speed trail on every snap turn, or a let-go right after one flings things sideways (see [Throwing: physics with an assist](07-mechanics-by-hand.md#throwing-physics-with-an-assist)).

## Head bob

A flat game's walking and breathing animations move the camera, which stands for the character's eyes. In VR the eyes are the player's own, and the player's real steps already move the head; a bob added on top moves the view in a way the player did not.

> **In BunkerVR:** Head Bob has two choices. Default cuts the step bob to about a quarter and removes the standing sway; Off removes the step bob too. The game's full motion is not offered at all. Native VR games apply the same idea to other camera motion: Resident Evil 7's VR mode does not shake the screen at all, as its developers explained in a talk at CEDEC 2016.

## Knockdowns, kills and deaths

A horror game's worst moments for comfort are its best moments for fear: the monster grabs you, throws you across the room, or kills you, and the flat game shows it through your eyes as the animated head flies. You can't remove these scenes; they are the game. You can choose how they reach the eyes.

Offer three ways, with the comfortable one as the default:

| Mode | What the player sees | For whom |
|---|---|---|
| **Comfort** (default) | Through the eyes, with blinks at the violent moments, a vignette while thrown, darkness where the view would spin | Most players |
| **No Comfort** | Through the eyes as the game moves them, with almost nothing softened | Players who want the raw scene and are not affected |
| **Cutscene Screen** | The scene on a large screen in a dark room | Players who are sensitive, or who want to watch |

> **In BunkerVR:** Comfort does this:
> - a blink (black for 0.15 s, then clearing over 0.2 s) as each knockdown, kill or death begins; a kill's turn to face the right way is made inside that blink;
> - a blink as the body lands, detected as the moment the animated head stops short;
> - the vignette closing in as the animated head speeds up;
> - the view always follows the player's real head turns; it is never held facing the scene;
> - once the monster's hand or face is over the eyes, the view goes dark over 0.3 s, like a hand over the eyes, instead of being tipped and rolled with the animated head;
> - any other death (a fall, a shot, rats, a shell, bleeding) goes dark over 0.3 s from its start, into the game's own fade.
>
> No Comfort shows the scene through the eyes as the game moves them. In some kills (from the front, from behind, on a ladder) the real head's turns are held back, so the death camera stays in front of the eyes however the head turns. Even No Comfort keeps one fade, as the body hits the floor in the monster's kills; only the kills whose drop is the kill itself (through a hole, on a ladder) are seen whole.
>
> Through the eyes, the arms play the scene's animation (grabbed, thrown) instead of following the controllers, then ease back to the controllers over 0.5 s as the player gets up. Both controllers buzz with each blow.

Getting these right took many rounds in the headset. Early versions turned the view the wrong way in the kill from behind, let the head drift off the animated body, and snapped at the end of a knockdown. Two things made the iteration fast:

- **A test page that plays each knockdown and kill on demand** in a test map, with a stand-in monster, so every variant can be seen in a minute.
- **Testing away from the middle of the play area.** Knockdowns and recenters behaved differently when the player stood away from the room's center, because the room offset was added in one place and not another. Every early test had the head at the center.

Big events that are not attacks follow the same rule. An explosion is felt in both hands and heard; it never shakes the view.

> **In BunkerVR:** at the finale's blast the view goes black at once and stays dark for about four seconds, then the game's own scene of the character getting up plays on the cinema screen.

### Horror pacing in VR

VR brings a horror game's threats much closer, and the flat game's pacing can wear players out. Valve's designers said
in an interview about Half-Life: Alyx's blind-monster chapter that players became numb to the creature when close
calls ended in death. Cory Davis, of Here They Lie, describes cycling dread, terror and relief, using audio to
foreshadow, timing scares to where the player is looking, and warning players about intensity. Capcom's Resident Evil
7 VR team walked slower in VR (4.2 km/h against 6.1 without VR), drew held weapons farther from the eyes to avoid eye
strain, and kept stick walking because teleporting broke immersion. A mod cannot redesign the game, but it can log
every chase, escape and death per session, so changes to comfort and difficulty start from data.

## Cutscenes on a virtual cinema screen

Some scenes can't become hand mechanics: long story moments, the character carried by others, events seen from a camera the player is not at. Showing them through the eyes forces the player's head along the game's camera path. Showing them on a large screen in a dark room keeps the player still.

Treat the screen as a last resort, not a first answer. Capcom's Resident Evil 7 VR team cut an opening scene of a man getting up off the floor as plainly sickening, and showed the scene of the player collapsing on a large screen in front of the player, which its developers called a last resort in their CEDEC 2016 talk. UploadVR's review of the Resident Evil 4 remake's VR mode disliked being made to watch its cutscenes on a flat theater screen. Replace with hand mechanics what can be replaced (see [Every mechanic by hand](07-mechanics-by-hand.md)), and use the screen for the rest.

> **In BunkerVR:** cutscenes play on a screen 3.4 m wide, 2.6 m away, in a dark room. The game draws the scene with its own camera and field of view; the player's head no longer moves the game's camera, only their view of the screen, and the hands and arms take no part in the scene. The climbing cutscene and the lockdown wheel's scene were replaced by hand mechanics; the story scenes stay on the screen.

How the screen comes and goes matters as much as the screen:

- **Through black.** In BunkerVR the view darkens over 0.25 s, the screen appears or disappears while it is black, it stays black 0.15 s, and it clears over 0.35 s. A change called off while darkening clears from where it was. An earlier version swapped instantly, jumping the view between the world and the dark room.
- **Going in, skip the darkening.** Games often start a scene by fading in from black a moment after it begins (0.1 to 0.2 s in this game), and a darkening still half done by then shows the world at half brightness for an instant. Going into a scene, BunkerVR shows the screen at once, black, and clears it over the fade-in.
- **Facing after the scene.** Back in the world, the direction the player faced the screen becomes the character's straight ahead, not the direction the head happens to face at that moment: a glance aside as the scene ended would turn the whole world.
- **Overlays.** Hints, subtitles and panels are left out while the view is more than half dark.
- **Screen-space effects** made for one flat image (blur, color fringes) are fine on the screen, because it shows one flat image again.

## Pausing when the headset comes off

A single-player game should pause when the player takes the headset off or opens the system menu. Meta's PC store checks recommend it (VRC.PC.Functional.3: a single-player app should pause, or otherwise react, within 10 seconds of the headset coming off or the Dash menu opening); it is a recommendation, not a requirement. Players expect it anyway, and a monster does not wait while someone answers the door.

> **In BunkerVR:** once the game has had its first input, the mod opens the game's own pause menu, the same way the game's Escape key does, when the headset has been off, or the OpenXR session has lacked focus (SteamVR's dashboard, the Meta menu), for 0.25 s. The session side of this is in [Headset off, dashboard up, session lost](03-the-picture-in-the-headset.md#headset-off-dashboard-up-session-lost). It does so once each time, and only where the game allows its menu (not in the main menu, a loading screen, the stats screen, or while a note or number lock is up); an open inventory is shut first. The headset's own Quit closes the game through its normal exit.

Two traps:

- **Inputs while unfocused.** When the system menu opens, the controller actions read as inactive, which looks exactly like both hands opening. In BunkerVR this once threw an armed grenade at the player's feet before the game had paused. Freeze the hands' state while unfocused, and when focus returns, let go of anything a hand released in the meantime quietly: no throw, no put-down.
- **What the paused world looks like.** A paused game often keeps showing its last frame, and the runtime's reprojection turns that one image with the head: no parallax, and black at the edges of the lenses. Dimming it after a moment, or showing the menu on a world-locked panel, is more comfortable. BunkerVR lists this as open work, along with level loads, during which the headset shows the runtime's own waiting screen.
- **Level loads freeze the headset if the frame loop lives in the game's swap.** Nothing reaches the headset while the game's thread loads a level. One design: a small thread takes over once the game has sent no frame for a moment, keeps calling `xrWaitFrame`, `xrBeginFrame` and `xrEndFrame` with only static, world-fixed quad layers made beforehand (a dark room and the level's name), and hands back the moment the game sends a frame. Guard every OpenXR call with one lock so the two threads never call at once, and keep all OpenGL work off that thread. In BunkerVR this is designed, not built.

## Seated play

Many players sit, by choice or by need, and seated play changes more than the eye height. The measuring side is in [Seated and standing](04-input-and-movement.md#seated-and-standing).

> **In BunkerVR:** Play Mode offers Seated and Standing. Seated, the eyes are put at the character's standing eye height when the view is recentered, and the holster moves to suit a seated body. A Height Offset of up to 20 cm either way adjusts the eye height. Crouch Depth (Shallow, Normal, Deep) sets how far the head must lower before the character crouches; the right stick crouches too. Pulling items to the hand from up to 1.5 m away is on for seated players, so things on the floor stay within reach. On a ledge, a player who cannot pull themselves up pushes the right stick up to climb over in a blink.

Rules for seated play:

- **Everything reachable from a fixed spot.** Meta's accessibility checklist recommends it (VRC.Quest.Accessibility.9: every interaction reachable from a fixed seated or standing position). Walk through every level seated and list every slot, rung, lock and valve that needs a reach; items on the floor need the pull. A tool does this faster: for every usable thing in every level, cast rays down from around it to the floor it is reached from and log its height, then drop a pretend player beside each suspect (a pit or a stair beside a thing makes it read too high). In BunkerVR nothing was out of a standing player's reach, but 109 usable things lie within 25 cm of the floor; a seated player's hand stopped 50 to 70 cm short of them, and with the stick crouch the squeeze reached them.
- **Body slots move in.** A slot behind the shoulder may be blocked by a chair back. Reviews of Resident Evil 4 VR report that its seated mode puts the holsters closer to the chest.
- **A small duck is a full crouch,** so the crouch's camera drop is large. Hide it in a blink with comfort on (see above).
- **Positions are taken on a trigger pull,** never by waiting for the player to hold still. With the Rift CV1 seated, a hand at the hip loses tracking, and a wait for stillness can drag on with no explanation.

## Screen effects that work flat but not in VR

A flat game's screen effects are drawn on one image. In VR there are two eye images, drawn from slightly different places. Two kinds of effect break:

- **Effects centered on the image's middle** (radial blur, color fringes, a zoom) land in a different place in each eye, because the middle of each eye image points at a different spot in the world.
- **Effects that blend in the previous frame** (image trails, motion blur done that way) blend in the other eye's image when both eyes are drawn in one game frame. The result is a second image offset by the distance between the eyes, which jiggles as the head moves: double vision.

See also [Per-eye screen effects](03-the-picture-in-the-headset.md#per-eye-screen-effects).

> **In BunkerVR:** at low health the game starts an image trail. A tester on another headset reported a double-vision effect when hurt that jiggled with the head. The developer had never seen it: early in the project, when the trail first doubled the image, the game's screen distortion option had been switched off by hand on the development PC, and the fix never went into the mod. Testers had the game's default, which is on. The image trail, the radial blur and the color fringes are now left out whenever the eyes are drawn separately, and kept for the cinema screen. Depth of field stays: it follows depth, so it is the same in both eyes.

Other effects to check:

- **Film grain** gives each eye different noise. Keep it off in VR.
- **Effects that belong on the face** (blood when hurt, the gas mask's view) are drawn as an overlay at the eyes, the same in both eyes, so they stay on the face. A hit indicator works better as a reddened edge on the side the hit came from, with a pulse in that hand, than as a full-screen flash.
- **Status shown as a screen effect** can move onto the body. In BunkerVR the player's hands show blood according to health, so looking at a hand shows how hurt you are, without the game's zoom and blur.
- **Underwater effects** combine all the problems: fog and light changes, a blur, a full-screen vignette as air runs out, bubbles, and splash and drip effects on the face when surfacing. The game decides "underwater" from its own camera, while the eyes are drawn from the real head, so a player who ducks, crouches by stick or stands with the eyes at the surface can be judged wrongly. BunkerVR lists this as open work. The plan: take the underwater state from the real head's height, draw the vignette and drips at the eyes the same in both, and check each effect in both eyes in a test run before deciding.

Also check the game's own options for settings that fight VR. Hide them while VR runs, read a safe value in VR, and leave the player's saved value alone for flat play.

> **In BunkerVR:** among the options hidden in VR: Aim Assist (a forced turn), Reduced Camera Motion (it zeroes every camera shake, so the mod's shake-as-a-buzz never fires), the game's own V-Sync and frame rate options (the headset sets the pace), Horizontal FOV (the headset decides), Film Grain and the screen distortion effects. The game's hint options moved onto the VR Accessibility page instead of being duplicated.

Some settings the engine reads only from its saved configuration, with no switch a script can reach. To apply a
VR-safe value without saving it, change the value in memory, call the game's own apply, and put the player's value
back at once. BunkerVR switches film grain and the game's own dynamic resolution off this way for each apply and gives
them back unsaved, and it turns film grain off on the image every frame if anything turns it on again.

## The head in a wall, and sudden jumps

### The head in a wall

Room-scale play lets the real head go where the game's body cannot: into a wall, through a door, under a table's edge. Never push the player back; moving the view against the head's motion is exactly the forced motion this chapter is about, and UploadVR's review of Layers of Fear VR criticized the forced backward movement it produced when the head came close to a wall. Fade the view in proportion to how far in the head is, so the player backs out by themselves. This also stops players peeking through walls at the monster.

> **In BunkerVR:** a wall ahead darkens the view from 25 cm away, black at 8 cm (an early version darkened too late). Above and below the head the margins are tighter, from 12 cm to black at 6 cm, measured from where the head will be a moment later so a quick rise darkens in time. Before that change, a player crouched under a table with a head 2 cm higher than usual saw the view 70% dark. Every darkening is logged with its reason. The ladder and the ledge climb use the same idea for the head coming into the wall or ledge face.

Start darkening before the camera's near plane reaches the wall, not at the wall's surface. The camera cuts away anything nearer than its near clipping plane (3.1 cm in BunkerVR's game, about 5.5 cm at the corners of the view), so a view that goes black only at the surface still shows the other side of the wall for a moment. Cast several short rays from the eyes as well: a single line from the body to the head missed walls beside the face.

```cpp
// Darken in proportion to how far the head is inside its clearance.
// DistanceToSolid casts short rays from a point and returns the nearest hit.
float HeadFade(Vec3 headNow, Vec3 headVelocity) {
    Vec3 soon = headNow + headVelocity * 0.05f;            // where it will be in a moment
    float ahead  = DistanceToSolid(headNow, kAroundDirs);  // forward and sideways rays
    float updown = DistanceToSolid(soon, kUpDownDirs);     // up and down, predicted
    float a = 1.f - Clamp((ahead  - 0.08f) / (0.25f - 0.08f), 0.f, 1.f);
    float b = 1.f - Clamp((updown - 0.06f) / (0.12f - 0.06f), 0.f, 1.f);
    return Max(a, b);                                       // 0 clear, 1 black
}
```

### Sudden jumps

Every scripted move of the player is a chance to put the view inside a wall: level starts, teleports within a level, the end of a scene, a recenter. In room-scale play the real head is rarely at the play area's middle, and code that assumes it is will place the view off by however far the player stands from the center.

Survey every one of these moves, with the test player standing off-center.

> **In BunkerVR:** level jumps sometimes put the player inside a wall. A survey used the pretend headset (BunkerVR's own test runtime, see [Testing without a headset](10-testing-without-a-headset.md)) to jump to all 45 start spots of the ten levels, with the pretend player standing 64 cm from the room's middle. Findings:
> - A jump within a level read the real head at its old place for one frame: a dim flash after 32 of 45 jumps, and the body placed up to 98 cm off the spot. Now a body move of more than 1 m in one update waits 0.15 s, then puts the view over the body. After the fix, all 45 arrivals were within 11 cm, with no darkening.
> - The room offset (how far the player has walked from the center) was never cleared on a level change, so the next level started that far from its start spot, sometimes in a wall.
> - A jump during a scene left the body's scene state on in the next level, leaving the body frozen.
>
> Tracking itself can jump too. On the Rift, the headset and both hands once moved 60-65 cm in a single frame, lifting the view above the body. Jumps of more than 20 cm in one frame, faster than 8 m/s, are now absorbed (see [A head that jumps](04-input-and-movement.md#a-head-that-jumps)). Real fast crouches must still pass, so the limit is set above what a body can do.

## Policy: who decides comfort

Comfort is part design and part settings policy. The settings policy matters as much as any blink, because a wrong default or an unexpected change undoes the work.

### Comfort is the default; "No Comfort" stays a choice

Make the comfortable way the default for every new player. Keep a raw option for players who want the full, unsoftened game and are not affected by it. Do not remove that choice in the name of comfort.

> **In BunkerVR:** Knockdown View defaults to Comfort for a new player; No Comfort and Cutscene Screen stay on the menu. The same choice also decides whether the game's crouch and crawl happen in a blink and whether sways are left out, so there is one comfort switch, not five. Comfort options are the one exception to the project's "fewer options" rule.

### Defaults change only for new players

A changed default must not change an existing player's game on update. Store each setting; when a new default arrives, apply it only where there is no saved value.

> **In BunkerVR:** when Comfort became the default, every existing player's saved No Comfort stayed No Comfort until they chose otherwise. When the movement vignette was added with Weak as the default, a settings file without that line keeps it off.

### Core mechanics are fixed; ask before adding an option

Every option is something to test, document and explain, and a long options page overwhelms players. A reviewer of an early build said exactly that. Make mechanics one intended way; offer options only for comfort and accessibility (turning, vignettes, reach, throw assist, hints, vibration, play mode). Before adding a new VR option, ask whether a better default would do instead.

> **In BunkerVR:** a whole page of hand options (finger tracking, how the gun is drawn, where ammunition comes from, weapon collision) was removed and fixed on, along with switches for jumping, room-scale movement, recentering and the number of bandage wraps.

### Never change the player's settings while they play

Settings that change by themselves look like bugs and override the player's choices. Adaptive tricks ("the frame rate dropped, so lower the shadows") belong at most in a one-time first-start default.

> **In BunkerVR:** the first time the game starts in VR after a fresh install, it lowers the game's graphics to settings recommended for a headset, once, only lowering, only in the main menu, and never again; an update keeps the player's graphics as they are. If the game's own Auto Detect runs, the recommended VR values are applied again after it. Options that clash with VR are hidden and read as a safe value while VR runs, but the saved value is never rewritten, so flat play keeps it. A frame-rate watcher that lowered graphics during play was built, and taken out again for this reason before release.

### Test with the game's default settings

Your own PC's settings drift as you develop. Every player starts from the game's defaults.

> **In BunkerVR:** the double-vision bug above existed for every tester and never on the developer's PC, because of one setting changed by hand early in the project. Since then, when a tester reports something the developer cannot see, the first step is to compare their game settings file with the developer's and with the game's original.

## Pitfalls

- **Any camera move the player did not make.** Slides, turns, rolls, shakes and zooms all disorient. Blink, buzz or leave them out.
- **Fixing the moves you noticed.** List every camera call in the scripts first, then decide each one.
- **Facing the target from the game camera's direction.** The player may be looking anywhere. Turn the camera so the target is ahead of the real head.
- **Bright overlays in a blink.** Hints and counters floating in the black break it. Fade them along with the eye images.
- **Engine camera smoothing on hand-driven moves.** The view trails and held hands slide. Place the camera directly.
- **A vignette that reacts to the player's own movement.** Only stick motion should close it, and only when the camera really moves.
- **Two turning paths at two speeds.** A smooth turn must feel the same whether a hand holds something or not.
- **Turning during scripted animations.** It turns the animation with the player. Block stick turns there.
- **Unfocused input read as release.** The system menu looks like both hands opening. Freeze the hands and release quietly on return.
- **Testing at the play area's middle only.** Room offsets hide there. Test knockdowns, recenters and level jumps off-center.
- **Screen effects centered on the image or blending in the last frame.** They differ per eye and cause double vision. Leave them out in VR or draw them per eye.
- **Pushing the head out of walls.** Fade instead, in proportion, from where the head will be a moment later.
- **The developer's own settings.** A hand-edited setting can hide a bug every player hits. Test with the game's defaults.
- **Defaults that change existing players' games.** Apply new defaults only where nothing is saved.
- **Options instead of decisions.** Each option is a test, a page and a question. Offer comfort and accessibility choices; fix the mechanics.
- **Settings changed in play.** Never; at most a one-time first-start default.
- **Treating the cinema screen as the answer.** It is the fallback. Rebuild scenes as hand mechanics where possible.
- **Removing No Comfort.** Some players want the raw game. Keep the choice.

## Checklist

- [ ] Every camera call in the game's scripts is listed, with a VR answer for each.
- [ ] Forced slides and turns happen in a blink, with the target ahead of the real head and roll at 0.
- [ ] Blinks and fades also hide every overlay.
- [ ] Camera shakes become haptic pulses; forced looks are left out.
- [ ] Crouch, crawl and stair motion follow the real head, or happen in a blink.
- [ ] The movement vignette reacts only to stick motion and has strength choices.
- [ ] Smooth and snap turning are offered; both turning paths turn at the same speed.
- [ ] Stick turning is blocked during knockdowns, kills and deaths, and snap turns clear the hand-speed trail.
- [ ] Head bob is reduced by default and can be switched off.
- [ ] Knockdowns and deaths have Comfort (default), No Comfort and Cutscene Screen.
- [ ] Cutscenes that can't become mechanics play on a screen, entered and left through black.
- [ ] The game pauses within a fraction of a second when the headset comes off or the system menu opens, and the hands do not act meanwhile.
- [ ] The whole game is playable seated, with everything in reach.
- [ ] Every screen effect is checked in both eyes; trails, radial blur, color fringes and film grain are off in VR.
- [ ] Options that clash with VR are hidden and read as safe values without rewriting saved ones.
- [ ] The head in a wall fades in proportion; it is never pushed.
- [ ] Every level start, teleport and recenter is surveyed with the player off-center.
- [ ] New defaults apply only to new settings files.
- [ ] No setting changes by itself during play.
- [ ] Testing uses the game's default settings, not the developer's.

## Further reading

- [Locomotion comfort and usability](https://developers.meta.com/horizon/design/locomotion-comfort-usability/) (Meta: vignettes, snap turns, seated play)
- [Locomotion user preferences](https://developers.meta.com/horizon/design/locomotion-user-preferences/) (Meta: snap-turn angles to offer, vignettes)
- [Accessibility checklist](https://developers.meta.com/horizon/design/accessibility-checklist/) (Meta)
- [VRC.PC.Functional.3](https://developers.meta.com/horizon/resources/vrc-pc-functional-3/) (Meta: pausing when the headset is removed; recommended, not required)
- [Comfort](https://learn.microsoft.com/en-us/windows/mixed-reality/design/comfort) (Microsoft Mixed Reality: user-initiated motion, vertical motion, head-locked content)
- [VR Comfort Settings Checklist & Glossary for Developers and Players Alike](https://www.roadtovr.com/vr-comfort-settings-checklist-glossary-developers-players/) (Road to VR)
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/full-list/) (see "Avoid VR simulation sickness triggers")
- [Dynamic Field of View Restriction Makes Virtual Reality Less Barfy](https://spectrum.ieee.org/dynamic-field-of-view-restriction-makes-virtual-reality-less-barfy) (IEEE Spectrum, on Fernandes and Feiner's study)
- [Lessons Learned From Five Years of VR Locomotion Experiments](https://www.gamedeveloper.com/design/lessons-learned-from-five-years-of-vr-locomotion-experiments) (Cloudhead Games, Game Developer)
- [Game Design Deep Dive: Making VR movement feel like a superpower in Gunheart](https://www.gamedeveloper.com/design/game-design-deep-dive-making-vr-movement-feel-like-a-superpower-in-i-gunheart-i-) (the 75 ms / 150 ms blink)
- [Capcom Is Trying To Make Sure Resident Evil 7 VR Won't Make You Sick](https://uploadvr.com/capcom-trying-make-sure-resident-evil-7-vr-wont-make-sick/) (UploadVR: slower walking, snap turning)
- Reports of the Resident Evil 7 VR talk at CEDEC 2016, in Japanese: [MoguraVR](https://www.moguravr.com/cedec-bio7-vr/) (no screen shake, unavoidable scenes on a large screen) and [Famitsu](https://www.famitsu.com/news/201608/25114111.html) (the cut and moved scenes, the screen as a last resort)
- [Resident Evil 4 remake VR mode review](https://www.uploadvr.com/resident-evil-4-remake-vr-review/) (UploadVR: the theater-screen cutscenes)
- [Layers of Fear VR review](https://uploadvr.com/layers-of-fear-vr-review/) (UploadVR: forced backward movement near walls)
- [Rebuilding Resident Evil 4: What it Took to Bring Capcom's Classic to Oculus Quest 2](https://developers.meta.com/horizon/blog/rebuilding-resident-evil-4-what-it-took-to-bring-capcoms-classic-to-oculus-quest-2/) (Meta)
- [Climbing locomotion](https://developers.meta.com/horizon/documentation/unity/unity-isdk-locomotion-climbing/) (Meta Interaction SDK: climbing by hand, finishing at a pull-up target)
