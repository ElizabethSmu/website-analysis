# website-analysis

## Overview

The purpose of this project is to conduct a comprehensive analysis of user behavior on the website of a car rental subscription service. The main objectives are to determine the most effective sources of target traffic (by advertising campaigns, device types, and locations), identify the most in-demand car models, and test marketing hypotheses, such as differences between organic and paid traffic, device preferences, and regional traffic patterns.
Note: Comments and outputs in the Jupyter notebooks are in Russian.

## Requirements 

- Python 3.9+  
- Jupyter Notebook  
- pandas, matplotlib, scipy, missingno  

## Dataset

### df_ga (file ga_hits.csv)
Number of rows: 15726470
Number of columns: 11
data types: object and float (for attributes hit_time and event_value)

This dataset contains details of user sessions with the following attributes:
session_id — unique session identifier
hit_date, hit_time, hit_type — date of the event
hit_time — time of the event
hit_type — type of event
hit_referer — source of the event
hit_page_path — webpage visited
event_category — user action category
event_action — specific user action
event_label — event label
event_value — value of the action result

### df_sessions (file ga_sessions.csv)
Number of rows: 1860042
Number of columns: 18
data types: object and int(for attribut visit_number)
This dataset contains details of user sessions, UTM tags, and device information:

session_id, client_id — unique session and client identifiers 
visit_date, visit_time, visit_number — date, time, and visit number
utm_source, utm_medium, utm_campaign, utm_keyword — advertising tags
device_category, device_os, device_brand, device_model, device_screen_resolution, device_browser — device information including type, OS, model, screen resolution, and browser
geo_country, geo_city - visitor country and city

## Steps in the project

### Data loading 

The data for analysis was provided in two CSV files. 

### Data preprocessing

The dataset df_ga contains no duplicates.
The following columns were removed due to data quality issues:
  - event_value, hit_time, hit_referer (contained more than 40% missing values)
  - hit_type, hit_number, event_label (uninformative for the tasks at hand)
The data type of the attribute hit_date was converted to datetime.
The dataset was enriched with new attributes:
  - has_target: 1 if the column event_action contains a target action from the list target_action_list, otherwise 0
  - model_auto: car manufacturer and model extracted using a regular expression from the column hit_page_path

The dataset grouped by session_id was merged with df_sessions.

Additional cleaning steps:
  - Removed columns: device_model, utm_keyword, device_os (over 50% missing values), and device_screen_resolution, device_browser (uninformative for the tasks).
  - Missing values and 'not set' in device_brand were replaced with 'unknown'; in utm_campaign and utm_adcontent with 'other'; in utm_source with the most frequent value.
  - In geo_city, rows containing only digits were replaced with 'unknown'.

Finally, the columns visit_date and visit_time were combined into visit_date_time, and the data type was converted to datetime.

## Key results

- Organic traffic differs from paid traffic in terms of conversion rate (CR) to target events.
- Traffic from mobile devices is lower than desktop traffic in terms of CR to target events
- Traffic from major cities (Moscow and St. Petersburg) differs from traffic from other regions in terms of CR to target events.
- Users who arrived via social media advertising perform fewer targeted actions than those from other sources.
- The most popular cars are Skoda Rapid.







