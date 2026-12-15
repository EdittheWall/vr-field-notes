# 07. Every mechanic by hand

A flat game triggers its actions with a button and covers them with an animation: press a key, watch the hands reload. In VR the player's hands are the input, so every one of those actions has to become something the hands do. This chapter covers the design rules that keep hand mechanics feeling native, the methods that make them reliable, and a tour of how BunkerVR turned each item and action of Amnesia: The Bunker into hand work. It is the largest part of a VR mod and the part players notice first.

## The shape of the job

### Two layers: the gesture and the result

Every item action in a flat game has two parts:

- **The trigger:** a key press, a held button, a timer inside a scripted scene.
- **The result:** the item used up, the door unlocked, a stat counted, an objective ticked, a sound played.

When you rebuild an action for VR, replace the trigger and keep the result. The game's own code already does the result correctly, and it is tied to saves, objectives, achievements and level scripts you do not want to rewrite.

A common flat "use an item on a thing" flow looks like this:

1. The game checks whether the held item can be used on what the player points at.
2. It plays a full-body scene: the camera and the arms are animated together.
3. Timers inside the scene do the real work: unlock the door at 1.75 s, take the key out of the inventory at 2.65 s, leave a key model in the lock.

In VR, keep step 1 (it already knows every valid target in every level), drop the player's scene in step 2 (it moves the camera, see [Comfort](08-comfort.md)), keep the world's own animation (the door's, the detonator's), and call the work of step 3 from the gesture instead of the timers.

> **In BunkerVR:** when the hand work started, seven item uses still played a full-body scene: the two keys, the fuse, the lockdown wheel, the detonator handle, the push on the detonator and the dynamite bundle. Each was rebuilt the same way. In the headset the player's scene is left out, the world's animation and the game's own state code still run, and the gesture does what the scene's timers did. With no headset running, the patched scripts take the flat path unchanged.

### Replace the button, don't sit beside it

Decide early whether a hand mechanic replaces the button or is offered next to it. Keeping both doubles the testing, leaves a button that every hint has to mention, and tempts players to skip the part that makes VR worth playing. Separate the core mechanic (one intended way, fixed) from help for players who cannot make a gesture (a thumbstick push to finish a climb, a throw assist), which is accessibility and stays.

> **In BunkerVR:** once the hand version of an action tests well, the button version is removed, with no menu switch to bring it back. The VR menu has no switches for how a mechanic works: the revolver and ammunition are always at the hips, jumping is always on, healing always takes three wraps. The options that remain are comfort and accessibility (turning, vignettes, reach, throw assist, hints, vibration).

### A shared set of moves

Most items reuse a small set of moves. Build each once, with its own tuning numbers and logging, and give every item a profile that says which moves it uses.

| Move | What the hands do | Examples |
|---|---|---|
| Hold and let go | Squeeze the grip button to take, open the hand to release | Every pick-up |
| Swing and throw | Let go while the hand moves fast | Grenades, bottles, meat |
| Pull apart | The other hand takes a part, the hands move apart | Grenade pin, bandage roll, flare cord |
| Twist | The wrist rolls, or the other hand turns a part | Key, fuse, watch crown |
| Tilt and pour | The item tipped past an angle and held | Fuel can, a bottle at the lips |
| Wind | The hand goes round and round | Bandage, lantern cord |
| Fit | The item brought to a socket, lined up, pushed in | Keys, fuse, lockdown wheel |
| Crank | A tool turned about an axis, with a ratchet | Wrench, valves |
| Fire | A flame held to something that burns | Lighter to fuel, rag, torch |

> **In BunkerVR:** each item's moves are listed in one script table, which the DLL (the mod's C++ side) reads. Every let-go and every gesture attempt is logged with its numbers, so a report from the headset can be traced to the exact move that failed. The scripts do the work, so most changes need only a script reload, not a rebuild (see [Talking to the game](05-talking-to-the-game.md)).

### Gather the facts before designing

Before designing any hand mechanic, generate one sheet per item from the game's own files: its entities, its mesh
sizes as the entity places them, its bones at rest, its flames, lights and sounds with their positions, its collision
shapes and weights, its animation lengths and events, the player's arm animations for it, and every script that names
it. Regenerate the sheet from the files whenever you need it, instead of editing it by hand. Then agree every item's
hands-on design in one pass, before building any of them, so the pieces they share are built once.

> **In BunkerVR:** the item sheet regenerates in about 20 seconds. The single design pass led to one gesture library,
> one rule for using an item on things in the world, and a test station for each item.

## Principles

### Research native VR games first

Before you design a mechanic, find out how shipped native VR games handle it. They have already paid for the playtesting. Write the sources down next to the design, so a later change can go back to them, and mark what you saw only in a forum post or a review.

| Mechanic | Native reference | What to take from it |
|---|---|---|
| Pump shotgun | Half-Life: Alyx | Two shells per reach, a distinct sound when the gun is full, a wrist flick to finish |
| Reloads and revolvers | Half-Life: Alyx's pistol, Hot Dogs, Horseshoes & Hand Grenades (H3VR), Metal: Hellsinger VR | A reload made of separate physical steps that players enjoy mastering; a flick-to-close that is hard to time frustrates |
| Grenades | H3VR | A fake lever that sits on the grenade and a real, hinged lever that pops off |
| Throwing | A developer write-up (Rescuties), Half-Life: Alyx | Speed from the controller, not the held object; release detected as the press starts to ease; the held object's own sway left out |
| Valves and cranks | SteamVR's CircularDrive | The hand's angle summed frame to frame, so it can turn many times; pulses when the hand pulls on past a limit |
| Ladders | Half-Life: Alyx (with continuous movement) | Grab a rung and the body follows the gripping hand |
| Ledges | Lone Echo, Meta's climbing toolkit, Medal of Honor: Above and Beyond | The body follows the hand 1:1, moved by the last hand to grab; the top finished behind a fade |
| Placing things | Unity's XR Socket Interactor, Meta's snap examples | A snap radius, and a slot that lights up while an item hovers near it |
| Healing | The Walking Dead: Saints & Sinners | A bandage wound round the arm several times |
| Number locks | Keypads in many VR games | A pointing finger, large targets |

Two general rules come out of that research again and again:

- **Keep the motion that is the fun of the item; cut repeats and fiddly steps.** Half-Life: Alyx's developers found loading one shell at a time tedious and let the player insert two at a time. When Capcom added VR to its Resident Evil 4 remake, the first test for every action was whether it is fun in VR.
- **Support what players try first.** Half-Life: Alyx's playtesters covered their mouths by instinct when spores made them cough, and Valve made that work. Watch what testers reach for before explaining anything.

### Follow the game's own animation

Players know the game's scenes. An invented action reads as wrong even when it plays well. Before designing an item's hand steps, read the game's own use animation: the player's arm animation for that item, the item's own animation bone by bone, and the sound events on its timeline. Copy what the hands do there. In the design, mark which steps come from the scene and which are invented, so reviewers can challenge the invented ones.

> **In BunkerVR:** the first hand version of the medkit poured its bottle over the arm. In the game's own animation the player drinks it. The fix made it a drink at the lips, with the game's own cork and drinking sounds. Other cases:
> - The lighter's strike is the game's own thumb flick and strike animation, played on the fingers while the hand stays locked to the controller. When the trigger is released, the lid swings back along the arc it opened on (the opening flick played backwards).
> - The fuel tap's grip copies the game's own refill scene: a fist round the rod 10.4 cm out from the valve, palm down.
> - The molotov's rag hangs in the shape the bottle's idle animation gives it. The model file has it pointing straight up; built from that, the rag flew upward and looked thin.

#### Let the hand drive the game's clock

For any scene with moving world parts, a useful technique is to hold one of the game's animations still and set its time from the hand's progress along the motion. The motion is the original art, at the player's pace, and the game's own code still runs at the end. Half-Life: Alyx's developer commentary describes the same idea for its health station, levers, dials and crank wheels: the system keeps searching forward or backward through an authored animation for the frame that brings the handle closest to the hand, so the player can drag the animation either way or hold it still.

```cpp
// The hand scrubs one of the game's own animations. Progress along a straight
// motion (meters along an axis) becomes the animation's relative time.
struct HandScrub {
    Vec3  axis;        // unit direction of the motion in world space
    float startAlong;  // where the hand was along the axis when it took hold
    float travel;      // how far the hand must move for the whole animation
    float shown = 0;   // relative time shown now, 0..1

    void Take(Vec3 palm) { startAlong = Dot(palm, axis) - shown * travel; }

    // Returns true once, when the motion completes.
    bool Update(Vec3 palm, float dt, Animation& anim) {
        float want = Clamp((Dot(palm, axis) - startAlong) / travel, 0.f, 1.f);
        // Ease toward the hand by time, not by frame, so 45 and 90 Hz feel alike.
        float k = 1.f - powf(1.f - 0.35f, dt * 90.f);
        float was = shown;
        shown += (want - shown) * k;
        anim.SetRelativeTime(shown);            // the engine's own animation
        PlayNotchTicks(was, shown, 0.1f);       // a tick per tenth of travel
        return was < 0.98f && shown >= 0.98f;   // then call the game's own "done"
    }
};
```

> **In BunkerVR:** the bolt cutters hold the game's own cutting animation at whatever opening the two hands make. The finale was rebuilt on the same idea: the detonator's T-bar is the game's own push animation held at the depth the hands have pushed it to, and the cable is the game's own laying animation held at the point of its path nearest the hand. The game's state code runs at the end, and no player scene plays. One engine detail found on the way: a prop's bones follow its animation only while it is drawn, so measure them with the prop in view.

#### Take every part's place from the animation, not the model file

A model file's rest pose and the game's drawn pose often disagree. Rig bones also sit in surprising places. Read where a part really is from the game's animations (or from the running game), never from the static file.

> **In BunkerVR:** three of these cost several rounds of headset testing each:
> - The frag grenade's skin binds its pin 1.4 cm away from where every one of its animations puts it. A pin pulled along the skin's line looked misaligned with the holes in the lever.
> - The fuel tap's static model draws its lever open 49.5 degrees; the game draws it shut. Hand numbers taken from the static file were off by that much.
> - The detonator's handle bone is at the rod's foot; the T-bar the hands hold is 20.8 cm higher. The first fists were drawn 20.8 cm under the bar.
>
> The rule since: every point is read from the pose the game actually draws, then checked in the game with markers and captured from the side as well as from the eyes.

Read every authored point at the size the level places the object, too. Level designers scale props: BunkerVR's steel doors stand at 0.85 of their model's size in several levels, so handle positions measured on the model put the hand 9 cm toward the door's edge and up to 16 cm too high. Take the scale from the object's world matrix, and log it once per object.

Two engine traps belong here too:

- **A bone's world place lags behind a move.** It is updated when the model is animated for drawing, not when you move
  the entity, so a bone read right after a move is still where the model was. Never measure a bone of a model you moved
  this update and place the model from that measurement in the next: the lag feeds back and the model shakes. In
  BunkerVR, placed that way, the medkit's open bag shook by up to 66 mm and never settled.
- **A prop's matrix may be its physics body's place, not its model's origin.** For a point on the model, use the
  model's own world matrix, or the bone's. The lockdown wheel's matrix sits at its rim, 31 cm along the axle from the
  model's origin on the shaft, where its physics body is.

The game's asset files hold more traps of the same kind:

- **Animation files can run far past the clip.** Many of BunkerVR's game's animation files keep keys to about 53 s,
  but the game plays only each clip's start-to-stop window. Read that window, not the whole file.
- **An entity file can place, turn and scale each mesh part itself.** BunkerVR's shotgun shell box is drawn at 1.25
  times its model's size.
- **A Collada file's unit is its meter value,** whatever the unit is named.
- **Names can be stale.** Some entities name a .dae file whose parts really come from the .fbx of the same name.

### One hand, either hand

Some players have one hand, one working controller, or a dominant left hand, and each needs a way through every
mechanic. Meta recommends an option to play with one hand or one controller (VRC.Quest.Accessibility.4 and its PC twin
VRC.PC.Accessibility.4, both recommendations rather than requirements). Half-Life: Alyx had a single-controller mode in
its accessibility menu at launch, and its update 1.2 let players choose the movement hand separately from the weapon
hand. List every step that needs both hands, and give each one a one-hand route with the same result, such as a
trigger press that does the second hand's job when no second hand is there. For left-handed play, mirror every fixed
hand role together: the gun hand, the body slots, the grips, the stick roles and every hint that names a hand.

> **In BunkerVR:** the two-hand steps have planned one-hand routes (the grenade's ring brought to the mouth, a flare
> struck along a wall, the cutters closed by the trigger, the revolver loaded by touching it to the pouch), but none
> is built yet. Plan for this before the two-hand steps multiply.

### Letting go never costs the player

A VR hand opens by accident: a tired finger, a tracking loss, a squeeze released to reach for something else. Decide
what letting go does for every item, and make sure it never costs the player something they need. In Stormland, as
Road to VR describes it, a dropped gun floats in place for a few seconds and then returns to its holster. Ultraleap's
VR accessibility recommendations give examples of recovering dropped objects (summoning them, respawning them) and ask
for tolerance to glitches in tracking.

> **In BunkerVR:** the gas mask let go away from the face goes back into the pockets, the lighter is never dropped, a
> bottle stays in a still hand instead of breaking at the player's feet, and an unlit flare is never thrown.

### Same job, same result

Items that do the same job should behave and look the same, whichever hand or system holds them. Players learn one rule and apply it everywhere; a second rule for a similar item feels like a bug.

> **In BunkerVR:**
> - The bandage and the medkit's dressing wind on as one shared dressing that grows under the hand, three wraps each.
> - One flame check: the lighter in either hand and a burning torch light spilt fuel, an unlit torch and a molotov's rag.
> - The two keys and the fuse share one "fit" system with its own numbers per item.
> - Every let-go uses the same hand-speed helper, whichever item or hand it is.
> - A loose thing held by the second hand behaves the same as one held by the first: same slow-down while walking, same collision rules on release. A review found the two paths differed and merged them.
> - One weight rule covers every way of moving a heavy object: dragging it by a handhold, pushing it with open hands, shoving it with a held gun. Before that rule, two open hands pushed an 18 kg barrel at 1.4 m/s, faster than it could be dragged, so it felt lighter pushed than pulled. Now each path caps a heavy object's speed the same way: 2 m/s for something weightless, less the heavier it is, and never under 0.4 m/s.

### Anything turned by hand is held like a door

Doors are usually the first thing a VR mod gets right, because players test them constantly. Use the same model for every handle, lever, valve, crank and wheel:

1. **The hand takes hold where it is**, anywhere along the bar, not at one authored point.
2. **The drawn hand closes round the bar at that spot.**
3. **The thing turns by the real palm's angle about the thing's own axis**, summed frame to frame.
4. **Letting go is generous:** an open hand lets go at once, but distance only releases well off the bar and after a moment, and a short tracking loss keeps the hold.
5. **The real controller drives it,** not a drawn hand that may be held back by a wall.

When a gesture fails repeatedly, change the method, not the numbers. Tuning a broken model moves the failure around; it never removes it.

> **In BunkerVR:** the fuel tap's lever failed six times in the headset. Every version drew the hand in a set pose and followed a point at the knob, and every fix moved the pose or the pull direction. The causes: a set pose never matches where a real hand takes hold; a fixed knob point turns the lever less when the hand holds nearer the hub; the lever follows only the round part of a pull, so any other part of the motion takes the real hand away from the drawn one; a tight let-go distance (30 cm, or a moment of tracking loss) threw the hand off. Rebuilt on the door hold, it passed: the hand closes round the rod, the lever turns 1:1 with the hand around the tap after a 4 degree dead zone, and it lets go on an open hand, 45 cm of separation for 0.2 s, or 0.5 s of lost tracking.

Test turned things with the pulls players actually make, not only the ideal arc: straight back toward the body, lifted, pushed past the stop, taken mid-bar, taken right at the hub. A recorded motion of a real tester's pull is worth more than any number of ideal arcs.

> **In BunkerVR:** a reliable way to learn the hand pose a tester expects is to ask them to hold their free hand, not gripping, where the drawn hand should be, and press the mark (the button chord that marks a moment in the log for a bug report). The log then holds the real palm's position relative to the handle. A mark taken while gripping is useless for this, because it records the drawn hand the mod already chose.

```cpp
// A turned thing held like a door: the angle of the real palm about the
// thing's axis, accumulated each frame so it can go round many times.
// A sketch: Vec3, Dot, Cross, Normalize and DistanceToLine are your math library's.
struct TurnHold {
    Vec3  hub, axis;      // the thing's pivot and unit axis (world)
    Vec3  lastDir;        // palm direction from the axis, last frame
    float angle = 0;      // accumulated turn (radians, right-handed about axis)
    float awaySeconds = 0;

    static Vec3 Across(Vec3 p, Vec3 hub, Vec3 axis) {
        Vec3 d = p - hub;
        return Normalize(d - axis * Dot(d, axis));    // remove the along-axis part
    }
    // Take hold only with the palm at least 3 cm from the axis (see Update).
    void Take(Vec3 realPalm) { lastDir = Across(realPalm, hub, axis); }

    // Returns false when the hold ends.
    bool Update(Vec3 realPalm, bool gripClosed, bool tracked, float dt, float grabDistance) {
        if (!gripClosed) return false;                 // an open hand lets go at once
        bool far = grabDistance > 0.45f;               // meters from where it holds
        awaySeconds = (far || !tracked) ? awaySeconds + dt : 0.f;
        if (awaySeconds > (tracked ? 0.2f : 0.5f)) return false;
        if (!tracked) return true;                     // keep the hold through a short loss
        if (DistanceToLine(realPalm, hub, axis) < 0.03f) return true; // angle unreliable near the axis
        Vec3 dir = Across(realPalm, hub, axis);
        angle += atan2f(Dot(Cross(lastDir, dir), axis), Dot(lastDir, dir));
        lastDir = dir;
        return true;
    }
};
```

Four details matter as much as the model:

- **Make every catch-up independent of the frame rate.** A "move a quarter of the way each update" rule lags twice as long at 45 Hz as at 90. Use `1 - pow(1 - 0.25, dt * 90)` as the share instead: it moves a quarter of the way per 90 Hz frame's worth of time, whatever the frame rate.
- **Don't read an angle near the axis.** A hand within a few centimeters of the pivot line makes the angle jump. BunkerVR ignores the angle inside 3 cm.
- **Set both parts of a hinged body's velocity.** When you drive a hinged body by setting its velocity, set the angular velocity about the hinge pin and also the matching linear velocity of the body's center of mass (the angular velocity crossed with the offset from the pin to the center of mass). Given only a turning speed, the physics turns the door about its own middle and the hinge drags it back each step: it wobbles, and when flung hard it leaves its hinges for a moment.
- **Wake the body first.** Physics engines put bodies at rest to sleep, and a sleeping body ignores a speed set on it from a script. In BunkerVR a door nobody had touched yet, or one that had swung against its stop, stayed put while the drawn hand pressed on it, until the hand gave up and passed through. Wake a body before every push or speed you give it.

#### Pushing with an open hand

A door pushed with an open palm should feel heavy, so make the push a force, not a speed. Setting the door's speed directly makes it weightless, and a hand near the door's narrow edge, where a push hardly turns it, can ask for any turning speed at all: BunkerVR's doors spun back and forth at up to 10 radians a second and slammed. Game doors are also often far lighter than they look.

> **In BunkerVR:** the large wooden door (1.35 by 2.4 m) weighs 5 kg in the game, and a locker door 1 kg. The mod pushes a door as if it weighed 15 kg for each square meter of its face, 49 kg for that wooden door, with 30 N for a lean plus 90 N for each meter per second the palm moves into the face, and 300 N at most. It never pushes on into a hinge's stop. It also checks for a door swinging into a still hand, not only for the hand moving into the door, and it pushes the door's own hinge, never the small hinge of a handle attached to it.

### Forgiving to start, firm to finish

A VR hand is less precise than a mouse and has no physical stop. Make starting an action easy and finishing it unambiguous.

- **Targets bigger than the thing.** A small knob needs a grab zone bigger than the knob, and a buzz for each step it turns.
- **Sockets that line up for you.** Accept a rough approach, then take over the last centimeters.
- **Hysteresis everywhere.** Use one threshold to start and a looser one to stop, for grip values, distances and angles, so nothing flickers between states.
- **Real controllers have size.** Two controllers meet before the drawn fingertips do. A gesture that needs one hand's fingertip on a small part of an item held in the other hand may be physically impossible.
- **Positions are taken on a trigger pull,** never by waiting for the hand to hold still. Waiting gives no sense of control and drags on when tracking is poor.
- **Nothing a hand tries fails silently.** A refused action gets a short "refused" tap and, where it helps, a hint.
- **An early squeeze still counts.** Players close the hand a moment before it reaches the handle, and a game that takes hold only at the instant the button goes down then takes nothing. If nothing is touched when the grip closes, keep watching for about 0.35 s while it stays closed, and take the first thing the hand touches.
- **Take only what the hand touches, and prefer the small thing.** BunkerVR's first grab reached 30 cm past the controller and took things nobody had touched; it now reaches 6 cm, with a longer reach as an accessibility option. When the hand touches several things, prefer the pick-up over the shelf or crate it lies on: bullets on a shelf once took the shelf.
- **Bring the touched spot into the palm.** At the moment of taking hold, move the object so the spot the hand touched sits in the palm (within about 2 cm), or it hangs a hand's width off the fist.

> **In BunkerVR:** the key fit starts when the key's tip is within 3 cm of the lock's face, pointing in within 35 degrees and within 5 cm of its middle. Pushed in 4 cm, it slides the rest of the way by itself at 0.35 m/s, with a tick for each pin every 2.5 cm. The turn has 6 degrees of play, then turns at 0.65 of the wrist's turn (felt as stiffness), and once the bolt goes it snaps on to a quarter turn. Forced 20 degrees the wrong way, the lock rattles. The grip button counts as closed above 0.6 of its travel and as open again only below 0.35.
>
> The pocket watch was first wound by pinching its crown with the left fingertip and twisting. The fingertip had to come within 3.5 cm of the crown, and the real controllers collided first. Widening the reach to 9 cm helped, but winding is now one trigger pull by the hand holding the watch, or a press of the crown.

Check every mechanic against the input rules of the Game Accessibility Guidelines (avoid requiring buttons to be held
down or offer an alternative, avoid repeated inputs such as button mashing, do not make precise timing essential, and
offer a toggle or slider for haptics) and the W3C's XR Accessibility User Requirements (REQ 4a to 4c: no fine
motion control needed to activate an input, hit targets large enough with space around them, no multiple actions at
the same time). Where a mechanic breaks one of these on purpose, keep progress open with a fallback. For a fast stroke
that is the only way through a level, for example, accept the next full stroke at any speed after one slow attempt
fails.

### Show a cue only where it is needed

Visual cues such as glowing outlines help only where a step is unclear; on everything, they make a game look like a tutorial. Give each visual cue a reason, and draw it with the game's own effects so it matches the art.

> **In BunkerVR:** only the medkit glows. It has several parts used in order, and its next part pulses with the game's own pickup highlight, together with a light tick in the left controller as the hand comes within reach. The glow follows the Interaction Hints setting: with hints off, there is no glow. A see-through "ghost hand" showing the real controller while the drawn hand was held back by a wall was tried and removed; it looked bad and appeared too often (see [Why BunkerVR has no ghost hands](06-body-and-hands.md#why-bunkervr-has-no-ghost-hands)).

### Hints that teach, then leave

A good hint sits where the hand is, uses the game's own lettering, names the button and the action, and stops showing once the player has done it a few times.

> **In BunkerVR:** a hint is a small label at the spot the hand reaches, facing the player: "Grip: Hold, then pull or push". The button's name comes first, before the colon, and the label is drawn the way the game draws its own hints: white text with a thin shadow. Each hint counts as learned after three uses (never counted twice within 1.5 s) and stops showing. The Accessibility page offers Until Learned (the default), Always and Off, and a button to show every hint again. Hints name the action, never a key code.

Decide when learned hints are forgotten. BunkerVR kept its hint counts in a file beside the game, so they outlived a playthrough, and a report that the key and fuse hints never appeared turned out to be hints learned on an earlier run. A new game now forgets every hint, while continuing or loading a save keeps them. When a player reports a missing hint, check the counts first.

A hint that names a button does not teach a gesture. One reviewer could not work out the revolver's reload from a label that said "A (hold, flick)". For multi-step mechanics, plan a short lesson at the item that shows each step until it has been done once.

The flat game's own tutorial messages name the mouse and the keys ("use the mouse to look around"), which is wrong and
confusing in a headset. Rewrite each one for the controllers and hands in the game's own text files, and ship those
changes as patches, like the scripts. When a control changes, search every text that names it, the game's and the
mod's.

> **In BunkerVR:** about a hundred of the game's English hint lines were rewritten for VR. When menus moved from the
> grip button to the trigger, every hint and inventory text that named the grip changed in the same release.

Flat tutorials often freeze the game behind a card that waits for a click. In a headset that is a sudden stop, a floating panel and a hunt for the button. In VR, show such cards without pausing, and let them close on their own timer or once the player does what they describe. Several of BunkerVR's game's cards pause it (the first note, the generator, the flashlight, an injury card in the first level); not pausing them in VR is planned.

### A haptic vocabulary

Decide what each kind of buzz means and use the same buzz for the same meaning everywhere. Meta's haptics guidance asks for brief pulses, in sync with a sound and something seen, subtler for frequent events, softer on release than on grab, never a continuous buzz, and a way for the player to scale or mute them.

Chapter 4 lists the pulses BunkerVR uses for menus and body slots ([Haptics as a vocabulary](04-input-and-movement.md#haptics-as-a-vocabulary)). Items need a few more words. The table below is an example to tune on real controllers, not a set of measured rules; where BunkerVR uses the same word, its own values are given.

| Word | When | Shape |
|---|---|---|
| Tick | Arriving where a hand can act; a notch; a pin passed | About 15 ms, weak (BunkerVR's arrival tick: 15 ms at 0.25 of full strength) |
| Click | A part coming free or seating | About 20-25 ms, medium |
| Double tick | A part flying off; the last round in | Two ticks about 50 ms apart |
| Blunt pulse | A strike, a shot | 40 ms or more, strong |
| Refused | Nothing to take, pockets full, not allowed | One soft tap (BunkerVR: 30 ms at 0.3) |
| Strain | Pushing against a stop or a seized bolt | Ticks that grow, then a hard stop |
| Alive | A lit thing in the hand | At most one soft pulse a second |

```cpp
// One table of named pulses, used by the DLL and the scripts alike.
// Example values to tune; Tick and Refused are BunkerVR's own.
enum class Haptic { Tick, Click, DoubleTick, Blunt, Refused, StrainStep };

struct Pulse { float seconds, amplitude; int repeats; float gap; };

static const Pulse kPulses[] = {
    /* Tick       */ {0.015f, 0.25f, 1, 0.00f},
    /* Click      */ {0.022f, 0.45f, 1, 0.00f},
    /* DoubleTick */ {0.015f, 0.35f, 2, 0.05f},
    /* Blunt      */ {0.040f, 0.80f, 1, 0.00f},
    /* Refused    */ {0.030f, 0.30f, 1, 0.00f},
    /* StrainStep */ {0.015f, 0.30f, 1, 0.00f},   // amplitude scaled by strain
};

void Buzz(Hand hand, Haptic word, float scale = 1.f) {
    const Pulse& p = kPulses[(int)word];
    float amp = Clamp(p.amplitude * scale * Settings().vibration, 0.f, 1.f);
    // A new OpenXR haptic event replaces the one still playing on that
    // controller, so repeats are scheduled one after another, not sent at once.
    QueuePulses(hand, p.seconds, amp, p.repeats, p.gap);
}
```

> **In BunkerVR:** the body slots (hip, shoulder, chest item slot, chest flashlight) give a light tick as a hand arrives where it can act, a firm buzz when it acts, and the soft refused tap for a squeeze with nothing to do. The game's own rumble events (shells landing nearby, a hard landing, traps, levers) are routed to both controllers, but only in normal play, for at most half a second, and never over a pulse the mod is already playing on that hand. An earlier version buzzed "done" at the chest even when the script quietly refused: buzz from what the game did, not from what the hand asked.

### Sounds at the thing

Flat games often play item sounds as two-dimensional interface sounds, or attach them to the player's camera entity. In VR an interface sound plays inside the head, and a sound on the camera entity stays at the middle of the play area while the player walks around the real room. Play each item sound at the item, following it as it moves.

> **In BunkerVR:** a review found twelve item sounds played as interface sounds (the grenade pin, every throw's whoosh, the revolver's shot, dry click and loading, the shotgun's breech and shells) and several more hung on the camera entity (the medkit's steps, the bandage, the gas mask). The revolver's falling cases already played at the cases and were the model for the rest. Test each sound event after moving it: one medkit event did not play at all from a copy of the item's model.

Some game sounds are one long recording timed to the flat animation, with the sound you need seconds into it. A hand does the steps at its own pace, so the moment and the sound drift apart: in BunkerVR the medkit's cork could come out before the recording reached its pop, and nothing was heard. Start such a recording silently whenever the item is carried, pause it right before the event, and let it play on the moment the hand does the step. The pop now comes within about 10 ms of the pull.

Audio middleware events often cannot seek: setting an event's elapsed time does nothing, though pause, speed and volume still reach it. To reach one part of a long event, start it silent, run it at a higher speed until shortly before the part, pause it, then unpause it with the volume back. In BunkerVR the medkit's cork pop and drinking both play from the game's single 11.4 s medkit event this way (from 3.6 s and 4.3 s), so no cut copy of the game's audio ships. Two more habits: use event names the game itself uses, with a fallback sound when a name fails (names guessed from a sound bank are often wrong, and a level's own bank loads only with that level), and make new sounds mono and dry, so the game adds the room's reverb.

Meta's spatial audio guidance explains why placement matters. Broad-spectrum sounds (noise, rushing water, wind)
spatialize well, while pure tones without harmonics do not. Head-locked stereo does not respond to head tracking and
detracts from the spatial effect. About 100 ms is where audio lagging behind a head turn becomes noticeable. Distance
is heard both in loudness (6 dB quieter for each doubling of distance) and in how much direct sound reaches the
listener compared with reverb. Put the listener at the real head first (chapter
[03](03-the-picture-in-the-headset.md#the-head-pose-in-the-games-camera)); a binaural stage for the game's sound engine
is the next step, and Valve's Steam Audio is open source under the Apache 2.0 license.

### Log every attempt, and tune from the logs

A gesture is a classifier: the code has to decide whether a wrist roll is a "close the revolver" flick or a tilt to empty the cylinder. You can't tune a classifier from a tester's description. Log every attempt with its numbers (speed, angle, distance, which rule refused it), cap the log lines per attempt or per use of the feature, and tune from real players' numbers. Do not cap them per session: practice uses up a session-wide cap, and the attempts that matter, late in a real level, go unlogged. BunkerVR's climb notes once stopped after 60 lines for the whole session; climbs at the test map's station used them all, and the log of the real level's failed grabs ended exactly when it was needed. They are now counted per climb.

> **In BunkerVR:** testers reported that flicking the open revolver shut was hard. The log's flick lines showed why: the closing flicks measured 0.54 to 0.97 on the wrist-roll measure, while tipping and reaching moves stayed at 0.36 or less. The threshold went to 0.45, between the two. The same logs also showed the opening flick being read as a roll, so every later roll was refused as "the same way". Closing now depends only on the roll's direction, not on how the cylinder was opened.

### A test station for every item

Build a test map with a station for every item and every world object it is used on, with buttons that put the player in front of each. A level run to reach a fuse box takes minutes; the station takes seconds.

> **In BunkerVR:** the item test map has throwing targets, a lock for each key, a fuse box, a bolted grating for the wrench, a board of chains and padlocks for the cutters, nailed planks, the fuel tap with bottles to fill, a corner to get hurt in and heal, the finale's detonator and dynamite slot, the lockdown wheel's shaft, and two climbing ledges (2 m and 3 m high) with a jumping platform. Each station was added with the item's first hand version. The same stations serve BunkerVR's replays: automated PASS/FAIL runs of one mechanic each, played on the project's own test runtime, the "pretend headset" (see [Replays](10-testing-without-a-headset.md#replays-pass-or-fail-for-each-mechanic)). These are the project's internal tools, not public downloads.

## Worked examples from BunkerVR

### The revolver: flick open, shake out, load round by round

**The flat game:** a reload key plays a reload state with arm, head and gun animations; timed events turn the cylinder, take a bullet from the inventory and remove spent cases.

**In VR:** the revolver is drawn and holstered with a grip at the right hip. Hold A and flick the wrist to swing the cylinder out; it opens on the first fast frame of the flick. Tip the muzzle up and shake: the spent cases slide out of the chambers, fall and bounce. With the left hand, grip at the left hip to take one round from the pouch, held between the thumb and the first finger, and push it into the cylinder: a round within 7 cm of the cylinder's middle goes into an empty chamber with the game's own loading event. Roll the wrist the other way to shut it. The shot is a jolt in the gun hand, the dry click a small one, and the left hand can steady the gun.

**Why this way:** loading round by round keeps the reload a skill made of separate physical steps. Half-Life: Alyx's developers report that players enjoyed learning and improving at that game's pistol reload (eject, a new magazine, insert, chamber), and kept eject and chamber on separate buttons because that was more interesting, even though it asked more of the player than one button. Round-by-round loading is slower than a speed-loader, though. H3VR has a community mod (H3VR+) whose guided reload lines rounds up and slides them into the chambers, a sign that some players want help there, and two rounds per reach remains an open balance question for BunkerVR.

Traps found on the way:

- The open revolver kept closing while the player tipped it to empty the cases: any two fast frames of wrist turn counted as a close. The fix: it stays open while the muzzle is up with cases still in it, or while the left hand carries a round, and closing needs a roll the other way.
- An empty pouch still handed out "a bullet" that wasn't there, and the hand state it set blocked the closing flick. Check the count first; an empty pouch gets the refused tap.
- Holding A while flicking combines a button and a gesture, and the Game Accessibility Guidelines ask that simultaneous inputs not be required. BunkerVR keeps it because it prevents accidental opens.

### The pump shotgun: two hands, rack after every shot

**In VR:** the shotgun is drawn and put away behind the right shoulder. The left hand grips the pump to aim with two hands; pull back and push forward to rack. It must be racked after every shot, the pump is locked while there is nothing to rack, and a slow drift of the hand does not rack it. Shells come from a pouch at the left waist and are pushed into the port under the receiver at any time.

> **In BunkerVR:** problems a code review found and fixed:
> - The pump hand never let go, and its hold survived a gun swap (drawing the revolver jumped the left hand up to 50 cm onto it). It now lets go 18 cm off the fore-end for 0.1 s, on an open hand, or when the gun changes.
> - The game's own 0.85 s shot cooldown silently ate a follow-up shot after a fast manual rack. In VR the next shot no longer waits once the pump has been worked.
> - The shoulder zone was placed by the head's yaw, so looking over the shoulder put the shotgun away. Body slots now follow the body's facing.

### Grenades: a pin pulled with a finger

**The flat game:** hold ready, press to throw; the pin is part of the animation.

**First VR version:** a left squeeze near the grenade, then the hands 30 cm apart, hid the pin at once. In the headset the finger never curled into the ring, the pin never moved, and the chest flashlight's slot took four of the squeezes.

**As shipped:** the ring is treated as a part of the held tool, so a squeeze there (grip or trigger) wins over any body slot. The left index finger is drawn hooked through the ring. Only a pull outward along the pin's line draws it, counted from the furthest in the finger has been, so a hand still reaching in after the squeeze draws nothing. The pin resists for 2.5 cm of pull, with the drawn hand moving a quarter as far as the real one and four rising ticks; then it gives with a click and the pin sound at the grenade, and drags out at 0.8 of the hand's speed with a tick every 6 mm. It is out after about 5.5 cm of pull (6.4 cm for the gas grenade's longer pin). If the finger moves 12 cm across the pin's line, it slips off the ring with the pin still in. If the hand lets go early, the pin slides back in. Once out, the pin hangs from the finger until the hand opens.

**Why the drag works:** pseudo-haptic research supports it. A drawn hand that moves less than the real one is read as weight or resistance (Rietzler et al., CHI 2018; Samad et al., CHI 2019). In a pressing task, people did not notice a drawn hand that moved anywhere from about 0.7 to 3.5 times as far as the real one (Weiss et al., CHI 2023). The drag, at 0.8 of the hand's movement, stays inside that range. The first 2.5 cm, at a quarter, is meant to be noticed: it is the pin's resistance.

> **In BunkerVR:** a grenade with its pin half drawn, or out, is refused at the chest slot and by X. A lever that pops off at the throw, as H3VR's grenades have, is not built: the game's thrown grenade is a one-piece model with no lever of its own to release.

### Holding loose things

Most of what a player picks up is a loose physics object: a can, a bottle, a chair, a crate. Holding one well is
harder than it looks, and every flat game makes it harder, because its grab was built for a mouse.

**Undo the flat game's grab helpers.** Flat games make held objects easy to steer with a mouse, and those helpers
fight a real hand. Check what the game's grab does when it takes hold. BunkerVR's game cuts a grabbed object's mass to
a tenth and caps its speed at 2 m/s. In VR a held can then weighed so little that a pencil dropped on it pushed it
down as if the pencil weighed a ton, and a fast hand outran the speed cap until the hold broke. Put the real mass back
on the first VR update and lift the cap; the game's extra drag on heavy objects can stay.

**Follow the hand, but limit the force.** The usual way to hold a loose object is to give it, every update, the speed
that brings it to the hand by the next update. That is a push with no limit. Pressed into another loose object, a
held can shoves it with any force, and the physics then kicks the two apart. While the held object touches anything
that moves, cap how quickly its speed may change (BunkerVR: 50 m/s each second, a press of about 50 N for each
kilogram it weighs), and let the physics settle the rest by the two objects' weights.

**Test the whole path, not only the target.** Check the way from where the object is to where the hand wants it, in
steps of a few centimeters. A target on the far side of a thin obstacle touches nothing, and an object sent there by
speed alone goes straight through it.

> **In BunkerVR:** after touching something, a held object returns to the hand no faster than it could stop in the
> distance left, and at most 4 m/s, until it is within 3 cm of its place. Its turning is limited the same way, by a
> wrist of limited strength acting against the object's own inertia.

**Show weight as sag, not as lag.** A held object that trails behind the hand reads as lag. Weight reads better as a
steady drop below the hand and a tip about the grip. Model the held object as pulled to the hand by a spring with a
hand's strength and turned by a wrist of limited strength, with gravity pulling it down, and ease the drop in over the
first 20 cm the hand moves after taking hold, so nothing sinks at the moment of the grab. Research on deliberate
tracking offsets (Rietzler et al., CHI 2018) found that people read such an offset as weight and accepted it even when
they could see it, and the paper gives detection thresholds and offset limits as design guidelines. As BunkerVR's notes
summarize it, a drop of about 4 cm read as roughly half a kilogram and 28 cm as about 3.5 kg, people noticed
differences of about 2.5 cm, and drops up to about 24 cm suited every participant.

> **In BunkerVR:** a hand holds with at most 160 N and a wrist turns with at most 10 N m. A held object sags about
> 7 mm at 1 kg, 3 cm at 4 kg and 10 cm at 16 kg. A 4 kg chair held level by its edge tips to about 31 degrees, while
> a tin held by its middle barely moves.

**Carry it with the player's own movement.** In each update, move and turn the held object by the player's own walk
and turn before the hold pulls it toward the hand. Moved only by speed, an object held through a stick turn keeps the
previous update's turn: in BunkerVR it swung 4 to 5 cm past the hand at every stop and fell behind at every start.
Carry it this way only when the whole path is clear (checked every few centimeters, against doors and crates as well
as walls), or a snap turn beside a closed door swings a can straight through it.

**Let go cleanly.** Drop held objects (never throw them) when a knockdown, a kill or a cutscene takes over the body.
Also let go when the drawn hand has been held back far from the real one: BunkerVR lets go at 25 cm for 0.3 s, or at
40 cm at once.

**Rotate exactly, for any angle.** Turning a held object toward the hand by comparing where its axes point works for
small turns and guesses near a half turn, so a quick spin, or a heavy object that falls behind, can whirl out of the
hand. Compute the rotation from one orientation to another exactly for any angle, and test that maths on a few hundred
thousand random rotations, including turns under 3 degrees and within a few degrees of 180: BunkerVR's first version
failed both cases. With two hands on one object, do not work out the wanted rotation afresh from the moment both hands
took hold. Add up each update's small wrist movements instead, then steer the object so the line between its two grip
points follows the line between the hands. Recomputed from scratch, the shortest rotation flips to the other side once
the player has turned far enough, and the object jumps.

### Throwing: physics with an assist

Throwing is where VR mods most often feel wrong. The common failures: speed taken from the held object (which lags the hand through a weight simulation), a release detected late, and speed measured across a frame-rate change or a snap turn.

```cpp
// Release speed from a short trail of the controller's positions.
// Call Add() every update with the hand's world position and time.
struct HandTrail {
    static const int N = 20;           // about 0.2 s at 90 Hz
    Vec3 at[N]; double t[N]; int count = 0;

    void Add(Vec3 p, double now) { Shift(); at[N-1] = p; t[N-1] = now; count = Min(count + 1, N); }
    void Clear() { count = 0; }         // on a snap turn, teleport or recenter

    // Speed over the stretch ending at index i, at least 30 ms long (evens out jitter).
    bool SpeedAt(int i, Vec3& v) const {
        for (int j = i - 1; j >= N - count; --j)
            if (t[i] - t[j] >= 0.030) { v = (at[i] - at[j]) / float(t[i] - t[j]); return true; }
        return false;
    }

    // People let go late, the hand already slowing: look back 0.2 s for the peak.
    Vec3 ReleaseVelocity(float assist) const {
        Vec3 best{}; float peak = 0;
        for (int i = N - 1; i >= N - count && t[N-1] - t[i] <= 0.2; --i) {
            Vec3 v; if (!SpeedAt(i, v)) break;
            if (Length(v) > peak) { peak = Length(v); best = v; }
        }
        if (peak >= 1.5f) return ClampLength(best * assist, 14.f);   // a throw
        Vec3 now; return SpeedAt(N - 1, now) ? now : Vec3{};          // a put-down
    }
};
```

> **In BunkerVR:**
> - **Assist only on throws.** Throw Assist (default 1.3x; choices 1.0, 1.3, 1.7 and 2.2) multiplies the peak only when it reaches 1.5 m/s, so a gentle put-down is never flung.
> - **Weight.** A throw gives a thing at most 60 J up to 8 kg, rising to 450 J at 25 kg (a two-armed heave): a 1 kg can leaves at up to about 11 m/s, the 25 kg concrete block in the trenches at about 6 m/s, enough to break the wooden door it is meant to break. Speeds cap at 14 m/s and spin at 4 rad/s.
> - **Walls.** Turning collision off for a moment at release let things pass 0.8-1.4 m through walls at throwing speed. Now only collision with the player is off; a thing released with the real hand inside a wall is placed back along the line from the eyes, in 4 cm steps, so it always leaves on the player's side.
> - **Still hands.** Meat and the rabbit doll are put down by a still let-go; bottles stay in the hand, because they would break at the player's feet.
> - **The trail itself.** Each sample is stamped with the game's time, so speeds stay right when the update rate changes. The trail counts as stale once 250 ms of real time pass without a sample, so a let-go right after a pause or a menu never throws with the speed from before it. Only samples in which the controller was tracked count: a Rift controller found again after a wind-up out of the sensors' view once read as a fling.
> - **Open question:** the peak gives a good speed, but the developer of Rescuties found that the peak often points slightly off the intended direction, and that a straight-line fit through the last few frames aims better. Comparing the two on recorded real throws is on BunkerVR's list. (Half-Life: Alyx's developer commentary describes a middle way: of the ten frames before release, it averages the three around the peak speed.)

Reference numbers from published code and write-ups, for comparison:

- **Release early.** The Rescuties developers' write-up releases on the trigger once the press falls below its peak by
  a set share (20% in their example), without waiting for the button to open fully.
- **Spin from the wrist.** NormalVR's write-up takes the thrown object's velocity at its own center from the
  controller's linear and angular velocity together (the point velocity, v + w x r), rather than the controller's
  center alone.
- **Engine defaults.** SteamVR's Unity plugin `Throwable` samples the hand's velocity 0.011 s back and scales it by 1.1.
  Unity's XR Interaction Toolkit smooths over 0.25 s and scales linear velocity by 1.5; its gaze-assisted throw helps
  only within 30 degrees of the target and above 0.25 m/s.

### The lighter, torch and flare

**Lighter:** while the trigger is held, the thumb plays the game's own flick and strike, and the flame catches on the down-stroke after about 0.3 s with the game's strike sound and a pulse. When the trigger is released, the lid closes along the same arc, with a tick. BunkerVR chose this hold-to-light over a toggle, although a held button tires the finger and the Game Accessibility Guidelines ask for alternatives to holding buttons down. H3VR's lighter needs no held button: its developer describes flicking it open with the wrist, striking it by moving the thumbstick up and then down, and flicking it shut.

**Flames:** the game leaned its flames from the camera's yaw, which in the headset changes only on stick turns, so head turns tilted them and hand swings did nothing. Both the lighter's and the torch's flames are now damped springs driven by the held item's own motion: they trail a swing, settle upright and never go out from motion (a flame that dies whenever it is moved turns carrying a light into a chore). The game's fire particles were already in world space, so their smoke and embers trail a moving hand by themselves; only the drawn flame and the lights need the spring.

**Torch:** lit the first time by holding a flame within 8 cm of its head for 0.5 s; later it comes out burning, as in the game. Held more than 45 cm from the head, it is brandished (brighter, wider light, rats threatened); a swing of at least 70 degrees round the head within 0.7 s waves it at rats. A fixed 45 cm is most of a natural reach, so scaling it by the player's measured arm length would suit short and tall players better.

**Flare:** the left hand pulls its cord 14 cm, with a tick every 3 cm, and it lights in the hand. It is never thrown unlit, so a flare is never wasted.

### The molotov and its rag

**In VR:** the game's own lighter comes into the left hand, the way the flat game does it. The left trigger lights it; a flame held within 6 cm of the rag for 0.5 s sets it burning. Grip, swing and let go throws it, and it bursts into fire. A lit molotov kept in the hand goes out after about 10 s. Thrown unlit, it only breaks into spilt fuel that any flame, a gunshot or a flare's sparks can light later.

**The rag:** BunkerVR's research found no well-known native VR game that runs a real cloth simulation on a small dangling part; H3VR's grenade pin rings, for example, are simple physics parts that flop around. BunkerVR's rag is a sprung chain of five bones with gravity, damping and fixed link lengths, stepped at a fixed 4 ms because the frame rate swings. Its rest shape is the bottle's idle pose, the bottle's body and neck are solid to it, and it carries the fire and its light. Every frame it is written after the item's own idle animation, which keys those bones too.

Before writing a chain like this, look for a cloth or chain component the engine already has; BunkerVR's game uses one
on a character's shirt. A chain of points with fixed link lengths, stepped at a fixed rate, is Jakobsen's Verlet
method from Hitman: Codename 47 ("Advanced Character Physics", GDC 2001): cheap and stable. In Unreal's AnimDynamics,
for comparison, the overridden damping defaults to 0.7.

### Used-up items

Items that vanish from the hand when used up look wrong in VR, but dropped empties pile up. Half-Life: Alyx leaves
empty magazines in the world, and as Road to VR notes, they emit no light, so they are not mistaken for full ones.
Coinflip Studios' Ninja Legends, in a post on Meta's developer blog, puts cut-off enemy pieces on a layer that collides
only with the environment. The usual rules: a cap per level with the oldest removed out of sight, collision with the
level only, nothing saved, and a clearly empty look. Decide, too, whether a dropped can's clang is a noise the monsters
hear. In BunkerVR the game itself drops a torch that burns out in the hand; dropping an emptied fuel can is proposed.

### Fuel: lids, pours and splashes

**In VR:** the can is held by its bar. The left hand opens the lid with a squeeze at the opening. Tipped 25 degrees over the generator's hatch or a save lamp, it pours. A firm two-hand shove at 5 m/s throws a splash (three per can), landing at the feet on a downward shove and up to 4 m away on a hard throw.

> **In BunkerVR:** the splash count was kept on the hand's state, so putting the can away and taking it out again reset it: unlimited fuel from one can. Keep consumable state on the item, the way the game keeps a torch's burn time.

### The wrench: cranked with a ratchet

**In VR:** push the wrench's socket onto a bolt head (its root within 4.5 cm, aimed within 41 degrees) and it goes on. With the grip held it works as a ratchet: crank counterclockwise and the bolt turns. With the grip open, the wrench swings freely and silently. A bolt not yet turned is seized and breaks loose 15 degrees on, with a creak and dust. After that the crank gives a notch every 20 degrees and a grinding sound that follows its speed. The bolt comes out after two cranks of 100 degrees each (less than a natural stroke of about 130), backing out 1.5 cm with each so the progress shows. Pushed the wrong way, the wrench will not go: a locked rattle and a jolt, and 70 degrees past that point the hand slips off.

**How it got there:** the first version worked but gave no feedback and no way to tell the right direction. Each round with a tester added what was missing: direction, resistance, a sound that follows the hand, the ratchet on the grip. That order is typical: make the mechanic work, then make it tell the player what is happening.

### The bolt cutters: squeezed with both hands

**In VR:** the left palm within 9 cm of the second handle, anywhere along it, takes it with a squeeze. The angle between the hands about the hinge opens the jaws, showing the game's own cutting animation at that opening. Closed round a chain, a padlock's shackle or a trap's wire, the jaws bite and stop. Squeezing on past the bite cuts: the jaws give only 15% as far as the hands press (the rest held back by what they bite), with six crunches and a snap. Once bitten, the cutters stay on the chain within 12 cm, so they need not be held perfectly still.

> **In BunkerVR:** three lessons from the cutters' rounds of testing:
> - The geometry was first worked out in the model's bind pose, 29 cm off the drawn cutters, so the jaws cut nothing. Work in drawn space.
> - A version that cut after the jaws were held closed for a while felt like waiting for an animation. The cut now comes from the hands closing.
> - The left squeeze at the second handle was taken by the chest flashlight's slot. The rule since: the item a hand holds, or its two-hand partner, always wins over a body slot.

### Keys, fuses and combination locks

**Keys:** bring the tip to the lock, push it in and turn the wrist (numbers under "Forgiving to start, firm to finish" above). The used key stays in the lock, as in the game.

**Fuse:** held at the fingertips like a key, it goes into the box by itself to where its thread catches, then is screwed in over its last 0.9 cm through 149 degrees, turning only while the grip button is held. To turn it further, let go, turn the wrist back and grip again, as with a real screw. The thread is felt every 15 degrees and it gets stiffer near the end.

> **In BunkerVR:** before the fit caught, a squeeze with the game's pointer on the lock still used the item the flat way: a key unlocked the door with no key left in the lock, and a fuse played the game's 5.7 s full-body scene. In the headset, an item that has a hand fit is now used only through its fit. Also, a key left half in a lock when the player left the level switched off the use button in the next level: clear every gesture's global state on level entry.

**Combination locks:** the code rollers are 17 mm apart. A trigger pull curled the drawn index finger, which swung the fingertip about 3 cm onto the next roller, so a quick second pull turned the wrong one. Now a free hand within 25 cm of a lock points (index straight, the others closed, whatever the controller's finger sensors say) until it is 32 cm away; the roller under the fingertip stays lit while the trigger is down; and each pull turns one step with a tick.

### The gas mask: pulled over the face

**In VR:** taken from the inventory into the right hand. Brought to the face facing out (its middle within 14 cm of the face, its front within 60 degrees of where the head looks), it goes on. To take it off, squeeze a hand within 17 cm of the face and pull it 24 cm away. Once off, it can go on again only after it has been 30 cm away, so it does not flicker on and off. Released away from the face, it goes back into the pockets.

Any squeeze near the face could take the mask off, so keep other face gestures (pulling a grenade pin with the teeth, a bottle at the lips) apart from it, by distance or by which hand counts.

### The pocket watch

**In VR:** read it by holding it. One trigger pull by the hand holding it winds it (the game's three winds, with a tick, the hand climbing to the new time) and starts it; pressing the crown also works. If the player has not started it within 20 s of the game asking for it, it starts by itself.

### Bandages and the medkit

**Bandage:** pull the bandage open with the left hand, then wrap it round the left forearm three times with the right. Wrapping is the only way to heal. The dressing grows under the hand and stays on the arm.

**Medkit**, following the game's own animation:

1. Choose it in the inventory: it appears in the right hand, held by the middle of its bottom edge, with its own finger pose so the fingers never close into the bag.
2. With the left hand, grip the flap's edge and lift it about 8 cm. Let go once it is most of the way up and it falls open.
3. Take the bottle; pull the left trigger to take out the cork.
4. Bring the bottle to the lips and tip it for about a second: the first half of the healing.
5. Take the dressing; the empty bag drops.
6. Wrap it round the right forearm three times, keeping the hand close to the arm (more than a second away and the wrap starts again): the second half.

Either half can be done alone, and X puts the medkit away at any point without losing anything. At full health the game's own message says why it stays shut.

### Ladders: hand over hand

**The flat game:** using a ladder slides the player onto it over 1.25-1.6 s, with a half turn when getting on from the top and a rolled view; then the stick climbs.

**In VR:** climbing on and off happens in a blink: dark over 0.1 s, the player placed facing the ladder, clear over 0.15 s, with no animation and no roll (see [Comfort](08-comfort.md)). On the ladder, a fresh squeeze at the rungs takes hold with a buzz and the game's hand-on-rung sound. While a hand holds, the body moves so that hand stays where it took hold: up as far as the hand is pulled down, at most 3 m/s. The last hand to take hold climbs; when it lets go, the other continues from where it is. Letting go of everything leaves the player where they are. Pulled 5 cm past the top or the foot, the player gets off.

> **In BunkerVR:** two traps. A ladder could not be climbed onto at all with the hands, because the hand's touch test skipped non-colliding areas and ladders are areas. And the engine's camera smoothing (on by default when the body is moved) made the view trail the body by about ten frames, so a held hand slid on its rung and caught up. Body moves driven by the hands must place the camera directly.

### Ledges: climbed by hand

**The flat game:** a jump that falls short at a broken bridge triggers a full-body climbing scene that lifts the player onto the ledge.

**In VR:** an empty hand squeezed within 20 cm of a ledge's edge, anywhere along it, takes hold. The body follows the last hand to take hold, 1:1, at most 1.5 m/s. Once the eyes are 25 cm above the edge (or the right stick is pushed up at any time), a blink puts the player standing 0.5 m in from the edge, but only where the body fits there. A jump that falls short over a drop is caught in a blink and left hanging with the eyes about 40 cm below the edge; nothing climbs by itself. A hand whose controller loses tracking keeps its hold for 0.5 s, because the Rift loses hands held overhead.

**Why the blink at the top:** a real arm pulls the body up 0.6-0.8 m, not enough to stand on a high ledge at 1:1. Native games finish the top in one of three ways: a second handhold, an assisted glide (Meta's climbing toolkit moves the player smoothly to a pull-up target), or a move hidden from the eyes. A glide is a camera move the player did not make. Medal of Honor: Above and Beyond's developers reportedly found that a quick fade at the top got the best reactions in their tests. Horizon Call of the Mountain's developers describe an early version in which the ledge "catapulted" the player into a standing position, which consistently caused comfort issues in testing; they added handholds at the top instead, inspired by roof and pool ladders (Road to VR's behind-the-scenes series). A study of locomotion for people with upper-body motor impairments (Franz, Yu and Wobbrock, ASSETS 2023) found grab-and-pull among the poorer techniques, with worse performance and a higher workload, so keep a button route over every ledge.

**The hand pose:** a ledge is held with an open hand, not a fist round a bar: the palm against the face below the corner, the fingers bent at the knuckles over the corner and resting on the top, the thumb along the face. Fixed finger angles put the fingertips 28 mm into the stone, so each finger is settled from the model's bones until its tip rests on the top. As the player climbs over, the palm rolls onto the top.

A finger model that closes each finger by one number, with its three joints in a fixed ratio, makes fists and pinches but not this hook, where the knuckle bends most and the other joints little; give such grips their own joint angles. A motion-capture study of sport climbers (Fischer et al., Bioengineering, 2024, 11 climbers analysed) measured the fingers' middle joint at about 39 degrees in the open-hand grip, 70 in the half crimp and 87 in the full crimp. Then check the pose by numbers rather than by eye: read the fingertips back from the bones through a sweep of the motion, and fail if any goes more than a couple of millimeters into the surface. In BunkerVR the turn over the edge first slid the palm while it rolled, which put the hand 15 mm through the corner; rolling on the corner first and then sliding in flat passed a 2 mm check at every step of a six-step sweep.

> **In BunkerVR:** the first headset run of the real level found the catch hung the player too close to the broken end and the 12 cm reach too small. The edge line the code measured was where the flat top ends; the splintered end the player sees and reaches for stands up to 30 cm further out. Measure what the player reaches for, and accept a hold from the drawn hand or the real one, whichever is nearer.

A blink that places the body needs a spot the body fits. Try a short list of candidate spots in order and take the first where the game's own fit check passes; log why each one failed; if none fits, refuse and wait a moment before trying again, and never place the body inside the geometry. BunkerVR tries the top of a ledge 0.5 m in from the edge, flush with the floor or lifted 3 or 12 cm (a body set flush on a sloping floor cuts into the slope uphill), then 25, 50 and 75 cm further in, standing or crouched. With none free, the player keeps hanging, and the climb is not tried again for 1 s.

### Wheels and the lockdown wheel

**Two-handed wheels:** a second hand can grip any wheel. The rotation follows both hands, ticks and end stops are felt in both controllers, and either hand can let go first.

**The lockdown wheel:** the flat game fits it with a full-body scene. In VR you line it up with its shaft (within 30 degrees) and push it on (within 7 cm), then turn it with the wheel hold.

### The finale: handle, wing nuts, cable and push

**The flat game:** three scenes, about 29 s in all: the handle fitted into the detonator, the dynamite bundle placed and its cable laid, then the push.

**In VR:** the handle brought near the top of the detonator goes in. Its two wing nuts are pinched with the trigger and turned the same way the wrist turns, with a click every 30 degrees and a firmer one when tight. The bundle is set down at its slot, sitting in the hand on the same slant the game's scene holds it. The cable's end is taken and laid along the game's own path for it, behaving as a cord that cannot be stretched. Then both fists on the T-bar push it down against its weight.

**Why a firm push:** a real push-down blasting machine generates its own current, so it needs a sharp stroke. A slow push reaches the bottom with a dull clunk and no spark and has to be pulled up again. The first threshold was 0.8 m/s through the last centimeters of travel. The logs of real pushes measured 0.5 to 0.76 m/s, so it came down to 0.45 m/s. Set thresholds from what players do, not from what feels right at a desk.

### Guns in the world

A gun that passes through walls breaks presence and lets players shoot through cover.

> **In BunkerVR:** the revolver and shotgun collide with walls, floors, fixed furniture and loose objects, slide along surfaces and hold the hand back. A gun resting on a loose object pushes it with the hand's force. The muzzle presses doors, hatches, lids and drawers like a palm. A swing knocks loose objects with force scaled by their mass: full below 2 kg, none from 10 kg (before that limit, a swing flung barrels). Firing with the gun pressed to a wall made it shake into the wall, because the game's recoil animation tipped the gun and the mod re-measured the barrel's place every frame, chasing it. Nothing is measured for 0.8 s after a shot now.

### Wall maps added by looking

Some actions are not worth a gesture. The game's wall maps add an area to the player's map when used.

> **In BunkerVR:** look at a wall map from the front, within 2.5 m, for 1.5 s, and it is added. Gripping it still works. Looking is natural here because a player reads a map before touching it.

A headset without eye tracking knows only where the head points, which is coarser than where the eyes look, so a head-gaze trigger needs a generous cone and a hold long enough to rule out a passing glance. For comparison, Microsoft's eye-gaze dwell guidance adds up to about 0.8 to 1.1 s (an onset of 150 to 250 ms, then 650 to 850 ms more), and recommends dwell only as a last fallback. BunkerVR counts a wall map as looked at when the view's center is within 15 degrees of it (or within the map's own size), the head is no more than 70 degrees off facing it squarely, and a ray from the eyes reaches its face; the check runs ten times a second, and the hint reads "Look: Add it to your map".

### Reading notes and dog tags

Reading is another case where a full gesture is not always worth it.

> **In BunkerVR:** notes and letters go straight into the inventory when the hand takes them, to be read there. A
> version where the player held the paper and read it in the hand was built, tried in the headset and taken out. A
> dog tag, which is small and part of a puzzle, stays physical: it is held at its real size, pinched between the thumb
> and first finger with a finger pose of its own, read by turning it over, and the player can walk while holding it.

## Pitfalls

- **Tuning a broken method.** When a gesture fails twice in the headset, change how it works; new numbers move the failure around.
- **A set hand pose and a tight let-go on a handle.** The pose never matches a real hold, and 30 cm or a moment of tracking loss throws the hand off. Draw the hand where it took hold, turn by the real palm, release on an open hand or far off for a short time.
- **Testing only the ideal motion.** Players pull straight back, lift, overshoot and grab mid-bar. Test those, ideally from recordings.
- **Places and rest shapes from the model file.** Skins, static models and bone origins disagree with what the game draws, and a rag built from its file pose stands straight up. Read places and shapes from the animations and check them in the game.
- **Inventing steps the game's scene does not show.** Players notice. Copy the scene's steps and mark what you invented.
- **Two paths for one thing.** A thing held by either hand, or thrown by either system, must behave the same. Share one helper.
- **Gestures fighting each other.** Tipping to empty a cylinder read as a close; reaching in after a squeeze pulled a pin. Give each gesture a direction or a state the others cannot produce.
- **Body slots stealing an item's squeeze.** A hand at a held item's part must win over the chest or hip slot.
- **The game's use button still live.** A squeeze can trigger the flat use before the hand fit catches. In VR, use an item with a hand fit only through its fit.
- **Flat conveniences that act on the hands.** BunkerVR's generator put the next fuel can into the hand after each pour, for the flat animation's sake; in VR an item appearing in a hand the player has emptied feels like a bug. Leave the hand empty and let the player take the next one.
- **The flat grab's helpers left on.** Reduced mass and speed caps made for a mouse make held objects weightless and let fast hands lose them. Restore the real mass and lift the cap in VR.
- **Sleeping bodies.** A body at rest ignores a speed set from a script. Wake it before every push.
- **State in the wrong place.** Gesture globals that survive a level change, and consumable counts kept on the hand, cause dead buttons and free refills. Clear globals on level entry and reset; keep counts on the item.
- **The mod's objects left in kept levels.** Engines that keep visited levels in memory also keep whatever the mod made in them. When a level is left, finish any item in use (let it go, or use it up), destroy every entity the mod made for the hands, and keep those entities out of saves. In BunkerVR a flare burning in the hand at a level door stayed hanging in the old level and came back to the inventory unlit.
- **Menus that reset the hands.** Check what the game's own inventory does to held items. Flat games often put items away while a menu is open and make new ones when it closes; nobody notices on a monitor, but every bit of state the hands built up is lost. In BunkerVR, opening the inventory resets a lit torch, a burning flare, an opened fuel lid, the cutters' two-hand hold and a part-loaded revolver; keeping the hands' items as they are while the inventory shows on a panel is planned.
- **Shortcuts past the game's checks.** A body slot or gesture that calls the game's item functions directly skips the checks the game's own key path makes first. Find the conditions the flat path tests (may the player equip now, is the player underwater, is a level script holding the hands) and test the same ones, with the refused tap when they fail. BunkerVR's hip and shoulder slots once drew guns underwater, and in scripted moments where the level takes the player's items away.
- **Throw speed from the held object, assist on every release.** Use the controller's trail, clear it on snap turns, keep world collision on at release, and boost only above a throwing speed.
- **Sounds in the head.** Interface sounds and camera-entity sounds don't belong to items. Play them at the thing.
- **A buzz that lies.** Buzz from what the game did, not from what the hand asked for.
- **Engine camera smoothing on hand-driven moves.** The view trails the body and held hands slide. Place the camera directly.
- **Measuring through an animation.** Recoil or use animations move the held thing; don't re-measure grips while they play.
- **Fine two-hand work near each other.** Controllers collide before drawn fingertips meet. Use a trigger or a larger reach.
- **Frame-count smoothing.** Shares per update lag twice as much at 45 Hz. Use time constants.
- **A button name as the only lesson.** A hint that names a button does not teach a multi-step gesture. Teach the steps at the item.
- **Glow and ghost hands everywhere.** Use cues only where a step is unclear, with the game's own effects.

## Checklist

- [ ] For each item, the game's use animation, item animation and sound events are read, and the hand steps copy them.
- [ ] The design notes list which steps are invented and which native VR games were studied, with sources.
- [ ] The gesture replaces the trigger only; the game's own result code still runs.
- [ ] Items doing the same job share one system and one result.
- [ ] Every turned thing uses the door hold: taken where the hand is, turned by the real palm, generous let-go.
- [ ] Every catch-up and smoothing uses time constants.
- [ ] Every threshold has hysteresis.
- [ ] Every refused action gives the refused tap.
- [ ] Every buzz comes from the haptic table and lands on the same frame as its sound.
- [ ] Every item sound plays at the item.
- [ ] Parts and points are read from the drawn pose and checked in the game from more than one side.
- [ ] Each item has a grip with its own finger pose (see [Body and hands](06-body-and-hands.md)).
- [ ] Gesture attempts are logged with their numbers, capped per attempt, not per session.
- [ ] Gesture globals are cleared on level entry, death and reset.
- [ ] Throws use the controller's trail, boosted only above a throwing speed, energy-capped by weight.
- [ ] The flat use path cannot fire while a hand fit is in progress.
- [ ] Hints show at the hand until learned; multi-step items have a lesson.
- [ ] Each item has a station in the test map and a replay where possible.
- [ ] Every mechanic has been tried in a headset by someone other than its author.

## Further reading

- [VR Design Unpacked: The Incredible Details of Half-Life: Alyx](https://www.roadtovr.com/these-details-make-half-life-alyx-unlike-any-other-vr-game-inside-xr-design/) (Road to VR)
- [VR Design Unpacked: The Best Shotguns in VR](https://www.roadtovr.com/inside-xr-design-best-shotguns-in-vr-what-makes-them-great-feedback/) (Road to VR)
- [Half-Life: Alyx developer commentary, transcribed](https://combineoverwiki.net/wiki/Developer_commentary/Half-Life:_Alyx) (Combine OverWiki)
- [Valve Talks Half-Life: Alyx And Why Arms Don't Work In VR](https://www.gameinformer.com/interview/2020/03/23/valve-talks-half-life-alyx-and-why-arms-dont-work-in-vr) (Game Informer)
- [Rebuilding Resident Evil 4: What it Took to Bring Capcom's Classic to Oculus Quest 2](https://developers.meta.com/horizon/blog/rebuilding-resident-evil-4-what-it-took-to-bring-capcoms-classic-to-oculus-quest-2/) (Meta)
- [Capcom Keeps Bringing Resident Evil To VR: Here's How And Why](https://gameinformer.com/2024/07/04/capcom-keeps-bringing-resident-evil-to-vr-heres-how-and-why) (Game Informer)
- [Why Throwing in VR Sucks, and How to Make it Better](https://www.gamedeveloper.com/design/why-throwing-in-vr-sucks-and-how-to-make-it-better) (Game Developer)
- [Grab best practices](https://developers.meta.com/horizon/design/grab_bp/) and [Haptics: best practices](https://developers.meta.com/horizon/design/haptics-best-practices/) (Meta)
- [Create a Hand Grab Pose](https://developers.meta.com/horizon/documentation/unity/unity-isdk-creating-handgrab-poses/) and [Climbing locomotion](https://developers.meta.com/horizon/documentation/unity/unity-isdk-locomotion-climbing/) (Meta Interaction SDK)
- [Accessibility checklist](https://developers.meta.com/horizon/design/accessibility-checklist/) (Meta)
- [Skeleton Poser](https://valvesoftware.github.io/steamvr_unity_plugin/articles/Skeleton-Poser.html) (SteamVR Unity Plugin: per-finger rules for held objects)
- [CircularDrive.cs](https://github.com/ValveSoftware/steamvr_unity_plugin/blob/master/Assets/SteamVR/InteractionSystem/Core/Scripts/CircularDrive.cs) (SteamVR Unity Plugin: a hand-turned interactable)
- [Implementing grenades](https://h3vr-modding.github.io/wiki/creating/implementing/grenades.html) (H3VR modding wiki: pins and fake/real levers)
- [XR Socket Interactor](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.4/manual/xr-socket-interactor.html) (Unity XR Interaction Toolkit)
- [Breaking the Tracking: Enabling Weight Perception using Perceivable Tracking Offsets](https://doi.org/10.1145/3173574.3173702) (Rietzler et al., CHI 2018)
- [Pseudo-Haptic Weight: Changing the Perceived Weight of Virtual Objects By Manipulating Control-Display Ratio](https://doi.org/10.1145/3290605.3300550) (Samad et al., CHI 2019)
- [Using Pseudo-Stiffness to Enrich the Haptic Experience in Virtual Reality](https://doi.org/10.1145/3544548.3581223) (Weiss et al., CHI 2023)
- [The Elegance of First-Time User Experience in Valve's The Lab](https://www.gamedeveloper.com/game-platforms/the-elegance-of-first-time-user-experience-in-valve-s-the-lab) (Game Developer)
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/full-list/)
