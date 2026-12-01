# PedalProof: Data Engineering to Prevent Bicycle Collisions

An end-to-end cloud pipeline that turns raw municipal crash reports into analysis city planners can act on, covering **500,000+ bicycle crash records** across three US cities.

Academic project at the University of North Texas under Prof. Schenita Floyd, PhD.

## Problem

Tens of thousands of cyclists are killed or injured each year on US roads. Crash data is published by cities, but it arrives inconsistent, unvalidated and in formats that resist analysis. The question we set out to answer: do the crashes follow patterns clear enough to act on?

## Data

Source: [pedbikedata.org](https://www.pedbikedata.org/)

| City | Coverage |
| --- | --- |
| New York City | Full crash reporting |
| Tempe, Arizona | Full crash reporting |
| San Diego, California | Full crash reporting |

## Pipeline

| Stage | Tool | What it does |
| --- | --- | --- |
| Cleaning | OpenRefine | Outlier correction, type casting, normalisation |
| Storage | HDFS | Raw landing layer |
| Query | Hive | Structured access over the raw crash tables |
| Analysis | SparkSQL | Distributed aggregation across the combined dataset |
| Warehouse | BigQuery | Time series and seasonality analysis |
| Platform | GCP | Central processing and storage |
| Reporting | Tableau | Stakeholder dashboards |

Validation runs at three layers: raw, staging and analysis.

## Findings

**Crashes concentrate geographically.** Brooklyn alone accounts for roughly 26,000 cyclist crash events in New York City, more than any other borough.

**They concentrate in time.** The 3pm to 6pm window carries the heaviest crash volume.

**They concentrate demographically.** Males aged 16 to 25 are the most represented group in the data.

**Behaviour outweighs weather.** Rider behaviours such as reckless riding and failure to yield are the dominant contributing causes. Weather is not. This was the result that most changed how we read the data.

**Night crashes are rarer but more severe.** Fewer crashes happen after dark, but a higher proportion of them are fatal, which means raw crash counts understate night-time risk.

## Recommendations

1. Prioritise segregated cycle lanes in the boroughs carrying the highest crash volume.
2. Target public safety campaigns at the 3pm to 6pm window rather than spreading them evenly.
3. Improve night-time lighting and promote visibility equipment, since severity rather than frequency is the night-time problem.
4. Extend crash data collection to capture behavioural and environmental detail, which is currently the weakest part of the source data.

## Repository contents

| File | Contents |
| --- | --- |
| `PEDAL PROOF final & bonus.docx` | Full written report |
| `finalbicycle.pptx` | Presentation deck |

The pipeline code is not currently committed to this repository.

## Team

Yogesh Meka, Teja Sai Srinivas Kunisetty, Divyasree Pithani, Siva Karthik Sangaraju, Sai Bhargav Dasaraju, Pranavi Battula.

## Tech

GCP, BigQuery, Apache Hive, HDFS, SparkSQL, PySpark, OpenRefine, Tableau.
