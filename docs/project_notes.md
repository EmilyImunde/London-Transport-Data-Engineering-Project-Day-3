

"UserId": "674633302708",
"Account": "674633302708",
"Arn": "arn:aws:iam::674633302708:root"

I created new keys


my bucket name: london-transport-day3-emily-2026

the folder structure  created
2026-03-18 14:14:28          0 curated/business_reports/
2026-03-18 14:15:14          0 curated/final_outputs/
2026-03-18 14:14:47          0 curated/summaries/
2026-03-18 14:13:02          0 processed/boroughs/
2026-03-18 14:12:23          0 processed/disruptions/
2026-03-18 14:12:46          0 processed/fares/
2026-03-18 14:13:41          0 processed/joined/
2026-03-18 14:09:56          0 processed/journeys/
2026-03-18 14:09:32          0 processed/lines/
2026-03-18 14:13:26          0 processed/schedules/
2026-03-18 14:09:14          0 processed/stations/
2026-03-18 14:10:20          0 processed/vehicle_types/
2026-03-18 14:10:56          0 processed/vehioperators/
2026-03-18 14:11:54          0 processed/zones/
2026-03-18 14:07:10          0 raw/boroughs/
2026-03-18 14:29:35       8882 raw/boroughs/boroughs.csv
2026-03-18 14:06:15          0 raw/disruptions/
2026-03-18 14:28:01       8882 raw/disruptions/disruptions.json
2026-03-18 14:06:29          0 raw/fares/
2026-03-18 14:29:10       8882 raw/fares/fares.csv
2026-03-18 14:04:54          0 raw/journeys/
2026-03-18 14:20:55       8882 raw/journeys/journeys.json
2026-03-18 14:04:33          0 raw/lines/
2026-03-18 14:24:01       8882 raw/lines/lines.csv
2026-03-18 14:05:40          0 raw/operators/
2026-03-18 14:26:51       8882 raw/operators/operators.csv
2026-03-18 14:07:31          0 raw/schedules/
2026-03-18 14:29:55       8882 raw/schedules/schedules.xml
2026-03-18 14:04:09          0 raw/stations/
2026-03-18 14:18:12       9710 raw/stations/stations.csv
2026-03-18 14:05:22          0 raw/vehicle_types/
2026-03-18 14:25:04       8882 raw/vehicle_types/vehicle_types.csv
2026-03-18 14:05:52          0 raw/zones/
2026-03-18 14:27:20       8882 raw/zones/zones.csv



that all 10 raw files were uploaded successfully
2026-03-18 14:29:35       8882 raw/boroughs/boroughs.csv
2026-03-18 14:28:01       8882 raw/disruptions/disruptions.json
2026-03-18 14:29:10       8882 raw/fares/fares.csv
2026-03-18 14:20:55       8882 raw/journeys/journeys.json
2026-03-18 14:24:01       8882 raw/lines/lines.csv
2026-03-18 14:26:51       8882 raw/operators/operators.csv
2026-03-18 14:29:55       8882 raw/schedules/schedules.xml
2026-03-18 14:18:12       9710 raw/stations/stations.csv
2026-03-18 14:25:04       8882 raw/vehicle_types/vehicle_types.csv
2026-03-18 14:27:20       8882 raw/zones/zones.csv


what raw / processed / curated means in your own words
Raw data
•	This is the data exactly as you got it
•	No cleaning, no changes, no filtering
•	It might be messy, incomplete, or inconsistent
i.e: “just landed data” . Example:  original lines.csv file straight from a source system

Processed data
•	Data that has been cleaned and transformed
•	Errors fixed, formats standardized, maybe joined with other data
•	More usable, but still not final
i.e: “worked on, but not finished” Example: Removed duplicates, Fixed column names, Converted dates into a consistent format

Curated data
•	Data that is fully refined and ready for use
•	Organized for business insights, dashboards, or analysis
•	Often aggregated or structured for specific purposes
i.e : “ready to consume” Example: A table showing total passengers per line per day, Clean, validated, and optimized for reporting
