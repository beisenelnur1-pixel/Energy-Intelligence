# Data sources and reproducibility

Original five CSV files, unchanged. Download sources:
- [EIA January–June 2024](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2024_Jan_Jun.csv)
- [EIA July–December 2024](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2024_Jul_Dec.csv)
- [EIA January–June 2025](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2025_Jan_Jun.csv)
- [EIA July–December 2025](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2025_Jul_Dec.csv)
- [IEM weather request for DAL and IAH](https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?station=DAL&station=IAH&data=all&year1=2024&month1=1&day1=1&year2=2026&month2=1&day2=1&tz=Etc%2FUTC&format=onlycomma&latlon=yes&elev=yes&missing=M&trace=T&direct=no&report_type=3&report_type=4). Save as weather2024_2025.csv. If needed use the [interactive portal](https://mesonet.agron.iastate.edu/request/download.phtml?network=TX_ASOS).

The supplied archive was received on December 5, 2026. The exact retrieval time of the source files is not independently verified. Upstream revisions may change checksums and results. Preserve the supplied original archive separately. Its raw CSVs are not duplicated in Git history by default.

## Source policies
- [EIA copyright and reuse](https://www.eia.gov/about/copyrights_reuse.php): U.S. government data generally public domain; credit EIA.
- [IEM disclaimer and usage](https://mesonet.agron.iastate.edu/disclaimer.php): credit Iowa Environmental Mesonet, Iowa State University; follow the provider's usage conditions.

## Original file inventory (SHA-256 of CSV contents)
| Filename | Rows | Columns | SHA-256 |
|---|---:|---:|---|
| EIA930_BALANCE_2024_Jan_Jun.csv | 266398 | 44 | 26768c495c3ba987e29d79df2e40d4e741f9dbcff086f53c12ff774465756a10 |
| EIA930_BALANCE_2024_Jul_Dec.csv | 269426 | 65 | a602a8e577cfdd2fa3083413eaa4dd8ba7f0d2b26a2986f8f6d22917465ea49f |
| EIA930_BALANCE_2025_Jan_Jun.csv | 264934 | 65 | fac4bb991dfa1dab3b4b35300ccab54ac99be13a40ce91954db8ddafb2816242 |
| EIA930_BALANCE_2025_Jul_Dec.csv | 267218 | 65 | 1146158b972439db7c7f4cc7d0491e07644ddbf244d03b8ecb44cb2c833d10f1 |
| weather2024_2025.csv | 40513 | 33 | de158a163a4418f56afb92591daacc12b8945926797c880a8b7ad783a14d7c8a |

Zip the five unchanged CSVs into raw_data.zip and place it beside the notebook. The notebook ignores macOS archive metadata. The original reported electricity columns are used rather than adjusted/imputed versions. Weather is an observational archive with limited initial quality control, not completely untouched sensor data.
