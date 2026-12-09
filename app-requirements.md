
# Employee Performance Management System

## 1. Project Overview

The Employee Performance Management System is a Microsoft Power Apps Canvas Application designed to manage employee information, attendance, performance reviews, and employee goals.

The application uses SharePoint as its data source and provides a centralized interface for viewing and managing employee-related information.

## 2. Project Objectives

- Maintain employee information in one place.
- Track daily employee attendance.
- Monitor employee performance and review scores.
- Manage employee goals and progress.
- Display important employee statistics through a dashboard.
- Provide easy navigation between different application screens.

## 3. Technologies Used

- Microsoft Power Apps Canvas App
- Microsoft SharePoint Lists
- Power Fx
- GitHub
- CSV for sample data reference
- YAML for reusable control templates

## 4. SharePoint Data Sources

The application uses exactly four SharePoint lists.

### 4.1 PeoplePulse

Stores employee information.

| Column | Data Type |
|---|---|
| Title | Single line of text |
| EmployeeID | Single line of text |
| Email | Single line of text |
| Department | Choice |
| Designation | Single line of text |
| ManagerEmail | Single line of text |
| JoiningDate | Date and Time |
| EmploymentStatus | Choice |

Department choices: IT, HR, Finance, Marketing.

EmploymentStatus choices: Active, Inactive, On Leave.

### 4.2 AttendanceLog

Stores employee attendance records.

| Column | Data Type |
|---|---|
| Title | Single line of text |
| EmployeeID | Single line of text |
| AttendanceDate | Date and Time |
| AttendanceStatus | Choice |
| CheckIn | Date and Time |
| CheckOut | Date and Time |
| Remarks | Multiple lines of text |

AttendanceStatus choices: Present, Absent, Half Day, Work From Home, Leave.

### 4.3 PerformanceInsights

Stores employee performance review information.

| Column | Data Type |
|---|---|
| Title | Single line of text |
| EmployeeID | Single line of text |
| ReviewDate | Date and Time |
| OverallScore | Number |
| PerformanceRating | Choice |

PerformanceRating choices: Excellent, Good, Average, Needs Improvement.

### 4.4 GrowthTracker

Stores employee goals and progress.

| Column | Data Type |
|---|---|
| Title | Single line of text |
| EmployeeID | Single line of text |
| DueDate | Date and Time |
| GoalStatus | Choice |
| Progress | Number |

GoalStatus choices: Not Started, In Progress, Completed, Overdue.

## 5. Employee Identification and Relationships

EmployeeID is used to connect related records across all four SharePoint lists.

For example, EMP001 identifies the same employee in PeoplePulse, AttendanceLog, PerformanceInsights, and GrowthTracker.

The lists use EmployeeID for logical relationships. No SharePoint Lookup columns are required.

## 6. Application Screens

The application contains six main screens.

### 6.1 Dashboard

Displays an overview of employee information and organizational statistics.

Features:
- Total employees
- Active employees
- Employees on leave
- Attendance overview
- Average performance score
- Department-wise employee distribution
- Employee goal progress

### 6.2 Employee List

Displays employee records from PeoplePulse.

Features:
- View all employees
- Search employees by name or EmployeeID
- Filter by department
- Filter by employment status
- Select an employee to view details

### 6.3 Employee Details

Displays detailed information about a selected employee.

Features:
- Employee name and ID
- Email and designation
- Department
- Manager email
- Joining date
- Employment status
- Related attendance, performance, and goal information

### 6.4 Attendance

Displays attendance information from AttendanceLog.

Features:
- View attendance records
- Search by EmployeeID
- Filter by attendance date
- Filter by attendance status
- View check-in and check-out times
- View attendance remarks

### 6.5 Performance Reviews

Displays employee performance information from PerformanceInsights.

Features:
- View performance review records
- Display overall scores
- Display performance ratings
- Search by EmployeeID
- Filter by performance rating
- Compare employee performance

### 6.6 Employee Goals

Displays employee goals from GrowthTracker.

Features:
- View employee goals
- Search by EmployeeID
- Filter by goal status
- Display progress percentage
- View goal due dates
- Track completed and pending goals

## 7. Navigation Requirements

The application should provide simple and consistent navigation.

Users should be able to:
- Navigate between all six screens.
- Return to the dashboard.
- Open employee details from the employee list.
- Navigate between related employee information.
- Identify the currently selected screen.

## 8. Dashboard Analytics

The dashboard should calculate its information using the connected SharePoint lists.

| Dashboard Metric | Data Source |
|---|---|
| Total Employees | PeoplePulse |
| Active Employees | PeoplePulse |
| Employees on Leave | PeoplePulse |
| Department Distribution | PeoplePulse |
| Attendance Overview | AttendanceLog |
| Average Performance Score | PerformanceInsights |
| Goal Completion | GrowthTracker |

All dashboard metrics should be based on actual SharePoint records rather than hardcoded values.

## 9. Search and Filter Requirements

Search and filter functionality should be available wherever relevant.

- Employee List: Search by employee name or EmployeeID.
- Attendance: Filter by date, EmployeeID, and attendance status.
- Performance Reviews: Filter by EmployeeID and performance rating.
- Employee Goals: Filter by EmployeeID and goal status.

Search and filter operations should use the actual SharePoint column names.

## 10. User Interface Requirements

The application should follow a modern enterprise-style design.

Requirements:
- Clean and professional layout.
- Consistent color palette.
- Easy-to-read typography.
- Clear navigation.
- KPI cards on the dashboard.
- Tables or galleries for displaying records.
- Appropriate charts and progress indicators.
- Consistent spacing and alignment.
- Responsive layout where supported.

## 11. Data Management Requirements

- Connect all four SharePoint lists as data sources.
- Use the exact SharePoint column names.
- Use EmployeeID to associate related records.
- Handle blank attendance check-in and check-out values.
- Handle empty search results.
- Refresh data when necessary.
- Avoid hardcoded employee information in application logic.
- Use delegation-friendly Power Fx formulas wherever possible.

## 12. Sample Data

The repository contains CSV files for reference:

- sharepoint-data/PeoplePulse.csv
- sharepoint-data/AttendanceLog.csv
- sharepoint-data/PerformanceInsights.csv
- sharepoint-data/GrowthTracker.csv
- sample-data.csv

These files document sample records and are not live application data sources.

The application must connect directly to SharePoint for live data.

## 13. Development Requirements

Development should follow these stages:

1. Finalize project requirements.
2. Verify SharePoint list structures and records.
3. Connect all four SharePoint lists to Power Apps.
4. Create the six application screens.
5. Build navigation and reusable UI components.
6. Implement search and filter functionality.
7. Add Power Fx formulas.
8. Develop dashboard analytics.
9. Test data retrieval and application functionality.
10. Improve layout and user experience.

## 14. Expected Outcome

The final application should provide a centralized employee management experience where users can view employee information, monitor attendance, review performance, track goals, and understand overall workforce statistics through a professional Power Apps Canvas Application.
