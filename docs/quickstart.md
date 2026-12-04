# Quick start

You need a web browser and, to run it locally, Python 3 (only to start a small
web server; the dashboard itself is plain HTML and JavaScript).

```bash
git clone https://github.com/Doct3rWatson/AGEL_lensing-db-dashboard.git
cd AGEL_lensing-db-dashboard
python3 -m http.server 8000
```

Then open <http://localhost:8000/> in your browser.

```{note}
Opening `index.html` by double-clicking it (a `file://` address) will show an
empty page, because browsers block the page from reading
`spec_conf_lens_db.csv` that way. Always serve the folder as above, or use
GitHub Pages ([Deploying](deploying.md)).
```

The page loads three libraries from public CDNs (Chart.js, its zoom plugin with
Hammer.js, and PapaParse), so you need an internet connection the first time.

## What is in the repository

| Path | Purpose |
|---|---|
| `index.html` | The whole dashboard: layout, styling and JavaScript |
| `spec_conf_lens_db.csv` | The table of lens systems that the page plots |
| `archive/` | Dated earlier versions of the page (see [Archive](archive.md)) |
| `docs/` | This documentation |

## Updating the plot

Edit or replace `spec_conf_lens_db.csv` (see [Data format](data-format.md)),
reload the page, and the map, charts and year slider update. No build step is
needed.
