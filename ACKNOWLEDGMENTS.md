# Acknowledgments

This toolkit stands on the work of many people and organisations. Please keep these credits with any copy or fork, and use the wording at the bottom when you publish results.

> Items in **[brackets]** are placeholders for you to complete or delete — they are things only the author can know (funding, collaborators, data providers).

## 1. Core dependency

| | |
|---|---|
| **[`streetlevel`](https://github.com/sk-zk/streetlevel)** | Python library for downloading panoramas and metadata from street-level imagery services. Created and maintained by **sk-zk**; MIT licence, copyright © 2022 skzk. Everything this notebook does with Street View — nearest-pano search, lookup by ID, coverage tiles, panorama download — is `streetlevel`. [Documentation](https://streetlevel.readthedocs.io/). Tested here against v0.13.0. |

## 2. Imagery & metadata

- **Google Street View.** Imagery and metadata are © Google, and, for user-contributed panoramas, © the individual contributors. The `uploader` and `copyright_message` columns in `metadata.csv` record who they are — **keep those columns with the images and credit them when you publish.**
- `streetlevel` accesses Google's *internal, unofficial* endpoints rather than a licensed API. It is the responsibility of each user to check that their use is permitted by Google's applicable terms of service and by their own institution's data-governance and ethics requirements. Google's official Street View APIs are an alternative where they meet your needs. This is not legal advice.

## 3. Platforms

- **Google Colab** and **Google Drive** — the compute and storage environment the notebook is designed for.
- **Jupyter / IPython** — notebook format and kernel.

## 4. Open-source libraries

[aiohttp](https://github.com/aio-libs/aiohttp) (aio-libs contributors) · [nest_asyncio](https://github.com/erdewit/nest_asyncio) (Ewald de Wit) · [Pillow](https://python-pillow.org/) (Pillow contributors) · [NumPy](https://numpy.org/) · [pandas](https://pandas.pydata.org/) · [GeoPandas](https://geopandas.org/) · [Shapely](https://shapely.readthedocs.io/) · [pyogrio](https://github.com/geopandas/pyogrio) · [Folium](https://python-visualization.github.io/folium/) · [tqdm](https://github.com/tqdm/tqdm)

Each is © its respective authors and distributed under its own licence — see the individual projects.

## 5. Map preview basemap

The optional map in step 4.3 uses the **CARTO "Positron"** basemap with data **© [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, © [CARTO](https://carto.com/attributions)**. Keep that attribution if you export or screenshot the map.

## 6. Predecessor work

This notebook consolidates two earlier notebooks by the same author:
- `GSV_Acquisition_Unified` — three-mode acquisition with a standardized metadata schema.
- `SVI_downloader_streetlevel` — id/lat/lon downloader with dashcam-style crop.

## 7. Author, affiliation & contributors

- **Mohammad Raditia Pradana** — author. Spatial Modelling & Analysis Research Cluster (SPARC), Department of Geography, Universitas Indonesia.
- **[Co-authors / collaborators / supervisors who contributed ideas or testing]**
- **[Funding body and grant number, if any]**
- **[Data providers for any datasets you run through this tool, e.g. crash records — and any licence or sharing conditions]**

## 8. AI-assistance disclosure

The consolidation of the two notebooks into this one, the accompanying documentation, and the offline test harness were produced with the assistance of **Claude (Anthropic)**, and reviewed by the author. *Edit or remove this line to match your institution's or journal's disclosure policy.*

---

## Suggested wording for papers and reports

**Methods:**
> Street-level imagery and metadata were retrieved from Google Street View using the open-source `streetlevel` library (sk-zk; v[VERSION]; https://github.com/sk-zk/streetlevel) through the *SVI Acquisition Toolkit* (Pradana, 2026; [REPOSITORY URL]), accessed [DATE]. Imagery © Google [and its third-party contributors]. [Pano IDs are not stable over time; the retrieved images and metadata are archived at …]

**Figure / table credit line:**
> Street-level imagery © Google. Retrieved with `streetlevel` (sk-zk).

**Reproducibility:** every run saves `run_config.json` (settings, `streetlevel` version, Python version) and `ATTRIBUTION.txt` beside the data — cite the version recorded there.

**If you redistribute data:** Google's and contributors' rights apply to the images and metadata. Check what you are allowed to share before publishing a dataset; sharing only pano IDs, coordinates and your derived measurements is often easier than sharing the imagery itself.
