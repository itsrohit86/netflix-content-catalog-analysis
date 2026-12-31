# Raw Data Quality Profile

This profile was calculated directly from the uploaded CSV before transformations.

## Dataset overview

| Check | Result |
|---|---:|
| Rows | 8,807 |
| Columns | 12 |
| Movies | 6,131 |
| TV Shows | 2,676 |
| Unique title IDs | 8,807 |

## Missing values

| Column | Missing rows | Share of all rows |
|---|---:|---:|
| director | 2,634 | 29.9% |
| cast | 825 | 9.4% |
| country | 831 | 9.4% |
| date_added | 10 | 0.1% |
| rating | 4 | 0.05% |
| duration | 3 | 0.03% |

All other source columns have no null values in the uploaded file.

## Observations

1. The director field has the largest gap: almost three in every ten records have no director value.
2. Country and cast each have missing information in about 9% of records.
3. The date and rating fields have very few blanks, but type conversion and validation are still important.
4. The duration column requires special treatment because it combines movie minutes and TV-show seasons.

## Country distribution

The most common country value in the raw data is **United States** (2,818 records), followed by India (972) and United Kingdom (419).

The assignment suggests replacing missing country values based on observation (for example, using the mode). Be aware that filling every unknown country with the most common country can bias country-level reporting. A clearly labelled value such as `Country Unknown` is often more transparent. Document the option actually used in the Power Query steps.

## Duration check

For the 6,128 movies with a parseable numeric runtime:

- Mean runtime: **99.6 minutes**
- Median runtime: **98 minutes**
- Movies in the 90–110 minute band: **2,495 (40.7%)**

These statistics are computed from the raw CSV after extracting the numeric portion of movie durations; they are not streaming watch-time statistics.
