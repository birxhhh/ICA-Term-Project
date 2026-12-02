# ICA-Term-Project
ICA Term Project.

## Data cleaning & descriptive analysis (Data Lead)

| File | What it is |
|---|---|
| `construction_prices_urban_rural_sep2025_sep2026.csv` | Raw PBS data (unchanged) |
| `01_data_cleaning_and_descriptive.ipynb` | Cleaning steps, missing-value checks, descriptive analysis, key findings |
| `construction_prices_clean.csv` | **Use this for analysis**: `-` turned into blanks, numeric prices, real dates, short column names, `province` added |
| `figures/` | Charts saved from the notebook (for the poster) |

### Run it
```bash
uv sync                                   # install pandas, matplotlib, jupyter
uv run jupyter lab                        # open the notebook
```
