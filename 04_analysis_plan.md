# Analysis Plan

## Questions

- What do the overall numbers look like in `construction_prices_urban_rural_sep2025_sep2026.csv` (`806` rows over `13` months from Sep 2025 to Sep 2026, with `35` urban centers, `27` rural centers, and `13` centers in both), and where are the blanks/missing stuff?
- How do urban and rural prices and daily wages compare on the `9` shared items (like `Bajri` at `+18.86%` mean gap vs. `Cement` at `+0.13%`), and do those patterns hold up across the `13` overlapping centers and month-to-month trends?
- How do material prices and daily wages move alongside fuel prices (`High Speed Diesel` and `Petrol Super`)?
- How well does a time-aware Ridge model ($\lambda = 10$) estimate local cement prices (`Cement (local) (50kg bag)`) when trained on Sep 2025–Jun 2026 and tested on Jul–Sep 2026 versus just carrying forward last month's price, and where does it fall short?
- What practical ideas make sense from what we found, and how do we keep everything tidy in one notebook (`data_analysis.ipynb`) for the poster and talk?

## Planned steps

- Load `construction_prices_urban_rural_sep2025_sep2026.csv` in pandas, check rows/columns, column names, and data types, parse `Month` into a date (`Month_dt`) and number (`Month_num` from `1` to `13`), and use `pd.to_numeric(..., errors='coerce')` so `'-'` turns into missing numbers instead of text or zeros.
- Check missing values by column and by `Area Type`, check for duplicates or weird values, and note which items only appear in one area (`Carpenter` only in Rural; `Cement Blocks`, `Iron bars`, and `Synthetic Enamel` only in Urban) vs. the `9` items in both.
- Compare Urban and Rural on the `9` shared items (mean, median, std dev, difference, and `%` gap via `((Urban - Rural) / Rural) * 100`) plus a check on the `13` overlapping centers, export `urban_rural_comparison.csv`, get monthly averages from Sep 2025 to Sep 2026, and check correlations with `High Speed Diesel` and `Petrol Super`.
- Make the charts with proper titles, units, and labels: horizontal bar chart (`urban_rural_gap_bar.png`) of Urban vs. Rural mean `%` gaps, boxplots (`urban_rural_boxplots.png`) for `Bajri`, `Sand`, `Mason`, and `Labour`, monthly trend lines (`monthly_trends_urban_rural.png`) for `Bajri`, `Cement`, `Mason`, and `High Speed Diesel`, and a correlation heatmap (`input_fuel_correlation_heatmap.png`).
- Build a time-aware Ridge model ($\lambda = 10$) for `Cement (local) (50kg bag)` using last month's cement price for that center and area (`Cement_lag1`), `High Speed Diesel`, `Petrol Super`, `Month_num`, key inputs/wages, and an urban flag (`Is_Urban`), train on Sep 2025–Jun 2026 (`423` complete rows) and test on Jul–Sep 2026 (`141` complete rows), compare `MAE`, `RMSE`, and $R^2$ against the naive lag-1 baseline (`RMSE = 38.20`, $R^2 = 0.5011$ vs. `RMSE = 50.18`, $R^2 = 0.1391`), and save `cement_predictive_forecast.png`.
- Be upfront about what the data and model can't show (only 13 months, missing values, uneven center overlap, and outside stuff not in the file like supply shocks or policy changes), and share practical ideas from our results—what to do, who acts, where to focus, and how to track progress—calling any future goal an achievable target.
- Keep the plan, code, tables, model checks, limits, and a short note on GenAI use all inside one single notebook (`data_analysis.ipynb`) with no extra `.ipynb` files cluttering things up, and hand off the charts, CSV summary, and takeaways to the team for the poster and talk.

## Interpretation rules

- Don't say area type, fuel, or anything else caused higher prices or wages—stick to phrases like "higher in" or "linked to."
- Don't alter raw numbers or hide missing values and `'-'` entries.
- Treat the cement model as a rough estimate from past data, not a guaranteed forecast.
- Always mention the 13-month window, missing values, uneven center overlap, and unmodeled factors (like supply shocks, transport delays, or policy shifts) when sharing model results.
- Call any future goal an achievable target rather than a forecast, and check the actual rows if a number looks off.
- Include a brief, honest note on how GenAI helped with wording, formatting, or code while we checked the outputs ourselves.
