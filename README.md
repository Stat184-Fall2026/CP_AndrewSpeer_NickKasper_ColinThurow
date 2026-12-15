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

Provide some information about what you intend to do with the project. You can additionally refer the visitor to your detailed plan document.

## Repo Structure

Use this section to explain the structure of your repo. This should help visitors quickly figure out where they should look to find certain elements. Further, you can use this space to highlight and briefly explain important/key files in the repo.


## Authors
Andrew Speer- andrewjspeer@gmail.com

Nick Kasper- Nak5689@psu.edu

Colin Thurow- thurowcolin8@gmail.com
