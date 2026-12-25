# Nurse Rostering Optimization using MILP

## 1. Project Overview

This project addresses the Nurse Rostering Problem (NRP), a discrete optimization problem that assigns nurses to shifts while satisfying staffing requirements and scheduling constraints.

The objective is to formulate and solve a Mixed-Integer Linear Programming (MILP) model to generate feasible nurse schedules and minimize staffing shortages.

**Role:** Team Leader  
**Project Type:** Discrete Optimization

## 2. Problem Description

The project considers nurse scheduling under different planning periods.

The benchmark instances include:

- Instance3: 14-day scheduling period.
- Instance7: 28-day scheduling period.
- 20 nurses.
- Three shift types: Morning, Afternoon, and Night.

The model considers staffing demand and scheduling rules related to shift assignments, working time, rest days, and weekends.

## 3. Methodology

The problem is formulated as a Mixed-Integer Linear Programming model.

The main components include:

- Binary decision variables for nurse-shift assignments.
- An objective function that minimizes staffing shortages.
- Constraints for staffing demand and scheduling requirements.
- Optimization using the HiGHS solver.

## 4. Technologies

- Python
- PuLP 3.3.2
- HiGHS Solver (`highspy`)
- Pandas
- NumPy
- Matplotlib

## 5. Experimental Results

The model was evaluated on two benchmark instances.

| Metric | Instance3 | Instance7 |
|---|---:|---:|
| Number of variables | 964 | 1,928 |
| Number of constraints | 2,272 | 4,804 |
| Objective value | 1.002 | 1.817 |
| Solving time | 8.39 seconds | 344.60 seconds |
| Staffing coverage | 93.51% | 95.24% |
| Staffing shortage | 10 | 17 |
| Overstaffing | 0 | 2 |

The results show that the optimization model can generate nurse schedules while satisfying the modeled constraints and achieving different levels of staffing coverage across the benchmark instances.

## 6. Project Structure

```text
Nurse-Rostering-Optimization/
├── README.md
└── nurse_rostering_milp.ipynb
```

## 7. Team Role

**Team Leader**

- Coordinated team activities and task assignments.
- Monitored project progress.
- Organized and consolidated the project results.
- Coordinated the preparation of the final report and presentation.

## 8. Future Improvements

- Improve staffing coverage and reduce shortages.
- Incorporate additional practical scheduling constraints.
- Investigate alternative optimization objectives.
- Improve result visualization and schedule analysis.
