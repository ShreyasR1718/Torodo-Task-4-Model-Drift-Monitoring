# Model Drift Diagnosis and Monitoring

## Project Overview
This project focuses on identifying model and sensor data drift in industrial loom vibration readings. It analyses production data, compares it with a reference dataset, visualises weekly trends across factory halls, and evaluates incoming readings using a simple drift monitoring system.

## Objectives
- Clean production data and remove duplicate readings.
- Join production records with technician-verified labels.
- Compare production data against reference averages.
- Visualise weekly vibration trends for each hall.
- Identify potential causes of abnormal changes.
- Build a monitoring function to classify drift as OK, watch, or alarm.
- Evaluate incoming Week 13 data and prepare a factory monitoring message.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Google Colab

## Features Analysed
- RMS acceleration (`rms_g`)
- Kurtosis
- Spectral centroid (`spectral_centroid_hz`)

## Drift Monitoring Logic
The project uses percentage difference from reference averages:

| Percentage Difference | Status |
|---|---|
| Up to 10% | OK |
| Above 10% to 20% | Watch |
| Above 20% | Alarm |

These are initial monitoring thresholds for this exercise, not validated industrial safety limits.

## Week 13 Results
The monitoring system identified an overall **ALARM** status for Halls A, B, and C, driven by RMS drift.

## Key Learning Outcomes
- Data cleaning and preprocessing
- Dataset merging and duplicate handling
- Exploratory data analysis
- Time-series visualisation
- Drift detection and monitoring
- Interpreting industrial sensor data

## Project Deliverable
The complete analysis, Python code, charts, monitoring results, and factory message are available in the Jupyter Notebook included in this repository.

## Author
Shreyas R1718

**Internship:** Torodo – AI & Machine Learning
