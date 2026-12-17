# Homes built before 1980 by U.S. state, 2025

Housing units by year built for the 50 states and DC from the Census Bureau's 2025 American Community Survey 1-year estimates (tables B25034 and B25035), with shares built before 1980, before 1950 and since 2000 calculated by Pane Facts.

- **Rows:** 51.
- **Columns:** State, Housing units, 2025, Housing units, margin of error (90%), Median year built, Units built before 1980 (sum of five Census decades), Units built before 1980, approximate margin of error (our calculation), Share built before 1980 (%, our calculation), Units built 1970 to 1979, Units built before 1950, Share built before 1950 (%, our calculation), Share built 1939 or earlier (%, our calculation), Share built 2000 or later (%, our calculation).
- `data.csv`: one row per table row. Each column that has a source is followed by a `<column> source` column with the page it was read on.
- `data.json`: the same rows with the column list, source pages, license and notes.

Notes:
- Counts: U.S. Census Bureau, 2025 American Community Survey 1-year estimates, table B25034 (Year Structure Built), table-based summary file https://www2.census.gov/programs-surveys/acs/summary_file/2025/table-based-SF/data/1YRData/acsdt1y2025-b25034.dat, read 2026-12-15. Median year: table B25035, https://www2.census.gov/programs-surveys/acs/summary_file/2025/table-based-SF/data/1YRData/acsdt1y2025-b25035.dat.
- Built before 1980 = Built 1970 to 1979 + 1960 to 1969 + 1950 to 1959 + 1940 to 1949 + 1939 or earlier. Built before 1950 = 1940 to 1949 + 1939 or earlier. Built 2000 or later = 2000 to 2009 + 2010 to 2019 + 2020 or later.
- Shares = count / total housing units x 100, rounded to one decimal (our calculation).
- Margin of error for built_before_1980 is our approximation: the square root of the sum of the five decades' squared margins, the Census Bureau's approximation for sums, which ignores correlation between the estimates. Census margins are at the 90 percent confidence level.
- Year structure built is when the building was first constructed, not remodeled; it is reported by survey respondents and covers occupied and vacant units, including apartments and mobile homes (for which the model year is used).
- Census bins end at 1979/1980, so the table cannot isolate homes built before 1978, the cut-off of EPA's lead rules.
- U.S. total (not a row): 148,228,967 housing units; 70,250,888 built before 1980 (47.4%); 15.4% before 1950; 28.5% in 2000 or later; median year built 1982.
- Puerto Rico is in the Census file but left out of this table. County and city figures are not here: 1-year estimates cover areas of 65,000 people or more; 5-year estimates cover all areas.

Source and latest version: https://panefacts.com/windows/homes-built-before-1980-by-state/

As of 2026-12-15. License: CC BY 4.0. Credit Pane Facts and link to the page.

Cite as: Pane Facts. Homes built before 1980 by U.S. state, 2025. https://panefacts.com/windows/homes-built-before-1980-by-state/. Retrieved 2026-12-17.

Embed the live table:

```html
<iframe src="https://panefacts.com/windows/homes-built-before-1980-by-state/embed/" width="100%" height="640" loading="lazy" title="Homes built before 1980 by U.S. state, 2025, Pane Facts"></iframe>
```
