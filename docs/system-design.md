# LeetLens system design

> **Status: design, not built.** This is how the rebuild in [product-design.md](product-design.md) works underneath ([issue #48](https://github.com/g7xu/leetlens/issues/48)). For the current version, see [ARCHITECTURE.md](../ARCHITECTURE.md).

The extension records each attempt into a folder on your computer. Claude Code reads that folder to debrief. The folder is the only place records live for good, and the only thing the two share. The [product design](product-design.md#the-parts) has the diagrams.

1. [Components](#components)
2. [The folder](#the-folder)
3. [Saving an attempt](#saving-an-attempt)
4. [The helper](#the-helper)
5. [How the AI reads records](#how-the-ai-reads-records)
6. [When something fails](#when-something-fails)
7. [Changing the format later](#changing-the-format-later)
8. [What stays from the current code](#what-stays-from-the-current-code)
9. [Build order](#build-order)
10. [Still to test or decide](#still-to-test-or-decide)

## Components

| Component | Runs in | Owns | Main functions |
|---|---|---|---|
| Recorder | LeetCode page | The clock, and building one attempt | `startAttempt` `captureRun` `autosaveCode` `endAttempt` |
| Storage | Extension background | Getting every attempt into the folder | `saveInBrowser` `sendToHelper` `retryFailed` `loadRecords` |
| Practice rules | Extension, plain functions | Redo dates and today's list | `nextRedo` `hasGraduated` `pickToday` |
| Pages | Extension tab | Setup, Today, Problems, the replay, Settings | `showSetup` `showToday` `showProblems` `showReplay` `showSettings` |
| Helper | Your computer, started by Chrome | File access inside your folder | `hello` `setFolder` `list` `read` `write` `trash` |
| Debrief skill | Claude Code | Explaining an attempt | `history` `show` `code` `save-debrief` |

**Rules live in the extension, not the helper.** The extension updates itself through the Chrome Web Store. The helper changes only when the user runs a command, so it should rarely need to.

## The folder

```
LeetLens/
  AGENTS.md                               how to read this folder, for any AI
  CLAUDE.md                               points Claude Code to AGENTS.md
  .claude/skills/debrief/
    SKILL.md                              how to debrief
    records.py                            the query script
  problems/
    0670-maximum-swap/
      problem.json                        title, difficulty, topics
      statement.md                        the problem text
      2026-12-17T211005.json              one attempt
      2026-12-17T211005.debrief.json      its debrief
```

- **One attempt is one file**, named by its local start time. It can be read, copied or deleted by itself.
- **One writer per file.** The extension writes problems, statements and attempts. The debrief skill writes debriefs. The helper writes the instruction files when it is installed or updated.
- **No database and no index.** Reading 1,500 made-up attempts took about 0.1 seconds, and an index could go out of date.
- **Every snapshot holds the full code**, not a diff, so any step can be read or run without rebuilding it. Changes are worked out when shown.

### An attempt

```json
{
  "version": 1,
  "problem": 670,
  "started": "2026-12-17T21:10:05-08:00",
  "seconds": 1800,
  "ended": "time_up",
  "mark": "messed_up",
  "note": "I know which digit to move, but not which copy of it.",
  "language": "python3",
  "snapshots": [
    { "at": 360, "kind": "edit", "code": "class Solution: ..." },
    {
      "at": 1125,
      "kind": "submit",
      "result": "failed",
      "status": "Wrong Answer",
      "code": "class Solution: ...",
      "input": "1993",
      "output": "9193",
      "expected": "9913"
    }
  ]
}
```

| Field | Values |
|---|---|
| `at`, `seconds` | Seconds since the clock started |
| `ended` | `accepted`, `time_up`, `gave_up`, `left`, or `null` while in progress |
| `mark` | `messed_up`, `shaky`, `solid`, or `null` until you choose |
| `kind` | `run`, `submit`, or `edit` for a 2-minute save and the final code |
| `result` | `failed`, `passed` for a run, `accepted` for a submit. Absent on an edit |
| `status` | LeetCode's own wording, such as `Time Limit Exceeded` |

The next redo date is not stored. It is worked out from the marks, so the two can't disagree.

### A problem

```json
{
  "version": 1,
  "id": 670,
  "slug": "maximum-swap",
  "title": "Maximum Swap",
  "difficulty": "Medium",
  "topics": ["math", "greedy"],
  "redo_on": null
}
```

`redo_on` holds a date only when you picked one yourself. The next attempt clears it.

`problem.json` and `statement.md` are written once, when you first open the problem. The statement is LeetCode's text, so it is a separate file: leave it out if you ever make the folder public.

### A debrief

```json
{
  "version": 1,
  "mistake": "missed_edge_case",
  "headline": "You found the right digit, then took the wrong copy of it.",
  "moments": [
    { "at": 1125, "text": "1993 has two 9s, and you never decided which one to swap." }
  ],
  "remember": "When the best choice appears twice, decide which copy wins."
}
```

`mistake` is one main cause, always from this list. A fixed list is what makes "what do I keep getting wrong?" answerable across problems.

| Label | Meaning |
|---|---|
| `wrong_approach` | The idea could not have worked |
| `unknown_technique` | It needed a technique you did not know or recognize |
| `missed_edge_case` | The idea was right, but a case was not handled |
| `code_bug` | The idea was right, but the code did not do it |
| `too_slow` | Correct, but over the time limit |
| `misread_problem` | You solved a different problem |
| `none` | A clean solve |

## Saving an attempt

1. The recorder adds a snapshot to the attempt.
2. Storage saves the whole attempt in the browser and marks it unsent.
3. Storage sends the whole attempt to the helper, which replaces the file.
4. When the helper confirms, storage marks it sent. The browser copy is deleted once the attempt is over and sent.

Each attempt has its own entry in the browser, so two tabs never overwrite each other's data. Sending the whole attempt every time means a retry needs only the newest version, not a queue of changes.

A snapshot is taken on every run and submit, every 2 minutes if the code changed, and at the end if the code changed. On a redo, the old code in the editor becomes the first snapshot before the editor is reset to the starter code.

An attempt reaches the folder with its first snapshot, or when it ends if there were none. If it turns out not to count, its file goes to the Trash.

## The helper

A single Python script using only the standard library, for macOS first. Chrome starts it through [native messaging](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging) and it exits when the extension disconnects.

| Function | Does |
|---|---|
| `hello` | Reports its version, the folder, and whether it can write there |
| `setFolder` | Creates the folder, or moves existing records to a new one |
| `list` | Returns every problem and attempt without code, in pages |
| `read` | Returns one file |
| `write` | Replaces one file |
| `trash` | Moves files to the Trash |

- **Nothing before consent.** Until the user agrees and `setFolder` has run, the helper has no folder and refuses every other file request.
- **It stays inside the folder.** It accepts only paths that match the names in [The folder](#the-folder), and rejects anything that leads outside, including through links.
- **Only LeetLens can call it.** Chrome allows only the extension ID named at install, so the ID has to be fixed in the manifest.
- **Safe replacement.** `write` writes a temporary file, then renames it over the old one.
- **Paging.** Chrome limits a reply to 1 MB.

## How the AI reads records

Attempt files are mostly repeated code, so the AI reads them through `records.py`, which comes with the debrief skill:

| Command | Returns | Used for |
|---|---|---|
| `history` | One line per attempt. Filters: `--mark`, `--topic`, `--mistake` | "What do I keep failing?" |
| `show 670` | The statement, your note, earlier debriefs, and a timeline with only the code changes | The debrief |
| `code 670 18:45` | The full code at that minute | Running it to check a claim |
| `save-debrief 670` | Nothing. Checks the debrief and saves it | The result |

Commands about one problem use its latest attempt unless told otherwise.

- `save-debrief` rejects a `mistake` that is not on the list, and a moment outside the attempt. Debriefs are the only thing the script can write.
- `show` refuses an attempt that is still running, because LeetLens gives no hints while you solve.
- The commands are plain Python functions with a thin command line on top.

On a sample attempt, `show` was half the size of the file. For 1,500 attempts, `history` was 117 KB and the files were 5.4 MB.

**Why not MCP?** Claude Code can already run a script in the folder, with nothing to register. An MCP server would help chat apps that can't run commands. If that is wanted later, its tools can call the same functions.

## When something fails

Two rules: the browser copy is deleted only after the folder confirms, and the bar always says when something is not being saved.

| What fails | What happens |
|---|---|
| Chrome or the computer crashes | At most about 2 minutes of code is lost. Reopening the problem within 30 minutes of the start continues the attempt. After that it ends as `left` and Today asks for a mark |
| The helper is missing, or the folder is gone or full | Attempts wait in the browser. The bar and Today say so and link to the fix. They are sent when it works again |
| A crash during a write | The old file is intact |
| A file is damaged | It is skipped and named on the page. Everything else loads. It is never overwritten or deleted |
| LeetCode changes its site | The clock, mark and note still work. The bar says that results are not being captured |
| The extension updates during an attempt | The page asks for a refresh, and the attempt continues from the browser copy |
| The same problem is open in two tabs | The first tab records. The second says so |
| A debrief stops halfway | The attempt is untouched. Run it again |

LeetLens keeps no backup. The folder is plain files, so any backup tool works on it.

## Changing the format later

Records will outlive the code that wrote them, so every file has a `version`.

- **Adding a field** keeps the version. Readers ignore fields they don't know, and keep them when they rewrite a file.
- **Changing or removing a field** raises the version. New code still reads every older version.
- Old files are not rewritten just to upgrade them.
- If a file is newer than the reader, the reader says to update instead of guessing.

## What stays from the current code

| | Parts |
|---|---|
| Keep | Run and submit interception, problem lookup, editor detection, saving progress across a reload, and their tests |
| Extend | The result handler, which drops the failing input and output today. The problem lookup, to add the statement and starter code |
| Remove | GitHub sign-in and upload, the save form, phases and pause, custom tags, the thinking area, the dashboard, the hosted MCP server |
| Leave alone | Published version tags. Existing data repos depend on them |

Removal comes last, after the new version has been used for real.

## Build order

The riskiest unknown comes first.

| Step | Build | Done when |
|---|---|---|
| 1. Capture | A throwaway build that logs what a signed-in LeetCode page returns | We have real responses saved as test data, and know whether the editor can be reset |
| 2. Folder and helper | File formats, the helper, its installer | An attempt saves, loads, and survives every helper failure listed here |
| 3. Debrief | `records.py` and the skill, tried on attempts from step 1 | A debrief on a real attempt is useful. If not, fix this before going on |
| 4. Recorder | The clock, the bar, autosave, the end box | A normal solve produces a complete file with nothing to click but the mark |
| 5. Pages | Setup, Today, Problems, the replay, Settings | They match the prototype on real records |
| 6. Switch over | Two weeks of real use, then remove the old code | The old code is gone and the tests pass |

## Still to test or decide

**To test**

- Whether a signed-in run or submit returns the failing input, output and expected output. Step 1.
- Whether resetting the editor sticks when signed in, where LeetCode may restore saved code. Step 1.
- Whether macOS asks for permission when the folder is inside Documents or Desktop, or when files go to the Trash. Step 2.
- How large real attempts are. The numbers here come from short sample code. Step 4.

**To decide**

- The [open product questions](product-design.md#open-product-questions): which problem list, hiding old code, and importing current records.
