# ProjectIQ 360 – Project Management Analytics Dashboard

**See Every Project. Understand Every Metric.**

ProjectIQ 360 is an interactive Business Intelligence dashboard developed using Microsoft Power BI to analyze project portfolio performance, monitor task execution, track project budgets, and evaluate milestone progress.

The dashboard transforms structured project-management data into meaningful visual insights, helping stakeholders understand project health, monitor operational performance, and make data-driven decisions.

---

## 📌 Project Overview

Managing multiple projects requires continuous monitoring of project progress, task completion, resource utilization, budgets, schedules, and milestone delivery.

ProjectIQ 360 provides an interactive reporting experience through dedicated dashboard pages for project and task analysis.

The report combines data modeling, Power Query transformations, DAX calculations, and interactive visualizations to present important operational metrics in a centralized interface.

## 🎯 Project Objectives

- Monitor the overall project portfolio and project status distribution.
- Compare planned project budgets with actual costs.
- Track project completion percentages.
- Analyze task completion, pending tasks, and overdue activities.
- Evaluate task priorities and workload distribution.
- Compare estimated working hours with actual working hours.
- Monitor project timelines and milestone achievement.
- Develop reusable DAX measures for consistent business calculations.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data inspection and transformation |
| DAX | Measures, KPIs, and analytical calculations |
| Microsoft Excel | Source dataset |
| Data Modeling | Relationships between business tables |

## 📂 Dataset Overview

**Source File:** `TechCorp_PowerBI_Dataset.xlsx`

The project uses a structured project-management dataset containing the following business tables:

| Table | Description |
|---|---|
| `Employees` | Employee information and employment details |
| `Projects` | Project details, budgets, costs, dates, and status |
| `Project_Assignments` | Employee-to-project assignment information |
| `Tasks` | Task details, assigned employees, priorities, statuses, and working hours |
| `Performance_Reviews` | Employee performance review information |
| `Milestones` | Project milestone dates and achievement statuses |

### Data Modeling

Relationships between the relevant tables enable cross-table analysis and interactive filtering.

Key model relationships include:

- `Employees[EmployeeID]` → `Project_Assignments[EmployeeID]`
- `Projects[ProjectID]` → `Project_Assignments[ProjectID]`
- `Projects[ProjectID]` → `Tasks[ProjectID]`
- `Employees[EmployeeID]` → `Tasks[AssignedTo]`
- `Employees[EmployeeID]` → `Performance_Reviews[EmployeeID]`
- `Projects[ProjectID]` → `Milestones[ProjectID]`

---

## 📊 Dashboard Pages & Visualizations

The Power BI report contains three pages:

### 1. Home

The landing page provides the main navigation experience for the report.

- Dashboard navigation.
- Centralized report entry point.
- Consistent dark-themed visual design.

### 2. Tasks – Task Performance Analysis

This page focuses on task execution, task priorities, workload, and operational efficiency.

**Key KPIs:**
- Total Tasks
- Completed Tasks
- To Do Tasks
- In Progress Tasks
- In Review Tasks
- Critical Tasks
- High Priority Tasks
- Medium Priority Tasks
- Low Priority Tasks

**Key Visualizations:**

| Visualization | Business Purpose |
|---|---|
| Task KPI Cards | Monitor important task metrics |
| Task Status Indicators | Understand task execution status |
| Priority Analysis | Analyze tasks by priority level |
| Task Details Table | Review task names, assignees, due dates, hours, and status |
| Estimated vs Actual Hours | Compare planned and actual effort |
| Average Hours Indicators | Evaluate average estimated and actual working hours |
| On-Time Task % | Monitor task delivery performance |
| Overdue Task Indicators | Identify delayed task activities |

The task details table also uses custom SVG-based status and priority badges for improved readability.

### 3. Projects – Project Portfolio Analysis

This page provides a portfolio-level view of project performance, financials, completion, timelines, and milestones.

**Key Visualizations:**

| Visualization | Business Purpose |
|---|---|
| Project Portfolio by Status | Understand project distribution across statuses |
| Project Budget vs Actual Cost | Compare allocated budgets with actual project costs |
| Project Completion Progress | Compare project completion percentages |
| Project Timeline & Schedule Tracking | Monitor planned project schedules and progress using a Gantt-style chart |
| Milestone Achievement by Project | Analyze achieved, delayed, pending, and cancelled milestones |

These visuals help identify project progress, budget differences, scheduling information, and milestone delivery performance.

---

## 🧮 DAX Measure Library

The project includes a centralized `_Measures` table and a reusable DAX measure library.

Measures are organized into business categories to support consistent calculations across the report.

| Category | Example Measures |
|---|---|
| Employee Measures | Total Employees, Active Employees, Inactive Employees, Employee Attrition % |
| Project Measures | Total Projects, Completed Projects, In Progress Projects, Total Budget, Actual Cost |
| Task Measures | Total Tasks, Completed Tasks, Pending Tasks, Overdue Tasks, Critical Tasks |
| Assignment Measures | Total Assignments, Employee Utilization, Project Assignments |
| Performance Measures | Total Performance Reviews, Average Review Score |
| Milestone Measures | Total Milestones, Achieved Milestones, Delayed Milestones |
| Executive KPIs | Project Completion %, Task Completion %, Budget Utilization |
| Time Intelligence | Previous Month Values, Monthly Trends, Month-over-Month Growth |

### Example DAX Measures

**Total Projects**
```dax
Total Projects =
    DISTINCTCOUNT(Projects[ProjectID])
```

**Total Budget**
```dax
Total Budget =
    SUM(Projects[Budget])
```

**Actual Cost**
```dax
Actual Cost =
    SUM(Projects[ActualCost])
```

**Project Completion %**
```dax
Project Completion % =
    AVERAGE(Projects[CompletionPct]) / 100
```

Format this measure as a percentage in Power BI.

**Total Tasks**
```dax
Total Tasks =
    DISTINCTCOUNT(Tasks[TaskID])
```

**Completed Tasks**
```dax
Completed Tasks =
    CALCULATE(
        [Total Tasks],
        Tasks[Status] = "Completed"
    )
```

**Total Milestones**
```dax
Total Milestones =
    DISTINCTCOUNT(Milestones[MilestoneID])
```

The measure library is designed to promote reusability, consistency, and maintainability across the report.

---

## 💡 Business Questions Answered

ProjectIQ 360 helps explore questions such as:

**Project Analysis**
- How are projects distributed across different statuses?
- Which projects have the highest actual costs?
- How do actual project costs compare with allocated budgets?
- Which projects have the highest or lowest completion percentages?
- What are the planned project timelines?
- Which projects have delayed or pending milestones?

**Task Analysis**
- How many tasks are completed, pending, or under review?
- How are tasks distributed across priority levels?
- Which tasks are overdue?
- How do estimated hours compare with actual hours?
- What percentage of completed tasks were delivered on time?
- Which employees are assigned to individual tasks?

---

## 🎨 Dashboard Design

The report uses a consistent dark-themed design with a modern visual style.

**Design elements include:**
- Dark background and structured dashboard sections.
- Lime-green accent color for important metrics and highlights.
- Consistent KPI card formatting.
- Custom SVG-based status and priority badges.
- Interactive page navigation.
- Organized chart layouts and visual hierarchy.

---

## 🔍 Data Notes & Considerations

- `Projects[CompletionPct]` is stored on a 0–100 scale in the source dataset. Divide by 100 when creating a measure formatted as a percentage.
- Some project records may have blank actual end dates. Planned dates should be used for planned timeline analysis.
- Some milestones marked `Achieved` may have blank actual dates. Use the milestone status field to analyze achievement.
- The dashboard uses a sample project-management dataset. Findings describe the records in the workbook and should not be interpreted as live organizational data.

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `ProjectIQ_360_Dashboard_Bi_Project.pbix` in Microsoft Power BI Desktop.
3. If prompted, update the source path to `TechCorp_PowerBI_Dataset.xlsx`.
4. Refresh the dataset.
5. Navigate between the Home, Tasks, and Projects pages.
6. Use available filters and interactive visuals to explore the data.

---

## 📁 Repository Structure

```text
ProjectIQ-360/
│
├── README.md
│
├── ProjectIQ_360_Dashboard_Bi_Project.pbix
│
├── TechCorp_PowerBI_Dataset.xlsx
│
└── Screenshots/
    ├── home.png
    ├── tasks-dashboard.png
    └── projects-dashboard.png
```

*Include only files and screenshots that are actually uploaded to the repository.*

---

## 👨‍💻 Author

**Mahesh Phalke**

- GitHub: [@phalkemm159](https://github.com/phalkemm159)
- Portfolio: [Mahesh Phalke](https://mahesh-phalke-portfolio-minimist.vercel.app/)

---

**ProjectIQ 360** is a hands-on Business Intelligence project demonstrating practical skills in data preparation, data modeling, DAX measure development, KPI analysis, and interactive dashboard development using Microsoft Power BI.
