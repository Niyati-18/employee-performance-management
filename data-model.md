
# Employee Performance Management – Data Model

## 1. Overview

This document describes the actual SharePoint data structure used in the Employee Performance Management application.

The application uses four SharePoint lists:

1. PeoplePulse
2. AttendanceLog
3. PerformanceInsights
4. GrowthTracker

The exact column names, data types, choice values, and sample records are documented in the CSV files inside the `sharepoint-data/` folder.

AI tools must refer to these CSV files before generating Power Apps formulas, galleries, filters, dashboards, or other application features.

## 2. SharePoint Data Sources

### 2.1 PeoplePulse

**Purpose:** Stores employee information.

**CSV Reference:** `sharepoint-data/PeoplePulse.csv`

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Employee full name |
| EmployeeID | Single line of text | Unique employee identifier |
| Email | Single line of text | Employee email address |
| Department | Choice | Employee department |
| Designation | Single line of text | Employee job designation |
| ManagerEmail | Single line of text | Reporting manager's email |
| JoiningDate | Date and Time (Date only) | Employee joining date |
| EmploymentStatus | Choice | Current employment status |

**Department choices:**
- IT
- HR
- Finance
- Marketing

**EmploymentStatus choices:**
- Active
- Inactive
- On Leave

**Total sample records:** 10 employees.

### 2.2 AttendanceLog

**Purpose:** Stores employee attendance information.

**CSV Reference:** `sharepoint-data/AttendanceLog.csv`

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Employee full name |
| EmployeeID | Single line of text | Employee identifier |
| AttendanceDate | Date and Time (Date only) | Attendance date |
| AttendanceStatus | Choice | Daily attendance status |
| CheckIn | Date and Time | Employee check-in date and time |
| CheckOut | Date and Time | Employee check-out date and time |
| Remarks | Multiple lines of text | Attendance notes |

**AttendanceStatus choices:**
- Present
- Absent
- Half Day
- Work From Home
- Leave

**Important rules:**
- Employees who are Absent or on Leave may have blank CheckIn and CheckOut values.
- Do not generate artificial check-in or check-out times for missing values.
- AttendanceDate and EmployeeID should be used when identifying attendance records.

**Total sample records:** 10 attendance records.

### 2.3 PerformanceInsights

**Purpose:** Stores employee performance review information.

**CSV Reference:** `sharepoint-data/PerformanceInsights.csv`

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Employee full name |
| EmployeeID | Single line of text | Employee identifier |
| ReviewDate | Date and Time (Date only) | Performance review date |
| OverallScore | Number | Overall performance score |
| PerformanceRating | Choice | Performance rating |

**PerformanceRating choices:**
- Excellent
- Good
- Average
- Needs Improvement

**OverallScore:** Numeric score from 1 to 100.

**Total sample records:** 10 performance review records.

### 2.4 GrowthTracker

**Purpose:** Stores employee goals and progress information.

**CSV Reference:** `sharepoint-data/GrowthTracker.csv`

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Goal title |
| EmployeeID | Single line of text | Employee identifier |
| DueDate | Date and Time (Date only) | Goal completion deadline |
| GoalStatus | Choice | Current goal status |
| Progress | Number | Goal completion percentage |

**GoalStatus choices:**
- Not Started
- In Progress
- Completed
- Overdue

**Progress:** Numeric value from 0 to 100.

**Total sample records:** 10 employee goal records.

## 3. Relationships Between SharePoint Lists

The four SharePoint lists are connected logically using the `EmployeeID` column.

| Main List | Related List | Relationship |
|---|---|---|
| PeoplePulse | AttendanceLog | EmployeeID |
| PeoplePulse | PerformanceInsights | EmployeeID |
| PeoplePulse | GrowthTracker | EmployeeID |

For example, employee `EMP001` can have related records in all three other lists.

**Important:** These are logical relationships using matching EmployeeID values. They do not require SharePoint Lookup columns.

Use EmployeeID rather than employee names when matching records across lists.

## 4. Dashboard Data Mapping

The application dashboard can use the following data:

| Dashboard Component | SharePoint Data Source |
|---|---|
| Total Employees | PeoplePulse |
| Active Employees | PeoplePulse |
| Employees On Leave | PeoplePulse |
| Department Distribution | PeoplePulse |
| Attendance Summary | AttendanceLog |
| Attendance Status Distribution | AttendanceLog |
| Average Performance Score | PerformanceInsights |
| Performance Rating Distribution | PerformanceInsights |
| Total Goals | GrowthTracker |
| Completed Goals | GrowthTracker |
| Goals In Progress | GrowthTracker |
| Goal Progress | GrowthTracker |

Dashboard calculations must use the actual SharePoint column names and appropriate filters.

## 5. Data Handling Rules

1. Use the exact SharePoint list names and column names documented here.
2. Do not create imaginary columns or change existing column names.
3. Use EmployeeID to connect employee records across lists.
4. Respect SharePoint Choice column values.
5. Handle blank CheckIn and CheckOut values safely.
6. Handle dates and date-time fields using their correct data types.
7. Keep Progress and OverallScore as numeric values.
8. Do not treat CSV files as live SharePoint connections.
9. The CSV files are reference copies of the SharePoint data for AI understanding.
10. Power Apps must connect directly to the actual SharePoint lists to read and update live records.

## 6. Repository Data References

The following files contain the reference records:

```text
sharepoint-data/
├── PeoplePulse.csv
├── AttendanceLog.csv
├── PerformanceInsights.csv
└── GrowthTracker.csv
```

Whenever an AI tool generates application functionality, it must consult the relevant CSV file and this data model to maintain consistency with the actual SharePoint structure.

## 7. Important Note

The records in the CSV files are reference data. They do not automatically synchronize with SharePoint.

Any live data retrieval, modification, creation, or deletion must happen through the connected SharePoint data sources in Microsoft Power Apps.
