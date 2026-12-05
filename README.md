# Energy Intelligence — CSS 330
**From raw data to a data story | ERCOT, Texas | 2024–2025**

An academic analysis of electricity demand, weather, and wind/solar generation for grid planners and energy analysts.

## Reproduce the project
1. Use Python 3.11+ (Python 3.12 recommended) and install `python -m pip install -r requirements.txt`.
2. Put the original five CSV files in `raw_data.zip` at the repository root, beside `Energy_Intelligence.ipynb`. Keep original records unchanged.
3. Open the notebook in Jupyter or VS Code and run all cells in order. The notebook contains all analytical code, including validation, and regenerates `energy_notebook_output/`.
4. Compare generated results with the included output snapshots after uploading them. The expected validation counts refer to the original team-supplied archive; later source revisions may change results.

## Original data
- EIA-930, U.S. Energy Information Administration: [download portal](https://www.eia.gov/electricity/gridmonitor/), [documentation](https://www.eia.gov/electricity/930-content/about.html), [reuse policy](https://www.eia.gov/about/copyrights_reuse.php). Four six-month balance CSVs, Jan–Jun and Jul–Dec of 2024 and 2025. Use original reported ERCO balancing-authority measurements, not adjusted or imputed columns.
- Iowa Environmental Mesonet (Iowa State University): [Texas ASOS download portal](https://mesonet.agron.iastate.edu/request/download.phtml?network=TX_ASOS), [disclaimer](https://mesonet.agron.iastate.edu/disclaimer.php). Select DAL and IAH, all variables, Jan 1 2024 to Jan 1 2026 (exclusive), UTC, comma delimited, latitude/longitude and elevation, missing marker M, trace marker T, routine and special reports. Save as `weather2024_2025.csv`. Historical observations have limited initial quality control.
- See [DATA_SOURCES.md](DATA_SOURCES.md) for exact acquisition links and original file hashes. No unauthorized scraping or individual customer data is required.

## Workflow
Audit original files → filter ERCOT → harmonize generation schemas → standardize UTC hourly intervals → clean and aggregate weather → merge → engineer features → statistical analysis → chronological 24-hour-ahead forecasting → validation and Tableau export.

## Results from the executed notebook
| Metric | Result |
|---|---:|
| Original records | 1,108,489 |
| Final hourly intervals | 17,544 |
| Missing original demand hours | 48 |
| Selected Ridge model test MAE | 3.217 GW |
| Weekly naive baseline test MAE | 4.764 GW |
| MAE reduction vs baseline | 32.47% |
| Automated validation | 13/13 passed |

The model was chosen on 2024 validation data and evaluated on 2025. The more complex boosting models did not outperform Ridge. Lagged weather did not consistently improve the held-out forecast, and the selected model was worse than the baseline during peak demand periods. The custom high-demand/low-wind-solar indicator is exploratory, not a blackout risk prediction. Two airport stations are only a regional weather proxy.

## Repository layout
The planned submission includes the single notebook, requirements, source documentation, processed CSV snapshots in `data/`, analytical tables in `outputs/`, six charts in `charts/`, report and slides, and Tableau construction notes. The notebook is the source of truth; no standalone analytical Python scripts are needed.

## Status
The Python analysis was executed on the supplied files. This repository is being initialized; the notebook and generated artifacts still need to be uploaded. The native Tableau dashboard is not yet built or validated. Report and slides are drafts until the dashboard and team information are finalized. Each team member should independently reproduce the results and understand the methods before the defence.
