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

## Licences and credits

- Concrete data: UCI Concrete Compressive Strength (I-Cheng Yeh, 1998), CC BY 4.0, https://doi.org/10.24432/C5PK67
- Places and rivers: Natural Earth (public domain), https://www.naturalearthdata.com/
- Water flow and project cost data: synthetic (made up for this lab)
