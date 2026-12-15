# 06. The body and the hands

This chapter is about the body the player sees when they look down: arms that reach for the controllers, legs that
stand under the real head, fingers that follow the real fingers, and items that sit in the hand the way a real hand
holds them. It covers inverse kinematics (IK: working out the joints from where the hands and head are), the traps a
flat game's body model sets for a VR mod, the grip data and tools that place held items, and two systems that let the
real body matter to the game: holsters on the body, and stealth at the real head's height. Players judge a VR mod by
its hands more than by anything else, so this is where polish pays most.

## Three tracked points, one body

A headset and two controllers give you three poses. Everything else (shoulders, elbows, spine, hips, knees, feet) is
a guess. You have three broad choices:

| Approach | What the player sees | Cost |
|---|---|---|
| Floating hands | Hands or controllers, nothing else | Cheapest; nothing to go wrong, nothing to look at |
| Arms only | Hands and forearms, or full arms from a hidden torso | Moderate; elbows are the hard part |
| Full body | The game's own character under the player | Highest; every guess is visible |

Whatever you choose, one rule comes first: **the hand is the truth**. Ponton et al. (CHI 2024) compared five ways of
interacting when a self-avatar's arm cannot reach the real controller: with or without a drawn controller, the
controller at its real place or attached to the hand, and an arm that stretches to always reach the controller. The
stretching arm gave the best results for embodiment, preference, proprioception and task performance. Bend, stretch
and slide everything else, but put the hand where the real hand is.

> **In BunkerVR:** the game already has a full player body (the flat game shows it when you look down), so the mod
> uses it: full arms by IK to the controllers, legs that stand and step under the real head, finger poses from the
> controllers' sensors, and items held by per-item grips. All of it is gameplay script code. The DLL reports the
> controllers' poses, buttons and finger sensors, and the scripts decide what the body does (see
> [chapter 5](05-talking-to-the-game.md)).

### When to solve

Solve the body once per frame, after the game's own animation update and after the final head pose for that frame,
then bend bones on top of what the animation produced. BunkerVR's order within one update:

1. The game's animation and bones.
2. The body turned and placed under the real head.
3. The legs.
4. The arms, in two passes; the second pass bends an arm again only if something moved.
5. What each hand touches, and what stops it.
6. Held items, placed by their grips.

Read the head for anything placed relative to it only after the game has placed its camera for this update. In
BunkerVR, on a ladder the game set its camera over its body every update, before the mod's own camera step, so a head
read earlier in the update was one step behind: every climb onto the ladder landed off, up to 78 cm out from the top.
Reading the head after the camera step centered the player within three updates.

## Placing the body under the head

Two bodies need to follow the player: the game's collision body (the capsule that bumps into walls and sets off
triggers) and the drawn body. They follow in different ways.

### The game's body follows the real head

When the player takes a real step, the game's body must come along; otherwise the camera leaves it behind and passes
through walls. BunkerVR moves the game's body once the real neck is more than 4 cm from the body's center, by at most
15 cm in one update. That limit is smaller than the body's 28 cm half-width, so the game's own collision check still
catches anything thin on the way. Up a stair, the feet rise by at most the game's step height, and never more than
35 cm. Gaps in the floor up to about 10 cm wide, such as the holes in a metal grating, count as ground; otherwise the
ray under the body falls through them and the body refuses to follow the head across. What happens when the head
goes into a wall belongs to comfort ([chapter 8](08-comfort.md)): BunkerVR darkens the view rather than pushing the
player back.

Check the ground before the body follows. A body that follows the head wherever it fits will step off a ledge when the
player only leans out to look down. Move it only where there is ground within one step below the new place. Before
BunkerVR checked this, leaning about 30 cm over an unrailed edge could carry the collision body over it, and the player
fell.

### The drawn body goes under the neck

Anchor the drawn body to a neck point, not to the eyes. When the player looks down at their own body, the eyes swing
forward and down by 10 cm or more; a body hung from the eyes would lurch forward every time they look at it.

> **In BunkerVR:** the drawn body uses a lower neck point than the crouch check in
> [chapter 4](04-input-and-movement.md#crouching-real-and-by-stick): 14 cm below and 11 cm behind the eyes, along the
> head. The whole drawn body is moved until the middle of its shoulders is 5 cm behind and 15 cm below that point, by
> at most 30 cm sideways or forward, and from 60 cm down to 30 cm up. It eases there with a 50 ms time constant (see
> [Smoothing by time, not frames](#smoothing-by-time-not-frames)), and in height it never trails by more than 2 cm,
> so the body does not sink below the view when the player stands up quickly.

Move the whole body, not each arm. The obvious fix for a shoulder that is not under the real shoulder is to move that
arm. In BunkerVR's model the shoulders sit well below and behind the eyes, and moving each arm to where a real
shoulder would be pulled every sleeve a hand's width out of the body. The skin, fixed to the torso, was drawn out into
a spike or a flap.

### Turning the body after the head

A real torso does not follow every turn of the head. The neck takes the first part of a turn, and the chest follows a
big or lasting one. VR body systems copy that with a dead zone. Godot XR Tools' player body faces the head's level
forward direction, turned toward the hands by up to 60 degrees; VRIK turns the body's root only past a set angle.

> **In BunkerVR:** the head may turn 30 degrees before the body turns after it. Past that, the body is dragged along,
> eased with a 100 ms time constant and never more than about 45 degrees behind the drag. While the stick walks, the
> body's own turn after the head goes back to zero, so the hips face the way the player walks. The body slots
> ([below](#holsters-and-body-slots)) use the same 30 degrees, so the holsters and the drawn body always agree.

### Do not twist the chest if the camera hangs on it

Some native VR bodies bend and twist the chest a little toward the hands. BunkerVR planned this and left it out, for
a reason worth checking in any game: **the game places the whole body by a point on its head**, a socket called
CameraSocket. Turning or bending the spine moves that point, the game then moves the body to make up for it, and the
player is pushed about whenever the head moves. BunkerVR's reach comes from the shoulders and a lean of the whole body
instead.

Before you bend any bone above the hips, find out what the engine places the body and the camera by, and whether that
point sits on a bone you are about to move.

The same socket causes trouble on its own. A camera point on the animated head swings round whenever the game turns
the body, because the head sits in front of the spine that the body turns about.

> **In BunkerVR:** the camera socket sits about 15 cm in front of the spine. A 45 degree snap turn moved the eyes 17
> to 21 cm sideways, and a smooth turn on the spot carried the view round a circle up to 49 cm across, still settling
> two to three seconds after the stick was released. In VR, the mod now takes only the camera's height from the
> socket (for crouches and steps) and places the camera across the floor where the game's body stands. The view
> stays still through any turn.

### Drawn at the player's size

When the world is scaled to the player's height ([chapter 4](04-input-and-movement.md#measuring-the-player)), draw the
body at the same scale; otherwise the arms come up short of the controllers for a tall player and overshoot for a
short one. BunkerVR draws the game's body at the world scale. It does not resize the arm bones on their own: arm bones
scaled separately from the body stretch the sleeves into ribbons.

## Arms by IK

VR arm solvers usually solve the arm in closed form: two bones (upper arm and forearm), a shoulder, and a target for
the wrist. The geometry is the law of cosines. The craft is everything around it: where the elbow points, what happens
at full reach, how the shoulder helps, and how the forearm twists.

### The two-bone solve

Given the shoulder, the wrist target, both bone lengths and a direction for the elbow to bend toward, the elbow's place
is fixed. The elbow lies on a circle around the shoulder-to-wrist line; `fAlong` is how far along that line the
circle's center sits, and `fAside` is the circle's radius:

```angelscript
// Two-bone arm: where the elbow goes, given the shoulder, the reach and a side for the elbow.
// fUpper, fFore: bone lengths. vDir: unit vector shoulder -> wrist target.
// fReach: the distance to the target, already clamped to at most fUpper + fFore.
// vElbowSide: the direction the elbow should bend toward (made square to vDir here).
// vOut: the arm's outward direction, used if vElbowSide lies along vDir.
cVector3f vSide = vElbowSide - vDir * cMath_Vector3Dot(vElbowSide, vDir);
if(vSide.Length() < 0.001f) vSide = vOut - vDir * cMath_Vector3Dot(vOut, vDir);   // fall back: outward
vSide.Normalize();

float fShortest = cMath_Abs(fUpper - fFore) + 0.01f;       // never fold completely flat
fReach = cMath_Max(fReach, fShortest);
float fAlong = (fUpper * fUpper - fFore * fFore + fReach * fReach) / (2.0f * fReach);
float fAside = cMath_Sqrt(cMath_Max(fUpper * fUpper - fAlong * fAlong, 0.0f));

cVector3f vElbowWanted = vShoulder + vDir * fAlong + vSide * fAside;
cVector3f vWristWanted = vShoulder + vDir * fReach;
// Then: turn the upper arm so its end lands on vElbowWanted, and the forearm so its end lands on vWristWanted.
```

When you turn the upper arm onto its new direction, also roll it about its own length so the elbow hinges the way it
does in the model's own pose. If you use only the shortest swing from wherever the animation left the arm, the roll
depends on that pose, and the elbow bends sideways or twists whenever the animation changes. Blend from the shortest
swing to the hinge-correct turn as the arm bends. Switching from one to the other at a single bend angle makes the
upper arm roll suddenly as the arm passes that angle.

### Where the elbow goes

Only the hands are tracked, so the elbow's direction is a guess from cues. Parger et al. (VRST 2018) describe
heuristics for placing the elbow from head and hand tracking alone, and their open-source VRArmIK implements them.
BunkerVR's guess uses similar cues, added to a resting direction of down, a little outward and a little back:

1. **Wrist roll.** Palm down: the elbow swings out and up. Palm up: it tucks in.
2. **Hand height.** Above the shoulder: the elbow lifts out to the side. Low: it sits a little back.
3. **Hand close to the shoulder.** At the chest, the elbow goes back beside the ribs, not out sideways.
4. **Reaching across the body.** The elbow lifts outward.
5. **Both hands together in front.** Both elbows spread and lift a little, starting when the hands are about 35 cm
   apart.

The result glides to its new direction with a 53 ms time constant, so it never snaps, and it is kept in the body's own
coordinates. Kept as a direction in the world, the elbows would lag behind whenever the body turned, then swing round
after it.

Special holds can override the guess. When BunkerVR's left hand works the shotgun's pump, the elbow is pulled toward
the line a shooter's forearm takes (behind, below and left of the fore-end), so the wrist bends the way a real wrist
does on a pump.

### Full reach without pops

As a two-bone limb straightens, the elbow's angle changes faster and faster for the same hand movement, and at full
reach it snaps straight. Animation tools call the fix soft IK: over the last few centimeters, ease the solved reach
toward the arm's full length so the arm approaches straight but never quite gets there. The easing below has the
same value and slope as the real distance where it starts, and approaches the full length exponentially:

```angelscript
// Soft reach: afDist eased toward afLongest over the last afSoft of it, never quite reaching it.
float SoftReach(float afDist, float afLongest, float afSoft)
{
    if(afSoft <= 0.0001f) return cMath_Min(afDist, afLongest);
    float fStart = afLongest - afSoft;
    if(afDist <= fStart) return afDist;
    return fStart + afSoft * (1.0f - cMath_Pow(2.718281828f, -(afDist - fStart) / afSoft));
}
```

BunkerVR eases the arms over the last 8% of their length. Soft reach leaves the hand a little short of the
controller, which breaks the "hand is the truth" rule, so BunkerVR makes up the difference in this order:

1. **Stretch the arm**, up to 1.15 times its length, by moving each bone outward along the arm, never by scaling a
   bone. A scaled upper arm does not carry the bones after it, so the arm stops short and the cuff between them is
   drawn out like a noodle. Moved bones lengthen the sleeve evenly from shoulder to wrist.
2. **Slide the arm out from its collar bone**, by at most 25 cm. Moved by the collar bone, the shoulder's skin comes
   along; moved by the upper arm's own bone, the skin stays on the body and is drawn into a spike.
3. **Lean the whole body** toward the reach (a 39 ms time constant into the lean, 0.74 s back).
4. **Past all that, leave the hand short.** A hand a meter beyond reach is a tracking jump, not a reach, and tearing
   the sleeve off the body to follow it looks far worse than a hand that falls short for a frame.

The opposite case needs a limit too. BunkerVR never lets the hand come nearer to the shoulder than 35% of the arm's
length. With a gun held up to the face, the arm would otherwise fold right up, with the elbow and upper arm in front
of the eyes. The shoulder backs away from the hand instead.

### Shoulders

A real shoulder rises and comes forward when the hand reaches high or far. VRArmIK's shoulder rule turns the clavicle
(collar bone) up or forward once the hand is more than half an arm's length above or in front of the shoulder, by
30 degrees for each arm's length beyond that, capped at 33 degrees. BunkerVR uses the same shape: 30 degrees per
arm's length past half a reach, at most 30 degrees each way. Real clavicles move less than that, but the game's
clavicle bone has to stand in for the shoulder blade as well.

### Forearm twist

A real forearm rolls about 75 to 85 degrees each way, and the roll happens along the forearm; the wrist itself only
bends. If the hand's whole rotation goes into the wrist bone, the wrist wrings like a candy wrapper. Split the hand's
rotation into a swing (bending at the wrist) and a twist (about the forearm's axis), and spread the twist along the
forearm's twist bones, increasing toward the wrist.

Measure the twist from the rotation itself, with a swing-twist decomposition of its quaternion: project the
quaternion's vector part onto the forearm's axis and normalize it together with the scalar part, and the result is
the twist. Do not measure it by projecting one of the hand's axes: that result changes with the swing, and it must
switch to another axis as the first one comes near the forearm's line, which makes the twist jump. Some solvers also
pass roll beyond about 90 degrees to the elbow's swivel instead.

### Start from a clean pose every frame

A flat game animates its arms for every held item and for walking. Bend an arm from a swinging walk pose or from an
item's raised pose, and it twists, shakes and looks broken at the shoulder. BunkerVR learns each arm's resting chain
(collar bone to wrist) from the game's own pose with both hands empty and the arm hanging, and starts every bend from
that chain. It learns the chain again whenever the player stands still with empty hands, and never while anything
hangs on the hand or the game is in a special state, because an animation partway through can hold the arm in a pose
that looks like rest but is not.

## Legs and feet

Legs are hard, because a real step is fast and the head alone says little about where the feet are. Dead and
Buried's developers chose to keep the feet planted and let the head drift a little, because floating feet look worse
to other players than small errors at the head. The usual design, which BunkerVR follows:

- **Planted feet that step by rules.** A foot steps once it is 22 cm from where the body wants it, or turned about 26
  degrees from the body's facing. A step takes 0.3 s and lifts the foot 8 cm at its middle; it takes 0.2 s while the
  stick turns the body. A turn of more than about 20 degrees in one update is a snap turn, and both feet are carried
  round with it.
- **Stick walking plays the walk animation; real steps are procedural.** As walking starts, the feet ease from where
  they stand into the walk's positions over 0.15 s instead of snapping.
- **Ground under each foot by a ray.** BunkerVR's ray counts the ground and anything heavy, looks past bodies and light
  loose objects, and ignores anything well above the floor (a table is not stood on).
- **Legs fitted only when it is safe.** The legs' length under the hips is fitted only on flat ground, standing
  still, with the hips settled. A fit taken while the character dropped onto the floor after a level change came out
  short, and the legs stayed bent as if kneeling. Do not make the first fit wait for a level head: players look down
  at their legs the moment they arrive, so a fresh fit is taken while they look down. Only growing an existing fit
  waits for the head to be within about 30 degrees of level, because a head bowed or tipped far back lifts the neck
  point the body hangs from.
- **Make the VR body the default, not a list of states.** If your body code runs only in a listed set of the game's
  player states, any state missing from the list falls back to the game's own behavior. In BunkerVR, when the mod's
  legs were off, the game's own foot placement lifted the drawn body 29 cm, and the view, which hangs on the body's
  eyes, floated with it: in the reading, number-lock and storage-box states, and again later for the fuse, whose new
  state was missing from the list. Make the VR behavior the default and list the exceptions instead.
- **Soft reach for legs too.** A standing leg is nearly straight, so its knee snapped as the head bobbed, until the
  last 4% of the leg's reach was eased like the arms'. Legs stretch up to 1.12 times their length before a foot leaves
  its place. The knee's direction is blended across the bend, never switched.

Small touches matter: a step taken while turning on the spot (the body moved less than 15 cm since that foot landed)
plays a quieter footstep than a walking step.

## Fingers from the controllers

Touch controllers report more than buttons. They give analog grip and trigger values, and capacitive sensors know
whether the index finger rests on the trigger and whether the thumb rests on the stick, a face button or the thumb
rest. That is enough for four readable poses: an open hand, a fist, a pointing finger and a thumbs-up. Meta's
"Implementing Quality Hands With Oculus Touch" describes samples that blend grip, point and thumbs-up poses the same
way.

> **In BunkerVR:** for an empty hand,
>
> - the three outer fingers follow the grip;
> - the index finger is straight while it is off the trigger, lightly bent (0.3) while it rests on it, and closes as
>   the trigger is pulled;
> - the thumb is out while it touches nothing, and folds in while it rests on something: partway on an open hand,
>   fully on a fist.
>
> On controllers without a trigger sensor, the index finger closes with the fist.

```cpp
// Finger curls (0 open, 1 closed) for an empty hand, from Touch's values and sensors.
void FingerTargets(float grip, float trigger, bool triggerTouched, bool thumbTouched, float out[3])
{
    out[2] = grip;                                                     // middle, ring, little
    out[1] = triggerTouched ? 0.3f + 0.7f * trigger : 0.0f;            // index: points when lifted
    float fist = std::max(out[1], out[2]);
    out[0] = thumbTouched ? 0.45f + 0.55f * fist : 0.0f;               // thumb: up when lifted
}

// Move each finger toward its target at a fixed rate per second, not a fixed share per frame.
void StepFingers(float curl[3], const float target[3], float seconds)
{
    const float rate = 14.4f;                                          // a full close in about 70 ms
    float step = rate * std::min(seconds, 0.1f);
    for (int i = 0; i < 3; ++i)
        curl[i] += std::clamp(target[i] - curl[i], -step, step);
}
```

Two refinements:

- **Rate-limit by time.** Fingers that jump straight to the sensor value flicker. BunkerVR's fingers move at most at
  a rate that makes a full close take about 70 ms, measured in seconds, not frames. For comparison, SteamVR's Unity
  plugin blends a hand to an authored pose over 0.1 s by default.
- **Poses from context.** Some jobs set the fingers whatever the controller says. A BunkerVR hand within 25 cm of a
  number lock points by itself (and keeps pointing until it is 32 cm away), so the fingertip can turn the rollers. A
  left hand carrying a bullet to the revolver pinches it between thumb and index finger.

Index controllers sense each finger separately, and OpenXR has extensions for hand-joint data shaped to a controller.
BunkerVR uses the same three-part mapping on every controller.

## Hands that stop at walls

A tracked hand goes wherever the real hand goes, including into walls. Studies of virtual grasping by Prachyabrued
and Borst, among others, found that most users prefer a hand that stops at an object's surface, even though letting it
pass through can make grasping more precise. Research on hand redirection (Zenner and Krueger, IEEE VR 2019) found
that a drawn hand moved off the real hand by up to about 4.5 degrees during a reach went unnoticed. That leaves room
to stop a hand at a wall without the player feeling it.

> **In BunkerVR:** each empty hand carries two small collision spheres: one of 3.5 cm radius round the palm, and one
> of 2.5 cm radius round the fingers, 6 cm ahead of the palm with the hand open. Each frame, the spheres move toward
> the real hand in steps of at most 1.5 cm, with up to ten checks a frame plus enough to cover the player's own
> movement. A step that cannot be pushed clear is not taken, so the hand never passes through anything; pushed along
> a surface, it slides. A hand held back by more than 30 cm goes straight to the real hand, if that place is clear and
> in sight. A hand held back by more than a meter for two seconds starts again at the real hand. A palm that moves
> more than 30 cm in one frame has jumped (a snap turn, for example), and the spheres go with it.

Size collision shapes to the size the hands are drawn at. BunkerVR's spheres once scaled with a separate arm scale
(always 1) while the hands were drawn at the world scale (about 1.16 for that player), so the drawn hands sank 16%
into a wall.

Check how the flat game draws its first-person arms. Many games draw them in a pass or layer of their own, so they
never clip into walls on a monitor; in a headset they must be drawn as part of the world. BunkerVR keeps the arms,
hands and held items on the world's render layer every frame.

### Why BunkerVR has no ghost hands

A common companion to stopped hands is a ghost hand: a see-through hand drawn at the real controller while the solid
hand waits at the wall. BunkerVR built one, with an option to turn it off, and then removed both. In the headset it
looked bad, and it showed far more often than expected: both hands at once while crouching under a table, and during
fast turns. A ghost hand answers a question players rarely ask. Cheaper answers are to bring a held-back hand home
quickly (the 30 cm rule above) and to make contact felt: a light buzz when a hand first touches something, and
BunkerVR's "can take" double tick when the hand can grab it. Feedback at contact works: Boldt et al. (IEEE VR 2018)
found that combined sound, visual and vibration feedback at virtual walls stopped 87% of their participants from
walking through the walls, where most participants without feedback walked through.

Hands that stop at walls can also sound on them. Frictional's open-source HPL1 engine shows the usual pattern for
scrape sounds: a material's scrape starts above a sliding speed (0.6 m/s by default) and stops only near standstill
(0.02 m/s), so it never flickers; it fades in and out, and its pitch rises with speed (0.7 times at 1 m/s or less,
twice at 3 m/s or more). For hands, count only the speed along the surface, ignore tracking tremble, keep a hand that
rests on or pushes into a wall quiet, let a held thing scrape with its own material, and decide whether monsters hear
it. Read the game's material table first: in BunkerVR's game only props have scrape sounds, so a hand's scrape would
pick its sound by the surface's footstep type. This is research, not built.

## Held items

### The socket trap: check the hand against the controller first

Flat games hang a held item on a socket bone in the hand, and each item's holding animation moves that socket to suit
the item. If you put the hand on the controller by that socket, the hand moves off the controller whenever the item
changes.

> **In BunkerVR:** the game's hand socket moves up to about 13 cm inside the hand with the empty bottle's holding
> animation, so a hand placed on the controller by the socket was drawn 13 cm off it. Items and hands looked "offset
> from the controller" through several rounds of fixes before the cause was found. Two changes fixed it:
>
> - The hand is placed on the controller by the palm point learned with the hand empty, not by the socket.
> - Items the mod places itself are taken off the socket and placed by their grip every update. In this engine, an
>   item attached to the socket ignored any position set by script.
>
> The palm point is learned only with both hands empty, the arm hanging and the player in ordinary play. The game can
> report an empty hand while the shotgun is still being put away from it, and a palm point learned at that moment was
> about 25 cm off. Until the palm point has been learned, a typical position is used.

When a held item looks wrong, compare the drawn hand with the controller before you touch the item's placement. Most
"the item is in the wrong place" reports turn out to be "the hand is in the wrong place".

Look also for scripted moments where the game hangs something big on a hand socket: a carried person, a crate, a rope.
With that arm following the controller, the carried thing swings with every hand movement. Give that arm back to the
game's own animation for the scene, and keep the other hand the player's. In BunkerVR's prologue the character
carries a wounded friend over the shoulder, hung on the left hand's socket; the left arm keeps the game's carry pose
for that stretch, while the right hand stays on its controller.

### A grips file

Give every held item, in each hand, a placement and a finger pose, kept in a plain text file that the game reads and a
tool writes.

> **In BunkerVR:** `BunkerVR_grips.txt` has one line per pose. A placement says where the item's center sits from the
> middle of the palm, in centimeters along the hand's own directions (forward, up, right), and how it is turned
> (turned right, tipped up, leaning right, in degrees). A finger pose is five curls (thumb to little finger, 0
> straight to 1 closed), five sideways spreads in degrees, and how cupped the palm is. Two lines from the file:
>
>     Medkit right: place -0.3 -0.1 -8.1 -90 0 -56; fingers 0.30 0.55 0.57 0.50 0.40; spread 35 -5 0 4 8; cup 0.30
>     Fuse right: place 7.0 3.0 -2.5 180 0 0; fingers 0.31 0.27 0.48 0.82 0.85; spread 33 31 26 8 14; cup 0.55
>
> Besides the 33 items, the file has "hands at work" poses: steadying the gun, carrying a bullet, pulling the
> flashlight's cord, holding a door handle, holding a loose object, working the shotgun's pump, a grenade's ring on the
> index finger. Anything without a line is left as the game has it.

### A pose tool, and close-ups from every side

Editing numbers in a text file while wearing a headset does not work. BunkerVR has a hand poses tool: a developer
window on the PC, opened with F11, made with Dear ImGui in a Direct3D 11 window of its own that runs on its own thread
inside the game. It lists every pose for each hand, draws the hand from the palm side and from the side with fingers
you can drag, mirrors a pose to the other hand, sets an item's position and rotation, and points a camera at the hand
from any angle, so the PC's screen shows it while the headset is off. "Freeze my hands" holds the hands where they are
while you work. Every change shows in the game at once, and Save writes the grips file. The same poses can be edited in
the headset on the mod's Grips page. The tool's source is in the public repository (`src/posetool.cpp`).

Two rules came out of using it:

- **Every grip needs its own finger pose.** Without one, the fingers follow the controller's squeeze and close into
  the item in the headset, while an automated test (with no squeeze) shows a relaxed open hand and looks fine.
- **Look from every side, including the fingers' side.** A grip that only looks right from the eyes is not done. The
  game's own way of hanging the medkit in the hand put the fingers over the bag's opening. The grip now holds the bag
  by the middle of its bottom edge, fingers round its back and thumb on its front, checked in close-up images from the
  front, both sides and above.

For the fingers themselves, SteamVR's Skeleton Poser offers a useful model: each object has one or more authored
poses, and each finger has a rule. A finger can be Static (held at the pose), Free (following the controller),
Extend (free to open from the pose but not to close past it) or Contract (free to close but not to open past the pose).
Lone Echo's hands, described in Ready At Dawn's GDC 2017 talk, are the best-known documented case of hand poses
generated procedurally to grab arbitrary surfaces. BunkerVR's grips are authored: one pose per item and hand.

A middle way between live finger solving and fixed poses: fit each finger once per item, offline, against the item's
own shape, stepping the finger along its curl with a finger-wide sphere, and store the curl where it stops in the
grip. At run time the finger follows the controller but never closes past that stop, so nothing clips by construction
and nothing is solved per frame. Live solving has a cost: Hand Physics Lab's developer named physics (simulated finger
bodies, interactable objects, constraints) as the main CPU bottleneck, and added predefined snap positions on specific
objects. In BunkerVR the offline fit is proposed, not built.

### Grip offsets are world-sized

A held item is drawn at the size of the hand that holds it, and the hand is drawn at the world scale. A grip measured
in the pose tool is therefore already at that size. A grip worked out any other way (from the item's model, from the
game's own animation, from real-world measurements) is life-sized, and its offsets must be multiplied by the world
scale. Angles need no change.

> **In BunkerVR:** one computed grip was multiplied by the world scale times an old arm scale (1.394 in all) instead
> of by the world scale alone (1.162 for that player), and it put the fuel can's handle bar 8 cm below the fist. The
> right number was proved from the game's own log: a bone's logged position relative to the palm matched the model's
> position times 1.162 to within a millimeter.

The same trap works in reverse for distances. A limit written in "real meters" (such as how far the head may move from
a lock before the lock lets go) but compared with game-world distances is too tight by the world scale. BunkerVR's
number lock had a 1.0 m head limit that came out as 0.89 m of real distance at a world scale of 1.122, about one arm's
reach, so locks let go the moment they were touched at arm's length.

```angelscript
// Life-sized offsets (from a model or animation) into a grip: multiply by the world scale.
cVector3f GripFromLifeSize(const cVector3f &in avLifeOffset, float afWorldScale)
{
    return avLifeOffset * afWorldScale;   // angles are unchanged
}

// A "real meters" limit against game-world distances: divide the game distance first.
bool HeadStillNear(const cVector3f &in avHead, const cVector3f &in avLock, float afWorldScale)
{
    const float fRealLimit = 1.0f;        // meters the player really moves
    return (avHead - avLock).Length() / afWorldScale < fRealLimit;
}
```

Label every distance in your code with the space it is measured in: real meters, game meters, or "at the hands' size".

## Matrix pitfalls

Body code is mostly rotations, and an engine's matrix helpers may not mean what their names suggest. In HPL3's
scripts, a matrix's `GetRight()`, `GetUp()` and `GetForward()` return its **rows**, but a placed object's own axes in
the world are its **columns**. For an object with no rotation the two agree, which is why the mistake survives early
tests. The rows of a rotation matrix are the axes of the inverse rotation, so on a turned hand they turn the opposite
way.

> **In BunkerVR:** the finale's wing nuts were turned by the hand's "right" axis read from a row, and tightened with
> a twist to the left. The fix reads the hand's true axes as columns.

```angelscript
// The palm's own right axis in the world: its first column, not its first row.
cVector3f vRightWrong = mtxPalm.GetRight();                                 // a row: wrong on a turned hand
cVector3f vRight = cMath_MatrixMul3x3(mtxPalm, cVector3f(1.0f, 0.0f, 0.0f)); // true axis
cVector3f vUp    = cMath_MatrixMul3x3(mtxPalm, cVector3f(0.0f, 1.0f, 0.0f));
cVector3f vBack  = cMath_MatrixMul3x3(mtxPalm, cVector3f(0.0f, 0.0f, 1.0f));
// To build a matrix from three axes with this API: set them as rows, then take the inverse.
```

Check every convention once, with a test, before you rely on it: rotate something 90 degrees about the vertical axis
and print where +X goes. In HPL3, `cMath_MatrixRotateY` with a positive angle turns anticlockwise as seen from above.
BunkerVR pins such facts in script tests that run its real script code with the engine's maths reproduced exactly, so
a later change cannot quietly flip one.

## Smoothing by time, not frames

A smoothing step written as "move a tenth of the way each update" behaves differently at every frame rate. A Rift
that drops to 45 frames a second halves the speed of every such filter, and a 120 Hz headset speeds them up.
BunkerVR's early body had several: the elbow's glide at 10% per pass (two passes a frame), the chest's 20% per
update, the lean's 25%, and the finger curls per frame. At 45 updates a second, the whole body moved half as quickly.

Write every filter with a time constant. With time constant tau, a value moves `1 - exp(-dt / tau)` of the remaining
way in a step of `dt` seconds, so two steps of `dt` move it exactly as far as one step of `2 * dt`:

```angelscript
// The share of the way a smoothed value moves in afTimeStep seconds toward its target,
// with time constant afTau: the same feel at any update rate.
float EaseShare(float afTimeStep, float afTau)
{
    if(afTau <= 0.0f) return 1.0f;
    if(afTimeStep <= 0.0f) return 0.0f;
    return 1.0f - cMath_Pow(2.718281828f, -afTimeStep / afTau);
}

// Use: vElbow = vElbow + (vWanted - vElbow) * EaseShare(fStep, 0.053f);
```

> **In BunkerVR:** the elbow glides with a 53 ms time constant, the chest moves under the neck with 50 ms, the body
> turns after the head with 100 ms, and a lean into a reach uses 39 ms in and 0.74 s back. The fingers move at a fixed
> rate per second. A second pass in the same frame adds nothing, because each pass is driven by the game's time since
> the last pass.

Keep smoothing off the hand's position. The hand is the truth; smooth the guesses around it (elbows, torso, feet),
not the tracked point. A torso may lag the head a little without the player feeling it, as long as the neck stays
under the head. For a sense of scale: Waltemate et al. (VRST 2016) found, with a full-body avatar in a virtual mirror,
that the sense of agency and body ownership began to decline only above about 125 ms of latency, while motor
performance suffered above about 75 ms.

Test filters at both rates. BunkerVR's pretend headset, its own OpenXR runtime for testing
([chapter 10](10-testing-without-a-headset.md)), runs the real game at 90 and at 45 frames a second. Its sprint test
measured the drawn palms staying within 2 cm of the controllers at both rates.

## Hiding the body

A body is not always welcome.

- **Close-up screens.** The flat game hides the player's body for its number-lock close-up. BunkerVR does the same for
  its book (the inventory and the storage box): while the book is open, the body and everything attached to it is
  hidden, and the room behind is blurred with the world's depth of field. Left visible, the arms would be blurred along
  with the room. The mod sets both at once, because the game may be paused, which stops its own fades.
- **Lying down.** When the head comes down near the hips (in a knockdown), the torso is hidden. It is shown again
  once the head is well above the hips, with a gap between the two thresholds.
- **Scripted moments.** In a first-person knockdown, kill or death, both arms follow the game's animation, then return
  to the controllers over 0.5 s.
- **Lost tracking.** BunkerVR would fade a hand that lost tracking, but in this model both hands are one mesh part and
  both arms another, so one hand cannot be faded alone. The lost hand is held where it was instead
  ([chapter 4](04-input-and-movement.md#tracking-glitches)). Check what your model's mesh parts allow before
  designing around them.

## Holsters and body slots

Body slots let the player keep things on their body and take them back by reaching: a revolver at the hip, ammunition
in a pouch, a long gun over the shoulder. In Half-Life: Alyx the player takes ammunition from a backpack over the
shoulder; Hot Dogs, Horseshoes & Hand Grenades has its quickbelt. The usual failure of body slots is the hand taking
from, or putting into, the wrong slot.

> **In BunkerVR:** the revolver sits at the right hip, bullets in a pouch at the left hip, the shotgun over the right
> shoulder, the flashlight at the left chest, and one item of the player's choice at the right chest. Player Setup
> places the holster, the pouch and the flashlight where the player's hand is when they pull its trigger, measured
> from the neck along the direction the player faces; seated play moves the holster to suit.

A study of VR inventory design (Cmentowski and Krekhov, IEEE Conference on Games 2021) interviewed twelve developers;
one found belts awkward and backpacks game-stopping, and wrist-based slots the best so far. Half-Life: Alyx keeps ammunition over the shoulder, matched to the gun in hand.

The lessons:

- **Slots follow the torso, not the head.** When slots were placed by the head, looking left with the shotgun held
  swung the shoulder slot onto the gun hand, which put the gun away. BunkerVR's slots turn with the torso's 30-degree
  dead zone, the same as the drawn body, so a head turned to look aside leaves them where a real holster would be.
- **Answer every squeeze.** Give a light tick as the hand arrives at a slot that can act (at most once in 0.3 s, so a
  hand resting at the edge of the zone does not rattle), a firm pulse when the slot acts, and a soft tap when it has
  nothing to do. A squeeze met with nothing feels broken.
- **A slot must not swallow squeezes.** BunkerVR's hip zone once took every right-hand squeeze inside it, so crouching
  to pick up ammunition by the right foot drew or holstered the revolver. A slot now acts only when the hand touches
  nothing it can take.
- **Keep zones apart**, and size the defaults for the body: BunkerVR's hip zone has a 22 cm radius.

## Real-height stealth

If the player crouches behind a crate for real, the game should agree that they are hidden. A flat game decides
visibility from the character's standing or crouched height, a fixed number. In VR, the player's real head can be
anywhere in between.

> **In BunkerVR:** the engine judges whether a creature can see the player by casting rays to a column that runs from
> the feet to the game's eye height (1.85 m standing, 1.05 m crouched, in game meters). The mod moves the top of that
> column and the eye point to the real head's height, so a real crouch behind cover hides the player, and a head raised
> to peek over it can be seen. This is switched off where the body does not follow the head: during camera
> animations, on ladders, while crawling, and while the view is darkened.

Give stealth its own test map. In BunkerVR, four walls 0.9, 1.2, 1.5 and 1.8 m high stand between the player and a
still monster, and two lamps show at a glance whether it sees the player by the real head and by the game's own fixed
height. Crouched behind the 0.9 m wall, the real head is hidden where the game's crouch height would be seen; stretched
up behind the 1.8 m wall, the real head is seen where the game's height would not be.

Noise can follow the real body too. Cmentowski et al. (IEEE VR 2021) studied sneaking as a VR input and found that
tracking every footstep is not necessary: a more abstract method based on the player's intention gave the same
experience, with clearer feedback.

> **In BunkerVR:** each real step's pace sets its noise. A careful step (slower than 0.45 game meters a second, about
> 0.4 m/s in the room at a world scale of 1.162) plays as the game's sneaking step, heard within 2 m. A hurried one
> (faster than 1.8 game meters a second, about 1.55 m/s in the room) plays as its running step, heard within 10 m. In
> between is a walking step, heard within 3 m. Anything faster than 5 game meters a second is the game moving the body
> (a jump, a push), not a pace. In the dark, how low the real head is also shortens the creature's sight range.

Check how enemies aim, not only how they see. Scripted shooters often aim the shots that are meant to hit at the game
camera's position, and keep firing until one lands.

> **In BunkerVR:** the trench soldiers, a shotgunner and a sniper aimed at the game camera's position. In VR that
> point was not always inside the 0.56 m wide capsule that bullets hit and that follows the real neck, so a player
> sitting, or leaning away from the middle of the play area, took no damage while being shot, and the soldiers kept
> firing. Every script that aims at the player now aims at the real eyes' position inside the capsule.

The design rule behind all of this: **a VR convenience must not make the game easier than the flat game.** Real
crouching is a skill the player brings, so it may help them; a silent sprint or a reach through a wall would only make
the game easier, so it may not.

That rule includes checking that a hand could really get to what it acts on. A tracked hand can reach through a wall
that the drawn hand cannot pass.

> **In BunkerVR:** buttons and door bolts are worked by the real controller's palm, so a player could once slide a
> bolt on the far side of a closed door. A hand now acts only if there is a clear line from the real head to the spot,
> or a level line from the game's body at that height (to reach under a table), or, for a button press, a clear line
> from the head to a point 15 cm in front of the button. Walls, doors and anything of 20 kg or more block that line;
> light loose objects do not.

## Pitfalls

- **A hand placed anywhere but at the controller** breaks embodiment. Stretch, slide and lean the arm instead.
- **Hanging the body from the eyes** makes it lurch whenever the player looks down. Anchor it to a neck point.
- **Moving each arm to a real shoulder** pulls the sleeves out of the body. Move the whole body under the neck.
- **Twisting the spine** when the engine places the body by a point on the head pushes the player about. Find the
  placement point before bending anything above it.
- **A camera point on the animated head** swings the view whenever the body turns. Take only its height.
- **Scaling a bone** to lengthen a limb leaves the next bone behind and stretches the skin. Move bones along the limb.
- **Solving straight to full reach** pops the elbow and knee. Use soft reach.
- **An elbow direction kept in world space** trails when the body turns. Keep it in the body's coordinates.
- **Bending from the animated pose** makes arms twist with walk cycles and item animations. Start from a learned rest
  pose every frame.
- **Putting the hand on the controller by the item socket** draws it off the controller as items change. Use the empty
  hand's palm point; check the hand against the controller first.
- **A grip without its own finger pose** closes the fingers into the item in the headset while tests look fine. Give
  every grip a pose and check it from every side.
- **Life-sized offsets** in a world-scaled body are off by the world scale; "real meter" limits compared with game
  distances are too tight by it. Label the space of every distance.
- **`GetRight()` on an HPL3 matrix** is a row, not the right axis. Read axes as columns, and test conventions once.
- **A share per frame** smooths at a different speed at 45 and 90 frames a second. Use time constants.
- **Collision shapes at the wrong scale** stop hands short or let them sink. Size them as the hands are drawn.
- **A ghost hand** shows far more often than you expect. Bring held-back hands home quickly and make contact felt.
- **Slots that follow the head** drift under the other hand. Turn them with the torso.
- **A slot zone that takes every squeeze** steals pick-ups near it. Act only when the hand touches nothing it can take.
- **Enemies that aim at the game camera** miss a player whose real head is elsewhere. Aim at the real eyes.

## Checklist

- [ ] The body solved once per frame, after the animation update and the final head pose.
- [ ] The game's body follows the real neck in bounded steps; the drawn body is moved whole under the neck.
- [ ] A torso dead zone, eased by time, shared with the body slots.
- [ ] The engine's body and camera placement point found before any spine bone is bent; the camera kept off a
      swinging head socket.
- [ ] The body drawn at the world scale; no bone scaled on its own.
- [ ] Two-bone arms with a hinge-correct roll, and an elbow guessed from several cues and glided by time.
- [ ] Soft reach, stretch by moving bones, a bounded slide from the collar bone, a lean, and a nearest limit.
- [ ] Shoulders that rise and come forward on high or far reaches; forearm twist split from the wrist's swing.
- [ ] Arms bent from a learned rest pose, learned only in safe states.
- [ ] Feet that plant and step on distance and angle, carried on snap turns, eased into the walk; legs fitted only
      on flat ground; soft reach on the knees.
- [ ] Finger poses from the grip, trigger and touch sensors, rate-limited by time, with poses from context.
- [ ] Hands stopped at walls by small shapes at the drawn size, returning home quickly; arms drawn in the world.
- [ ] Held items placed by per-item, per-hand grips; the hand placed by its empty palm point.
- [ ] Every grip with its own finger pose, checked in close-ups from every side.
- [ ] Every distance labeled real, game or hand-sized; computed grips multiplied by the world scale.
- [ ] Matrix conventions tested once and pinned by a test.
- [ ] Every filter written with a time constant and checked at 45 and 90 frames a second.
- [ ] The body hidden for close-up screens and when lying down.
- [ ] Body slots placed by the player on a trigger pull, following the torso, answering every squeeze.
- [ ] Creatures' sight, aim and step noise follow the real body, and hands act only on what they could really reach,
      without making the game easier than flat.

## Further reading

- Ponton, Keshavarz, Beacco and Pelechano, [Stretch your reach: Studying Self-Avatar and Controller Misalignment in
  Virtual Reality Interaction](https://doi.org/10.1145/3613904.3642268) (CHI 2024; also
  [on arXiv](https://arxiv.org/abs/2407.08011)).
- Parger, Mueller, Schmalstieg and Steinberger, [Human upper-body inverse kinematics for increased embodiment in
  consumer-grade virtual reality](https://doi.org/10.1145/3281505.3281529) (VRST 2018), and its open-source Unity
  implementation, [VRArmIK](https://github.com/dabeschte/VRArmIK) (MIT).
- [Godot XR Tools](https://github.com/GodotVR/godot-xr-tools) (MIT): its
  [player body](https://github.com/GodotVR/godot-xr-tools/blob/master/addons/godot-xr-tools/player/player_body.gd)
  shows a torso that follows the head and turns toward the hands.
- [Developer Perspectives: Character Animation in 'Dead and Buried'](https://developers.meta.com/horizon/blog/developer-perspectives-character-animation-in-dead-and-buried/)
  (Meta): full-body IK from a headset and two controllers, with planted feet.
- [SteamVR Skeleton Poser](https://valvesoftware.github.io/steamvr_unity_plugin/articles/Skeleton-Poser.html) (Valve):
  authored hand poses with per-finger rules.
- [Implementing Quality Hands With Oculus Touch](https://developers.meta.com/horizon/blog/implementing-quality-hands-with-oculus-touch/)
  (Meta): grip, point and thumbs-up poses from Touch input.
- [Grab specs](https://developers.meta.com/horizon/design/grab_specs/) (Meta): targeting, selection, alignment and
  release numbers for grab interactions.
- Copenhaver, [It's All in the Hands: VR Animation and Locomotion Systems in 'Lone Echo'](https://www.gdcvault.com/play/1024446)
  (GDC 2017).
- Prachyabrued and Borst, [Visual interpenetration tradeoffs in whole-hand virtual grasping](https://doi.org/10.1109/3DUI.2012.6184182)
  (IEEE 3DUI 2012).
- Zenner and Krueger, [Estimating Detection Thresholds for Desktop-Scale Hand Redirection in Virtual
  Reality](https://doi.org/10.1109/VR.2019.8798143) (IEEE VR 2019).
- Boldt et al., [You Shall Not Pass: Non-Intrusive Feedback for Virtual Walls in VR Environments with Room-Scale
  Mapping](https://doi.org/10.1109/VR.2018.8446177) (IEEE VR 2018).
- Waltemate et al., [The impact of latency on perceptual judgments and motor performance in closed-loop interaction in
  virtual reality](https://doi.org/10.1145/2993369.2993381) (VRST 2016).
- Cmentowski et al., [Towards Sneaking as a Playful Input Modality for Virtual Environments](https://doi.org/10.1109/VR50410.2021.00071)
  (IEEE VR 2021; also [on arXiv](https://arxiv.org/abs/2102.02024)).
- BunkerVR's public repository: [`src/grips.cpp`](https://github.com/EdittheWall/BunkerVR/blob/main/src/grips.cpp) and
  [`src/posetool.cpp`](https://github.com/EdittheWall/BunkerVR/blob/main/src/posetool.cpp) (the grips file and the
  pose tool), the grips data in
  [`game/BunkerVR_grips.txt`](https://github.com/EdittheWall/BunkerVR/blob/main/game/BunkerVR_grips.txt), and the
  shared script maths in
  [`game/script/custom/helpers/helper_bunkervr_maths.hps`](https://github.com/EdittheWall/BunkerVR/blob/main/game/script/custom/helpers/helper_bunkervr_maths.hps).
  The body scripts' own changes are in its `patches/` folder.

Next: [07. Mechanics by hand](07-mechanics-by-hand.md).
