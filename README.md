# Netflix Content Catalog Analysis — Power BI

A Power BI portfolio project focused on preparing, modeling, and exploring Netflix's movie and TV-show catalog. The project follows the **Data Analytics with GenAI — Power BI, Week 7** assignment.

![Project banner](assets/project-banner.svg)

## Project at a glance

| Item | Details |
|---|---|
| Business area | Content analytics |
| Tool | Microsoft Power BI |
| Data preparation | Power Query |
| Data modeling | Fact-style title table and category mapping table |
| Calculations | DAX measures |
| Dataset | Netflix titles catalog |
| Source records | 8,807 titles |
| Source fields | 12 |

## Business objective

Prepare a raw catalog dataset for reliable analysis. The assignment focuses on profiling data quality, treating missing values, converting dates and durations, creating a title-to-category mapping table, and defining summary measures that can support executive reporting.

## Repository structure

```text
netflix-content-catalog-analysis/
├── assets/
│   └── project-banner.svg
├── data/
│   └── netflix_titles.csv
├── report/
│   └── Netflix_Content_Catalog_Analysis.pbix
├── docs/
│   ├── Week_7_Assignment_Brief.pdf
│   ├── data-dictionary.md
│   ├── data-quality-profile.md
│   ├── methodology.md
│   └── project-walkthrough.md
├── dax/
│   └── measures.dax
└── README.md
```

## Questions explored

1. What is the typical movie duration in the catalog?
2. Which categories appear most frequently in the catalog?
3. How many titles are movies versus TV shows?
4. What is the average movie duration?

> **Important interpretation note:** The source dataset describes catalog titles, not streaming activity. Category counts therefore indicate how frequently a category is listed in the catalog; they do not measure actual audience views or watch time.

## Report pages

The submitted Power BI file contains three pages:

- **DAX Queries** — four KPI cards for total titles, movies, TV shows, and average content duration.
- **Most Preferred Duration** — a movie-duration range analysis and written interpretation.
- **Most Watched category** — a category frequency chart and written interpretation. For accuracy, read this as *most represented catalog categories*, not actual viewing popularity.

## Verified source-data profile

The original CSV has 8,807 rows and 12 columns. The initial null counts include:

| Field | Missing values |
|---|---:|
| director | 2,634 |
| cast | 825 |
| country | 831 |
| date_added | 10 |
| rating | 4 |
| duration | 3 |

The data-quality figures describe the **raw source file before cleaning**. See [the data quality profile](docs/data-quality-profile.md).

## Key findings from the raw catalog

- The dataset contains **6,131 movies** and **2,676 TV shows**.
- For the 6,128 movies with a numeric duration, the mean is approximately **99.6 minutes** and the median is **98 minutes**.
- **2,495 movies (about 40.7%)** fall in the 90–110 minute range.
- The most frequent listed categories are **International Movies**, **Dramas**, and **Comedies**.

These are calculated from the uploaded raw CSV for documentation and should be distinguished from audience-viewing metrics.

## How to open the project

1. Download or clone this repository.
2. Open `report/Netflix_Content_Catalog_Analysis.pbix` with Power BI Desktop.
3. If Power BI asks for the source location, point the query to `data/netflix_titles.csv`.
4. Select **Refresh** to reload the dataset.
5. Review the report pages and the methodology notes in `docs/`.

## Skills demonstrated

Power Query data profiling, null-value handling, date and numeric conversion, text splitting, category normalization, relational data modeling, DAX aggregation, KPI design, and business interpretation.

## Source and attribution

The assignment brief is included in `docs/`. The raw dataset is supplied as `data/netflix_titles.csv`. The PBIX report is supplied in `report/`.

---
**Portfolio project:** Netflix Content Catalog Analysis  
**Author:** Rohit Jaiswal
