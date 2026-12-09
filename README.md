
# Employee Performance Management System

A modern Employee Performance Management application built using Microsoft Power Apps Canvas Apps and SharePoint Lists.

The application is designed to manage employee information, attendance, performance reviews, and employee goals through a centralized dashboard.

## Project Overview

The Employee Performance Management System provides a centralized platform for managing and monitoring employee-related information.

It uses Microsoft SharePoint as the backend data source and Power Apps Canvas App as the frontend application.

The project also includes reusable Power Fx formulas, YAML control templates, screen documentation, design guidelines, and SharePoint reference data to support application development.

## Technologies Used

- Microsoft Power Apps Canvas Apps
- Microsoft SharePoint
- Power Fx
- YAML
- CSV
- GitHub

## SharePoint Data Sources

The application uses four SharePoint Lists:

| SharePoint List | Purpose |
|---|---|
| PeoplePulse | Employee information |
| AttendanceLog | Employee attendance records |
| PerformanceInsights | Employee performance reviews |
| GrowthTracker | Employee goals and progress |

### PeoplePulse

Stores employee details such as:

- Employee Name
- Employee ID
- Email
- Department
- Designation
- Manager Email
- Joining Date
- Employment Status

### AttendanceLog

Stores employee attendance information such as:

- Employee Name
- Employee ID
- Attendance Date
- Attendance Status
- Check-In
- Check-Out
- Remarks

### PerformanceInsights

Stores employee performance information such as:

- Employee Name
- Employee ID
- Review Date
- Overall Score
- Performance Rating

### GrowthTracker

Stores employee goal information such as:

- Goal Title
- Employee ID
- Due Date
- Goal Status
- Progress

## Application Screens

The application is planned to contain six main screens:

1. **Dashboard** – Displays employee statistics, attendance summaries, performance analytics, and goal progress.
2. **Employee List** – Displays employee records with search and filtering functionality.
3. **Employee Details** – Displays detailed information about a selected employee.
4. **Attendance** – Displays and tracks employee attendance records.
5. **Performance Reviews** – Displays employee performance scores and ratings.
6. **Employee Goals** – Displays employee goals, deadlines, statuses, and progress.

## Key Features

- Centralized employee information management.
- Employee search by name and Employee ID.
- Department-based employee filtering.
- Employment status filtering.
- Attendance monitoring.
- Check-in and check-out information.
- Performance score tracking.
- Performance rating analysis.
- Employee goal tracking.
- Goal progress monitoring.
- Dashboard analytics.
- Consistent navigation between screens.

## Repository Structure

```text
employee-performance-management/
│
├── app-screens/
│   ├── README.md
│   ├── dashboard.md
│   ├── employee-list.md
│   ├── employee-details.md
│   ├── attendance.md
│   ├── performance-reviews.md
│   └── employee-goals.md
│
├── design-previews/
│   └── README.md
│
├── powerfx-formulas/
│   ├── README.md
│   ├── navigation.md
│   ├── search-filter.md
│   ├── attendance.md
│   ├── performance-reviews.md
│   └── employee-goals.md
│
├── yaml-templates/
│   ├── README.md
│   ├── label-control.yaml
│   ├── button-control.yaml
│   ├── text-input-control.yaml
│   ├── dropdown-control.yaml
│   ├── employee-gallery.yaml
│   ├── container-control.yaml
│   └── chart-control.yaml
│
├── sharepoint-data/
│   ├── PeoplePulse.csv
│   ├── AttendanceLog.csv
│   ├── PerformanceInsights.csv
│   └── GrowthTracker.csv
│
├── README.md
├── SKILL.md
├── app-requirements.md
├── data-model.md
├── design-guidelines.md
├── design-styles.md
└── sample-data.csv
```

## SharePoint Data Reference

The `sharepoint-data/` directory contains CSV reference copies of the four SharePoint lists.

These files help developers and AI tools understand:

- Actual SharePoint column names.
- Column data types.
- Choice values.
- Employee records.
- Attendance records.
- Performance review records.
- Employee goal records.

**Important:** These CSV files are reference copies. They do not automatically synchronize with SharePoint.

The Power Apps application must connect directly to the four SharePoint Lists to retrieve and update live data.

## Documentation

| File | Description |
|---|---|
| SKILL.md | Instructions for AI-assisted application development |
| app-requirements.md | Application functional requirements |
| data-model.md | SharePoint data structure and relationships |
| design-guidelines.md | UI and UX design guidelines |
| design-styles.md | Available application design styles |
| sample-data.csv | General sample data |
| app-screens/ | Individual screen documentation |
| powerfx-formulas/ | Power Fx formula references |
| yaml-templates/ | Reusable UI control examples |
| sharepoint-data/ | SharePoint reference records |

## Development Workflow

1. Understand the project requirements.
2. Review the SharePoint data model.
3. Connect the four SharePoint Lists to Power Apps.
4. Create the application screens.
5. Implement navigation.
6. Add employee search and filtering.
7. Implement attendance, performance, and goal tracking.
8. Create dashboard analytics.
9. Test all screens and functionalities.

## Project Objective

The main objective is to develop a professional Employee Performance Management application that simplifies employee information management, attendance tracking, performance monitoring, and goal management using Microsoft Power Platform.

## Author

Developed as an Employee Performance Management project using Microsoft Power Apps and SharePoint.
