# Data format

The dashboard reads `spec_conf_lens_db.csv` from the same folder as
`index.html`. It is a plain CSV with a header row. The current file has about
720 systems from 1979 to 2025.

| Column | Meaning |
|---|---|
| `name` | System name |
| `ra`, `dec` | Position in decimal degrees (J2000). Rows without valid numbers are dropped |
| `z_src` | Source redshift |
| `z_def` | Deflector (lens) redshift |
| `year` | Year of discovery or confirmation; sets the year slider range |
| `kind` | System type, for example `GAL-GAL`, `GAL-QSO`, `GRP-GAL`, `CLUST-GAL`, `QUASAR`. Common spellings are normalised (`GAL-GAL` becomes Galaxy-Galaxy) |
| `survey` | Discovery survey, for example `SLED`, `AGEL`, `SLACS`, `BELLS`, `SQLS`, `Serendipitous`. Surveys without a defined colour are grouped as "Others" |
| `paper` | ADS bibcode of the reference paper, used for the **View Paper** link |

Example row:

```text
name,ra,dec,z_src,z_def,year,kind,survey,paper
CL 1358+62,209.960625,62.518056,4.92,0.328,1997,CLUST-GAL,Serendipitous,1997ApJ...486L..75F
```

The page also accepts a few alternative column names (for example `RA`, `Dec`,
`z_source`, `z_lens`, `type`, `Database`), and treats a missing `year` as 2025.
Survey colours and system-type names are defined near the top of the script in
`index.html` (`surveyColorPalette`).

## Adding systems

1. Append rows to `spec_conf_lens_db.csv` with the columns above.
2. Serve the folder locally ([Quick start](quickstart.md)) and check the new
   points appear.
3. Commit and push; GitHub Pages republishes automatically.
