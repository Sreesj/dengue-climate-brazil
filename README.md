# Dengue and climate in Brazil

Forecasting monthly dengue incidence in Brazil's five regions with SARIMA, and testing whether climate lagged by 1 to 4 months improves the forecast (SARIMAX). Course project for 38-615.

- `dengue_sarimax_regional.ipynb`: the full analysis, step by step, with the reason for each decision.
- `data/regional_monthly.csv`: the regional monthly series the models use (built by the notebook).
- `figures/`: every figure in the notebook.
- `results/test_scores.csv`: test-set scores for every model, region and horizon; `results/forecast_2025_q1.csv`: the January to March 2025 forecast.

## Results

One-month-ahead forecasts on the untouched test years, 2023 to 2024 (RMSE of log incidence; lower is better):

| Region | Best simple forecast | SARIMA | Fourier seasonality + ARMA (final) | Final + best climate term |
| --- | --- | --- | --- | --- |
| North | 0.422 | 0.374 | 0.294 | 0.265 |
| Northeast | 0.588 | 0.469 | 0.436 | 0.451 |
| Center-West | 0.636 | 0.365 | 0.389 | 0.405 |
| Southeast | 0.877 | 0.406 | 0.452 | 0.484 |
| South | 0.992 | 0.483 | 0.468 | 0.516 |
| Mean | 0.703 | 0.419 | 0.408 | 0.424 |

- The final model beats every simple forecast in every region, cutting error by about 40% on average.
- Replacing seasonal differencing with a fixed 12-month seasonal pattern was the largest improvement on validation; on the test years it helped in three regions and was slightly worse than SARIMA in two.
- Climate lagged 1 to 4 months did not improve the forecast: its effect is already contained in last month's case count.
- As an early warning, the final model flagged 25 of 33 high-incidence test months with one false alarm.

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
