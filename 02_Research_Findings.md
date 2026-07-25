# Research Findings and Logical Audit

## Part 1: Will the chosen stack cause sluggish or buggy-feeling UI?

Conclusion: no, not at the stack level. React's virtual-DOM reconciliation cost is sub-millisecond for a list of tens to low hundreds of items; this is well within the 16ms-per-frame budget needed for 60fps. The framework is not the bottleneck at this app's scale. Real risk lives entirely in implementation choices:

1. Re-rendering more than necessary — e.g. re-rendering the whole task list on every keystroke in the capture field. Fix: isolate the input in its own component.
2. Animating layout-triggering CSS properties (height, top, margin) instead of transform/opacity. Layout-triggering animation is the most common cause of visible stutter on any web UI, framework-independent. Fix: animate only transform and opacity so the browser can composite on the GPU without touching layout.
3. The legacy 300ms tap-delay issue on mobile browsers — solved by default in modern Chrome as long as the viewport meta tag is set correctly; worth explicitly verifying.
4. Blocking the main thread with synchronous storage writes. Fix: use IndexedDB (asynchronous by design) rather than localStorage.
5. Service worker cache misconfiguration causing a flash of stale content on load. Fix: correct cache-versioning strategy (see Learning Roadmap, step 9).
6. Font/icon flash on load (FOUT). Fix: preload font/icon assets rather than fetching them after first paint.

React reduces jank risk relative to hand-written vanilla JS in one specific way: it removes the class of bugs where the DOM silently drifts out of sync with app data because a manual update was missed somewhere.

## Part 2: Sourced evaluation of the core design decisions

### Binary insertion sort as the ranking mechanism

Binary insertion sort is the textbook-recommended approach specifically for human-judgment-based sorting. Wikipedia's entry on insertion sort states directly: "If the cost of comparisons exceeds the cost of swaps, as is the case for example with string keys stored by reference or with human interaction (such as choosing one of a pair displayed side-by-side), then using binary insertion sort may yield better performance." (Wikipedia, "Insertion sort")

Worst-case comparisons per insertion: ⌈log₂ n⌉. For a list of 30 tasks, roughly 5 comparisons per new task; for 60, roughly 6. This scaling is what keeps capture-time friction low even as the list grows.

Correctness constraint (self-derived, logically necessary): binary insertion sort's correctness depends on every comparison being made against the actual computed midpoint of the current sorted range. No documented implementation or variant substitutes an arbitrary unrelated element for the computed midpoint — doing so is not a variant of the algorithm, it produces undefined placement behavior. This is why the staleness/aging mechanism (below) must be implemented as a fully separate comparison layered on top of placement, never as a substitution inside the placement search itself.

### Aging (OS scheduling) as the model for staleness handling

Real: aging is a documented, standard operating-system scheduling technique used specifically to prevent starvation. "Aging is used to ensure that jobs with lower priority will eventually complete their execution... This technique can be used to reduce starvation of low priority tasks" (Wikipedia, "Aging (scheduling)"). The core problem it solves — "a steady stream of higher-priority processes can prevent a low-priority process from ever getting the CPU" — maps directly onto a stale task perpetually being skipped by newer insertions in a ranked list.

Known limitation of the analogy: real OS aging is typically implemented as a continuous, gradual priority increase over time, not a binary threshold. Our system's version (a hard fourteen-day cliff, chosen as Option 1A) is cruder than the technique it's modeled on. This was an explicit, informed tradeoff: gradual/probabilistic aging (Option 1B) was considered and rejected for v1 because a probability curve cannot be productively tuned before real usage data exists to reveal how it's misbehaving.

### Visibility-based deletion flagging (someday list)

The rule that a task must be genuinely seen — not merely present during a fast scroll — before it can be flagged for deletion maps directly onto the Media Rating Council's (MRC) ad viewability standard, an existing, tested industry measurement standard: "a display ad will be counted as viewable if at least 50% of its area is visible for a minimum of 1 second" (Publift, "MRC Viewability Explained for Publishers"; confirmed by Google Ads Help and Fraudlogix). Critically, industry sources note this continuous-second requirement exists specifically because "rapid scrolling past ads" should not count as viewing — "users must pause long enough for cognitive processing" (Fraudlogix, "Ad Viewability: Measurement Standards & Reporting"). This is precisely the failure mode identified in this design (a fast scroll technically exposing every task without genuine attention), and the fix — a minimum one-second continuous dwell time — is a real, precedented threshold rather than an untested guess.

### The eight-second undo window

Gmail's actual default undo-send delay is 5 seconds, adjustable up to a maximum of 30 seconds on desktop; notably, "the Gmail mobile app's default delay is only 5 seconds, and there is no option to increase the delay time" on mobile (TS Cloud Malaysia, "Guide to Undo Sent Mail in Gmail"; confirmed by Mailmeteor and MakeUseOf). Since this app targets Android specifically, the chosen 8-second window already exceeds Gmail's own fixed mobile default, while sitting comfortably within the broader 5–30 second range treated as reasonable industry practice for this class of reversible-action buffer.

Caution: one source encountered during this research (a "lifetips.alibaba.com" article) cited suspiciously precise statistics (exact percentages, p-values, "n=2.7M" internal Google telemetry) attributed to Gmail's undo-send feature. These read as fabricated statistical dressing rather than real, verifiable research and were not relied upon. Only the plain, independently-corroborated facts (5 second default, 30 second maximum, fixed 5 seconds on mobile) were used to support the design decision.

### Psychological grounding for instant capture, top-3 surfacing, and the completed-tasks view

The Zeigarnik effect (Bluma Zeigarnik, 1927 doctoral research) establishes that "unfinished tasks create a cognitive burden, weigh more heavily on the mind, and are more easily recalled than completed tasks" (Psychology Today, "Zeigarnik Effect"). This supports the value of a dedicated, visible completed-tasks view: it closes psychological loops the mind is already tracking, rather than being purely decorative.

More specifically relevant to instant capture: Masicampo and Baumeister (Journal of Experimental Social Psychology, 2011) found that "simply making a concrete plan to complete an unfinished task — without actually completing it — was sufficient to reduce intrusive thoughts about that task" (cited in Psychology Today and multiple secondary sources). This is direct support for the core premise of the app: capturing a task and giving it an actual ranked placement, not just writing it down, should measurably reduce the "don't forget this" mental pressure even before the task is done.

A relevant caution in the other direction: Syrek et al. (Journal of Occupational Health Psychology, 2017), a 12-week study of 59 employees across 357 observations, found that unfinished tasks at week's end significantly impaired weekend sleep quality through rumination, and that "the effect intensified with accumulation — unfinished tasks persisting across three months created greater sleep disruption than acute incompletions" (cited in Cannel Evate, "The Zeigarnik Effect: Unfinished Tasks & Mental Energy"). This supports the design decision to have a genuine end-of-life pathway for neglected tasks (someday → deletion) rather than allowing indefinite silent accumulation, since the research suggests old unresolved items carry a real psychological cost even sitting quietly out of the active view.

## Part 3: Logical gaps found and closed during the audit

1. **Bonus-comparison cost was not originally acknowledged.** The promise "insertion always costs ⌈log₂ n⌉ comparisons" is not strictly true once the staleness mechanism exists — some insertions cost that plus one or two bonus comparisons. This is a minor addition but was worth stating precisely rather than leaving the original guarantee implicitly overstated.
2. **Cold-start degenerate comparisons** — the first and second tasks ever added have no meaningful binary search to perform. Resolved as a self-resolving, temporary condition (Option 4A) requiring no special handling, since it only affects the first few captures.
3. **Unbounded cascade risk** — an early version of the staleness mechanism could theoretically trigger recursive re-insertions with no cap. Resolved by hard-capping the cascade at two staleness events per capture (Option 2B).
4. **Undo/clock-reset ambiguity in someday** — an earlier description of the design contradicted itself (stating both that opening the list resets clocks, and that only direct interaction does). Resolved: opening the list resets nothing; only direct interaction with a specific task, or now explicitly not undo (Option 3B), resets its clock.
5. **True worst-case lifespan was mis-stated** — an earlier summary described a task's total possible lifespan as a fixed 60 days; corrected to note that the someday-stage clock is effectively paused until the list is actually opened, so true worst-case time to deletion is unbounded, gated entirely by user attention rather than elapsed time alone.
