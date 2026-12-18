# Netflix Movies & TV Shows Analysis (Tableau)

An interactive Tableau dashboard analyzing the Netflix catalog (`netflix_titles.csv`, ~8,807 records) to explore content distribution by country, release year trends, longest durations, and the Movie vs. TV Show split.

**GitHub Repository:** [Netflix-movies-TV-shows-Dashboard](https://github.com/shilpadhiman25/Netflix-movies-TV-shows-Dashboard)

## Dashboard Preview

![Netflix Movies & TV Shows Dashboard](./Netflix%20movies%20%26%20TV%20shows%20pic.png)

## Repository Contents

| File Name | Description |
| :--- | :--- |
| `Netflix movies and TV shows analysis.twbx` | Packaged Tableau workbook containing all sheets, calculated fields, and the final dashboard. |
| `netflix_titles.csv` | Raw Netflix catalog dataset (~8,807 titles). |
| `Netflix movies & TV shows pic.png` | Exported preview image of the final dashboard. |
| `README.md` | Project documentation and insights summary. |

## Sheets & Key Visuals

- **Content by Country:** Vertical bar chart of the Top 10 countries by title count (`Primary_country`), led by United States (3,211), India (1,008), and United Kingdom (628).
- **Top 10 Release Years:** Descending column chart highlighting peak catalog years, led by 2018 (1,147), 2017 (1,032), and 2019 (1,030).
- **Duration:** Horizontal bar chart ranking titles by numeric duration (`Duration_value`), led by *Black Mirror: Bandersnatch* (312), *22-Jul* (288), and *Headspace: Unwind Your Mind* (273).
- **Movies vs TV Shows:** Pie chart breaking down the catalog mix into Movies (69.62%) and TV Shows (30.38%).

## Calculated Fields & Metrics

- `Primary_country`: Extracts the primary country from comma-separated values using `TRIM(SPLIT([Country], ",", 1))`.
- `Duration_value`: Extracts numeric duration values using `INT(SPLIT([Duration], " ", 1))`.
- `Total_Titles`: Distinct title count (`COUNTD([Show Id])`), alongside supporting measures (`Total_Movies`, `Total_TVshows`).

## How to Open & Explore

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/shilpadhiman25/Netflix-movies-TV-shows-Dashboard.git](https://github.com/shilpadhiman25/Netflix-movies-TV-shows-Dashboard.git)