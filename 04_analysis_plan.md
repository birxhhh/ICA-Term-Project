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

## Key Code: Urban vs. Rural Comparison & Charts

```python
u_mean = urban_df[overlap_items].mean()
r_mean = rural_df[overlap_items].mean()
u_med = urban_df[overlap_items].median()
r_med = rural_df[overlap_items].median()
u_std = urban_df[overlap_items].std()
r_std = rural_df[overlap_items].std()

mean_gap_pct = ((u_mean - r_mean) / r_mean) * 100
med_gap_pct = ((u_med - r_med) / r_med) * 100

urban_rural_comparison = pd.DataFrame({
    'Urban_Mean': u_mean.round(2),
    'Rural_Mean': r_mean.round(2),
    'Mean_Diff': (u_mean - r_mean).round(2),
    'Mean_Gap_%': mean_gap_pct.round(2),
    'Urban_Median': u_med.round(2),
    'Rural_Median': r_med.round(2),
    'Median_Gap_%': med_gap_pct.round(2),
    'Urban_Std': u_std.round(2),
    'Rural_Std': r_std.round(2)
})

urban_rural_comparison.to_csv('urban_rural_comparison.csv')

u_mean = df[df['Area Type'] == 'Urban'][overlap_items].mean()
r_mean = df[df['Area Type'] == 'Rural'][overlap_items].mean()
gap_pct = (((u_mean - r_mean) / r_mean) * 100).sort_values()

plt.figure(figsize=(10, 6))
plt.barh(gap_pct.index, gap_pct.values)
plt.xlabel('Urban vs. Rural Mean Price Gap (%)')
plt.ylabel('Construction Input')
plt.title('Urban vs. Rural Mean Price Gap (%) Across Overlapping Items')
plt.xticks(rotation=0)
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('urban_rural_gap_bar.png', dpi=300, bbox_inches='tight')
plt.show()

key_items = [
    'Bajri (rata) (per truck) (100 CFT)',
    'Sand (Black Pit) (per truck) (100 CFT)',
    'Mason (raj) (per day)',
    'Labour (unskilled) (per day)'
]

fig, axes = plt.subplots(2, 2, figsize=(11, 8))
axes_flat = axes.flatten()
for idx, col in enumerate(key_items):
    sns.boxplot(data=df, x='Area Type', y=col, ax=axes_flat[idx])
    axes_flat[idx].set_title(col)
    axes_flat[idx].set_xlabel('Area Type')
    axes_flat[idx].set_ylabel('Price / Wage (PKR)')
plt.tight_layout()
plt.savefig('urban_rural_boxplots.png', dpi=300, bbox_inches='tight')
plt.show()

monthly_ar = df.groupby(['Month_dt', 'Area Type'])[
    ['Bajri (rata) (per truck) (100 CFT)', 'Cement (local) (50kg bag)', 'Mason (raj) (per day)', 'High Speed Diesel (per ltr)']
].mean().reset_index()

fig, axes = plt.subplots(2, 2, figsize=(12, 8))
axes_flat = axes.flatten()
trend_cols = [
    'Bajri (rata) (per truck) (100 CFT)',
    'Cement (local) (50kg bag)',
    'Mason (raj) (per day)',
    'High Speed Diesel (per ltr)'
]
for idx, col in enumerate(trend_cols):
    sns.lineplot(data=monthly_ar, x='Month_dt', y=col, hue='Area Type', marker='o', ax=axes_flat[idx])
    axes_flat[idx].set_title(col)
    axes_flat[idx].set_xlabel('Month')
    axes_flat[idx].set_ylabel('Price / Wage (PKR)')
    axes_flat[idx].tick_params(axis='x', rotation=45)
plt.tight_layout()
plt.savefig('monthly_trends_urban_rural.png', dpi=300, bbox_inches='tight')
plt.show()
