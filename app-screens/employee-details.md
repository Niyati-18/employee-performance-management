
# Employee Details Screen

## 1. Overview

The Employee Details screen displays complete information about an employee selected from the Employee List screen.

It also provides a summary of the employee's attendance, performance, and goals.

## 2. Screen Name

`Employee Details`

## 3. Purpose

The purpose of this screen is to provide a centralized view of an individual employee's information and related records.

## 4. Data Sources

This screen uses all four SharePoint lists:

- PeoplePulse
- AttendanceLog
- PerformanceInsights
- GrowthTracker

## 5. Employee Identification

The selected employee should be identified using `EmployeeID`.

The selected employee's EmployeeID will be used to retrieve related records from the other three SharePoint lists.

No SharePoint Lookup columns are required.

## 6. Layout Structure

The screen should contain:

1. Header
2. Sidebar Navigation
3. Employee Profile Section
4. Employment Information
5. Attendance Summary
6. Performance Summary
7. Goal Summary
8. Back Navigation

## 7. Employee Profile Section

Display the following information:

| Information | SharePoint Field |
|---|---|
| Employee Name | Title |
| Employee ID | EmployeeID |
| Email | Email |
| Designation | Designation |
| Department | Department |
| Employment Status | EmploymentStatus |

The employee's name should be displayed prominently.

## 8. Employment Information

Display:

- Manager Email
- Joining Date
- Department
- Designation
- Employment Status

Use the PeoplePulse list.

## 9. Attendance Summary

Display attendance records belonging to the selected employee.

Data source: `AttendanceLog`

Fields:
- AttendanceDate
- AttendanceStatus
- CheckIn
- CheckOut
- Remarks

Recommended summary information:
- Total attendance records
- Present records
- Absent records
- Leave records

The records should be filtered using the selected EmployeeID.

## 10. Performance Summary

Display the selected employee's performance information.

Data source: `PerformanceInsights`

Fields:
- ReviewDate
- OverallScore
- PerformanceRating

Recommended elements:
- Overall performance score
- Performance rating
- Review date
- Score visualization

## 11. Goal Summary

Display the selected employee's goals.

Data source: `GrowthTracker`

Fields:
- Title
- DueDate
- GoalStatus
- Progress

Recommended elements:
- Goal title
- Due date
- Goal status
- Progress percentage
- Progress bar

## 12. Navigation

Provide:

- Back to Employee List
- Dashboard
- Attendance
- Performance Reviews
- Employee Goals

The selected employee's information should remain consistent when navigating to related sections.

## 13. Power Fx Requirements

Use Power Fx formulas to:

- Store the selected employee record.
- Display employee information dynamically.
- Filter attendance records by EmployeeID.
- Filter performance records by EmployeeID.
- Filter goal records by EmployeeID.
- Calculate relevant employee summaries.
- Navigate between screens.

Use the actual SharePoint field names and handle blank values safely.

## 14. Expected Result

The final screen should provide a complete employee profile with related attendance, performance, and goal information in one organized view.
