# Nurse-Rostering-Optimization
Nurse scheduling optimization using Mixed-Integer Linear Programming (MILP), Python and PuLP.
# Nurse Rostering Optimization using MILP

## 1. Project Overview

This project focuses on solving the Nurse Rostering Problem (NRP), a scheduling optimization problem that assigns nurses to shifts while considering staffing requirements and scheduling constraints.

The objective is to develop an optimization model that produces a feasible and balanced nurse schedule while minimizing staffing shortages.

**Role:** Team Leader  
**Project type:** Discrete Optimization

## 2. Problem Description

The scheduling problem considers:

- 20 nurses.
- 14 scheduling days.
- 3 shift types: Morning, Afternoon, and Night.

The model determines which nurse should work on each shift while satisfying the defined scheduling constraints.

## 3. Methodology

The problem is formulated as a Mixed-Integer Linear Programming (MILP) model.

Main components include:

- Binary decision variables for nurse-shift assignments.
- An objective function for minimizing staffing shortages.
- Constraints representing staffing requirements and scheduling rules.

## 4. Technologies

- Python
- PuLP 3.3.2
- CBC Solver
- Pandas
- NumPy
- Matplotlib

## 5. Experimental Results

The optimization model was solved using the CBC solver.

Key results:

- The solver found an optimal solution for the formulated model.
- Approximately 93.51% of staffing demand was satisfied.
- 10 staffing assignments remained unfilled.
- No shift assignments exceeded the required staffing demand.

These results demonstrate how mathematical optimization can support nurse scheduling under practical resource constraints.

## 6. Project Structure

```text
Nurse-Rostering-Optimization/
├── README.md
├── notebooks/
│   └── nurse_rostering.ipynb
├── src/
│   └── optimization_model.py
├── results/
│   └── schedule_results.csv
└── requirements.txt
```

*The structure above is the planned organization; files will be added when the original project materials are checked.*

## 7. Team Role

**Team Leader**

Responsible for coordinating team activities, organizing project tasks, and overseeing the development of the optimization project.

## 8. Future Improvements

- Improve staffing coverage.
- Add more realistic scheduling constraints.
- Investigate alternative optimization objectives.
- Improve schedule visualization and result analysis.
