# Data Dictionary

The source file, `netflix_titles.csv`, contains 8,807 title records and 12 fields.

| Column | Meaning | Typical use |
|---|---|---|
| `show_id` | Unique catalog identifier for a title | Primary key / relationship key |
| `type` | Content format: Movie or TV Show | Content split and KPI filters |
| `title` | Title name | Label and record identification |
| `director` | Director or directors | Contributor analysis |
| `cast` | Cast members | Contributor information |
| `country` | Country or countries associated with the title | Geographic analysis |
| `date_added` | Date the title was added to Netflix | Catalog addition trends |
| `release_year` | Original release year | Release-year trends |
| `rating` | Content maturity / audience rating | Rating distribution |
| `duration` | Movie runtime in minutes or TV-show seasons | Duration analysis |
| `listed_in` | One or more catalog categories | Category analysis |
| `description` | Short title synopsis | Text/context field |

## Important data-model notes

- `duration` mixes units: movie runtimes use minutes, while TV shows use seasons. Do not average the raw text values.
- `listed_in` can contain multiple comma-separated categories. A separate mapping query should create one row per title-category pair.
- `country`, `director`, `cast`, `date_added`, `rating`, and `duration` contain missing values in the raw source.
- `date_added` is the date a title was added to the platform, not its original release date.
