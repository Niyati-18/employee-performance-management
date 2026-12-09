
# Power Fx Formulas

This folder contains Power Fx formula documentation for the Employee Performance Management System built using Microsoft Power Apps Canvas App.

These formulas help implement navigation, search, filtering, attendance management, performance reviews, and employee goal tracking.

## 1. Formula Files

| File | Purpose |
|---|---|
| navigation.md | Screen navigation and selected employee handling |
| search-filter.md | Employee search and filtering |
| attendance.md | Attendance record filtering and summaries |
| performance-reviews.md | Performance scores, ratings, and summaries |
| employee-goals.md | Goal filtering and progress tracking |

## 2. Main Data Sources

The application uses four SharePoint lists:

- PeoplePulse
- AttendanceLog
- PerformanceInsights
- GrowthTracker

All formulas must use the actual SharePoint list names and column names.

## 3. Employee Identification

Use EmployeeID to associate related records across the four SharePoint lists.

For example, selecting an employee from PeoplePulse should allow the application to retrieve the corresponding attendance, performance, and goal records.

No SharePoint Lookup columns are required.

## 4. Formula Categories

### Navigation
- Navigate between screens.
- Store selected employee information.
- Return to the dashboard.
- Open employee details.

### Search and Filtering
- Search by employee name.
- Search by EmployeeID.
- Filter by department.
- Filter by employment status.
- Combine multiple filters.

### Attendance
- Filter attendance records.
- Display attendance statuses.
- Handle blank check-in and check-out values.
- Calculate attendance summaries.

### Performance Reviews
- Calculate average performance scores.
- Count performance ratings.
- Filter performance records.
- Prepare chart data.

### Employee Goals
- Filter goals by employee.
- Filter goals by status.
- Display progress percentages.
- Calculate goal completion summaries.

## 5. Power Fx Guidelines

- Use exact SharePoint column names.
- Use the correct syntax for SharePoint Choice fields.
- Handle blank values safely.
- Use appropriate date and time formatting.
- Prefer delegation-friendly formulas.
- Avoid unnecessary collections for large SharePoint lists.
- Test formulas in the actual Power Apps environment.
- Use the correct control properties for the selected control type.

## 6. Important Notes

The formulas documented in this folder are implementation references.

They must be checked against the actual SharePoint data types and Power Apps controls before use.

Some operations, such as CountRows, CountIf, and certain filtering expressions, may have delegation limitations with SharePoint.

## 7. Expected Outcome

The formula documentation should provide a consistent reference for implementing the application's functionality using Power Fx.
