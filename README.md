# DATA 607 Lab 9: Sports History from Documented HTTP APIs

- **Course:** DATA 607, CUNY SPS M.S. Data Science, Fall 2026
- **Professor:** Darwhin Gomez
- **Student:** Sarah Abdelrahman

## Overview
This lab uses the documented MediaWiki Action API (through `httr2` in R) to pull
sports-history data from Wikipedia, save raw API snapshots in SQLite, and build
tidy tables and an interactive map. The base code is the professor's original lab;
my work is in Challenge 1, Challenge 2, the reflection, and the disclosure.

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
| `Lab9_Sarah_Abdelrahman_final.qmd` | Quarto source (original lab with my edits) |
| `Lab9_Sarah_Abdelrahman_final.html` | Rendered report |

**Rendered report on RPubs (interactive map):** https://rpubs.com/SarahMSDS/data607-lab9-final-sports-history

## How to run
1. Install the packages:
   ```r
   install.packages(c("httr2","jsonlite","rvest","xml2","dplyr","tidyr","stringr",
                      "purrr","tibble","DBI","RSQLite","knitr","DT","plotly"))
   ```
2. Open the `.qmd` in RStudio and click **Render**.
3. An internet connection is needed, because the data is pulled live from Wikipedia.

## Notes
- Wikipedia is community-edited, so each page's revision ID and retrieval time are saved for reproducibility.
- Canadian NHL and MLB titles are kept in the table but left off the U.S. map.
- AI assistance (Claude by Anthropic) is disclosed in the final section of the report.
