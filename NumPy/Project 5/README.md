# Fitness Tracker Analyzer Using NumPy

## Project Overview
The Fitness Tracker Analyzer is a Python project that analyzes daily fitness activities using NumPy arrays.

The project uses weekly fitness records such as daily steps, calories burned, distance covered, and workout duration to calculate statistics and generate a weekly fitness report.

## Objectives
- Store daily fitness records using NumPy arrays.
- Calculate total and average fitness activities.
- Identify the most and least active days.
- Analyze calories burned and distance covered.
- Filter fitness records based on conditions.
- Generate a weekly fitness report.

## Features
1. Display daily fitness records in a table.
2. Calculate total steps.
3. Calculate average daily steps.
4. Identify the most and least active days.
5. Calculate total and average calories burned.
6. Analyze distance covered.
7. Analyze workout duration.
8. Filter days based on step counts.
9. Generate a weekly fitness report.

## Technologies Used
- Python
- NumPy
- Pandas
- Jupyter Notebook

## NumPy Concepts Covered
- NumPy Arrays
- Array Indexing
- Array Slicing
- `np.array()`
- `np.sum()`
- `np.mean()`
- `np.max()`
- `np.min()`
- `np.argmax()`
- `np.argmin()`
- Boolean Indexing
- `np.sort()`

## Pandas Concepts Covered
- DataFrame Creation
- Column Names
- Tabular Data Presentation

## Project Structure
```text
Project 5/
├── README.md
└── Fitness_Tracker_Analyzer_Using_NumPy.ipynb
```

## Sample Dataset

| Day | Steps | Calories | Distance (km) | Workout Time (min) |
|---|---:|---:|---:|---:|
| Monday | 5000 | 200 | 3.5 | 30 |
| Tuesday | 7500 | 300 | 5.2 | 45 |
| Wednesday | 6000 | 250 | 4.1 | 35 |
| Thursday | 9000 | 400 | 6.5 | 60 |
| Friday | 4500 | 180 | 3.0 | 20 |
| Saturday | 10000 | 450 | 7.0 | 70 |
| Sunday | 8000 | 350 | 5.5 | 50 |

## Sample Results
- Total Steps: 50,000
- Average Steps: 7,142.86
- Most Active Day: Saturday
- Least Active Day: Friday
- Total Calories Burned: 2,130
- Average Calories Burned: 304.29
- Total Distance: 34.8 km
- Total Workout Time: 310 minutes

## Learning Outcomes
Through this project, I practiced NumPy arrays, statistical operations, Boolean indexing, data filtering, and basic data analysis. I also learned to use Pandas DataFrames to present fitness records in tabular form.
