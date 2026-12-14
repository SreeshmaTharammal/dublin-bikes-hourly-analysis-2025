\# Dublin Bikes Hourly Analysis 2025



My contribution to the Women ReBOOT team capstone project was to prepare

the 2025 hourly bike availability and weather data for Dublin.



\## Method

For each hour, I selected the first available reading from each bike

station and added the station counts together. I then joined the hourly

bike totals with weather observations from Dublin Airport.



\## Data coverage

The final dataset has 8,760 hourly rows. Bike readings are missing for

81 hours. These counts are left blank. Weather measurements are available

for all 8,760 hours.



\## Project files

\- Notebooks/ contains the Python notebooks for bike and weather preparation.

\- Processed\_Data/ contains the hourly bike, weather and combined CSVs.



\## Data sources

\- \[Dublin City Council — Dublin Bikes station data](https://data.smartdublin.ie/dataset/dublinbikes-api)

\- \[Met Éireann — Dublin Airport hourly weather](https://data.gov.ie/en\_GB/dataset/dublin-airport-hourly-data)

