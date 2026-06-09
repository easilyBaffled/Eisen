# Eisenhower Matrix Task Picker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a standalone Vite+React desktop web app implementing every FR/NFR in the PRD (`docs/eisenhower-matrix-prd.md`) per the approved design (`docs/superpowers/specs/2026-06-07-eisenhower-matrix-picker-design.md`).

**Architecture:** Three layers — pure domain logic in `src/lib/` (markdown parsing, batch sampling, vote tallying/confidence/tie-break, File System Access persistence, browser-support detection), a single `useReducer` + Context store in `src/state/` whose dispatch wrapper persists to disk *before* committing any `tasks`/`sessions` mutation, and view/presentational components in `src/components/` that read state and dispatch actions. Five state-switched views: FileGate, Home, Import, PickSession, Matrix.

**Tech Stack:** Vite, React 18, plain JavaScript (JSX), Vitest + React Testing Library + jsdom, native HTML5 Drag and Drop, CSS Modules, no router, no state-management library.

---

## How this plan is organized

Tasks run in dependency order — pure logic first (so the most precisely-specified, highest-risk behavior gets TDD'd in isolation before anything depends on it), then state, then UI from the shell inward. The full target file tree is design doc §3; each task below names exactly the files it touches.

- **Phase A — Domain logic (`src/lib/`):** schema → parseImport → sampling → voting → browserSupport → persistence
- **Phase B — State (`src/state/`):** appReducer → actions → AppStateContext
- **Phase C — Shell & gate:** styles/tokens → Banner → Nav → FileGate (the real `App` shell is Phase G's first task — see Task 0's placeholder note for why)
- **Phase D — Static views:** Home → ImportPanel
- **Phase E — Pick session:** TaskCard → BatchTray → QuadrantBoard/Slot → BacklogSidebar → PickSession
- **Phase F — Matrix:** QuadrantPanel → MatrixView
- **Phase G — Wiring & manual verification**

Every `src/lib/*` and `src/state/*` task below follows strict RED → GREEN → REFACTOR. Component tasks write the test first wherever the behavior is meaningfully assertable (most of them); purely-presentational pieces say so explicitly and skip the test step rather than padding the plan with assertions that test nothing.

---

## Phase A — Domain logic

### Task 0: Project scaffold (Vite + React + Vitest, hand-specified — no starter template)

**Files:**
- Create: `package.json`, `.gitignore`, `vite.config.js`, `index.html`
- Create: `src/main.jsx`, `src/App.jsx`, `src/setupTests.js`, `src/styles/global.css`

- [ ] **Step 1: Init npm and install dependencies**
  ```bash
  npm init -y
  npm install react react-dom
  npm install -D vite @vitejs/plugin-react vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
  ```
  Expected: `package.json` gains `react`/`react-dom` under `"dependencies"` and the rest under `"devDependencies"`; `node_modules/` and `package-lock.json` appear. (Versions are whatever npm resolves — don't hand-edit them.)

- [ ] **Step 2: Edit `package.json`** — add `"type": "module"` as a top-level key, and replace the generated `"scripts"` block with:
  ```json
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest run",
    "test:watch": "vitest"
  },
  ```

- [ ] **Step 3: Create `vite.config.js`**
  ```js
  import { defineConfig } from 'vite'
  import react from '@vitejs/plugin-react'

  export default defineConfig({
    plugins: [react()],
    test: {
      environment: 'jsdom',
      globals: true,
      setupFiles: './src/setupTests.js',
    },
  })
  ```

- [ ] **Step 4: Create `index.html`**
  ```html
  <!doctype html>
  <html lang="en">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>Eisenhower Matrix Task Picker</title>
    </head>
    <body>
      <div id="root"></div>
      <script type="module" src="/src/main.jsx"></script>
    </body>
  </html>
  ```

- [ ] **Step 5: Create `src/setupTests.js`**
  ```js
  import '@testing-library/jest-dom'
  ```

- [ ] **Step 6: Create `src/styles/global.css`**
  ```css
  *, *::before, *::after { box-sizing: border-box; }
  body { margin: 0; }
  ```

- [ ] **Step 7: Create `src/App.jsx`** (placeholder — `npm run build` needs *something* here to succeed; replaced with the real shell in Phase G, once every view it routes between actually exists — see that phase's first task for why building it any earlier would leave `npm run build` broken for several phases running)
  ```jsx
  export default function App() {
    return <div>Eisenhower Matrix Task Picker</div>
  }
  ```

- [ ] **Step 8: Create `src/main.jsx`**
  ```jsx
  import { StrictMode } from 'react'
  import { createRoot } from 'react-dom/client'
  import App from './App.jsx'
  import './styles/global.css'

  createRoot(document.getElementById('root')).render(
    <StrictMode>
      <App />
    </StrictMode>,
  )
  ```

- [ ] **Step 9: Create `.gitignore`**
  ```
  node_modules
  dist
  *.local
  ```

- [ ] **Step 10: Verify the toolchain end-to-end**
  ```bash
  npm run build
  ```
  Expected: output ending in `✓ built in <N>ms` and a `dist/` directory. (`npm run dev` is not used for verification — it's a long-running server; `build` proves Vite, the React plugin, and JSX all work together.)

- [ ] **Step 11: Commit**
  ```bash
  git add package.json package-lock.json .gitignore vite.config.js index.html src/
  git commit -m "Scaffold Vite + React + Vitest project"
  ```

---

### Task 1: `lib/schema.js` — quadrant constants & factories

**Files:**
- Create: `src/lib/schema.js`
- Test: `src/lib/schema.test.js`

- [ ] **Step 1: Write the failing test** — `src/lib/schema.test.js`
  ```js
  import { describe, it, expect } from 'vitest'
  import { QUADRANTS, createTask, createInitialState } from './schema.js'

  describe('QUADRANTS', () => {
    it('lists all four quadrants in canonical order with label and meaning (PRD §7.1)', () => {
      expect(QUADRANTS.map((q) => q.key)).toEqual(['q1', 'q2', 'q3', 'q4'])
      expect(QUADRANTS.find((q) => q.key === 'q1')).toEqual({
        key: 'q1', label: 'Do', meaning: 'Urgent + Important',
      })
      expect(QUADRANTS.find((q) => q.key === 'q2')).toEqual({
        key: 'q2', label: 'Schedule', meaning: 'Not Urgent + Important',
      })
      expect(QUADRANTS.find((q) => q.key === 'q3')).toEqual({
        key: 'q3', label: 'Delegate', meaning: 'Urgent + Not Important',
      })
      expect(QUADRANTS.find((q) => q.key === 'q4')).toEqual({
        key: 'q4', label: 'Eliminate', meaning: 'Not Urgent + Not Important',
      })
    })
  })

  describe('createTask', () => {
    it('initializes every field per FR-2.4', () => {
      const task = createTask('Write Q3 report')
      expect(task).toEqual({
        id: task.id,
        text: 'Write Q3 report',
        status: 'active',
        votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
        appearances: 0,
        deleted: false,
        completed: false,
      })
      expect(typeof task.id).toBe('string')
      expect(task.id.length).toBeGreaterThan(0)
    })

    it('gives every task a unique id', () => {
      const a = createTask('Task A')
      const b = createTask('Task B')
      expect(a.id).not.toBe(b.id)
    })
  })

  describe('createInitialState', () => {
    it('returns the empty-state shape from FR-1.1', () => {
      expect(createInitialState()).toEqual({ tasks: [], sessions: [] })
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/lib/schema.test.js
  ```
  Expected: fails with `Cannot find module './schema.js'` (or similar) — the file doesn't exist yet.

- [ ] **Step 3: Implement** — `src/lib/schema.js`
  ```js
  export const QUADRANTS = [
    { key: 'q1', label: 'Do', meaning: 'Urgent + Important' },
    { key: 'q2', label: 'Schedule', meaning: 'Not Urgent + Important' },
    { key: 'q3', label: 'Delegate', meaning: 'Urgent + Not Important' },
    { key: 'q4', label: 'Eliminate', meaning: 'Not Urgent + Not Important' },
  ]

  export function createTask(text) {
    return {
      id: crypto.randomUUID(),
      text,
      status: 'active',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0,
      deleted: false,
      completed: false,
    }
  }

  export function createInitialState() {
    return { tasks: [], sessions: [] }
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/lib/schema.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  5 passed (5)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/lib/schema.js src/lib/schema.test.js
  git commit -m "Add quadrant constants and task/state factories (lib/schema)"
  ```

---

### Task 2: `lib/parseImport.js` — markdown → task text list (FR-2.1–2.3)

`parseImport` returns plain description strings, not task objects — turning a string into a full task record is `schema.createTask`'s job (Task 1), already covered. This keeps parsing testable without touching `crypto.randomUUID`, and gives the caller (the reducer, Task 8) a clean signal for FR-2.6: an empty array means "nothing parsed."

**Files:**
- Create: `src/lib/parseImport.js`
- Test: `src/lib/parseImport.test.js`

- [ ] **Step 1: Write the failing test** — `src/lib/parseImport.test.js`
  ```js
  import { describe, it, expect } from 'vitest'
  import { parseImport } from './parseImport.js'

  describe('parseImport', () => {
    it('parses one task per non-empty line (FR-2.1)', () => {
      expect(parseImport('Buy milk\nWalk the dog')).toEqual(['Buy milk', 'Walk the dog'])
    })

    it('skips empty and whitespace-only lines (FR-2.1)', () => {
      expect(parseImport('Buy milk\n\n   \nWalk the dog')).toEqual(['Buy milk', 'Walk the dog'])
    })

    it('strips leading "-" and "*" bullets and surrounding whitespace (FR-2.2)', () => {
      expect(parseImport('- Buy milk\n*  Walk the dog\n  -   Pay rent  ')).toEqual([
        'Buy milk', 'Walk the dog', 'Pay rent',
      ])
    })

    it('treats bullets as optional (FR-2.2)', () => {
      expect(parseImport('Buy milk')).toEqual(['Buy milk'])
    })

    it('ignores heading lines starting with "#" (FR-2.3)', () => {
      expect(parseImport('# Groceries\nBuy milk\n## Errands\nWalk the dog')).toEqual([
        'Buy milk', 'Walk the dog',
      ])
    })

    it('only treats a LINE-INITIAL "#" as a heading — a bulleted "#" is just text (FR-2.3)', () => {
      expect(parseImport('- # tag the PR')).toEqual(['# tag the PR'])
    })

    it('returns an empty array when nothing parses — the FR-2.6 trigger condition', () => {
      expect(parseImport('# Just a heading\n\n   \n- \n*')).toEqual([])
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/lib/parseImport.test.js
  ```
  Expected: fails — `parseImport` is not exported / module not found.

- [ ] **Step 3: Implement** — `src/lib/parseImport.js`
  ```js
  export function parseImport(rawText) {
    return rawText
      .split('\n')
      .map((line) => line.trim())
      .filter((line) => line.length > 0)
      .filter((line) => !line.startsWith('#'))
      .map((line) => line.replace(/^[-*]\s*/, ''))
      .filter((line) => line.length > 0)
  }
  ```
  Note the heading check runs on the trimmed *raw* line, before bullet-stripping — that's what makes `"- # tag the PR"` parse as text rather than get discarded as a heading (it doesn't begin with `#`, it begins with `-`).

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/lib/parseImport.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  7 passed (7)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/lib/parseImport.js src/lib/parseImport.test.js
  git commit -m "Add markdown import parser (lib/parseImport)"
  ```

---

### Task 3: `lib/sampling.js` — uniform random batch draw (FR-3.2)

**Files:**
- Create: `src/lib/sampling.js`
- Test: `src/lib/sampling.test.js`

`drawBatch` is a generic "pick N items at random, without replacement, from a list" utility — it does **not** know about task status. Filtering to the active pool (not deleted, not completed) is the caller's job (`voting.js`'s `activeTasks` selector, Task 4), applied before the pool ever reaches `drawBatch`. The injectable `rng` parameter is what makes the "uniformly at random" behavior of FR-3.2 deterministic and assertable in tests.

- [ ] **Step 1: Write the failing test** — `src/lib/sampling.test.js`
  ```js
  import { describe, it, expect } from 'vitest'
  import { drawBatch } from './sampling.js'

  describe('drawBatch', () => {
    it('draws exactly `size` items when the pool is large enough (FR-3.2)', () => {
      const pool = ['a', 'b', 'c', 'd', 'e', 'f']
      expect(drawBatch(pool, 4, () => 0)).toHaveLength(4)
    })

    it('never draws the same item twice', () => {
      const pool = ['a', 'b', 'c', 'd', 'e', 'f']
      const batch = drawBatch(pool, 4, () => 0.999)
      expect(new Set(batch).size).toBe(4)
    })

    it('draws only items that exist in the given pool', () => {
      const pool = ['a', 'b', 'c', 'd']
      const batch = drawBatch(pool, 4, () => 0.5)
      batch.forEach((item) => expect(pool).toContain(item))
    })

    it('is fully determined by the injected rng sequence', () => {
      const pool = ['a', 'b', 'c', 'd', 'e']
      // Each draw removes its pick from the remaining-indices list, so a constant
      // rng of 0 always selects "the next remaining item in original order":
      // draw 1 from [a,b,c,d,e] -> 'a', draw 2 from [b,c,d,e] -> 'b', etc.
      expect(drawBatch(pool, 4, () => 0)).toEqual(['a', 'b', 'c', 'd'])
    })

    it('draws fewer than `size` when the pool itself is smaller than `size`', () => {
      expect(drawBatch(['a', 'b'], 4, () => 0)).toEqual(['a', 'b'])
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/lib/sampling.test.js
  ```
  Expected: fails — module not found.

- [ ] **Step 3: Implement** — `src/lib/sampling.js`
  ```js
  export function drawBatch(pool, size, rng = Math.random) {
    const remaining = pool.map((_, index) => index)
    const drawn = []
    for (let i = 0; i < size && remaining.length > 0; i++) {
      const pick = Math.floor(rng() * remaining.length)
      const [poolIndex] = remaining.splice(pick, 1)
      drawn.push(pool[poolIndex])
    }
    return drawn
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/lib/sampling.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  5 passed (5)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/lib/sampling.js src/lib/sampling.test.js
  git commit -m "Add injectable-rng uniform batch sampler (lib/sampling)"
  ```

---

### Task 4: `lib/voting.js` — derived values & pool selectors (PRD §7.4, FR-4.4, FR-5.x, FR-6.1)

**Files:**
- Create: `src/lib/voting.js`
- Test: `src/lib/voting.test.js`

- [ ] **Step 1: Write the failing test** — `src/lib/voting.test.js`
  ```js
  import { describe, it, expect } from 'vitest'
  import {
    topQuadrant, confidence, activeTasks, placedTasks, unplacedTasks, placedCountsByQuadrant,
  } from './voting.js'

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task', status: 'active',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  describe('topQuadrant', () => {
    it('returns the quadrant with the most votes — the "plurality-winning quadrant" FR-4.2 requires every voted-on task to surface in', () => {
      expect(topQuadrant({ q1: 1, q2: 5, q3: 2, q4: 0 })).toBe('q2')
    })

    it('breaks ties toward canonical order q1 -> q4 (FR-6.1)', () => {
      expect(topQuadrant({ q1: 3, q2: 3, q3: 0, q4: 0 })).toBe('q1')
      expect(topQuadrant({ q1: 0, q2: 3, q3: 3, q4: 0 })).toBe('q2')
      expect(topQuadrant({ q1: 2, q2: 2, q3: 2, q4: 2 })).toBe('q1')
    })

    it('returns null when every quadrant has zero votes (PRD §7.4)', () => {
      expect(topQuadrant({ q1: 0, q2: 0, q3: 0, q4: 0 })).toBeNull()
    })
  })

  describe('confidence', () => {
    it('computes round(max(votes) / appearances * 100) (PRD §7.4)', () => {
      expect(confidence(task({ votes: { q1: 3, q2: 1, q3: 0, q4: 0 }, appearances: 4 }))).toBe(75)
    })

    it('rounds to the nearest integer', () => {
      expect(confidence(task({ votes: { q1: 1, q2: 0, q3: 0, q4: 0 }, appearances: 3 }))).toBe(33)
      expect(confidence(task({ votes: { q1: 2, q2: 0, q3: 0, q4: 0 }, appearances: 3 }))).toBe(67)
    })

    it('is zero when the task has never appeared', () => {
      expect(confidence(task({ appearances: 0 }))).toBe(0)
    })
  })

  describe('pool selectors', () => {
    const tasks = [
      task({ id: 'a', votes: { q1: 2, q2: 0, q3: 0, q4: 0 }, appearances: 2 }),
      task({ id: 'b', votes: { q1: 0, q2: 0, q3: 0, q4: 0 }, appearances: 0 }),
      task({ id: 'c', votes: { q1: 0, q2: 1, q3: 0, q4: 0 }, appearances: 1, deleted: true }),
      task({ id: 'd', votes: { q1: 0, q2: 0, q3: 1, q4: 0 }, appearances: 1, completed: true }),
      task({ id: 'e', votes: { q1: 1, q2: 0, q3: 0, q4: 1 }, appearances: 2 }),
    ]
    // a: active, placed -> q1 · b: active, unplaced · c: deleted · d: completed
    // e: active, votes tie q1/q4 -> canonical tie-break picks q1

    it('activeTasks excludes deleted and completed tasks', () => {
      expect(activeTasks(tasks).map((t) => t.id)).toEqual(['a', 'b', 'e'])
    })

    it('placedTasks is the active subset with at least one vote (FR-4.4 "placed only")', () => {
      expect(placedTasks(tasks).map((t) => t.id)).toEqual(['a', 'e'])
    })

    it('unplacedTasks is the active subset with zero votes (FR-4.4 "all tasks" extra)', () => {
      expect(unplacedTasks(tasks).map((t) => t.id)).toEqual(['b'])
    })

    it('placedCountsByQuadrant tallies active placed tasks by top quadrant (FR-5.2)', () => {
      expect(placedCountsByQuadrant(tasks)).toEqual({ q1: 2, q2: 0, q3: 0, q4: 0 })
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/lib/voting.test.js
  ```
  Expected: fails — module not found.

- [ ] **Step 3: Implement** — `src/lib/voting.js`
  ```js
  import { QUADRANTS } from './schema.js'

  const QUADRANT_KEYS = QUADRANTS.map((q) => q.key) // ['q1', 'q2', 'q3', 'q4'] — canonical order

  export function topQuadrant(votes) {
    let winner = null
    let max = 0
    for (const key of QUADRANT_KEYS) {
      if (votes[key] > max) {
        max = votes[key]
        winner = key
      }
    }
    return winner
  }

  export function confidence(task) {
    if (task.appearances === 0) return 0
    const max = Math.max(...QUADRANT_KEYS.map((key) => task.votes[key]))
    return Math.round((max / task.appearances) * 100)
  }

  export function isActive(task) {
    return !task.deleted && !task.completed
  }

  export function activeTasks(tasks) {
    return tasks.filter(isActive)
  }

  export function placedTasks(tasks) {
    return activeTasks(tasks).filter((task) => topQuadrant(task.votes) !== null)
  }

  export function unplacedTasks(tasks) {
    return activeTasks(tasks).filter((task) => topQuadrant(task.votes) === null)
  }

  export function placedCountsByQuadrant(tasks) {
    const counts = { q1: 0, q2: 0, q3: 0, q4: 0 }
    for (const task of placedTasks(tasks)) {
      counts[topQuadrant(task.votes)] += 1
    }
    return counts
  }
  ```
  The `votes[key] > max` (strictly greater, scanned in canonical order, `max` seeded at `0`) is what gives `topQuadrant` both behaviors the spec calls for in one stroke: a later-but-equal quadrant never displaces the earlier winner (tie-break to canonical order), and an all-zero `votes` object never updates `winner` away from `null`.

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/lib/voting.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  11 passed (11)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/lib/voting.js src/lib/voting.test.js
  git commit -m "Add vote tallying, confidence, tie-break and pool selectors (lib/voting)"
  ```

---

### Task 5: `lib/browserSupport.js` — feature detection (NFR-1)

**Files:**
- Create: `src/lib/browserSupport.js`
- Test: `src/lib/browserSupport.test.js`

- [ ] **Step 1: Write the failing test** — `src/lib/browserSupport.test.js`
  ```js
  import { describe, it, expect } from 'vitest'
  import { isSupported } from './browserSupport.js'

  describe('isSupported', () => {
    it('returns true when the File System Access API is fully present (NFR-1)', () => {
      const fakeWindow = {
        showOpenFilePicker: () => {},
        showSaveFilePicker: () => {},
        FileSystemWritableFileStream: function () {},
      }
      expect(isSupported(fakeWindow)).toBe(true)
    })

    it('returns false when showOpenFilePicker is missing', () => {
      const fakeWindow = {
        showSaveFilePicker: () => {},
        FileSystemWritableFileStream: function () {},
      }
      expect(isSupported(fakeWindow)).toBe(false)
    })

    it('returns false when showSaveFilePicker is missing', () => {
      const fakeWindow = {
        showOpenFilePicker: () => {},
        FileSystemWritableFileStream: function () {},
      }
      expect(isSupported(fakeWindow)).toBe(false)
    })

    it('returns false when writable-stream support is missing', () => {
      const fakeWindow = { showOpenFilePicker: () => {}, showSaveFilePicker: () => {} }
      expect(isSupported(fakeWindow)).toBe(false)
    })

    it('returns false for an object with none of the API present', () => {
      expect(isSupported({})).toBe(false)
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/lib/browserSupport.test.js
  ```
  Expected: fails — module not found.

- [ ] **Step 3: Implement** — `src/lib/browserSupport.js`
  ```js
  export function isSupported(target = window) {
    return (
      typeof target.showOpenFilePicker === 'function' &&
      typeof target.showSaveFilePicker === 'function' &&
      typeof target.FileSystemWritableFileStream === 'function'
    )
  }
  ```
  The `target = window` default mirrors `sampling.js`'s injectable-`rng` pattern: production code calls `isSupported()` with no arguments and gets the real `window`; tests pass a fake object so the check can be exercised in jsdom, which doesn't implement this API at all.

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/lib/browserSupport.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  5 passed (5)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/lib/browserSupport.js src/lib/browserSupport.test.js
  git commit -m "Add File System Access API feature detection (lib/browserSupport)"
  ```

---

### Task 6: `lib/persistence.js` — File System Access API wrapper (FR-1.1–1.4)

jsdom implements none of the File System Access API, so this is tested entirely against hand-built fakes of `FileSystemFileHandle` / `FileSystemWritableFileStream` — the same approach the design doc (§8) calls for. The real round-trip is exercised only in Phase G's manual-verification pass.

**Files:**
- Create: `src/lib/persistence.js`
- Test: `src/lib/persistence.test.js`

- [ ] **Step 1: Write the failing test** — `src/lib/persistence.test.js`
  ```js
  import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
  import { write, createNewFile, openExistingFile } from './persistence.js'

  function fakeWritable() {
    return {
      chunks: [],
      closed: false,
      async write(chunk) { this.chunks.push(chunk) },
      async close() { this.closed = true },
    }
  }

  function fakeFileHandle({ contents } = {}) {
    const writable = fakeWritable()
    return {
      writable,
      async createWritable() { return writable },
      async getFile() { return { async text() { return contents } } },
    }
  }

  describe('write', () => {
    it('serializes with 2-space indentation, writes once, and closes the stream (FR-1.3, FR-1.4)', async () => {
      const handle = fakeFileHandle()
      const data = { tasks: [], sessions: [] }

      await write(handle, data)

      expect(handle.writable.chunks).toEqual([JSON.stringify(data, null, 2)])
      expect(handle.writable.closed).toBe(true)
    })
  })

  describe('createNewFile', () => {
    beforeEach(() => { window.showSaveFilePicker = vi.fn() })
    afterEach(() => { delete window.showSaveFilePicker })

    it('opens the save picker, writes an empty initial state, returns handle + data (FR-1.1)', async () => {
      const handle = fakeFileHandle()
      window.showSaveFilePicker.mockResolvedValue(handle)

      const result = await createNewFile()

      expect(window.showSaveFilePicker).toHaveBeenCalled()
      expect(result.handle).toBe(handle)
      expect(result.data).toEqual({ tasks: [], sessions: [] })
      expect(handle.writable.chunks).toEqual([
        JSON.stringify({ tasks: [], sessions: [] }, null, 2),
      ])
    })
  })

  describe('openExistingFile', () => {
    beforeEach(() => { window.showOpenFilePicker = vi.fn() })
    afterEach(() => { delete window.showOpenFilePicker })

    it('opens the open picker, reads and parses the file, returns handle + data (FR-1.2)', async () => {
      const stored = { tasks: [{ id: '1', text: 'Buy milk' }], sessions: [] }
      const handle = fakeFileHandle({ contents: JSON.stringify(stored, null, 2) })
      window.showOpenFilePicker.mockResolvedValue([handle])

      const result = await openExistingFile()

      expect(window.showOpenFilePicker).toHaveBeenCalled()
      expect(result.handle).toBe(handle)
      expect(result.data).toEqual(stored)
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/lib/persistence.test.js
  ```
  Expected: fails — module not found.

- [ ] **Step 3: Implement** — `src/lib/persistence.js`
  ```js
  import { createInitialState } from './schema.js'

  const PICKER_OPTIONS = {
    types: [{ description: 'Eisenhower Matrix state', accept: { 'application/json': ['.json'] } }],
  }

  export async function write(handle, data) {
    const writable = await handle.createWritable()
    await writable.write(JSON.stringify(data, null, 2))
    await writable.close()
  }

  export async function createNewFile() {
    const handle = await window.showSaveFilePicker(PICKER_OPTIONS)
    const data = createInitialState()
    await write(handle, data)
    return { handle, data }
  }

  export async function openExistingFile() {
    const [handle] = await window.showOpenFilePicker(PICKER_OPTIONS)
    const file = await handle.getFile()
    const data = JSON.parse(await file.text())
    return { handle, data }
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/lib/persistence.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  3 passed (3)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/lib/persistence.js src/lib/persistence.test.js
  git commit -m "Add File System Access API persistence wrapper (lib/persistence)"
  ```

---

## Phase B — State

State lives in one place: a pure reducer (`appReducer.js`), a set of trivial action-object builders (`actions.js`), and a Context provider (`AppStateContext.jsx`) that wraps `dispatch` so any action touching `tasks` or `sessions` persists to disk before the UI ever sees the new state (design doc §5). The reducer is built up slice by slice — each task below adds a cohesive group of action types to the *same* `appReducer.js` / `appReducer.test.js` pair and commits independently, rather than landing one enormous switch statement at once.

Every action in this app is a plain object `{ type, ...payload }` — nothing here is a thunk or async action. `dispatchWithPersistence` (Task 13) is the *only* place `await` enters the picture, and it stays out of the reducer entirely: actions that need non-deterministic inputs (`START_SESSION`'s drawn batch, `END_SESSION`'s date) receive them already computed in the action payload, exactly like `lib/sampling.drawBatch` takes an injectable `rng`. That's what keeps `(state, action) => state` perfectly pure and the tests free of fakes/mocks/timers.

### Task 7: `state/appReducer.js` — file lifecycle, navigation & errors

Establishes the reducer module and its switch-statement shape with the four simplest, most mechanical transitions, plus the `default` branch every other task will rely on.

**Files:**
- Create: `src/state/appReducer.js`, `src/state/appReducer.test.js`

- [ ] **Step 1: Write the failing test** — `src/state/appReducer.test.js`
  ```js
  import { describe, it, expect } from 'vitest'
  import { appReducer } from './appReducer.js'
  import { createInitialState } from '../lib/schema.js'

  const baseState = {
    ...createInitialState(),
    fileHandle: null,
    view: 'gate',
    pick: null,
    matrixFilter: 'placed',
    error: null,
  }

  describe('appReducer', () => {
    describe('OPEN_FILE', () => {
      it('stores the handle and loaded data, and moves to the home view (FR-1.1, FR-1.2, FR-1.5)', () => {
        const handle = { name: 'tasks.json' }
        const tasks = [{ id: '1', text: 'Buy milk' }]
        const sessions = [{ date: '2026-06-01', batches_completed: 3 }]

        const next = appReducer(baseState, { type: 'OPEN_FILE', handle, tasks, sessions })

        expect(next.fileHandle).toBe(handle)
        expect(next.tasks).toBe(tasks)
        expect(next.sessions).toBe(sessions)
        expect(next.view).toBe('home')
      })
    })

    describe('SET_VIEW', () => {
      it('switches the active view and leaves everything else untouched', () => {
        const state = { ...baseState, view: 'home', matrixFilter: 'all' }

        const next = appReducer(state, { type: 'SET_VIEW', view: 'matrix' })

        expect(next.view).toBe('matrix')
        expect(next.matrixFilter).toBe('all')
      })
    })

    describe('ERROR', () => {
      it('stores a scoped error message (NFR-2)', () => {
        const next = appReducer(baseState, {
          type: 'ERROR',
          scope: 'persistence',
          message: 'Could not write to disk',
        })

        expect(next.error).toEqual({ scope: 'persistence', message: 'Could not write to disk' })
      })
    })

    describe('CLEAR_ERROR', () => {
      it('discards the current error without touching anything else', () => {
        const state = { ...baseState, view: 'home', error: { scope: 'persistence', message: 'boom' } }

        const next = appReducer(state, { type: 'CLEAR_ERROR' })

        expect(next.error).toBe(null)
        expect(next.view).toBe('home')
      })
    })

    describe('an unrecognized action', () => {
      it('returns the exact same state reference (default branch)', () => {
        const next = appReducer(baseState, { type: 'NOT_A_REAL_ACTION' })

        expect(next).toBe(baseState)
      })
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: fails — `src/state/appReducer.js` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/state/appReducer.js`
  ```js
  export function appReducer(state, action) {
    switch (action.type) {
      case 'OPEN_FILE':
        return {
          ...state,
          fileHandle: action.handle,
          tasks: action.tasks,
          sessions: action.sessions,
          view: 'home',
        }

      case 'SET_VIEW':
        return { ...state, view: action.view }

      case 'ERROR':
        return { ...state, error: { scope: action.scope, message: action.message } }

      case 'CLEAR_ERROR':
        return { ...state, error: null }

      default:
        return state
    }
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  5 passed (5)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/state/appReducer.js src/state/appReducer.test.js
  git commit -m "Add appReducer: file lifecycle, navigation and error actions"
  ```

### Task 8: `appReducer` — import and matrix-view task actions

Adds four more cases to the same switch statement: appending parsed imports, the matrix's placed/all toggle, and the two soft-exit actions shared by every task card on the matrix (FR-4.6). All four are small, independent array transforms — a natural single bite.

**Files:**
- Modify: `src/state/appReducer.js`, `src/state/appReducer.test.js`

- [ ] **Step 1: Write the failing test** — append these four `describe` blocks inside the existing `describe('appReducer', ...)` in `src/state/appReducer.test.js`, after `CLEAR_ERROR` and before `an unrecognized action`:
  ```js
    describe('IMPORT_TASKS', () => {
      it('appends the new tasks after any existing ones, without deduplicating (FR-2.5)', () => {
        const existing = { id: '1', text: 'Existing task' }
        const incoming = [{ id: '2', text: 'New one' }, { id: '3', text: 'Existing task' }]
        const state = { ...baseState, tasks: [existing] }

        const next = appReducer(state, { type: 'IMPORT_TASKS', tasks: incoming })

        expect(next.tasks).toEqual([existing, ...incoming])
      })
    })

    describe('SET_MATRIX_FILTER', () => {
      it('switches between "placed" and "all" (FR-4.4)', () => {
        const next = appReducer(
          { ...baseState, matrixFilter: 'placed' },
          { type: 'SET_MATRIX_FILTER', filter: 'all' }
        )

        expect(next.matrixFilter).toBe('all')
      })
    })

    describe('COMPLETE_TASK', () => {
      it('flags the matching task completed and leaves the rest alone (FR-4.6)', () => {
        const state = {
          ...baseState,
          tasks: [
            { id: '1', text: 'Keep going', completed: false, deleted: false },
            { id: '2', text: 'All done', completed: false, deleted: false },
          ],
        }

        const next = appReducer(state, { type: 'COMPLETE_TASK', taskId: '2' })

        expect(next.tasks[0]).toBe(state.tasks[0])
        expect(next.tasks[1]).toEqual({ id: '2', text: 'All done', completed: true, deleted: false })
      })
    })

    describe('DELETE_TASK', () => {
      it('flags the matching task deleted and leaves the rest alone (FR-4.6)', () => {
        const state = {
          ...baseState,
          tasks: [
            { id: '1', text: 'Stays', completed: false, deleted: false },
            { id: '2', text: 'Goes', completed: false, deleted: false },
          ],
        }

        const next = appReducer(state, { type: 'DELETE_TASK', taskId: '2' })

        expect(next.tasks[0]).toBe(state.tasks[0])
        expect(next.tasks[1]).toEqual({ id: '2', text: 'Goes', completed: false, deleted: true })
      })
    })

  ```
  *(These four are siblings of `OPEN_FILE` / `SET_VIEW` / etc. — same nesting level, not nested inside one another.)*

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: 4 new failures — `IMPORT_TASKS` / `SET_MATRIX_FILTER` / `COMPLETE_TASK` / `DELETE_TASK` all fall through to `default` and return the input state, so `next.tasks` / `next.matrixFilter` don't match what the tests expect.

- [ ] **Step 3: Implement** — add four cases to the switch in `src/state/appReducer.js`, directly above `default`:
  ```js
      case 'IMPORT_TASKS':
        return { ...state, tasks: [...state.tasks, ...action.tasks] }

      case 'SET_MATRIX_FILTER':
        return { ...state, matrixFilter: action.filter }

      case 'COMPLETE_TASK':
        return {
          ...state,
          tasks: state.tasks.map((task) =>
            task.id === action.taskId ? { ...task, completed: true } : task
          ),
        }

      case 'DELETE_TASK':
        return {
          ...state,
          tasks: state.tasks.map((task) =>
            task.id === action.taskId ? { ...task, deleted: true } : task
          ),
        }

  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  9 passed (9)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/state/appReducer.js src/state/appReducer.test.js
  git commit -m "Add import and matrix-view task actions to appReducer"
  ```

### Task 9: `appReducer` — starting and ending a pick session

`START_SESSION` and `END_SESSION` are the bookends of a session. Both receive their one non-deterministic input pre-computed in the action payload — `batch` (already drawn by `lib/sampling.drawBatch` against the current active pool, or `null` if the FR-3.3 floor isn't met) and `date` (today's ISO date string). That is what keeps `Math.random` and `Date` completely out of the reducer — see Task 12 for exactly where those values get computed before dispatch.

**Files:**
- Modify: `src/state/appReducer.js`, `src/state/appReducer.test.js`

- [ ] **Step 1: Write the failing test** — append inside `describe('appReducer', ...)`, after the `DELETE_TASK` block and before `an unrecognized action`:
  ```js
    describe('START_SESSION', () => {
      it('initializes a fresh pick session with the given batch and switches to the pick view (FR-3.1)', () => {
        const state = { ...baseState, view: 'home', error: { scope: 'session', message: 'stale' } }

        const next = appReducer(state, { type: 'START_SESSION', batch: ['t1', 't2', 't3', 't4'] })

        expect(next.view).toBe('pick')
        expect(next.error).toBe(null)
        expect(next.pick).toEqual({
          batch: ['t1', 't2', 't3', 't4'],
          assignments: { q1: null, q2: null, q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        })
      })

      it('surfaces an error and stays on the current view when fewer than 4 active tasks exist (FR-3.3)', () => {
        const state = { ...baseState, view: 'home' }

        const next = appReducer(state, { type: 'START_SESSION', batch: null })

        expect(next.view).toBe('home')
        expect(next.pick).toBe(null)
        expect(next.error).toEqual({
          scope: 'session',
          message: 'At least 4 active tasks are required to run a session.',
        })
      })
    })

    describe('END_SESSION', () => {
      it('appends a session record built from batchesThisSession, discards pick, and returns home (FR-3.11)', () => {
        const state = {
          ...baseState,
          view: 'pick',
          sessions: [{ date: '2026-06-01', batches_completed: 3 }],
          pick: {
            batch: ['t1'],
            assignments: { q1: 't1', q2: null, q3: null, q4: null },
            batchNumber: 5,
            batchesThisSession: 4,
          },
        }

        const next = appReducer(state, { type: 'END_SESSION', date: '2026-06-08' })

        expect(next.view).toBe('home')
        expect(next.pick).toBe(null)
        expect(next.sessions).toEqual([
          { date: '2026-06-01', batches_completed: 3 },
          { date: '2026-06-08', batches_completed: 4 },
        ])
      })
    })

  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: 3 new failures — both `START_SESSION` cases and `END_SESSION` fall through to `default`.

- [ ] **Step 3: Implement** — add two cases above `default`:
  ```js
      case 'START_SESSION':
        if (action.batch === null) {
          return {
            ...state,
            error: {
              scope: 'session',
              message: 'At least 4 active tasks are required to run a session.',
            },
          }
        }
        return {
          ...state,
          view: 'pick',
          error: null,
          pick: {
            batch: action.batch,
            assignments: { q1: null, q2: null, q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

      case 'END_SESSION':
        return {
          ...state,
          view: 'home',
          pick: null,
          sessions: [
            ...state.sessions,
            { date: action.date, batches_completed: state.pick.batchesThisSession },
          ],
        }

  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  12 passed (12)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/state/appReducer.js src/state/appReducer.test.js
  git commit -m "Add session start/end actions to appReducer"
  ```

### Task 10: `appReducer` — assigning, unassigning and deleting within a batch

The trickiest slice: this is the chosen tray/quadrant interaction model from design doc §4 (PickSession) made concrete. Introduces two small helpers — `assignmentFor` (which quadrant, if any, holds this task?) and `clearAssignment` (return a copy of `assignments` with this task's slot freed, or the *same* object if it had none) — that this task and Task 11 both lean on.

**Files:**
- Modify: `src/state/appReducer.js`, `src/state/appReducer.test.js`

- [ ] **Step 1: Write the failing test** — append inside `describe('appReducer', ...)`, after `END_SESSION` and before `an unrecognized action`:
  ```js
    describe('ASSIGN_TO_QUADRANT', () => {
      it('places an unassigned task into an empty quadrant slot (FR-3.4)', () => {
        const state = {
          ...baseState,
          pick: {
            batch: ['t1', 't2'],
            assignments: { q1: null, q2: null, q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

        const next = appReducer(state, { type: 'ASSIGN_TO_QUADRANT', taskId: 't1', quadrant: 'q2' })

        expect(next.pick.assignments).toEqual({ q1: null, q2: 't1', q3: null, q4: null })
      })

      it('rejects the drop when the target quadrant is already occupied (FR-3.5)', () => {
        const state = {
          ...baseState,
          pick: {
            batch: ['t1', 't2'],
            assignments: { q1: 't2', q2: null, q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

        const next = appReducer(state, { type: 'ASSIGN_TO_QUADRANT', taskId: 't1', quadrant: 'q1' })

        expect(next.pick.assignments).toEqual({ q1: 't2', q2: null, q3: null, q4: null })
      })

      it('moves an already-placed task directly to a different empty quadrant (FR-3.6 reassign)', () => {
        const state = {
          ...baseState,
          pick: {
            batch: ['t1', 't2'],
            assignments: { q1: 't1', q2: null, q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

        const next = appReducer(state, { type: 'ASSIGN_TO_QUADRANT', taskId: 't1', quadrant: 'q3' })

        expect(next.pick.assignments).toEqual({ q1: null, q2: null, q3: 't1', q4: null })
      })
    })

    describe('UNASSIGN_FROM_QUADRANT', () => {
      it('clears a quadrant slot, returning that task to the unassigned tray (FR-3.6 unassign)', () => {
        const state = {
          ...baseState,
          pick: {
            batch: ['t1', 't2'],
            assignments: { q1: 't1', q2: 't2', q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

        const next = appReducer(state, { type: 'UNASSIGN_FROM_QUADRANT', quadrant: 'q1' })

        expect(next.pick.assignments).toEqual({ q1: null, q2: 't2', q3: null, q4: null })
      })
    })

    describe('DELETE_TASK_IN_BATCH', () => {
      it('flags the task deleted, drops it from the batch, and frees the quadrant it held (FR-3.7, design §7 ambiguity 2)', () => {
        const state = {
          ...baseState,
          tasks: [
            { id: 't1', text: 'Keep', deleted: false },
            { id: 't2', text: 'Remove me', deleted: false },
          ],
          pick: {
            batch: ['t1', 't2'],
            assignments: { q1: 't2', q2: null, q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

        const next = appReducer(state, { type: 'DELETE_TASK_IN_BATCH', taskId: 't2' })

        expect(next.tasks[1]).toEqual({ id: 't2', text: 'Remove me', deleted: true })
        expect(next.pick.batch).toEqual(['t1'])
        expect(next.pick.assignments).toEqual({ q1: null, q2: null, q3: null, q4: null })
      })

      it('removes an unassigned task from the batch without disturbing other slots', () => {
        const state = {
          ...baseState,
          tasks: [
            { id: 't1', text: 'Placed', deleted: false },
            { id: 't2', text: 'Unplaced, going away', deleted: false },
          ],
          pick: {
            batch: ['t1', 't2'],
            assignments: { q1: 't1', q2: null, q3: null, q4: null },
            batchNumber: 1,
            batchesThisSession: 0,
          },
        }

        const next = appReducer(state, { type: 'DELETE_TASK_IN_BATCH', taskId: 't2' })

        expect(next.pick.batch).toEqual(['t1'])
        expect(next.pick.assignments).toEqual({ q1: 't1', q2: null, q3: null, q4: null })
      })
    })

  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: 6 new failures — all three action types fall through to `default` and return the input state, so none of the `assignments` / `batch` / `tasks` expectations match.

- [ ] **Step 3: Implement** — add three cases above `default`, and the two helper functions below `appReducer`:
  ```js
      case 'ASSIGN_TO_QUADRANT': {
        const { taskId, quadrant } = action
        if (state.pick.assignments[quadrant] !== null) return state
        return {
          ...state,
          pick: {
            ...state.pick,
            assignments: { ...clearAssignment(state.pick.assignments, taskId), [quadrant]: taskId },
          },
        }
      }

      case 'UNASSIGN_FROM_QUADRANT':
        return {
          ...state,
          pick: {
            ...state.pick,
            assignments: { ...state.pick.assignments, [action.quadrant]: null },
          },
        }

      case 'DELETE_TASK_IN_BATCH':
        return {
          ...state,
          tasks: state.tasks.map((task) =>
            task.id === action.taskId ? { ...task, deleted: true } : task
          ),
          pick: {
            ...state.pick,
            batch: state.pick.batch.filter((id) => id !== action.taskId),
            assignments: clearAssignment(state.pick.assignments, action.taskId),
          },
        }

  ```
  then, below the closing brace of `appReducer`:
  ```js
  function assignmentFor(assignments, taskId) {
    return Object.keys(assignments).find((quadrant) => assignments[quadrant] === taskId) ?? null
  }

  function clearAssignment(assignments, taskId) {
    const quadrant = assignmentFor(assignments, taskId)
    return quadrant === null ? assignments : { ...assignments, [quadrant]: null }
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  18 passed (18)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/state/appReducer.js src/state/appReducer.test.js
  git commit -m "Add quadrant assignment and in-batch deletion actions to appReducer"
  ```

### Task 11: `appReducer` — submitting a batch (FR-3.9, the floor recheck, and ending on empty)

The most consequential single action in the app: it tallies votes, decides whether the session continues or ends, and — per design doc §7 ambiguity 1 — must *not* blur the line between "the session ended because the user chose to" (`END_SESSION`, appends a `sessions[]` record) and "the session ended because the pool ran dry" (`SUBMIT_BATCH` with `nextBatch: null`, which surfaces the FR-3.3 error but records nothing — exactly like a crash would lose that history line). Reuses `assignmentFor` from Task 10; no new helpers.

Like `START_SESSION`, this action receives its next batch pre-drawn (or `null`) in the payload — see Task 12.

**Files:**
- Modify: `src/state/appReducer.js`, `src/state/appReducer.test.js`

- [ ] **Step 1: Write the failing test** — append inside `describe('appReducer', ...)`, after `DELETE_TASK_IN_BATCH` and before `an unrecognized action`:
  ```js
    describe('SUBMIT_BATCH', () => {
      const sessionState = (overrides = {}) => ({
        ...baseState,
        tasks: [
          { id: 't1', text: 'A', appearances: 2, votes: { q1: 1, q2: 1, q3: 0, q4: 0 } },
          { id: 't2', text: 'B', appearances: 0, votes: { q1: 0, q2: 0, q3: 0, q4: 0 } },
          { id: 't3', text: 'C', appearances: 5, votes: { q1: 0, q2: 0, q3: 5, q4: 0 } },
        ],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: 't1', q2: 't2', q3: null, q4: null },
          batchNumber: 3,
          batchesThisSession: 2,
        },
        ...overrides,
      })

      it('tallies appearances and the assigned quadrant vote for every placed task, leaving others untouched (FR-3.9)', () => {
        const state = sessionState()

        const next = appReducer(state, { type: 'SUBMIT_BATCH', nextBatch: ['t1', 't2', 't3', 't1'] })

        expect(next.tasks[0]).toEqual({ id: 't1', text: 'A', appearances: 3, votes: { q1: 2, q2: 1, q3: 0, q4: 0 } })
        expect(next.tasks[1]).toEqual({ id: 't2', text: 'B', appearances: 1, votes: { q1: 0, q2: 1, q3: 0, q4: 0 } })
        expect(next.tasks[2]).toBe(state.tasks[2])
      })

      it('advances to the freshly-drawn batch with empty assignments and incremented counters (FR-3.1, FR-3.9)', () => {
        const state = sessionState()

        const next = appReducer(state, { type: 'SUBMIT_BATCH', nextBatch: ['t3', 't1', 't2', 't1'] })

        expect(next.pick).toEqual({
          batch: ['t3', 't1', 't2', 't1'],
          assignments: { q1: null, q2: null, q3: null, q4: null },
          batchNumber: 4,
          batchesThisSession: 3,
        })
      })

      it('tallies the final batch, then ends the session with the FR-3.3 floor error once the pool runs dry (design §7 ambiguity 3)', () => {
        const state = sessionState()

        const next = appReducer(state, { type: 'SUBMIT_BATCH', nextBatch: null })

        expect(next.view).toBe('home')
        expect(next.pick).toBe(null)
        expect(next.error).toEqual({
          scope: 'session',
          message: 'At least 4 active tasks are required to run a session.',
        })
        expect(next.tasks[0].appearances).toBe(3)
        expect(next.tasks[1].appearances).toBe(1)
      })

      it('does NOT append a session record when auto-ending on a floor breach — only an explicit END_SESSION does (design §7 ambiguity 1)', () => {
        const state = sessionState({ sessions: [{ date: '2026-06-01', batches_completed: 7 }] })

        const next = appReducer(state, { type: 'SUBMIT_BATCH', nextBatch: null })

        expect(next.sessions).toEqual([{ date: '2026-06-01', batches_completed: 7 }])
      })
    })

  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: 4 new failures — `SUBMIT_BATCH` falls through to `default`, so neither the vote tally nor the continue/end branching happens.

- [ ] **Step 3: Implement** — add one case above `default` (it's the last case before it):
  ```js
      case 'SUBMIT_BATCH': {
        const { assignments, batchNumber, batchesThisSession } = state.pick
        const tasks = state.tasks.map((task) => {
          const quadrant = assignmentFor(assignments, task.id)
          if (quadrant === null) return task
          return {
            ...task,
            appearances: task.appearances + 1,
            votes: { ...task.votes, [quadrant]: task.votes[quadrant] + 1 },
          }
        })

        if (action.nextBatch === null) {
          return {
            ...state,
            tasks,
            view: 'home',
            pick: null,
            error: {
              scope: 'session',
              message: 'At least 4 active tasks are required to run a session.',
            },
          }
        }

        return {
          ...state,
          tasks,
          pick: {
            batch: action.nextBatch,
            assignments: { q1: null, q2: null, q3: null, q4: null },
            batchNumber: batchNumber + 1,
            batchesThisSession: batchesThisSession + 1,
          },
        }
      }

  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  22 passed (22)`. All of Phase B's reducer slices are now green in one file — this is the last appReducer task.

- [ ] **Step 5: Commit**
  ```bash
  git add src/state/appReducer.js src/state/appReducer.test.js
  git commit -m "Add batch submission: vote tally, floor recheck, continue-or-end-session"
  ```

### Task 12: `state/actions.js` — action-creator functions

**No test file.** Every export here is a one-line pass-through `(...args) => ({ type, ...fields })`. The 22 reducer tests across Tasks 7–11 already pin down the exact shape each action type must have; asserting that, say, `setView('home')` returns `{ type: 'SET_VIEW', view: 'home' }` would test object-literal syntax, not behavior — the same reasoning the plan's intro gives for skipping tests on purely-presentational components.

Worth noting explicitly: `importTasks` and `endSession` look like they might need impure inputs (`crypto.randomUUID` via `createTask`, "today's date"). They don't — *callers* compute those values (already-built task objects, an ISO date string) and simply pass them through, exactly like `startSession` and `submitBatch` receive a pre-drawn batch from `lib/sampling.drawBatch`. Concretely: `ImportPanel` (Phase D) will call `actions.importTasks(parsedLines.map(createTask))`, and `Nav` (Phase C) — the only place `END_SESSION` is dispatched — will call `actions.endSession(new Date().toISOString().slice(0, 10))`. This is what keeps every single one of these creators — and the reducer behind them — free of hidden non-determinism. See Task 9's note and design doc §5.

**Files:**
- Create: `src/state/actions.js`

- [ ] **Step 1: Create `src/state/actions.js`**
  ```js
  export const openFile = (handle, tasks, sessions) => ({ type: 'OPEN_FILE', handle, tasks, sessions })

  export const setView = (view) => ({ type: 'SET_VIEW', view })

  export const reportError = (scope, message) => ({ type: 'ERROR', scope, message })

  export const clearError = () => ({ type: 'CLEAR_ERROR' })

  export const importTasks = (tasks) => ({ type: 'IMPORT_TASKS', tasks })

  export const setMatrixFilter = (filter) => ({ type: 'SET_MATRIX_FILTER', filter })

  export const completeTask = (taskId) => ({ type: 'COMPLETE_TASK', taskId })

  export const deleteTask = (taskId) => ({ type: 'DELETE_TASK', taskId })

  export const startSession = (batch) => ({ type: 'START_SESSION', batch })

  export const endSession = (date) => ({ type: 'END_SESSION', date })

  export const assignToQuadrant = (taskId, quadrant) => ({ type: 'ASSIGN_TO_QUADRANT', taskId, quadrant })

  export const unassignFromQuadrant = (quadrant) => ({ type: 'UNASSIGN_FROM_QUADRANT', quadrant })

  export const deleteTaskInBatch = (taskId) => ({ type: 'DELETE_TASK_IN_BATCH', taskId })

  export const submitBatch = (nextBatch) => ({ type: 'SUBMIT_BATCH', nextBatch })
  ```

- [ ] **Step 2: Sanity-check against the reducer's expectations**
  ```bash
  npx vitest run src/state/appReducer.test.js
  ```
  Expected: still `Tests  22 passed (22)` — this task adds no new behavior, so nothing should change. (The point of running it here is to catch a typo'd `type` string — there are fourteen of these creators — before it silently propagates into a dozen later component tasks that import and call them.)

- [ ] **Step 3: Commit**
  ```bash
  git add src/state/actions.js
  git commit -m "Add action-creator functions for every appReducer action type"
  ```

### Task 13: `state/AppStateContext.jsx` — Context, `useAppState`, and the persist-before-commit dispatch wrapper

This is where NFR-2 ("never silently lose more than the in-progress batch") becomes a structural guarantee instead of a convention every component has to remember (design doc §5). `dispatchWithPersistence` checks whether an action's `type` mutates `tasks`/`sessions`; if it does, it computes the *intended* next state, `await`s `persistence.write`, and only *then* lets the real `dispatch` run — so a failed write can never reach the screen disguised as a successful one. Everything else (`SET_VIEW`, `pick`/`matrixFilter` changes, `ERROR`/`CLEAR_ERROR`) dispatches straight through with no I/O.

A `stateRef` mirrors the latest render's `state` (assigned during render, not in an effect, so it's never one tick stale by the time an event handler fires) — this is what lets the wrapper read the current `fileHandle` and compute `next` correctly even though `dispatchWithPersistence` is async and `state` could otherwise be a stale closure by the time `write` resolves.

**Files:**
- Create: `src/state/AppStateContext.jsx`, `src/state/AppStateContext.test.jsx`

- [ ] **Step 1: Write the failing test** — `src/state/AppStateContext.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { act, renderHook } from '@testing-library/react'
  import { AppStateProvider, useAppState } from './AppStateContext.jsx'
  import * as actions from './actions.js'
  import * as persistence from '../lib/persistence.js'

  vi.mock('../lib/persistence.js', () => ({ write: vi.fn() }))

  function wrapper({ children }) {
    return <AppStateProvider>{children}</AppStateProvider>
  }

  const handle = { name: 'tasks.json' }
  const task = {
    id: 't1',
    text: 'Buy milk',
    appearances: 0,
    votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
    deleted: false,
    completed: false,
  }

  beforeEach(() => {
    persistence.write.mockReset()
    persistence.write.mockResolvedValue(undefined)
  })

  describe('useAppState', () => {
    it('throws when called outside an AppStateProvider', () => {
      expect(() => renderHook(() => useAppState())).toThrow(/AppStateProvider/)
    })
  })

  describe('AppStateProvider', () => {
    it('dispatches view-only actions immediately, without writing to disk', () => {
      const { result } = renderHook(() => useAppState(), { wrapper })

      act(() => {
        result.current.dispatch(actions.setView('matrix'))
      })

      expect(result.current.state.view).toBe('matrix')
      expect(persistence.write).not.toHaveBeenCalled()
    })

    it('writes to disk before committing an action that mutates tasks or sessions (NFR-2)', async () => {
      const { result } = renderHook(() => useAppState(), { wrapper })

      act(() => {
        result.current.dispatch(actions.openFile(handle, [], []))
      })

      await act(async () => {
        await result.current.dispatch(actions.importTasks([task]))
      })

      expect(persistence.write).toHaveBeenCalledWith(handle, { tasks: [task], sessions: [] })
      expect(result.current.state.tasks).toEqual([task])
    })

    it('reports a persistence error and leaves tasks uncommitted when the write rejects (NFR-2)', async () => {
      persistence.write.mockRejectedValue(new Error('disk is full'))
      const { result } = renderHook(() => useAppState(), { wrapper })

      act(() => {
        result.current.dispatch(actions.openFile(handle, [], []))
      })

      await act(async () => {
        await result.current.dispatch(actions.importTasks([task]))
      })

      expect(result.current.state.tasks).toEqual([])
      expect(result.current.state.error).toEqual({ scope: 'persistence', message: 'disk is full' })
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/state/AppStateContext.test.jsx
  ```
  Expected: fails — `src/state/AppStateContext.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/state/AppStateContext.jsx`
  ```jsx
  import { createContext, useContext, useReducer, useRef } from 'react'
  import { appReducer } from './appReducer.js'
  import * as actions from './actions.js'
  import { createInitialState } from '../lib/schema.js'
  import { write } from '../lib/persistence.js'

  const initialState = {
    ...createInitialState(),
    fileHandle: null,
    view: 'gate',
    pick: null,
    matrixFilter: 'placed',
    error: null,
  }

  const PERSISTED_ACTION_TYPES = new Set([
    'IMPORT_TASKS',
    'DELETE_TASK_IN_BATCH',
    'SUBMIT_BATCH',
    'END_SESSION',
    'COMPLETE_TASK',
    'DELETE_TASK',
  ])

  const AppStateContext = createContext(null)

  export function AppStateProvider({ children }) {
    const [state, dispatch] = useReducer(appReducer, initialState)

    const stateRef = useRef(state)
    stateRef.current = state

    async function dispatchWithPersistence(action) {
      if (!PERSISTED_ACTION_TYPES.has(action.type)) {
        dispatch(action)
        return
      }

      const current = stateRef.current
      const next = appReducer(current, action)

      try {
        await write(current.fileHandle, { tasks: next.tasks, sessions: next.sessions })
        dispatch(action)
      } catch (err) {
        dispatch(actions.reportError('persistence', err.message))
      }
    }

    return (
      <AppStateContext.Provider value={{ state, dispatch: dispatchWithPersistence }}>
        {children}
      </AppStateContext.Provider>
    )
  }

  export function useAppState() {
    const context = useContext(AppStateContext)
    if (context === null) {
      throw new Error('useAppState must be used within an AppStateProvider')
    }
    return context
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/state/AppStateContext.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/state/AppStateContext.jsx src/state/AppStateContext.test.jsx
  git commit -m "Add AppStateContext: provider, useAppState hook, persist-before-commit dispatch"
  ```

---

## Phase C — Shell & gate

From here on, almost everything is a component. The order is deliberate: design tokens first (so every component written afterward can lean on `var(--color-*)` / `var(--font-*)` from day one instead of hard-coding values that get refactored later), then the two small shared shell pieces (`Banner`, `Nav`), and finally `FileGate`, the one view reachable with no file open (FR-1.5). `App.jsx` itself — the real view router that replaces Task 0's placeholder — waits for Phase G, once every view it routes between actually exists; see Task 0's placeholder note for why building it any earlier would leave `npm run build` broken for several phases running.

None of these four tasks touch `appReducer` / `actions` / `AppStateContext` — Phase B is complete and frozen from here on; everything in Phases C–F is presentation and wiring on top of it.

### Task 14: `styles/tokens.css` — design tokens (warm-paper palette & monospace type scale)

**No test** — this is a pure CSS custom-properties file; there's no behavior to assert, only values to declare. (Exact tone matched to the wireframe's warm-paper, monospace aesthetic — implementers should feel free to nudge specific hex values to taste during manual polish; the *names* below are what the rest of the plan's CSS Modules rely on, and those are fixed.)

**Files:**
- Create: `src/styles/tokens.css`
- Modify: `src/styles/global.css`

- [ ] **Step 1: Create `src/styles/tokens.css`**
  ```css
  :root {
    /* Warm-paper surfaces & ink */
    --color-paper: #f3ede1;
    --color-surface: #fffcf5;
    --color-ink: #2b2620;
    --color-ink-muted: #6e6557;
    --color-border: #d9cfbd;

    /* Quadrant accents — q1 Do First, q2 Schedule, q3 Delegate, q4 Eliminate */
    --color-q1: #b6492f;
    --color-q2: #2f6f5e;
    --color-q3: #3a5a8c;
    --color-q4: #80715f;

    /* Status */
    --color-error: #a4292a;
    --color-error-bg: #f6e4e2;

    /* Type — system monospace stack only; no network font loads (NFR-5) */
    --font-mono: ui-monospace, 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
    --font-size-sm: 0.8125rem;
    --font-size-base: 1rem;
    --font-size-lg: 1.25rem;
    --font-size-xl: 1.75rem;

    /* Spacing & shape */
    --space-xs: 0.25rem;
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 1.5rem;
    --radius: 0.375rem;
  }
  ```

- [ ] **Step 2: Modify `src/styles/global.css`** — pull tokens into the cascade and apply the base palette/type:
  ```css
  @import './tokens.css';

  *, *::before, *::after { box-sizing: border-box; }

  body {
    margin: 0;
    background: var(--color-paper);
    color: var(--color-ink);
    font-family: var(--font-mono);
    font-size: var(--font-size-base);
  }
  ```

- [ ] **Step 3: Verify it loads**
  ```bash
  npm run build
  ```
  Expected: `✓ built in <N>ms` — confirms the `@import` resolves and Vite's CSS pipeline accepts the custom properties (no runtime assertion is possible for "do the colors look warm-paper," which is exactly why this task has no test).

- [ ] **Step 4: Commit**
  ```bash
  git add src/styles/tokens.css src/styles/global.css
  git commit -m "Add design tokens: warm-paper palette and monospace type scale"
  ```

### Task 15: `components/shared/Banner.jsx` — error / informational banner

A small, deliberately prop-driven presentational component — `error` and `onDismiss` come in as props rather than `Banner` reading `useAppState()` itself, which is what makes it trivially testable in isolation (render it, no provider/mocking required) and reusable if the app ever needs a second kind of banner. `App` (Phase G) is what wires it to `state.error` and `actions.clearError`.

**Files:**
- Create: `src/components/shared/Banner.jsx`, `src/components/shared/Banner.module.css`, `src/components/shared/Banner.test.jsx`

- [ ] **Step 1: Write the failing test** — `src/components/shared/Banner.test.jsx`
  ```jsx
  import { describe, it, expect, vi } from 'vitest'
  import { render, screen } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { Banner } from './Banner.jsx'

  describe('Banner', () => {
    it('renders nothing when there is no error', () => {
      const { container } = render(<Banner error={null} onDismiss={() => {}} />)

      expect(container).toBeEmptyDOMElement()
    })

    it('shows the scope and message of the current error', () => {
      render(<Banner error={{ scope: 'persistence', message: 'Could not write to disk' }} onDismiss={() => {}} />)

      expect(screen.getByText('Could not write to disk')).toBeInTheDocument()
      expect(screen.getByText(/persistence/i)).toBeInTheDocument()
    })

    it('calls onDismiss when the dismiss button is clicked, without altering the error itself', async () => {
      const user = userEvent.setup()
      const onDismiss = vi.fn()
      render(<Banner error={{ scope: 'persistence', message: 'Could not write to disk' }} onDismiss={onDismiss} />)

      await user.click(screen.getByRole('button', { name: /dismiss/i }))

      expect(onDismiss).toHaveBeenCalledTimes(1)
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/shared/Banner.test.jsx
  ```
  Expected: fails — `./Banner.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/shared/Banner.jsx`
  ```jsx
  import styles from './Banner.module.css'

  export function Banner({ error, onDismiss }) {
    if (error === null) return null

    return (
      <div className={styles.banner} role="alert">
        <span className={styles.scope}>{error.scope}</span>
        <span className={styles.message}>{error.message}</span>
        <button type="button" className={styles.dismiss} onClick={onDismiss} aria-label="Dismiss">
          ×
        </button>
      </div>
    )
  }
  ```

  and `src/components/shared/Banner.module.css`
  ```css
  .banner {
    display: flex;
    align-items: center;
    gap: var(--space-sm);
    padding: var(--space-sm) var(--space-md);
    background: var(--color-error-bg);
    color: var(--color-error);
    border-bottom: 1px solid var(--color-error);
    font-size: var(--font-size-sm);
  }

  .scope {
    text-transform: uppercase;
    font-weight: 700;
    letter-spacing: 0.05em;
  }

  .message {
    flex: 1;
  }

  .dismiss {
    border: none;
    background: transparent;
    color: inherit;
    font-size: var(--font-size-lg);
    line-height: 1;
    cursor: pointer;
    padding: 0 var(--space-xs);
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/shared/Banner.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  3 passed (3)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/shared/Banner.jsx src/components/shared/Banner.module.css src/components/shared/Banner.test.jsx
  git commit -m "Add Banner: prop-driven error/info display with dismiss"
  ```

### Task 16: `components/Nav/Nav.jsx` — persistent navigation bar

Unlike `Banner`, `Nav` reads `useAppState()` directly — design doc §4 ("Nav / shared") describes it as the bar for "switching views *and* ending an in-progress session," and that second half only makes sense wired straight to `state.pick` / `dispatch`. The design doc doesn't fully spec what Nav shows *during* an active session, so this task makes one small, scoped, easily-revised UI call (in the spirit of design doc §7 ambiguity 4): while a session is running, Nav shows only the live "Batch N" indicator and an "End session" button — no Home/Import/Matrix links. That isn't just cosmetic — it makes "navigate to Matrix mid-session" structurally unreachable, so neither the reducer nor any view ever has to reason about a paused/backgrounded session (one that the PRD never describes existing).

**Files:**
- Create: `src/components/Nav/Nav.jsx`, `src/components/Nav/Nav.module.css`, `src/components/Nav/Nav.test.jsx`

- [ ] **Step 1: Write the failing test** — `src/components/Nav/Nav.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { Nav } from './Nav.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))

  function stubState(overrides = {}) {
    const dispatch = vi.fn()
    useAppState.mockReturnValue({ state: { view: 'home', pick: null, ...overrides }, dispatch })
    return dispatch
  }

  beforeEach(() => {
    useAppState.mockReset()
  })

  describe('Nav', () => {
    it('offers Home, Import and Matrix links when no session is active', () => {
      stubState()
      render(<Nav />)

      expect(screen.getByRole('button', { name: /home/i })).toBeInTheDocument()
      expect(screen.getByRole('button', { name: /import/i })).toBeInTheDocument()
      expect(screen.getByRole('button', { name: /matrix/i })).toBeInTheDocument()
      expect(screen.queryByRole('button', { name: /end session/i })).not.toBeInTheDocument()
    })

    it('dispatches SET_VIEW with the matching view name when a link is clicked', async () => {
      const dispatch = stubState()
      const user = userEvent.setup()
      render(<Nav />)

      await user.click(screen.getByRole('button', { name: /matrix/i }))

      expect(dispatch).toHaveBeenCalledWith(actions.setView('matrix'))
    })

    it('shows only the live batch indicator and End session while a session is active', () => {
      stubState({
        view: 'pick',
        pick: { batch: ['t1'], assignments: { q1: null, q2: null, q3: null, q4: null }, batchNumber: 7, batchesThisSession: 6 },
      })
      render(<Nav />)

      expect(screen.getByText(/batch 7/i)).toBeInTheDocument()
      expect(screen.getByRole('button', { name: /end session/i })).toBeInTheDocument()
      expect(screen.queryByRole('button', { name: /home/i })).not.toBeInTheDocument()
      expect(screen.queryByRole('button', { name: /matrix/i })).not.toBeInTheDocument()
    })

    it('dispatches END_SESSION with a YYYY-MM-DD date when "End session" is clicked (FR-3.11)', async () => {
      const dispatch = stubState({
        view: 'pick',
        pick: { batch: ['t1'], assignments: { q1: null, q2: null, q3: null, q4: null }, batchNumber: 1, batchesThisSession: 0 },
      })
      const user = userEvent.setup()
      render(<Nav />)

      await user.click(screen.getByRole('button', { name: /end session/i }))

      expect(dispatch).toHaveBeenCalledWith(actions.endSession(expect.stringMatching(/^\d{4}-\d{2}-\d{2}$/)))
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/Nav/Nav.test.jsx
  ```
  Expected: fails — `./Nav.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/Nav/Nav.jsx`
  ```jsx
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import styles from './Nav.module.css'

  const todayISODate = () => new Date().toISOString().slice(0, 10)

  export function Nav() {
    const { state, dispatch } = useAppState()

    if (state.pick !== null) {
      return (
        <nav className={styles.nav}>
          <span className={styles.batch}>Batch {state.pick.batchNumber}</span>
          <button type="button" onClick={() => dispatch(actions.endSession(todayISODate()))}>
            End session
          </button>
        </nav>
      )
    }

    return (
      <nav className={styles.nav}>
        <button type="button" onClick={() => dispatch(actions.setView('home'))}>Home</button>
        <button type="button" onClick={() => dispatch(actions.setView('import'))}>Import</button>
        <button type="button" onClick={() => dispatch(actions.setView('matrix'))}>Matrix</button>
      </nav>
    )
  }
  ```

  and `src/components/Nav/Nav.module.css`
  ```css
  .nav {
    display: flex;
    align-items: center;
    gap: var(--space-md);
    padding: var(--space-sm) var(--space-md);
    background: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
  }

  .nav button {
    font: inherit;
    color: inherit;
    background: transparent;
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-xs) var(--space-sm);
    cursor: pointer;
  }

  .batch {
    font-weight: 700;
    letter-spacing: 0.05em;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/Nav/Nav.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/Nav/Nav.jsx src/components/Nav/Nav.module.css src/components/Nav/Nav.test.jsx
  git commit -m "Add Nav: view switching and end-of-session control"
  ```

### Task 17: `components/FileGate/FileGate.jsx` — the only view reachable with no file open

The literal embodiment of FR-1.5 ("If no file handle is open, the app shall present only the new-file / open-file entry point"), NFR-1 (unsupported-browser messaging), and the design doc's "malformed file on open" error path (§6). Like `Nav`, it reads `useAppState()` directly (it's a view, and its entire job is producing the `OPEN_FILE` action). Three collaborators get mocked: `useAppState`, `lib/browserSupport.isSupported`, and `lib/persistence.{createNewFile,openExistingFile}`.

One small scoped call this task makes that the design doc doesn't spell out: cancelling the native file picker (`showOpenFilePicker`/`showSaveFilePicker` reject with a `DOMException` named `AbortError` when the user hits Esc/Cancel) is treated as a quiet no-op, *not* an error — surfacing a scary banner because someone changed their mind about which file to open would be a worse experience than the PRD's silence on the subject suggests it intends.

**Files:**
- Create: `src/components/FileGate/FileGate.jsx`, `src/components/FileGate/FileGate.module.css`, `src/components/FileGate/FileGate.test.jsx`

- [ ] **Step 1: Write the failing test** — `src/components/FileGate/FileGate.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { FileGate } from './FileGate.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { isSupported } from '../../lib/browserSupport.js'
  import { createNewFile, openExistingFile } from '../../lib/persistence.js'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))
  vi.mock('../../lib/browserSupport.js', () => ({ isSupported: vi.fn() }))
  vi.mock('../../lib/persistence.js', () => ({ createNewFile: vi.fn(), openExistingFile: vi.fn() }))

  const handle = { name: 'tasks.json' }

  function stubAppState() {
    const dispatch = vi.fn()
    useAppState.mockReturnValue({ state: {}, dispatch })
    return dispatch
  }

  beforeEach(() => {
    isSupported.mockReset().mockReturnValue(true)
    createNewFile.mockReset()
    openExistingFile.mockReset()
  })

  describe('FileGate', () => {
    it('explains the situation and offers no entry points when the browser lacks File System Access support (NFR-1)', () => {
      isSupported.mockReturnValue(false)
      stubAppState()
      render(<FileGate />)

      expect(screen.getByText(/doesn.t support/i)).toBeInTheDocument()
      expect(screen.queryByRole('button', { name: /new file/i })).not.toBeInTheDocument()
      expect(screen.queryByRole('button', { name: /open file/i })).not.toBeInTheDocument()
    })

    it('offers New file / Open file entry points when the browser is supported (FR-1.5)', () => {
      stubAppState()
      render(<FileGate />)

      expect(screen.getByRole('button', { name: /new file/i })).toBeInTheDocument()
      expect(screen.getByRole('button', { name: /open file/i })).toBeInTheDocument()
    })

    it('creates a new file and opens it (FR-1.1)', async () => {
      createNewFile.mockResolvedValue({ handle, data: { tasks: [], sessions: [] } })
      const dispatch = stubAppState()
      const user = userEvent.setup()
      render(<FileGate />)

      await user.click(screen.getByRole('button', { name: /new file/i }))

      expect(dispatch).toHaveBeenCalledWith(actions.openFile(handle, [], []))
    })

    it('opens an existing well-formed file (FR-1.2)', async () => {
      const data = {
        tasks: [{ id: '1', text: 'Buy milk' }],
        sessions: [{ date: '2026-06-01', batches_completed: 2 }],
      }
      openExistingFile.mockResolvedValue({ handle, data })
      const dispatch = stubAppState()
      const user = userEvent.setup()
      render(<FileGate />)

      await user.click(screen.getByRole('button', { name: /open file/i }))

      expect(dispatch).toHaveBeenCalledWith(actions.openFile(handle, data.tasks, data.sessions))
    })

    describe('when the chosen file cannot be loaded as valid state (design §6 "malformed file on open")', () => {
      it.each([
        [
          'is not valid JSON',
          () => openExistingFile.mockRejectedValue(new SyntaxError('Unexpected token')),
        ],
        [
          'parses but is the wrong shape',
          () => openExistingFile.mockResolvedValue({ handle, data: { not: 'the right shape' } }),
        ],
      ])('shows an inline error and does not dispatch when the file %s', async (_label, arrangeMock) => {
        arrangeMock()
        const dispatch = stubAppState()
        const user = userEvent.setup()
        render(<FileGate />)

        await user.click(screen.getByRole('button', { name: /open file/i }))

        expect(await screen.findByText(/doesn.t look like/i)).toBeInTheDocument()
        expect(dispatch).not.toHaveBeenCalled()
      })
    })

    it('quietly does nothing when the user cancels the native file picker', async () => {
      openExistingFile.mockRejectedValue(new DOMException('The user aborted a request.', 'AbortError'))
      const dispatch = stubAppState()
      const user = userEvent.setup()
      render(<FileGate />)

      await user.click(screen.getByRole('button', { name: /open file/i }))

      expect(screen.queryByRole('alert')).not.toBeInTheDocument()
      expect(dispatch).not.toHaveBeenCalled()
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/FileGate/FileGate.test.jsx
  ```
  Expected: fails — `./FileGate.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/FileGate/FileGate.jsx`
  ```jsx
  import { useState } from 'react'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { isSupported } from '../../lib/browserSupport.js'
  import { createNewFile, openExistingFile } from '../../lib/persistence.js'
  import styles from './FileGate.module.css'

  function isValidStateShape(data) {
    return (
      data !== null &&
      typeof data === 'object' &&
      Array.isArray(data.tasks) &&
      Array.isArray(data.sessions)
    )
  }

  export function FileGate() {
    const { dispatch } = useAppState()
    const [error, setError] = useState(null)

    if (!isSupported()) {
      return (
        <div className={styles.gate}>
          <p>
            Your browser doesn't support the File System Access API, which this app needs in
            order to read and write your task file directly. Try the latest Chrome or Edge.
          </p>
        </div>
      )
    }

    async function handleNewFile() {
      setError(null)
      try {
        const { handle, data } = await createNewFile()
        dispatch(actions.openFile(handle, data.tasks, data.sessions))
      } catch (err) {
        if (err.name !== 'AbortError') setError('Could not create the file. Please try again.')
      }
    }

    async function handleOpenFile() {
      setError(null)
      try {
        const { handle, data } = await openExistingFile()
        if (!isValidStateShape(data)) {
          setError("This file doesn't look like an Eisenhower Matrix state file.")
          return
        }
        dispatch(actions.openFile(handle, data.tasks, data.sessions))
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError("This file doesn't look like an Eisenhower Matrix state file.")
        }
      }
    }

    return (
      <div className={styles.gate}>
        <h1>Eisenhower Matrix Task Picker</h1>
        <p>Open an existing task file, or create a new one to get started.</p>
        <div className={styles.actions}>
          <button type="button" onClick={handleNewFile}>New file</button>
          <button type="button" onClick={handleOpenFile}>Open file</button>
        </div>
        {error !== null && (
          <p role="alert" className={styles.error}>{error}</p>
        )}
      </div>
    )
  }
  ```

  and `src/components/FileGate/FileGate.module.css`
  ```css
  .gate {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: var(--space-md);
    min-height: 100vh;
    padding: var(--space-lg);
    text-align: center;
  }

  .actions {
    display: flex;
    gap: var(--space-md);
  }

  .actions button {
    font: inherit;
    color: var(--color-ink);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-sm) var(--space-lg);
    cursor: pointer;
  }

  .error {
    color: var(--color-error);
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/FileGate/FileGate.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  7 passed (7)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/FileGate/FileGate.jsx src/components/FileGate/FileGate.module.css src/components/FileGate/FileGate.test.jsx
  git commit -m "Add FileGate: browser-support check, new/open file entry points, malformed-file handling"
  ```

---

## Phase D — Static views

Both views in this phase are pure renderers wired to two or three dispatches each — no local lifecycle, no drag-and-drop, nothing asynchronous beyond what `dispatchWithPersistence` already hides. They're grouped together because they share that shape, and because finishing them clears the way for `Nav`'s "Import"/"Matrix" links (already wired in Task 16) and `Home`'s "Start session" button to all land somewhere real.

### Task 18: `components/Home/Home.jsx` — summary metrics & entry points (FR-5.1–5.3)

**Files:**
- Create: `src/components/Home/Home.jsx`, `src/components/Home/Home.module.css`, `src/components/Home/Home.test.jsx`

`Home` is a pure renderer over `lib/voting.js` selectors plus three dispatch points — and one of those three is where a real design decision belongs. The design doc names `Home` as the place that "provides entry points to ... Pick Session," and FR-3.3 requires that starting a session with fewer than 4 active tasks "refuse[s] ... and surface[s] an error." The only way that refusal is ever reachable is if **`Home` itself** computes the floor check and the batch — *not* `PickSession`, which doesn't exist yet at the moment the user clicks "Start session" and couldn't gracefully receive a `null`-batch refusal anyway (the reducer's `START_SESSION` only changes `view` to `'pick'` on a non-null batch — see Task 9's implementation). So:

- `Home` reads `state.tasks`, narrows to the active pool with `activeTasks`, and either draws a 4-id batch via `lib/sampling.drawBatch` (when the pool has ≥ 4 members) or passes `null` straight through to `actions.startSession` — the same "non-deterministic input pre-computed by the dispatcher" shape established in Tasks 9/11/12, just attributed to its real owner for a session's *first* batch. (`PickSession`, Phase E, will own every *subsequent* batch, via `SUBMIT_BATCH`'s `nextBatch`.)
- The "Start session" button is **never disabled**. Clicking it always dispatches `startSession(...)` — `null` when the floor isn't met. Disabling it would make the FR-3.3 error path structurally unreachable from the UI, silently orphaning the very reducer branch Task 9 built and tested to handle this case.
- "Import" and "Matrix" simply dispatch `setView`; `ImportPanel` (Task 19) and `MatrixView` (Phase F) take it from there.

- [ ] **Step 1: Write the failing test** — `src/components/Home/Home.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { Home } from './Home.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { drawBatch } from '../../lib/sampling.js'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))
  vi.mock('../../lib/sampling.js', () => ({ drawBatch: vi.fn() }))

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  function stubState(overrides = {}) {
    const dispatch = vi.fn()
    useAppState.mockReturnValue({ state: { tasks: [], sessions: [], ...overrides }, dispatch })
    return dispatch
  }

  beforeEach(() => {
    useAppState.mockReset()
    drawBatch.mockReset()
  })

  describe('Home', () => {
    it('displays active, placed, unplaced, session and per-quadrant counts (FR-5.1, FR-5.2)', () => {
      stubState({
        tasks: [
          task({ id: 'a', votes: { q1: 2, q2: 0, q3: 0, q4: 0 } }),
          task({ id: 'b', votes: { q1: 1, q2: 0, q3: 0, q4: 0 } }),
          task({ id: 'c', votes: { q1: 0, q2: 0, q3: 1, q4: 0 } }),
          task({ id: 'd' }),
          task({ id: 'e', completed: true }),
          task({ id: 'f', deleted: true }),
        ],
        sessions: [
          { date: '2026-06-01', batches_completed: 2 },
          { date: '2026-06-05', batches_completed: 4 },
        ],
      })

      render(<Home />)

      expect(screen.getByText('Active: 4')).toBeInTheDocument()
      expect(screen.getByText('Placed: 3')).toBeInTheDocument()
      expect(screen.getByText('Unplaced: 1')).toBeInTheDocument()
      expect(screen.getByText('Sessions: 2')).toBeInTheDocument()
      expect(screen.getByText('Do: 2')).toBeInTheDocument()
      expect(screen.getByText('Schedule: 0')).toBeInTheDocument()
      expect(screen.getByText('Delegate: 1')).toBeInTheDocument()
      expect(screen.getByText('Eliminate: 0')).toBeInTheDocument()
    })

    it('lists recent sessions most-recent-first, with date and batch count (FR-5.3)', () => {
      stubState({
        sessions: [
          { date: '2026-06-01', batches_completed: 2 },
          { date: '2026-06-05', batches_completed: 4 },
        ],
      })

      render(<Home />)
      const items = screen.getAllByRole('listitem')

      expect(items).toHaveLength(2)
      expect(items[0]).toHaveTextContent('2026-06-05')
      expect(items[0]).toHaveTextContent('4')
      expect(items[1]).toHaveTextContent('2026-06-01')
    })

    it('dispatches SET_VIEW when Import or Matrix is chosen', async () => {
      const dispatch = stubState()
      const user = userEvent.setup()
      render(<Home />)

      await user.click(screen.getByRole('button', { name: /^import$/i }))
      expect(dispatch).toHaveBeenCalledWith(actions.setView('import'))

      await user.click(screen.getByRole('button', { name: /^matrix$/i }))
      expect(dispatch).toHaveBeenCalledWith(actions.setView('matrix'))
    })

    it('draws a 4-id batch from the active pool and starts a session when the floor is met (FR-3.1, FR-3.2)', async () => {
      const dispatch = stubState({
        tasks: [task({ id: 'a' }), task({ id: 'b' }), task({ id: 'c' }), task({ id: 'd' }), task({ id: 'e', completed: true })],
      })
      drawBatch.mockReturnValue(['a', 'b', 'c', 'd'])
      const user = userEvent.setup()
      render(<Home />)

      await user.click(screen.getByRole('button', { name: /start session/i }))

      expect(drawBatch).toHaveBeenCalledWith(['a', 'b', 'c', 'd'], 4)
      expect(dispatch).toHaveBeenCalledWith(actions.startSession(['a', 'b', 'c', 'd']))
    })

    it('starts with a null batch — without ever calling drawBatch — when fewer than 4 active tasks exist (FR-3.3)', async () => {
      const dispatch = stubState({
        tasks: [task({ id: 'a' }), task({ id: 'b' }), task({ id: 'c' })],
      })
      const user = userEvent.setup()
      render(<Home />)

      await user.click(screen.getByRole('button', { name: /start session/i }))

      expect(drawBatch).not.toHaveBeenCalled()
      expect(dispatch).toHaveBeenCalledWith(actions.startSession(null))
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/Home/Home.test.jsx
  ```
  Expected: fails — `./Home.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/Home/Home.jsx`
  ```jsx
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { drawBatch } from '../../lib/sampling.js'
  import { QUADRANTS } from '../../lib/schema.js'
  import { activeTasks, placedTasks, unplacedTasks, placedCountsByQuadrant } from '../../lib/voting.js'
  import styles from './Home.module.css'

  export function Home() {
    const { state, dispatch } = useAppState()
    const active = activeTasks(state.tasks)
    const placed = placedTasks(state.tasks)
    const unplaced = unplacedTasks(state.tasks)
    const quadrantCounts = placedCountsByQuadrant(state.tasks)

    function handleStartSession() {
      const activeIds = active.map((task) => task.id)
      const batch = activeIds.length < 4 ? null : drawBatch(activeIds, 4)
      dispatch(actions.startSession(batch))
    }

    return (
      <div className={styles.home}>
        <section className={styles.metrics}>
          <p>Active: {active.length}</p>
          <p>Placed: {placed.length}</p>
          <p>Unplaced: {unplaced.length}</p>
          <p>Sessions: {state.sessions.length}</p>
          <div className={styles.quadrantCounts}>
            {QUADRANTS.map((quadrant) => (
              <p key={quadrant.key}>{quadrant.label}: {quadrantCounts[quadrant.key]}</p>
            ))}
          </div>
        </section>

        <section>
          <h2>Recent sessions</h2>
          <ul className={styles.sessionList}>
            {[...state.sessions].reverse().map((session, index) => (
              <li key={index}>{session.date} — {session.batches_completed} batches</li>
            ))}
          </ul>
        </section>

        <nav className={styles.actions}>
          <button type="button" onClick={handleStartSession}>Start session</button>
          <button type="button" onClick={() => dispatch(actions.setView('import'))}>Import</button>
          <button type="button" onClick={() => dispatch(actions.setView('matrix'))}>Matrix</button>
        </nav>
      </div>
    )
  }
  ```

  and `src/components/Home/Home.module.css`
  ```css
  .home {
    display: flex;
    flex-direction: column;
    gap: var(--space-lg);
    padding: var(--space-lg);
    max-width: 40rem;
    margin: 0 auto;
  }

  .metrics {
    display: flex;
    flex-direction: column;
    gap: var(--space-xs);
  }

  .quadrantCounts {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-xs) var(--space-md);
  }

  .sessionList {
    list-style: none;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: var(--space-xs);
  }

  .actions {
    display: flex;
    gap: var(--space-md);
  }

  .actions button {
    font: inherit;
    color: var(--color-ink);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-sm) var(--space-lg);
    cursor: pointer;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/Home/Home.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  5 passed (5)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/Home/Home.jsx src/components/Home/Home.module.css src/components/Home/Home.test.jsx
  git commit -m "Add Home: FR-5 summary metrics and session/import/matrix entry points"
  ```

---

### Task 19: `components/ImportPanel/ImportPanel.jsx` — paste-to-import (FR-2.1, FR-2.5, FR-2.6)

**Files:**
- Create: `src/components/ImportPanel/ImportPanel.jsx`, `src/components/ImportPanel/ImportPanel.module.css`, `src/components/ImportPanel/ImportPanel.test.jsx`

A controlled textarea plus an "Import" button. On submit it hands the raw text to `lib/parseImport.parseImport` (Task 2) — already fully covered by 7 tests of its own — and one of two things happens:

- **Zero results** (FR-2.6): an inline `role="alert"` error appears, `dispatch` is never called, and the textarea is left exactly as the user typed it (so they can see what they pasted and fix it). Worth noting: there's no separate "is the textarea empty" check anywhere in this component — an empty paste is just the simplest case of "yields zero parseable tasks," and falls into this same branch for free. Treating it as a special case would be the kind of redundant validation the project guidelines warn against.
- **One or more results** (FR-2.1, FR-2.5): each parsed line becomes a real task object via `lib/schema.createTask` (Task 1 — id, `status: 'active'`, zero votes, `appearances: 0`, not deleted/completed: FR-2.4, already proven by 5 tests of its own), the whole batch is dispatched in one `IMPORT_TASKS` action — appended, never deduped, exactly per FR-2.5/§9.3 — any previous error clears, and the textarea resets to empty so a second paste can't be accidentally doubled up.

This is the second of the two places (`Nav`'s `endSession`, Task 16, was the first) where the plan's "callers compute the non-deterministic bits, the reducer stays pure" rule shows up outside the reducer itself: `createTask`'s `crypto.randomUUID()` calls all happen here, in the component, *before* `IMPORT_TASKS` is ever dispatched — never inside `appReducer` (Task 8 already proved `IMPORT_TASKS` simply appends whatever array of pre-built task objects it receives).

The test mocks `lib/schema.js` down to a deterministic stub for `createTask` — Task 1 already pins down everything about *its* output shape; re-asserting that here would only obscure what this component is actually responsible for (parsing the right lines out of the textarea, in the right order, and handing them off intact).

- [ ] **Step 1: Write the failing test** — `src/components/ImportPanel/ImportPanel.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen, fireEvent } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { ImportPanel } from './ImportPanel.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { createTask } from '../../lib/schema.js'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))
  vi.mock('../../lib/schema.js', () => ({
    createTask: vi.fn((text) => ({ id: `task-${text}`, text, stub: true })),
  }))

  function stubState() {
    const dispatch = vi.fn()
    useAppState.mockReturnValue({ state: {}, dispatch })
    return dispatch
  }

  beforeEach(() => {
    useAppState.mockReset()
    createTask.mockClear()
  })

  describe('ImportPanel', () => {
    it('parses pasted text and dispatches IMPORT_TASKS with one createTask result per line, in order (FR-2.1, FR-2.5)', async () => {
      const dispatch = stubState()
      const user = userEvent.setup()
      render(<ImportPanel />)

      fireEvent.change(screen.getByRole('textbox'), {
        target: { value: '- Reply to clients\n- Refactor auth\n# skip this heading' },
      })
      await user.click(screen.getByRole('button', { name: /import/i }))

      expect(dispatch).toHaveBeenCalledWith(actions.importTasks([
        { id: 'task-Reply to clients', text: 'Reply to clients', stub: true },
        { id: 'task-Refactor auth', text: 'Refactor auth', stub: true },
      ]))
    })

    it('clears the textarea after a successful import', async () => {
      stubState()
      const user = userEvent.setup()
      render(<ImportPanel />)
      const textarea = screen.getByRole('textbox')

      fireEvent.change(textarea, { target: { value: '- One task' } })
      await user.click(screen.getByRole('button', { name: /import/i }))

      expect(textarea).toHaveValue('')
    })

    it('shows an inline error and dispatches nothing when the pasted text yields zero tasks (FR-2.6)', async () => {
      const dispatch = stubState()
      const user = userEvent.setup()
      render(<ImportPanel />)

      fireEvent.change(screen.getByRole('textbox'), { target: { value: '# just a heading\n\n   ' } })
      await user.click(screen.getByRole('button', { name: /import/i }))

      expect(screen.getByRole('alert')).toBeInTheDocument()
      expect(dispatch).not.toHaveBeenCalled()
    })

    it('clears a previously-shown empty-result error once a later submission succeeds', async () => {
      stubState()
      const user = userEvent.setup()
      render(<ImportPanel />)
      const textarea = screen.getByRole('textbox')

      fireEvent.change(textarea, { target: { value: '# heading only' } })
      await user.click(screen.getByRole('button', { name: /import/i }))
      expect(screen.getByRole('alert')).toBeInTheDocument()

      fireEvent.change(textarea, { target: { value: '- A real task' } })
      await user.click(screen.getByRole('button', { name: /import/i }))

      expect(screen.queryByRole('alert')).not.toBeInTheDocument()
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/ImportPanel/ImportPanel.test.jsx
  ```
  Expected: fails — `./ImportPanel.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/ImportPanel/ImportPanel.jsx`
  ```jsx
  import { useState } from 'react'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { parseImport } from '../../lib/parseImport.js'
  import { createTask } from '../../lib/schema.js'
  import styles from './ImportPanel.module.css'

  export function ImportPanel() {
    const { dispatch } = useAppState()
    const [text, setText] = useState('')
    const [error, setError] = useState(null)

    function handleImport() {
      const lines = parseImport(text)
      if (lines.length === 0) {
        setError('No tasks found. Each task should be on its own line, optionally as a "-" or "*" bullet.')
        return
      }
      setError(null)
      dispatch(actions.importTasks(lines.map(createTask)))
      setText('')
    }

    return (
      <div className={styles.panel}>
        <h1>Import tasks</h1>
        <p>
          Paste a markdown list — one task per line, bullets optional. Heading lines
          (starting with <code>#</code>) are skipped.
        </p>
        <textarea
          className={styles.textarea}
          value={text}
          onChange={(event) => setText(event.target.value)}
          rows={10}
          placeholder={'- Reply to client emails\n- Refactor the auth module'}
        />
        <button type="button" onClick={handleImport}>Import</button>
        {error !== null && (
          <p role="alert" className={styles.error}>{error}</p>
        )}
      </div>
    )
  }
  ```

  and `src/components/ImportPanel/ImportPanel.module.css`
  ```css
  .panel {
    display: flex;
    flex-direction: column;
    gap: var(--space-md);
    padding: var(--space-lg);
    max-width: 40rem;
    margin: 0 auto;
  }

  .textarea {
    font: inherit;
    font-family: var(--font-mono);
    color: var(--color-ink);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-sm);
    resize: vertical;
  }

  .panel > button {
    align-self: flex-start;
    font: inherit;
    color: var(--color-ink);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-sm) var(--space-lg);
    cursor: pointer;
  }

  .error {
    color: var(--color-error);
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/ImportPanel/ImportPanel.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/ImportPanel/ImportPanel.jsx src/components/ImportPanel/ImportPanel.module.css src/components/ImportPanel/ImportPanel.test.jsx
  git commit -m "Add ImportPanel: paste-to-parse-to-import flow with empty-result handling"
  ```

---

## Phase E — Pick session

Five components assemble into the most interaction-heavy view in the app — and the one place the PRD knowingly leaves the UI under-specified (design doc, "PickSession — chosen interaction model"). They're built bottom-up:

- **`TaskCard`** (Task 20) — the shared visual frame reused by `BatchTray` here and `QuadrantPanel`/`MatrixView` in Phase F. Built first because everything else in this phase renders one.
- **`BatchTray`** (Task 21) and **`QuadrantSlot`/`QuadrantBoard`** (Tasks 22–23) are the two halves of the chosen drag-and-drop model.
- **`BacklogSidebar`** (Task 24) is a small live-metrics panel — design doc §7, ambiguity 6.
- **`PickSession`** (Task 25) is the container that assembles all four: the one place `useAppState` / `state.pick` is read, the one place drag state lives, and the one place every callback below resolves into a real `dispatch`.

Every drag-and-drop interaction in this phase is exercised by firing `dragstart` / `dragover` / `drop` DOM events directly — per the design doc's testing strategy (§8), jsdom dispatches these natively even without running a browser's drag machinery, so no test double or extra library earns its keep anywhere in this phase.

### Task 20: `components/TaskCard/TaskCard.jsx` — shared task-card frame

**Files:**
- Create: `src/components/TaskCard/TaskCard.jsx`, `src/components/TaskCard/TaskCard.module.css`, `src/components/TaskCard/TaskCard.test.jsx`

The design doc lists `TaskCard` as "shared by `PickSession` & `MatrixView`" — but those two contexts show meaningfully different things. A batch-tray card shows a `seen Nx` count and a delete (×) action, and is sometimes draggable (FR-3.7); a matrix card shows confidence % and appearance count and offers Complete *and* Delete (FR-4.3, FR-4.6), and is never draggable. Rather than have `TaskCard` itself branch on "which context am I in" — which would mean importing `lib/voting.confidence`, knowing about `pick.batch`, and growing a pile of mode flags — it stays a plain frame: task text, plus two open slots (`meta`, `actions`) the caller fills with whatever's right for *its* context, plus optional drag wiring the caller turns on only where dragging makes sense. `BatchTray` (Task 21) and `QuadrantSlot` (Task 22) are the first two callers; `QuadrantPanel` (Phase F) will be the third.

- [ ] **Step 1: Write the failing test** — `src/components/TaskCard/TaskCard.test.jsx`
  ```jsx
  import { describe, it, expect, vi } from 'vitest'
  import { render, screen, fireEvent } from '@testing-library/react'
  import { TaskCard } from './TaskCard.jsx'

  const task = {
    id: 't1', text: 'Reply to client emails',
    votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
    appearances: 2, deleted: false, completed: false,
  }

  describe('TaskCard', () => {
    it('renders the task text', () => {
      render(<TaskCard task={task} />)

      expect(screen.getByText('Reply to client emails')).toBeInTheDocument()
    })

    it('renders meta content when given one, and nothing extra when not', () => {
      const { rerender } = render(<TaskCard task={task} meta="seen 2x" />)
      expect(screen.getByText('seen 2x')).toBeInTheDocument()

      rerender(<TaskCard task={task} />)
      expect(screen.queryByText('seen 2x')).not.toBeInTheDocument()
    })

    it('renders action content when given some, and nothing extra when not', () => {
      const { rerender } = render(<TaskCard task={task} actions={<button type="button">Delete</button>} />)
      expect(screen.getByRole('button', { name: 'Delete' })).toBeInTheDocument()

      rerender(<TaskCard task={task} />)
      expect(screen.queryByRole('button')).not.toBeInTheDocument()
    })

    it('is draggable and forwards drag-start only when the caller asks for it', () => {
      const onDragStart = vi.fn()
      const { container, rerender } = render(<TaskCard task={task} draggable onDragStart={onDragStart} />)

      expect(container.firstChild).toHaveAttribute('draggable', 'true')
      fireEvent.dragStart(container.firstChild)
      expect(onDragStart).toHaveBeenCalledTimes(1)

      rerender(<TaskCard task={task} />)
      expect(container.firstChild).toHaveAttribute('draggable', 'false')
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/TaskCard/TaskCard.test.jsx
  ```
  Expected: fails — `./TaskCard.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/TaskCard/TaskCard.jsx`
  ```jsx
  import styles from './TaskCard.module.css'

  export function TaskCard({ task, meta, actions, draggable = false, onDragStart, className = '' }) {
    return (
      <div
        className={`${styles.card} ${className}`.trim()}
        draggable={draggable}
        onDragStart={onDragStart}
      >
        <p className={styles.text}>{task.text}</p>
        {meta !== undefined && <p className={styles.meta}>{meta}</p>}
        {actions !== undefined && <div className={styles.actions}>{actions}</div>}
      </div>
    )
  }
  ```

  and `src/components/TaskCard/TaskCard.module.css`
  ```css
  .card {
    display: flex;
    flex-direction: column;
    gap: var(--space-xs);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-sm);
  }

  .text {
    margin: 0;
  }

  .meta {
    margin: 0;
    font-size: 0.85em;
    color: var(--color-ink-muted);
  }

  .actions {
    display: flex;
    gap: var(--space-xs);
  }

  .actions button {
    font: inherit;
    color: var(--color-ink);
    background: transparent;
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-xs) var(--space-sm);
    cursor: pointer;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/TaskCard/TaskCard.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/TaskCard/TaskCard.jsx src/components/TaskCard/TaskCard.module.css src/components/TaskCard/TaskCard.test.jsx
  git commit -m "Add TaskCard: shared presentational frame for text, meta, actions and drag wiring"
  ```

---

### Task 21: `components/PickSession/BatchTray.jsx` — the surviving batch, always visible (FR-3.7)

**Files:**
- Create: `src/components/PickSession/BatchTray.jsx`, `src/components/PickSession/BatchTray.module.css`, `src/components/PickSession/BatchTray.test.jsx`

Per the design doc's chosen interaction model, `BatchTray` is "the one stable place every card can be dragged from, deleted from, and where its `seen Nx` count lives" — and it's also where the running "N / M placed" count lives, so progress toward "Next batch" is scannable without looking anywhere else. It's deliberately presentational (prop-driven, like `Banner` and `TaskCard`): `PickSession` (Task 25) owns `useAppState` / `dispatch` and passes down the resolved surviving tasks, the live `assignments` map, and three callbacks.

One UI decision belongs here, and it resolves a subtlety the design doc leaves implicit. Once a card is assigned, does it stay draggable *from the tray* — or does its "live" draggable self move to its `QuadrantSlot` preview? This plan picks the latter: **a surviving card is draggable from the tray only while unassigned**; the moment it's placed, the tray renders it dimmed (the `assigned` class — visually exactly the "marked so N / 4 placed is scannable at a glance" the design doc calls for) and *not* draggable, while `QuadrantSlot` (Task 22) makes its placement preview the new live drag handle for reassignment or unassignment. This gives every task exactly one draggable representation on screen at any moment — never zero, never two — which is what keeps the whole drag model unambiguous: there's never a question of "which of these two copies did the user just pick up?" `appReducer`'s `ASSIGN_TO_QUADRANT` (Task 10) already clears any prior assignment via `clearAssignment` before applying a new one, so wherever a drag *starts* from, landing on an empty slot always produces the right result.

The tray is also the **drop target for unassignment** — dragging an assigned card's `QuadrantSlot` preview back and releasing it anywhere over the tray clears that slot. `BatchTray` doesn't need to know *which* quadrant to clear (that requires knowing where the drag started, and only `PickSession` — the one place both the drag's origin and `state.pick.assignments` are in scope — can resolve that); it just accepts the drop unconditionally and reports it happened, via `onDropToTray()`.

- [ ] **Step 1: Write the failing test** — `src/components/PickSession/BatchTray.test.jsx`
  ```jsx
  import { describe, it, expect, vi } from 'vitest'
  import { render, screen, fireEvent } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { BatchTray } from './BatchTray.jsx'

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  const noAssignments = { q1: null, q2: null, q3: null, q4: null }

  describe('BatchTray', () => {
    it('renders every surviving card with its seen-Nx count and delete action, plus an N / M placed counter', () => {
      render(
        <BatchTray
          tasks={[
            task({ id: 't1', text: 'First', appearances: 0 }),
            task({ id: 't2', text: 'Second', appearances: 3 }),
            task({ id: 't3', text: 'Third', appearances: 1 }),
          ]}
          assignments={{ ...noAssignments, q1: 't2' }}
          onDragStart={() => {}}
          onDelete={() => {}}
          onDropToTray={() => {}}
        />
      )

      expect(screen.getByText('1 / 3 placed')).toBeInTheDocument()
      expect(screen.getByText('seen 0x')).toBeInTheDocument()
      expect(screen.getByText('seen 3x')).toBeInTheDocument()
      expect(screen.getByText('seen 1x')).toBeInTheDocument()
      expect(screen.getByRole('button', { name: 'Delete First' })).toBeInTheDocument()
      expect(screen.getByRole('button', { name: 'Delete Second' })).toBeInTheDocument()
      expect(screen.getByRole('button', { name: 'Delete Third' })).toBeInTheDocument()
    })

    it('is draggable only while unassigned — assigned cards are marked instead, and never forward drag-start', () => {
      const onDragStart = vi.fn()
      const { container } = render(
        <BatchTray
          tasks={[task({ id: 't1', text: 'Unassigned' }), task({ id: 't2', text: 'Assigned' })]}
          assignments={{ ...noAssignments, q1: 't2' }}
          onDragStart={onDragStart}
          onDelete={() => {}}
          onDropToTray={() => {}}
        />
      )
      const [unassignedCard, assignedCard] = container.querySelectorAll('[draggable]')

      expect(unassignedCard).toHaveAttribute('draggable', 'true')
      expect(assignedCard).toHaveAttribute('draggable', 'false')

      fireEvent.dragStart(unassignedCard)
      expect(onDragStart).toHaveBeenCalledWith('t1')

      onDragStart.mockClear()
      fireEvent.dragStart(assignedCard)
      expect(onDragStart).not.toHaveBeenCalled()
    })

    it('calls onDelete with the id of whichever card\'s × is clicked (FR-3.7)', async () => {
      const onDelete = vi.fn()
      const user = userEvent.setup()
      render(
        <BatchTray
          tasks={[task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'Refactor auth' })]}
          assignments={noAssignments}
          onDragStart={() => {}}
          onDelete={onDelete}
          onDropToTray={() => {}}
        />
      )

      await user.click(screen.getByRole('button', { name: 'Delete Refactor auth' }))

      expect(onDelete).toHaveBeenCalledWith('t2')
      expect(onDelete).toHaveBeenCalledTimes(1)
    })

    it('accepts a drop anywhere over the tray and reports it via onDropToTray — the drag-back-to-unassign gesture', () => {
      const onDropToTray = vi.fn()
      const { container } = render(
        <BatchTray
          tasks={[task({ id: 't1' })]}
          assignments={noAssignments}
          onDragStart={() => {}}
          onDelete={() => {}}
          onDropToTray={onDropToTray}
        />
      )
      const tray = container.firstChild

      const overAllowed = fireEvent.dragOver(tray)
      expect(overAllowed).toBe(false) // preventDefault was called — the tray always accepts

      fireEvent.drop(tray)
      expect(onDropToTray).toHaveBeenCalledTimes(1)
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/PickSession/BatchTray.test.jsx
  ```
  Expected: fails — `./BatchTray.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/PickSession/BatchTray.jsx`
  ```jsx
  import { TaskCard } from '../TaskCard/TaskCard.jsx'
  import styles from './BatchTray.module.css'

  export function BatchTray({ tasks, assignments, onDragStart, onDelete, onDropToTray }) {
    const assignedIds = new Set(Object.values(assignments).filter((id) => id !== null))
    const placedCount = tasks.filter((task) => assignedIds.has(task.id)).length

    function handleDragOver(event) {
      event.preventDefault()
    }

    function handleDrop(event) {
      event.preventDefault()
      onDropToTray()
    }

    return (
      <div className={styles.tray} onDragOver={handleDragOver} onDrop={handleDrop}>
        <p className={styles.counter}>{placedCount} / {tasks.length} placed</p>
        <div className={styles.cards}>
          {tasks.map((task) => {
            const assigned = assignedIds.has(task.id)
            return (
              <TaskCard
                key={task.id}
                task={task}
                meta={`seen ${task.appearances}x`}
                actions={
                  <button type="button" aria-label={`Delete ${task.text}`} onClick={() => onDelete(task.id)}>
                    ×
                  </button>
                }
                draggable={!assigned}
                onDragStart={assigned ? undefined : () => onDragStart(task.id)}
                className={assigned ? styles.assigned : ''}
              />
            )
          })}
        </div>
      </div>
    )
  }
  ```

  and `src/components/PickSession/BatchTray.module.css`
  ```css
  .tray {
    display: flex;
    flex-direction: column;
    gap: var(--space-sm);
    padding: var(--space-md);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
  }

  .counter {
    margin: 0;
    font-weight: 700;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(12rem, 1fr));
    gap: var(--space-sm);
  }

  .assigned {
    opacity: 0.5;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/PickSession/BatchTray.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/PickSession/BatchTray.jsx src/components/PickSession/BatchTray.module.css src/components/PickSession/BatchTray.test.jsx
  git commit -m "Add BatchTray: surviving-card display, seen-Nx counts, deletion and drag-back-to-unassign"
  ```

---

### Task 22: `components/PickSession/QuadrantSlot.jsx` — occupancy-gated drop target (FR-3.4, FR-3.5)

**Files:**
- Create: `src/components/PickSession/QuadrantSlot.jsx`, `src/components/PickSession/QuadrantSlot.module.css`, `src/components/PickSession/QuadrantSlot.test.jsx`

`QuadrantSlot` is the other half of the placement gesture `BatchTray` (Task 21) started: drag a card out of the tray, drop it here. The reducer (Task 10) already encodes the rule precisely — "places an unassigned task into an empty quadrant slot (FR-3.4)" and "rejects the drop when the target quadrant is already occupied (FR-3.5)" — so a slot is either an open target showing only its label and meaning, or a locked one showing exactly one card and refusing every other drag that passes over it. `QuadrantSlot` is the DOM-level enforcement of that same rule: `dragover` calls `preventDefault()` (signaling "valid target") only while empty, and `drop` only forwards to its caller while empty.

That placement preview is not just a readout, though — it's load-bearing for the drag model this plan committed to in Task 21. Per the **"exactly one draggable representation per task"** rule, once a card is placed, its *only* draggable copy lives here, in its slot's preview: `QuadrantSlot` makes that preview `draggable` and forwards `dragstart` with the task's id, exactly the way `BatchTray` does for unassigned cards. Wherever that drag lands — an empty slot (reassignment, FR-3.6), the tray (`BatchTray`'s `onDropToTray`, unassignment), or a locked slot (rejected, FR-3.5) — `PickSession` (Task 25) and the already-tested `appReducer` (Task 10's `ASSIGN_TO_QUADRANT` / `clearAssignment`) resolve the result correctly regardless of where the drag started. `QuadrantSlot` itself only needs to track two things — is it occupied, and whose `dragstart`/`drop` is it seeing — never *why*.

Note also that the preview is a bare `TaskCard` with neither `meta` nor `actions`: a quadrant slot shows what the task *is*, not its tray history (`seen Nx`, the × button — those belong to `BatchTray`) or its matrix stats (confidence %, Complete — those belong to `QuadrantPanel` in Phase F). That `TaskCard` (Task 20) needed nothing more than two optional slots to serve all three callers cleanly is exactly the payoff of keeping it a plain frame instead of letting it branch on context.

- [ ] **Step 1: Write the failing test** — `src/components/PickSession/QuadrantSlot.test.jsx`
  ```jsx
  import { describe, it, expect, vi } from 'vitest'
  import { render, screen, fireEvent } from '@testing-library/react'
  import { QuadrantSlot } from './QuadrantSlot.jsx'

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  const doQuadrant = { key: 'q1', label: 'Do', meaning: 'Urgent + Important' }

  describe('QuadrantSlot', () => {
    it('shows its label and meaning, with no draggable preview, while empty', () => {
      const { container } = render(
        <QuadrantSlot quadrant={doQuadrant} task={null} onDragStart={() => {}} onDrop={() => {}} />
      )

      expect(screen.getByText('Do')).toBeInTheDocument()
      expect(screen.getByText('Urgent + Important')).toBeInTheDocument()
      expect(container.querySelector('[draggable]')).toBe(null)
    })

    it('renders an assigned task as a draggable placement preview and forwards its drag-start by id', () => {
      const onDragStart = vi.fn()
      const { container } = render(
        <QuadrantSlot
          quadrant={doQuadrant}
          task={task({ id: 't1', text: 'Reply to clients' })}
          onDragStart={onDragStart}
          onDrop={() => {}}
        />
      )
      const preview = container.querySelector('[draggable]')

      expect(screen.getByText('Reply to clients')).toBeInTheDocument()
      expect(preview).toHaveAttribute('draggable', 'true')

      fireEvent.dragStart(preview)
      expect(onDragStart).toHaveBeenCalledWith('t1')
    })

    it('accepts a drop while empty and reports it via onDrop (FR-3.4)', () => {
      const onDrop = vi.fn()
      const { container } = render(
        <QuadrantSlot quadrant={doQuadrant} task={null} onDragStart={() => {}} onDrop={onDrop} />
      )
      const slot = container.firstChild

      const overAllowed = fireEvent.dragOver(slot)
      expect(overAllowed).toBe(false) // preventDefault was called — an empty slot accepts

      fireEvent.drop(slot)
      expect(onDrop).toHaveBeenCalledTimes(1)
    })

    it('rejects drops while occupied — dragover passes through and onDrop never fires (FR-3.5)', () => {
      const onDrop = vi.fn()
      const { container } = render(
        <QuadrantSlot
          quadrant={doQuadrant}
          task={task({ id: 't1', text: 'Reply to clients' })}
          onDragStart={() => {}}
          onDrop={onDrop}
        />
      )
      const slot = container.firstChild

      const overAllowed = fireEvent.dragOver(slot)
      expect(overAllowed).toBe(true) // preventDefault was NOT called — a locked slot refuses the drag

      fireEvent.drop(slot)
      expect(onDrop).not.toHaveBeenCalled()
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/PickSession/QuadrantSlot.test.jsx
  ```
  Expected: fails — `./QuadrantSlot.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/PickSession/QuadrantSlot.jsx`
  ```jsx
  import { TaskCard } from '../TaskCard/TaskCard.jsx'
  import styles from './QuadrantSlot.module.css'

  export function QuadrantSlot({ quadrant, task, onDragStart, onDrop }) {
    const occupied = task !== null

    function handleDragOver(event) {
      if (!occupied) event.preventDefault()
    }

    function handleDrop(event) {
      if (occupied) return
      event.preventDefault()
      onDrop()
    }

    return (
      <div
        className={`${styles.slot} ${occupied ? styles.occupied : ''}`.trim()}
        onDragOver={handleDragOver}
        onDrop={handleDrop}
      >
        <p className={styles.label}>{quadrant.label}</p>
        <p className={styles.meaning}>{quadrant.meaning}</p>
        {task !== null && (
          <TaskCard task={task} draggable onDragStart={() => onDragStart(task.id)} className={styles.preview} />
        )}
      </div>
    )
  }
  ```

  and `src/components/PickSession/QuadrantSlot.module.css`
  ```css
  .slot {
    display: flex;
    flex-direction: column;
    gap: var(--space-xs);
    min-height: 9rem;
    padding: var(--space-md);
    border: 1px dashed var(--color-border);
    border-radius: var(--radius);
  }

  .occupied {
    border-style: solid;
    background: var(--color-surface);
  }

  .label {
    margin: 0;
    font-weight: 700;
    font-size: var(--font-size-lg);
  }

  .meaning {
    margin: 0;
    color: var(--color-ink-muted);
    font-size: var(--font-size-sm);
  }

  .preview {
    margin-top: auto;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/PickSession/QuadrantSlot.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/PickSession/QuadrantSlot.jsx src/components/PickSession/QuadrantSlot.module.css src/components/PickSession/QuadrantSlot.test.jsx
  git commit -m "Add QuadrantSlot: occupancy-gated drop target and placement preview (FR-3.4, FR-3.5)"
  ```

---

### Task 23: `components/PickSession/QuadrantBoard.jsx` — the 2×2 grid, wired to `QUADRANTS`

**Files:**
- Create: `src/components/PickSession/QuadrantBoard.jsx`, `src/components/PickSession/QuadrantBoard.module.css`, `src/components/PickSession/QuadrantBoard.test.jsx`

`QuadrantBoard` is the layout shell around four `QuadrantSlot`s (Task 22): it carries the wireframe's axis labels — `← URGENT` / `NOT URGENT →` across the top, `IMPORTANT ↑` / `↓ NOT IMPORTANT` down the side, quoted verbatim from the design doc so the matrix reads exactly like the mock — arranges the slots in the 2×2 grid the wireframe shows, and resolves each cell's `assignments[key]` (an id-or-`null`, per the `pick` shape from Task 1) into the actual task object `QuadrantSlot` wants to render. It maps over `QUADRANTS` from `lib/schema.js` (Task 2) — the very same constant `MatrixView` (Phase F) will iterate to build its own grid, "so the two views can't drift apart on labeling" (design doc line 160) — meaning the canonical `q1..q4` order, labels, and meanings live in exactly one place.

Two callbacks pass through this layer, each adjusted in exactly the way its destination needs. `onCardDragStart` is forwarded byte-for-byte: every `QuadrantSlot` already reports `(taskId)`, so there's nothing for `QuadrantBoard` to add. `onDropOnQuadrant` is different — it needs a *quadrant key* that only `QuadrantBoard` knows at the moment a `QuadrantSlot` reports a bare `onDrop()`. So each slot is handed a thunk, `() => onDropOnQuadrant(quadrant.key)`, that closes over its own key before forwarding up to `PickSession` (Task 25) — the one place that holds both `state.pick.assignments` and the in-flight drag's origin, and can therefore tell a fresh placement from a reassignment from an unassign.

- [ ] **Step 1: Write the failing test** — `src/components/PickSession/QuadrantBoard.test.jsx`
  ```jsx
  import { describe, it, expect, vi } from 'vitest'
  import { render, screen, fireEvent } from '@testing-library/react'
  import { QuadrantBoard } from './QuadrantBoard.jsx'

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  const noAssignments = { q1: null, q2: null, q3: null, q4: null }

  describe('QuadrantBoard', () => {
    it('renders the wireframe axis labels around the grid', () => {
      render(
        <QuadrantBoard assignments={noAssignments} tasks={[]} onCardDragStart={() => {}} onDropOnQuadrant={() => {}} />
      )

      expect(screen.getByText('← URGENT')).toBeInTheDocument()
      expect(screen.getByText('NOT URGENT →')).toBeInTheDocument()
      expect(screen.getByText('IMPORTANT ↑')).toBeInTheDocument()
      expect(screen.getByText('↓ NOT IMPORTANT')).toBeInTheDocument()
    })

    it('renders one slot per QUADRANTS entry, resolving each assignment id to its task (or leaving the slot empty)', () => {
      const { container } = render(
        <QuadrantBoard
          assignments={{ q1: 't1', q2: null, q3: 't3', q4: null }}
          tasks={[
            task({ id: 't1', text: 'Reply to clients' }),
            task({ id: 't3', text: 'File expenses' }),
          ]}
          onCardDragStart={() => {}}
          onDropOnQuadrant={() => {}}
        />
      )

      expect(screen.getByText('Do')).toBeInTheDocument()
      expect(screen.getByText('Schedule')).toBeInTheDocument()
      expect(screen.getByText('Delegate')).toBeInTheDocument()
      expect(screen.getByText('Eliminate')).toBeInTheDocument()
      expect(screen.getByText('Urgent + Important')).toBeInTheDocument()
      expect(screen.getByText('Not Urgent + Important')).toBeInTheDocument()
      expect(screen.getByText('Urgent + Not Important')).toBeInTheDocument()
      expect(screen.getByText('Not Urgent + Not Important')).toBeInTheDocument()

      expect(screen.getByText('Reply to clients')).toBeInTheDocument()
      expect(screen.getByText('File expenses')).toBeInTheDocument()
      expect(container.querySelectorAll('[draggable="true"]')).toHaveLength(2)
    })

    it("forwards a drop on a slot to onDropOnQuadrant with that slot's own quadrant key", () => {
      const onDropOnQuadrant = vi.fn()
      render(
        <QuadrantBoard
          assignments={noAssignments}
          tasks={[]}
          onCardDragStart={() => {}}
          onDropOnQuadrant={onDropOnQuadrant}
        />
      )
      const delegateSlot = screen.getByText('Delegate').parentElement

      fireEvent.dragOver(delegateSlot)
      fireEvent.drop(delegateSlot)

      expect(onDropOnQuadrant).toHaveBeenCalledWith('q3')
      expect(onDropOnQuadrant).toHaveBeenCalledTimes(1)
    })

    it("forwards a drag-start from any slot's placement preview to onCardDragStart with that task's id", () => {
      const onCardDragStart = vi.fn()
      const { container } = render(
        <QuadrantBoard
          assignments={{ ...noAssignments, q3: 't3' }}
          tasks={[task({ id: 't3', text: 'File expenses' })]}
          onCardDragStart={onCardDragStart}
          onDropOnQuadrant={() => {}}
        />
      )
      const preview = container.querySelector('[draggable="true"]')

      fireEvent.dragStart(preview)

      expect(onCardDragStart).toHaveBeenCalledWith('t3')
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/PickSession/QuadrantBoard.test.jsx
  ```
  Expected: fails — `./QuadrantBoard.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/PickSession/QuadrantBoard.jsx`
  ```jsx
  import { QUADRANTS } from '../../lib/schema.js'
  import { QuadrantSlot } from './QuadrantSlot.jsx'
  import styles from './QuadrantBoard.module.css'

  export function QuadrantBoard({ assignments, tasks, onCardDragStart, onDropOnQuadrant }) {
    function taskFor(quadrantKey) {
      const taskId = assignments[quadrantKey]
      return taskId === null ? null : tasks.find((task) => task.id === taskId) ?? null
    }

    return (
      <div className={styles.board}>
        <p className={`${styles.axis} ${styles.axisTop}`}>← URGENT</p>
        <p className={`${styles.axis} ${styles.axisTopEnd}`}>NOT URGENT →</p>
        <p className={`${styles.axis} ${styles.axisSide}`}>IMPORTANT ↑</p>
        <p className={`${styles.axis} ${styles.axisSideEnd}`}>↓ NOT IMPORTANT</p>
        <div className={styles.grid}>
          {QUADRANTS.map((quadrant) => (
            <QuadrantSlot
              key={quadrant.key}
              quadrant={quadrant}
              task={taskFor(quadrant.key)}
              onDragStart={onCardDragStart}
              onDrop={() => onDropOnQuadrant(quadrant.key)}
            />
          ))}
        </div>
      </div>
    )
  }
  ```

  and `src/components/PickSession/QuadrantBoard.module.css`
  ```css
  .board {
    display: grid;
    grid-template-columns: 1.5rem 1fr;
    grid-template-rows: 1.5rem 1fr;
    grid-template-areas:
      ".    top"
      "side grid";
    gap: var(--space-sm);
  }

  .axis {
    margin: 0;
    font-size: var(--font-size-sm);
    font-weight: 700;
    letter-spacing: 0.05em;
    color: var(--color-ink-muted);
  }

  .axisTop {
    grid-area: top;
    justify-self: start;
  }

  .axisTopEnd {
    grid-area: top;
    justify-self: end;
  }

  .axisSide {
    grid-area: side;
    align-self: start;
    writing-mode: vertical-rl;
  }

  .axisSideEnd {
    grid-area: side;
    align-self: end;
    writing-mode: vertical-rl;
  }

  .grid {
    grid-area: grid;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-md);
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/PickSession/QuadrantBoard.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/PickSession/QuadrantBoard.jsx src/components/PickSession/QuadrantBoard.module.css src/components/PickSession/QuadrantBoard.test.jsx
  git commit -m "Add QuadrantBoard: 2x2 grid wired to QUADRANTS, with wireframe axis labels"
  ```

---

### Task 24: `components/PickSession/BacklogSidebar.jsx` — live counts during a session (design doc §7 ambiguity 6)

**Files:**
- Create: `src/components/PickSession/BacklogSidebar.jsx`, `src/components/PickSession/BacklogSidebar.module.css`, `src/components/PickSession/BacklogSidebar.test.jsx`

The wireframe shows a persistent "BACKLOG" panel beside the matrix — live ACTIVE / PLACED / UNPLACED counts plus a "this session: N batches" line — and the design doc resolves its apparent overlap with `Home`'s FR-5 metrics by reading the two as additive, not redundant: "Home gets the full FR-5 treatment as specified, and `BacklogSidebar` in `PickSession` independently re-renders a subset of the exact same `voting.js` selectors plus `pick.batchesThisSession`... it's precisely the kind of 'watch the backlog actually shrink while you work' feedback the avoidance-focused design... is reaching for" (§7, ambiguity 6). *Independently* is the operative word: rather than have `PickSession` compute yet another bundle of derived values to thread down — it already owns drag state, the surviving-batch view, and the next-batch pre-draw (Task 25) — `BacklogSidebar` calls `useAppState()` itself and recomputes `activeTasks` / `placedTasks` / `unplacedTasks` exactly the way `Home` (Task 18) already does: the same selectors, a smaller slice of their output, re-evaluated on every render so the panel is always live.

Two things this panel deliberately leaves out. First, the per-quadrant breakdown — FR-5.2 scopes that to the home view, and the wireframe's sidebar doesn't show it either, so adding it here would mean inventing UI the spec never asks for. Second, any persistence concern: `pick.batchesThisSession` is the in-memory counter `appReducer` (Tasks 9–11) already increments on every `SUBMIT_BATCH` and resets on `START_SESSION` — exactly the "tracked in memory, only written into `sessions[]` on explicit end" value the design doc's first ambiguity resolution describes (line 221) — so this component just reads it straight off `state.pick`, no new wiring required, and (per the state shape fixed in Task 8) `state.pick` is guaranteed to be a populated object, never `null`, for as long as `view === 'pick'` keeps `BacklogSidebar` mounted. One small, deliberate departure from the design doc's own inline phrasing: where its ambiguity write-up casually quotes the line in lowercase ("this session: N batches"), this plan renders it as `This session: N batches` — capitalized like its three sibling labels in the very same panel (`Active:` / `Placed:` / `Unplaced:`). Visual consistency *within* one small panel outweighs matching a mid-sentence quoting style that was never meant as a literal UI spec.

- [ ] **Step 1: Write the failing test** — `src/components/PickSession/BacklogSidebar.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen } from '@testing-library/react'
  import { BacklogSidebar } from './BacklogSidebar.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  function stubState(overrides = {}) {
    useAppState.mockReturnValue({
      state: {
        tasks: [],
        pick: { batch: [], assignments: { q1: null, q2: null, q3: null, q4: null }, batchNumber: 1, batchesThisSession: 0 },
        ...overrides,
      },
      dispatch: vi.fn(),
    })
  }

  beforeEach(() => {
    useAppState.mockReset()
  })

  describe('BacklogSidebar', () => {
    it('renders live active, placed, unplaced and in-session batch counts from the same selectors Home uses', () => {
      stubState({
        tasks: [
          task({ id: 'a', votes: { q1: 2, q2: 0, q3: 0, q4: 0 } }),
          task({ id: 'b' }),
          task({ id: 'c', completed: true }),
          task({ id: 'd', deleted: true }),
        ],
        pick: { batch: ['a', 'b'], assignments: { q1: 'a', q2: null, q3: null, q4: null }, batchNumber: 3, batchesThisSession: 2 },
      })

      render(<BacklogSidebar />)

      expect(screen.getByText('Active: 2')).toBeInTheDocument()
      expect(screen.getByText('Placed: 1')).toBeInTheDocument()
      expect(screen.getByText('Unplaced: 1')).toBeInTheDocument()
      expect(screen.getByText('This session: 2 batches')).toBeInTheDocument()
    })

    it('updates immediately when state changes — the "watch the backlog shrink" feedback the wireframe is for', () => {
      stubState({
        tasks: [task({ id: 'a' }), task({ id: 'b' })],
        pick: { batch: ['a', 'b'], assignments: { q1: null, q2: null, q3: null, q4: null }, batchNumber: 1, batchesThisSession: 0 },
      })
      const { rerender } = render(<BacklogSidebar />)
      expect(screen.getByText('Unplaced: 2')).toBeInTheDocument()
      expect(screen.getByText('This session: 0 batches')).toBeInTheDocument()

      stubState({
        tasks: [task({ id: 'a', votes: { q1: 1, q2: 0, q3: 0, q4: 0 } }), task({ id: 'b' })],
        pick: { batch: ['b'], assignments: { q1: null, q2: null, q3: null, q4: null }, batchNumber: 2, batchesThisSession: 1 },
      })
      rerender(<BacklogSidebar />)

      expect(screen.getByText('Placed: 1')).toBeInTheDocument()
      expect(screen.getByText('Unplaced: 1')).toBeInTheDocument()
      expect(screen.getByText('This session: 1 batches')).toBeInTheDocument()
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/PickSession/BacklogSidebar.test.jsx
  ```
  Expected: fails — `./BacklogSidebar.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/PickSession/BacklogSidebar.jsx`
  ```jsx
  import { useAppState } from '../../state/AppStateContext.jsx'
  import { activeTasks, placedTasks, unplacedTasks } from '../../lib/voting.js'
  import styles from './BacklogSidebar.module.css'

  export function BacklogSidebar() {
    const { state } = useAppState()
    const active = activeTasks(state.tasks)
    const placed = placedTasks(state.tasks)
    const unplaced = unplacedTasks(state.tasks)

    return (
      <aside className={styles.sidebar}>
        <p>Active: {active.length}</p>
        <p>Placed: {placed.length}</p>
        <p>Unplaced: {unplaced.length}</p>
        <p>This session: {state.pick.batchesThisSession} batches</p>
      </aside>
    )
  }
  ```

  and `src/components/PickSession/BacklogSidebar.module.css`
  ```css
  .sidebar {
    display: flex;
    flex-direction: column;
    gap: var(--space-xs);
    align-self: start;
    min-width: 10rem;
    padding: var(--space-md);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
  }

  .sidebar p {
    margin: 0;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/PickSession/BacklogSidebar.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  2 passed (2)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/PickSession/BacklogSidebar.jsx src/components/PickSession/BacklogSidebar.module.css src/components/PickSession/BacklogSidebar.test.jsx
  git commit -m "Add BacklogSidebar: live active/placed/unplaced and in-session batch counts (design doc §7 ambiguity 6)"
  ```

---

### Task 25: `components/PickSession/PickSession.jsx` — owning the session: drag orchestration, gating, and the next-batch pre-draw

**Files:**
- Create: `src/components/PickSession/PickSession.jsx`, `src/components/PickSession/PickSession.module.css`, `src/components/PickSession/PickSession.test.jsx`

This is where every piece Tasks 20–24 built gets wired to a real `useAppState` / `dispatch` — the "owns session lifecycle & layout" role the design doc assigns it (line 115). It resolves `state.pick.batch` (an array of ids) into the actual surviving task objects `BatchTray` and `QuadrantBoard` render, derives the FR-3.8 gating boolean, and turns five purely-reported gestures — drag-start from the tray, drag-start from a quadrant preview, drop on a quadrant, drop on the tray, and a tray-card delete — into exactly the right `dispatch` calls.

**The drag-state design decision this task makes:** track only the dragged task's *id*, in one `useState(null)` — not a richer `{ taskId, fromQuadrant }` shape. That richer shape would require `BatchTray` and `QuadrantSlot` to know and report their own origin — but neither does (their `onDragStart` callbacks, already shipped in Tasks 21–22, forward only `(taskId)`, and reopening already-committed, already-tested components to add a second argument *nobody downstream needs* would be exactly the kind of speculative change this plan avoids elsewhere). It turns out nothing downstream needs it: `state.pick.assignments` — which `PickSession` already holds — is a complete map of "what's where" at every instant, so "which quadrant (if any) currently holds task X" is always one small lookup away — `Object.keys(assignments).find((quadrant) => assignments[quadrant] === taskId)`, the very same shape `appReducer`'s own (unexported) `assignmentFor` helper uses internally (Task 10, line 1304-1306) — computed fresh at the moment it's actually needed (when a drop lands on the tray) rather than captured stale at drag-start and risking drift. One piece of state, zero new component surface area, and a strictly more-correct answer than caching the origin would have given.

That single `draggedTaskId` turns out to be *all* the orchestration needs, because of a fact Task 10 already established and tested: `ASSIGN_TO_QUADRANT` handles **both** fresh placement (FR-3.4) and reassignment (FR-3.6) identically — it clears any prior assignment of that task before applying the new one (`clearAssignment`, exercised by "moves an already-placed task directly to a different empty quadrant," line 1177). So `handleDropOnQuadrant` never has to ask "is this task already somewhere else?" — it just dispatches `assignToQuadrant(draggedTaskId, quadrant)` and trusts the reducer to do the right thing regardless of where the drag started. The *only* gesture that needs the origin explicitly is drag-back-to-unassign, because `UNASSIGN_FROM_QUADRANT` (deliberately, per its Task 10 / Task 12 signature) takes a `quadrant` key, not a task id — clearing a slot is the operation, and the slot is identified by where the card *was*, which is exactly the lookup `handleDropToTray` performs. If that lookup comes back empty — the dragged card was never assigned in the first place, just picked up and set back down where it started — there's nothing to clear, and the handler quietly does nothing. No test of "what happens if you drag an unassigned card around and let go over the tray" exists in the design doc, because it's a non-event by construction; this plan still asserts it explicitly (the second half of test 4 below) because it's a real branch in the code, and a real branch deserves a name.

**The "Next batch" pre-draw mirrors `Home`'s `START_SESSION` pre-draw exactly** (Task 18, line 2291's "non-deterministic input pre-computed by the dispatcher" pattern) — for the same structural reason. `appReducer`'s `SUBMIT_BATCH` (Task 11) only knows what to do with a batch it's handed; deciding *whether there's a next batch to draw at all* needs `lib/voting.activeTasks` and `lib/sampling.drawBatch`, both of which the reducer is intentionally forbidden from importing (design doc §5 — purity). So `handleSubmitBatch` recomputes the active pool fresh — picking up every mid-session deletion FR-3.7 has applied since the session started (design doc §7, ambiguity 3: "the check runs before every batch draw, not only the first") — and either draws a fresh 4-id batch or passes `null` straight through, exactly as `Home` does for the *first* one. `appReducer` takes it from there: a non-`null` batch continues the session with `assignments` reset and counters incremented; a `null` one ends it gracefully with the FR-3.3 floor error and, per Task 11's "does NOT append a session record when auto-ending on a floor breach," writes nothing to `sessions[]` — the same crash-shaped, history-losing-but-data-preserving outcome design doc ambiguity 1 describes.

**FR-3.8's gating** — "enabled exactly when every id remaining in `pick.batch` has a slot in `pick.assignments`" — becomes `batch.filter((id) => assignedIds.has(id)).length === batch.length`, wired straight to the button's native `disabled` attribute. Unlike `Home`'s "Start session" (which this plan deliberately keeps *always* enabled, so its FR-3.3 refusal stays reachable), disabling "Next batch" *is* the spec, not a workaround that would hide one — there's no error path behind it to orphan, just a literal precondition on progress (FR-3.10: "placing every surviving card or deleting it are the only two ways to make progress"). One quiet consequence worth naming: if every surviving card gets deleted, `batch` is `[]`, and `[].filter(...).length === [].length` is `0 === 0` — `true`. The button enables itself on an empty batch with no special-casing required, which is exactly correct: there's nothing left to place, so the only sensible next step *is* to move on.

- [ ] **Step 1: Write the failing test** — `src/components/PickSession/PickSession.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen, fireEvent } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { PickSession } from './PickSession.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { drawBatch } from '../../lib/sampling.js'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))
  vi.mock('../../lib/sampling.js', () => ({ drawBatch: vi.fn() }))

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  function stubState(overrides = {}) {
    const dispatch = vi.fn()
    useAppState.mockReturnValue({
      state: {
        tasks: [],
        pick: { batch: [], assignments: { q1: null, q2: null, q3: null, q4: null }, batchNumber: 1, batchesThisSession: 0 },
        ...overrides,
      },
      dispatch,
    })
    return dispatch
  }

  beforeEach(() => {
    useAppState.mockReset()
    drawBatch.mockReset()
  })

  describe('PickSession', () => {
    it('renders the surviving batch in the tray and resolves quadrant assignments onto the board', () => {
      stubState({
        tasks: [
          task({ id: 't1', text: 'Reply to clients', appearances: 2 }),
          task({ id: 't2', text: 'File expenses' }),
          task({ id: 't3', text: 'Refactor auth' }),
        ],
        pick: {
          batch: ['t1', 't2', 't3'],
          assignments: { q1: 't1', q2: null, q3: null, q4: null },
          batchNumber: 2,
          batchesThisSession: 1,
        },
      })

      render(<PickSession />)

      expect(screen.getByText('1 / 3 placed')).toBeInTheDocument()
      expect(screen.getByText('seen 2x')).toBeInTheDocument()
      expect(screen.getAllByText('Reply to clients')).toHaveLength(2) // dimmed tray card + quadrant preview
      expect(screen.getByText('Do').parentElement).toHaveTextContent('Reply to clients')
    })

    it('placing an unassigned card from the tray onto an empty quadrant dispatches ASSIGN_TO_QUADRANT (FR-3.4)', () => {
      const dispatch = stubState({
        tasks: [task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'File expenses' })],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: null, q2: null, q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      render(<PickSession />)

      const trayCard = screen.getByText('Reply to clients').closest('[draggable="true"]')
      const scheduleSlot = screen.getByText('Schedule').parentElement

      fireEvent.dragStart(trayCard)
      fireEvent.dragOver(scheduleSlot)
      fireEvent.drop(scheduleSlot)

      expect(dispatch).toHaveBeenCalledWith(actions.assignToQuadrant('t1', 'q2'))
    })

    it("dragging an assigned card's quadrant preview onto a different empty quadrant reassigns it directly (FR-3.6 reassign)", () => {
      const dispatch = stubState({
        tasks: [task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'File expenses' })],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: 't1', q2: null, q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      render(<PickSession />)

      const preview = screen.getByText('Do').parentElement.querySelector('[draggable="true"]')
      const delegateSlot = screen.getByText('Delegate').parentElement

      fireEvent.dragStart(preview)
      fireEvent.dragOver(delegateSlot)
      fireEvent.drop(delegateSlot)

      expect(dispatch).toHaveBeenCalledWith(actions.assignToQuadrant('t1', 'q3'))
    })

    it("dragging an assigned card's quadrant preview back onto the tray clears its origin quadrant — and doing the same with an unassigned card is a no-op (FR-3.6 unassign)", () => {
      const dispatch = stubState({
        tasks: [task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'File expenses' })],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: null, q2: 't1', q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      render(<PickSession />)
      const tray = screen.getByText('1 / 2 placed').parentElement

      const assignedPreview = screen.getByText('Schedule').parentElement.querySelector('[draggable="true"]')
      fireEvent.dragStart(assignedPreview)
      fireEvent.dragOver(tray)
      fireEvent.drop(tray)
      expect(dispatch).toHaveBeenCalledWith(actions.unassignFromQuadrant('q2'))

      dispatch.mockClear()
      const unassignedCard = screen.getByText('File expenses').closest('[draggable="true"]')
      fireEvent.dragStart(unassignedCard)
      fireEvent.dragOver(tray)
      fireEvent.drop(tray)
      expect(dispatch).not.toHaveBeenCalled()
    })

    it("clicking a tray card's delete action dispatches DELETE_TASK_IN_BATCH (FR-3.7)", async () => {
      const dispatch = stubState({
        tasks: [task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'File expenses' })],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: null, q2: null, q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      const user = userEvent.setup()
      render(<PickSession />)

      await user.click(screen.getByRole('button', { name: 'Delete File expenses' }))

      expect(dispatch).toHaveBeenCalledWith(actions.deleteTaskInBatch('t2'))
    })

    it('keeps "Next batch" disabled until every surviving card is placed, and enables it the instant the last one lands (FR-3.8)', () => {
      stubState({
        tasks: [task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'File expenses' })],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: 't1', q2: null, q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      const { rerender } = render(<PickSession />)

      expect(screen.getByText('1 / 2 placed')).toBeInTheDocument()
      expect(screen.getByRole('button', { name: 'Next batch' })).toBeDisabled()

      stubState({
        tasks: [task({ id: 't1', text: 'Reply to clients' }), task({ id: 't2', text: 'File expenses' })],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: 't1', q2: 't2', q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      rerender(<PickSession />)

      expect(screen.getByText('2 / 2 placed')).toBeInTheDocument()
      expect(screen.getByRole('button', { name: 'Next batch' })).toBeEnabled()
    })

    it('draws and submits the next batch from the freshly-recomputed active pool when the floor is met (FR-3.1, FR-3.2, FR-3.9)', async () => {
      const dispatch = stubState({
        tasks: [
          task({ id: 't1', text: 'Reply to clients' }),
          task({ id: 't2', text: 'File expenses' }),
          task({ id: 't3' }),
          task({ id: 't4' }),
        ],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: 't1', q2: 't2', q3: null, q4: null },
          batchNumber: 1,
          batchesThisSession: 0,
        },
      })
      drawBatch.mockReturnValue(['t1', 't2', 't3', 't4'])
      const user = userEvent.setup()
      render(<PickSession />)

      await user.click(screen.getByRole('button', { name: 'Next batch' }))

      expect(drawBatch).toHaveBeenCalledWith(['t1', 't2', 't3', 't4'], 4)
      expect(dispatch).toHaveBeenCalledWith(actions.submitBatch(['t1', 't2', 't3', 't4']))
    })

    it('submits a null batch — without ever calling drawBatch — once mid-session deletions drop the active pool below the floor (FR-3.3)', async () => {
      const dispatch = stubState({
        tasks: [
          task({ id: 't1', text: 'Reply to clients' }),
          task({ id: 't2', text: 'File expenses' }),
          task({ id: 't3', deleted: true }),
        ],
        pick: {
          batch: ['t1', 't2'],
          assignments: { q1: 't1', q2: 't2', q3: null, q4: null },
          batchNumber: 4,
          batchesThisSession: 3,
        },
      })
      const user = userEvent.setup()
      render(<PickSession />)

      await user.click(screen.getByRole('button', { name: 'Next batch' }))

      expect(drawBatch).not.toHaveBeenCalled()
      expect(dispatch).toHaveBeenCalledWith(actions.submitBatch(null))
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/PickSession/PickSession.test.jsx
  ```
  Expected: fails — `./PickSession.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/PickSession/PickSession.jsx`
  ```jsx
  import { useState } from 'react'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { drawBatch } from '../../lib/sampling.js'
  import { activeTasks } from '../../lib/voting.js'
  import { BacklogSidebar } from './BacklogSidebar.jsx'
  import { BatchTray } from './BatchTray.jsx'
  import { QuadrantBoard } from './QuadrantBoard.jsx'
  import styles from './PickSession.module.css'

  export function PickSession() {
    const { state, dispatch } = useAppState()
    const [draggedTaskId, setDraggedTaskId] = useState(null)
    const { batch, assignments } = state.pick

    const survivingTasks = batch.map((id) => state.tasks.find((task) => task.id === id))
    const assignedIds = new Set(Object.values(assignments).filter((id) => id !== null))
    const allPlaced = batch.filter((id) => assignedIds.has(id)).length === batch.length

    function handleDropOnQuadrant(quadrant) {
      dispatch(actions.assignToQuadrant(draggedTaskId, quadrant))
    }

    function handleDropToTray() {
      const origin = Object.keys(assignments).find((quadrant) => assignments[quadrant] === draggedTaskId)
      if (origin === undefined) return
      dispatch(actions.unassignFromQuadrant(origin))
    }

    function handleDelete(taskId) {
      dispatch(actions.deleteTaskInBatch(taskId))
    }

    function handleSubmitBatch() {
      const activeIds = activeTasks(state.tasks).map((task) => task.id)
      const nextBatch = activeIds.length < 4 ? null : drawBatch(activeIds, 4)
      dispatch(actions.submitBatch(nextBatch))
    }

    return (
      <div className={styles.session}>
        <BacklogSidebar />
        <div className={styles.workspace}>
          <QuadrantBoard
            assignments={assignments}
            tasks={survivingTasks}
            onCardDragStart={setDraggedTaskId}
            onDropOnQuadrant={handleDropOnQuadrant}
          />
          <BatchTray
            tasks={survivingTasks}
            assignments={assignments}
            onDragStart={setDraggedTaskId}
            onDelete={handleDelete}
            onDropToTray={handleDropToTray}
          />
          <button type="button" className={styles.nextBatch} disabled={!allPlaced} onClick={handleSubmitBatch}>
            Next batch
          </button>
        </div>
      </div>
    )
  }
  ```

  and `src/components/PickSession/PickSession.module.css`
  ```css
  .session {
    display: flex;
    gap: var(--space-lg);
    padding: var(--space-lg);
  }

  .workspace {
    display: flex;
    flex-direction: column;
    gap: var(--space-lg);
    flex: 1;
  }

  .nextBatch {
    align-self: flex-start;
    font: inherit;
    color: var(--color-ink);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-sm) var(--space-lg);
    cursor: pointer;
  }

  .nextBatch:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/PickSession/PickSession.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  8 passed (8)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/PickSession/PickSession.jsx src/components/PickSession/PickSession.module.css src/components/PickSession/PickSession.test.jsx
  git commit -m "Add PickSession: drag orchestration, FR-3.8 gating, and the next-batch pre-draw"
  ```

---

## Phase F — Matrix

Two components, built bottom-up like Phase E: `QuadrantPanel` (Task 26) is the single-quadrant card list; `MatrixView` (Task 27) is the container that partitions the pool into four of them, owns the placed/all toggle, and turns `Complete`/`Delete` clicks into real dispatches. Between them they close out every still-open FR in the 4.x range.

### Task 26: `components/MatrixView/QuadrantPanel.jsx` — single-quadrant card list with confidence, appearances, and Complete/Delete (FR-4.3, FR-4.5, FR-4.6)

**Files:**
- Create: `src/components/MatrixView/QuadrantPanel.jsx`, `src/components/MatrixView/QuadrantPanel.module.css`, `src/components/MatrixView/QuadrantPanel.test.jsx`

`QuadrantPanel` is the third caller `TaskCard` (Task 20) was deliberately kept "a plain frame" for. Where `BatchTray` shows `seen Nx` plus a delete action and `QuadrantSlot` shows a bare placement preview, a matrix card shows **confidence %, appearance count, and both Complete (✓) and Delete (×) actions** (FR-4.3, FR-4.6) — and is never draggable. Like its two siblings, it stays purely presentational and prop-driven: `MatrixView` (Task 27) owns `useAppState`, the placed/all partitioning, and turns its two callbacks into real dispatches against `completeTask` / `deleteTask` — the matrix-view actions Task 8 added to the reducer, distinct from `PickSession`'s batch-scoped `deleteTaskInBatch`.

The one piece of real logic here is what FR-4.5 asks for. In "all tasks" mode, zero-vote tasks appear in the Q4 / Eliminate panel with a visually distinct "unplaced" treatment — dashed border, italic, and an explicit "unplaced" label, specifically so the card "can never be mistaken for a real Q4 classification." That last clause decides what the card's `meta` line should *say*. The tempting answer — reuse the same `` `${confidence}% confidence · seen ${appearances}x` `` format every placed card uses — turns out to be actively misleading rather than merely redundant: `SUBMIT_BATCH` (Task 11) increments `appearances` and a vote together, in lockstep, every time, and FR-3.8 guarantees every batch task is assigned before a submit can fire — so `appearances === sum(votes)` is an invariant that holds for every task in the pool. Zero votes and zero appearances are the same condition wearing two names. An unplaced card would therefore *always* read "0% confidence · seen 0x": not a measurement of anything, just a long-winded way of saying "this has never been through a round." Showing `meta="unplaced"` instead says that plainly, is more honest about what the number *isn't*, and does double duty as the explicit label FR-4.5 calls for — so the panel never needs a second, separate "(unplaced)" annotation bolted alongside a statistic that can only ever say zero. `unplaced` defaults to `[]` precisely so the other three panels — which never receive one — don't have to think about it; `MatrixView` (Task 27) will pass real unplaced tasks to exactly one of its four `QuadrantPanel`s, the Q4 one, and only in "all tasks" mode.

One CSS subtlety is worth resolving here rather than leaving for manual verification to discover, because it is *invisible to the test suite* — jsdom never applies stylesheets, so no assertion below can catch a regression in it. `TaskCard` composes a caller's `className` onto its own `styles.card` as `` `${styles.card} ${className}` ``, and `.card` (Task 20) already declares `border: 1px solid var(--color-border)`. CSS Modules hash every class to a unique name, so `.unplaced` (this file) and `.card` (`TaskCard.module.css`) can never collide as *names* — but they can both end up matching the very same `<div>`, both at the same specificity, both setting `border`. When that happens the rule that appears *later in the final bundled stylesheet* wins — and unlike `QuadrantSlot`'s `.occupied` overriding `.slot`'s border (Task 22), where both rules sit in the same file ten lines apart and source order is right there to read, here the two competing rules live in two different `.module.css` files, compiled independently and concatenated in whatever order the build tool's CSS code-splitting happens to choose. That order is an implementation detail of the bundler version in use, not a contract — exactly the kind of thing this plan has avoided leaning on everywhere else. The robust fix sidesteps the question instead of betting on an answer: give `.unplaced` *strictly higher specificity* than `.card`, so it wins regardless of which stylesheet loads first. `TaskCard` (Task 20) always renders its root as a `<div>`, so qualifying the selector as `div.unplaced` raises its specificity to (0, 1, 1) against `.card`'s (0, 1, 0) — a class-plus-type selector beats a lone class selector by the cascade's own rules, on every conformant engine, deterministically, by specification rather than by convention.

- [ ] **Step 1: Write the failing test** — `src/components/MatrixView/QuadrantPanel.test.jsx`
  ```jsx
  import { describe, it, expect, vi } from 'vitest'
  import { render, screen } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { QuadrantPanel } from './QuadrantPanel.jsx'

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  const doQuadrant = { key: 'q1', label: 'Do', meaning: 'Urgent + Important' }

  describe('QuadrantPanel', () => {
    it('renders its label, meaning, and every placed task\'s confidence and appearance count (FR-4.3)', () => {
      render(
        <QuadrantPanel
          quadrant={doQuadrant}
          tasks={[
            task({ id: 't1', text: 'Reply to clients', appearances: 2, votes: { q1: 2, q2: 0, q3: 0, q4: 0 } }),
            task({ id: 't2', text: 'Refactor auth', appearances: 4, votes: { q1: 1, q2: 3, q3: 0, q4: 0 } }),
          ]}
          onComplete={() => {}}
          onDelete={() => {}}
        />
      )

      expect(screen.getByText('Do')).toBeInTheDocument()
      expect(screen.getByText('Urgent + Important')).toBeInTheDocument()
      expect(screen.getByText('Reply to clients')).toBeInTheDocument()
      expect(screen.getByText('100% confidence · seen 2x')).toBeInTheDocument()
      expect(screen.getByText('Refactor auth')).toBeInTheDocument()
      expect(screen.getByText('75% confidence · seen 4x')).toBeInTheDocument()
    })

    it('renders unplaced tasks with an explicit "unplaced" label and the same actions, never a confidence readout (FR-4.5)', () => {
      render(
        <QuadrantPanel
          quadrant={{ key: 'q4', label: 'Eliminate', meaning: 'Not Urgent + Not Important' }}
          tasks={[]}
          unplaced={[task({ id: 't3', text: 'Read that book', appearances: 0 })]}
          onComplete={() => {}}
          onDelete={() => {}}
        />
      )

      expect(screen.getByText('Read that book')).toBeInTheDocument()
      expect(screen.getByText('unplaced')).toBeInTheDocument()
      expect(screen.queryByText(/confidence/)).toBe(null)
      expect(screen.getByRole('button', { name: 'Complete Read that book' })).toBeInTheDocument()
      expect(screen.getByRole('button', { name: 'Delete Read that book' })).toBeInTheDocument()
    })

    it('wires the ✓ and × actions to onComplete and onDelete by task id, independently (FR-4.6)', async () => {
      const onComplete = vi.fn()
      const onDelete = vi.fn()
      const user = userEvent.setup()
      render(
        <QuadrantPanel
          quadrant={doQuadrant}
          tasks={[task({ id: 't1', text: 'Reply to clients' })]}
          onComplete={onComplete}
          onDelete={onDelete}
        />
      )

      await user.click(screen.getByRole('button', { name: 'Complete Reply to clients' }))
      expect(onComplete).toHaveBeenCalledWith('t1')
      expect(onDelete).not.toHaveBeenCalled()

      await user.click(screen.getByRole('button', { name: 'Delete Reply to clients' }))
      expect(onDelete).toHaveBeenCalledWith('t1')
      expect(onComplete).toHaveBeenCalledTimes(1)
    })

    it('still renders its label and meaning — with no stray cards — when neither list has anything in it', () => {
      render(
        <QuadrantPanel quadrant={doQuadrant} tasks={[]} onComplete={() => {}} onDelete={() => {}} />
      )

      expect(screen.getByText('Do')).toBeInTheDocument()
      expect(screen.getByText('Urgent + Important')).toBeInTheDocument()
      expect(screen.queryByRole('button')).toBe(null)
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/MatrixView/QuadrantPanel.test.jsx
  ```
  Expected: fails — `./QuadrantPanel.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/MatrixView/QuadrantPanel.jsx`
  ```jsx
  import { TaskCard } from '../TaskCard/TaskCard.jsx'
  import { confidence } from '../../lib/voting.js'
  import styles from './QuadrantPanel.module.css'

  export function QuadrantPanel({ quadrant, tasks, unplaced = [], onComplete, onDelete }) {
    function actionsFor(task) {
      return (
        <>
          <button type="button" aria-label={`Complete ${task.text}`} onClick={() => onComplete(task.id)}>
            ✓
          </button>
          <button type="button" aria-label={`Delete ${task.text}`} onClick={() => onDelete(task.id)}>
            ×
          </button>
        </>
      )
    }

    return (
      <div className={styles.panel}>
        <p className={styles.label}>{quadrant.label}</p>
        <p className={styles.meaning}>{quadrant.meaning}</p>
        <div className={styles.cards}>
          {tasks.map((task) => (
            <TaskCard
              key={task.id}
              task={task}
              meta={`${confidence(task)}% confidence · seen ${task.appearances}x`}
              actions={actionsFor(task)}
            />
          ))}
          {unplaced.map((task) => (
            <TaskCard key={task.id} task={task} meta="unplaced" actions={actionsFor(task)} className={styles.unplaced} />
          ))}
        </div>
      </div>
    )
  }
  ```

  and `src/components/MatrixView/QuadrantPanel.module.css`
  ```css
  .panel {
    display: flex;
    flex-direction: column;
    gap: var(--space-sm);
    padding: var(--space-md);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
  }

  .label {
    margin: 0;
    font-weight: 700;
    font-size: var(--font-size-lg);
  }

  .meaning {
    margin: 0;
    color: var(--color-ink-muted);
    font-size: var(--font-size-sm);
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(12rem, 1fr));
    gap: var(--space-sm);
  }

  div.unplaced {
    border: 1px dashed var(--color-border);
    font-style: italic;
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/MatrixView/QuadrantPanel.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/MatrixView/QuadrantPanel.jsx src/components/MatrixView/QuadrantPanel.module.css src/components/MatrixView/QuadrantPanel.test.jsx
  git commit -m "Add QuadrantPanel: confidence/appearance readouts, Complete/Delete actions, and the FR-4.5 unplaced treatment"
  ```

---

### Task 27: `components/MatrixView/MatrixView.jsx` — the 2×2 grid, the placed/all toggle, and the matrix actions (FR-4.1, FR-4.4–FR-4.6)

**Files:**
- Create: `src/components/MatrixView/MatrixView.jsx`, `src/components/MatrixView/MatrixView.module.css`, `src/components/MatrixView/MatrixView.test.jsx`

`MatrixView` is the container Phase F has been building toward — the place every still-open FR in the 4.x range finally closes out. It assembles four `QuadrantPanel`s (Task 26) into the FR-4.1 "standard 2×2 layout" by mapping over the same `QUADRANTS` constant `QuadrantBoard` (Task 23) maps over, owns the FR-4.4 placed/all toggle, and is the third and final place `useAppState` is read directly to turn user gestures straight into dispatches — joining `Home` and `PickSession` as a top-level view that owns its own `state`/`dispatch` rather than receiving them as props.

**The toggle.** FR-4.4 asks for a "placed only" / "all tasks" switch. Nothing in this codebase has needed a `<select>` or a custom radio group so far — `Nav`, `Home`, and `ImportPanel` express every choice as plain `<button type="button">`s — and a two-option toggle is no exception. Two buttons, `aria-pressed={matrixFilter === 'placed'}` and `aria-pressed={matrixFilter === 'all'}`, wrapped in `role="group"`, is the standard WAI-ARIA "toggle button" shape: no new dependency, no local state to keep in sync (it reads `state.matrixFilter` straight), and exactly as easy to assert on — `toHaveAttribute('aria-pressed', ...)` — as everything else this plan has tested.

**The partition.** Both modes show *exactly* the same thing in the Q1–Q3 panels: `placedTasks(state.tasks).filter((task) => topQuadrant(task.votes) === quadrant.key)`. Toggling the filter doesn't change what counts as "placed in quadrant Q" — it only changes whether the *unplaced* pool becomes visible at all, and FR-4.5 is specific about *where*: "zero-vote tasks render in the **Q4 / Eliminate region**." So the only place `matrixFilter` and `quadrant.key` matter *together* is the `unplaced` prop, and only for one of the four panels: `matrixFilter === 'all' && quadrant.key === 'q4' ? unplacedTasks(state.tasks) : []`. Three panels never receive an unplaced task, in either mode; the fourth receives them only in "all tasks" mode. `QuadrantPanel`'s `unplaced = []` default (Task 26) means the other three *could* simply omit the prop — but spelling out the `[]` explicitly for every panel says "I considered this one, and there's nothing for it," the same explicitness `BatchTray` and `QuadrantBoard` chose when they pass `assignments` to every card rather than letting some skip it.

**The actions.** `onComplete` / `onDelete` resolve to `actions.completeTask` / `actions.deleteTask` — the matrix-view actions Task 8 added to the reducer (`COMPLETE_TASK` / `DELETE_TASK`: the *soft-exit* pair that flips a flag and leaves history intact), never `deleteTaskInBatch` (Task 10's batch-scoped hard removal, FR-3.7, the one `PickSession` alone dispatches). Two different verbs for two different lifecycles, reached by the same gesture on two different screens: clicking × in a pick session removes a card from *this one batch* without it ever leaving the pool; clicking × on the matrix removes it from the pool itself. `MatrixView` is the only place `completeTask` / `deleteTask` are ever dispatched from — the Complete (✓) action doesn't exist anywhere in `PickSession` at all, because finishing a task mid-session isn't a gesture the design doc names as part of that flow.

- [ ] **Step 1: Write the failing test** — `src/components/MatrixView/MatrixView.test.jsx`
  ```jsx
  import { describe, it, expect, vi, beforeEach } from 'vitest'
  import { render, screen, within } from '@testing-library/react'
  import userEvent from '@testing-library/user-event'
  import { MatrixView } from './MatrixView.jsx'
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'

  vi.mock('../../state/AppStateContext.jsx', () => ({ useAppState: vi.fn() }))

  function task(overrides = {}) {
    return {
      id: 'x', text: 'Task',
      votes: { q1: 0, q2: 0, q3: 0, q4: 0 },
      appearances: 0, deleted: false, completed: false,
      ...overrides,
    }
  }

  function stubState(overrides = {}) {
    const dispatch = vi.fn()
    useAppState.mockReturnValue({ state: { tasks: [], matrixFilter: 'placed', ...overrides }, dispatch })
    return dispatch
  }

  beforeEach(() => {
    useAppState.mockReset()
  })

  describe('MatrixView', () => {
    it('partitions placed tasks across the four quadrant panels by their top quadrant, and hides unplaced ones by default (FR-4.1, FR-4.4)', () => {
      stubState({
        tasks: [
          task({ id: 'a', text: 'Ship the release', votes: { q1: 2, q2: 0, q3: 0, q4: 0 }, appearances: 2 }),
          task({ id: 'b', text: 'Plan next quarter', votes: { q1: 0, q2: 3, q3: 0, q4: 0 }, appearances: 4 }),
          task({ id: 'c', text: 'Read that book', appearances: 0 }),
        ],
      })

      render(<MatrixView />)

      expect(screen.getByText('Do')).toBeInTheDocument()
      expect(screen.getByText('Schedule')).toBeInTheDocument()
      expect(screen.getByText('Delegate')).toBeInTheDocument()
      expect(screen.getByText('Eliminate')).toBeInTheDocument()

      const doPanel = screen.getByText('Do').parentElement
      const schedulePanel = screen.getByText('Schedule').parentElement

      expect(within(doPanel).getByText('Ship the release')).toBeInTheDocument()
      expect(within(schedulePanel).getByText('Plan next quarter')).toBeInTheDocument()
      expect(within(doPanel).queryByText('Plan next quarter')).toBe(null)
      expect(within(schedulePanel).queryByText('Ship the release')).toBe(null)
      expect(screen.queryByText('Read that book')).toBe(null)
    })

    it('reflects state.matrixFilter in the toggle\'s pressed state, and dispatches setMatrixFilter on click (FR-4.4)', async () => {
      const dispatch = stubState({ matrixFilter: 'placed' })
      const user = userEvent.setup()

      render(<MatrixView />)

      expect(screen.getByRole('button', { name: 'Placed only' })).toHaveAttribute('aria-pressed', 'true')
      expect(screen.getByRole('button', { name: 'All tasks' })).toHaveAttribute('aria-pressed', 'false')

      await user.click(screen.getByRole('button', { name: 'All tasks' }))

      expect(dispatch).toHaveBeenCalledWith(actions.setMatrixFilter('all'))
    })

    it('in "all tasks" mode, shows unplaced tasks — but only inside the Eliminate / Q4 panel (FR-4.4, FR-4.5)', () => {
      stubState({
        matrixFilter: 'all',
        tasks: [
          task({ id: 'a', text: 'Ship the release', votes: { q1: 2, q2: 0, q3: 0, q4: 0 }, appearances: 2 }),
          task({ id: 'c', text: 'Read that book', appearances: 0 }),
        ],
      })

      render(<MatrixView />)

      const doPanel = screen.getByText('Do').parentElement
      const eliminatePanel = screen.getByText('Eliminate').parentElement

      expect(within(eliminatePanel).getByText('Read that book')).toBeInTheDocument()
      expect(within(eliminatePanel).getByText('unplaced')).toBeInTheDocument()
      expect(within(doPanel).queryByText('Read that book')).toBe(null)
    })

    it('wires each card\'s Complete and Delete actions to completeTask / deleteTask, by task id (FR-4.6)', async () => {
      const dispatch = stubState({
        tasks: [task({ id: 'a', text: 'Ship the release', votes: { q1: 2, q2: 0, q3: 0, q4: 0 }, appearances: 2 })],
      })
      const user = userEvent.setup()

      render(<MatrixView />)

      await user.click(screen.getByRole('button', { name: 'Complete Ship the release' }))
      expect(dispatch).toHaveBeenCalledWith(actions.completeTask('a'))

      await user.click(screen.getByRole('button', { name: 'Delete Ship the release' }))
      expect(dispatch).toHaveBeenCalledWith(actions.deleteTask('a'))
    })
  })
  ```

- [ ] **Step 2: Run it — verify RED**
  ```bash
  npx vitest run src/components/MatrixView/MatrixView.test.jsx
  ```
  Expected: fails — `./MatrixView.jsx` doesn't exist yet.

- [ ] **Step 3: Implement** — `src/components/MatrixView/MatrixView.jsx`
  ```jsx
  import { useAppState } from '../../state/AppStateContext.jsx'
  import * as actions from '../../state/actions.js'
  import { QUADRANTS } from '../../lib/schema.js'
  import { placedTasks, unplacedTasks, topQuadrant } from '../../lib/voting.js'
  import { QuadrantPanel } from './QuadrantPanel.jsx'
  import styles from './MatrixView.module.css'

  export function MatrixView() {
    const { state, dispatch } = useAppState()
    const { matrixFilter } = state
    const placed = placedTasks(state.tasks)
    const unplaced = unplacedTasks(state.tasks)

    function tasksFor(quadrantKey) {
      return placed.filter((task) => topQuadrant(task.votes) === quadrantKey)
    }

    return (
      <div className={styles.view}>
        <div className={styles.filter} role="group" aria-label="Task filter">
          <button
            type="button"
            aria-pressed={matrixFilter === 'placed'}
            onClick={() => dispatch(actions.setMatrixFilter('placed'))}
          >
            Placed only
          </button>
          <button
            type="button"
            aria-pressed={matrixFilter === 'all'}
            onClick={() => dispatch(actions.setMatrixFilter('all'))}
          >
            All tasks
          </button>
        </div>
        <div className={styles.grid}>
          {QUADRANTS.map((quadrant) => (
            <QuadrantPanel
              key={quadrant.key}
              quadrant={quadrant}
              tasks={tasksFor(quadrant.key)}
              unplaced={matrixFilter === 'all' && quadrant.key === 'q4' ? unplaced : []}
              onComplete={(taskId) => dispatch(actions.completeTask(taskId))}
              onDelete={(taskId) => dispatch(actions.deleteTask(taskId))}
            />
          ))}
        </div>
      </div>
    )
  }
  ```

  and `src/components/MatrixView/MatrixView.module.css`
  ```css
  .view {
    display: flex;
    flex-direction: column;
    gap: var(--space-lg);
    padding: var(--space-lg);
  }

  .filter {
    display: flex;
    gap: var(--space-sm);
    align-self: flex-start;
  }

  .filter button {
    font: inherit;
    color: var(--color-ink);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    padding: var(--space-xs) var(--space-md);
    cursor: pointer;
  }

  .filter button[aria-pressed='true'] {
    background: var(--color-ink);
    color: var(--color-paper);
  }

  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--space-md);
  }
  ```

- [ ] **Step 4: Run it — verify GREEN**
  ```bash
  npx vitest run src/components/MatrixView/MatrixView.test.jsx
  ```
  Expected: `Test Files  1 passed (1)`, `Tests  4 passed (4)`.

- [ ] **Step 5: Commit**
  ```bash
  git add src/components/MatrixView/MatrixView.jsx src/components/MatrixView/MatrixView.module.css src/components/MatrixView/MatrixView.test.jsx
  git commit -m "Add MatrixView: 2x2 grid, placed/all toggle, and the matrix-scoped Complete/Delete dispatches (FR-4.1, FR-4.4-FR-4.6)"
  ```

---

## Phase G — Wiring & manual verification

Two tasks close out the plan. `App` (Task 28) is the wiring — replacing Task 0's one-line placeholder with the real router the design doc named from the start, now that every piece it routes between actually exists. Task 29 is the manual pass §8 calls a *required* step: the two things jsdom structurally cannot exercise — the real File System Access round-trip and the drag-and-drop feel — verified by a human, in a real browser, against the real app this plan has now fully assembled.

### Task 28: `src/App.jsx` — `AppStateProvider`, the FR-1.5 file gate, and the view router

**Files:**
- Modify: `src/App.jsx`
- Create: `src/App.module.css`

This is the task Task 0's placeholder has been waiting for. With all four routable views, `Nav`, `FileGate`, and `Banner` now built and independently tested, `App.jsx` can finally become what the design doc names it as: the thing that "mounts `AppStateProvider`; renders current view + nav + error banner" (design doc §3).

Two structural facts shape it. First, `useAppState` throws when called outside an `AppStateProvider` (Task 13 tests this directly) — and `App` is the component that *mounts* the provider, so `App` itself can never be the component that *reads* from it; some child must. This plan names that child `Shell` and defines it in the same file: the design doc's file layout names only `App.jsx` for this role, with no sibling file, and `Shell` is small enough — about a dozen lines — that splitting it out would be its own kind of premature ceremony. Second, the routing condition *is* FR-1.5's gate, restated as a boolean: while `state.fileHandle === null`, `FileGate` is "the only view reachable" (FR-1.5) — no `Nav`, nothing else beneath the banner; the moment a file is open, `Nav` becomes the persistent bar the design doc calls it (§4, "Nav / shared"), and `state.view` selects which of the four routable views renders below it.

That view selection is a `switch` over `state.view` — the same shape `appReducer` (Phase B) already uses for "pick behavior by string key," the least surprising choice for a reader who's just spent five phases inside that reducer. It is deliberately *not* a lookup table of components (`{ home: Home, import: ImportPanel, ... }` then `<Views[state.view] />`) — that would be one more layer of indirection over four `case` branches that can never grow a fifth (the design doc names exactly five views total, and the fifth, `FileGate`, is reached by a wholly different gate, not by `state.view`), trading directness for a generality nothing here will ever exercise.

**Why this task has no test.** Every branch `Shell` can take renders a component that already carries its own full, independent test suite — `FileGate`, `Home`, `ImportPanel`, `PickSession`, `MatrixView`, `Nav`, and `Banner` are all behaviorally tested elsewhere, and the values driving the branches (`state.fileHandle`, `state.view`) are pinned down completely by the reducer's own tests (Task 7). What's left here is pure routing — two conditions over already-validated values. Testing it honestly would mean mocking `useAppState` *and* all seven child components down to bare stand-ins: a wall of `vi.mock` calls in service of asserting a three-branch `switch` and a ternary — exactly the "padding the plan with assertions that test nothing" this plan's own overview already warns away from. The thing actually worth knowing about this wiring — does the right screen *really* appear, in a real browser, as a real person clicks through it — is precisely what Task 29 is for; this task folds its correctness into that walkthrough rather than faking a verdict here with seven mocks standing in for components that already speak for themselves.

- [ ] **Step 1: Implement** — replace the placeholder body of `src/App.jsx`
  ```jsx
  import { AppStateProvider, useAppState } from './state/AppStateContext.jsx'
  import * as actions from './state/actions.js'
  import { Banner } from './components/shared/Banner.jsx'
  import { Nav } from './components/Nav/Nav.jsx'
  import { FileGate } from './components/FileGate/FileGate.jsx'
  import { Home } from './components/Home/Home.jsx'
  import { ImportPanel } from './components/ImportPanel/ImportPanel.jsx'
  import { PickSession } from './components/PickSession/PickSession.jsx'
  import { MatrixView } from './components/MatrixView/MatrixView.jsx'
  import styles from './App.module.css'

  function viewFor(view) {
    switch (view) {
      case 'home': return <Home />
      case 'import': return <ImportPanel />
      case 'pick': return <PickSession />
      case 'matrix': return <MatrixView />
      default: return null
    }
  }

  function Shell() {
    const { state, dispatch } = useAppState()
    const fileOpen = state.fileHandle !== null

    return (
      <div className={styles.shell}>
        <Banner error={state.error} onDismiss={() => dispatch(actions.clearError())} />
        {fileOpen && <Nav />}
        {fileOpen ? viewFor(state.view) : <FileGate />}
      </div>
    )
  }

  export default function App() {
    return (
      <AppStateProvider>
        <Shell />
      </AppStateProvider>
    )
  }
  ```

  and `src/App.module.css`
  ```css
  .shell {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
  }
  ```

- [ ] **Step 2: Verify the real build still succeeds** — now with every view wired in instead of a placeholder div
  ```bash
  npm run build
  ```
  Expected: output ending in `✓ built in <N>ms` and a `dist/` directory — proves every import path in `Shell` resolves, every name it references is actually exported, and the whole tree bundles cleanly. (This is the same check Task 0 ran against the placeholder; running it again here is what confirms the swap didn't break anything `vitest` wouldn't catch — e.g., a typo'd import path, since component test files mock their way around most of `App`'s actual imports.)

- [ ] **Step 3: Commit**
  ```bash
  git add src/App.jsx src/App.module.css
  git commit -m "Wire up App: AppStateProvider, the FR-1.5 file gate, and the view router (replaces the Task 0 placeholder)"
  ```

---

### Task 29: Manual verification — the File System Access round-trip and the drag-and-drop feel

**Files:** None — this task changes no code. It produces a verdict, not a diff: either everything below holds and the app is ready for real use, or it surfaces a concrete follow-up (a bug to fix, filed against whichever already-committed task actually owns the broken behavior — this task only *finds*, it doesn't change).

Every other task in this plan ends in `npx vitest run` because jsdom can verify almost everything an Eisenhower matrix picker does. *Almost.* The design doc's testing strategy (§8) names exactly two things that fall outside that "almost" — "the actual `showOpenFilePicker` / `showSaveFilePicker` / write round-trip and the drag-and-drop feel" — and is explicit that the plan must "call this out as a required step rather than assuming it away." `persistence.js` (Task 6) was unit-tested against a *hand-built fake* `FileSystemFileHandle`, precisely because jsdom doesn't implement the File System Access API at all; every drag gesture in Phase E (Tasks 21–25) was exercised by firing `dragstart`/`dragover`/`drop` events directly, precisely because jsdom dispatches those without ever running a browser's native drag machinery. Both choices were the right call for *automated* coverage — and both leave a real gap that only a human, in a real Chromium browser, clicking through the real app, can close. This task is that close.

Three groups of checks, run in order — each builds the state the next one needs:

- [ ] **Setup.** `npm run dev` and open the printed local URL in **Chrome** (the File System Access API is Chromium-only; `browserSupport.isSupported()` — already covered by `FileGate.test.jsx`'s mocked branch — is what stands between every other browser and a wall of "unsupported" text, so confirming *that* message appears in Firefox or Safari is a worthwhile aside here, not a repeat of anything `vitest` already checked).

- [ ] **A. The File System Access round-trip (§8).**
  - [ ] With no file open, confirm `FileGate` is the *only* thing on screen (FR-1.5) — no `Nav`, no other view peeking through.
  - [ ] Click "New file": the native **save** picker (`showSaveFilePicker`) appears; create e.g. `eisen-test.json`. Confirm the app lands on `Home` showing an empty pool, and that the file now exists on disk holding `createInitialState()`'s exact shape — `{ "tasks": [], "sessions": [] }`.
  - [ ] Paste a short markdown checklist into Import; confirm the parsed tasks land in the pool *and* the on-disk file updates to include them — the write half of the round-trip, in miniature, exactly as `dispatchWithPersistence` (Task 13) was designed to guarantee.
  - [ ] Run one full session — start, place every surviving card across a batch or two, submit, end — so `tasks[].votes` / `.appearances` and `sessions[]` all gain real entries.
  - [ ] **Close the tab entirely**, relaunch `npm run dev`, and click "Open file": the native **open** picker (`showOpenFilePicker`) appears; select the same file. Confirm *everything* survived — every task, every vote, every appearance count, every session entry, byte-for-byte equivalent to where you left off. This is the round-trip the whole architecture (design doc §5's persist-before-commit sequence) exists to guarantee, finally observed end-to-end rather than asserted piece-by-piece against a fake handle.
  - [ ] Open that JSON file directly in a plain text editor and hand-edit something small — change a task's text, say (NFR-4 calls for "a durable, hand-editable local JSON file," and this is the one place that promise either holds or doesn't). Re-open it through the app and confirm the edit is picked up cleanly.

- [ ] **B. The drag-and-drop feel (§8).**
  - [ ] Drag a tray card onto an empty quadrant slot. Confirm: the browser's native drag ghost appears: the slot accepts the drop and shows the card; and the tray's own copy immediately dims and stops being draggable — the "exactly one draggable representation per task" rule (Task 21's framing), *felt* under a real pointer rather than asserted through a fired event.
  - [ ] Drag a *placed* card's slot preview onto a different empty slot. Confirm reassignment (FR-3.6) happens in one motion: old slot empties, new slot fills, nothing flickers in between.
  - [ ] Drag a placed card's slot preview onto an *occupied* slot. Confirm the browser shows a "drop not allowed" cursor and nothing changes (FR-3.5) — `QuadrantSlot`'s occupancy check (Task 22) refusing the native drag, not just the synthetic one.
  - [ ] Drag a placed card's slot preview back onto the tray. Confirm it lands back in the tray, undimmed and draggable again — the unassign gesture (Task 25's `handleDropToTray`), completing the full cycle: tray → slot → tray.
  - [ ] Delete tray cards one at a time down to zero. Confirm "Next batch" enables the instant the *remaining* cards are all placed — including at zero remaining, FR-3.8's vacuous-truth edge (`0 === 0`) that Task 25 relies on rather than special-cases.

- [ ] **C. Visual spot-checks no assertion can make.**
  - [ ] In Matrix view, switch to "all tasks." Confirm Q4/Eliminate's unplaced cards render with a visibly dashed border and italic text — distinct at a glance from every placed card on screen. This is the live verdict on Task 26's specificity reasoning (`div.unplaced` vs. `TaskCard`'s `.card`): either the dashed border wins the cascade in a real stylesheet, the way the spec says a class-plus-type selector must, or it doesn't — and only a rendered page can say which.
  - [ ] Eyeball the warm-paper palette and monospace type scale across all five views. Task 14 deliberately left its hex values open to taste ("implementers should feel free to nudge specific hex values to taste during manual polish") — this is that moment, not before.

- [ ] **Record the result.** If every check above holds, the app is complete and ready for real use — the plan's job is done. If something doesn't, write down exactly what you saw vs. expected and which already-committed task owns the behavior; that note is the seed of the very next bite-sized fix, planned and TDD'd the same way everything before it was.

---

## Plan self-review

A plan that claims to cover a PRD should be able to prove it, not just assert it. Before calling this document done, it's worth running the same kind of check a careful reviewer would run — and recording what that check found, so a future reader doesn't have to take "every requirement is covered" on faith.

### FR/NFR coverage

The PRD (`docs/eisenhower-matrix-prd.md` lines 115–161, 217–222) names 32 functional requirements (FR-1.1 through FR-6.1, grouped into six feature areas) and six non-functional requirements (NFR-1 through NFR-6). The following map was derived by grepping every `FR-` / `NFR-` citation in this plan and tracing each to the task(s) that substantively implement *and* test it.

**File management (FR-1.1–1.5).** The persisted shape FR-1.1 promises ("initialized to an empty state") is pinned once by `lib/schema.createInitialState` (Task 1), then read, written, and round-tripped by `lib/persistence.js`'s four File-System-Access primitives (Task 6: FR-1.1's create, FR-1.2's open, FR-1.3's pretty-printed format, FR-1.4's single-write-and-close). `appReducer`'s `OPEN_FILE` action (Task 7) and `FileGate`'s New-file / Open-file flows (Task 17) wire those primitives to the UI, completing FR-1.1 and FR-1.2 end to end. FR-1.5 — the gate itself — runs through `AppStateContext`'s `fileHandle === null` check (Task 13), is realized in the real router (Task 28), and its live round-trip verdict lands in Task 29.

**Import (FR-2.1–2.6).** `lib/parseImport.js` (Task 2) implements the parsing rules themselves — one task per non-empty line, checkbox/bullet/whitespace stripping, blank-input handling (FR-2.1–2.3, FR-2.6). `ImportPanel` (Task 19) wraps them in the paste-textarea UI and surfaces FR-2.5's "appended, never deduplicated" semantics. FR-2.4's task-shape contract (the fields every newly-created task must carry) is pinned by `lib/schema.createTask` (Task 1) and exercised through `appReducer`'s `IMPORT_TASKS` (Task 8).

**Pick session (FR-3.1–3.11).** `lib/sampling.drawBatch` (Task 3) supplies the uniform draw FR-3.2 specifies. `appReducer`'s session-lifecycle reducers (Tasks 9–11) and the two components that call into them — `Home` starting a session (Task 18) and `PickSession` running and re-drawing one (Task 25) — together enforce FR-3.1's start condition, FR-3.3's floor check ("at every draw, not only the first" — design doc §7 ambiguity 3), and FR-3.9's submit-time tally-and-reset. The drag-and-drop UI — `TaskCard`, `BatchTray`, `QuadrantSlot`, `QuadrantBoard`, `BacklogSidebar`, `PickSession` (Tasks 20–25) — and `appReducer`'s batch-scoped actions (Task 10) implement placement, reassignment, occupancy, and live deletion (FR-3.4–FR-3.8, FR-3.10), with `Nav`'s session-count badge (Task 16) and `appReducer`'s `END_SESSION` (Task 9) closing FR-3.11.

**Matrix (FR-4.1–4.6).** `lib/voting.js` (Task 4) supplies FR-4.2's plurality rule and FR-4.4's confidence/appearance derivations; `TaskCard` (Task 20) provides FR-4.3 and FR-4.6 the shared meta/action slots both its callers fill. `MatrixView` and `QuadrantPanel` (Tasks 26–27) assemble the grid (FR-4.1), the per-card readouts (FR-4.3), the placed/all toggle and unplaced treatment (FR-4.4, FR-4.5), and the Complete/Delete dispatches (FR-4.6) — which resolve to `appReducer`'s `COMPLETE_TASK` / `DELETE_TASK` pair (Task 8), the soft-exit actions `MatrixView` uses *instead of* FR-3.7's batch-scoped delete, a distinction Task 27 draws out explicitly and by name.

**Home (FR-5.1–5.3).** All three close in `Home` (Task 18): summary metrics (FR-5.1), per-quadrant placed counts (FR-5.2, backed by `lib/voting.placedCountsByQuadrant` from Task 4), and the recent-sessions list (FR-5.3). FR-5.2 is cited a second time in Task 24 — not because `BacklogSidebar` implements it too, but to record why it deliberately doesn't: "FR-5.2 scopes that to the home view... adding it here would mean inventing UI the spec never asks for." The same scoping discipline runs in the other direction in Task 27, where `MatrixView` declines FR-3.7's batch-scoped delete in favor of its own soft-exit pair.

**Tie-break (FR-6.1).** `lib/voting.topQuadrant`'s canonical-order rule (Task 4) — q1 through q4, first-plurality wins ties — is the complete requirement, tested by name.

**NFR-1 (Chromium-only, graceful elsewhere).** `lib/browserSupport.isSupported` (Task 5) and `FileGate`'s unsupported-browser branch (Task 17). Task 29 adds the one manual aside this plan asks for outside Chrome — confirming the unsupported message appears in Firefox or Safari, since jsdom can't run a real browser engine to verify it.

**NFR-2 (Persistence — no silent data loss).** `appReducer`'s pure file-lifecycle reducers (Task 7), wired through `AppStateContext`'s persist-before-commit dispatch wrapper (Task 13) — the architectural guarantee this entire plan is built around, and the thing Task 29's full-session round-trip exists to confirm in a real browser against a real file system handle.

**NFR-3 (Scale — ~400 tasks, linear operations).** Deliberately has no dedicated task or test. The design doc (§1.4) establishes that the natural, simplest implementation of every pool operation this plan builds — `activeTasks`, `placedTasks`, `unplacedTasks`, sampling, tallying, matrix grouping — is already a single-pass linear scan, and says outright that "no memoization, virtualization, or indexing is needed." This plan satisfies NFR-3 *by construction*: by faithfully building what the design doc specified, the most direct way each task's tests allow, rather than by adding a verification step that could only re-confirm what the design already guarantees.

**NFR-4 (Legibility — durable, hand-editable JSON).** `styles/tokens.css`'s warm-paper palette and monospace type scale (Task 14) for the on-screen half; the hand-edit-and-reload check in Task 29's manual pass for the file-format half — the one place the "durable, hand-editable" promise either holds in a real text editor or doesn't.

**NFR-5 (No new runtime dependencies).** Named explicitly in Task 14, the moment a project most often reaches for a component library, and held to throughout: no task in this plan adds a package beyond the Vite/React/Vitest/RTL toolchain Task 0 installs once, up front.

**NFR-6 (Single-file artifact).** Correctly absent. The design doc (§0) rules it "stale and contradictory," superseded by the multi-file Vite+React architecture the rest of the PRD and the approved design both assume, and this plan follows that ruling rather than re-litigating it.

**One real gap surfaced and was fixed in place.** FR-4.2 (the plurality-quadrant rule) was fully implemented and tested — `topQuadrant` in Task 4 and exercised throughout `MatrixView`'s partitioning in Task 27 — but never named by number anywhere. That was a citation gap, not a coverage gap. Task 4's "most votes" test description (line 429) now reads `'returns the quadrant with the most votes — the "plurality-winning quadrant" FR-4.2 requires every voted-on task to surface in'`, closing it.

### Internal consistency checks

**Stray markers.** A scan for `TODO` / `FIXME` / `XXX` / `TBD` / `placeholder` returns zero hits for the first four and ten for the last — all ten legitimate. Nine name the literal placeholder scaffold Task 0 creates on purpose (so `npm run build` has something to bundle while Phases A–F are under construction) and Task 28 replaces on purpose once every view it routes between actually exists; the cross-references run from Phase C's intro and Task 0's own step through Phase G's intro and Task 28's prose and commit message, every single one pointing at the same numbered, TDD'd swap. The tenth is `ImportPanel`'s actual HTML `placeholder=` attribute (Task 19's textarea markup) — ordinary UI, coincidentally sharing the word. Nothing in this plan defers work via a marker that isn't itself a planned, numbered step.

**Task numbering.** Tasks run 0 through 29, sequential, no gaps, no repeats — confirmed by extracting all `### Task N` headings from the document and reading off the sequence.

**Files vs. commit consistency.** Every task's declared `Files:` header matches what its final `git add` actually stages. Two consistent conventions span the 30 tasks — Task 0's scaffold uses a directory-level `git add src/` that legitimately covers every individually-declared `src/*` file (plus the expected `package-lock.json` npm artifact); the six `lib/*` tasks (1–6) declare test files via a separate `- Test:` line rather than folding them into `- Create:`, and each task's `git add lib/` covers both. A cross-check script verified both conventions account for every declared file with zero real mismatches.

---

## Executing this plan

Work the tasks in order, 0 through 29. The dependency chain in "How this plan is organized" is real, not advisory: `lib/voting.js` (Task 4) needs `lib/schema.js`'s `QUADRANTS` (Task 1); `appReducer` (Tasks 7–11) needs every `lib/*` selector it calls to already exist and be trustworthy; every component from Phase C onward needs `AppStateContext` (Task 13) to mount against. Skipping ahead means either stubbing things this plan never asks you to stub, or discovering the dependency mid-task with a half-written test that can't pass yet.

Within each task, **never skip the RED step.** A test that passes before its implementation exists isn't testing what you think it's testing — it's either asserting something already true (and therefore worthless) or it isn't running at all (a typo'd import, a `describe` that never executes, a syntax error swallowed at parse time). The five-step shape — write the failing test, *run it and read the failure*, implement, *run it and read the exact pass count*, commit — exists because each verification step catches a different way the previous one could have lied to you. The plan gives you the exact command and the exact expected output for both runs; if what you see doesn't match, stop and find out why before moving on.

Where this plan and the design doc seem to disagree, **the design doc wins.** This plan is an *implementation* of that design, and any tension between them means either this plan misread something (fix the plan to match) or the design doc's own stated ambiguities (§7) are the actual source, in which case the design doc's resolution of that ambiguity is the one to follow. Where neither document resolves something a task needs to decide — a hex value in the palette, a transition timing, an exact pixel gap — the task says so explicitly and leaves it to taste. That's a deliberate seam, not an oversight to paper over with false precision.

Phase G's two tasks are different in kind from the other 28. Task 28 is the last piece of code. Task 29 is the only task that produces a verdict instead of a diff, and it shouldn't feel optional because it has no `git commit` at the end — it's the one place this plan asks a human to confirm, in a real Chromium browser, the two things the design doc named up front as structurally untestable in jsdom (§8): the File System Access round-trip and the drag-and-drop feel. If it surfaces a problem, that problem gets planned and TDD'd as its own bite-sized follow-up — the same way every line of this plan was — not patched in place by hand and called done.
