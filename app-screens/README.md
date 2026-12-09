
# Application Screens

This folder contains the documentation for the six screens of the Employee Performance Management System built using Microsoft Power Apps Canvas App.

## Screen List

| No. | Screen | File | Purpose |
|---|---|---|---|
| 1 | Dashboard | dashboard.md | Displays employee statistics and analytics. |
| 2 | Employee List | employee-list.md | Displays and filters employee records. |
| 3 | Employee Details | employee-details.md | Displays detailed information about an employee. |
| 4 | Attendance | attendance.md | Displays and tracks employee attendance. |
| 5 | Performance Reviews | performance-reviews.md | Displays employee performance scores and ratings. |
| 6 | Employee Goals | employee-goals.md | Tracks employee goals and progress. |

## Screen Documentation

Each Markdown file describes the purpose, layout, controls, and functionality of its respective screen.

### 1. Dashboard
Provides an overview of employee statistics, attendance, performance, and goal progress.

### 2. Employee List
Allows users to view, search, and filter employee records.

### 3. Employee Details
Displays employee information and related records using EmployeeID.

### 4. Attendance
Provides access to attendance dates, status, check-in, check-out, and remarks.

### 5. Performance Reviews
Displays review dates, overall scores, and performance ratings.

### 6. Employee Goals
Displays goal titles, due dates, statuses, and progress percentages.

## Common Design Guidelines

All screens should follow these principles:

- Consistent navigation.
- Modern and professional layout.
- Readable typography.
- Reusable UI components.
- Consistent colors and spacing.
- Dynamic data from SharePoint.
- Search and filtering wherever required.

## Data Sources

The screens use the following SharePoint lists:

- PeoplePulse
- AttendanceLog
- PerformanceInsights
- GrowthTracker

EmployeeID is used to associate related employee records across the lists.

## Important Note

These files provide screen-level implementation documentation. They are not imported Power Apps screens. The actual screens and controls must be created inside Power Apps Canvas Studio.
