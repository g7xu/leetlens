# LeetLens product design

> **Status: design, not built.** This describes the planned rebuild ([issue #48](https://github.com/g7xu/leetlens/issues/48)). For how the current version works, see [ARCHITECTURE.md](../ARCHITECTURE.md). For how the rebuild works underneath, see [system-design.md](system-design.md).

LeetLens is a practice loop for LeetCode. You solve a problem for at most 30 minutes, see where the time went, talk it through with your own coding agent, and redo it until you can solve it.

## Principles

- **30 minutes is the limit, and the measure.** Every attempt is drawn on the same 30-minute ruler, so attempts compare at a glance.
- **Understood means you can redo it.** Reading a solution does not count.
- **Recording needs no buttons.** You solve on LeetCode as usual.
- **Every attempt is recorded and quick to review**, including the ones where no code was ever run.
- **AI comes after the attempt.** It debriefs and explains. It gives no hints while you solve.
- **Records are your files.** They live in a folder you chose, on your computer.

Out of scope: a desktop app, accounts, a server, and uploading. If you want your records on GitHub or in a backup, you put them there with your own tools.

## The parts

| Part | What it does for you |
|---|---|
| Chrome extension | Runs the clock and records on LeetCode. Its pages, Today, Problems and the replay, open in a new tab when you click the LeetLens icon |
| Local helper | Reads and writes your folder for the extension, because Chrome does not let an extension do that freely. It has no window; Chrome starts it when needed |
| Your folder | Holds every record as plain files |
| Claude Code | Reads the records for one problem, debriefs with you, and saves the conclusion back. Needed only for debriefs |

The extension and Claude Code never talk to each other. They share your folder. The numbers show the order things happen:

```mermaid
flowchart LR
    You([You])
    Ext["Extension<br/>records and shows"]
    Folder[("Your folder<br/>keeps everything")]
    Claude["Claude Code<br/>explains mistakes"]

    You -- "1. Solve" --> Ext
    Ext -- "2. Save" --> Folder
    You -- "3. Ask what went wrong" --> Claude
    Folder -- "4. Read" --> Claude
    Claude -- "5. Answer" --> Folder
    Folder -- "6. Load" --> Ext
    Ext -- "7. See the replay" --> You
```

The helper does the file work in steps 2 and 6. The pages ship inside the extension, so they work offline and nobody else can open them.

### One problem, start to finish

```mermaid
sequenceDiagram
    actor You
    participant LC as LeetCode
    participant Ext as Extension
    participant Folder as Your folder
    participant CC as Claude Code

    You->>LC: Open a problem
    LC->>Ext: Start the clock
    loop Until accepted, 30 minutes or Give up
        You->>LC: Run or submit
        LC->>Ext: Code and result
        Ext->>Folder: Save snapshot
        LC->>Ext: Code, every 2 minutes if it changed
        Ext->>Folder: Save snapshot
    end
    Ext->>You: How did it go?
    You->>Ext: Mark and note
    Ext->>Folder: Save mark and note
    You->>CC: /debrief 670
    Folder->>CC: Read attempts
    CC->>Folder: Save debrief
    Folder->>Ext: Load records
    Ext->>You: Show replay
```

LeetLens itself uploads nothing. LeetCode receives the code you run there, as it always does, and Claude Code sends what it reads to Claude.

## First install

1. **Add the extension.** A welcome page opens.
2. **Connect the helper.** The page says what the helper is and gives one command to paste into a terminal. It shows when the helper is connected.
3. **Choose a folder and agree.** The page lists what is recorded and where it goes, and suggests `~/LeetLens`. You can enter another folder.
4. **Open a problem.** The clock starts by itself.

**Nothing is recorded until you agree in step 3.** "Not now" leaves LeetLens off, and its pages say so and link back to setup.

Settings lets you move the records to another folder, pause recording, and move all records to the Trash.

## During an attempt

A bar along the bottom of the LeetCode page shows the time left and marks each run on the ruler. The clock starts when the problem opens and does not pause.

### What is recorded

| When | What is saved |
|---|---|
| The first time you open a problem | Its title, difficulty, topics and statement |
| Each Run and Submit | Time, full code and result. For a wrong answer, also the failing input, your output and the expected output |
| Every 2 minutes, if the code changed since the last save | Time and full code |
| When the attempt ends, if the code changed since the last save | Time and full code |

The 2-minute saves exist because people often give up without running anything, and those attempts would otherwise be empty. Saving more often would fill the replay with near-identical steps. The cost is that code written and deleted between two saves can be lost.

### How it ends

An attempt ends when a submit is accepted, when 30 minutes are up, or when you press **Give up**. It is saved at that moment, before any question is asked, so closing the page loses nothing.

LeetLens then asks two things: how it went, and where you got stuck.

| Situation | What happens |
|---|---|
| You only looked: no run, and gone within 5 minutes | It does not count as an attempt |
| You reload or close the page by mistake | Coming back within 30 minutes continues the same attempt |
| You were interrupted | Choose **Don't count this attempt** at the end |
| You left without giving a mark | Today reminds you |
| You keep coding after 30 minutes | You can, but it is not recorded |
| You reopen a problem you already did today | The clock waits until you choose to try again |

## Marks and redo dates

| Mark | Next redo |
|---|---|
| Messed up | 3 days |
| Shaky | 7 days |
| Solid | 30 days |
| Solid twice in a row | None. The problem has graduated |

Solid needs an accepted submit. Dates count from the day you actually did the problem, so a late redo does not disturb the rest. You can change a mark or pick a date yourself.

On a redo, the editor starts from LeetCode's empty template. Any old code in it is saved to the record first.

## The pages

**Today** lists what to do now: at most three redos, the most overdue first, and one new problem. When more than three redos are due, there is no new problem that day. The new one comes from a problem list, starting with the topic you messed up most recently.

**Problems** lists everything you have tried, with each attempt drawn on the ruler. Search by name, number or topic, filter by mark, and sort.

**The replay** shows one attempt on a large ruler:

- Runs and submits are large marks in their own rows. The 2-minute saves are small dots in a third row.
- **Previous** and **Next** move between runs and submits, so the dots never get in the way. If nothing was run, they move between the dots.
- Each step shows the code with its changes and, when it failed, the input and both outputs.
- The debrief sits beside the code, and each of its points links to the minute it is about.

All pages have light and dark themes and use grey for everything except results and marks.

## The debrief

The replay has a command to copy into a terminal. Claude Code then:

1. Reads every attempt at the problem, your notes and earlier debriefs.
2. Finds one main cause and ties it to a minute and a change in the code.
3. Runs the code to check the claim before making it.
4. Saves the diagnosis with one label for the kind of mistake, then keeps talking. If the conclusion changes, it saves again.

If nothing was run, it starts from the saved code and your note, and asks you a question before it explains anything.

A debrief ends with one sentence to remember. The labels come from a fixed list, so you can also ask what you keep getting wrong across problems.

## How we will know it works

- The share of redos solved within 30 minutes goes up.
- The share of attempts given up without a single run goes down.

## Open product questions

| Question | Proposal |
|---|---|
| Which list do new problems come from? | LeetCode's Top Interview 150. All of its problems are free |
| Is old code hidden while a redo is due? | Yes, with a **Show it anyway** button. Seeing the answer first spoils the test |
| Are records from the current version imported? | Yes. Problems that ended unsolved become the first redos |
