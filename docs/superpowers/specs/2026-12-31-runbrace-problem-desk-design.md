# Runbrace problem desk: design

**Status:** approved direction (decision [0022](../../decisions/0022-problem-desk.md), 2026-12-31). Not implemented.
**Plan:** [milestone 4](../plans/2026-12-31-runbrace-rs-milestone-4-problem-desk.md).

## In short

- **What can be proven is fixed by a recipe**, with an undo, and reported once a day. The recipe runs outside Runbrace.
- **An outside adviser gets the uncertain and the unknown cases.** It says what to check next or what the cause may be. It has no login to anything.
- **The operator gets one page with buttons**: permanent deletions, matters of taste, new kinds of fixes.
- **If the adviser is silent, its cases go to that page after 24 hours.**

## What changes in Runbrace

| Before | Now |
| --- | --- |
| Observes, records, forwards | The core still does exactly that |
| Human decisions and case status live in n8n | They live on the desk, for the entries it reads |
| No grouping across subjects | The desk groups entries by configured causes; the core does not |
| Accepts only delivery acknowledgments from other systems | The desk also accepts advice and results, from configured senders in a fixed form |
| Does not read another tracker | The desk reads ledgers, read-only |
| Fixes nothing | Unchanged: Runbrace hands over an order; Dagu or n8n checks its proof and carries it out |

## Goals

1. Repeated fixes that can be undone run by themselves.
2. Uncertain and unknown cases go to the adviser first, not to the operator.
3. Everything that needs the operator is on one page, answered with a button.
4. The phone rings for urgent things and gets at most one summary a day for the rest.
5. If any part stops, including the adviser, its cases reach the operator's page by themselves.

## What must never happen

- Something is deleted for good without the operator's own tap.
- A file is changed because its name fits. A recipe names the proof it demands.
- The adviser holds a login, or a text it writes is run as a command.
- Reviews stop and nobody notices.
- Two jobs change the same thing at once.
- A ledger that cannot be read looks like "nothing open".

## How it works

```text
ledger entry
   |
 sorter (the operator's list of known causes)
   |-- waits by itself ----------> nothing to do; has an end date and a limit
   |-- known, proof complete ----> order to the executor; undo kept; line in the summary
   |-- known, proof incomplete --> adviser: "check this next" --> executor checks --> order or question
   |-- unknown ------------------> adviser: likely cause and proposal -----------> question
   |-- deletion or taste --------> question
```

### Sorter

Each entry gets one result: `waits`, `recipe`, `adviser` or `owner`. The heaviest matching rule wins; two equally heavy ones send the entry to the owner. A cause that waits must have an end date and a limit. Past either, its entries go to the owner. What no rule fits is never quiet: it goes to the adviser if the operator allowed its kind, otherwise to the owner. Backups, disks, services and security are examples of kinds that an operator keeps from the adviser.

### Page

Reachable in the operator's private network only.

```text
NEEDS YOU (2)
  Delete 5 surplus copies?   2.0 GB       [Delete] [Keep]
  Two versions exist: which one stays?    [First] [Second]
THE ADVISER IS LOOKING (4)               since 3 hours
THE ADVISER SAYS: NOTHING TO DO (2)      [Look again]
WAITS BY ITSELF (40)                     nightly check 32, quiet week 8
DONE, LAST 30 DAYS (12)
  File imported                          [Take back]
                                         [Pause all automatic fixes]
```

- It can only write down which button was tapped. Where no recipe exists yet, it says "Noted, not done yet".
- A deletion shows its exact list and size, asks a second time, and wants a PIN.
- Text from a ledger comes from strangers in part. It is shown as text, never as markup.

### Adviser

- **What it gets:** only the fields the operator listed. A text that looks like a path, an address or a link is refused, not repaired.
- **What it may answer**, from a fixed form: *check this next* (from a list in the case), *nothing to do* (the entry rests 14 days, at most 5 a day, stays visible), *known kind, still uncertain*, *new kind of problem* with a proposal.
- **Its words are only shown, never obeyed.** It never replaces a proof.
- **More freedom later:** when its recommendations for one cause have matched the operator's answers 20 times in a row, the page asks once whether it may decide that cause. Deletions are never included.

### Orders and results

- One order at a time, sent through the existing delivery with a stable run identity, so it can not start twice.
- The desk enforces what is general: recipe switched on, at most 10 files and 25 closed entries a day, a connected change is never split, a wrong result pauses the recipe, "Take back" for 30 days, "Pause all".
- The executor enforces what needs the applications: the proof, an undo written before the first change, nobody else working on the same thing, left-out folders.
- An order without a result becomes a question. It is never sent again by itself.
- A new recipe first only reports what it would have done, for a week. Switching it on is a decision of its own.

### Phone

The desk says once a day what is new, or nothing. The caller owns the hour, the time zone and the message channel. Everything urgent keeps its present way. Other messages may fall silent only while the desk reports itself ready.

## Order of building

| Milestone | Content |
| --- | --- |
| 3 | First live, read-only run of Runbrace (planned before; comes before 4a goes live) |
| 4a | Reading, sorting, page, buttons, daily summary |
| 4b | Adviser |
| 4c | Orders, results, first recipe: close finished entries |
| 4d, 4e | Further recipes |
| 4f | Deletion questions with PIN |
| 4g | Old helpers of the operator that a recipe replaces |

## Left to the builder

File layout, wording of the page, and which existing code is reused.
