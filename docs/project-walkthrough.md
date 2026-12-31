# Project Walkthrough — Interview Explanation

## 1. What was the project about?

I worked on a Netflix content catalog analysis project in Power BI. The business scenario was that the Content Analytics team had received a raw catalog of 8,807 movies and TV shows. Before using it for reporting, the data needed quality checks, cleaning, transformation, and a suitable model.

## 2. What did I do?

### Step 1 — Loaded and profiled the dataset

I started by loading the CSV into Power BI and using Power Query's data profiling features. I checked column quality, distribution, and profile to identify blanks, unusual values, and data-type issues across the full dataset.

### Step 2 — Treated missing director values

The director column had 2,634 missing entries. The assignment asked for a clear placeholder such as `Director Missing`. This keeps the title records available for analysis while making the missing information visible.

### Step 3 — Reviewed missing country values

There were 831 missing country entries. I reviewed the country distribution and selected a documented missing-value treatment. In an interview, explain the exact option visible in your Power Query steps; do not claim a country is known when it was not supplied in the source.

### Step 4 — Converted the date field

I converted `date_added` to a proper Date type and checked for conversion errors. This makes the field usable for time-based analysis.

### Step 5 — Extracted movie duration

The duration field mixed movie runtimes (minutes) and TV-show season counts. I created a numeric movie-duration field for movie records and kept TV-show records out of this calculation. This made it possible to calculate average runtime and group movies into duration ranges.

### Step 6 — Created a category mapping table

A title could have more than one category in `listed_in`. I created a separate query, kept the title key and category field, split category text into separate rows, trimmed the values, and renamed the field to `category`. This avoids keeping several categories packed into one cell.

### Step 7 — Extracted the first category

I also created a first-category field from the original `listed_in` text. This provides a simple single-category grouping when that is useful for a visual.

### Step 8 — Built DAX summary measures

The assignment requested measures for total titles, total movies, total TV shows, and average duration. The submitted report's first page shows KPI cards for these measures.

## 3. What does the report show?

The submitted PBIX contains three pages:

1. **DAX Queries** — KPI cards summarizing titles, movies, TV shows, and average content duration.
2. **Most Preferred Duration** — a movie runtime distribution by duration brackets. The report's written note states a mean of 99 minutes, median of 98 minutes, and a preferred catalog range of 90–110 minutes.
3. **Most Watched category** — a horizontal bar chart ranking categories by number of catalog records, with a written takeaway.

## 4. What did the analysis indicate?

From the raw data, there are 6,131 movies and 2,676 TV shows. The movie-duration average is about 99.6 minutes and the median is 98 minutes. There are 2,495 movies in the 90–110 minute range.

The most frequently listed categories in the source catalog are International Movies, Dramas, and Comedies.

## 5. What did I learn?

I learned that a dashboard is only as reliable as the data behind it. In this project, I practiced identifying data-quality problems, applying transparent cleaning decisions, converting mixed-format columns, creating a normalized category mapping table, and using DAX to summarize the model.

## 6. Important business limitation

The dataset does not contain views, watch time, completion rate, or customer behavior. So the category visual shows which categories are most represented in Netflix's catalog, not which categories customers actually watch the most. In a real business project, I would request streaming activity data to answer true audience-popularity questions.

## 7. Short interview answer

"I analyzed a Netflix catalog dataset containing 8,807 movies and TV shows using Power BI. I first profiled the data in Power Query and identified missing values and inconsistent formats. I then worked on missing director and country values, converted the date field, extracted numeric movie runtimes, and created a separate category mapping table because each title can belong to multiple categories. Finally, I created DAX measures for total titles, movies, TV shows, and average runtime, and used them to build report pages for KPIs, movie-duration ranges, and category distribution. The main lesson was that proper data cleaning and modeling are essential before creating reliable dashboards."
