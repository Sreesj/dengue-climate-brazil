# Dengue and climate in Brazil

Forecasting monthly dengue incidence in Brazil's five regions and comparing six model types (eleven versions) on the same task: simple rules, SARIMA/SARIMAX, linear regression (per region and pooled), lasso and random forest, with and without lagged climate. Course project for 38-615.

- `dengue_sarimax_regional.ipynb`: the full analysis, step by step.
- `data/regional_monthly.csv`: the regional monthly series the models use (built by the notebook).
- `figures/`: every figure in the notebook.
- `results/model_comparison.csv`: validation and test scores for every model family; `results/test_scores.csv`: SARIMA test scores by region and horizon; `results/forecast_2025_q1.csv`: the January to March 2025 forecast.

## Results

One-month-ahead forecasts, RMSE of log incidence averaged over the five regions (lower is better):

| Version | Type | Validation 2020-2022 | Test 2023-2024 |
| --- | --- | --- | --- |
| Linear regression, per region | Linear | 0.441 | 0.392 |
| Lasso, per region | Regularised linear | 0.435 | 0.398 |
| SARIMA | Time series | 0.457 | 0.419 |
| Linear regression, pooled, with climate | Linear | 0.477 | 0.420 |
| Linear regression, pooled | Linear | 0.485 | 0.434 |
| SARIMAX (with climate) | Time series | 0.442 | 0.435 |
| Linear regression, per region, with climate | Linear | 0.465 | 0.443 |
| Random forest, pooled | Tree ensemble | 0.502 | 0.559 |
| Random forest, pooled, with climate | Tree ensemble | 0.461 | 0.603 |
| Persistence | Simple rule | 0.650 | 0.707 |
| Seasonal naive | Simple rule | 0.928 | 0.945 |

Why per-region linear regression works best:

- **It combines momentum and season.** Persistence (momentum only) and seasonal naive (season only) both fall far behind.
- **It can extrapolate.** The random forest can never forecast above the highest value it has seen so far in any region, and averaging keeps it well below that, so it missed the record 2024 epidemic.
- **Each region gets its own season.** The pooled model shares one seasonal pattern; the North peaks in January, the others in April or May.
- **It is already the right size.** Lasso barely changes it, so it is not overfitting.
- **Climate adds little.** It helps only pooled linear regression, and only slightly (0.434 to 0.420). Added to the per-region model it makes it worse (0.392 to 0.443), because nine extra coefficients are too many for 96 months. SARIMAX and the forest looked better with climate on validation, then worse on the test years.

The margins over lasso, SARIMA and pooled linear regression with climate are small (close to a tie); the clear gaps are against the forest and the simple rules.

## Data

The large input files are not in this repository. Download them into `data/` (or `sources/` for the OpenDengue zip):

| File | Where to get it |
| --- | --- |
| `Temporal_extract_V1_3_1.zip` | [OpenDengue V1.3.1 releases](https://github.com/OpenDengue/master-repo/tree/main/data/releases/V1.3.1), saved in `sources/opendengue/` |
| `era5land_monthly_brazil_2014-2024.nc` | [ERA5-Land monthly means](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land-monthly-means): monthly averaged reanalysis; 2m temperature, 2m dewpoint temperature, total precipitation; 2014 to 2024, all months, 00:00; area N 6, W -74.5, S -34, E -34; NetCDF4 |
| `populacao_municipios_2014_2024.csv` | IBGE SIDRA: yearly municipal population estimates (table 6579) and the 2022 Census (table 4714) |
| `geojs-100-mun.json` | [geodata-br](https://github.com/tbrugz/geodata-br/blob/master/geojson/geojs-100-mun.json) |

## Running it

```
pip install -r requirements.txt
jupyter notebook dengue_sarimax_regional.ipynb
```

Run all cells from the top. A full run takes about 10 minutes. The notebook writes the merged municipal table and the regional table to `data/`, figures to `figures/` and result tables to `results/`.
