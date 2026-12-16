# Pass Rate Over Expected and NFL Team Performance

This repo explores how an NFL team's Pass Rate Over Expected (PROE) relates to its performance and team building, including winning percentage, scoring (PPG),  and quarterback salary, across the 2016–2025 regular seasons.

## Overview

Coaches have to decide on every play whether to run or pass. Pass Rate Over Expected (PROE) measures how often a team passes compared to how often an average team would pass in the same situation (down, distance, field position, score and time left). A positive PROE means a team passes more than expected; a negative PROE means it runs more than expected.

Our main question is: How does a team's PROE relate to its success on the field and how it builds its roster?

## Interesting Insight: Teams That Pass More Than Expected Score More
![Scatter plot of NFL team logos showing an upward relationship between average pass rate over expected and points per game, 2016-2025](proe_vs_ppg.png)

From 2016–2025, NFL teams that passed more than expected tended to score more points. Kansas City passed about eight percentage points more than expected, the most of any team, and averaged about 26.6 points per game. When we split teams into tiers each season, the most pass-heavy teams averaged about 25.5 points per game, compared with 21.3 for the most run-heavy teams. Baltimore is the biggest exception: it ran more than expected but still scored about 26 points per game, showing that a strong run game can also produce a top offense.

## Data Sources and Acknowledgements

Play-by-play data and player stats: https://github.com/nflverse/nflverse-data. We used pass_oe from the play-by-play files to calculate PROE, and the player stats files to check which quarterbacks played.

Points per game: https://www.espn.com/nfl/standings

Win percentage and rushing statistics: https://www.nfl.com/standings/ and team stats

Quarterback salaries and salary cap: https://overthecap.com

## Current Plan

Our goal is to explore whether NFL teams that pass more than expected see better results. Using PROE from the 2016–2025 regular seasons, each group member compares PROE to a different measure of team success: win percentage (Andrew), points per game (Colin) and quarterback salary (Nick). Our final report combines these comparisons with visualizations, tables and written analysis in `proe_analytics.qmd`

## Repo Structure

In this repo, you will find:

- **`proe_analytics.qmd`** and **`proe_analytics.pdf`**: our final report, written in Quarto, and its rendered PDF
- **`WiP_Presentation/`**: our work-in-progress presentation, which shows where our project stood midway through
- **`necessary_files/`**: the raw data files we used, including nflverse play-by-play and player stats, Over The Cap quarterback salaries and salary cap data
- **`espn_standings_raw.csv`** and **`proe_2016_2025.csv`**: data we scraped or calculated and saved, so the report can be reproduced
- **`proe_vs_ppg.png`**: the plot shown in this README
- **`Project_Checklist.md`**: the checklist and deadlines from our supervisor
- **`Project_Context.pdf`**: the project instructions and requirements



## Authors
Andrew Speer- andrewjspeer@gmail.com

Nick Kasper- Nak5689@psu.edu

Colin Thurow- thurowcolin8@gmail.com
