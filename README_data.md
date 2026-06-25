# Data

The raw dataset used in this project is **not included** in this repository due to file size constraints.

## Source

**NYC Open Data — 2016 Yellow & Green Taxi Trip Records**  
Download: [https://opendata.cityofnewyork.us/](https://opendata.cityofnewyork.us/)

Search for:
- `2016 Yellow Taxi Trip Data`
- `2016 Green Taxi Trip Data`

## Filtering Instructions

Once downloaded, filter the data as follows to recreate the simulation used in this project:

| Role | Filter |
|---|---|
| **Passenger demand** | Trips with `tpep_pickup_datetime` between `2016-01-01 20:00` and `2016-01-01 20:05` |
| **Driver supply** | Trips with `tpep_dropoff_datetime` between `2016-01-01 19:55` and `2016-01-01 20:00` |

## Key Columns Used

- `pickup_latitude`, `pickup_longitude`
- `dropoff_latitude`, `dropoff_longitude`
- `tpep_pickup_datetime`, `tpep_dropoff_datetime`
- `passenger_count`
- `trip_distance`
- `fare_amount`
- `vendor_id` (used to determine cab type: Yellow vs. Green)

## Additional Data (Computed)

The following features were generated programmatically and are not in the raw dataset:

- **ETA & driving distance** — Retrieved via Google Maps Distance Matrix API
- **Pickup cost & ride cost** — Calculated from distance and assumed fuel price ($3.65/gallon)
- **Net profit** — `fare_amount − pickup_cost − ride_cost`
- **Restricted zone flag** — Binary flag for whether pickup is in the NYC TLC green cab restricted zone
