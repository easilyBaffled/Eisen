# Product Requirements Document: Eisenhower Matrix Task Picker

**Status:** Draft v1
**Last updated:** 2026-06-07
**Author:** Danny
**Document type:** Engineering specification (build-from-cold)

---

## 1. Summary

A single-user web application that helps a user classify a large backlog of tasks (~400) into the four quadrants of an Eisenhower matrix. Rather than asking the user to assign each task to a quadrant individually — a process prone to inflation, avoidance, and inconsistency — the app presents tasks in small randomized batches and forces a one-task-per-quadrant assignment. Placements accumulate as votes over repeated exposures, and a task's matrix position emerges from the aggregate. The process is open-ended: the user runs sessions whenever they like, and the matrix converges over time. Tasks leave the system by being completed or deleted.

State persists to a single human-readable JSON file on the user's local disk via the File System Access API.

---

## 2. Problem statement

### 2.1 The user's actual problem

The user has ~400 tasks and two compounding failure modes when prioritizing them:

1. **Avoidance.** The user defers the uncomfortable judgment work of prioritization by reaching for process complexity. Any tool that lets a task sit in a "maybe" state, or lets the user skip a hard comparison, becomes a vector for avoidance.

2. **Impact overestimation.** The user believes nearly every task is important and would improve their life if done immediately. This is not a ranking problem (the user is reasonably good at ranking two things against each other) — it is an *absolute assessment* problem. Asked to rate a single task's importance in isolation, the user inflates it.

### 2.2 Why standard Eisenhower fails here

A conventional Eisenhower matrix asks the user to assign each task an absolute urgency and importance value. Both of this user's failure modes attack that input directly: avoidance produces deferral, and impact overestimation produces a matrix where everything lands in Q1. The output is a neatly organized list of inflated priorities — productivity theater.

### 2.3 The core insight

The mechanism must apply **deflationary pressure through forced scarcity**. If the user can only place one task per quadrant out of a batch of four, they cannot inflate everything into Q1. The scarcity is the forcing function. It converts an absolute-assessment task (which the user is bad at) into a series of relative comparisons under constraint (which the user is good at), while the constraint itself prevents the inflation that pure ranking would allow.

### 2.4 What this is NOT

This is **not a ranking tool.** An earlier design direction borrowed the recursive tournament-elimination algorithm from the Cave of Dragonflies "Favorite Pokémon Picker," which produces a fully ordered list. That algorithm was rejected because the desired output is a **classification** (which quadrant), not a **ranking** (what order). The two are structurally different problems and the tournament machinery solves the wrong one. The only concept retained from that lineage is *repeated pairwise/small-batch exposure to build a stable signal* — not the elimination-and-resurrection mechanic.

---

## 3. Goals and non-goals

### 3.1 Goals

- Force honest quadrant classification of a large task backlog via batched, scarcity-constrained choice.
- Allow classification accuracy to accrue over time through repeated random exposure rather than a single pass.
- Make deletion frictionless and always available, so the backlog shrinks as the user confronts low-value tasks.
- Persist all state to a local, human-readable, hand-editable file.
- Surface placement confidence so the user can see which tasks are settled and which are still being waffled on.

### 3.2 Non-goals

- **Ranking within quadrants.** Out of scope for v1. The output is quadrant membership, not intra-quadrant order.
- **A defined endpoint.** There is no "done" state. The system is a living document.
- **Task management.** This is not a todo app. It does not track due dates, projects, subtasks, reminders, or do-vs-done workflows beyond the binary completed/deleted exits. Source-of-truth task management lives elsewhere (e.g. the user's Todoist).
- **Multi-user / collaboration / sync.** Single user, single machine, single file.
- **Cold-start optimization.** The sparse-early-matrix problem is acknowledged (§9) but explicitly deferred by the user.
- **Mobile.** Desktop browser only for v1.

---

## 4. Users and context

Single user. The user is technically sophisticated (a senior front-end engineer) and is comfortable hand-editing a JSON state file. The app runs on a desktop browser that supports the File System Access API. The user maintains their canonical task list elsewhere and exports a markdown list into this tool for the classification exercise.

---

## 5. Key design decisions and rationale

This section records *why* the design is the way it is, so future modifications don't unknowingly reintroduce rejected approaches.

### 5.1 Classification, not ranking

See §2.4. The single most important framing decision. Any future feature request that pulls toward "order the tasks" should be evaluated against this — it may belong in a separate mode, not bolted onto the core loop.

### 5.2 Forced scarcity is the whole point

The one-task-per-quadrant constraint is not a UI nicety — it is the mechanism that does the deflationary work. Removing it (e.g. allowing two tasks in Q1 in a single batch) destroys the forcing function and returns the user to the inflation failure mode. **This constraint is load-bearing.**

### 5.3 Three non-negotiable conditions

For the forced-choice mechanic to work, the user established three conditions that must be enforced *mechanically, not by willpower* (because willpower is exactly what avoidance erodes):

1. **Batches are random.** The user does not choose which tasks appear together. Self-selected batches let the user play on easy mode by grouping tasks they've pre-decided about.
2. **Every task gets equal exposure over time.** No task is allowed to sit out. (v1 uses uniform random sampling as an approximation of equal exposure — see §9.2 for the known limitation.)
3. **No pass, no defer, no "maybe."** A batch cannot be skipped. The only escape valve from a batch is *deletion*, which is a real decision, not an avoidance move.

### 5.4 Additive voting, not replacement

When a task is assigned to a quadrant in a batch, that is recorded as a **vote** toward that quadrant. Votes accumulate across the task's appearances; a new placement does **not** overwrite the previous one. Final/displayed quadrant is the plurality winner across all votes. Rationale: a single placement is partially a function of batch composition (a task may look urgent next to three calm tasks and calm next to three fires). Aggregating votes across many random batches averages out batch-composition noise, which is the same problem the rejected tournament algorithm's resurrection mechanic was solving — here solved by accumulation instead.

### 5.5 Open-ended, living-document model

There is no fixed number of rounds and no convergence threshold that locks a task. The user triggers sessions manually and stops whenever they want. Over time, tasks drift to where they belong; some leave via completion, some via deletion. Rationale: this matches how the user actually works (sessions as a recurring ritual) and sidesteps the unanswerable "how many rounds is enough" question. Convergence is observed, not enforced.

### 5.6 Confidence as honest uncertainty signal

Each task displays a confidence score = (votes for its top quadrant) / (total appearances). Rationale: given the user's self-identified avoidance pattern, low-confidence tasks are diagnostic — they surface exactly the tasks the user keeps waffling on, which is where avoidance hides. The score is informational, never used to lock or hide a task.

### 5.7 Local human-readable file

State is a single JSON file the user picks once per session via the File System Access API, written on every mutation, formatted with 2-space indentation. Rationale: the user wanted the file to be a full, legible audit trail they can hand-edit (e.g. to un-delete a task or fix a typo) without going through the UI. This rules out compression, minification, and opaque binary formats.

### 5.8 Soft deletes / completions

Deleted and completed tasks are **not removed** from the file. They are flagged (`deleted: true` / `completed: true`) and filtered out of active batches and the matrix. Rationale: the file is an audit trail. A task removed in a moment of avoidance-fueled frustration should be recoverable by editing the file.

---

## 6. Functional requirements

### 6.1 File management

- **FR-1.1** The app shall let the user create a new state file via `window.showSaveFilePicker`, initializing it with an empty state (`{ "tasks": [], "sessions": [] }`).
- **FR-1.2** The app shall let the user open an existing state file via `window.showOpenFilePicker` and load its contents.
- **FR-1.3** The app shall write the full current state to the open file handle after every state-mutating action (import, batch submit, delete, complete, session end).
- **FR-1.4** All writes shall serialize JSON with 2-space indentation.
- **FR-1.5** If no file handle is open, the app shall present only the new-file / open-file entry point and shall not expose the working views.

### 6.2 Task import

- **FR-2.1** The app shall accept a pasted markdown list and parse it into tasks, one per non-empty line.
- **FR-2.2** Parsing shall strip leading bullet markers (`-`, `*`) and surrounding whitespace; bullets are optional.
- **FR-2.3** Parsing shall ignore markdown heading lines (lines beginning with `#`).
- **FR-2.4** Each parsed task shall be initialized with: a unique id, `status: "active"`, zero votes in all four quadrants, `appearances: 0`, `deleted: false`, `completed: false`.
- **FR-2.5** Import shall be additive — importing again appends new tasks to the existing list. (v1 does **not** deduplicate; see §9.3.)
- **FR-2.6** If a paste yields zero parseable tasks, the app shall surface an error and make no change.

### 6.3 Pick session

- **FR-3.1** Starting a session shall reset the session batch counter to zero and draw the first batch.
- **FR-3.2** A batch shall consist of exactly 4 tasks drawn uniformly at random from the active pool (not deleted, not completed).
- **FR-3.3** If fewer than 4 active tasks exist, the app shall refuse to start/continue a session and surface an error.
- **FR-3.4** The user shall assign each task in the batch to exactly one quadrant. Each quadrant shall hold at most one task per batch.
- **FR-3.5** Assigning a task to a quadrant already occupied by another task shall be prevented (the occupied quadrant is unavailable to other tasks until vacated).
- **FR-3.6** The user shall be able to unassign a task (freeing its quadrant) and reassign it.
- **FR-3.7** The user shall be able to delete any task from within a batch. Deletion sets `deleted: true`, removes the task from the current batch and the active pool, and persists immediately.
- **FR-3.8** The "next batch" action shall be enabled only when every remaining (non-deleted) task in the batch is assigned to a quadrant.
- **FR-3.9** Submitting a batch shall, for each assigned task, increment `appearances` by 1 and increment the vote count for the assigned quadrant by 1, then persist, then draw the next batch.
- **FR-3.10** There shall be no pass/skip/defer action at the batch level. The only way to remove a task from consideration is deletion.
- **FR-3.11** Ending a session shall append a session record (`date`, `batches_completed`) to the state and persist.

### 6.4 Matrix view

- **FR-4.1** The matrix shall display the four quadrants in standard Eisenhower layout (Q1 top-left, Q2 top-right, Q3 bottom-left, Q4 bottom-right — see §7.1 for label mapping).
- **FR-4.2** Each active task with at least one vote shall appear in its plurality-winning quadrant.
- **FR-4.3** Each task card shall display the task text, its confidence percentage, and its appearance count.
- **FR-4.4** The matrix shall offer a filter toggle: "placed only" (default; shows only tasks with ≥1 vote) and "all tasks" (additionally shows zero-vote tasks, visually distinguished as unplaced).
- **FR-4.5** In "all tasks" mode, unplaced (zero-vote) tasks shall be visually distinct (e.g. dashed border, italic) and grouped in the Eliminate/Q4 region as a holding area, clearly marked "unplaced" rather than implying a real Q4 classification.
- **FR-4.6** Each task card shall offer "complete" and "delete" actions. Both set the corresponding flag, remove the task from active views, and persist.

### 6.5 Overview / home

- **FR-5.1** The home view shall display summary metrics: active task count, placed count, unplaced count, session count.
- **FR-5.2** The home view shall display a per-quadrant placed-task count.
- **FR-5.3** The home view shall display recent session history (date, batch count).

### 6.6 Tie-breaking

- **FR-6.1** When a task's top two quadrants are tied on votes, the app shall deterministically pick the first quadrant in canonical order (q1, q2, q3, q4) for display. (v1 behavior; see §9.4 for the limitation.)

---

## 7. Data model

### 7.1 Quadrant definitions

| Key | Label | Meaning |
|-----|-------|---------|
| `q1` | Do | Urgent + Important |
| `q2` | Schedule | Not Urgent + Important |
| `q3` | Delegate | Urgent + Not Important |
| `q4` | Eliminate | Not Urgent + Not Important |

### 7.2 State file schema

```json
{
  "tasks": [
    {
      "id": "a1b2c3d4",
      "text": "Write Q3 report",
      "status": "active",
      "votes": { "q1": 3, "q2": 1, "q3": 0, "q4": 0 },
      "appearances": 4,
      "deleted": false,
      "completed": false
    }
  ],
  "sessions": [
    { "date": "2026-06-07", "batches_completed": 12 }
  ]
}
```

### 7.3 Field semantics

- **`id`** — unique identifier, stable for the life of the task. Used to track votes across appearances.
- **`text`** — the task description as imported. Hand-editable.
- **`status`** — reserved; currently always `"active"`. Future use (e.g. snoozed, archived).
- **`votes`** — accumulated quadrant placements. Sum may be less than `appearances` only via data editing; under normal operation sum of votes equals `appearances` for any task that has never been mid-batch deleted.
- **`appearances`** — number of batches in which the task was *submitted* (not merely shown then deleted). Denominator for confidence.
- **`deleted` / `completed`** — soft-exit flags. Filtered from active pool and matrix; retained in file as audit trail.
- **`sessions[].date`** — ISO date (YYYY-MM-DD) of session end.
- **`sessions[].batches_completed`** — count of batches submitted in that session.

### 7.4 Derived values (not stored)

- **Top quadrant** = `argmax` over `votes`, ties broken by canonical order (q1→q4). Null if all votes zero.
- **Confidence** = `round( max(votes) / appearances * 100 )`. Zero if no appearances.

---

## 8. Non-functional requirements

- **NFR-1 (Platform).** Requires a browser implementing the File System Access API (`showOpenFilePicker`, `showSaveFilePicker`, writable streams) — Chromium-based browsers (Chrome, Edge). Safari and Firefox are unsupported in v1. The app should communicate this rather than fail silently.
- **NFR-2 (Persistence durability).** Every state mutation persists to disk synchronously before the UI advances, so a crash or tab close never loses more than the in-progress (unsubmitted) batch.
- **NFR-3 (Scale).** Must remain responsive at ~400 active tasks. Random sampling, vote tallying, and matrix rendering are all linear in task count and comfortably within budget at this scale.
- **NFR-4 (File legibility).** The state file must be human-readable and hand-editable: pretty-printed JSON, stable key ordering, no minification.
- **NFR-5 (No external dependencies for core logic).** Classification, sampling, and persistence must work with no network access. (Fonts are the only external fetch and must degrade gracefully.)
- **NFR-6 (Single-file artifact).** Delivered as a self-contained React component with no required props and a default export, runnable as a Claude artifact.

---

## 9. Known limitations and deferred problems

These are acknowledged gaps, recorded so they are not mistaken for oversights.

### 9.1 Cold-start sparsity (deferred by user)
At 400 tasks and 4 per batch, a single full pass is 100 batches. Early sessions produce a sparse, low-confidence matrix that may not feel actionable, creating an abandonment risk that is itself on-brand for the avoidance failure mode. The user explicitly chose to defer this. A future fast first-pass triage mode (one quick sweep at higher throughput before the slow convergence loop) is the obvious mitigation.

### 9.2 Uniform random ≠ guaranteed equal exposure
v1 draws batches by uniform random sampling without tracking exposure debt. Over many batches this approximates equal exposure, but in the short run some tasks will be seen several times before others are seen once. A future version could weight sampling toward least-seen tasks to enforce condition (2) from §5.3 more strictly.

### 9.3 No import deduplication
Re-importing the same markdown list creates duplicate tasks. The user accepted this for v1. A future version could match on `text` and skip or merge.

### 9.4 Naive tie-breaking
A task tied across two quadrants is displayed in the lower-canonical-order quadrant rather than flagged as genuinely ambiguous. This silently hides a meaningful signal (the task is on a quadrant boundary). A future version could surface ties as a distinct visual state — which would also serve the confidence/avoidance-diagnostic goal.

### 9.5 Batch composition still influences a single vote
Aggregation reduces but does not eliminate the effect of batch composition on placement, because votes are not weighted by the strength of the comparison. A task that barely edged into Q1 and one that clearly belonged there cast identical votes. This is an accepted simplification; weighted voting was not pursued.

### 9.6 Relative-vs-absolute residue
The forced-scarcity mechanic is a deliberate hybrid of relative comparison and absolute classification (§5.1, §5.2). It mitigates inflation but does not fully resolve the philosophical tension: a quadrant assignment produced under scarcity is still partly relative to the batch. Aggregation across random batches is the bet that this averages out to something close to the user's true absolute judgment. This is the central design wager of the product and should be validated against the user's lived sense of whether the resulting matrix feels right.

---

## 10. Open questions

- **OQ-1** What is the minimum useful state of the matrix — i.e. how many sessions before the output actually changes how the user works? (User has chosen to discover this empirically rather than design for it.)
- **OQ-2** Should completed tasks feed any retrospective view (e.g. "you completed X tasks that were in Q1 vs Q4")? Potentially valuable as a check on whether the user's classification predicts what they actually do.
- **OQ-3** Should there be an intra-quadrant ranking mode (the originally-rejected tournament) offered *separately* once a quadrant has stabilized — e.g. rank Q1 to get an execution order? This would reintroduce the Pokémon-picker algorithm in its correct problem domain.

---

## 11. Future considerations (post-v1)

- Fast first-pass triage mode to solve cold-start (§9.1).
- Exposure-weighted sampling (§9.2).
- Import dedup/merge (§9.3).
- Tie/boundary visualization (§9.4).
- Optional intra-quadrant ranking via the tournament algorithm, scoped to a single stabilized quadrant (OQ-3).
- Retrospective analytics on completed tasks (OQ-2).
- Cross-browser persistence fallback (e.g. download/upload state, or origin-private file system) for non-Chromium browsers.
