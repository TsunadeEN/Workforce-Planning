# Workforce Planning & Resource Optimisation

## Project Overview

This project explores a quantitative approach to workforce planning using Python and Integer Linear Programming (ILP). It applies mathematical optimisation to determine staffing requirements, allocate weekly shifts and balance operational demand with workforce availability.

The model demonstrates how prescriptive analytics can support workforce management, resource planning and operational decision-making while accounting for practical business constraints.

## Business Problem

Organisations frequently experience fluctuations in workload, creating challenges in maintaining appropriate staffing levels. Overstaffing increases operational expenditure, while understaffing can reduce productivity and service quality.

This project addresses the challenge of determining an efficient workforce allocation strategy that satisfies daily operational requirements without unnecessary staffing.

## Project Objectives

- Minimise overall workforce requirements.
- Allocate employees across weekly shift patterns.
- Ensure adequate staffing coverage against daily demand.
- Identify excess workforce capacity.
- Support evidence-based resource planning.
- Provide insights into potential labour cost efficiencies.

## Key Features

- Integer Linear Programming optimisation model
- Seven-day workforce capacity planning
- Constraint-based shift allocation
- Staffing demand and supply analysis
- Workforce surplus identification
- Data visualisation and operational reporting
- Reproducible Python implementation

## Technical Stack

| Technology | Application |
|---|---|
| Python | Data processing and model implementation |
| Pandas | Data manipulation and workforce analysis |
| PuLP | Mathematical optimisation |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Exploratory analysis and model development |
| UV | Dependency and environment management |

## Methodology

### 1. Workforce Demand Analysis

Daily staffing requirements are defined using operational workload assumptions to establish the minimum workforce needed throughout the week.

### 2. Mathematical Model Development

An Integer Linear Programming model is used to minimise the total headcount required across available shift patterns.

### 3. Business Constraints

The model incorporates the following scheduling assumptions:

- Daily staffing allocation must satisfy operational demand.
- Employees work five consecutive days.
- Employees receive two consecutive rest days.
- Workforce allocations must be non-negative integers.

### 4. Optimisation and Resource Allocation

The optimisation solver determines the number of employees assigned to each shift pattern while satisfying the defined constraints.

### 5. Performance Analysis

Model outputs are evaluated through daily workforce coverage, staffing surpluses and graphical comparisons of required and allocated resources.

## Sample Workforce Demand

| Day | Required Staff |
|---|---:|
| Monday | 31 |
| Tuesday | 45 |
| Wednesday | 40 |
| Thursday | 40 |
| Friday | 48 |
| Saturday | 30 |
| Sunday | 25 |

## Baseline Model Results

The original case study demonstrates that the example weekly staffing requirements can be satisfied with 53 workers under the specified scheduling constraints.

The optimisation outputs include:

- Total workforce requirement
- Weekly shift allocation matrix
- Daily staffing coverage
- Excess workforce capacity
- Demand versus supply visualisation

These outputs provide a foundation for evaluating resource utilisation and identifying potential operational efficiencies.

## Business Applications

The methodology can be adapted to workforce planning challenges across:

- Banking and financial services operations
- Retail and customer service
- Healthcare administration
- Logistics and supply chain management
- Contact centre operations
- Manufacturing and service delivery

## Repository Structure

| File | Description |
|---|---|
| workforce_planning.py | Workforce optimisation implementation |
| Linear Optimization Examples.ipynb | Analytical notebook |
| requirements.txt | Python dependencies |
| pyproject.toml | Project configuration |
| uv.lock | Dependency lock file |
| README.md | Project documentation |

## Installation and Execution

Install the required dependencies:

`pip install -r requirements.txt`

Execute the optimisation model:

`python workforce_planning.py`

Alternatively, using UV:

`uv sync`

`uv run python workforce_planning.py`

The Python script generates workforce allocation results and a staffing comparison chart.

## Future Enhancements

- Workforce demand forecasting
- Salary and labour expenditure modelling
- Workforce budgeting and financial planning
- What-if scenario and sensitivity analysis
- Overtime and absenteeism modelling
- Employee skill-based resource allocation
- Interactive Power BI dashboards
- Integration with enterprise workforce management systems

## Skills Demonstrated by the Project

Business Analytics | Workforce Planning | Mathematical Optimisation | Resource Allocation | Capacity Planning | Python | Operational Analytics | Prescriptive Analytics | Data Visualisation | Decision Support

## References and Attribution

The baseline implementation is based on Samir Saci's workforce planning case study.

Original repository: https://github.com/samirsaci/workforce-planning

Original methodology: https://www.samirsaci.com/optimize-workforce-planning-using-linear-programming-with-python/

This repository documents the baseline methodology and provides a foundation for further portfolio development. Original code and methodology remain attributed to their respective author.
