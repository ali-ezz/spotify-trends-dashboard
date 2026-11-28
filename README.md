# Spotify Trends Dashboard

A team project: a notebook that cleans a Spotify tracks dataset and a Dash dashboard that explores it by genre, year, popularity and audio features.

![Dashboard with filters, summary cards and the first row of comparison charts](docs/images/dashboard.png)

This repository is a fork of [Ahmedbakr78/data-visualization-SpotifyTrends](https://github.com/Ahmedbakr78/data-visualization-SpotifyTrends). It is not kept in sync with the upstream branch.

## What it does

The notebook reads the raw `dataset.csv` (114,000 rows), cleans it, adds a `Year` and a `Popularity_Category` column, and saves 113,382 rows. The dashboard loads that cleaned file and redraws its charts when the filters change.

## Features

- Filters for genre, year range, popularity scope and track or artist search
- Summary cards: track count, average popularity, top genre, top artist and year span
- 14 charts: column, bar, clustered and stacked, scatter, bubble, histogram, box, violin, line, area and heatmap
- A top tracks table
- CSV download of the filtered rows
- 3 helper tests for filtering and the summary values

## How it works

```mermaid
flowchart LR
    A[dataset.csv] --> B[five_a_data_prep.ipynb]
    C[Cached MusicBrainz years] --> B
    B --> D[spotify_cleaned.csv]
    D --> E[Dash app: app.py]
```

The app has two callbacks: one updates the cards, charts and table, and one builds the CSV download.

## Setup and run

The pinned versions were installed and tested with Python 3.14.

```bash
git clone --depth 1 https://github.com/ali-ezz/spotify-trends-dashboard.git
cd spotify-trends-dashboard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python spotify_trends_dashboard/app.py
```

Open http://127.0.0.1:8050. `HOST` and `PORT` environment variables (or `--host` and `--port`) change the address. The app starts in Dash debug mode, so use it locally only.

Run the tests:

```bash
python -m pytest
```

The cleaned CSV is already committed, so the notebook is only needed to rebuild it:

```bash
cd spotify_trends_dashboard
jupyter lab five_a_data_prep.ipynb
```

The notebook can look up missing release years in the Spotify Web API (needs `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET`) and in MusicBrainz (limit set by `MB_MAX_LOOKUPS`). See [.env.example](.env.example) for the names; set them in your shell. The saved notebook outputs show paths from the author's machine.

## Results

From the committed files:

| Item | Value |
| --- | --- |
| Raw rows (saved notebook output) | 114,000 |
| Cleaned rows | 113,382 |
| Unique track IDs | 89,585 |
| Genres | 114 |
| `Year` range | 1987 to 2026 (29 distinct values) |
| Rows with `Year` = 2015 | 97,454 (about 86%) |

**Read the year charts with care.** The cached metadata file holds only 345 track years. Other missing years are filled by the notebook from artist, genre and overall medians, so most `Year` values are estimates, not real release dates.

## What was checked

- Checked: dependency install, the 3 tests, and starting the dashboard, which loaded all 113,382 rows and drew the charts (the screenshot above).
- Not verified: the notebook was not re-run, the Spotify and MusicBrainz lookups were not exercised, and the filters and CSV download were not tested in the browser.

## Limitations

- Year-based filters and the line and area charts are dominated by imputed years.
- There is no live deployment.
- Git history still holds a committed virtual environment, `node_modules` and a browser extension copy, so a full clone is much larger than the current files. `--depth 1` avoids this.
- An earlier version of this repository also held a React search interface (`5A_Search`) unrelated to the Spotify data. It was removed; a version of that app is in [student-management-platform](https://github.com/ali-ezz/student-management-platform).

## Project structure

```text
dataset.csv                      raw data
requirements.txt
spotify_trends_dashboard/
  app.py                         Dash dashboard
  five_a_data_prep.ipynb         data cleaning notebook
  dataset_5a/
    spotify_cleaned.csv          data used by the app
    spotify_track_metadata_years.csv
tests/test_app_helpers.py
docs/images/
```

## Team and data

Team project. Members, as listed in the upstream [Members.md](https://github.com/Ahmedbakr78/data-visualization-SpotifyTrends/blob/main/Members.md):

- Ahmed Abobakr Hanafi ([Ahmedbakr78](https://github.com/Ahmedbakr78))
- Ali Ez Alyan ([ali-ezz](https://github.com/ali-ezz))
- Ahmed Sabry Hamza
- Ahmed AbdulNasser Sayed
- Ahmed Mohamed Mohamed

Data: Maharshi Pandya, [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) on Kaggle, as cited in the upstream [CITATIONS.md](https://github.com/Ahmedbakr78/data-visualization-SpotifyTrends/blob/main/CITATIONS.md). Release years come partly from [MusicBrainz](https://musicbrainz.org/). The upstream citations note that AI assistance was used for code review, dashboard refinement and documentation.

## License

[GNU AGPL-3.0](LICENSE), the license of the upstream project.
