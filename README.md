# Dublin Bikes Hourly Analysis 2025

For the Women ReBOOT team capstone project, I prepared the 2025 hourly bike availability and weather dataset for Dublin. The forecasting target is the number of bikes available to rent across the Dublin Bikes network each hour.

## Method

I averaged each station’s readings within each hour, counting zero rentable bikes for any reading where rentals were disabled. I then added the station averages together. When at least 102 stations reported, I rounded the citywide total to the nearest whole bike.

I matched each bike hour with Dublin Airport weather observations using a UTC timestamp. I used the Dublin local date (`Europe/Dublin`) to identify weekends and Irish public holidays. This accounts for the summer time change when a late-evening UTC reading can fall on the following local date.

## Final dataset

[Download the combined hourly CSV](Processed_Data/Dublin_Bikes_Weather_Hourly_2025.csv). Its eight columns appear in the following order.

| Column | Meaning |
| --- | --- |
| `timestamp` | Start of the hour in UTC. |
| `total_available_bikes` | Rounded hourly total of rentable bikes. Blank when fewer than 102 stations reported. |
| `stations_reporting` | Number of distinct stations that supplied at least one reading during the hour. |
| `rain` | Hourly rainfall in millimetres. |
| `wind_speed` | Wind speed in knots. |
| `temperature` | Air temperature in degrees Celsius. |
| `is_weekend` | 1 for Saturday or Sunday in Dublin, 0 otherwise. |
| `is_irish_holiday` | 1 for a Republic of Ireland public holiday on the Dublin local date, 0 otherwise. |

## Data coverage

The dataset retains all 8,760 hours of 2025, and weather observations are available for every hour. No stations reported for 81 hours. One further hour, 1 February at 16:00 UTC, had readings from only 79 stations. These 82 rows retain their timestamps, station counts, weather and calendar flags, with bike availability left blank.

## Project files

Run the notebooks in this order to regenerate the files in [Processed_Data](Processed_Data/).

1. [Dublin Bikes data exploration](Notebooks/Dublin_Bikes_2025_Data_Exploration.ipynb) prepares the hourly bike totals.
2. [Dublin weather preparation and merge](Notebooks/Dublin_Weather_2025.ipynb) prepares the hourly weather data, joins it to the bike totals, adds the calendar flags and exports the combined CSV.

## Data sources

- [Dublin City Council — Dublin Bikes station data](https://data.smartdublin.ie/dataset/dublinbikes-api)
- [Met Éireann — Dublin Airport hourly weather](https://data.gov.ie/en_GB/dataset/dublin-airport-hourly-data)
- [Workplace Relations Commission — Irish public holidays](https://www.workplacerelations.ie/en/what_you_should_know/public-holidays/)
