# Task 05 Completion Report

**Status: Complete** — 17 November 2026

Task 05 had two parts:

- **Part A — Corrections:** fix the issues raised in the Task 04 review.
- **Part B — New feature:** add an opt-in local JSON Server mode for development, so the real interface can load, add, edit, toggle, and delete tasks through `GET`/`POST`/`PATCH`/`DELETE`.

The normal development run and the deployed build are unchanged and still use browser `localStorage`. The API mode only turns on when the app is started with `--mode mock`.

---

## Part A — Task 04 corrections

The Task 04 review raised one problem: **preview status and keyboard focus** (A1). It is fixed.

| Problem from review | Fix |
| --- | --- |
| After a sample load/retry, the status did not announce the finished state, and Retry could steal keyboard focus after the user had moved on. | The status region now stays mounted and reads `2 sample tasks ready to preview.` or `No sample tasks available.` Retry returns focus to **Load sample tasks** only when the focused Retry button disappears; it never grabs focus after the user moves elsewhere. |

- Fix commit: `cfad86ff027f0d5d072b152ee6ee9d604f02913c` — `fix Task 04 preview status and retry focus`
- Evidence commit: `de6576a320cd6f9918b3622c3268e35455eea4d3` — `record Task 04 correction evidence and learning`

**Browser evidence (Chrome 157.0.8103.39, controlled HTTP `500 → 200`):**

- Two-sample case: status text shown, active element **Load sample tasks**, next Tab lands on the first preview checkbox.
- Empty case: `No sample tasks available.`, active element **Load sample tasks**, next Tab lands on `BODY`.

Full evidence is in `task report/task-04-completion-report.md` under *Task 04 review correction (17 November 2026)*.

---

## Part B — Local JSON Server mode

### What it does

When you run the app with `--mode mock`, tasks are stored by a local JSON Server instead of `localStorage`:

- One `GET /tasks` on mount, plus manual **Retry loading** / **Reload tasks**.
- Add uses `POST /tasks`; toggle and edit use `PATCH /tasks/:id`; delete uses `DELETE /tasks/:id`.
- The task returned by the server (including its generated ID) becomes the new source of truth.
- Inputs and responses are validated before any state changes.
- Controls disable while loading/saving, with `role="status"` messages such as `Saving edit…` and `role="alert"` errors.
- Failures never change the task list or drafts. Failures offer **Retry this change** (definite errors) or **Reload tasks** (uncertain writes).
- Sample-task import and `localStorage` are not used in this mode.

### Setup

Versions: Node `v22.12.0`, npm `10.9.0`, Vite `8.3.2`, React `19.2.8`, JSON Server `1.0.0-beta.15` (pinned in `mock/package.json`), Chrome `157.0.8103.39`.

```bash
cd task_1/task-tracker
npm install
npm --prefix mock install
```

Terminal 1 — start the API:

```bash
npm --prefix mock run api
```

Terminal 2 — start the app in API mode:

```bash
npm run dev -- --mode mock
```

Open `http://127.0.0.1:5173/susanoox/`. The API runs at `http://127.0.0.1:3001/tasks`.

The first API start copies `mock/db.seed.json` to the ignored `mock/db.json`. Delete `mock/db.json` to reset. Normal `npm run dev` and the deployed build stay in browser/localStorage mode and never need JSON Server.

### Seed data

`mock/db.seed.json` stores the three records under a `tasks` key, so `GET /tasks` returns exactly these:

```json
{
  "tasks": [
    { "id": "t1", "title": "Practise fetch", "completed": false, "priority": "high" },
    { "id": "t2", "title": "Check a failed save", "completed": true, "priority": "medium" },
    { "id": "t3", "title": "Practise fetch", "completed": true, "priority": "low" }
  ]
}
```

### How data flows

1. `src/main.jsx` sets `dataMode="api"` only when `import.meta.env.DEV && import.meta.env.MODE === 'mock'`; otherwise `dataMode="browser"`.
2. `App.jsx` receives `dataMode` and `taskApi`. In API mode it skips the browser-storage effect and hides sample import.
3. On mount, one `GET /tasks` runs. The response must be a valid, duplicate-free task array. A sequence number stops an older GET from overwriting newer tasks.
4. `POST`/`PATCH`/`DELETE` replace the local record with the server's confirmed record; only allow-listed fields are sent and IDs are URL-encoded.
5. View controls stay pure and derived; counts describe the whole API-backed list even when filters hide rows.

### Failure handling

| Failure | What the user sees | How they recover |
| --- | --- | --- |
| Initial GET fails | Alert: `Could not reach the local API. Check that JSON Server is running. Tasks cannot be changed until the list loads.` Controls stay disabled. | **Retry loading** repeats the GET. |
| POST/PATCH/DELETE HTTP error | Alert names the HTTP status and says `Your list and drafts are unchanged. You can retry this change or reload tasks.` Drafts stay intact. | **Retry this change** repeats the same write; **Reload tasks** fetches fresh state. |
| Write fails at network level | Alert says `The result is uncertain. Reload tasks from the API before trying again.` | **Reload tasks** only; **Retry this change** is hidden because the write may already have applied. |
| Bad JSON / unexpected schema | Specific `json`/`validation` message; no state change. | Definite failures can retry; uncertain writes offer reload. |
| Two loads at once | Sequence guard ignores the older response. | Newer successful response wins. |

No automatic retries or polling were added.

---

## Difficulties encountered

These are the real problems hit while building and testing Task 05:

1. **PowerShell JSON quoting.** A first inline `curl` `POST` failed with `Expected property name or '}' in JSON at position 1` because PowerShell mangled the inline JSON. Fixed by writing the body to a file and using `--data-binary @post-task.json`.
2. **CORS on faked HTTP 500s.** When the browser harness fulfilled a request with a synthetic `500`, the browser turned it into a CORS network error instead. Fixed by adding `Access-Control-Allow-Origin: *` to the fulfilled response.
3. **JSON Server `--watch` missed seed resets.** Restarting was needed after resetting `mock/db.json`, because `--watch` did not notice an external `Copy-Item` overwrite of the file.
4. **Uncertain network writes.** A write that fails at the network layer may still have reached the server. Treated it as *uncertain*: hide **Retry this change** and only offer **Reload tasks**, so a write is never blindly repeated.
5. **Stale GET responses.** Two concurrent loads could let an older `GET` overwrite newer data. Fixed with a load sequence number that discards older responses.
6. **Ambiguous `Priority` label in tests.** The add form and the edit form both expose a `Priority` control, which broke label queries. Fixed by scoping the Testing Library queries to the correct form.

---

## Verification

### Automated checks

`npm test`:

- Node logic tests: **128 passed, 0 failed**.
- UI (jsdom) tests: **34 passed, 0 failed** (3 files).
- New test files: `tests/taskCrudApi.test.js`, `tests/ui/local-api.test.jsx`.

Other commands:

- `npm run lint` — passed, no errors.
- `npm run build` — passed; `dist/assets/index-CRm7aW1D.js` 251.05 kB (gzip 76.50 kB), `index-BzHoi5tx.css` 13.23 kB (gzip 3.62 kB).
- `npm run demo` — passed.

_Re-run at final review: tests, lint, and build all passed again and reproduced the same bundle names._

### Real-browser checks (Chrome 157.0.8103.39 via CDP)

- **Initial load:** while the first GET was held, the UI showed `Local API mode`, `Loading tasks…`, all controls disabled, no sample-import region. Releasing the GET showed the three seed rows with `Total: 3`, `Pending: 1`, `Completed: 2`, `Showing 3 of 3 tasks`.
- **CRUD through the real UI:**

  | Action | Pending text seen | Result | Server |
  | --- | --- | --- | --- |
  | Add `Write CDP evidence`, high | `Saving new task…` | New row, `Total: 4` | `POST` 201, generated id `VK3dAhXAInE` |
  | Toggle `t1` | `Saving completion change…` | `Completed: 3` | `PATCH /tasks/t1` 200 |
  | Edit `t2` → `Check a failed save - edited`, high | `Saving edit…` | New title/priority | `PATCH /tasks/t2` 200 |
  | Delete added task | `Saving deletion…` | 3 rows, `Total: 3` | `DELETE /tasks/VK3dAhXAInE` 200 |

- **HTTP 500 on edit:** alert `The local API rejected the change with HTTP 500.` plus `Your list and drafts are unchanged. You can retry this change or reload tasks.` The editor stayed open with its draft; **Retry this change** then succeeded.
- **Network failure on write:** alert `Could not reach the local API. Check that JSON Server is running.` and `The result is uncertain. Reload tasks from the API before trying again.` **Retry this change** was absent; **Reload tasks** restored three enabled rows.
- **Initial GET failure:** alert `... Tasks cannot be changed until the list loads.` with **Retry loading**, which restored all rows.
- **Stale GET:** held two GETs; newer returned `FRESH FROM NEWER GET`, older returned server data. The newer title and `Total: 1` remained.
- **Default browser mode with JSON Server stopped:** showed four rows, `Import sample tasks`, and the browser-storage footer; no `Local API mode` text and no requests to port 3001.

No application defects were found. The only harness issues were the CORS and `--watch` caveats listed under difficulties.

### Deployed smoke check

GitHub Actions run `44114152577` for commit `240a0b570b0c8db8f33ec369e09234a59fcc10bf` completed `success`. The deployed app at <https://ShreyaPradeepKumar.github.io/susanoox/> was then checked:

- Correct title/heading/footer; no `Local API mode`; no requests to port 3001.
- Bundles `index-CRm7aW1D.js` and `index-BzHoi5tx.css` returned HTTP 200.
- Sample import present: `Load sample tasks` → `5 sample tasks ready to preview.`; JSONPlaceholder requests were 0 before click and 1 after.
- Add/toggle/edit/delete worked and persisted across a refresh.
- No console/page errors; no horizontal overflow at 320px, 375px, or 1280px.
- Minor, non-app issue: `/favicon.ico` returned 404; left unchanged.

---

## Known limitations

- Local API mode is **development-only**; the deployed Pages build cannot reach `127.0.0.1:3001` and stays on `localStorage`.
- JSON Server has no authentication and is a local mock, not a production backend.
- Multi-tab coordination is unsupported in both modes.
- Only Chrome was tested on real hardware; Firefox, Safari, Edge, and physical mobile were not.
- If JSON Server is not running, mock mode shows the friendly network alert and refuses changes until the list loads.

## Learning and assistance

- Gating on **both** Vite dev status and explicit mode prevents production from ever entering mock mode by accident.
- A write that fails at the network layer must be treated as *uncertain*, not failed.
- Sequencing async GETs stops older responses from overwriting newer state.
- Scoping label queries matters when two forms share a `Priority` control.
- Used opencode/ChatGPT for implementation, test debugging, and the CDP browser harness; every command, output, and change was reviewed before committing.
- No external code was copied and no secrets were added.

## Submission

- Repository: <https://github.com/ShreyaPradeepKumar/susanoox>
- Deployed app: <https://ShreyaPradeepKumar.github.io/susanoox/>
- Task 05 implementation commit: `2477468b4f2f4272b22931e0a600af39acf8e549` — `add local JSON Server CRUD mode`
- Setup/verification docs: `240a0b570b0c8db8f33ec369e09234a59fcc10bf` — `document Task 05 setup and verification`
- Deployed smoke record: `b2c4d94cfa3b87e32eb4fb5ad2069fe5d7ff89f8` — `record deployed Task 05 smoke check`
- README: `task_1/task-tracker/README.md`
- This report: `task report/task-05-completion-report.md`
