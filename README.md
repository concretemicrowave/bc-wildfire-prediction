# BC wildfire prediction

**Question.** How much does adding pre-fire forest attributes (leading tree species, stand age, crown closure) to daily fire weather improve the prediction of which grid cells burned in British Columbia in 2023–2025, for models trained on 2015–2022?

**Status: preliminary.** Data cleaning is in progress. There is no modelling yet.

## Notebooks

Run them in order. Each one downloads its own raw data into `data/raw/` and writes its results to `data/clean/`. Neither folder is stored in this repository.

| Notebook | What it does | What it writes |
|---|---|---|
| `01_fire_perimeters` | Fire perimeters → fraction of each 2 km cell burned, per fire season | `burned_cell_year`, `grid_cells`, `fire_perimeters_clean` |
| `02_weather_stations` | Hourly weather station data → clean daily fire weather per station | `weather_station_daily`, `weather_stations` |
| `03_vegetation` | Yearly Vegetation Resources Inventory files → leading species, stand age and crown closure of each cell before each fire season | `vegetation_cell_year` |

Every step in a notebook says what it does and why, runs the code, and prints the counts before and after. Each notebook ends with a table of all its steps, a description of its output columns, and its known limitations.

## Setup

Python 3.12, then:

```
pip install -r requirements.txt
```

Notebook 02 downloads about 2.4 GB. Notebook 03 needs roughly 100 GB of free disk and about 45 minutes.

## Still to do

- Estimate weather for each grid cell from the stations.
- Model A (weather only) and Model B (weather and vegetation).

## Commit messages

Every commit uses the same four parts:

```
area: what changed

Why:   the reason for the change
What:  the files or steps added or changed
Check: how it was verified
```

`area` is one of `setup`, `fire`, `weather`, `vegetation`, `model`, `docs`.
