# SPEC-078.18. BIMCraft: hybrid LuxCore render — a native host command and background jobs

- **Status:** task
- **Date:** 2026-12-23
- **Host repository:** BIMCraft `/media/kat/Seagate5-2/00_Opensource/27_BIMCraft/BIMCraft-078`
  (the `BIMCraft/` symlink in this project; not edited from the plugin working folder).
- **Consumer:** the `bimcraft-scripts` plugin, script 12 "LuxCore render"
  (`ТЗ-079.18-плагин-скрипт-12-LuxCore-рендер.md`), and also future renderers and panels
  that call the host command through `bimcraft.execute`.
- **Related documents and code:**
  - `ТЗ-079.18-плагин-скрипт-12-LuxCore-рендер.md` — the plugin's thin UI: form fields,
    the `luxcore_render` call, status polling via `@next`, the report;
  - `ТЗ-079.14-плагин-скрипт-11-размеры-здания.md` — a model of the approach "logic in the host,
    the script is a thin layer" and of checking host capabilities via `host_info`;
  - `ТЗ-079.17-плагин-уведомление-о-лимите-бесплатных-запусков-и-переход-на-Pro.md` —
    a model of extending `host_info` without changing the ABI;
  - `crates/core/src/commands.rs`, `crates/core/src/commands/` — command registration and
    `Files::Read`/`Files::Write` checks;
  - `crates/core/src/engine.rs` — `Files`, command lookup, session execution;
  - `crates/core/src/gltf.rs`, `crates/core/src/view3d.rs`,
    `crates/core/src/view3d/background.rs` — the 3D view scene, facets, camera, background;
  - `crates/core/src/model.rs` — materials, textures, transparency;
  - `crates/core/src/render.rs` — the existing rasterizer (`render`);
  - `crates/core/src/sun.rs` — the sun position computation;
  - `crates/plugin/src/runtime.rs` — `host_info`, the `needs_files` check, execution of
    `bimcraft.execute`; `crates/plugin/src/manifest.rs` — plugin permissions;
  - `crates/ui-egui/src/` — the progress/result window, application settings.
- **Task type:** enhancement of the BIMCraft core and UI: new host commands, background render
  jobs, launching the external `luxcoreconsole`, LuxCore lookup settings, native
  progress/cancel and a result window. The plugin and its wasm code do not change in this task.
- **External dependency:** LuxCoreRender (`luxcoreconsole`), the LuxCore core is Apache-2.0.
  In this task the LuxCore binaries are **not bundled** into the BIMCraft distribution: the host
  finds the `luxcoreconsole` installed by the user by setting/standard paths
  and launches it as a separate process.

---

## 0. Working rules

- Code, comments, error messages and logs are **English**; BIMCraft repository documentation
  is in the project's language.
- **Do not run `cargo build`, `cargo test`, `cargo nextest` or tests** without a
  direct request from the user. `cargo check`, `cargo clippy` (without
  `--all-targets`), `cargo fmt --check` are allowed. Build and verification are up to the user.
- Do not break existing commands and formats: `export` (`.glb`, `.ifc`, …), `save`,
  `render`, `camera`, `background`, `sun`, `material`, `elements`, `undo`/`redo`,
  ABI 1–5 plugins, `host_info`, `files`/`net`/`update` permissions, the Scripts panel and
  scripts 01–11.
- The render command **does not change the model, the active view, the camera, the selection or the Undo history**:
  it is an operation that reads the scene and writes the result file. It creates no Undo step.
- Launching an external process is done only by the host, only `luxcoreconsole` from the settings/whitelist
  of paths, without shell interpolation and without an executable path from the plugin.
- No random values or non-deterministic parameters: with the same model,
  view, fields and LuxCore version the scene and render parameters are the same.
- Do not add new Rust dependencies where possible; JSON parsing/process launching and
  temporary files with std and crates already in use.
- Changes only in the BIMCraft repository. Do not edit the `BIMCraft/` copy in the plugin working folder:
  it is the reference.

---

## 1. Goal and scenarios

### 1.1. What must be achieved

A **native LuxCore render subsystem in the BIMCraft host** is needed, available to the plugin as
ordinary BIMCraft commands through `bimcraft.execute`. The plugin stays a thin UI: it passes
only parameters (view, resolution, samples, light, result path) and polls the status.
The heavy part — assembling the scene from the in-memory model, materials/textures/camera/light,
generating the temporary LuxCore scene, launching `luxcoreconsole`, progress, cancel, writing PNG —
is done in the host.

Because of this, quality and speed must match a "fully native" integration:

- geometry comes directly from the model and the 3D view, without an intermediate `.glb` and the
  1.6 million triangle limit;
- materials, transparency, textures/UV (within the mapping below), camera,
  visibility, phases, design options and the section box are preserved;
- the render runs as a background job, the UI is not blocked, progress and cancel work;
- on completion the host opens the result in a BIMCraft window itself (if asked);
- the plugin gets no access to launching arbitrary processes and passes no executable
  path.

### 1.2. Scenarios

- **A. Exterior, sun/sky.** In script 12 the user selects the `{3D}` view, resolution
  1920×1080, `PATHCPU`, 128 samples, `lighting: "sun_sky"`, and presses **Run**. The plugin
  calls `luxcore_render`; the host assembles the scene, launches `luxcoreconsole` in the background
  and returns `job`. The plugin polls `luxcore_render_status`; the host shows a native
  progress window with a Cancel button. On completion the PNG is at `output.path`, the host
  opens it in a viewer window, and the plugin prints a Markdown report with the path and time.
- **B. Interior with fill light.** The same, but `interior_fill: true`: the host adds
  area lights for enclosed rooms (ceiling/level) with power by area; the plugin report
  includes warnings about rooms without an enclosed outline, if any.
- **C. HDRI.** `lighting: "hdri"`, `hdri_path` points to `.hdr`/`.exr`; the host uses the
  environment map with `hdri_rotation`; if the file is absent — the error
  `hdri_missing` without starting the render.
- **D. Cancel.** The user presses Cancel in the native progress window (or the plugin
  calls `luxcore_render_cancel` on call cancellation). The LuxCore child process
  terminates, temporary files are deleted, no partial PNG appears, the status is
  `cancelled`; the plugin prints a "cancelled" report.
- **E. LuxCore not installed/not found.** `luxcore_render_info` returns
  `available: false`, `reason: "luxcore_missing"`. `luxcore_render` returns a
  structured error; BIMCraft does not crash or hang; the plugin shows an instruction
  where to set the path.
- **F. Render busy.** While one job in the project is active, a second `luxcore_render`
  returns the error `render_busy` with the identifier of the active job; the model and
  the existing job are not affected.
- **G. Render/process error.** A non-zero exit code, a `luxcoreconsole` crash,
  a timeout, a write error — the job moves to `failed` with `error: {code, message}`;
  temporary files are deleted; no partial result file remains.
- **H. Old plugin/new host and vice versa.** An old plugin does not know the new commands and does not
  call them. A new plugin on an old host (without `host_info().luxcore_render`) does not call
  the commands and shows a message about updating BIMCraft (see SPEC-079.18). Adding
  keys to `host_info` does not change ABI 5 and does not break old plugins.

---

## 2. Current state (facts)

- ABI 5 plugins call BIMCraft commands through `bimcraft.execute`; the plugin runtime
  checks `needs_files(cmd, &params)` and the user's `files` permission. Commands are looked up in
  the core registry (`engine::find`); foreign plugins cannot be called.
- `host_info` is built in `crates/plugin/src/runtime.rs` and already returns host
  capability flags (`building_dimension_plan`, `progress_batches`, `dialog_links`, and
  others). Adding a new key is an extension without an ABI change.
- `export`/`save` with `.glb` write the 3D view scene as glTF 2.0: metres, Y up, one node per
  element, `extras` with id/GUID/category, PBR base colour + alpha blend, normals; without
  textures, UVs, light or camera; the `MAX_TRIS = 1_600_000` limit.
- `render` is BIMCraft's own rasterizer (PNG/SVG/PDF), not a physical render.
- `camera` reads/sets the 3D view camera (`eye`, `target`, `lens`, `parallel`).
- `background` stores the 3D view background (colour/gradient/picture), `sun` computes the
  sun position per NOAA, `material` stores colour, transparency, textures (view/size/angle/offset
  or picture), `model.rs` — the `Material`, `Texture`, `Model` structures.
- `view3d::Scene::facets(&look)` gives the triangles drawn by the 3D view (`Facet`:
  `owner`, `corners`, `normals`, `color`, `clearness`); `gltf::export` uses the same
  path. `gltf.rs` explicitly notes that the section box is not taken into account in `.glb`.
- The core currently has **no** background render jobs and no LuxCore integration; a host command
  is executed synchronously in the context of the plugin call.

---

## 3. BIMCraft host requirements

### 3.1. Command set and registration

Add four commands to the core command registry (a new module, e.g.
`crates/core/src/commands/luxcore.rs`, implementation in `crates/core/src/luxcore/` or
`luxcore.rs`):

| Command | Purpose | File permission |
|---|---|---|
| `luxcore_render_info` | LuxCore availability, version, engines, OpenCL, defaults | none |
| `luxcore_render` | validate parameters, assemble the scene, start the background job, return `job` | `Files::Write` (and HDRI reading within the call) |
| `luxcore_render_status` | job state/progress/result/error | none |
| `luxcore_render_cancel` | cancel the job (idempotent) | none |

Requirements:

- the commands are available through `bimcraft.execute` (like `export`, `render`, `elements`);
- `luxcore_render` is classified as `Files::Write`, so that the existing check of the plugin's
  `files` permission works without new ABI permissions/imports; `info`/`status`/`cancel`
  write no files;
- in `crates/plugin/src/runtime.rs`, add the key `"luxcore_render": true` to `host_info` — a sign
  that all four commands are implemented. Additional keys (e.g. `"luxcore_render_jobs": true`)
  are allowed but not mandatory; the ABI stays 5;
- the commands must not require an open dialog/window to be called from a plugin; the absence of
  a GUI (headless/CLI host) must not break `luxcore_render` — the progress/result window
  is then simply not shown, and the status is available through the commands;
- command errors are strings with readable English text; for render start errors
  it is desirable to start the message with a code (`luxcore_missing: ...`) so the plugin can
  show them without parsing internals. For the status the error is structured in JSON
  (`error: {code, message}`).

### 3.2. `luxcore_render_info`

Parameters: `{}` (extra keys — the error `bad_param`).

Response:

```json
{
  "available": true,
  "binary": "/usr/local/bin/luxcoreconsole",
  "version": "2.11.0",
  "engines": ["PATHCPU", "PATHOCL"],
  "opencl": {"available": false, "devices": []},
  "defaults": {
    "width": 1920, "height": 1080, "engine": "PATHCPU", "samples": 128,
    "denoise": true, "exposure": 0.0, "lighting": "sun_sky",
    "timeout_s": 3600, "interior_intensity": 10.0
  },
  "reason": null
}
```

- If `luxcoreconsole` is not found/does not start: `available: false`,
  `reason: "luxcore_missing"` (or `"luxcore_version"` for an unsupported version),
  `binary: null`, `version: null`, `engines: []`, `opencl: {"available": false, "devices": []}`;
  the command does **not** return an error — this is a normal "unavailable" response.
- Version detection — by a safe trial launch (e.g. with a version flag/without a scene)
  with a short timeout; the output must not get into the UI as garbage. If the version cannot
  be determined but the binary starts — `version: "unknown"`, `available: true`, noting it in
  `warnings` (an optional key).
- `engines`: always includes `PATHCPU`; `PATHOCL` — if the LuxCore build supports
  OpenCL (the engine is present in the binary); device availability is in `opencl`.
- `opencl.devices` — an array of `{index, name, type}` (if possible); if enumeration
  is unavailable — an empty array, and `available: false` is not mandatory, but `PATHOCL` without
  devices must return the error `opencl_unavailable` on start.

### 3.3. `luxcore_render`: parameters

All parameters except those listed as required are optional; the host takes default values
from `luxcore_render_info.defaults` and the settings. An unknown key is the error
`bad_param`. Types are checked strictly; numbers are not NaN/infinite.

| Parameter | Type | Default | Constraints/meaning |
|---|---|---|---|
| `view` | string | `"{3D}"` | name/id of the 3D view; empty string = `{3D}`; plan/section/sheet — the error `unsupported_view` |
| `path` | string | `""` | result path `.png`; empty — the host chooses a path: next to the project file `<stem>-luxcore.png`, for an unsaved project — in the BIMCraft temporary folder; the parent folder is created; extension not `.png` — the error `unsupported_format` |
| `width` | integer | 1920 | 64…8192 |
| `height` | integer | 1080 | 64…8192 |
| `engine` | string | `"PATHCPU"` | `"PATHCPU"` or `"PATHOCL"`; anything else — `bad_param`; `PATHOCL` without OpenCL — `opencl_unavailable` |
| `samples` | integer | 128 | 1…100000; the LuxCore upper sample bound |
| `denoise` | boolean | `true` | enable the denoiser (OIDN) if available in the LuxCore build; if not — a warning, render without denoising |
| `exposure` | number | 0.0 | −5…5, exposure steps (EV), applied to the final image |
| `lighting` | string | `"sun_sky"` | `"sun_sky"` or `"hdri"`; anything else — `bad_param` |
| `hdri_path` | string | `""` | required with `lighting: "hdri"`; path to `.hdr`/`.exr`; the file must exist and be readable, otherwise `hdri_missing` |
| `hdri_rotation` | number | 0.0 | 0…360, environment rotation in degrees |
| `sun_date` | string | `""` | `YYYY-MM-DD`; empty — the host default date (`2026-06-21`); invalid format — `bad_param` |
| `sun_time` | string | `""` | `HH:MM` (`HH:MM:SS` allowed); empty — `12:00`; invalid format — `bad_param` |
| `interior_fill` | boolean | `false` | add area lights for enclosed rooms |
| `interior_intensity` | number | 10.0 | 0…100; specific power of the fill light, W/m² (formula and calibration — in 3.5) |
| `open` | boolean | `true` | open the finished PNG in a BIMCraft window on completion; ignored in headless |
| `timeout_s` | integer | 3600 | 1…86400; after it expires the job is cancelled and moves to `failed` with the code `timeout` |

Response on a successful start:

```json
{
  "job": "lx-1",
  "state": "queued",
  "output": {"path": "/path/to/project-luxcore.png", "width": 1920, "height": 1080}
}
```

- `luxcore_render` **does not wait for the render to finish**: it validates the parameters and LuxCore
  availability, builds an immutable scene snapshot, creates a temporary folder and starts the
  background job; the response comes back quickly (building the snapshot may take time
  proportional to the triangle count, but not the render duration).
- If an active job already exists — the error `render_busy` (the text includes the id of the active
  job); no second job is created, the first keeps running.
- If the scene is empty/contains no triangles — `scene_empty`; if there are more triangles
  than the configured limit (default 10 000 000, a host setting) —
  `scene_too_large` with the count and advice to hide part of the model in the 3D view.
- If the 3D view has no camera — the same camera/fit as the default 3D view is used (as in
  `render`/`gltf`); if that cannot be obtained either — `no_camera`.
- `path` must not allow writing to system/forbidden places beyond the usual BIMCraft file
  write rules; a write error is `write_failed` (at start — immediately, at the
  saving stage — in the job status).

### 3.4. `luxcore_render_status` and `luxcore_render_cancel`

`luxcore_render_status {job}`:

```json
{
  "job": "lx-1",
  "state": "running",
  "phase": "rendering",
  "progress": 0.37,
  "samples_done": 47,
  "samples_total": 128,
  "elapsed_ms": 15234,
  "output": {"path": "/path/to/project-luxcore.png", "width": 1920, "height": 1080},
  "warnings": ["no UVs for material 'Brick': using base colour"],
  "error": null
}
```

- `state`: `queued` | `running` | `done` | `failed` | `cancelled`.
- `phase`: `preparing` | `rendering` | `denoising` | `writing` (in terminal states
  it may be `done`/`failed`/`cancelled` or the last phase — the plugin does not rely on it).
- `progress`: a number 0.0…1.0, monotonically non-decreasing; if LuxCore does not print progress,
  the host may keep 0.0 until completion, but `state`/`phase` must be updated.
- `samples_done`/`samples_total`: integers or `null` if unknown.
- In `done`: `output.path` points to an existing `.png`; `elapsed_ms` is the full job
  time; `error: null`.
- In `failed`: `error: {"code": "...", "message": "..."}`; codes at minimum:
  `luxcore_missing`, `luxcore_version`, `luxcore_start_failed`, `luxcore_failed`,
  `opencl_unavailable`, `scene_empty`, `scene_too_large`, `no_camera`, `hdri_missing`,
  `write_failed`, `timeout`, `internal`.
- In `cancelled`: `error: null` or `{"code":"cancelled","message":"..."}`; no partial
  result file.
- An unknown/expired `job` — the error `job_unknown`.
- Terminal jobs are kept in the registry for at least 10 minutes (or until exit/cleanup),
  then deleted; a repeated `status` after cleanup — `job_unknown`.

`luxcore_render_cancel {job}`:

- idempotent: for `queued`/`running` it moves the job to `cancelled`, kills the child process
  (together with child processes: on Windows a job object / on Unix a process group),
  deletes the temporary folder; for an already `done`/`failed`/`cancelled` job it returns the current
  state without an error;
- response: `{job, state}`; an unknown `job` — `job_unknown`.

### 3.5. Assembling the scene from the model

The scene is built in the host from the current model and 3D view; the plugin passes no geometry.

#### Geometry

- Use the same path as `gltf::export`/the 3D view: `Scene::new(m)`,
  `Look::of_3d(m)`, `scene.facets(&look)`, accounting for phases, design options, visibility and
  category hiding in the 3D view. Unlike `.glb`, **account for the section box** if it is
  enabled in the 3D view (clip triangles by the box or use the already clipped
  facets if the scene provides them).
- Point clouds (scans), edges, annotations, levels and grids are not part of the render geometry;
  scans are skipped with the warning `point clouds are not rendered` if they were
  visible.
- Units: BIMCraft is millimetres, Z up. Convert to **metres** for the LuxCore scene;
  the axis/`up`-vector transformation of the camera must be consistent with LuxCore so that
  the building top stays up, the plan is not mirrored, and winding/normals are preserved.
  The exact transformation is fixed in the code and covered by a check on a test
  scene with known coordinates (see 3.10).
- Triangles with zero area and non-numeric coordinates are discarded, as in
  `gltf.rs`; missing/zero-length normals are computed from the triangle.
- The triangle limit is a host setting (default 10 000 000); on exceeding it —
  `scene_too_large` before starting the process. Do not apply the `.glb` limit (1.6 million).
- The scene is written into the job's temporary folder: geometry (PLY/OBJ — whichever is
  more convenient and supported by the chosen LuxCore version), the SDL scene file (`.scn`)
  and the render configuration (`.cfg`). Object/material names are deterministic and SDL-safe
  (no quotes/line breaks); for debugging the owner id/GUID may be written to the log.

#### Materials

- The facet's base colour (`Facet::color`) is converted from sRGB to linear space;
  the transparency (`Facet::clearness`, 0…100) determines the material type:
  - `clearness == 0` — an opaque material (diffuse/matte with slight roughness
    or glossy — choose consistently; no metallic sheen by default);
  - `1…49` — mixed/semi-transparent (mix diffuse + glass or rough glass with
    transparency by `clearness`);
  - `50…100` — glass/transparent (glass/roughglass, IOR 1.5; with `clearness < 100`
    add roughness/attenuation so the glass is not invisible);
- Materials must be two-sided (surfaces visible from both sides), as in
  BIMCraft; do not enable backface culling.
- Textures: if `Material::texture` / `surface_image` can be obtained for the element/material
  (a project picture or a file by path):
  - picture → LuxCore `imagemap` (copy the file into temp or reference it; the path must not
    break a portable render — copying into temp is more reliable);
  - procedural `kind` (brick, block, boards, concrete, plaster, tile, roof, fabric,
    metal, insulation) → the nearest LuxCore procedural texture (brick/checker/wood/…)
    or, if there is no analogue, base colour + a warning once per material;
  - UV: if the geometry has no ready UVs, generate simple box/triplanar UVs in
    metres taking into account the `size`, `angle`, `offset` of the BIMCraft texture; for uncovered
    cases — base colour and a warning.
- Unknown/unsupported materials must not break the render: fallback to colour +
  transparency, a warning in `warnings` (do not duplicate it per triangle).
- Transparent glass must not produce black/opaque faces; check it on a test
  scene with windows.

#### Camera

- Take the 3D view camera (the `camera`/`render_view` logic): `eye`, `target`, `lens`,
  perspective/parallel projection.
- For perspective use a LuxCore perspective camera with the same horizontal
  field of view as BIMCraft; with a different `width/height` ratio keep the
  horizontal FOV and recompute the vertical one (without stretching the image).
- For parallel projection — a LuxCore orthographic camera with the corresponding
  scale; verify that the frame matches the BIMCraft 3D view in position and scale.
- The `up` vector and coordinate transformation are consistent with 3.5 (BIMCraft Z up → the
  LuxCore system); the camera must not look upside down or mirror the plan.

#### Lighting

- `lighting: "sun_sky"`:
  - use the LuxCore physical sky + sun (`sun`/`sky`); compute the sun position with
    the existing `sun` module (NOAA) for the date `sun_date`/time `sun_time`
    and the project WGS84 coordinates; if the project has no coordinates — use
    fixed default values from the host settings (documented; e.g.
    55.75° N, 37.62° E) — the important thing is a deterministic result;
  - sun/sky intensity — reasonable LuxCore defaults; exposure is
    controlled by `exposure`;
  - the 3D view background (colour/gradient/picture) need not physically light the scene; for
    `sun_sky` the LuxCore sky is used. If needed, a camera background colour can be set, but it must not
    affect the lighting.
- `lighting: "hdri"`:
  - load `hdri_path` as an environment map (infinite light / environment), rotate it
    by `hdri_rotation`; if the map cannot be read — `hdri_missing` before starting the process;
  - background/lighting from the HDRI; do not add the sun (unless agreed by a separate field —
    there is none in this task).
- `interior_fill: true`:
  - for each room with an enclosed outline (from BIMCraft model/room data) add
    a rectangular/disc area light at the ceiling (at the ceiling/level height minus
    a small inset, e.g. 100 mm; if the height is unknown — at the level height +
    a reasonable ceiling), power = room area (m²) × `interior_intensity` (W/m²);
  - the power formula and LuxCore units are fixed in the code and calibrated on a test
    room; rooms without an enclosed outline/area are skipped with a warning;
  - light must not "leak" outside through walls/ceiling more than the geometry allows
    (walls/floors must be closed in the scene);
  - if there are no rooms — the warning `no closed rooms for interior fill`, the render
    continues.
- Light and materials must give a predictable picture on the test scene (see 3.10):
  exterior in daylight, interior with windows and fill light, HDRI.

#### Temporary files and the process

- A separate temporary folder per job (e.g.
  `<temp>/bimcraft-luxcore-<job>/`), unique, with user-only permissions.
- Launching `luxcoreconsole`:
  - the binary path only from the host settings/auto-discovery (see 3.6), **not from
    command parameters**;
  - the arguments are formed by the host; no shell (`Command::new`, not `sh -c`/`cmd /C`); render
    parameters are passed via `.cfg` and/or `-D key value`; at a minimum
    `luxcoreconsole ... <temp>/scene.cfg` (the SDL scene `.scn` + `.cfg`; do not use the `.lxs`
    format);
  - the working directory is the job's temporary folder; read stdout/stderr in the background, keep a
    bounded ring buffer (e.g. the last 64 KB) for diagnostics and progress parsing; do not mix it
    with the BIMCraft log unless necessary;
  - progress: parse samples/percentages from the LuxCore output if the format is recognized; otherwise
    update the phase and keep `progress` 0.0 until completion; do not crash on unfamiliar
    lines;
  - on completion with code 0 — check that the PNG exists and its size, then atomically
    rename/move it to `output.path` (`.part` → the final file) so that no corrupt result is left on failure;
  - on a non-zero code/signal — `failed` with `luxcore_failed` and the last lines of
    output in `message` (bounded length, no secrets);
  - cancel/timeout — kill the process and its tree, wait for termination, delete temp,
    set `cancelled`/`failed(timeout)`;
  - on BIMCraft exit — cancel/kill active jobs and delete their temp folders.
- The temp folder is deleted after a terminal state (success/error/cancel), except
  when the debug setting "keep render temp files" is enabled (then the path is written to
  the log; off by default).
- `open: true` and success — open the PNG in the native BIMCraft viewer window (or image
  tab); with `open: false` or headless — only return the path.

### 3.6. Settings and finding LuxCore

- Add a host setting (Preferences → Rendering / LuxCore, a key in the
  application config, e.g. `render.luxcore.console`): the path to `luxcoreconsole`
  (`luxcoreconsole.exe` on Windows). A field with a file picker button and a **Test** button
  showing the version/engines/OpenCL from `luxcore_render_info`.
- Auto-discovery when the path is empty: the standard LuxCoreRender installation locations for the OS and
  `PATH` (`luxcoreconsole`/`luxcoreconsole.exe`); cache the result until the setting is changed/restarted.
- Binary check: exists, executable, starts within a short timeout;
  version below the supported one (SDL `.cfg/.scn`, the minimum to be agreed with the implementation,
  e.g. LuxCore ≥ 2.6) — `luxcore_version` with a clear message; do not crash and do not
  show a modal window at application start because LuxCore is missing.
- The `keep render temp files` setting (boolean, default false), if needed
  `render.luxcore.threads` (integer, 0 = auto), `render.luxcore.max_triangles`
  (default 10 000 000), default coordinates for `sun_sky` without project WGS84.
- The plugin **does not** pass the binary path and cannot substitute it; it gets only
  `available`/`reason` through `luxcore_render_info`.

### 3.7. Permissions, security, compatibility

- `luxcore_render` goes through the existing `needs_files` → `Files::Write` check and the plugin's
  `files` permission. Without the `files` permission the call is rejected with the runtime's previous
  message (`luxcore_render needs to write files, and the plugin isn't given the files
  permission`) — that is normal, the plugin will show the error.
- Do not introduce new ABI permissions/imports; the plugin manifest does not need to change.
- Forbidden: passing an executable path, command-line arguments, shell strings or
  environment variables from the plugin; launching anything other than
  `luxcoreconsole` from the settings; writing the result to arbitrary system paths beyond
  the usual BIMCraft file write policy.
- The HDRI path is read by the host as a file from the plugin parameter; read errors are
  `hdri_missing`/`bad_param`; do not log the file contents.
- Host logs: job start (`job`, view, size, engine, samples, output), completion
  (status, time), cancel, errors; without large scene dumps.
- Adding the `luxcore_render` key to `host_info` and the new commands does not break ABI 5 and
  old plugins; on an old host without the commands the new plugin checks the flag and does not call
  the commands (see SPEC-079.18).

### 3.8. UI

- A native render progress window/panel: phase, percentages/samples, elapsed time,
  a **Cancel** button; it does not block the main BIMCraft UI; the progress window can be
  minimized/closed without cancelling (the job continues, the status is available via the commands).
- On completion with `open: true` — a PNG viewer window/tab with "Open Folder" /
  "Close" buttons (or use the existing image viewer if there is one).
- `luxcore_missing`/`luxcore_failed` errors — a clear message/toast with a hint to
  open the LuxCore settings; not a modal window at application start.
- Headless/CLI host: UI calls are not mandatory, the commands and statuses work.

### 3.9. Error codes (summary)

| Code | When |
|---|---|
| `bad_param` | unknown key, wrong type/range, invalid date/time, invalid `engine`/`lighting` |
| `unsupported_view` | `view` is not a 3D view (plan/section/sheet/not found) |
| `unsupported_format` | `path` is not `.png` |
| `luxcore_missing` | the binary is not found/does not start (in `info` — `available:false`, in `render` — an error) |
| `luxcore_version` | the LuxCore version is not supported |
| `luxcore_start_failed` | failed to start the process |
| `luxcore_failed` | the process exited with an error/did not create the PNG |
| `opencl_unavailable` | `PATHOCL` with unavailable OpenCL/devices |
| `render_busy` | there is already an active render job in the project |
| `scene_empty` | the 3D view has no triangles |
| `scene_too_large` | the triangle limit is exceeded |
| `no_camera` | failed to obtain the 3D view camera |
| `hdri_missing` | `hdri_path` is missing/unreadable |
| `write_failed` | failed to create the folder/write/rename the result |
| `timeout` | `timeout_s` expired |
| `cancelled` | the job was cancelled |
| `job_unknown` | unknown/expired `job` |
| `internal` | another internal error |

### 3.10. Verification and acceptance criteria

Verification is performed by the user/host developer (in this task the agent does not
run tests):

1. `luxcore_render_info` without LuxCore → `available:false`, `reason:"luxcore_missing"`;
   with `luxcoreconsole` installed → version, `PATHCPU`, and with OpenCL —
   `PATHOCL` and devices; setting the path and **Test** in the UI work.
2. A simple room/box: `luxcore_render` → a job, status `done`, the PNG exists,
   is not empty, its dimensions equal `width`×`height`; the temp folder is deleted; the model/camera/Undo
   did not change.
3. A house exterior with windows and materials: the building top is up, the plan is not mirrored,
   the glass is transparent, material colours match BIMCraft, the sun shadows are present.
4. Camera: the frame matches the BIMCraft 3D view (comparison with `render` of the 3D view by
   object positions), parallel and perspective cameras, a different aspect ratio
   without stretching.
5. `lighting:"hdri"` with a correct `.hdr` → the environment is visible/lighting; a missing file
   → `hdri_missing` without starting the process.
6. `interior_fill:true` on an enclosed room → the room is lit; no rooms →
   a warning, the render proceeds; rooms without an outline are skipped with a warning.
7. `samples`/`exposure`/`denoise` change the result predictably; `PATHOCL` without OpenCL
   → `opencl_unavailable`; `PATHCPU` always works.
8. Cancel from the native window and via `luxcore_render_cancel`: the process is killed, the status is
   `cancelled`, temp is deleted, no partial PNG; a repeated cancel is idempotent.
9. A second `luxcore_render` while a job is active → `render_busy`, the first keeps
   running and completes.
10. Errors: invalid `path`/extension, a non-existent view, an empty scene, exceeding the
    triangle limit, a timeout, a crash/substituted binary — the status `failed` with the
    expected code, without crashing BIMCraft and without leftover temp files.
11. The `bimcraft-scripts` 12 plugin (SPEC-079.18) on this host passes scenarios A–H,
    scripts 01–11 and the existing commands are not affected.

### 3.11. Out of scope

- Embedding/linking `libluxcore` into the BIMCraft binary (FFI) — this task is only the
  external `luxcoreconsole`; FFI is acceptable later in a separate spec.
- Shipping the LuxCore binaries with the BIMCraft installer (bundling, licence notices,
  auto-update) — a separate task; for now the user installs LuxCore themselves, and the host
  finds the path.
- Remote rendering, a render farm, network, cloud.
- Batch rendering of sheets/views, animation, an EXR/denoise pipeline beyond PNG, choosing
  several GPUs, fine-tuning of materials/procedural textures (beyond the mapping of 3.5).
- Rendering point clouds/scans and CAD underlays as separate geometry.
- Changes in the plugin repository (except SPEC-079.18) and in delivery/billing.
