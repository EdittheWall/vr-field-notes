# 13. Working with an AI coding assistant

BunkerVR's code was written with Claude Code, Anthropic's agentic coding tool, while its developer played every change in the headset and made every decision. This chapter describes how that split worked in practice, so you can reuse the method or decide it is not for you. It covers who did what, the notes that let each new session pick up where the last one stopped, the routine for each change, the traps an assistant falls into on Windows, privacy and permissions, and what an assistant cannot do at all. It describes one project's working method; it is not a recommendation of a product.

## What the arrangement was

The public README says it plainly: the code was written with Claude, using Claude Code, and every mechanic was designed, played and tuned in the headset. In practice that meant:

- The developer decided what to build, tried each change in a headset, described what felt wrong, and chose between the options the assistant laid out.
- The assistant read the game's scripts, data files and logs, wrote the C++ and the script changes, built and installed the mod, ran the test tools (including the pretend headset, the test runtime described in chapter [10](10-testing-without-a-headset.md)), and kept the notes.
- Nothing reached players without the developer's approval: no push, no release, no reply to a player.

The mod grew through hundreds of small changes, more than 500 commits in its development repository. Each has an entry in a status log that records what was reported, what caused it, what changed, and what was and was not checked.

## Who does what

| The developer | The assistant |
|---|---|
| Wears the headset; judges comfort, feel and look | Reads the game's scripts, data and logs; writes and builds the code |
| Decides what to build next, and how a mechanic should behave | Lays out options, with sources from native VR games and published guidance |
| Answers the in-headset checks; makes marks (the bug-report button chord) when something goes wrong | Writes the checks; reads the logs, marks and recordings afterwards |
| Gives permission to start the game on the PC; leaves the PC alone during runs | Runs the static checks, unit tests, pretend-headset replays and benchmarks |
| Publishes: README edits, releases, replies to players, posts | Drafts release notes, changelogs and replies for the developer to post |
| Approves downloads, new tools, pushes, force pushes and new repositories | Asks for tools that would help, saying what each is for and how big it is |
| Owns the settings and saves on the PC | Keeps copies, restores them after test runs, checks them by hash |

The split follows one rule: the assistant does everything that a program can check, and the developer does everything that needs a body in a headset or an account's authority.

### Every phase ends in the headset

The work went in phases: getting into the game, a picture in the headset, hands and movement, a line between the mod and the game's scripts, the body, every mechanic by hand, comfort, polish, and release. Each phase ended with something the developer could try in the headset, and nothing moved on until it worked there. A phase that only passes the assistant's checks is not done.

## Notes that carry the project between sessions

An assistant session starts with an empty context. It does not remember yesterday's session, the rule the developer gave last week, or why a function has an odd threshold. A project of this size cannot fit in one session's context either. So the project keeps its memory in files, and each new session reads them before doing anything else.

### The pieces

| Note | What it holds | Who keeps it |
|---|---|---|
| Hand-over page | Read first by every new session: the newest hand-over (where things stand, what is waiting, what to do next), then the standing reference (the developer's rules, the controls, paths, the routine) | The assistant, at the end of every session or whenever the state changes |
| Status log | One entry per change, newest first: the report, the cause, the fix, what was checked and what was not | The assistant, with every commit |
| Notes index | Every notes file and its state: current, reference, done or outdated | The assistant, whenever a notes file is added |
| Architecture page | How the parts fit: the two halves (the DLL and the scripts), one frame in order, how they talk, a file-by-file tour, where to change a given thing, rules that hold everywhere, weak spots | The assistant, after structural changes |
| Generated code map | Every function with its file, line, length and first comment line; the largest functions; the script bridge's functions and their callers | A tool, in seconds; never edited by hand |
| Lesson notes | Short notes that persist between sessions, one lesson each, with why it matters and how to apply it, plus an index with one line per note | The assistant, when a lesson is learned or a rule is given |
| Test list and results | The checks shown in the headset, and the developer's answers | Both |
| Research notes | What native VR games and official guidance do, with sources, gathered before a mechanic is designed | The assistant |

The lesson notes lived in Claude Code's auto memory: a folder of small Markdown files outside the repository, with an index file whose first 200 lines (or first 25 KB, whichever comes first) load at the start of every session. The other files load only when a session reads them. By the end there were about 95 lesson notes. Everything else lived in the repository, next to the code.

### The hand-over page

The hand-over page is the most important note. When a session ends, write a new hand-over at the top, so the newest comes first, and keep each one short enough to read in a minute:

```markdown
# Hand-over for the next session

Read this first, then the notes index, the architecture page and the code map.

## Where things stand
- Last change: the ladder's climb-off as a blink. On the work branch, not merged.
- Checked: script checker 0 errors; script tests all pass; tripwires 0; replay suite 62 of 62.
- Not checked: the headset. Test list check ladder.3 waits for the developer.
- Waiting on the developer: whether the climb-off may turn the player in the dark.

## Next
1. When ladder.3 passes: merge, then the two ledge checks.
2. Then the valve wheel's grip (the plan's step 4).

## Standing rules (details in the lesson notes)
- Nothing moves the player's view; forced moves happen in a blink.
- Never start the game on the PC without permission, and never during the developer's tests.
```

Keep the page from growing without limit. BunkerVR's grew to 234 KB, too long to read at the start of a session. The older hand-overs were moved word for word to an archive file (checked by rebuilding the original from the two parts), and the page shrank to 45 KB. Move the oldest hand-overs out whenever it passes about 60 KB again.

Say which note wins when two disagree. On BunkerVR, the standing reference on the hand-over page dated from early in the project, and the architecture page became the current account; the hand-over page says so at its top.

### Lesson notes

A lesson note records something learned the hard way, in a form a fresh session can act on. The shape that worked:

```markdown
---
name: no-stream-edit-on-crlf
description: never edit the CRLF game scripts with a stream editor's in-place mode; check endings after every edit
type: feedback
---
The game's scripts are CRLF. A stream editor's in-place mode turned a 5,855-line script into LF.

**Why:** a whole-file ending change hides the real diff, and files the game reads byte by byte can break.

**How to apply:** edit with a tool that keeps each file's endings. After any edit, compare the line
endings byte by byte with the last commit and read every removed line in the diff.
```

- Keep one lesson per note, and name it so it can be found by search.
- **Why** says what went wrong, so a later session can judge an edge case instead of following a rule blindly.
- **How to apply** says concretely what to do next time.
- Correct wrong notes as soon as you find them. On BunkerVR, a faulty line-ending check once led to "correcting" the notes to say every file was CRLF. A byte count showed that the C++ sources and the notes are LF, and the notes were put right again, with the reason.

### The code map and the architecture page

A generated code map answers "where is X" and "who calls X" without reading whole files. It is cheap to regenerate (BunkerVR's tool takes about ten seconds), so regenerate it after any change that adds or moves functions, and never edit it by hand. The architecture page answers "how does this fit together" and "where do I change a given thing", which no generator can. Together they let a fresh session find the right place to work in minutes, and they make weak spots visible: BunkerVR's map showed a 16,000-line source file and a 1,600-line input function, both listed to be split the next time someone works on them.

## Small changes, one at a time

### The routine for one change

Each change followed the same steps:

1. **Start clean.** `git status` shows nothing changed. If the developer's own testing changed a tracked file (the mod's settings, the test results), commit that first, on its own.
2. **Make the change** with an editing tool that keeps each file's line endings.
3. **Read the whole diff.** Compare line endings with the last commit, byte by byte.
4. **Run the static checks and unit tests:** the script checker, the script tests, the tripwires (checks that past mistakes have not come back), and a compile check of the changed C++.
5. **Build and install** with the game closed.
6. **Run the change's own pretend-headset test**, and the whole replay suite before a merge.
7. **Write the status entry and the in-headset checks**, then commit. Untested work goes on a work branch; the main branch is fast-forwarded only after the developer's headset check passes.
8. **Report in plain language:** what changed, what to try in the headset (as a numbered list), and what is not tested yet.

Code that could only be compiled, not run, stays on its branch. It never reaches the game folder, the testers or a release.

### One thing at a time, finished

An assistant can write changes faster than one person can test them in a headset. Left alone, that produces a pile of half-tested features that interact badly. On BunkerVR, 85 headset checks once went unanswered while new work piled up, and interplay faults (a change that eased the view over stairs, against knockdowns, ledges, swimming and level jumps) were found only afterwards, by an independent review. The rule that came out of it: one mechanic in progress at a time, and "done" means all of these:

- its own pretend-headset test, kept in the suite;
- the full replay suite and the static checks passing;
- an independent read of the diff for anything that touches the view, the hands or the frame loop;
- the developer's headset check answered;
- committed, with notes.

Park what cannot be finished rather than leaving it half-built. Fewer features that all work beat many that mostly work.

### A second check on every change

Before a change counts as done, check everything it can affect, not only what it was meant to fix:

- **List every caller and every piece of shared state** the change touches. Search the whole tree with a truly recursive search; see the PowerShell traps below for how a search can silently miss folders.
- **Check the other places it runs:** other levels, the paused game, loading screens, cutscenes, the testers' build, other controllers.
- **Read the whole diff once more** for leftovers, duplicated helpers and dead code.
- **Run the checks, the tests, the tripwires, the replays and the feature's test map** on every build the change affects.
- **Write down what was checked and what was not.** "Not checked in the headset" is a fact the developer needs.

For an independent read, give a fresh reviewer (a new session, or a separate agent) the diff and the code, not your conclusion. A reviewer handed your theory tends to confirm it.

Now and then, sweep the whole mod by kind of fault instead of by change, and read each hit in place. Sweeps that paid
off: every value set before a call is restored before every return; every number from the scripts used as an index in
C++ is range-checked; every setting read from a file is held to a range; every division by a length or a time is
guarded; every search of the whole level runs at a limited rate; every value shared between threads is locked or
atomic; every repeating log line has a limit. BunkerVR's first such audit read about 13,100 added script lines and
19,400 lines of C++ and found eight problems, most of them minor, among them a turn check that could never fire.

## Read the logs before guessing

An assistant forms hypotheses quickly and states them confidently. On BunkerVR, two early diagnoses were guesses made before reading the logs, and both were wrong: one misread a screenshot, and the other undid a fix that had been correct. The habits that followed:

- **Logs first.** After a headset session, read the mod's log, the game's log and the test results before forming any theory. For anything stuck, looping or repeating, search for script exceptions first: an exception thrown every frame shows up as thousands of identical lines.
- **Marks.** When the developer reports "mark 3 was wrong", search both logs for that mark number before anything else, then look at the mark's saved images and play its motion recording back (chapter [10](10-testing-without-a-headset.md#the-players-motion-recorded-and-played-back)).
- **Save the logs before running anything.** Test runs push the headset session's logs out.
- **Reread the developer's exact words** when they say a fix misses the point. Once, the problem with a bottle was the hand's alignment, not where the item sat, and the fix had been aimed at the wrong thing.
- **Change the method, not the numbers.** When a mechanic has failed twice in the headset, another round of tuning is unlikely to help. The fuel tap's lever failed six headset checks while its hand pose and numbers were tuned; it passed once it was rebuilt on the method the doors already used (chapter [07](07-mechanics-by-hand.md#anything-turned-by-hand-is-held-like-a-door)).

## The developer's rules shaped the work

Some of the most important decisions on BunkerVR were standing rules from the developer, written into the lesson notes so that every session followed them:

- Nothing moves the player's view; a forced move happens in a blink (chapter [08](08-comfort.md#the-blink)).
- Defaults, not options: one intended way to play each mechanic, and a new VR option only after asking. Comfort settings stay choices (chapter [08](08-comfort.md#core-mechanics-are-fixed-ask-before-adding-an-option)).
- Never change the player's settings while they play (chapter [08](08-comfort.md#never-change-the-players-settings-while-they-play)).
- Realistic grips: a finger pose for every held item, no clipping, checked in close-up images from every side (chapter [06](06-body-and-hands.md#a-pose-tool-and-close-ups-from-every-side)).
- Follow the game's own animation for each job, and give items with the same job the same result (chapter [07](07-mechanics-by-hand.md#follow-the-games-own-animation)).
- Take positions on a trigger pull, never by waiting for the player to hold still (chapter [04](04-input-and-movement.md#take-positions-on-a-trigger-pull)).
- Research how native VR games handle a mechanic before designing it, cite the sources, and offer good ideas as suggestions rather than building them unasked (chapter [07](07-mechanics-by-hand.md#research-native-vr-games-first)).
- Ask for any tool or program that would help, instead of working around its absence; downloads need the developer's permission.

An assistant follows rules like these well once they are written down with their reasons. It does not invent them: they come from someone who has played in a headset and knows what felt wrong.

## Traps an assistant hits on Windows

A Windows PC with Git Bash, Windows PowerShell 5.1 and a game folder full of CRLF scripts has more traps than a Linux machine. These cost BunkerVR real time.

### Line endings and tools that rewrite them

- **Stream editors.** Git Bash's `sed -i` silently converted a 5,855-line CRLF game script to LF. Never use in-place stream editing on CRLF files.
- **Editing tools have quirks too.** The file-editing tool used on BunkerVR emptied lines that held only whitespace (the game's scripts have many lines of only tabs), dropped a trailing space at the end of an edited string, and turned a file with mixed line endings into all CRLF. For files with mixed endings, use a byte-exact replace (read and write the file as Latin-1, so that every byte maps to one character and back unchanged).
- **Git's own conversion.** A system git with `core.autocrlf=true` rewrites line endings on checkout. Put `* -text` in `.gitattributes`: it turns conversion off for every file, whatever `core.autocrlf` says, so files are stored byte for byte. Setting `core.autocrlf=false` in the repository as well does no harm, but is not required.
- **Checking endings with the wrong tool.** In Git Bash, grepping for a trailing carriage return counted every line of LF files as CRLF. That faulty count led to "correcting" notes that were right. Count bytes instead.

### A scripted change that went wrong, and the guard

The pattern behind every incident above is the same: a command meant to change a few lines changed something else too, and the change was invisible at a quick look. Another instance came from a benchmark helper that checked out older commits to time them and swapped root-level files along with the code. It replaced the developer's own settings file with an old commit's copy. The developer's file came back from the dated copies the test harness keeps, checked line by line against the commit.

The guard is to check every scripted change against the last commit before anything else runs:

```powershell
# After any scripted change to a file (path relative to the repository, with forward slashes).
function Test-ScriptedEdit([string]$Path) {
    # 1. Added and removed line counts: do they match what the edit was meant to do?
    cmd /c "git diff --numstat -- `"$Path`""
    # 2. Every removed line, to read one by one: each must be one you meant to change.
    cmd /c "git diff -U0 -- `"$Path`"" | Where-Object { $_ -match '^-(?!--)' }
    # 3. Line endings against the last commit, by byte counts (Get-LineEnds: chapter 10).
    $old = Join-Path $env:TEMP 'before_edit.bin'
    cmd /c "git show `"HEAD:$Path`" > `"$old`""   # cmd writes git's bytes untouched
    $a = Get-LineEnds $old; $b = Get-LineEnds $Path
    if (($a.CRLF -gt 0) -ne ($b.CRLF -gt 0) -or ($a.LF -gt 0) -ne ($b.LF -gt 0)) { "ENDINGS CHANGED: $Path" }
}
```

`Get-LineEnds` is the byte counter from chapter [10](10-testing-without-a-headset.md#line-endings-and-other-cheap-guards). For tools that restore or check out files from git, list explicitly the paths they may touch, leave the developer's own files (settings, grips, results) out, and check every restored file by hash.

### Quoting: Bash versus PowerShell

- **A shell tool can parse the whole command before running any of it.** In the Git Bash tool BunkerVR's assistant used, one stray apostrophe in a heredoc (an odd number of them, in a commit message or a note) made the whole command fail to parse, and none of it ran. Write such text to a file with a file-writing tool and use it from there.
- **Windows PowerShell 5.1 and native programs.** A message containing double quotes, passed from a here-string to `git commit -m`, was split into extra arguments, which git read as paths. Write the message to a file and use `git commit -F`.
- **Git in PowerShell scripts.** With `$ErrorActionPreference = 'Stop'`, git's progress messages on stderr can be turned into errors that stop the script. Run git through `cmd /c` in such scripts, and never pipe binary `git show` output through PowerShell, which decodes it as text.

```powershell
# A commit message with any quotes or apostrophes: UTF-8 without a BOM, from a file.
$msg = "Ladder: climb off in a blink`n`nThe view no longer slides; checked by the ladder replay.`n"
$file = Join-Path $env:TEMP 'commit_message.txt'
[IO.File]::WriteAllText($file, $msg, (New-Object Text.UTF8Encoding($false)))
git commit -F $file
```

### Encodings

- **Windows PowerShell 5.1 reads a `.ps1` file without a byte-order mark in the system's ANSI code page.** Any non-ASCII character in such a script (a curly quote, a degree sign) is misread. Keep scripts plain ASCII.
- **`Set-Content -Encoding UTF8` in 5.1 writes a byte-order mark.** Files that must not have one (commit messages, some game files) need .NET's `UTF8Encoding($false)`.
- **Keep C++ sources plain ASCII** too; that avoids the same class of problem in compilers and tools.

### PowerShell itself

- **`**` is not recursive in Windows PowerShell 5.1's `Select-String -Path`.** A review's search for a function's callers matched only one folder level and missed the item-use scripts deeper down, which were exactly the ones an earlier change had quietly broken. Use a truly recursive search (ripgrep, or `Get-ChildItem -Recurse`) before saying "nothing else uses X".
- **Names ignore case.** A `$From` parameter and a later `$from` loop variable are the same variable.
- **A function named like a built-in alias** (`Where`, `R`) is never called: the alias takes precedence, silently.
- **Everything a function writes to the output becomes part of its return value.** A status line printed inside a function that returns a boolean made the result always true. Print notes with `Write-Host`.
- **`@(@('a','b'))` flattens** to one list of two items. Use objects for pairs.

### Process trees and the PC

Programs an assistant starts run inside the assistant's process tree. On BunkerVR, a test tool started Steam itself, so Steam and every game it launched ran inside the assistant application's process group. When the application updated itself, Windows closed the group, and with it Steam and the game the developer was playing. Start long-lived programs through the Windows shell (for example, Explorer with a `steam://` link), outside the tool's tree.

The assistant shares the PC with a person. Starting the game takes over the screen, and a test run needs the PC left alone. Ask before every run that starts the game, never run while the developer may be testing, and if the developer stops a run partway, restore their files at once and start no more runs that session.

## Privacy

- **Keep the developer's personal email address out of public commits.** Set the repository's and the global git identity to GitHub's no-reply address, and turn on GitHub's options to keep the email address private and to block command-line pushes that expose it. With email privacy off, commits made in GitHub's web editor carry one of the account's own addresses.
- **Know that a force push does not erase anything.** The repository first prepared for BunkerVR's public release (private at the time) had an early commit with a personal email address. Squashing the history and force-pushing did not remove it: GitHub keeps commits that were overwritten by a force push reachable by their hash, and the repository's activity view listed the old commit. Making that repository public would have published the address. The fix was to rename the old repository and keep it private, and to create a fresh public repository from the clean tree, with a first, ordinary push. Before any repository goes public, check its activity view for force pushes and look at the commits they replaced.
- **Keep two repositories.** BunkerVR's development repository holds things that must never be public: the game's original scripts (redistributing them is not allowed), testers' account numbers, signing keys (kept out of git entirely) and the private notes. The public repository is exported from it by a tool that scans every file for private patterns (change numbers, names, private note names, local paths) and refuses to export if it finds any. Each public version is one commit.
- **The assistant never posts or publishes on the developer's behalf.** Replies to public issues were drafted in a file and posted by the developer. Releases went out at the developer's word. Downloading a player's log files is a download, and needs permission first.
- **Respect what the developer keeps private.** When the developer chose not to have their spoken test notes transcribed, the transcription tool stopped running unless asked, and test sessions were read from the logs instead.

## Permissions: what an assistant never does unasked

### Permission modes

Claude Code decides whether to ask before an action from its permission mode and its permission rules. The modes at the time of writing:

| Mode | What it does |
|---|---|
| `default` (shown as Manual) | Asks before most file edits, shell commands and network requests |
| `acceptEdits` | Accepts file edits and common file-system commands (such as `mkdir`, `mv` and `cp`) inside the working folders without asking |
| `plan` | Reads and explores, then proposes a plan; file edits wait until you approve |
| `auto` | Runs without routine prompts; a separate classifier model reviews actions before they run and blocks those it judges risky |
| `dontAsk` | Refuses anything that would otherwise ask; only what the rules allow runs |
| `bypassPermissions` | Skips nearly all prompts and checks; meant only for isolated containers or virtual machines |

On BunkerVR, the auto-mode classifier refused force pushes, repository renames and new repositories without the developer's explicit approval, and the assistant asked each time. That is the behavior you want.

### Rules that hold whatever the mode

Add deny rules for anything that publishes, and ask rules for anything that throws work away. Deny rules block in every mode, even `bypassPermissions`. Ask rules still prompt in auto mode, and in `dontAsk` mode they refuse instead. On Windows, write each rule for both the Bash and the PowerShell tool:

```json
{
  "permissions": {
    "deny": [
      "Bash(git push *)", "PowerShell(git push *)",
      "Bash(gh release *)", "PowerShell(gh release *)",
      "Bash(gh repo *)", "PowerShell(gh repo *)",
      "Bash(gh issue comment *)", "PowerShell(gh issue comment *)"
    ],
    "ask": [
      "Bash(git reset *)", "PowerShell(git reset *)",
      "Bash(git clean *)", "PowerShell(git clean *)"
    ]
  }
}
```

These rules match the command text, not the program. Claude Code's documentation gives the example that `git -C . push` is not stopped by `Bash(git push *)`, and says that neither Bash nor PowerShell rules are a security boundary. Treat them as a second line of defense, behind the habit of asking.

### What stays with the human

- Pushing, and always force-pushing.
- Publishing: releases, making a repository public, README changes on the public page, store listings.
- Posting: issue replies, comments, forum and Discord messages.
- Downloads and new tools.
- Starting the game on the PC, and anything else that takes over the screen.
- Deleting or resetting work, and merging untested work into the main branch.
- Changing the PC's VR runtime or system settings.

## The limits

- **It cannot feel.** Comfort, weight, whether a grip feels natural, whether a turn is too fast: only a person in a headset knows. Every mechanic still needs a human in the headset.
- **It cannot see the headset.** It sees images from the pretend headset and the developer's descriptions. A dynamic-resolution feature passed every pretend-headset check, then made the Rift's picture swing between sizes and lose its depth. A leg-fitting step that waited for the body to settle worked in every pretend run and never on the Rift, whose tracked head is never perfectly still.
- **It can be confidently wrong.** It reads logs well when told to, and guesses fluently when not. Make "logs first" a rule.
- **It produces faster than a person can test.** Without a limit on work in progress, unanswered checks pile up.
- **It forgets between sessions.** Only what is in the notes carries over; a lesson that is not written down has to be learned again.
- **It is not always available.** Plan for the project to survive without the assistant: back up what exists only on one PC (signing keys, uncommitted work, folders outside git), and write down how to do the usual jobs by hand (building, a tester's build, a release, answering a report). BunkerVR keeps such a page.

## Pitfalls

- **No hand-over page.** Each session rediscovers the project. Write one, and read it first.
- **Notes that grow without limit.** Archive old hand-overs word for word, and keep the index current.
- **Rules without reasons.** A fresh session follows them blindly or not at all. Write down why.
- **Changes faster than headset checks.** Keep one thing in progress; done means checked in the headset.
- **Guessing before reading the logs.** Both of BunkerVR's early wrong diagnoses were guesses made before the logs were read.
- **Stream editors on CRLF files.** Edit with a tool that preserves line endings, then check the bytes and every removed line.
- **Trusting a search that is not recursive.** Use ripgrep or `-Recurse` before saying nothing else uses X.
- **Commit messages through shell quoting.** Write them to a file and commit with `-F`.
- **Non-ASCII characters in Windows PowerShell 5.1 scripts.** Keep the scripts ASCII.
- **Long-lived programs in the tool's process tree.** Start them through the Windows shell.
- **Force-pushing to hide a leak.** The old commit stays reachable by its hash. Start a fresh repository and keep the old one private.
- **An assistant that posts or publishes.** The assistant drafts; the human posts.
- **Permission rules as a security boundary.** They match command text. Keep the habit of asking.

## Checklist

- [ ] The split of roles is written down: who tests, who decides, who publishes.
- [ ] A hand-over page exists, every session reads it first, and each session ends with a new hand-over.
- [ ] Every change has a status entry: the report, the cause, the fix, what was checked and what was not.
- [ ] A notes index, an architecture page and a generated code map exist and are current.
- [ ] Lesson notes record each lesson with why it matters and how to apply it, and wrong notes are corrected.
- [ ] Each change starts from a clean `git status` and ends as one commit; untested work stays on a branch.
- [ ] One mechanic is in progress at a time; done includes the developer's headset check.
- [ ] Every change gets a second check of everything it touches, and an independent read where it touches the view, the hands or the frame loop.
- [ ] Logs are read, and saved, before any theory or test run.
- [ ] Scripted edits are checked: line counts, every removed line, line endings by bytes.
- [ ] Git stores files byte for byte; commit messages are written to a file.
- [ ] Commits use a no-reply email address; the public repository is exported from the private one and checked before every release.
- [ ] Deny rules cover pushes, releases, repositories and comments; the assistant asks before anything that publishes, downloads or takes over the PC.
- [ ] Key files and the release steps by hand are written down, so the project survives without the assistant.

## Further reading

- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [How Claude remembers your project](https://code.claude.com/docs/en/memory): CLAUDE.md files and auto memory.
- [Configure permissions](https://code.claude.com/docs/en/permissions) and [Choose a permission mode](https://code.claude.com/docs/en/permission-modes).
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Hooks reference](https://code.claude.com/docs/en/hooks): run your static checks automatically after edits.
- GitHub: [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository), [Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address), [Blocking command line pushes that expose your personal email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address).
- Git: [gitattributes](https://git-scm.com/docs/gitattributes) (the `text` attribute and line endings).
- Chapter [10](10-testing-without-a-headset.md) for the test tools an assistant can run, chapter [11](11-shipping-a-mod.md) for the public export and releases, and chapter [14](14-lessons-and-checklists.md) for every checklist in one place.
