# Algorithm and System Specification

This is the complete, final logical design, consolidated from the full design conversation, including every decision point and the specific option chosen for each.

## Task states

Every task exists in exactly one of three states:
- **Active** — participates in ranking, shown in the top-3 home view.
- **Someday** — dormant/archived, excluded from active ranking, visited only intentionally.
- **Done** — completed, shown in a separate reverse-chronological view.

## Capture

A task is captured instantly with no fields beyond its text. No categorization, no due date, no priority field at creation time.

## Placement: binary insertion ranking

New tasks are placed into the active list via binary insertion sort, comparing the new task against the actual, current midpoint of the sorted active range at each step, narrowing by half until the correct slot is found. This costs at most ⌈log₂ n⌉ comparisons, where n is the current active list size. Comparisons are always pairwise ("this or that"), never a rating-in-isolation.

**Correctness rule (non-negotiable):** placement comparisons must always be made against the real, currently-computed midpoint. No comparison in the placement search may ever be substituted with an unrelated task (e.g. a stale task) — doing so does not produce a valid binary search and can misplace the new task. Any staleness-driven comparison must be implemented as a separate, additional step layered on top of a completed placement, never as a substitution within it.

## Staleness / aging mechanism (Decision 1: Option A — hard threshold, stalest-first)

Definition of "touched": a task's staleness clock resets whenever it is involved in any comparison, win or lose — not only when it moves position.

Threshold: a task becomes eligible for resurfacing after **14 days** without being touched. This is a hard cliff (not a gradual/probabilistic curve — that option was considered and deferred until real usage data justifies the added complexity).

Selection rule: when more than one task is eligible, the single stalest (longest-untouched) eligible task is always chosen first for the bonus comparison slot.

## Cascade mechanism (Decision 2: Option B — capped at two levels)

Runs once per capture event, immediately after the new task's placement completes:

**Level 1:** If any active task is stale-eligible, the stalest one receives one bonus comparison against the newly placed task.
- If the new task wins: the stale task's clock resets. Nothing further happens.
- If the stale task wins: the stale task undergoes its own standalone re-insertion (a fresh binary search placing it into its more accurate position).

**Level 2 (only reachable if Level 1's stale task won):** the system checks once more for a second, different stale-eligible task. If one exists, it receives one bonus comparison against the task that was just re-inserted at the end of Level 1 (not against the original new task).
- Same two possible outcomes as Level 1.
- **Hard cap: no Level 3.** Regardless of the Level 2 outcome, no further staleness checking occurs within this capture event.

Worst-case cost per capture: placement (⌈log₂ n⌉) + up to 2 bonus comparisons + up to 2 standalone re-insertions (each up to ⌈log₂ n⌉). Common-case cost (no stale tasks, or stale tasks correctly lose their bonus comparison): ⌈log₂ n⌉, or ⌈log₂ n⌉ + 1.

This cost is about interaction friction (number of taps), not rendering performance — even the worst case is computationally trivial and has no bearing on UI smoothness.

## Archival to someday

An active task that reaches **30 days** without ever being caught by the staleness/cascade mechanism above (whether because no new tasks were captured during that window, or because the rate of stale-task accumulation outpaced the two-per-capture clearing cap) is moved automatically and silently from active to someday. No confirmation is requested, because this action is fully reversible.

## Someday: visibility-gated flagging

A someday task carries **no background clock**. Nothing happens to it purely from elapsed time while it is not being looked at.

The only trigger for evaluation is opening the someday list. When opened, any task that (a) has been in someday for 30+ days since arrival (or since its clock was last reset — see Undo below) AND (b) remains visible on screen for a continuous 1+ second (matching the MRC ad-viewability standard's dwell-time threshold, chosen specifically to prevent a fast scroll from counting as having "seen" a task) becomes visually marked as needing interaction.

## Deletion and undo (Decision 3: Option B — undo does not reset the clock)

Leaving the someday screen (navigating away or backgrounding the app) with one or more flagged tasks unaddressed triggers a **single batched deletion notice** covering all flagged-and-unaddressed tasks together (not one notice per task). This notice is held open for **8 seconds** with one tap to undo the entire batch (modeled on, and slightly more generous than, Gmail's fixed 5-second mobile undo-send default).

- **Tapping undo:** cancels the deletion. Per Decision 3 (Option B), this does **not** reset the affected tasks' clocks — they remain maximally stale. Combined with the stalest-first selection rule, this means an undone task will very likely be the next one flagged on the following visit, making undo mean "not yet" rather than a way to indefinitely and quietly defer ever deciding about a task.
- **Directly interacting with a specific flagged task during the visit** (tapping it, expanding it, reviving it to active): resets that task's clock, exactly like the touch mechanic used everywhere else in the system.
- **No action taken before the 8-second window closes:** the task(s) are permanently deleted.

## Cold start (Decision 4: Option A — no special handling)

The first few tasks added to a brand-new list are placed with no special-casing: the first task has no comparison at all, the second has one trivial comparison. This is accepted as-is because the staleness/cascade/archival machinery cannot activate until at least 14 days of real elapsed time have passed regardless of list size — the cold-start condition is self-resolving and cannot interact badly with any later mechanism.

## Home view and completion

The home view always shows only the current top 3 active tasks (never a full list), pulling the next-ranked task up automatically the moment one is completed. Completing a task moves it to the Done view: a plain, reverse-chronological list, grouped by day if useful, with no scores, streaks, percentages, or "behind schedule" framing of any kind.

## Design decisions summary table

| # | Question | Option chosen |
|---|---|---|
| 1 | Staleness threshold behavior | A — hard 14-day cliff, stalest-first selection |
| 2 | Cascade depth | B — capped at 2 staleness events per capture |
| 3 | Undo clock behavior | B — undo does not reset the clock |
| 4 | Cold-start handling | A — no special handling, self-resolving |
