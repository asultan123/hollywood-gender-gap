# Hollywood Gender Gap — data dashboard

Static dashboard summarizing recurring numbers from USC Annenberg, UCLA, TIME,
and academic research on gender representation and pay in Hollywood.

**Live URL:** https://asultan123.github.io/hollywood-gender-gap/

## Stack

- Single `index.html` (~280 LOC)
- Chart.js loaded from CDN — no build step
- Data in `data.json`, fetched client-side
- Hosted on GitHub Pages

## Data sources

- USC Annenberg — Inequality in Popular Films (2007–2024 longitudinal)
- UCLA Hollywood Diversity Report 2024 / 2025
- TIME 2015 — career-peak analysis (n=6,000 actors)
- LSE 2019 — controlled-regression on Hollywood pay gap
- University of Huddersfield 2019 — per-film salary study
- Journal of Cultural Economics 2024 — action films and the gap

## Updating

Edit `data.json` and push to `main`. GitHub Pages re-deploys within ~1 minute.
