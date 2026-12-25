# SPEC-002. CivilCraft: Editing the Model with Add-ons (add-on model write API)

- **ID:** SPEC-002
- **Date:** 2026-12-25
- **Status:** draft, implementation required
- **Task type:** extension API (app-level add-on API) + permissions + history integration + demo add-on + tests
- **Baseline version:** CivilCraft 0.16 (sources: `civilcraft/`, local shell `devshell/`)
- **Related specification:** `ТЗ-001-редактирование-точек-топоповерхности-CivilCraft.md` (for style and acceptance criteria)
- **Family specification:** `civilcraft/app/addons.js` (file header, A.2/A.3/A.6/A.8, add-on API 1.5), `civilcraft/devshell/site/assets/help/common/addons-basics.md`

## 1. Request summary and current state

CivilCraft **already has a full-fledged add-on (plugin) system**, shared across all eight applications of the CadCraft family:

- `civilcraft/app/addons.js` — `AddonLoader` (discovery, `addon.json` validation, loading and activation, error isolation, 10 s timeout), `checkManifest`, `cleanAddonData`, `baseApi`, `sharedApi`, `hostApi`;
- `civilcraft/app/addons/trust.js` — Ed25519 signature verification of installed packages, `installTrust`, `bundledOnly`, `NO_PACKAGES`;
- `civilcraft/devshell/site/assets/js/app-addons.js` — shell startup of the loader, `apiVersion: "1.5"`, `makeApi: (base, addon) => sharedApi(base, addon, registry)`;
- `civilcraft/app/addons/index.json` — list of bundled add-ons, currently empty (`{"addons": []}`);
- `civilcraft/app/addon-job-worker.js` — running add-on code in a Worker via `api.jobs.run`;
- `civilcraft/devshell/index.html` — config `<script type="application/json" id="cc-addons">{"app":"civilcraft",…,"apiVersion":"1.5"}</script>`; `devshell/serve.mjs` maps `/assets/apps/civilcraft/dev/…` to `app/`, so a local add-on is picked up without a build.

**Problem:** add-ons can add buttons, panels, and import/export handlers and **read** the open project, but have no official API for **modifying** it. The reason is that in `civilcraft/app/civilcraft.js:1014` the model host is declared read-only:

```js
window.ccAddonModel = {
  current: () => ({ name: ST.project.state.name || '' }),
  read: (fn) => fn(ST.project),
};
```

At the same time, `read(fn)` passes the **live object `ST.project`**, so technically an add-on can call `p.change(...)` and the model will change — including undo, autosave, and redraw. But this is an incidental "loophole", not a contract: there is no manifest permission, no argument validation, no undo-step attribution, no file stamp, and any future hardening of `read` will break such add-ons.

Separately, there is no app-level API (item A.3 of the specification): the shell passes only `sharedApi` and does not give CivilCraft the ability to add its own permission-checked methods, as is already done in CadCraft/BimCraft (`"addons": "own"`, `addons/cadcraft-api.js`).

**What is already ready for reuse and needs NO changes:** `Project` (`app/project.js`) already provides transactional editing methods, each creating exactly one Undo step and calling `touch('change')`; this event already has `refresh()` (`civilcraft.js:1003`), autosave (`:1018`), `mountUndoHook` (`:1029`), dispatch of `cc-addon-model-changed` (`:1001`), and `rebind()` on file open (`:1052–1059`) attached to it.

## 2. Goals

1. **CivilCraft's own loader with `makeApi`** (`"addons": "own"` following the CadCraft/BimCraft pattern), maintaining full compatibility with the common shell (`window.ccAddons`, account add-ons, Settings › Add-ons, tips panel).
2. **`model.edit` permission** in `addon.json`: official write access to the model is granted only to add-ons that explicitly request it; the permission is shown in Settings › Add-ons.
3. **Gated write API** over the transactional methods of `Project`: `edit`, `editPointTable`, `editPoints`, `editGis`, `editGisPoints`, `setTin`, `undo`, `redo`, `nextId` — with argument validation, undo-step attribution, and a prohibition on passing the `Project` object itself to the add-on in write methods.
4. **End-to-end integration with file data:** automatic `usesAddons` stamp on model edits so that "This file uses …" and `Project.stamp` work for add-ons; proper cleanup when an add-on is disabled.
5. **Demo add-on** `model-edit-demo` (disabled by default), exercising the entire path from `addon.json` to undo/autosave, including combined editing of GIS features and points in one step (`editGisPoints`).
6. **Tests** for permissions, transactions, rollback, stamping, and deactivation.

## 3. Non-goals

- Do not modify the common shell (`getcadcraft.com`, `devshell/site/assets/js/app-addons.js`, etc. — only use its contract); all changes are in this repository: `app/`, `devshell/`, `tests/`.
- Do not give add-ons direct access to internal application objects (`ST`, `Project`, `undoStack`, `h`, `autosave`, DOM outside `api.ui`).
- Do not rewrite the change history, autosave journal, `undo-hook`, `refresh()`, or `Project.stamp` in substance — only hook into them.
- Do not weaken package signature verification (`app/addons/trust.js`) and do not disable dev mode; an unsigned installed package does not receive `model.edit`.
- Do not build a full sandbox / execution isolation: a JS add-on by design has access to the page; `model.edit` is a permission gate and a contract, not a security sandbox.
- Do not implement a registry of CivilCraft's own commands/tools in this queue (`api.civil.commands.register`, integration with `command-ui.js`/`updateTools()`) — deferred to a separate specification.

## 4. User scenario and behavior

### 4.1. Wiring up the own loader

1. Add `"addons": "own"` to `app/manifest.json`.
2. In `devshell/render.php` and `devshell/index.html`, disable automatic startup of `app-addons.js` for this application (currently it starts via `#cc-addons`).
3. Create `app/civil-addon-host.js` (and `app/addons/civilcraft-api.js` with the app-level API), which:
   - imports `AddonLoader`, `sharedApi`, `hostApi`, `cleanAddonData`, `readVendorPins` from `./addons.js`;
   - wires in `installTrust` from `./addons/trust.js`, substituting `NO_PACKAGES` for store builds (`bundledOnly()`);
   - creates `registry` (importers/exporters/listeners), `loader` with `base: <build>/addons/`, `apiVersion: "1.5"`, `makeApi: (base, addon) => ({ ...sharedApi(base, addon, registry), ...civilApi(base, addon) })`, as well as `installPackage`, `uninstall`, `onChange`, `importers`, `exporters`, `importerFor`, `rules`, `onRules`, `setModelHost`, `modelChanged`;
   - publishes `window.ccAddons` **before** `await loader.start()` (this is expected by `app-addons-account-mount.js`, `app-fields.js`, `app-start-tip.js`).
4. `app/civilcraft.js` imports the host and calls it after creating `ST.project`; the host reads the project through the existing `window.ccAddonModel` (or receives `getProject: () => ST.project` directly).

### 4.2. The `model.edit` permission

- `checkManifest` (`app/addons.js:153`) needs no changes: `PERM_RE = /^[a-z][a-z0-9.-]{0,31}$/` already allows `model.edit`.
- An add-on's `addon.json` that modifies the model must contain `"permissions": ["model.edit"]`; without the permission, `api.model` contains only `current()`, `read(fn)`, `onChange(fn)` (unchanged `sharedApi` behavior).
- Settings › Add-ons already displays `manifest.permissions` — verify that `model.edit` is visible to the user before enabling the add-on.

### 4.3. Write API contract

Add to `api.model` **only when `model.edit` is present**:

| Method | Wrapper over `Project` | Arguments | Returns |
|---|---|---|---|
| `edit(label, fn, opts)` | `p.change(label, s => fn(s), opts)` | `label: string`, `fn(state)`, `opts?: { keys?: string[], settle?: boolean, refOk?: boolean }` | `boolean` |
| `editPointTable(label, fn, opts)` | `p.editPointTable(label, (ed, s) => fn(ed, s), opts)` | `fn(editor, state)` | `boolean` |
| `editPoints(label, fn, opts)` | `p.editPoints(label, (pts, s) => fn(pts, s), opts)` | for compatibility only; for new add-ons use `editPointTable` | `boolean` |
| `editGis(label, fn)` | `p.editGis` | `fn(map, state)` | `boolean` |
| `editGisPoints(label, fn)` | `p.editGisPoints` | `fn(map, state, editor)` | `boolean` |
| `setTin(label, tin, fn?)` | `p.setTin` | TIN and an optional state edit in the same step | `boolean` |
| `undo()` / `redo()` | `p.undo()` / `p.redo()` | — | step label or `null` |
| `nextId(prefix)` | `p.nextId(prefix)` | id prefix | new id |

Contract rules:

- **No write method passes the `Project` object to the add-on.** The callback receives only `state`, `editor`, the GIS features `Map`, or `tin` — so the add-on cannot bypass history via `p.state = ...`, `p.setPoints()`, `p.emit()`, `p.undoStack`.
- `label`: non-empty string up to 120 characters; the API automatically prefixes it with `addon.<id>: ` so that the step in Undo and autosave is attributed. An empty/non-string `label` and a non-function `fn` are rejected with `TypeError` without modifying the model.
- `opts.keys`: array of strings; invalid values are rejected before calling `Project`.
- One call to a write method = **exactly one** `undoStack` step; an exception inside `fn` rolls back the changes (`Project.change` and `editPointTable` already perform `h.rollback`/`ed.revert`).
- `api.model.read(fn)` is left as is in the first release for backward compatibility, but is documented as read-only; using it for writes is forbidden.
- For large point sets, `editPointTable` is recommended (O(changes)) rather than `editPoints` (copies the entire point table).

### 4.4. File stamp and lifecycle

- After each successful write step, the host calls `Project.stamp` / records `{ [addon.id]: addon.version }` in `p.usesAddons` (the `window.ccAddonsFile.stamp` and `offerAddons` mechanism in `civilcraft.js:1033–1050`), so that the file remembers which add-ons were used.
- Additional add-on data in file records is stored in `xd` via the existing `cleanAddonData` (`app/addons.js:95`), strictly under the add-on's `id`.
- When an add-on is disabled, `api.onDeactivate` removes only its UI and subscriptions; **user edits in the model are not automatically rolled back** (otherwise disabling an add-on would destroy the document).

### 4.5. Demo add-on ("Demo Site")

**Code location.** All code related to the demo add-on (`addon.json`, `main.js`, resources, documentation, and its own tests) is implemented in a separate folder **`/media/kat/Seagate5-2/00_Opensource/43_civilcraft/civilcraft-test-plugin/`**, not inside the application tree. Add-on sources are not stored in `civilcraft-001/app/addons/`: for `AddonLoader.discover()` only a symbolic link `civilcraft-001/app/addons/model-edit-demo → ../../civilcraft-test-plugin` is created, and `app/addons/index.json` includes `"model-edit-demo"`. `devshell/serve.mjs` serves the add-on's files through this link without changes to the common shell. Host code and the app-level API (`civil-addon-host.js`, `addons/civilcraft-api.js`, changes to `civilcraft.js`) and integration tests for permissions/transactions remain in `civilcraft-001/`.

The add-on generates and clears a small demonstration site, exercising the most complete write operation of the contract (`editGisPoints`: GIS features and survey points in a single Undo step):

- `civilcraft-test-plugin/addon.json`: `id: "model-edit-demo"`, `apps: ["civilcraft"]`, `api: "1.5"`, `license: "Apache-2.0"`, `entry: "./main.js"`, `permissions: ["model.edit"]`, `default: "off"`;
- `civilcraft-test-plugin/main.js`: `activate(api)` registers `api.ui.toolbarGroup` with two buttons and `api.ui.panelSection` with demo-site statistics, subscribes to `api.model.onChange`, and removes the UI/subscription in `api.onDeactivate`:
  - **"Create demo site"** — a single call `api.model.editGisPoints('create demo site', (map, state, ed) => { ... })`, which via `ed.add(...)` adds a regular grid of survey points (e.g. 5×5) with numbers from `api.model.nextId('demo')`, coordinates not overlapping existing points, and description `d: 'demo'`; into the same `map` it adds GIS features of the site outline in a separate `demo-site` layer with the add-on's stamp in `xd` (via `cleanAddonData`) and returns the new `Map`. One call = **exactly one** Undo step containing both the points and the GIS features;
  - **"Clear demo site"** — a single call `api.model.editGisPoints('clear demo site', (map, state, ed) => { ... })`, which via `ed.removeWhere(p => p.d === 'demo')` removes **only** the demo points and removes from `map` only the features of the `demo-site` layer. User points, GIS features, alignments, and surface edits are untouched;
  - the panel shows the number of demo points, the number of demo features, and the label of the last Undo step, updating on `api.model.onChange`; before the bulk edit ("Create demo site"), explicit user confirmation is required (second click / checkbox in the panel) — demonstrating the scenario from open question §8.3;
- add `"model-edit-demo"` to `civilcraft-001/app/addons/index.json` and create the symlink `civilcraft-001/app/addons/model-edit-demo → ../../civilcraft-test-plugin` (link only, without copying add-on sources into the application tree; in the store build the add-on is disabled by default and is not included in the bundled set).

The add-on is enabled manually in **Settings › Add-ons** so that it never changes the user's model without their action. Repeated clicks of "Create demo site" do not create duplicates (checked by `d: 'demo'` and the `demo-site` layer). When the add-on is disabled, only its buttons, panel, and subscription are removed; already created demo data stays in the model (§4.4) and is deleted by the "Clear demo site" button before disabling or after re-enabling.

### 4.6. Errors and refusals

- An unsigned installed package does not pass `AddonLoader.verify` and without dev mode gets `state: "refused", reason: "unsigned"` → the write API is unavailable.
- An import error or `activate()` timeout (> 10 s) disables the add-on while preserving the reason; the application continues to work.
- Invalid write-method arguments create no undo step and do not increment the project's `version`.
- In a store build (`bundledOnly()`), only bundled add-ons work.

## 5. Proposed solution and alternatives

### 5.1. Recommended solution

CivilCraft's own `AddonLoader` with `makeApi` checking `model.edit`, plus a thin gated wrapper over the already existing transactional methods of `Project`. This exactly follows architecture A.3 already adopted in the family (`"addons": "own"`, `addons/cadcraft-api.js` in CadCraft/BimCraft) and requires no changes to the common shell.

### 5.2. Why not the other options

- **Keep `api.model.read(fn)` as the only write path:** zero work, but no permissions, attribution, validation, or stable contract; any future hardening of `read` breaks add-ons.
- **Extend `sharedApi` in the common shell:** that code lives on getcadcraft.com and is not part of this repository; it is the wrong layer for a CivilCraft-specific model.
- **Give the add-on the `ST.project` object itself:** simpler, but exposes direct access to `p.state`, `p.undoStack`, `p.setPoints`, `p.emit` and inevitably causes history, autosave, and `Project.verifyHints` to fall out of sync.
- **Sandbox / Worker / iframe for add-ons:** incompatible with UI extensions (`api.ui.*` works in the page's DOM); the task is solved by a permission gate and package signatures.

## 6. Where to look in the code and entry points

| File | What to look at |
|---|---|
| `civilcraft/app/civilcraft.js` | `:1001` (`cc-addon-model-changed`), `:1003` (`ST.project.on(refresh)`), `:1014` (`window.ccAddonModel`), `:1018–1029` (autosave, undoHook), `:1033–1050` (`Project.stamp`, `offerAddons`), `:1052–1059` (`rebind`) |
| `civilcraft/app/project.js` | `:357–359` (`on`/`emit`/`dirty`), `:405–424` (`change`), `:505–526` (`editPoints`), `:533–546` (`editPointTable`), `:561–586` (`editGis`/`editGisPoints`), `:590–598` (`setTin`), `:599–617` (`step`/`undo`/`redo`/`touch`/`nextId`) |
| `civilcraft/app/addons.js` | `:95–108` (`cleanAddonData`), `:116–190` (`checkManifest`), `:727–968` (`AddonLoader`, `discover`, `entryFor`), `:1024–1049` (`baseApi`), `:1712–2082` (`sharedApi`), `:2090–2098` (`hostApi`) |
| `civilcraft/app/addons/trust.js` | `:78–95` (`verifyPackage`), `:158–173` (`bundledOnly`, `NO_PACKAGES`, `installTrust`) |
| `civilcraft/devshell/site/assets/js/app-addons.js` | `:28–71` — reference implementation of creating `loader`, `registry`, `window.ccAddons` |
| `civilcraft/devshell/site/assets/js/app-addons-account-mount.js`, `app-start-tip.js:91` | `window.ccAddons` contract and reference to `addons/cadcraft-api.js` |
| `civilcraft/app/manifest.json`, `civilcraft/app/addons/index.json`, `civilcraft/devshell/index.html` | `"addons": "own"`, bundled add-on registry, `#cc-addons` |
| `civilcraft/devshell/serve.mjs`, `devshell/render.php` | `:64–76` mapping `/assets/apps/civilcraft/dev/` → `app/`, page generation |
| `civilcraft-test-plugin/` | sources of the `model-edit-demo` demo add-on (`addon.json`, `main.js`, own tests); attached via symlink `app/addons/model-edit-demo → ../../civilcraft-test-plugin` |
| `civilcraft/tests/` | add tests for the API and permissions (existing tests run via `pnpm test`) |

## 7. Acceptance criteria

1. **Permission.** An add-on without `"model.edit"` has no `api.model.edit` / `editPointTable` / `editGis` / `setTin`; its `api.model` contains only `current`, `read`, `onChange`. Settings › Add-ons displays `permissions` from the manifest.
2. **Point edit in one step.** An add-on with `model.edit` calls `api.model.editPointTable` and adds a point: `p.undoStack.length` increases by exactly 1, the step label starts with `addon.<id>: `, points and surface are rebuilt, `refresh()` and `cc-addon-model-changed` fire, autosave marks the document as changed, `undo()` restores the previous state.
3. **Other write methods.** `edit`, `editGis`, `editGisPoints`, `setTin` each create exactly 1 undo step; `undo()` / `redo()` and `nextId()` work; when the callback throws, state and `undoStack` are unchanged.
4. **Access boundary.** Write methods do not pass `Project` into the callback (verified in tests: `state` is accessible from `edit`, but not `undoStack`, `setPoints`, `emit`); direct mutation of `p.state` is not part of the API.
5. **File stamp.** After an edit, `p.usesAddons` contains an entry `{ "<id>": "<version>" }`; a saved file opened in an environment without the add-on shows the "This file uses …" prompt (`offerAddons`).
6. **Demo add-on.** `model-edit-demo` is disabled by default and enabled in Settings › Add-ons; the "Create demo site" button, after confirmation, creates a grid of `d: 'demo'` points and `demo-site` layer GIS features in **one** Undo step labeled `addon.model-edit-demo: ...`; the panel updates counters on `api.model.onChange`; repeated creation does not duplicate data; "Clear demo site" removes only demo points and demo features, preserving user data; disabling removes the button/panel/subscription, and the model stays valid and saves cleanly.
7. **Trust.** An unsigned installed package without dev mode is rejected (`reason: "unsigned"`) and gets no write access; a bundled add-on loads without a signature.
8. **Regression.** Autosave, `undo-hook`, `Project.stamp`, account add-ons mount, dev shell, and existing tests (`pnpm test`) work without regressions; no new external dependencies.

### Mandatory tests

- `addon-model-edit-permission-gated`
- `addon-model-edit-point-table-one-undo-step`
- `addon-model-edit-state-rollback-on-throw`
- `addon-model-edit-gis-and-tin-undo`
- `addon-model-edit-label-attribution-and-no-project-leak`
- `addon-model-edit-stamps-uses-addons`
- `addon-model-edit-deactivate-cleanup`
- `addon-model-edit-demo-end-to-end` (site creation: one Undo step on `editGisPoints`, panel counters, `usesAddons` stamp, idempotency, deactivation)
- `addon-model-edit-demo-clear-isolation` ("Clear demo site" removes only `d: 'demo'` and the `demo-site` layer; user points and GIS features are untouched)

## 8. Open questions

1. Permission name: `model.edit`, or follow the A.3 terms (`commands`, `objects`) and split "commands" and "objects" into two rights?
2. Should the `read(fn)` loophole be closed already in the first release (passing a read-only facade instead of the live `ST.project`)? This improves security but may break existing integrations that read `p.pointTable` and other fields.
3. Is a limit needed on a single write step (maximum number of points / state bytes) and user confirmation for bulk model edits by an add-on?
4. Should `api.civil.commands.register` (command line, tools, Properties) be moved to a separate SPEC-003 or included in this release?
5. Is versioning of the `addon.json` format (`api: "1.6"`) required for `model.edit`, or is a new permission within `api: "1.5"` sufficient?
