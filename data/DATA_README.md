# Data used in the practicals

| File | Track | Real or synthetic | Source and licence |
| --- | --- | --- | --- |
| `water_flow_daily.csv` | Water | **Synthetic** (made-up catchment, 2022-2023, daily) | Generated for this lab |
| `water_flow_clean.csv` | Water | Cleaned companion to `water_flow_daily.csv` | Duplicate rows removed; invalid negative flows and missing dates represented as missing |
| `rain_daily.csv` | Water | **Synthetic**, same catchment | Generated for this lab |
| `concrete.csv` | Civil | **Real** (1,030 mixes) plus injected problems | UCI Concrete Compressive Strength, I-Cheng Yeh (1998), CC BY 4.0, https://doi.org/10.24432/C5PK67 |
| `places.gpkg` | Geospatial | **Real** (Natural Earth populated places, Great Britain) plus injected problems | Natural Earth, public domain |
| `rivers.gpkg` | Geospatial | **Real** (Natural Earth river centerlines, Great Britain) plus injected problems | Natural Earth, public domain |
| `projects_ev.csv` | Engineering management | **Synthetic** (40 projects, 12 months) | Generated for this lab |

## Why some data is synthetic

The Environment Agency flow data and the Mendeley earned-value dataset could not be downloaded when this repo was built. The synthetic files use the same shape as the real data so the prompts work unchanged. To use real river data, download daily flow for one gauge from the EA Hydrology service (https://environment.data.gov.uk/hydrology/doc/reference, Open Government Licence v3) or the UK National River Flow Archive, then rename the columns to `date`, `flow_ml_d` and `quality`, and re-run the cleaning prompts. Expect different counts from the answer key.

## Problems added on purpose

- **water_flow_daily.csv:** 3 duplicate rows, a 2-day gap, 2 sensor-error values of -999, a few "Suspect" quality flags, and flow in Ml/d (not m3/s).
- **water_flow_clean.csv:** cleaned companion; duplicate timestamps are deduplicated, -999 sensor errors are blanked and flagged "Suspect", and missing calendar dates are added with blank flow and "Missing" quality. The raw file is unchanged.
- **concrete.csv:** 60 rows with strength in psi (column `strength_psi`) and none in MPa, missing water and superplasticizer values, 3 rows with age 0, and duplicate rows.
- **places.gpkg / rivers.gpkg:** both layers are in EPSG:4326 (degrees). Places has 3 duplicate rows and 2 empty geometries; rivers has 1 empty geometry.
- **projects_ev.csv:** costs are cumulative; 14 projects are reported in thousands of dollars (`k$`) and the rest in dollars; 4 missing project-months; 5 duplicate rows; one zero and one negative actual-cost value.
