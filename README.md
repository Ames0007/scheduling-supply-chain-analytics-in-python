# Scheduling — Supply Chain Analytics in Python

## Overview

This project demonstrates how **integer linear programming (ILP)** can solve a practical workforce-scheduling problem in supply-chain operations.

A logistics operation needs enough drivers available every day of the week while following a fixed work pattern:

> Each driver works **6 consecutive days** followed by **1 day off**, repeated weekly.

The objective is to determine the **minimum number of drivers that must be hired** while satisfying daily staffing requirements.

## Business Problem

Driver demand varies by day:

| Day | Drivers Required |
|---|---:|
| Monday | 20 |
| Tuesday | 14 |
| Wednesday | 11 |
| Thursday | 15 |
| Friday | 22 |
| Saturday | 12 |
| Sunday | 25 |

The scheduling decision must satisfy all seven daily coverage requirements while minimizing total workforce size.

## Optimization Objective

The model minimizes:

```text
Total drivers hired = x0 + x1 + x2 + x3 + x4 + x5 + x6
```

Each decision variable represents the number of drivers assigned to one of the seven weekly work/off-day patterns.

Because each employee works six days and receives one day off, the daily constraints include all employee groups except the group whose weekly rest day falls on that day.

## Mathematical Formulation

Let:

```text
x_i = number of drivers assigned to weekly schedule pattern i
```

with:

```text
x_i >= 0
x_i integer
```

The objective is:

```text
Minimize Σ x_i
```

subject to daily coverage constraints.

For example, Monday requires at least 20 available drivers:

```text
x0 + x1 + x2 + x3 + x4 + x5 >= 20
```

Equivalent constraints are defined for Tuesday through Sunday using the required staffing levels.

## Technology

The optimization is implemented in Python using **PuLP**, an open-source linear-programming modeling library.

Core tools:

- Python
- PuLP
- Jupyter Notebook
- Integer Linear Programming
- Workforce / operations scheduling

## Optimization Result

The solver returns an **Optimal** solution.

| Schedule variable | Drivers |
|---|---:|
| `staff__0` | 0 |
| `staff__1` | 11 |
| `staff__2` | 0 |
| `staff__3` | 6 |
| `staff__4` | 3 |
| `staff__5` | 0 |
| `staff__6` | 5 |

### Minimum workforce

```text
25 drivers
```

Therefore, the weekly demand can be covered with a minimum workforce of **25 drivers**, given the 6-days-on / 1-day-off scheduling rule.

## Why This Matters in Supply Chain Operations

Workforce scheduling directly affects transportation capacity, service levels, labor costs, and fulfillment reliability. Hiring too few drivers creates capacity shortages; hiring too many increases operating costs.

Optimization provides a systematic way to balance these competing objectives and can be extended to include:

- overtime costs;
- different driver wages;
- multiple shifts;
- maximum weekly hours;
- vacations and absences;
- vehicle availability;
- warehouse staffing;
- delivery time windows;
- skill requirements;
- demand uncertainty.

## Repository Structure

```text
scheduling-supply-chain-analytics-in-python/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── scheduling-supply-chain-analytics-in-python.ipynb
├── assets/
│   └── README.md
└── data/
    └── README.md
```

## Running the Project

Clone the repository and install the dependency:

```bash
pip install -r requirements.txt
```

Then open:

```text
notebooks/scheduling-supply-chain-analytics-in-python.ipynb
```

The notebook builds the PuLP optimization model, solves it, prints the solver status, reports the optimal schedule variables, and returns the minimum required workforce.

## Reproducibility Note

The original notebook contains an old Kaggle-era command that installs PuLP inside the notebook:

```python
!pip install pulp
```

For a normal local environment, installing dependencies once through `requirements.txt` is preferred.

## Key Takeaway

This small optimization model illustrates an important supply-chain analytics principle: operational decisions can often be expressed as mathematical optimization problems rather than handled through manual scheduling rules.

For the stated demand and work-cycle constraints, **25 drivers is the minimum feasible workforce**.

## Possible Extensions

A production-grade version could introduce shift-specific costs, overtime, employee preferences, weekend premiums, stochastic demand, multi-depot scheduling, and scenario analysis. Those additions would turn the model into a richer workforce-planning decision-support system.
