# SVI Acquisition Toolkit (unified)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/svi-acquisition-unified/blob/main/notebooks/SVI_Acquisition_Unified.ipynb)
[![License: MIT](https://img.shields.io/badge/code%20license-MIT-blue.svg)](LICENSE)

One Google Colab notebook to acquire **Google Street View** metadata and imagery three ways — by **pano ID**, by **lat/lon points**, or for a whole **area** (bounding box, shapefile, GeoPackage, GeoJSON) — into **one standardized metadata schema**.

Built on [`streetlevel`](https://github.com/sk-zk/streetlevel) by sk-zk. This repository merges two earlier notebooks, `GSV_Acquisition_Unified` and `SVI_downloader_streetlevel`, into a single tool (see [what changed](docs/GUIDE.md#9-what-changed-vs-the-two-source-notebooks)).

> **Read this first — responsible use.** `streetlevel` uses Google's *internal, unofficial* endpoints, and the imagery is © Google (or its third-party contributors). Make sure your use is allowed by the applicable terms and by your institution's data policy, keep concurrency modest, and credit sources (see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)). Nothing here is legal advice. Google also offers official Street View APIs; prefer them where they fit your project.

## Features

| | |
|---|---|
| **Three modes** | `id` · `latlon` (nearest pano + `distance_m`) · `area` (every pano in a polygon, dated) |
| **One schema** | Same `metadata.csv` columns whichever mode you use ([schema](docs/GUIDE.md#5-the-metadata-schema)) |
| **Metadata-only toggle** | Survey coverage and capture dates with zero image bytes; add images later |
| **Dashcam-style crop** | Forward-facing slice of each panorama, adjustable FOV / trim / yaw, saved *beside* the original |
| **Your own filenames** | `NAME_TEMPLATE` such as `{row_id}`, `{date}/{panoid}`, `campus_{lat:.5f}_{lon:.5f}`; collisions never overwrite |
| **Async & polite** | Bounded worker pool, pacing delay, automatic retries with backoff |
| **Resumable** | Every result is logged the instant it's known; stop and re-run any time. Atomic image writes — no corrupt half-files |
| **Retry / QC** | Re-fetch only failures; flag, move or delete matches too far from your point |
| **Reproducible** | `run_config.json` (settings + library versions) and `ATTRIBUTION.txt` saved with every run |

## Quick start (Google Colab)

1. Push this repo to GitHub, replace `YOUR-GITHUB-USERNAME` in the badge URL above (and in the notebook's first cell), then click **Open in Colab**. Or upload `notebooks/SVI_Acquisition_Unified.ipynb` straight to Colab.
2. **Runtime ▸ Run all.** The defaults run a 3-point demo (Monas, Bundaran HI, Kebun Raya Bogor) and write to `MyDrive/SVI_downloads/demo_run/`. Approve the Google Drive prompt, or untick `MOUNT_DRIVE` in step **0.3** to use temporary Colab storage.
3. For your own data, edit the form cells **1.1 → 1.3**, give the run a new `RUN_NAME` in **0.3**, and run again.

Stuck? See [Troubleshooting](docs/GUIDE.md#8-troubleshooting).

## The three modes at a glance

| Mode | Input | Best for |
|---|---|---|
| `id` | Pano IDs (pasted, `.txt`, or `.csv`) | Re-fetching known panoramas |
| `latlon` | `id, lat, lon` — pasted, CSV path, or browser upload | Crash sites, survey points, sample locations |
| `area` | `bbox`, `.shp`, `.gpkg`, or `.geojson` | "All SVI in this campus / district" |

`area` is two-stage: a z17 coverage-tile sweep finds every pano ID (no dates in that response), then each unique pano is looked up once for its capture date and full metadata. Points outside a polygon boundary are dropped *before* the lookups to save requests.

## Output

```
<OUTPUT_ROOT>/<RUN_NAME>/
├── metadata.csv             standardized schema, every mode
├── metadata_qc.csv          (step 5.1) adds qc_status
├── images/                  full panoramas       (if DOWNLOAD_IMAGES)
├── dashcam_crop/            forward-facing crops (if CROP_ENABLE)
├── progress.jsonl           resumable log, stage 1
├── progress_enriched.jsonl  resumable log, area stage 2
├── run_config.json          settings + library versions
└── ATTRIBUTION.txt          provenance & credit notice
```

## Run locally (optional)

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/svi-acquisition-unified.git
cd svi-acquisition-unified
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/SVI_Acquisition_Unified.ipynb
```

Outside Colab, set `MOUNT_DRIVE` off in step 0.3; results go to `./svi_output/`. Use `csv_path` instead of `upload` for lat/lon input. The `!pip` line in cell 0.1 works in Jupyter; skip it if you installed from `requirements.txt`.

## Repository layout

```
notebooks/SVI_Acquisition_Unified.ipynb   the notebook
docs/GUIDE.md                             full user guide (modes, parameters, schema, troubleshooting)
examples/points_example.csv               sample id,lat,lon input
ACKNOWLEDGMENTS.md                        credits, data & software attributions, suggested wording
requirements.txt                          for non-Colab use
LICENSE                                   MIT (code & docs only)
```

## Testing status

The notebook's logic (all three modes, resume, retries, polygon clipping, naming, crop geometry, QC, legacy repair, zip) was exercised offline against a mock of the `streetlevel` API, and call signatures were checked against the `streetlevel` 0.13.0 source. **It has not been run against live Google endpoints from the build environment**, and `streetlevel` can break when Google changes its internals — so do the 3-point demo first, then scale up. Please open an issue if something breaks.

## License

Code and documentation: **MIT** (see [LICENSE](LICENSE)). This does **not** cover Street View imagery or metadata retrieved with the tool — those remain subject to Google's and contributors' rights.

## How to credit

If this toolkit helps your work, please credit this repository **and** the upstream pieces it depends on — suggested wording is in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md#suggested-wording-for-papers-and-reports).
