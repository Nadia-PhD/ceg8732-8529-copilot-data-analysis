# Copilot data analysis lab

Practical repo for the lecture **AI-assisted programming for data analysis with GitHub Copilot**, for **CEG8732 and CEG8529** (water, civil, geospatial and engineering management tracks).

## Start here

1. Click **Use this template**, then create your own copy (or open this repo as given).
2. Open a **Codespace**: *Code* button, *Codespaces* tab, *Create codespace*. Python, Jupyter, pandas, geopandas and the Copilot CLI are installed for you.
3. Open the starter notebook for your track in `starter/` and click **Run All**.
4. Open Copilot Chat on github.com (or in the Codespace) and follow the worksheet prompts.

You do not need a terminal. The Copilot CLI is there for anyone who prefers it.

## What is in here

| Folder | What it holds |
| --- | --- |
| `data/` | The datasets for the four tracks, with problems added on purpose. See `data/DATA_README.md`. |
| `starter/` | One short, runnable notebook per track. The last cell fails on purpose for the debugging demo. |
| `challenges/` | One notebook per track with a planted mistake for Practical 2. Outputs are already saved, so you can read them without running anything. |
| `handouts/` | The verification checklist and a prompt journal template. |
| `.github/` | Example agent, skill and MCP files for the guided tour in Cycle 2. |

## Your 14 prompts

Each pair has 14 Copilot prompts for the whole session (see the worksheet). Running code is free: click Run All as often as you like.

## Instructions file

In Practical 2 you create `.github/copilot-instructions.md` yourself. It is not in the repo on purpose, so that the Cycle 1 answers are the "before" case.

## Optional extras

- `.github/agents/data-qa-reviewer.agent.md`: a specialist reviewer (agents need a paid plan or the CLI).
- `.github/skills/data-cleaning-report/SKILL.md`: a skill that loads when you ask for a cleaning report.
- `.github/mcp.example.json`: the format of an MCP server config. Rename it to `mcp.json` to enable it.

## Water analysis: cleaning and results

**Source/licence:** `data/water_flow_daily.csv` and `data/rain_daily.csv` are synthetic daily data for a made-up catchment, generated for this lab. **Date retrieved:** not applicable (created for the lab).

| Before processing | Rows | Columns and types | Missing values |
| --- | ---: | --- | --- |
| Flow (`water_flow_daily.csv`) | 731 | `date` string, `flow_ml_d` float, `quality` string | 0 in each column |
| Rain (`rain_daily.csv`) | 730 | `date` string, `rain` float | 0 in each column |

The flow series spans 2022–2023 and contains three exact duplicate rows, two missing dates (2022-08-14 and 2022-08-15), two `-999` sensor-error readings, and ten `Suspect` readings. Flow is recorded in Ml/d. The rain series has daily values, but its unit is not specified in the data files or notes.

**Actions taken:** removed three duplicate flow rows (731 to 728); inserted and linearly interpolated the two missing dates (728 to 730); replaced and interpolated two `-999` readings; marked all four interpolated rows `Estimated`; converted flow to m³/s by dividing Ml/d by 86.4; excluded ten `Suspect` readings from flow statistics; summed 365 daily rain values into 12 monthly totals for 2022. The raw CSVs were left unchanged.

| After processing | Rows | Columns and types | Missing values and remaining known issues |
| --- | ---: | --- | --- |
| Flow output (`data/water_flow_clean.csv`) | 730 | `date` string, `flow_m3_s` float, `quality` string | 0 in each column; ten `Suspect` rows remain, but are excluded from flow statistics |
| 2022 rainfall summary (not saved separately) | 12 | month datetime, monthly `rain` total float | 0; rainfall unit remains unspecified |

**Findings:** median flow is 3.0 m³/s and Q95 is 0.7 m³/s (rounded to one decimal, using 720 `Good`/`Estimated` observations). January has the highest rainfall total within 2022 (207.7 in the file's unspecified units); January 2023 is higher across the full two-year series.

**Checks performed:** inspected input row counts, column types, missing values, duplicate dates, date gaps, negative flows, and quality flags; ran the notebook cleaning and calculations; verified 730 consecutive flow dates with no missing or negative flow values and 720 observations used for statistics; compared monthly rainfall totals across 2022.

**Human checks still needed:** confirm that linear interpolation is appropriate for the missing dates and sensor errors; confirm the rainfall unit and whether each daily value represents a depth to be summed monthly; review how `Suspect` flags should be treated for the intended use.

## Licences and credits

- Concrete data: UCI Concrete Compressive Strength (I-Cheng Yeh, 1998), CC BY 4.0, https://doi.org/10.24432/C5PK67
- Places and rivers: Natural Earth (public domain), https://www.naturalearthdata.com/
- Water flow and project cost data: synthetic (made up for this lab)
