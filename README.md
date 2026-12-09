# How does weather impact baseball?

Final Project for Columbia University CLMT5120 <i>Machine Learning and Artificial Intelligence for Climate Science and Solutions</i>

## Reproducing the data

### Weather data: ERA5 via the Copernicus Climate Data Store

Hourly weather at each ballpark comes from the ERA5 reanalysis. It is downloaded from the Copernicus Climate Data Store (CDS) with the `cdsapi` Python package. You need a free CDS account and API key to download it.

1. **Create an account** at https://cds.climate.copernicus.eu.
2. **Get your API key.** Log in and open your profile page. Copy the API token shown there.
3. **Create `~/.cdsapirc`** (in your home directory, not in this repo) with:
   ```
   url: https://cds.climate.copernicus.eu/api
   key: <your-api-token>
   ```
   This file holds a personal credential. Never commit it.
4. **Accept the dataset licence.** Open the dataset page for
   [ERA5 hourly time-series data on single levels from 1940 to present](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels-timeseries).
   On the **Download** tab, scroll to **Terms of use** and accept the licence. Downloads fail with a licence error until you do. If we end up using the gridded fallback dataset ([ERA5 hourly data on single levels](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels)), accept its licence too.
5. **Install the client** (included in `requirements.txt`):
   ```
   pip install cdsapi
   ```
6. **Check that it works:**
   ```
   python -c "import cdsapi; cdsapi.Client()"
   ```
   If this exits without an error, `data.ipynb` can download the ERA5 data.

Variables used: `2m_temperature`, `2m_dewpoint_temperature`, `surface_pressure`, `10m_u_component_of_wind`, `10m_v_component_of_wind`. The time range is 2015–2024, with one point time series per open-air ballpark.

CDS requests are queued, so a download can wait several minutes before it starts. `data.ipynb` skips files that are already downloaded, so you can safely re-run it.
