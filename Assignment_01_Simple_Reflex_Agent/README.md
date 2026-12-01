# Assignment 01 – Simple Reflex Agent

## Project Title
Air Quality Index (AQI) Monitoring Using a Simple Reflex Agent

## Objective
To implement a simple reflex agent that monitors air quality
and recommends appropriate actions using condition-action rules.

## Technologies Used
- Python
- Pandas
- Visual Studio Code

## Dataset
- Dataset file: city_day.csv
- Attributes used: City, Date, AQI
- Contains historical air quality records for Indian cities.

## Agent Architecture

Environment → Percept → Condition-Action Rules → Action

## Methodology
1. Load the CSV dataset using Pandas.
2. Convert the Date column into datetime format.
3. Remove records with missing AQI values.
4. Accept a city name from the user.
5. Retrieve the latest recorded AQI.
6. Classify AQI using condition-action rules.
7. Recommend an appropriate action.
8. Estimate the next day's AQI using the mean of the last five records.

## Condition-Action Rules

| AQI Range | Category | Action |
|---|---|---|
| 0–100 | Good | Normal outdoor activities |
| >100–200 | Moderate | Sensitive people should be careful |
| >200–300 | Poor | Reduce outdoor activities |
| >300–400 | Very Poor | Avoid unnecessary outdoor activities |
| Above 400 | Severe | Stay indoors and take precautions |

## Installation

```bash
pip install pandas
```

## Execution

```bash
python simple_reflex_agent.py
```

## Sample Output

```text
City: Shillong
Date: 2020-07-01
AQI: 24.0

Category: Good
Action: Normal outdoor activities are okay

Estimated AQI: 31.8
Category: Good
```

## Result
The agent successfully classifies air quality and recommends
actions using predefined condition-action rules.

## Limitations
- Uses historical data instead of real-time AQI.
- Uses simplified AQI classification rules.
- The next-day estimate is based on a moving average,
  not a trained machine learning model.

## Conclusion
This assignment demonstrates the implementation of a simple
reflex agent for an air quality monitoring application.
