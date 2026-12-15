# 12. Players, testers and getting found

Once a mod leaves your PC, other people's headsets, PCs and settings decide whether it works. This chapter covers testers, how to get bug reports you can act on, reading logs before guessing, answering players, and how people find a free mod at all: directories, Reddit, Steam, YouTube and search engines. It ends with donations. BunkerVR's testers and players found bugs that no amount of testing on one PC would have shown, and its first weeks in public showed how easily a fixed bug looks unfixed when nobody answers.

## Testers

### A few testers, many headsets

You do not need many testers; you need different ones. A VR mod depends on the headset, its runtime, the way it connects to the PC, the controllers, the graphics card and the game's settings. Two testers with the same headset mostly find the same bugs; two with different headsets find different ones.

Pick for variety:

- **Runtimes:** the Meta (Oculus) runtime, SteamVR, Virtual Desktop's own runtime (VDXR), and any vendor runtime your target players use.
- **Connections:** a Quest reaches the PC in four ways. Link (by cable) and Air Link go through the Meta runtime, Steam Link goes through SteamVR, and Virtual Desktop goes through its own runtime or into SteamVR. Each path has its own idea of where the floor is and how frames are paced.
- **Controllers:** Touch, Index (Knuckles), PlayStation VR2 Sense, Pico. Each runtime presents them differently.
- **Graphics cards:** at least one card that struggles. A tester with a mid-range card is worth more than two with the newest ones.

> **In BunkerVR:** five private testers played before the first public release: two with PlayStation VR2, one with a Valve Index, one with a Pico 4 and one with a Pimax, all through SteamVR. The development PC covered an Oculus Rift CV1 on the Meta runtime and a Quest 3S through Steam Link. The README's headset table grew out of that: Rift CV1, Quest 3 and 3S, PlayStation VR2 and Pico 4 "work well", the Index is "being tested", and Pimax is "not tested yet".

### What each headset taught

Every tester found something the development PC could not have shown.

| Tester's setup | What they found | What changed |
|---|---|---|
| PlayStation VR2 through SteamVR | Double vision whenever the player was hurt. The game's own image-trail effect was on by default for them; on the development PC it had been turned off by hand long before. | The mod's scripts leave out the image trail, radial blur and color fringing while VR runs. |
| PlayStation VR2 through SteamVR, RTX 2070 | The game's high default settings held the headset at 45 frames a second, and lower in the heaviest areas. | Lighter graphics set once, on a first install (chapter [11](11-shipping-a-mod.md#first-start-settings-lighter-graphics-once)). This tester's logs became the reference for a weak graphics card. |
| Valve Index through SteamVR | Combination locks could not be used when facing some directions; the player's own sounds came from the middle of the play area instead of the head; nailed planks could not be grabbed. | All three fixed before the first public release. |
| Pico 4 through Virtual Desktop into SteamVR | The floor was measured again every session and never kept: that setup puts the room's origin on the floor, and the mod's plausibility check rejected it. A hint label at the left hand never appeared, because SteamVR refused the mod's 17th swapchain. | On SteamVR, the play area's floor is now accepted when the head is more than 0.8 m above it. Everything except the eye images is drawn into the mod's own textures on SteamVR (chapter [03](03-the-picture-in-the-headset.md#steamvrs-16-swapchains)). |
| Pimax through SteamVR | Too many options; the revolver's reload could not be worked out without help; the picture looked soft. Pimax's own runtime uses a controller profile that the mod did not bind and that BunkerVR found no public documentation for, so this tester played through SteamVR. | Fewer options and more fixed defaults; each eye rendered at the headset's own resolution in 2.11. The reload is still taught only by a hint. |

### Testers run the game's defaults; you don't

Months of development change your own game settings in ways you forget: debug switches, effects you turned off because they bothered you once, a resolution you picked for a test. Testers have the game's defaults, or settings of their own you have never seen. When a tester reports something you cannot reproduce, compare settings first:

1. Their game settings file (BunkerVR's logs zip includes it) against the game's defaults.
2. Your own settings file against the game's defaults.

```powershell
# Compare two game settings files attribute by attribute (the HPL engine writes XML-like .cfg files).
function Get-Attributes([string]$file) {
    $map = @{}
    foreach ($tag in [regex]::Matches((Get-Content $file -Raw), '<(\w+)\s([^>]*)>')) {
        foreach ($a in [regex]::Matches($tag.Groups[2].Value, '(\w+)="([^"]*)"')) {
            $map["$($tag.Groups[1].Value).$($a.Groups[1].Value)"] = $a.Groups[2].Value
        }
    }
    $map
}
$theirs = Get-Attributes 'logs\game\user_settings.cfg'
$base   = Get-Attributes 'defaults\user_settings.cfg'
foreach ($k in (@($theirs.Keys) + @($base.Keys) | Sort-Object -Unique)) {
    if ($theirs[$k] -ne $base[$k]) { '{0,-45} {1,-12} -> {2}' -f $k, $base[$k], $theirs[$k] }
}
```

Any fix belongs in the mod, never only in your own settings. If an effect breaks VR, the mod turns it off while VR runs, and the player's saved setting stays as it was for flat play.

> **In BunkerVR:** besides the image trail, the development PC's settings file once had the game's god mode switched on, which let the revolver fire with an empty cylinder. A debug flag in your own settings can hide a bug or invent one. Check your own file whenever a result looks too good.

### Builds for testers

Give testers a real installer, the same kind players will get, not a zip and instructions. If the builds must not spread, tie each one to its tester (chapter [11](11-shipping-a-mod.md#builds-for-testers) describes BunkerVR's per-tester builds and their limits). Bump the version for every build you send, so each log says which build the tester ran. An update then takes four steps: bump the version, commit, rebuild and send. The tester runs the new installer and keeps their saves and settings.

### Save the logs before you test

When a tester or player reports on a session, copy their logs and your own from that session before you run anything. Your own reproduction runs rotate the mod's logs and overwrite the game's logs, and a session's logs are the only record of what really happened.

> **In BunkerVR:** the mod keeps only a fixed number of older logs, and the game overwrites a test map's log on every run. A few automated test runs after a headset session once pushed that session's log out of reach. The recordings of the session's marks survived; the logs did not. Copy first, then test.

## Getting bug reports you can use

Most players will not write a precise report, and they should not have to. Make the useful parts automatic.

### A "mark" button

Give players a button combination that flags the moment something goes wrong, without leaving the game. Make it hard to press by accident and easy to remember, and have it record everything you would want to know about that moment.

> **In BunkerVR:** the player holds the left thumbstick in and clicks the right thumbstick. Both controllers buzz, so the player knows it worked. The mod writes `MARK n` into its own log with its frame timings, and the game's scripts write `MARK n` into the game's log with what they kept of the last few seconds (what the hands held, the last turns). The mod saves images of both eyes and of the interface, and writes the last two minutes of the head, both hands and every button to a file. When a player says "mark 2 was when the shotgun fell through the floor", search both logs for `MARK 2` and open mark 2's images.

A simplified version of BunkerVR's function:

```cpp
// Left thumbstick held in, right thumbstick clicked: flag this moment.
static int MakeMark(const char* why, char* prefix, int prefixSize)
{
    static int marks = 0;
    ++marks;
    SendScriptCommand(1000 + marks);        // the scripts log "MARK n" and their last few seconds
    Buzz(0, 0.08f, 0.6f);                   // both hands feel that it worked
    Buzz(1, 0.08f, 0.6f);
    Log("MARK %d (%s): the game's log has the same number.", marks, why);
    LogFrameTimings();
    MotionFilePrefix(prefix, prefixSize, marks);   // "<date>_<time>_mark<n>"
    MotionSave(prefix, why, marks);                // the last two minutes of head, hands, buttons
    return marks;
}
// The caller then asks for the next frame's images (both eyes and the interface), named by `prefix`.
```

The recording is what makes the mark worth having. With the head and hand motion from a real session, BunkerVR's internal test tools can play the moment back through the pretend headset on the development PC (chapter [10](10-testing-without-a-headset.md#the-players-motion-recorded-and-played-back)). A report becomes a repeatable test.

### One click for the logs

After playing, the player double-clicks one shortcut and gets one zip on the desktop: the mod's and the game's logs, the marks, the settings, a description of the PC's VR setup and crash dumps, and nothing personal (chapter [11](11-shipping-a-mod.md#the-logs-collector) lists BunkerVR's). Tell players where the zip is and what is in it, in the README, on the installer's last page and in the bug form. Players attach files they understand.

### Issue templates that ask for the zip

GitHub's issue forms turn a blank text box into a short form. Ask only for what the logs cannot tell you, plus the zip. Turn off blank issues so that reports go through a form (people with write access to the repository still see a blank-issue option).

```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: Bug report
description: Something doesn't work, looks wrong or feels wrong in the headset.
labels: ["bug"]
body:
  - type: markdown
    attributes:
      value: |
        **Logs:** close the game, double-click **MyMod Logs** on your desktop, and drop the zip below.
        **Marking the moment:** hold the left stick in and click the right stick when it happens.
  - type: input
    id: version
    attributes: { label: Mod version, description: "Shown in Windows' Installed apps." }
    validations: { required: true }
  - type: dropdown
    id: headset
    attributes:
      label: Headset and connection
      options: ["Rift / Rift S", "Quest through Link or Air Link", "Quest through Steam Link",
                "Quest through Virtual Desktop", "Valve Index", "PlayStation VR2", "Pico", "Other"]
    validations: { required: true }
  - type: textarea
    id: what
    attributes: { label: "What happened, and what did you expect?" }
    validations: { required: true }
  - type: textarea
    id: logs
    attributes: { label: Logs zip, description: Drag the zip from your desktop into this box. }
    validations: { required: true }
  - type: checkboxes
    id: checks
    attributes:
      label: Before sending
      options:
        - label: I ran the mod's installer again after the game's last update or file check.
```

Put a second, short form beside it for ideas, and a `config.yml` containing `blank_issues_enabled: false` in the same folder.

> **In BunkerVR:** the bug form also asks for the OpenXR runtime (Meta, SteamVR, Virtual Desktop, or "other or not sure", since the logs zip names it anyway), where in the game the problem happened, whether it happens every time, and whether the player made a mark. The headset list names each Quest connection separately, because each one reaches the PC through a different runtime. The idea form asks what the player would like, why, and which other VR game does it well.

## Read the logs before you guess

A report describes a symptom in the player's words, and the cause is usually somewhere you would not have guessed. Read these first:

1. **The first line of the mod's log:** which build and which version.
2. **The system report:** the runtime, the graphics card and driver, the screens, and which overlays and frame limiters are running.
3. **The settings files:** the game's and the mod's, compared with the defaults.
4. **Errors:** script exceptions and failed calls in the game's log and the mod's log.
5. **Marks:** `MARK n` in both logs, the images, the recording.
6. **The runtime's own logs:** SteamVR keeps logs of its own for each game and for its compositor. They record things your log cannot see, such as a refused swapchain.

Then form a guess, and test it against the logs.

| What the player reported | What the logs showed | The fix |
|---|---|---|
| The left stick will not walk forward or left; pushing left tilts the head | A French AZERTY keyboard layout. The mod pressed the game's movement keys by their position on a US keyboard, but the game reads the character typed, so W and A arrived as Z and Q, and Q is the game's lean key. | Keys are pressed by the character they type on the player's layout, following the game's own key bindings (2.10). |
| Nothing in the main menu can be pressed (Index) | The game's window was set to 6144 x 3240, far larger than any of the player's screens. The menu pointer moves Windows' cursor, which cannot leave the screens, so most of the menu was out of reach. The controllers were fine. | A reply with the steps to set the window size back in the game's settings file. |
| Double vision when hurt | The game's image-trail effect, on by default. | The effect is left out while VR runs. |
| The floor is measured again every session | The runtime's room origin sat on the floor, and the mod's check rejected it. | On SteamVR, the check accepts a floor well below the head. |
| A hint label never appears | SteamVR's own log showed that the 17th swapchain was refused. | Everything except the eye images is drawn into the mod's own textures on SteamVR. |
| The Epic copy does not start VR | Some of the places the mod hooks were not found, because the Epic executable differs from Steam's. | It turned out to be the no-Steam executable that Steam also installs, so support was built and tested on a Steam copy (2.11). |

Two lessons from these:

- **The player's description points at the wrong place.** "The stick is broken" was a keyboard layout. "The controllers aren't recognized" was a window size.
- **Your own setup hides whole classes of bugs.** A US keyboard, a single monitor at a normal resolution and hand-edited settings meant that none of these ever happened on the development PC.

## Answering players

### Answer fast, and answer fixed bugs

A report with no reply looks ignored, and a fixed bug with no reply looks unfixed. Players do not read changelogs line by line looking for their bug, so tell them.

> **In BunkerVR:** under another creator's video, a player wrote that their stick problem had no reply and no fix. 2.10 fixed it a few days later, but nobody told the player, and their comment stayed under a video other players were watching. The fix was real, but to everyone reading that comment it did not exist.

Set yourself a rule: every report gets a first reply within a day or two, even if it only says you have the logs and are looking. Every report a release fixes gets a reply when the release is out.

### A reply that works

- Thank the player, and thank them for the logs if they sent any.
- Explain the cause in plain words, if you know it.
- Say what fixes it: which version, and what to do (usually "run the new installer over your current install").
- Say what to do if the problem persists: send the logs zip, and you will reopen the issue.
- If they wrote in another language, reply in their language as well. A translation tool is enough; a few lines in their language show that you read the report.

```text
Thanks for the report and the logs. The cause was your keyboard layout: on a French
(AZERTY) keyboard the mod pressed Z and Q where it meant W and A, and Q is the game's
lean, which is why pushing left tilted your head. 2.10 fixes it: the mod now presses
keys by the character your keyboard types. Run the 2.10 installer over your current
install; saves and settings are kept.

If it still happens on 2.10, close the game, double-click "MyMod Logs" on your desktop
and attach the zip here, and I'll reopen this.
```

Close the issue when the release is out, or when the reporter confirms the fix. Answer questions that are not bugs too. "Does it work on Quest 2?" deserves an answer (if the mod only talks to the PC's OpenXR runtime, a Quest 2 reaches it in the same ways a Quest 3 does) and an invitation to report back.

Some reports are about the player's own setup, not the mod, and the same answer will be needed again; put those in a short FAQ in the README. One example from BunkerVR: on SteamVR, Steam may show a flat game on its Desktop Game Theatre screen until the mod's VR session starts, and a player can easily mistake this for the mod opening in theater mode. Players can turn the theater off for each game in Steam, in the game's Properties, General, "Use Desktop Game Theatre while SteamVR is active".

### Keep one register of reports

Reports arrive everywhere: GitHub issues, comments under your videos and under other creators' videos, the game's Steam forum, mod directories, Discord and testers' logs. Keep one table of all of them.

| Report | Where, headset and runtime | State | Next step |
|---|---|---|---|
| Left stick won't walk forward | GitHub issue; Quest 3 through Virtual Desktop | Fixed in 2.10 | Reply, ask to confirm, close |
| One eye brighter than the other | Video comment; Quest 3, Meta runtime, AMD card | Fixed in 2.10, not confirmed on an affected PC | Ask the player to try 2.10 |
| Revolver reload hard to work out | Review video; Pimax, SteamVR | Open | A first-time lesson at the gun |

Use a small set of state words and stick to them: *fixed in* (released), *fixed for the next release*, *open*, *needs info*, and *not ours* (the runtime's or the PC's problem). Go through the table after every release, so that everyone whose report the release fixed gets a reply.

Keep a second short table of wishes, with an honest note on each: fits the mod, planned, out of scope, or not possible. Some requests cannot be done by a PC mod at all (a standalone Quest version, for example) and deserve a clear, friendly no.

Also write down what players praise. It tells you what not to break when you polish. BunkerVR's players praised doing everything by hand and how frightening the game is in VR, and those two things set the direction for every later change.

Some wishes come to every VR mod, so prepare an answer for each:

- **Playing flat without uninstalling.** Offer a switch that tells the DLL to stay out and gives the game its original
  files back, and a way to turn VR on again.
- **The Steam Workshop.** Not possible for a DLL mod: the Workshop ships game content, not a DLL and patched scripts.
  The installer is the way.
- **Co-op, or other mods' custom stories.** They have their own scripts and networking; usually out of scope.
- **Gamepad play with the headset as a screen.** That is a virtual-screen tool's job, not a VR port's.
- **A VR treadmill.** It works if it drives the controller's left stick.

Give yourself the same flat switch. BunkerVR's developer can turn the DLL off, set the VR settings aside and restore
the game's files with the store's file check, then reverse all of it; nothing is built or committed while the game is
flat, so no test ever runs against the wrong files.

### A changelog players can follow

The public changelog is where players check whether their bug is fixed (chapter [11](11-shipping-a-mod.md#the-changelog) covers its form). Link it in every reply and every release post. Keep a short "what's next" list in the README too: players ask fewer "is X planned?" questions when they can see the list.

## Getting found

A good mod that nobody can find helps nobody. Players find VR mods through a handful of places, and each needs something different from you.

### Mod directories and lists

| Place | What it is | What to do |
|---|---|---|
| UnflatVR | A directory of flat-to-VR mods, with install guides, review videos and letter grades | Check your listing after every release; ask for the version and status to be updated |
| The Flat2VR community | A large community of flat-to-VR modders and players, centered on a Discord server (flat2vr.com leads to it) | Post releases in its mod channel, after reading the channel's rules |
| awesome-flat2vr | A community-maintained GitHub list of flat games playable in VR | Open an issue or pull request when your version or status changes |
| PCVR Central | A searchable database of PC VR mods with community ratings | Check that your mod is listed |
| Nexus Mods, ModDB | General mod sites with pages for each game | A page that links to your release; Nexus forbids paywalled mods and supporter-only builds |

Listings go stale: they show the version and status from the day someone wrote them.

> **In BunkerVR:** UnflatVR listed the mod on its own initiative and opened a GitHub issue to say so. After 2.10 was out, its listing still showed 2.09 with the status "Experimental", and by the directory's own scoring that status accounted for all the points the listing lost. awesome-flat2vr still listed the mod as a 2.10 beta after 2.11 left early access. Both need a short, polite request after each release.

### Reddit

- Post where VR players are (r/virtualreality, the headset subreddits) and where the game's players are (the game's or the studio's subreddit).
- Use the subreddit's self-promotion flair if it has one; r/virtualreality, for example, has one for developers.
- A widely quoted rule of thumb on Reddit is that self-promotion should be a small part of what you post, about one post in ten. Each subreddit sets its own rules, often stricter ones, so read them before posting.
- Lead with a short gameplay video or GIF, then say what the mod is, what is new, which headsets it works with, and give the link.
- Leave donation links out of Reddit posts; the repository page has them.
- Space posts across subreddits over several days. The same text everywhere on the same day reads as spam and gets removed.
- Answer comments within a day, especially in the first hours.

> **In BunkerVR:** its first post on r/virtualreality appeared on Google's first page for the game's name plus "VR" at a time when the repository itself did not appear at all. A Reddit post can keep showing up in search results for years after its week on the subreddit's front page.

### Steam discussions

Every popular flat game has threads in its Steam discussions asking "VR?". They rank in search results, and the people reading them are exactly your players. Reply with one short post: what the mod is, that it is free, which store versions it supports, the link, and that you made it.

```text
There's a free VR mod for this now: BunkerVR. Full motion controls, playable from start
to finish, for the Steam, Epic and GOG versions. https://github.com/EdittheWall/BunkerVR
(I'm its developer, happy to answer questions here.)
```

Say that it's yours. Undisclosed self-promotion is what gets posts removed and annoys people. A Steam Community guide for the game ("How to play X in VR": what you need, the install steps, the SmartScreen step, running the installer again after game updates) stays findable long after a discussion thread has scrolled away.

### YouTube

Video is how most people decide whether a VR mod is worth trying.

- **Record the PC window,** not a phone pointed at a headset. That means anything drawn only in the headset (hint labels, the mod's menus, panels sent to the runtime as separate layers) must also be drawn in the monitor view, or it is missing from every recording. Give the monitor view a steady spectator mode for streamers, so viewers do not see every small head movement.
- **Short clips do best.** BunkerVR's own 48-second release trailer had the most views on its channel, ahead of a two-minute showcase. Cut a short for each update.
- **Put the download link in the first line of the description,** and put the words people search for in the title ("Amnesia: The Bunker VR mod", not only the mod's name).
- **Other creators matter more than your channel.** Several YouTubers covered BunkerVR on their own initiative, and their videos rank in search. When a big update lands, send each of them a short note through their channel's contact details, with what changed and the release link. Never offer anything in return for coverage.

> **In BunkerVR:** in its GitHub traffic over one two-week period, YouTube sent more visitors to the repository than all other sites combined, and Google sent none.

> **In BunkerVR:** on the mod's own channel, views fell with length: the 48-second trailer about 1,000, a two-minute
> showcase about 800, a 23-minute gameplay video about 560, a five-minute showcase under 400.

Small habits that help each video:

- One thumbnail style and font for every update, so the videos read as a series.
- Chapter times in the description, and a pinned comment with the download link and a question such as "What should
  come next?".
- A vertical short of 20 to 30 seconds, which reaches people who are not searching.
- On-screen text for things a monitor recording cannot show, such as a sharper headset image, instead of zooming in.
- Each site's file limits for GIFs: a 10-second clip at 576 x 324 and 15 frames a second came to 12.4 MB.

### Search engines

People type "<game> VR" into a search engine. Three things decide whether your repository shows up.

**The description becomes the title.** GitHub puts the repository's About description into the page title ("GitHub - owner/repo: description"), and search engines show that title as the result's headline. Put the words people search for in it.

> **In BunkerVR:** the description began as "Amnesia: The Bunker Unofficial VR Port." It lacked the words "VR mod", which is what people type. It now reads "Amnesia: The Bunker VR mod. A free, unofficial VR port with full motion controls, playable from start to finish." Six topics were added too, among them `vr-port`, `flat2vr`, `pcvr` and `game-mod`; GitHub's topic pages are indexed and link back to the repository.

**A renamed or replaced repository can drop out of search results for weeks.** When BunkerVR's first repository was renamed and a fresh one took its address (chapter [11](11-shipping-a-mod.md#your-email-address-in-commits) explains why), the address led to a private page for a while. Weeks later, Google had indexed the developer's profile, the topic pages and other sites that link to the repository, but not the repository page itself, even for a search of its exact description, although nothing on the page blocked indexing. The likeliest cause was that interruption. If you have to replace a repository, do it before you announce anything.

**Links bring the crawler back.** You cannot submit a github.com page in Google Search Console. Search Console only accepts a site you have verified, by placing a file, a meta tag or a DNS record on it, and you cannot do any of those on github.com's repository pages. What you can do is get the exact address linked from places search engines read every day: Reddit posts, YouTube descriptions, Steam threads and mod directories. A GitHub Pages site (`<you>.github.io`) can be verified in Search Console and can link to the repository, if you want a page you control; BunkerVR set that option aside.

Upload a social preview image in the repository's settings, so that links shared on Discord, Reddit and elsewhere show a picture instead of a generic card. GitHub only shares the image from a public repository, so add it when the repository goes public.

If you do set up a page you control, Bing Webmaster Tools can import it straight from Google Search Console, and
Bing's index also feeds other search engines such as DuckDuckGo.

Search for your mod's name before you settle on it. A name close to another project for the same game gets mixed
with it, both in search results and in the summaries search engines write at the top of a results page, which may send your players to the other project.

### Press

VR news sites take tips through a tips page, or a tips email address on their contact page. A tip is three lines: what the mod is, what is new (a full release, out of early access), and the release link with a gameplay video. Send it after the video exists, so they have something to show.

Start with outlets that have already written about mods of your game, or about a VR version of the studio's other
games: they know the audience exists. Post in the studio's own community mod channels too, without asking the studio
to promote the mod. And plan one more post for the game's next seasonal store sale: people who buy the game then are
looking for ways to play it.

### An order for release week

Each step should feed the next:

| When | Where | Why then |
|---|---|---|
| Release day | GitHub release, the repository's About and topics, Discord, your donation page | Everything else links here |
| Day 1 | YouTube video and a short | Every later post can link the video |
| Day 1 | Reddit (one subreddit), Steam "VR?" threads | Both rank in search within days |
| Day 2 | Creators who covered the mod before, the Flat2VR community, list maintainers | They now have a video to show |
| Day 3 | Press tips | The video and the first comments exist |
| Week 2 | Nexus Mods, ModDB, more subreddits (spaced out), a Steam guide | These stay up and rank for a long time |

And what not to do: post the same text everywhere on the same day, put donation links in community posts, or compare your mod with other mods for the same game. Show what your mod does.

## Donations

Keep donations voluntary and keep the mod whole. Lock nothing behind a tip: no early builds, no supporter-only features, no supporter-only downloads. Paywalls are what brought takedowns on other VR modders (chapter [11](11-shipping-a-mod.md#ship-patches-not-the-games-files)), and Nexus Mods' rules forbid them.

> **In BunkerVR:** donations go through a Ko-fi page, with memberships and the shop turned off. The README has a short Support section saying the mod is free and always will be, and the repository shows a Sponsor button through `.github/FUNDING.yml` (`ko_fi: <name>`). Donation links stay out of Reddit and Steam posts; the repository page carries them.

Two practical points:

- **Check what your payment processor shows donors.** Contact details entered at sign-up, such as a support phone number, can end up in front of donors. Review the public business details before the first donation arrives.
- **Thank people in general terms** in release posts. Do not tie thanks to amounts or names unless the donor asks.

## Pitfalls

- **Testers all on one headset.** They find the same bugs. Pick testers for their runtime, connection, controllers and graphics card.
- **Trusting your own settings.** Your game settings are not the defaults. Compare a tester's settings file with the defaults before anything else.
- **Fixing a VR problem in your own settings.** Players never get your settings file. Put the fix in the mod.
- **Testing over a tester's logs.** Your reproduction runs rotate and overwrite logs. Copy the session's logs first.
- **Bug reports without logs.** Make the logs zip one double-click away and require it in the issue form.
- **No way to say when.** A mark button gives you the exact moment, images of both eyes and the motion leading up to it.
- **Guessing from the player's description.** Read the build, the system report, the settings and the errors first; the cause is often elsewhere.
- **Silence on a fixed bug.** It reads as "no fix". Reply to every report the release fixed.
- **Reports scattered across sites.** Keep one register with fixed state words, and go through it after every release.
- **Stale directory listings.** They keep an old version and status for weeks. Ask the maintainers to update them after each release.
- **A description without the words people search for.** The About description is the search result's headline.
- **Replacing a repository after announcing it.** Its address can drop out of search results for weeks.
- **The same post everywhere at once.** It reads as spam. Space posts out and fit each one to its community.
- **Undisclosed self-promotion.** Say that you made it.
- **Things drawn only in the headset.** They are missing from every video. Draw them in the monitor view too.
- **Perks for donors.** Keep every build and feature free.

## Checklist

- [ ] Testers cover at least three runtimes, several connection paths and one weak graphics card.
- [ ] Every build sent to a tester has its own version number and comes with a real installer.
- [ ] You compare a tester's settings file with the defaults before chasing a report.
- [ ] You copy a session's logs before running anything yourself.
- [ ] A mark button records the moment: a line in every log, images of both eyes, the recent motion.
- [ ] One shortcut makes one logs zip, with nothing personal in it.
- [ ] The issue forms ask for the version, the headset and connection, the runtime and the zip; blank issues are off.
- [ ] Every report gets a first reply within a day or two.
- [ ] Every report a release fixes gets a reply when the release is out.
- [ ] One register of reports and wishes, updated after every release.
- [ ] The changelog and a "what's next" list are linked from the README and from every reply.
- [ ] Directory listings (UnflatVR, awesome-flat2vr and others) show the current version and status.
- [ ] The repository's About description contains the words people search for; topics are set; a social preview image is uploaded.
- [ ] Release week follows an order: release, video, Reddit and Steam, creators and communities, press, directories.
- [ ] Videos are recorded from the PC window, with headset-only elements drawn in the monitor view; the link is the first line of each description.
- [ ] Donations unlock nothing, and the payment processor's public details contain nothing private.

## Further reading

- GitHub Docs: [Syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
- GitHub Docs: [Configuring issue templates for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)
- GitHub Docs: [Classifying your repository with topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics)
- GitHub Docs: [Customizing your repository's social media preview](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview)
- GitHub Docs: [Displaying a sponsor button in your repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/displaying-a-sponsor-button-in-your-repository)
- Google Search Central: [Get your website on Google](https://developers.google.com/search/docs/fundamentals/get-on-google)
- Google Search Console Help: [Verify your site ownership](https://support.google.com/webmasters/answer/9008080)
- [UnflatVR](https://unflatvr.com/), a directory of flat-to-VR mods
- [awesome-flat2vr](https://github.com/jrejaud/awesome-flat2vr), a community list of flat games playable in VR
- [Flat2VR](https://www.flat2vr.com/), which leads to the Flat2VR community's Discord
- Road to VR: [PCVR Central, a database of PC VR mods](https://roadtovr.com/every-pc-vr-mod-database-steam/)
- Nexus Mods: [Donation options and guidelines](https://help.nexusmods.com/article/77-donation-options-guidelines)
- BunkerVR's issue forms: [.github/ISSUE_TEMPLATE](https://github.com/EdittheWall/BunkerVR/tree/main/.github/ISSUE_TEMPLATE) in the public repository
