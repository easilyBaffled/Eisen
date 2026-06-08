# Eisenhower Matrix Task Picker — Design

**Source spec:** [`docs/eisenhower-matrix-prd.md`](../../eisenhower-matrix-prd.md) — PRD v1, last updated 2026-06-07
**Design status:** Approved by user, 2026-06-07
**Scope:** Architecture and implementation approach for a from-cold build of the application described in the PRD. This document covers *how* to build it; the PRD remains the source of truth for *what* and *why*.

---

## 0. Resolved contradiction

The PRD's NFR-6 calls for a "self-contained React component ... runnable as a Claude artifact," but FR-1.1–FR-1.5 and NFR-1/2/4 require `window.showOpenFilePicker` / `showSaveFilePicker`, writable streams, and a durable, hand-editable local JSON file. Claude artifacts execute in a sandboxed cross-origin iframe with access to neither the File System Access API nor durable storage — these requirements cannot coexist.

**Decision (confirmed with user, 2026-06-07):** Build a standalone, installable desktop web app exactly per FR-1.1–1.5 / NFR-1, 2, 4. NFR-6 is treated as a stale, contradictory requirement and dropped from scope.

---

## 1. Architecture

### 1.1 Stack

| Concern | Choice | Rationale |
|---|---|---|
| Framework / build | Vite + React 18, plain JavaScript (JSX, no TypeScript) | User preference; fast dev server; no SSR/routing complexity needed for a single-page tool |
| Tests | Vitest + React Testing Library + jsdom | Vite-native runner; integrates directly with the TDD loop the implementation plan follows |
| Drag and drop | Native HTML5 Drag and Drop API (`draggable`, `dragstart`/`dragover`/`drop`) | User preference; zero dependencies |
| Styling | CSS Modules | Zero-dependency, scoped styles; matches NFR-5's minimal-dependency spirit |
| State management | `useReducer` + Context, no external library | The data model (PRD §7) is small and fully specified; a library would be pure overhead |
| Routing | None — state-driven view switching | The app is gated behind file selection (FR-1.5); there is nothing to deep-link to |

### 1.2 Layers

1. **`src/lib/`** — pure domain functions: markdown parsing, batch sampling, vote tallying / confidence / tie-breaking, the persistence I/O wrapper, browser-support detection. No React imports. Fully unit-testable in isolation, and the prime targets for the TDD loop because the PRD specifies their behavior precisely (§7.4, FR-2.x, FR-3.2, FR-6.1).
2. **`src/state/`** — single source of truth: a reducer plus a Context provider (`AppStateProvider`) exposing `{ state, dispatch }`. `dispatch` is wrapped so any action that mutates `tasks` or `sessions` triggers a persistence write *before* the new state commits (see §5).
3. **`src/components/`** — view and presentational components. They read state via a `useAppState()` hook and dispatch actions; they hold no business logic beyond translating user gestures (drag, click, paste) into actions.

### 1.3 View model

Five mutually exclusive top-level views, switched by `state.view` — not the URL:

```
FileGate ──(file opened/created)──▶ Home ─┬─▶ Import
                                           ├─▶ PickSession
                                           └─▶ Matrix
                       (Home <──── persistent nav between all four post-gate views)
```

`FileGate` is the only view reachable when `state.fileHandle === null` (FR-1.5).

### 1.4 Scale (NFR-3)

At ~400 active tasks, every pool operation (`activeTasks`, `placedTasks`, sampling, vote tallying, matrix grouping) is a single linear scan over an array of plain objects. No memoization, virtualization, or indexing is needed to stay responsive at this scale — plain `Array.prototype` operations are comfortably within budget.

---

## 2. Data model

### 2.1 Persisted shape

Exactly PRD §7.2 — `{ tasks: [...], sessions: [...] }`, written with `JSON.stringify(data, null, 2)` (FR-1.4). No additional persisted fields. Keeping the on-disk shape identical to §7.2 is what keeps the file as legible and hand-editable as §5.7 / NFR-4 require — the app must never grow the schema with bookkeeping the user didn't ask for.

### 2.2 In-memory state shape (superset, for the reducer)

```js
{
  fileHandle: FileSystemFileHandle | null,
  tasks: [ /* PRD §7.2 task objects */ ],
  sessions: [ /* PRD §7.2 session objects */ ],
  view: 'gate' | 'home' | 'import' | 'pick' | 'matrix',
  pick: {                                   // ephemeral — (re)built per session, never persisted
    batch: [taskId, ...],                   // ids of surviving cards in current batch, draw order
    assignments: { q1: id|null, q2: id|null, q3: id|null, q4: id|null },
    batchNumber: 1,                         // 1-indexed within this session — drives "BATCH 07"
    batchesThisSession: 0,
  } | null,
  matrixFilter: 'placed' | 'all',           // ephemeral UI preference, not persisted
  error: { scope: string, message: string } | null,
}
```

`pick` is `null` outside an active session; `START_SESSION` (re)initializes it, `END_SESSION` discards it.

### 2.3 Derived values

Computed at render time by pure selectors in `lib/voting.js` — never stored, per PRD §7.4:

- `topQuadrant(votes)` → `'q1' | 'q2' | 'q3' | 'q4' | null`, ties broken toward canonical order (FR-6.1)
- `confidence(task)` → `round(max(votes) / appearances * 100)`, `0` when `appearances === 0`
- Pool selectors: `activeTasks`, `placedTasks`, `unplacedTasks`, per-quadrant placed counts (FR-5.1, FR-5.2, FR-4.4)

---

## 3. File layout

```
src/
  main.jsx
  App.jsx                        — mounts AppStateProvider; renders current view + nav + error banner
  state/
    appReducer.js (+ .test.js)   — pure reducer: (state, action) -> state
    actions.js                   — action-creator functions
    AppStateContext.jsx          — Context + useAppState() hook + persistence-wrapping dispatch
  lib/
    schema.js (+ .test.js)        — initial state, task factory, quadrant constants & labels (§7.1)
    parseImport.js (+ .test.js)   — markdown -> task[] (FR-2.1–2.6)
    sampling.js (+ .test.js)      — uniform-random batch draw, injectable RNG (FR-3.2)
    voting.js (+ .test.js)        — topQuadrant, confidence, tie-break, pool selectors (§7.4, FR-6.1)
    persistence.js (+ .test.js)   — File System Access API wrapper: open/create/write (FR-1.1–1.4)
    browserSupport.js (+ .test.js)— feature detection (NFR-1)
  components/
    FileGate/        FileGate.jsx, .module.css, .test.jsx
    Nav/             Nav.jsx, .module.css                       — persistent bar once a file is open
    Home/            Home.jsx, .module.css, .test.jsx
    ImportPanel/     ImportPanel.jsx, .module.css, .test.jsx
    PickSession/
      PickSession.jsx                                           — owns session lifecycle & layout
      BatchTray.jsx                                             — renders surviving batch cards
      QuadrantBoard.jsx, QuadrantSlot.jsx                       — 2x2 drop-target grid + axis labels
      BacklogSidebar.jsx                                        — live ACTIVE/PLACED/UNPLACED/session counts
      *.module.css, *.test.jsx (per file, as behavior warrants)
    MatrixView/
      MatrixView.jsx, QuadrantPanel.jsx
      *.module.css, *.test.jsx
    TaskCard/        TaskCard.jsx, .module.css, .test.jsx       — shared by PickSession & MatrixView
    shared/
      Banner.jsx, .module.css                                   — error / informational messages
  styles/
    tokens.css       — CSS custom properties: warm-paper palette & monospace type scale (from wireframe)
    global.css       — resets, base typography
```

---

## 4. Components

### FileGate

Renders when `fileHandle === null`. If `browserSupport.isSupported()` is false, it shows an explanatory message in place of the picker buttons — extending FR-1.5's "no working views" rule to unsupported browsers (NFR-1). Otherwise it offers:
- **New file** — `showSaveFilePicker` → write `{ tasks: [], sessions: [] }` → dispatch `OPEN_FILE`
- **Open file** — `showOpenFilePicker` → read + `JSON.parse` + validate shape → dispatch `OPEN_FILE`

### Home

Renders the metrics from FR-5.1–5.3 (active / placed / unplaced / session counts, per-quadrant placed counts, recent session history) purely via `voting.js` selectors over `tasks` / `sessions` — no metric is separately stored. Provides entry points to Import, Pick Session, and Matrix.

### ImportPanel

A textarea plus an "Import" button. On submit it runs `parseImport(text)`: an empty result shows an inline error and changes nothing (FR-2.6); a non-empty result dispatches `IMPORT_TASKS`, which appends (no dedup — FR-2.5 / §9.3, by design, not by oversight).

### PickSession — chosen interaction model

This is the most interaction-heavy view, and the PRD doesn't fully pin down the tray/quadrant relationship. The wireframe shows all four batch cards remaining visible in the tray (with their `seen Nx` counts) *while two of them simultaneously preview inside their assigned quadrants* — so that's the model the plan builds to:

- **`BatchTray`** always renders every *surviving* (non-deleted) card of the current batch. It's the one stable place every card can be dragged from, deleted from, and where its `seen Nx` count lives. A card that currently holds a quadrant assignment is visually marked (e.g. dimmed / checkmarked) so "N / 4 placed" is scannable at a glance.
- **`QuadrantSlot`** is a drop target. Dropping an unassigned card onto an empty slot assigns it: the slot then renders that card's text as a placement preview and becomes visually "locked" — `dragover` is rejected for any other card while occupied (FR-3.5).
- **Reassigning** — dropping a card already on a quadrant onto a *different empty* quadrant moves the assignment directly; dragging an assigned card's quadrant preview back onto the tray clears that slot (unassign — FR-3.6).
- **Deleting** — the `×` on a tray card dispatches `DELETE_TASK_IN_BATCH`: sets `deleted: true`, removes the id from `pick.batch`, frees any quadrant slot it held, and persists immediately (FR-3.7). A batch can legitimately end with fewer than 4 surviving cards.
- **"Next batch"** is enabled exactly when every id remaining in `pick.batch` has a slot in `pick.assignments` (FR-3.8) — what turns "2 / 4 placed" into "4 / 4" (or "3 / 3" after a deletion) and ungates the button.
- **No pass/skip/defer exists anywhere in this view** (FR-3.10) — placing every surviving card or deleting it are the only two ways to make progress. This is a deliberate omission, not a gap to fill in later.
- **Submitting** (`SUBMIT_BATCH`) increments `appearances` and the assigned quadrant's vote for every surviving, assigned task (FR-3.9), persists, re-checks the ≥4-active-task floor (§7, ambiguity 3), and either draws the next batch or — if the floor is breached — surfaces the FR-3.3 error and ends the session gracefully.
- **`QuadrantBoard`** carries the wireframe's axis labels (`← URGENT` / `NOT URGENT →` across the top, `IMPORTANT ↑` / `↓ NOT IMPORTANT` down the side) — these are presentation only, sourced from the same `QUADRANTS` constant in `lib/schema.js` that drives `MatrixView`'s grid, so the two views can't drift apart on labeling.
- **`BacklogSidebar`** renders the wireframe's live ACTIVE / PLACED / UNPLACED / "this session: N batches" panel — see §7, ambiguity 6, for why this exists alongside (not instead of) the FR-5 Home metrics.

If this tray/quadrant model doesn't match what you pictured, it's an isolated piece of the design — easy to swap before the relevant plan tasks are written.

### MatrixView

Renders the 2×2 grid in standard layout (FR-4.1) plus a "placed only" / "all tasks" toggle (FR-4.4). In "all tasks" mode, zero-vote tasks render in the Q4 / Eliminate region with a visually distinct "unplaced" treatment — dashed border, italic, an explicit "unplaced" label so it can never be mistaken for a real Q4 classification (FR-4.5). Each card shows text, confidence %, appearance count, and Complete / Delete actions (FR-4.3, FR-4.6).

### Nav / shared

A persistent top bar, visible once a file is open, for switching views and ending an in-progress session. `Banner` renders `state.error` and can be dismissed without losing any other state.

---

## 5. Data flow

```
user gesture (click / drag-drop / paste)
        │
        ▼
  dispatch(action)                          ◀── exposed by useAppState()
        │
        ▼
  appReducer(state, action) → nextState      (pure — computes the *intended* next state)
        │
        ▼
  does action.type touch tasks or sessions?
   ├─ no ───────────────────────────────────────────┐
   └─ yes                                           │
        │                                           │
        ▼                                           │
  await persistence.write(fileHandle,               │
    { tasks: nextState.tasks,                       │
      sessions: nextState.sessions })               │
        │                                           │
        │  success                 failure          │
        │     │                       │             │
        │     ▼                       ▼             │
        │  commit nextState     dispatch ERROR;     │
        │                       DO NOT commit       │
        ▼                       the mutation        ▼
                    React re-renders from committed state
```

This whole sequence lives in one place — a `dispatchWithPersistence` wrapper inside `AppStateContext` — so "persist before the UI advances" (NFR-2) is a structural guarantee, not a convention every component has to remember correctly. Changes to `pick`, `matrixFilter`, or `view` alone never trigger a write — they aren't part of the persisted shape, and writing on every keystroke-equivalent would violate NFR-4's "no churn in the audit trail" spirit.

---

## 6. Error handling

- **Unsupported browser (NFR-1).** Detected once at startup via `browserSupport.isSupported()` (checks for `showOpenFilePicker` / `showSaveFilePicker` / `FileSystemWritableFileStream` on `window`). If absent, `FileGate` renders an explanatory message and no other view is ever reachable — the app fails loudly and early, never silently.
- **Write failures (NFR-2).** `persistence.write` is awaited; a rejection dispatches `ERROR` *without* committing the state change that triggered it, so the in-memory and on-disk pictures never silently diverge. The user sees the failure and can retry the action that caused it.
- **Bad import (FR-2.6).** Zero parsed tasks → inline error in `ImportPanel`, no dispatch, no state change.
- **Sub-4-task batch (FR-3.3).** Checked both when starting a session and before drawing each subsequent batch (§7, ambiguity 3) — surfaces the same error either way and ends the session cleanly instead of leaving it stuck mid-draw.
- **Malformed file on open.** A `JSON.parse` failure, or JSON that doesn't match `{ tasks: [...], sessions: [...] }`, surfaces an inline error on `FileGate` and does not set `fileHandle` — the user stays on the gate and can pick a different file. *(Not explicitly specified in the PRD; included because FR-1.2's "load its contents" presupposes the contents are loadable — hand-edited files can be malformed.)*

---

## 7. Ambiguities resolved during design (flagging for confirmation)

1. **Mid-session crash vs. session-history records.** FR-3.9 persists after every batch submit, so vote / appearance data always survives a crash; FR-3.11 only appends a `sessions[]` entry on explicit "end session." A crash mid-session therefore loses *that session's history line* but never the underlying task data — which is what NFR-2's "never loses more than the in-progress batch" actually guarantees, read literally. `pick.batchesThisSession` is tracked in memory and only written into `sessions[]` on explicit end.
2. **Batches shrink via mid-batch deletion.** FR-3.7 removes a deleted task from "the current batch"; FR-3.8 then gates "next" on "every **remaining** (non-deleted)" task being placed. So a batch can legitimately end with 1–4 cards, and a deleted task's quadrant slot (if it had one) frees on deletion.
3. **The "≥4 active tasks" floor is re-checked continuously.** FR-3.3 says refuse to "start **or continue**" a session — so deletions mid-session can drop the active pool below 4 several batches in. The check runs before every batch draw, not only the first, ending the session with the same error if it trips.
4. **Tray/quadrant interaction model** — see "PickSession — chosen interaction model" above. A UI-behavior call rather than a structural one; isolated and easy to revise.
5. **The batch-progress dots in the wireframe.** The PRD is explicit that sessions have no fixed length (§3.2, §5.5 — "no fixed number of rounds"), so the row of dots under "BATCH 07" can't be progress toward a real target — there isn't one to track toward. Treated as a purely cosmetic rhythm indicator with a fixed visual capacity (e.g. 12 slots), filled up to `batchNumber` and capped/wrapped past its capacity, while the numeric "BATCH NN" label — driven directly by `pick.batchNumber` — remains the actual source of truth. Touches no state, no persistence, nothing but a presentational component.
6. **The wireframe's "BACKLOG" sidebar vs. FR-5's "home view shall display."** FR-5.1–5.3 scope the active/placed/unplaced/session metrics to the home view, but the wireframe shows that same data (plus a live "this session: N batches" line) in a persistent sidebar *during* a pick session. Read as additive rather than conflicting: Home gets the full FR-5 treatment as specified, and `BacklogSidebar` in `PickSession` independently re-renders a subset of the exact same `voting.js` selectors plus `pick.batchesThisSession`. No new state, no FR violated, and it's precisely the kind of "watch the backlog actually shrink while you work" feedback the avoidance-focused design (§2.1, §5.5) is reaching for — dropping it would mean overriding a clear visual in favor of a narrower reading of the FR's wording.

---

## 8. Testing strategy

- **`src/lib/*`** — strict TDD (RED → GREEN → REFACTOR), one `describe` block per exported function, assertions drawn directly from the PRD's worked examples and field semantics (§7.3, §7.4). `sampling.js` takes an injectable RNG (`drawBatch(pool, size, rng = Math.random)`) so batch draws are deterministic and assertable under test — e.g. "given this RNG sequence, these exact 4 ids are drawn, with no duplicates, only from the active pool."
- **`persistence.js`** — unit-tested against a hand-built fake `FileSystemFileHandle` / `FileSystemWritableFileStream`, since jsdom does not implement the File System Access API at all and a fake is the only way to exercise this layer under test.
- **Components** — React Testing Library, behavior-focused: e.g. "dropping a card onto an occupied quadrant doesn't replace the resident," "Next stays disabled until every surviving card is placed," "deleting the only unassigned card in a 4-card batch drops the counter to '3 / 3 — next enabled.'" Drag-and-drop is exercised by firing the underlying `dragstart` / `dragover` / `drop` DOM events directly — jsdom supports dispatching these even though it doesn't run the browser's native drag machinery.
- **Manual verification.** A real-Chrome pass for the actual `showOpenFilePicker` / `showSaveFilePicker` / write round-trip and the drag-and-drop feel — neither can be meaningfully exercised in jsdom, and the plan calls this out as a required step rather than assuming it away.

---

## 9. Out of scope

Everything in PRD §3.2 and §9 (ranking within quadrants, a defined endpoint, task management, multi-user, cold-start optimization, mobile, exposure-weighted sampling, import dedup, tie visualization, etc.) remains out of scope for this build. None of it is designed around, deferred-but-stubbed, or partially implemented — the architecture above should not need to change shape to accommodate any of it later, but none of it is being pre-built now.
