# Analysis Plan: Urban vs. Rural Construction Prices

## Step 1: Data Inspection & Cleaning (Descriptive Foundation)

- Load construction_prices_urban_rural_sep2025_sep2026.csv and verify row/column counts, column names, data types, and summary statistics.
- Parse Month into a chronological datetime field (Month_dt) and numeric sequence (Month_num, 1 to 13).
- Convert price and wage columns using pd.to_numeric(..., errors='coerce') so '-' placeholders become missing numeric values rather than text or silent zeros.
- Audit missingness by column and by Area Type, identifying items exclusive to a single area type (Carpenter in Rural; Cement Blocks, Iron bars, and Synthetic Enamel in Urban) and the 9 shared items across Urban and Rural.

## Step 2: Group Comparisons & Link Analysis (Diagnostic Analytics)

- Compare Urban vs. Rural levels and spreads across the 9 overlapping items using mean, median, standard deviation, absolute difference, and percentage gaps ((Urban - Rural) / Rural) * 100), exporting the summary table to urban_rural_comparison.csv.
- Run a paired-center check (13 centers present in both Urban and Rural) alongside the full-sample comparison to verify whether gaps hold across matched locations.
- Compute monthly averages from September, 2025 to September, 2026 and check correlations among materials, daily wages, and fuel (High Speed Diesel and Petrol Super).

## Step 3: Visualizations (Communicating Gaps, Spread & Trends)

- Generate a horizontal bar chart (urban_rural_gap_bar.png) ranking Urban vs. Rural mean percentage gaps across shared items (highlighting Bajri at +18.86% vs. Cement at +0.13%).
- Generate multi-panel boxplots (urban_rural_boxplots.png) for high-gap and skewed items (Bajri, Sand, Mason, Labour) to show median shifts, spread, and outliers.
- Generate monthly trend line charts (monthly_trends_urban_rural.png) across September, 2025 to September, 2026 for Bajri, Cement, Mason, and High Speed Diesel by Area Type.
- Generate a correlation heatmap (input_fuel_correlation_heatmap.png) across key construction inputs, wages, and fuel prices, ensuring every chart includes clear titles, units, labels, and concise takeaways.

## Step 4: Predictive Modeling & Limitations

- Build a time-aware model to estimate local cement prices (Cement (local) (50kg bag)) using last month's cement price for that same center and area (Cement_lag1), fuel prices (High Speed Diesel and Petrol Super), a month counter (Month_num), key material and wage inputs, and an urban/rural flag (Is_Urban).
- Split the data strictly in time—training on September, 2025 through June, 2026 (423 complete rows) and testing on July through September, 2026 (141 complete rows) so the model is never peeking at future months.
- The model only gives a rough estimate from a 13-month window with missing values and uneven center coverage, so it cannot predict future surprises like supply shocks, transport delays, or policy shifts. Because a link in past data does not prove cause and effect, its numbers should guide discussion rather than be treated as a sure forecast.

## Step 5: Actionable Takeaways & Final Poster Handoff

- Put all of the plan, code, tables, model checks, limitations, and a short note on how GenAI was used inside one single notebook (data_analysis.ipynb) so there are no extra .ipynb files causing clutter.
- Share practical ideas backed by our results—covering what to do, who acts, where to focus, and how to track progress and call any future goal an achievable target.
