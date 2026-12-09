
# Employee Performance Management – Data Model

## 1. Overview

The Employee Performance Management application uses four Microsoft SharePoint lists as its primary data sources.

The four lists are:

1. PeoplePulse – Employee Records
2. AttendanceLog – Attendance Records
3. PerformanceInsights – Performance Reviews
4. GrowthTracker – Employee Goals

All four lists are logically connected using EmployeeID.

---

## 2. SharePoint List: PeoplePulse

### Purpose
Stores employee personal, professional, and employment information.

### Columns

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Employee full name |
| EmployeeID | Single line of text | Unique employee ID |
| Email | Single line of text | Employee email address |
| Department | Choice | Employee department |
| Designation | Single line of text | Employee job designation |
| ManagerEmail | Single line of text | Reporting manager email |
| JoiningDate | Date and Time | Employee joining date, displayed as date only |
| EmploymentStatus | Choice | Current employment status |

### Department Choices
- IT
- HR
- Finance
- Marketing

### Employment Status Choices
- Active
- Inactive
- On Leave

### Employee ID Format
EMP001 to EMP010

---

## 3. SharePoint List: AttendanceLog

### Purpose
Stores daily attendance information for employees.

### Columns

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Employee full name |
| EmployeeID | Single line of text | Employee ID |
| AttendanceDate | Date and Time | Attendance date, displayed as date only |
| AttendanceStatus | Choice | Daily attendance status |
| CheckIn | Date and Time | Employee check-in date and time |
| CheckOut | Date and Time | Employee check-out date and time |
| Remarks | Multiple lines of text | Additional attendance information |

### Attendance Status Choices
- Present
- Absent
- Half Day
- Work From Home
- Leave

### Important Rules
- Attendance records are associated with employees through EmployeeID.
- CheckIn and CheckOut store date and time values.
- Absent and Leave records may have empty CheckIn and CheckOut values.
- AttendanceDate is displayed as date only.

---

## 4. SharePoint List: PerformanceInsights

### Purpose
Stores employee performance review information and evaluation scores.

### Columns

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Employee full name |
| EmployeeID | Single line of text | Employee ID |
| ReviewDate | Date and Time | Performance review date, displayed as date only |
| OverallScore | Number | Overall performance score |
| PerformanceRating | Choice | Employee performance rating |

### Performance Rating Choices
- Excellent
- Good
- Average
- Needs Improvement

### Score Range
1 to 100

### Important Rules
- OverallScore is a numeric column.
- PerformanceRating is a SharePoint Choice column.
- Performance records are associated with employees using EmployeeID.
- Scores are used for performance summaries and charts.

---

## 5. SharePoint List: GrowthTracker

### Purpose
Stores employee goals, deadlines, completion status, and progress.

### Columns

| Column Name | Data Type | Description |
|---|---|---|
| Title | Single line of text | Goal title |
| EmployeeID | Single line of text | Employee ID |
| DueDate | Date and Time | Goal deadline, displayed as date only |
| GoalStatus | Choice | Current goal status |
| Progress | Number | Goal completion percentage |

### Goal Status Choices
- Not Started
- In Progress
- Completed
- Overdue

### Progress Range
0 to 100

### Important Rules
- Progress is stored as a number.
- GoalStatus is a SharePoint Choice column.
- Each goal is associated with an employee using EmployeeID.
- Completed goals normally have 100% progress.

---

## 6. Relationships Between SharePoint Lists

The lists are logically connected through EmployeeID.

### Relationship Structure

PeoplePulse.EmployeeID
    |
    |---- AttendanceLog.EmployeeID
    |
    |---- PerformanceInsights.EmployeeID
    |
    |---- GrowthTracker.EmployeeID

### Relationship Explanation

PeoplePulse is the main employee information list.

AttendanceLog stores attendance records for employees.

PerformanceInsights stores performance review records for employees.

GrowthTracker stores goals assigned to employees.

EmployeeID is used to identify the same employee across all four lists.

IMPORTANT:
These are logical relationships. They are not SharePoint Lookup columns. Use EmployeeID for filtering and matching records.

---

## 7. Power Apps Data Source Mapping

Use these exact SharePoint list names when connecting data sources in Power Apps.

| SharePoint List | Power Apps Data Source |
|---|---|
| PeoplePulse | PeoplePulse |
| AttendanceLog | AttendanceLog |
| PerformanceInsights | PerformanceInsights |
| GrowthTracker | GrowthTracker |

### Choice Column Handling

The following columns are SharePoint Choice columns:

- PeoplePulse.Department
- PeoplePulse.EmploymentStatus
- AttendanceLog.AttendanceStatus
- PerformanceInsights.PerformanceRating
- GrowthTracker.GoalStatus

Use the appropriate Choice value when displaying or comparing these fields in Power Fx.

Example:

```powerfx
ThisItem.Department.Value
```

### Number Columns

- PerformanceInsights.OverallScore
- GrowthTracker.Progress

These columns contain numeric values.

### Date and Time Columns

- PeoplePulse.JoiningDate
- AttendanceLog.AttendanceDate
- AttendanceLog.CheckIn
- AttendanceLog.CheckOut
- PerformanceInsights.ReviewDate
- GrowthTracker.DueDate

Check the actual date and time settings when creating formulas.

---

## 8. Dashboard Data Mapping

The Dashboard uses information from all four lists.

| Dashboard Component | Data Source |
|---|---|
| Total Employees | PeoplePulse |
| Active Employees | PeoplePulse |
| Department Distribution | PeoplePulse |
| Present Today | AttendanceLog |
| Attendance Summary | AttendanceLog |
| Average Performance Score | PerformanceInsights |
| Performance Rating Distribution | PerformanceInsights |
| Total Goals | GrowthTracker |
| Completed Goals | GrowthTracker |
| Goal Progress | GrowthTracker |

---

## 9. Data Integrity Rules

1. Use EMP001 to EMP010 for the existing employee records.
2. Keep EmployeeID consistent across all related lists.
3. Do not change the actual SharePoint list names.
4. Do not rename existing SharePoint columns.
5. Do not treat Choice columns as plain text without checking their structure.
6. Do not treat Number columns as text.
7. Do not assume that every employee has an attendance, review, or goal record.
8. Handle empty and missing values appropriately.
9. Do not invent additional SharePoint fields.
10. Verify data types before generating Power Fx formulas.

---

## 10. Development Notes

This data model is the central reference for the Employee Performance Management application.

Before generating screens, formulas, charts, or YAML:

- Read this file.
- Check the exact SharePoint list names.
- Check the exact column names.
- Verify the column data types.
- Follow the EmployeeID relationships.
- Use the correct data source for each screen.

All application components must follow this data model.
