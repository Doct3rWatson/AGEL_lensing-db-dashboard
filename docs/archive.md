# Archive of earlier versions

`archive/` keeps dated snapshots of `index.html` so earlier versions of the
dashboard remain available:

| File | Date |
|---|---|
| `index_20260115.html` | 2026-01-15 |
| `index_20260116.html` | 2026-01-16 |
| `index_20260120.html` | 2026-01-20 |
| `index_20260129.html` | 2026-01-29 (identical to the current `index.html`) |

They read the table from the parent folder (`../spec_conf_lens_db.csv`), except
the 15 January snapshot, which loads its data from the companion
`Lensing-DB-redshifts` GitHub Pages site. Serve the repository root and open,
for example, `http://localhost:8000/archive/index_20260116.html`.

Because they read the current CSV, older snapshots show today's data rather
than the data of their date.
