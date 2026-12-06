# Data sources and reproducibility

Download the four original EIA balance CSVs and the IEM weather CSV:

- [EIA930_BALANCE_2024_Jan_Jun.csv](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2024_Jan_Jun.csv)
- [EIA930_BALANCE_2024_Jul_Dec.csv](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2024_Jul_Dec.csv)
- [EIA930_BALANCE_2025_Jan_Jun.csv](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2025_Jan_Jun.csv)
- [EIA930_BALANCE_2025_Jul_Dec.csv](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/EIA930_BALANCE_2025_Jul_Dec.csv)
- [IEM DAL and IAH weather, 2024–2025](https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?station=DAL&station=IAH&data=all&year1=2024&month1=1&day1=1&year2=2026&month2=1&day2=1&tz=Etc%2FUTC&format=onlycomma&latlon=yes&elev=yes&missing=M&trace=T&direct=no&report_type=3&report_type=4) — save as `weather2024_2025.csv`.

Use the [EIA portal](https://www.eia.gov/electricity/gridmonitor/) or [IEM Texas ASOS portal](https://mesonet.agron.iastate.edu/request/download.phtml?network=TX_ASOS) if direct links fail. Select DAL and IAH, all variables, UTC, 2024-01-01 through 2026-01-01 exclusive, comma delimited, lat/lon and elevation, M for missing, T for trace, routine and special reports.

Keep the files unchanged and zip them into `raw_data.zip` beside the notebook. The original archive was received December 5, 2026; exact remote retrieval times were not verified. Upstream revisions can change hashes.

## Source policies
- [EIA reuse policy](https://www.eia.gov/about/copyrights_reuse.php): credit EIA; U.S. government data generally public domain.
- [IEM disclaimer](https://mesonet.agron.iastate.edu/disclaimer.php): credit Iowa Environmental Mesonet, Iowa State University, and follow usage conditions.

## SHA-256 of original CSV contents

| File | Rows | Columns | SHA-256 |
|---|---:|---:|---|
| EIA930_BALANCE_2024_Jan_Jun.csv | 266398 | 44 | 26768c495c3ba987e29d79df2e40d4e741f9dbcff086f53c12ff774465756a10 |
| EIA930_BALANCE_2024_Jul_Dec.csv | 269426 | 65 | a602a8e577cfdd2fa3083413eaa4dd8ba7f0d2b26a2986f8f6d22917465ea49f |
| EIA930_BALANCE_2025_Jan_Jun.csv | 264934 | 65 | fac4bb991dfa1dab3b4b35300ccab54ac99be13a40ce91954db8ddafb2816242 |
| EIA930_BALANCE_2025_Jul_Dec.csv | 267218 | 65 | 1146158b972439db7c7f4cc7d0491e07644ddbf244d03b8ecb44cb2c833d10f1 |
| weather2024_2025.csv | 40513 | 33 | de158a163a4418f56afb92591daacc12b8945926797c880a8b7ad783a14d7c8a |

The original reported electricity columns are used rather than adjusted/imputed values. Weather is an observational archive with limited initial quality control.
