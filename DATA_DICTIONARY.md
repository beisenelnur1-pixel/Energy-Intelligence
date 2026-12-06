# Analytical data dictionary
One record is one ERCOT electricity hour, represented by the UTC interval-start key. Missing fields remain blank in CSV. MW fields are hourly time-weighted average power; multiply by one hour for MWh. Local timezone is America/Chicago; local clock times can repeat in autumn.

| Field(s) | Definition / unit |
|---|---|
| utc_start, utc_end, utc_key | UTC interval start/end; UTC key string for Power BI (legacy CSV filename); start is end minus one hour |
| local_start, reported_date, date | Local interval-start datetime, original EIA operating date, and derived local date |
| source_file | Original EIA CSV filename |
| demand_mw, operator_forecast_mw | Original reported ERCOT actual and operator forecast (MW); forecast issue times unverified |
| generation_mw, interchange_mw | Original reported net generation and interchange (MW; signed interchange preserved) |
| coal_mw, gas_mw, nuclear_mw | Reported generation from coal, natural gas and nuclear (MW) |
| wind_mw, solar_mw | Harmonized reported wind and solar categories (MW) |
| temp_c_dal, temp_c_iah | Dallas / Houston hourly mean observation temperatures (°C) |
| humidity_pct_dal, humidity_pct_iah | Station-hour mean relative humidity (%) |
| wind_kmh_dal, wind_kmh_iah | Station-hour mean wind speed (km/h) |
| observations_dal, observations_iah | Original weather observations within that station-hour |
| weather_stations | Number of available station temperatures (0,1,2) |
| temp_c, humidity_pct, wind_kmh | Equal-weight station means only when both stations have the variable (°C, %, km/h) |
| wind_solar_mw | Sum of reported wind and solar (MW), both required |
| net_load_mw | Demand minus wind and solar (MW); not reserve margin |
| wind_solar_share_pct | Hourly wind + solar / reported net generation × 100; annual share is ratio of sums, not mean of hourly shares |
| year, month, hour, weekday, weekend, season | Local calendar features; hour denotes start, seasons are meteorological |
| demand_available, weather_match | Actual demand available; at least one weather station-hour key matched |
| balance_residual_mw | Generation minus interchange minus demand (MW); diagnostic only |
| demand_lag48, demand_lag168 | Demand from 48 and 168 hours before target (MW) |
| demand_recent24 | Rolling average of 24 preceding valid hourly values ending at t−26h (MW), requires all 24 values |
| temp_lag48 | Two-station temperature 48 hours before target (°C) |
| hour_sin, hour_cos, year_sin, year_cos | Cyclic encodings of local hour and day of year |
| pressure_flag | 1 if demand ≥ 2024 demand P90 and wind+solar ≤ 2024 wind+solar P25, 0 otherwise, null if missing inputs |
| baseline_mw, prediction_mw | Power BI (legacy CSV filename) export: weekly naive and validation-selected Ridge forecasts for common eligible 2025 test hours only |
| forecast_abs_error_mw, baseline_abs_error_mw | Absolute test errors (MW), blank outside evaluation sample |
