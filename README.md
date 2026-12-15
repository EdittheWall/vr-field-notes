<div align="center">

# VR Field Notes

**A guide to turning a flat PC game into VR, from the making of BunkerVR, an AI-assisted VR mod for Amnesia: The Bunker.**

<a href="https://github.com/EdittheWall/BunkerVR"><img src="https://img.shields.io/badge/From-BunkerVR-8a1c1c?style=for-the-badge" alt="From the making of BunkerVR"></a>
<a href="https://github.com/EdittheWall/vr-field-notes/discussions"><img src="https://img.shields.io/badge/Questions-Discussions-2e8b57?style=for-the-badge" alt="Questions in Discussions"></a>
<a href="#license"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-555555?style=for-the-badge" alt="License: CC BY 4.0"></a>

</div>

[BunkerVR](https://github.com/EdittheWall/BunkerVR) is a free VR mod for Amnesia: The Bunker. It is playable from
start to finish, with full arms, every item used by hand, real crouching and leaning, comfort options, and an
installer for the Steam, Epic and GOG versions. It was made with AI assistance: Mina Studio decided what to build and
tested every change in a headset, and [Claude](https://www.anthropic.com/claude), an AI assistant by Anthropic, wrote
the code, ran the tests and kept the project's notes on what worked, what didn't and why. This guide is made from
those notes, written up the same way ([chapter 13](13-working-with-an-ai-assistant.md) describes how the work was
split).

It starts with getting a flat PC game into a headset (what the community calls flat2VR) and keeps going past that
point: hands and a body, rebuilding each mechanic for the hands, comfort, performance, testing without a headset, and
getting the mod to players. The techniques are general (OpenXR on Windows, any graphics API, any engine). The
examples are concrete: real numbers, real mistakes, and what fixed them.

> [!NOTE]
> This is one project's experience: one game on one engine (Frictional Games' HPL engine, drawing with OpenGL),
> tested on a handful of headsets. It isn't the only way to do any of this, some of it won't fit your game, and some
> of it may be wrong. If you know a better way or spot a mistake, please say so in
> [Discussions](https://github.com/EdittheWall/vr-field-notes/discussions). Corrections are some of the most useful
> things anyone can post there.

## Who it's for

- You mod games and can read and write some C++.
- You may never have used OpenXR or made anything for VR.
- You want a full VR port, not a stereo camera on a flat game: hands, a body, comfort, and something players can
  install in five minutes.

## Where to start

If you are starting from nothing, read chapters 01 to 04 in order. They take you from choosing a game to walking
around in it with a headset on. After that, go to the chapter you need:

- The game is in the headset but still plays like a flat game: chapters 05 to 08.
- It runs too slowly, or every change takes too long to test: chapters 09 and 10.
- You are getting ready to release: chapters 11 and 12, then the checklists in chapter 14.

Each chapter explains the technique first and then, in boxes marked **In BunkerVR**, what the project actually did and
measured. Every chapter ends with pitfalls, a checklist and further reading. Terms you don't know are in the
[glossary](resources.md#glossary).

## Contents

**Part 1: Getting started**

| Chapter | What it covers |
|---|---|
| [01. Choosing a game](01-choosing-a-game.md) | Which games can become good VR mods, and the legal side |
| [02. Getting into the game](02-getting-into-the-game.md) | Proxy DLLs, hooks, byte patterns, a log, failing safe |

**Part 2: Seeing and moving**

| Chapter | What it covers |
|---|---|
| [03. The picture in the headset](03-the-picture-in-the-headset.md) | OpenXR, stereo rendering, the interface in the room, resolution |
| [04. Input and moving around](04-input-and-movement.md) | Controllers, the game's keys, turning, the floor, the player's height |

**Part 3: Making it play like a VR game**

| Chapter | What it covers |
|---|---|
| [05. Talking to the game's code](05-talking-to-the-game.md) | Script bridges, patches to the game's scripts, games without scripts |
| [06. The body and the hands](06-body-and-hands.md) | Arms by IK, finger poses, grips, held items, real-height stealth |
| [07. Every mechanic by hand](07-mechanics-by-hand.md) | Turning each action into something done with the hands |
| [08. Comfort](08-comfort.md) | Forced camera moves, knockdowns, cutscenes, settings policy |

**Part 4: Making it good**

| Chapter | What it covers |
|---|---|
| [09. Performance](09-performance.md) | Frame budgets, measuring, dynamic resolution |
| [10. Testing without a headset](10-testing-without-a-headset.md) | A pretend headset, replays, the test pyramid |

**Part 5: Getting it to players**

| Chapter | What it covers |
|---|---|
| [11. Shipping a mod](11-shipping-a-mod.md) | Player builds, patches not game files, the installer, releases |
| [12. Players, testers and getting found](12-players-and-community.md) | Bug reports, testers, mod directories, video, search |

**Part 6: How it was made**

| Chapter | What it covers |
|---|---|
| [13. Working with an AI coding assistant](13-working-with-an-ai-assistant.md) | The method behind BunkerVR's code |
| [14. Lessons and checklists](14-lessons-and-checklists.md) | The lessons that cost the most, and checklists to copy |
| [Resources](resources.md) | Specs, tools, communities and a glossary |

## The order that worked for BunkerVR

BunkerVR was built in these phases. Each one ends with a result you can check. From phase 2 on, that check happens in
the headset, and nothing moves on until it works there.

| Phase | Goal | Done when |
|---|---|---|
| 0. Reconnaissance | Know the game: its graphics API, the DLLs it loads, its scripts, its update history, where the camera and input live | A notes page listing every hook you will need |
| 1. In the game | A proxy DLL with a log; hooks found by byte patterns that must match exactly once; a watcher process that releases held keys if the game crashes | The log shows every hook found |
| 2. A picture in the headset | An OpenXR session, the head's pose in the game's camera, both eyes drawn in one game frame, the interface on a panel in the room | The game seen in 3D, steady |
| 3. Hands and moving | Controller bindings, the game's keys pressed by keyboard layout, turning, recentering, the floor, the player's height | Walk, turn, crouch, pick something up |
| 4. A line to the gameplay code | The mod's own functions, callable from the game's scripts | A script gets a hand's pose in one call |
| 5. The body | Arms by inverse kinematics (IK), legs under the real head, finger poses, grips | Looking down shows a believable body |
| 6. Every mechanic by hand | One item at a time, each following the game's own animation for the job | Every item works without a flat cutscene |
| 7. Comfort | Nothing moves the view; forced moves happen during a blink; a comfort vignette; seated play | A full playthrough with no discomfort |
| 8. Polish | Haptics, sounds, hints, the frame budget, a consistent look | Players say it feels native |
| 9. Release | Player build, installer, logs collector, changelog, public repository | A stranger installs it in five minutes |

## Ten lessons worth knowing at the start

1. Nothing moves the player's view except the player. A flat game's small camera slides, rolls and shakes all
   disorient in VR: hide each forced move in a blink (a short fade to black), or drop it.
2. Draw both eyes inside one game frame, never one eye per frame.
3. Take positions on a trigger pull, never by waiting for the player to hold still.
4. Press the game's keys by the character they type on the player's keyboard layout, not by their position on a US
   keyboard.
5. Follow the game's own animation for each job: the hands should do what the flat game shows.
6. Anything turned by hand is held and moved the way a door is. When a gesture keeps failing, change the method, not
   the numbers.
7. One intended way to play each core mechanic, not a menu of options; comfort settings stay a choice. Never change a
   player's settings while they play.
8. Measure performance on an idle PC, before and after each change, and expect identical runs to differ by 2 to 4%.
9. Read the logs before guessing.
10. Ship patches, not the game's files, and keep the mod free.

## Questions, your own mod, corrections

Making a VR mod of your own? The [Discussions](https://github.com/EdittheWall/vr-field-notes/discussions) tab is
there for it:

- **Q&A:** stuck on something? Ask. No question is too basic; everyone starts somewhere.
- **Show and tell:** your own VR mod, finished or not.
- **Ideas:** a technique that worked for you, something this guide should cover, or something in it that's wrong or
  out of date.
- **General:** anything else about making VR mods.

Replies can be slow (this is a spare-time project), and other modders there may well know more. Bugs in BunkerVR
itself go to [BunkerVR's issues](https://github.com/EdittheWall/BunkerVR/issues).

## License

The text of this guide is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([LICENSE](LICENSE)):
share and adapt it with credit. The code samples are under the MIT License ([LICENSE-CODE](LICENSE-CODE)), the same
as BunkerVR's code.

## Credits

BunkerVR and this guide were made by **Mina Studio** with **[Claude](https://www.anthropic.com/claude)**, an AI
assistant by Anthropic. Mina Studio decided what to build, tested every change in the headset and approved everything
that was published. Claude wrote the code, ran the tests, kept the notes and drafted this guide from them, and every
chapter was checked against its sources. [Chapter 13](13-working-with-an-ai-assistant.md) describes how the work was
split.

Many of the lessons here come from BunkerVR's testers and players, whose reports found problems no single PC would
have shown.

This guide is not affiliated with Frictional Games, Khronos, Meta, Valve or any headset maker. Amnesia: The Bunker
belongs to Frictional Games.
