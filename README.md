# ICA-Term-Project
ICA Term Project.

## Data cleaning & descriptive analysis (Data Lead)

| File | What it is |
|---|---|
| `construction_prices_urban_rural_sep2025_sep2026.csv` | Raw PBS data (unchanged) |
| `01_data_cleaning_and_descriptive.ipynb` | Cleaning steps, missing-value checks, descriptive analysis, key findings |
| `construction_prices_clean.csv` | **Use this for analysis**: `-` turned into blanks, numeric prices, real dates, short column names, `province` added |
| `figures/` | Charts saved from the notebook (for the poster) |

**Key findings** are in section 4 of the notebook, and **data notes and limits** are in section 5.

### Columns in `construction_prices_clean.csv`
One row = one centre in one month. All prices are in PKR.

| Column | Original PBS column (unit) |
|---|---|
| `month` | Month (first day of the month, `YYYY-MM-DD`) |
| `area_type` | Area Type (`Urban` / `Rural`) |
| `center` | Center |
| `province` | *Added by us* from each centre's location (not in the PBS file) |
| `bricks_per_1000` | Bricks (New first class) (1000) |
| `cement_blocks_per_100` | Cement Blocks (6"x8"x12") (100) |
| `bajri_per_truck` | Bajri (rata) (per truck) (100 CFT) |
| `sand_per_truck` | Sand (Black Pit) (per truck) (100 CFT) |
| `cement_per_bag` | Cement (local) (50kg bag) |
| `iron_bars_per_tonne` | Iron bars (1/2" 40 grade) (M.S. bars) (per tonne) |
| `enamel_paint_per_tin` | Synthetic Enamel (ICI Balti) (3.64 ltr) |
| `painter_per_day` | Painter (per day) |
| `mason_per_day` | Mason (raj) (per day) |
| `labour_per_day` | Labour (unskilled) (per day) |
| `plumber_per_day` | Plumber (per day) |
| `electrician_per_point` | Electrician (per point) |
| `carpenter_per_day` | Carpenter (per day) |
| `petrol_per_litre` | Petrol Super (per ltr) |
| `diesel_per_litre` | High Speed Diesel (per ltr) |

### Run it
```bash
uv sync                                   # install pandas, matplotlib, jupyter
uv run jupyter lab                        # open the notebook
```
