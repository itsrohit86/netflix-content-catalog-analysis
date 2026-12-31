# Methodology

This project follows the Week 7 assignment: **Netflix Content Data Preparation — Power Query & Data Modeling**.

## 1. Load and profile

Load `netflix_titles.csv` into Power BI. In Power Query, check column names, data types, column quality, column distribution, and column profile. Set profiling to the entire dataset rather than the top 1,000 rows.

## 2. Handle missing director values

Trim text and treat empty strings as nulls. Replace missing director entries with a transparent placeholder such as `Director Missing`. This preserves the row without pretending to know the director.

## 3. Handle missing country values

Inspect the country frequency distribution before choosing a treatment. The assignment allows a value based on observation, such as the most frequent country. For analytical integrity, an explicit `Country Unknown` category avoids assigning an unsupported country to a title. State clearly which approach was applied in the final PBIX.

## 4. Convert the date field

Convert `date_added` to the Date data type using the appropriate locale for values such as `September 25, 2021`. Validate conversion errors and keep truly missing dates distinct from valid dates.

## 5. Extract movie runtime

Create a numeric movie-duration column from `duration` only where `type = "Movie"`. Extract the digits before the `min` suffix and convert them to a whole number. TV-show season values should remain blank in this movie-runtime column.

## 6. Create a category mapping query

Reference the cleaned title query and keep the title key plus category field. Split `listed_in` by comma **into rows**, trim whitespace, and rename the field to `category`. This creates one row for each title-category pair.

A one-to-many relationship can then connect the title table's `show_id` to the category mapping table's `show_id`.

## 7. Extract the first category

In the main title query, extract the text before the first comma in `listed_in`. Trim the result and rename the new field to `First Category`.

## 8. Create basic DAX measures

Create measures for total titles, total movies, total TV shows, and average movie runtime. Example expressions are provided in [measures.dax](../dax/measures.dax).

## Validation

After transformations, review:

- whether director and country have the selected missing-value treatment;
- whether `date_added` is a Date field without conversion errors;
- whether movie runtime is numeric and TV-show rows are blank in that field;
- whether each category mapping row represents one title-category pair;
- whether the title-to-category relationship is active and uses `show_id`;
- whether KPI totals reconcile to the 8,807 source rows.

The steps above describe the assignment workflow. Refer to the submitted PBIX to inspect the exact applied transformations and model configuration.
