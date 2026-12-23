# DATA-BASE-601.615
# NBA Basketball Database Management and Analytics System

Zifeng Ming (zming4@jhu.edu)  
Johns Hopkins University, 601.615 Databases, Final Project Phase II

This project builds a relational database of NBA history from 16 public CSV files and uses SQL to study team performance, home-court advantage and player backgrounds. Because the source files sometimes disagree with one another, I also check how far the scores can be trusted before drawing conclusions from them. The full discussion is in the report, `zifeng_ming.pdf`. This file explains how to view the results and reproduce them.

## Viewing the results

The easiest way to explore the project is the dashboard, which I named Baseline.

- **Online:** https://www.ugrad.cs.jhu.edu/~zming4/nba-v2/ runs the queries live on the JHU server.
- **Offline:** `NBA_Explorer.html` opens in any browser with JavaScript enabled and shows saved results.
- **As tables:** `results/Q01.csv` through `results/Q32.csv` contain the complete output of each query.

A good starting point is Utah's comeback from 34 points down at halftime. Open Games, choose the 1996–97 season and search for `29600194`.

In the report, Section 1 describes the data cleaning, Section 5 examines the reliability of the scores, and Section 10 serves as the user's guide.

## Repository structure

| Path | Contents |
|---|---|
| `raw/` | The 16 original CSV files |
| `cleaned/` | The nine tables loaded into the database, with rejected rows and audit files |
| `nba.sqlite` | The final SQLite database |
| `sql/` | Schema, indexes, the 32 analytical queries, dashboard queries and a MariaDB script |
| `src/` | Python modules for cleaning, loading, verification, benchmarking and export |
| `web/` | The PHP and JavaScript dashboard |
| `results/` | Query output, benchmark measurements and validation records |

The extracted project takes up about 2.3 GB, most of which is the play-by-play file.

## Reproducing the analysis

The pipeline requires Python 3.11 to 3.13 and SQLite 3.38 or later. From the project folder, run:

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 pipeline.py
```

This cleans the raw files, loads the database, runs all 32 queries and verifies the key results. The existing `cleaned/`, `results/`, `nba.sqlite` and `NBA_Explorer.html` are replaced only if every check passes. Query results should match mine, but timings and file hashes will vary by machine.

**Please copy `results/` before rebuilding.** Some validation records come from separate tests that the pipeline does not repeat: `results/maria/`, `php.csv`, `invalid_requests.csv`, `view_tests.json` and `live_adapter.json`.

To run only the cleaning step, use `python3 nba_cleaning.py`. It writes to a new `NBA_Cleaned` folder and leaves the database untouched. Both scripts accept `--source PATH` if the CSV files are stored elsewhere.

## Running the dashboard locally

The live version of the dashboard needs PHP with the SQLite extension:

```sh
php -S 127.0.0.1:8765 -t web
```

Then visit http://127.0.0.1:8765/index.php. Press Control-C to stop the server.

## Loading into MariaDB (optional)

I used SQLite for the final system, but the same schema and queries also run on MariaDB. To load the cleaned tables into an existing empty database, set the connection details and enter the password when prompted:

```sh
export NBA_HOST=your_host
export NBA_USER=your_user
python3 load_data.py --database your_database
```

Afterward, `sql/server_advanced.sql` can be run to add a stored procedure and demonstrate a transaction with savepoints. It requires the CREATE ROUTINE privilege.

## Data source

The data comes from Wyatt Walsh's NBA Database on Kaggle: https://www.kaggle.com/datasets/wyattowalsh/basketball. The report acknowledges the software and AI tools I used.
