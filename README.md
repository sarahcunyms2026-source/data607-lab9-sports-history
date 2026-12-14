# DATA 607 Lab 9: Sports History from Documented HTTP APIs

**Course:** DATA 607, CUNY SPS M.S. Data Science, Fall 2026
**Professor:** Darwhin Gomez
**Student:** Sarah Abdelrahman

## Overview
This lab uses the documented MediaWiki Action API (through `httr2` in R) to pull
sports-history data from Wikipedia, save raw API snapshots in SQLite, and build
tidy tables and an interactive map.

## What it does
- Pulls the all-time NBA scoring leaders and MLB home-run leaders (top 10 each)
- Retrieves championship histories for the NBA, NFL, NHL, and MLB
- Builds `championships_clean` (one row per championship: league, season,
  winning team, winning city, state)
- Shows championship totals by city, team, and league, plus the top three cities
- Draws an interactive U.S. state heat map whose tooltip lists each state's
  championship total and winning cities

## Files
| File | Description |
|------|-------------|
| `Lab9_Sarah_Abdelrahman.qmd` | Quarto source code |
| `Lab9_Sarah_Abdelrahman.html` | Rendered report (download to view the interactive map) |

**Rendered report on RPubs:** https://rpubs.com/SarahMSDS/1482895

## How to run
1. Install the packages:
   ```r
   install.packages(c("httr2","jsonlite","rvest","xml2","dplyr","tidyr","stringr",
                      "purrr","tibble","readr","DBI","RSQLite","knitr","DT","plotly"))
   ```
2. Open the `.qmd` in RStudio and click **Render** (or run `quarto render Lab9_Sarah_Abdelrahman.qmd`).
3. You need an internet connection, because the data is pulled live from Wikipedia.

## Notes
- Wikipedia is community-edited, so the revision ID and retrieval time of every
  page are saved in SQLite for reproducibility.
- Canadian NHL and MLB titles are kept in the table but left off the U.S. map.
- AI assistance (Claude by Anthropic) is disclosed in the final section of the report.
