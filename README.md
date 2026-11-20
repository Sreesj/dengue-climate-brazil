# Dengue and climate in Brazil

Forecasting monthly dengue incidence in Brazil's five regions with SARIMA, and testing whether climate lagged by 1 to 4 months improves the forecast (SARIMAX). Course project for 38-615.

- `dengue_sarimax_regional.ipynb`: the full analysis, step by step, with the reason for each decision.
- `data/regional_monthly.csv`: the regional monthly series the models use (built by the notebook).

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

Run all cells from the top. The notebook writes the merged municipal table and the regional table to `data/`, figures to `figures/` and result tables to `results/`.
