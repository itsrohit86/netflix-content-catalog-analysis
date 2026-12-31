# Netflix Content Catalog Analysis — Power BI

A Power BI portfolio project focused on preparing, modeling, and exploring Netflix's movie and TV-show catalog. It follows the **Data Analytics with GenAI — Power BI, Week 7** assignment.

![Project banner](assets/project-banner.svg)

## Project overview

| Item | Details |
|---|---|
| Business area | Content analytics |
| Tools | Power BI, Power Query, DAX |
| Dataset | Netflix titles catalog |
| Source records | 8,807 |
| Source fields | 12 |

The goal is to profile the raw catalog, handle missing and inconsistent values, prepare movie runtime for numeric analysis, normalize multiple categories into a mapping table, and create summary measures.

## Project questions

1. What is the typical movie runtime in the catalog?
2. Which categories are most frequently represented in the catalog?
3. How many titles are movies versus TV shows?
4. What is the average movie runtime?

> **Interpretation note:** This dataset contains catalog metadata, not streaming activity. Category counts show how many catalog records carry a category; they do not measure actual audience views or watch time.

## Submitted Power BI report

The uploaded PBIX has three report pages:

- **DAX Queries** — KPI cards for total titles, total movies, total TV shows, and average content duration.
- **Most Preferred Duration** — a movie-runtime range analysis. The page's note reports a mean of 99 minutes, a median of 98 minutes, and a concentration in the 90–110 minute range.
- **Most Watched category** — a category-frequency bar chart and a written summary. This should be interpreted as catalog representation, not actual viewing popularity.

## Verified raw-data profile

The original CSV has 8,807 records and 12 columns.

| Field | Missing rows |
|---|---:|
| director | 2,634 |
| cast | 825 |
| country | 831 |
| date_added | 10 |
| rating | 4 |
| duration | 3 |

From the raw CSV, there are 6,131 movies and 2,676 TV shows. Among the 6,128 movies with a numeric runtime, the mean is approximately 99.6 minutes, the median is 98 minutes, and 2,495 (about 40.7%) are between 90 and 110 minutes.

See [the detailed data-quality profile](docs/data-quality-profile.md).

## Repository documentation

- [Data dictionary](docs/data-dictionary.md)
- [Data-quality profile](docs/data-quality-profile.md)
- [Methodology](docs/methodology.md)
- [Interview project walkthrough](docs/project-walkthrough.md)
- [Example DAX measures](dax/measures.dax)

## Project files

The repository's supporting documentation and visual assets are committed. The original binary project files (the `.pbix` report, source `.csv`, and assignment `.pdf`) are included in the accompanying project ZIP package. Add these three files to the `report/`, `data/`, and `docs/` folders respectively to make the GitHub repository self-contained. See [the upload instructions](docs/upload-assets.md).

## Skills demonstrated

Power Query profiling and transformation, missing-value treatment, date and numeric conversion, category normalization, data modeling, DAX aggregation, KPI design, and business interpretation.

---
**Portfolio project:** Netflix Content Catalog Analysis  
**Author:** Rohit Jaiswal
