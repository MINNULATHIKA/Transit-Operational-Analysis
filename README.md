### Transit Operations Analytics Platform using TransLink GTFS Data
The Smart Transit Operations Analytics Platform is an end-to-end data engineering project that analyzes public transit performance by integrating batch GTFS data, real-time GTFS streaming data, and weather information. The solution is built using the Medallion Architecture (Bronze, Silver, Gold) on Azure Databricks with Delta Lake, and visualized using Power BI.

The platform enables transit agencies to monitor route performance, analyze schedule adherence, understand the impact of weather on operations, and identify congestion hotspots using both historical and real-time data.

## Project Objectives
Analyze bus routes that consistently fail to meet scheduled arrival times.
Measure the impact of weather conditions on bus delays and on-time performance.
Identify routes and stops experiencing the highest operational congestion.
Analyze historical trip delay patterns for operational insights.
Monitor schedule adherence across the transit network

| Category             | Technology                                 |
| -------------------- | ------------------------------------------ |
| Cloud Platform       | Azure Databricks                           |
| Data Processing      | Apache Spark (PySpark)                     |
| Storage              | Delta Lake                                 |
| Data Architecture    | Medallion Architecture                     |
| Streaming            | Structured Streaming (Micro-Batching)      |
| Data Source          | TransLink GTFS Static & GTFS Realtime APIs |
| External API         | Weather API                                |
| Reporting            | Power BI                                   |
| Programming Language | Python                                     |

## Data Sources
1. TransLink GTFS Static Data (Batch)

Used Files:

agency.txt
routes.txt
trips.txt
stops.txt
stop_times.txt

These files provide scheduled transit information including routes, trips, stops, and timetables.

2. TransLink GTFS Realtime APIs
Vehicle Position API
Trip Updates API

These APIs provide live operational information such as vehicle locations and trip delays.

3. Weather API

Weather information is retrieved based on the latitude and longitude of transit stops to analyze environmental impacts on bus operations.

## Project Architecture

<img width="940" height="1014" alt="image" src="https://github.com/user-attachments/assets/7ba45580-72a1-4f3d-b52a-ae3508af3e4f" />

## Medallion Architecture
## Bronze Layer - Stores raw data exactly as received from source systems.

## Features:
Raw GTFS data
Raw streaming data
Raw weather data
## Metadata columns:
batch_id
ingestion_timestamp
source_file_path

## Silver Layer - Performs data cleansing and validation.

Operations include:
Null value handling
Duplicate removal
Data validation
Relationship validation
Data type conversion
Delta Lake MERGE (Upsert)

## Gold Layer - Implements a Star Schema optimized for reporting.

Dimension Tables
dim_route
dim_stop
dim_trip
dim_weather
Fact Tables
fact_bus_performance
fact_route_weather_delay

## The Power Bi dashboard provides interactive insights for:

Route Delay Analysis
Weather Impact on Bus Performance
Route and Stop Congestion
Schedule Adherence
Transit Performance KPIs

## Pipeline Scheduling
  Weekly
│
├── Batch Processing Job
│      ├── API_Batch_Data_Upload_Notebook
│      ├── Auto_Loader_GTFS_Data_Notebook
│      └── Batch_Data_Cleaning_Notebook
│
├── Every 1 Minute
│      ├── Vehicle_Streaming_API_Source_Notebook
│      └── Vehicle_Streaming_API_Data_Cleaning_Notebook
│
├── Every 1 Minute
│      ├── Trip_Update_Streaming_API_Source_Notebook
│      └── Trip_Update_Streaming_API_Cleaning_Notebook
│
├── Every 15 Minutes
│      ├── Weather_API_Data_Notebook
│      └── Weather_API_Data_Cleaning_Notebook
│
└── Continuous
       └── Gold_Layer_Creation_Notebook
