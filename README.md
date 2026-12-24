# Project Overview

This project explores how business intelligence can support project portfolio management through centralized performance monitoring, task prioritization, scheduling and resource allocation.
The interactive Power BI report analyzes 46 tasks across 15 projects and 42 assignees, providing management with a consolidated view of project progress and planned workload.

## Business Problem

Project managers need visibility into task completion, planned timelines and resource assignments across multiple concurrent projects.
The objective of this project is to transform raw Excel data into an interactive reporting solution that helps stakeholders identify projects requiring attention and make informed planning decisions.

## Business Questions
- What is the overall project portfolio performance?
- Which projects have the lowest completion levels?
- How many tasks have yet to start?
- Which employees have the greatest planned workload?
- How is planned task duration distributed across projects?
- Are there inconsistencies in project schedules?
- How does duration-weighted progress compare with average task progress?
- 
## Key Performance Indicators
| KPI | Value |
|---|---:|
| Total Projects | 15 |
| Total Tasks | 46 |
| Total Assignees | 42 |
| Completed Tasks | 9 |
| In-Progress Tasks | 15 |
| Not Started Tasks | 22 |
| Average Task Progress | 36.89% |
| Task Completion Rate | 19.57% |
| Total Planned Task Days | 1,218 |## How is planned work distributed?


## Dashboard Overview

### 01 - Executive
<img width="1472" height="895" alt="Project Mangement Page 1" src="https://github.com/user-attachments/assets/333a411c-3379-4347-b96b-c6c58beb44a4" />

Provides a consolidated snapshot of portfolio performance through KPI cards, progress indicators, task status distributions and project-level comparisons.

### 02 - Project Analysis
<img width="1498" height="896" alt="Project Management Page 2" src="https://github.com/user-attachments/assets/60146e86-d12b-4d6f-aa78-b133c2ce5314" />

Compares individual project performance using task completion rates, average progress and duration-weighted progress.

### 03 - Timeline & Scheduling

<img width="1495" height="897" alt="Project Management Page 3" src="https://github.com/user-attachments/assets/999e77ee-4f36-4602-8626-6939251ca9df" />

Provides visibility into planned task timelines, scheduling dependencies where available, and inconsistent dates.

### 04 - Resource Management

<img width="1498" height="896" alt="Project Management Page 4" src="https://github.com/user-attachments/assets/a2ddbc9c-c6dd-4e75-92a0-032cbd70df86" />

Examines assigned task volumes, planned duration and workload distribution across employees.

## Key Findings
- 47.83% of tasks have not started, representing 22 of the 46 recorded tasks.
- Engineering has the lowest average task progress at 6.67%.
- Customer Service and Support have the highest average task progress at 66.67%.
- Unstarted tasks account for 587 planned task days.
- Lead Generation is the longest scheduled task, with a duration of 60 days.
- One task contains an end date earlier than its start date.
  
## Business Recommendations
- Review Engineering, Production and Events to identify potential barriers to progress.
- Investigate the readiness of tasks with substantial planned duration and zero progress.
- Introduce automated date validation during data entry.
- Incorporate employee availability and actual working hours into future resource planning.
- Establish regular progress snapshots to support historical performance reporting.
  
## Tools & Technologies

| Tool | Application |
|---|---|
| Power BI Desktop | Dashboard development |
| Microsoft Excel | Source data |
| Power Query | Data preparation and transformation |
| DAX | KPI calculations and analytical measures |
| GitHub | Documentation and version control |

## Technical Implementation
- Data cleaning and transformation
- Task status classification
- Dynamic KPI calculations
- Duration-weighted progress calculation
- Interactive filtering
- Project performance benchmarking
- Schedule validation
- Resource allocation analysis

## Limitations
The dataset contains planned task durations and recorded progress without actual working hours, budget information or historical progress snapshots.

Consequently, employee productivity, budget performance and historical delivery performance cannot be reliably established from this dataset.

## Dashboard Screenshots

### 01 - Executive Overview
<img width="1164" height="806" alt="Executive Overview" src="https://github.com/user-attachments/assets/4301b8e9-5a02-4146-a956-c17ae80dbe7e" />

### 02 - Project Analytics
<img width="1159" height="806" alt="Project Analytics" src="https://github.com/user-attachments/assets/f5817185-256c-45f4-a2cb-45263704a0cc" />

### 03 - Timeline & Scheduling
<img width="1159" height="807" alt="Resource Management" src="https://github.com/user-attachments/assets/747c8d4d-4963-4090-8e8c-d50b873851c6" />

### 04 - Resource Management
<img width="1164" height="808" alt="Timeline   Scheduling" src="https://github.com/user-attachments/assets/42f02bbb-e76d-4326-bd7e-37101dc0035b" />

### Dashboard PDF
[Project-Management-Analytics.pdf](https://github.com/user-attachments/files/36696210/Project-Management-Analytics.pdf)

## DAX Queries Used

There were several DAX queries used to calculate project status, number of tasks, completion dates, days per task, etc. Here are some of the ones used in the project:

### Task Completion Rate
Completion Rate =
DIVIDE(
    [Completed],
    [Task count],
    0
)

Calculates the percentage of tasks that have reached 100% completion.

### Duration-Weighted Progress
Weighted Progress =
DIVIDE(
    SUMX(
        Tasks,
        Tasks[Progress] * Tasks[Days Required]
    ),
    [Planned days],
    0
)

Gives longer-duration tasks greater influence on overall progress.

### Date Conflict Detection
Date Conflicts =
COUNTROWS(
    FILTER(
        Tasks,
        Tasks[End Date] < Tasks[Start Date]
    )
) + 0

Identifies records containing inconsistent scheduling information.

### Connect with me!!

[LinkedIn](https://www.linkedin.com/in/andre-king-mfa-19b397104)

[GitHub](https://github.com/AKPPD2783)

[Email](mailto:dwayne10000@gmail.com)

---

If you found this project interesting, feel free to explore my other data analytics projects!

