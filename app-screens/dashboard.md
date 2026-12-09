
# Dashboard Screen

## 1. Overview

The Dashboard is the main screen of the Employee Performance Management System.

It provides a quick overview of employee information, attendance, performance, and goal progress using data from the four connected SharePoint lists.

## 2. Screen Name

`Dashboard`

## 3. Purpose

The Dashboard should help users understand the overall workforce situation without opening each individual section.

It should display important statistics, charts, and summaries in an organized layout.

## 4. Layout Structure

The screen should contain the following sections:

1. Header
2. Sidebar Navigation
3. KPI Cards
4. Department Distribution
5. Attendance Overview
6. Performance Overview
7. Goal Progress Overview

## 5. Header

The header should contain:

- Application name: Employee Performance Management
- Screen title: Dashboard
- Short welcome message
- Refresh option

## 6. KPI Cards

Display four main KPI cards.

| KPI Card | SharePoint List | Calculation |
|---|---|---|
| Total Employees | PeoplePulse | Count of employee records |
| Active Employees | PeoplePulse | Count where EmploymentStatus is Active |
| Employees on Leave | PeoplePulse | Count where EmploymentStatus is On Leave |
| Average Performance Score | PerformanceInsights | Average of OverallScore |

Each card should contain:
- Metric title
- Calculated value
- Relevant icon
- Consistent card design

## 7. Department Distribution

Display a chart showing the number of employees in each department.

Data source: `PeoplePulse`

Department categories:
- IT
- HR
- Finance
- Marketing

Recommended chart: Column chart or doughnut chart.

## 8. Attendance Overview

Display the distribution of attendance statuses.

Data source: `AttendanceLog`

Attendance categories:
- Present
- Absent
- Half Day
- Work From Home
- Leave

Recommended chart: Doughnut chart or column chart.

The chart should use AttendanceStatus values from the connected SharePoint list.

## 9. Performance Overview

Display employee performance information.

Data source: `PerformanceInsights`

Performance categories:
- Excellent
- Good
- Average
- Needs Improvement

Recommended visualizations:
- Performance rating distribution
- Employee overall score comparison

Use OverallScore and PerformanceRating fields.

## 10. Goal Progress Overview

Display the progress of employee goals.

Data source: `GrowthTracker`

Goal status categories:
- Not Started
- In Progress
- Completed
- Overdue

Recommended visualizations:
- Goal status distribution
- Average goal progress
- Progress indicators

Use GoalStatus and Progress fields.

## 11. Navigation

The sidebar should provide access to:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

The Dashboard navigation item should appear selected when this screen is open.

## 12. SharePoint Data Sources

The Dashboard uses all four connected SharePoint lists:

1. PeoplePulse
2. AttendanceLog
3. PerformanceInsights
4. GrowthTracker

All metrics and charts must use live SharePoint data.

## 13. Power Fx Requirements

Use Power Fx formulas to:

- Calculate employee statistics.
- Calculate the average performance score.
- Group employees by department.
- Summarize attendance statuses.
- Summarize performance ratings.
- Calculate goal progress.
- Refresh SharePoint data when required.

Use delegation-friendly formulas wherever possible.

Handle empty lists and blank values safely.

## 14. Expected Result

The final Dashboard should provide a clean, professional overview of employee management.

Users should be able to understand employee statistics, attendance, performance, and goal progress from one screen.
