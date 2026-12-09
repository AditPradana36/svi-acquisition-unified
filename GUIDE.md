# User guide — SVI Acquisition Toolkit (unified)

Contents: [1 Getting started](#1-getting-started) · [2 Choosing a mode](#2-choosing-a-mode) · [3 Parameter reference](#3-parameter-reference) · [4 Naming files](#4-naming-files) · [5 The metadata schema](#5-the-metadata-schema) · [6 Resume, retry, redo](#6-resume-retry-redo) · [7 Quality control](#7-quality-control) · [8 Troubleshooting](#8-troubleshooting) · [9 What changed vs the two source notebooks](#9-what-changed-vs-the-two-source-notebooks) · [10 Limitations](#10-limitations)

---

## 1. Getting started

### The notebook, step by step

| Step | Cell | What it does |
|---|---|---|
| 0.1 | Install | `pip install` of dependencies (a few seconds on Colab) |
| 0.2 | Engine | Imports, async worker pool, schema, helpers — nothing to configure |
| 0.3 | Output folder | `OUTPUT_ROOT`, `RUN_NAME`, Drive mount |
| 1.1 | Mode & inputs | Pick `id` / `latlon` / `area` and fill its inputs |
| 1.2 | Request behaviour | Concurrency, delay, retries, force-redo, retry-failed, "far match" threshold |
| 1.3 | Images, naming, crop | Download toggle, zoom, quality, `NAME_TEMPLATE`, dashcam crop |
| 2.1 | Work list | Builds and validates the work list, writes `run_config.json` |
| 2.2 | Sweep | `id`/`latlon`: full metadata. `area`: tile sweep for pano IDs |
| 2.3 | Enrich | `area`: one lookup per unique pano → dates. Others: reuses 2.2 |
| 3.1 | Images | Downloads panoramas + crops (skipped if `DOWNLOAD_IMAGES` is off) |
| 4.1–4.3 | Export | `metadata.csv`, summary, map preview |
| 5.1–5.2 | QC / repair | Optional |
| 6.1 | Zip | Optional |

**Run all** works out of the box (demo defaults). For real runs, run 0.x once per session, edit 1.x, then run 2 → 4.

### Which folder does it write to?

`OUTPUT_ROOT/RUN_NAME/`. Re-using a `RUN_NAME` **resumes** that run. Use a new `RUN_NAME` for a new dataset or changed settings. If Drive isn't mounted the notebook falls back to Colab's temporary disk and warns you — that disk is erased when the session ends.

---

## 2. Choosing a mode

### `id` — you already know the pano IDs
Paste IDs (commas / spaces / semicolons) into `PANO_IDS`, and/or point `PANO_IDS_FILE` at a `.txt` (one per line) or a `.csv` (column named by `PANO_ID_COLUMN`). Duplicates are removed. Unresolvable IDs come back as `not_found` and are kept in `metadata.csv`.
*Pano IDs are not stable over time — an ID can stop resolving after some months.*

### `latlon` — nearest panorama to each of your points
Inputs, via `LATLON_INPUT`:
- `paste` — `LATLON_PASTE` as `id,lat,lon; id,lat,lon; …`
- `csv_path` — `LATLON_CSV` with columns named by `LATLON_ID_COL / LATLON_LAT_COL / LATLON_LON_COL`
- `upload` — a file picker opens (Colab only)

Behaviour worth knowing:
- Ids are read **as text** and cleaned (`12.0` → `12`), so filenames match your data. Duplicate ids are renamed `12-dup1`, … with a warning.
- Impossible coordinates (e.g. lat 106) stop the run with a hint that lat/lon may be swapped.
- Each row gets `distance_m` (metres from your point to the matched pano). Matches farther than `FAR_MATCH_M` are listed in the summary, drawn red on the map, and can be handled in step 5.1.
- Several points can match the same panorama (same `panoid`, different `row_id`).
- `SEARCH_THIRD_PARTY` switches from official coverage to community-uploaded panoramas.

### `area` — everything in a boundary
Set `AREA_SOURCE`:
- `bbox` — `BBOX_SOUTH / WEST / NORTH / EAST` in decimal degrees (WGS84).
- `shapefile` — `AREA_FILE_PATH` → the `.shp` (siblings `.dbf/.shx/.prj` must be beside it; a `.zip` also works).
- `gpkg` — the `.gpkg`; set `AREA_LAYER` if it holds several layers.
- `geojson` — a `.geojson` file.

Any CRS is reprojected to WGS84; multiple features are unioned. How it works:
1. **Sweep (2.2)** — one `get_coverage_tile` request per z17 tile covering the boundary's bounding box. This yields pano ID / position, **no date**, and only the *most recent* coverage per location.
2. **Clip** — for polygon boundaries, panos outside the true shape are dropped now, before any further requests.
3. **Enrich (2.3)** — one `find_panorama_by_id` per unique pano → capture date and the rest of the schema.

Cost = tiles + unique panos in the boundary. Step 2.1 prints the tile count first; areas over 3,000 tiles are refused unless `ALLOW_LARGE_AREA` is ticked. A z17 tile is roughly 300 m across at the equator.

---

## 3. Parameter reference

### 0.3 Output
| Parameter | Default | Meaning |
|---|---|---|
| `OUTPUT_ROOT` | `/content/drive/MyDrive/SVI_downloads` | Parent folder |
| `RUN_NAME` | `demo_run` | Sub-folder for this run (resume key) |
| `MOUNT_DRIVE` | on | Mount Google Drive in Colab |

### 1.2 Request behaviour
| Parameter | Default | Meaning |
|---|---|---|
| `SEARCH_THIRD_PARTY` | off | `latlon`: search community panoramas |
| `LOCALE` | `en` | Language of address fields |
| `CONCURRENCY` | 6 | Items in flight (a panorama download itself fetches many tiles — keep modest) |
| `REQUEST_DELAY_S` | 0.15 | Pause after each item |
| `MAX_RETRIES` | 2 | Retries with 1 s, 2 s, 4 s… backoff |
| `FORCE_REDO` | off | Ignore logs and existing files; redo everything |
| `RETRY_FAILED` | off | Redo only rows logged `not_found` / `error` |
| `FAR_MATCH_M` | 15 | `latlon`: distance flagged as "far" in summary / map / QC |

### 1.3 Images
| Parameter | Default | Meaning |
|---|---|---|
| `DOWNLOAD_IMAGES` | on | Off = metadata-only survey |
| `IMAGE_ZOOM` | 3 | 0 (smallest) – 5 (largest). If a level doesn't exist for a pano the highest available is used |
| `IMAGE_QUALITY` | 90 | JPEG quality (official panoramas; third-party files are saved as served) |
| `NAME_TEMPLATE` | `{row_id}` | See [Naming files](#4-naming-files) |
| `CROP_ENABLE` | on | Also save a dashcam-style crop |
| `CROP_FOV_DEG` | 90 | Horizontal field of view of the crop |
| `CROP_TOP_TRIM` / `CROP_BOTTOM_TRIM` | 0.35 / 0.25 | Fraction cut from top (sky) / bottom (car) |
| `CROP_YAW_OFFSET_DEG` | 0 | Look direction relative to image centre: +90 right, −90 left, 180 rear (wraps across the image seam) |
| `CROP_QUALITY` | 90 | JPEG quality of the crop |

**About the crop.** It assumes the centre of the panorama is the vehicle's forward direction. That holds for most official car coverage but not for every trekker, tripod or third-party panorama — check a few images. Crops are made from the panoramas already on disk (no extra requests), so you can switch the crop on later and re-run 3.1. Changing FOV or yaw produces differently tagged files (`…_dashcam_fov90_yaw90.jpg`) rather than overwriting.

---

## 4. Naming files

`NAME_TEMPLATE` is a Python format string. Fields: `panoid`, `row_id`, `mode`, `lat`, `lon`, `date`, `country_code`, `index`.

| Template | Result |
|---|---|
| `{row_id}` *(default)* | your id (`latlon`) / pano ID (`id`, `area`) |
| `{row_id}_{panoid}` | keeps both visible |
| `{date}/{panoid}` | sub-folder per capture month |
| `{mode}_{index:05d}` | `latlon_00042` |
| `campus_{lat:.5f}_{lon:.5f}` | coordinates in the name |

Rules: each path segment is sanitised (`..`, odd characters → `_`); a `/` creates sub-folders; if two rows resolve to the same name the second gets `_<panoid>` (then `_<n>`) — **nothing is silently overwritten**. `{index}` counts in sorted `row_id` order within the run, so avoid it when you plan to add rows later. A bad template fails immediately in 1.3, not after an hour of downloading.

---

## 5. The metadata schema

Every mode writes exactly these columns to `metadata.csv`:

| Column | Meaning |
|---|---|
| `row_id` | Your id (`latlon`) or the pano ID (`id`, `area`) |
| `mode` | `id` / `latlon` / `area` |
| `status` | `ok`, `not_found`, or `error` |
| `panoid` | Google pano ID |
| `lat`, `lon` | Position of the matched panorama |
| `query_lat`, `query_lon` | Your input point (`latlon` only) |
| `distance_m` | Query point → matched pano, metres (`latlon` only; **blank** for `id`/`area`) |
| `date` | Capture date: `YYYY-MM` (official) or `YYYY-MM-DD` (some third-party) |
| `heading_deg`, `pitch_deg`, `roll_deg` | Orientation as reported by Google (degrees) |
| `elevation_m` | Elevation at capture location |
| `country_code` | Two-letter country code |
| `source` | `launch`, `scout`, `innerspace`, `cultural_institute`, or a third-party app |
| `is_third_party` | True for user-contributed panoramas |
| `uploader`, `copyright_message` | Creator / credit line — **keep with the images** |
| `filename` | Name resolved from `NAME_TEMPLATE`, no extension |
| `image_file`, `crop_file` | Relative paths of files actually on disk (blank if none) |
| `image_error` | Download / crop problem, if any |
| `error` | Metadata-fetch problem, if any |

`metadata_qc.csv` (step 5.1) adds `qc_status` (`ok`, `outofrange`, `not_found`, `error`). `metadata.csv` itself is never modified by QC.

---

## 6. Resume, retry, redo

| Situation | Do this |
|---|---|
| Colab disconnected / you stopped the cell | Re-run the same cells with the **same `RUN_NAME`** — finished items are skipped |
| Some rows `not_found` / `error` | Tick `RETRY_FAILED`, re-run 2.2 → 2.3 → 3.1 → 4.1 |
| Image downloads failed | Just re-run 3.1 (missing files are fetched; existing are skipped) |
| You changed radius / locale / area / mode | The notebook warns "settings differ" — use a **new `RUN_NAME`** (or `FORCE_REDO`) |
| Want everything fresh | Tick `FORCE_REDO` |
| Want images after a metadata-only survey | Tick `DOWNLOAD_IMAGES`, run 1.3 then 3.1 (panorama details are re-fetched by ID for each missing image) |

Why it's crash-safe: results are appended to `progress.jsonl` the moment they exist; for `area`, a tile is marked complete only *after* its panos are written, so an interrupted tile is redone, not lost. Images are written as `*.partial.jpg` and renamed on completion; stale partials are deleted at the start of 3.1.

---

## 7. Quality control

**5.1** applies to `latlon` mode. Rows with `distance_m > QC_MAX_DISTANCE_M` get `qc_status = outofrange` in `metadata_qc.csv`. `QC_ACTION`:
- `flag` *(default)* — only label rows; nothing is touched.
- `move_to_rejected` — move their image and crop into `rejected/` (paths in `metadata_qc.csv` updated).
- `delete` — remove the files; runs **only if `CONFIRM_DELETE` is ticked**.

Run 5.1 last: re-running 3.1 afterwards would re-download anything you moved or deleted.

**5.2 Legacy repair** is for old `metadata.csv` files from the previous downloader notebook in which pandas had turned integer ids into floats (`12.0.jpg`). It has a dry-run default, renames only file *names* (never folders), and writes `<name>_fixed.csv`. New runs never need it.

---

## 8. Troubleshooting

| Symptom | Likely cause → fix |
|---|---|
| Drive prompt keeps appearing / folder missing | Approve the prompt once per session; or untick `MOUNT_DRIVE` and use `/content/...` (temporary) |
| `numpy` / binary-incompatibility error after 0.1 | **Runtime ▸ Restart session**, then Run all again |
| Everything `not_found` in `latlon` | Radius too small for sparse coverage (raise `SEARCH_RADIUS_M`), no Street View there, lat/lon swapped, or `SEARCH_THIRD_PARTY` set unexpectedly |
| Many `error` rows mentioning 429 / 403 / timeouts | Rate-limited: lower `CONCURRENCY`, raise `REQUEST_DELAY_S`, wait, re-run with `RETRY_FAILED` |
| `error` rows starting `pano no longer resolves` | Pano ID is stale — pano IDs are not permanent |
| "N tiles is a large sweep" assertion | Boundary is big; check units/coordinates, or tick `ALLOW_LARGE_AREA` |
| "Column(s) not found" | Set `LATLON_ID_COL / LAT_COL / LON_COL` to your CSV's headers |
| "Settings differ from when this RUN_NAME's logs were written" | You changed inputs under an existing run — use a new `RUN_NAME` or `FORCE_REDO` |
| Crops look sideways / backwards | Image centre isn't forward for that coverage — set `CROP_YAW_OFFSET_DEG` |
| Image files exist but look corrupt | Typically left by the older notebooks (non-atomic writes) — delete them and re-run 3.1 |
| Shapefile won't load | Make sure `.dbf/.shx/.prj` sit beside the `.shp`, or pass a `.zip`; or convert to GeoPackage |
| It worked yesterday, now fails everywhere | `streetlevel` relies on unofficial endpoints that can change — `pip install -U streetlevel` and check its issue tracker |

---

## 9. What changed vs the two source notebooks

**Kept from `GSV_Acquisition_Unified`:** the three modes and the standardized schema; async pool; resumable logs; naming template; metadata-only toggle; shapefile / GeoPackage areas with clip-to-polygon; the two-stage area design; map preview; zip.

**Kept from `SVI_downloader_streetlevel`:** CSV `id, lat, lon` input (now also paste / upload); filenames after *your* id (via `{row_id}`); dashcam-style crop with FOV and trims; retry-failed; Drive output; `distance_m` flagging and out-of-range cleanup; the `12.0` filename repair; summary export; zip.

**Changed or fixed:**

| Area | Before | Now |
|---|---|---|
| UI | ipywidgets buttons | Colab forms (`@param`) — fewer moving parts, works with Run all |
| Dependencies | `opencv-python` imported but never used | Dropped — the crop only ever used Pillow |
| `area` resume | Tile items were never marked done, so every re-run re-swept all tiles | A completion marker per tile; re-runs make zero tile requests |
| `area` clipping | Applied after the date lookups (wasted requests) | Applied **before** lookups |
| `area` failures | Failed lookups silently dropped | Kept in `metadata.csv` with `status=error` and the message |
| Log reuse | A shared log could leak old rows into a new run | Per-run folders; rows filtered to the current work list; settings-changed warning |
| Ids | Read as numbers → `12.0` | Read as text and cleaned; duplicates renamed |
| Images | Written in place (interruption could leave a corrupt file that looked finished) | Atomic write via `.partial.jpg` |
| Extra requests | Every image re-fetched pano metadata | Reuses metadata already fetched in the session; refetches only when needed |
| `distance_m` | `0` for `id`/`area` | Blank (no query point) — avoids biasing averages |
| Retries | None | Exponential backoff (`MAX_RETRIES`) |
| Cleanup cell | Titled "remove out-of-range" but actually renamed `.0` files | Split into real QC (5.1, safe by default) and a legacy repair (5.2, dry-run default) |
| Crop | Centre only | Adds `CROP_YAW_OFFSET_DEG` with seam wrap-around; file tag records FOV/yaw |
| Reproducibility | — | `run_config.json`, `ATTRIBUTION.txt` |

---

## 10. Limitations

- **Unofficial access.** `streetlevel` can break without notice when Google changes internals; and use must be compatible with the applicable terms.
- **`area` returns the most recent coverage per location** — older captures of the same spot are not enumerated.
- **Official dates are month-level.**
- **Pano IDs are unstable** over months; archive images and `metadata.csv`.
- **Crop orientation is an assumption** (image centre = forward); verify for non-car coverage.
- **Not validated against live Google endpoints in the build environment** — logic was tested offline with a mock; run the demo first.
