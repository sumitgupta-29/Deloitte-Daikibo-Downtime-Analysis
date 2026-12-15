# Daikibo Factory Downtime Analysis

Part of the **Deloitte Australia Data Analytics Job Simulation** (Forage, 2026).

## Problem

Daikibo collected telemetry from 4 factories (Meiyo, Seiko, Berlin, Shenzhen) for May 2021. Each factory has 9 machine types sending a status message every 10 minutes. The client wanted to know:

1. In which location did machines break the most?
2. Which machines broke most often in that location?

## Tools

Tableau, Microsoft Excel

## Task 1: Downtime Dashboard (Tableau)

- Imported the telemetry JSON file with all schema levels.
- Created a calculated field `Unhealthy` (10 for every unhealthy status = 10 mins of potential downtime).
- Built two bar charts: **Down Time per Factory** and **Down Time per Device Type**.
- Combined them in a dashboard where the factory chart works as a filter.

**Result:** **Daikibo Factory Seiko** had the most downtime (480 mins), and **LaserWelder** was the device type behind it.

![Dashboard](dashboard.png)
*Summary chart of the results from my Tableau dashboard.*

## Task 2: Pay Equality Classification (Excel)

Classified each Equality Score (-100 to +100, 0 is ideal) into:

- **Fair:** -10 to +10
- **Unfair:** beyond ±10 up to ±20
- **Highly Discriminative:** beyond ±20

```excel
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))
