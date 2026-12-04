# lensing-db-dashboard

[![Documentation Status](https://readthedocs.org/projects/agel-lensing-db-dashboard/badge/?version=latest)](https://agel-lensing-db-dashboard.readthedocs.io/en/latest/?badge=latest)

A look at spectroscopically confirmed gravitational lensing systems over the years: an interactive all-sky map, redshift plot and discovery-by-year charts.

> **Not a data-processing package.** This is a static visualization page (`index.html` + `spec_conf_lens_db.csv`) for GitHub Pages. It plots a table in the browser; it does no reduction or analysis.

## Quick start

```bash
git clone https://github.com/Doct3rWatson/AGEL_lensing-db-dashboard.git
cd AGEL_lensing-db-dashboard
python3 -m http.server 8000      # then open http://localhost:8000/
```

Opening `index.html` directly (`file://`) will not load the data; serve the folder as above or use GitHub Pages.

| Path | Purpose |
|---|---|
| `index.html` | The dashboard |
| `spec_conf_lens_db.csv` | The lens-system table that is plotted |
| `archive/` | Dated earlier versions of the page |
| `docs/` | Documentation (Read the Docs) |

Documentation: <https://agel-lensing-db-dashboard.readthedocs.io/en/latest/>

## License

MIT. See [LICENSE](LICENSE).
