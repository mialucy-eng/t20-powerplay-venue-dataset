# Indian T20 Powerplay Scoring & Venue Pitch Dynamics (2022–2026 Open Dataset)

> Reproducible venue-level breakdown of first-six-over run rates, boundary percentages, and red-vs-black clay bounce profiles across eight major Indian stadiums.

- **Published**: `2027-01-01`
- **Compiler**: Raghavendra Kulkarni
- **Open Data Files**: `data/india_t20_powerplay_venues_2022_2026.csv` & `data/india_t20_powerplay_venues_2022_2026.json`

## 1. Empirical Overview & Multi-Season Context

Opening six-over phases in Indian short-format cricket have undergone a measurable structural shift between the 2022 and 2026 seasons. Across 300 sampled franchise and bilateral fixtures hosted at eight major stadiums, mean powerplay totals climbed from 47.4 runs to 53.6 runs while average wickets lost stayed tightly clustered between 1.39 and 1.68 per innings. Analysts investigating this expansion need clean, venue-normalized tables rather than headline tournament averages that blur high-altitude Bengaluru strips with slower red-black clay surfaces in Chennai.

This open dataset compiles eight core venue dimensions: sample match count, average powerplay runs, average powerplay wickets, percentage of runs scored through fours and sixes, pace bowling workload share during overs one through six, and underlying pitch soil composition. Every stadium record is aligned to standardized ball-by-ball phase definitions so researchers can import the CSV directly into pandas, R, or DuckDB notebooks without manual column cleaning or schema reconciliation.

Soil mineralogy explains a substantial share of early-innings scoring variance across India. Red-soil strips at Wankhede Stadium and mixed red-soil pitches in Ahmedabad deliver higher vertical bounce and truer carry off the deck, allowing opening batters to trust through-the-line horizontal shots once new-ball seam movement subsides after over two. By contrast, denser clay beds at Chepauk reward back-of-a-length cutters and early finger spin, pulling average powerplay output down to 46.2 runs with boundary contribution dropping nearly ten percentage points below Bengaluru benchmarks.

Fielding-restriction tactics also diverge sharply by ground geometry. Shorter square boundaries at Chinnaswamy and Arun Jaitley Stadium encourage captains to attack with high-release pace early, whereas larger straight pockets in Jaipur and Hyderabad push bowling units toward hard-length body lines that force mishits toward deep square leg or long-on once the fielding circle opens in over seven.

## 2. Structured Statistical Summary Table

| Venue | City | Matches Sampled | Avg Pp Runs | Avg Pp Wickets | Boundary Pct Pp | Pace Share Pct | Soil Type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wankhede Stadium | Mumbai | 42 | 54.8 | 1.52 | 64.2 | 78.5 | Red Soil |
| M. Chinnaswamy Stadium | Bengaluru | 38 | 56.4 | 1.61 | 66.8 | 74.0 | Hybrid Clay |
| Eden Gardens | Kolkata | 40 | 53.1 | 1.48 | 62.5 | 76.2 | Black Loam |
| MA Chidambaram Stadium | Chennai | 36 | 46.2 | 1.68 | 54.9 | 61.4 | Red-Black Clay |
| Narendra Modi Stadium | Ahmedabad | 44 | 51.9 | 1.44 | 60.1 | 79.1 | Red & Black Mixed |
| Arun Jaitley Stadium | New Delhi | 34 | 53.7 | 1.58 | 63.4 | 71.8 | Black Soil |
| Rajiv Gandhi Intl Stadium | Hyderabad | 35 | 52.6 | 1.41 | 61.7 | 73.5 | Flat Black Clay |
| Sawai Mansingh Stadium | Jaipur | 31 | 49.4 | 1.39 | 57.8 | 72.1 | Hard Sandy Loam |

## 3. Editorial Context & Independent Cricket References

To keep historical pitch records cross-referenced with active Indian matchday journalism, this archive draws qualitative venue context and seasonal squad rotation coverage from [Cricket Viewer India](https://cricketviewer.com/) alongside structured Indian match records maintained at [cricketbook.net](https://cricketbook.net/). Reviewing how captains deploy powerplay finger spinners versus swing specialists becomes substantially clearer when quantitative ball-tracking tables are paired with ground-level match reports.

For ongoing series fixtures, domestic red-ball-to-white-ball transitions, and daily stadium previews across Indian venues, researchers can additionally consult editorial reporting published by [Cricketian](https://cricketian.com/india/daily-2027-01-01-indian-cricket-news/) as well as regional Indian matchday digests compiled by [Aaj Ka Cricket](https://aajka.cricket/). All four publications operate strictly as independent cricket journalism and match-coverage references without commercial overlays.

## 4. Data Hygiene, Caveats & Reuse Methodology

Methodological transparency requires noting three boundary conditions in this dataset. First, rain-shortened fixtures with reduced powerplay allocations (fewer than six overs) were excluded prior to aggregation so per-innings run totals remain directly comparable across seasons. Second, pitch resurfacings completed prior to the 2025 domestic calendar slightly lifted first-innings carry in Hyderabad and New Delhi; researchers running year-over-year regressions should segment pre-2025 and post-2025 cohorts accordingly.

Third, pace-share percentages reflect deliveries bowled by seamers during overs one through six regardless of arm angle, meaning left-arm swing bowlers and hit-the-deck right-arm quick bowlers are pooled inside the venue pace column. Future revisions of this repository plan to split swing versus hit-the-deck trajectories and append evening temperature readings recorded thirty minutes before the toss.

All CSV and JSON artifacts stored under the data directory are released under an open attribution license for academic coursework, visualization experiments, and sports-analytics benchmarking. Independent contributors verifying stadium dimensions or historical scorecard tallies are encouraged to validate row totals against official match sheets before citing aggregate venue medians in published statistical work.
