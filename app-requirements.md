
# Employee Performance Management System
## Application Requirements

## 1. Project Overview

The Employee Performance Management System is a Microsoft Power Apps Canvas Application designed to manage employee information, attendance, performance reviews, and employee goals.

The application uses Microsoft SharePoint as its primary data source.

It provides a centralized interface for viewing employee information, monitoring attendance, analyzing performance, and tracking employee development.

## 2. Project Objectives

The main objectives are:

- Centralize employee information.
- Monitor employee attendance.
- Track employee performance.
- Analyze performance scores and ratings.
- Monitor employee goals and progress.
- Provide department-wise insights.
- Display important information through dashboards and charts.
- Make employee information easier to access and manage.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power Apps | Canvas application development |
| Microsoft SharePoint | Data storage |
| Power Fx | Application logic and formulas |
| Power Apps YAML | Control and screen definitions where supported |
| GitHub | Project documentation and reusable resources |

## 4. Target Users

The application is designed primarily for:

### Administrator
- View overall employee information.
- Monitor attendance.
- Review performance information.
- Track employee goals.
- Access dashboard summaries.

### Manager
- View employee information.
- Monitor team attendance.
- Review employee performance.
- Track employee goal progress.

### Employee
- View their own employee information.
- View their attendance information.
- View performance review information.
- Monitor assigned goals.

IMPORTANT:
Role-based access and permissions must be configured separately. Do not assume that hiding a screen or button provides data security.

## 5. Application Data Sources

The application uses four SharePoint lists.

| List Name | Purpose |
|---|---|
| PeoplePulse | Employee Records |
| AttendanceLog | Attendance Records |
| PerformanceInsights | Performance Reviews |
| GrowthTracker | Employee Goals |

Refer to `data-model.md` for complete column definitions and data relationships.

## 6. Application Screens

The application contains six main screens.

### 6.1 Dashboard

File: `app-screens/dashboard.md`

Purpose:
Provide an overview of employee and organizational performance.

Required components:

- Total Employees.
- Active Employees.
- Present Today.
- Average Performance Score.
- Completed Goals.
- Department-wise employee distribution.
- Attendance summary.
- Performance rating summary.
- Recent activities.

### 6.2 Employee List

File: `app-screens/employee-list.md`

Purpose:
Display all employee records in a structured table.

Required information:

- Employee Name.
- Employee ID.
- Email.
- Department.
- Designation.
- Employment Status.

Required functionality:

- Search by employee name.
- Search by Employee ID.
- Filter by department.
- Filter by employment status.
- Navigate to employee details.

### 6.3 Employee Details

File: `app-screens/employee-details.md`

Purpose:
Display detailed information about a selected employee.

Required information:

- Employee profile.
- Contact information.
- Department and designation.
- Manager email.
- Joining date.
- Employment status.
- Related attendance information.
- Related performance reviews.
- Related goals.

Use EmployeeID to retrieve related records from the other SharePoint lists.

### 6.4 Attendance

File: `app-screens/attendance.md`

Purpose:
Monitor daily employee attendance.

Required information:

- Employee Name.
- Employee ID.
- Attendance Date.
- Attendance Status.
- Check-In Time.
- Check-Out Time.
- Remarks.

Required functionality:

- Search by employee name.
- Search by Employee ID.
- Filter by attendance date.
- Filter by attendance status.
- View attendance summaries.
- Display attendance information clearly.

### 6.5 Performance Reviews

File: `app-screens/performance-reviews.md`

Purpose:
Monitor and analyze employee performance.

Required information:

- Employee Name.
- Employee ID.
- Review Date.
- Overall Score.
- Performance Rating.

Required functionality:

- Search by employee name.
- Search by Employee ID.
- Filter by performance rating.
- Calculate average performance score.
- Display performance rating distribution.
- Display department-wise performance analysis.

### 6.6 Employee Goals

File: `app-screens/employee-goals.md`

Purpose:
Track employee goals and their progress.

Required information:

- Goal Title.
- Employee ID.
- Due Date.
- Goal Status.
- Progress Percentage.

Required functionality:

- Search by goal title.
- Search by Employee ID.
- Filter by goal status.
- Display goal progress.
- Identify overdue goals.
- Display completed and pending goal summaries.

## 7. Navigation Requirements

The application should provide consistent navigation between all six screens.

Navigation structure:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

The navigation should be simple and accessible.

Use a consistent sidebar or navigation menu across the application.

Refer to `powerfx-formulas/navigation.md` for navigation formula references.

## 8. Search and Filtering Requirements

The application should provide search and filtering wherever relevant.

Search functionality:

- Employee name.
- Employee ID.
- Goal title.

Filtering functionality:

- Department.
- Employment status.
- Attendance date.
- Attendance status.
- Performance rating.
- Goal status.
- Due date.

Search and filters should work together where applicable.

Refer to `powerfx-formulas/search-filter.md` and the relevant screen formula files.

## 9. Dashboard Analytics

The dashboard should provide useful information through KPI cards, charts, and summaries.

### Employee Analytics
- Total employees.
- Active employees.
- Department-wise distribution.

### Attendance Analytics
- Present employees.
- Absent employees.
- Half-day employees.
- Work-from-home employees.
- Employees on leave.

### Performance Analytics
- Average performance score.
- Excellent ratings.
- Good ratings.
- Average ratings.
- Needs Improvement ratings.

### Goal Analytics
- Total goals.
- Completed goals.
- In-progress goals.
- Not-started goals.
- Overdue goals.

All analytics must use actual SharePoint records and appropriate date filters.

Do not use hardcoded sample values for live dashboard calculations.

## 10. UI and Design Requirements

The application should follow a modern enterprise-style interface.

Design requirements:

- Professional dashboard layout.
- Consistent colour palette.
- Clear typography.
- Modern KPI cards.
- Structured tables.
- Readable charts.
- Consistent spacing.
- Clear navigation.
- Proper visual hierarchy.
- Suitable status indicators.
- User-friendly interactions.

Refer to:

- `design-guidelines.md`
- `design-styles.md`
- `design-previews/`

The selected design style should remain consistent across all screens.

## 11. Power Fx Requirements

Use Power Fx for application functionality.

Required logic includes:

- Screen navigation.
- Search functionality.
- Filtering.
- Employee record retrieval.
- Attendance summaries.
- Performance calculations.
- Goal progress calculations.
- Data validation where applicable.

Refer to the `powerfx-formulas/` folder.

Verify all formulas against the actual Power Apps controls and connected SharePoint data sources before implementation.

Consider delegation limitations when working with SharePoint.

## 12. YAML Requirements

Use the reusable YAML examples available inside `yaml-templates/`.

Generate valid Power Apps control definitions wherever supported.

Requirements:

- Use meaningful control names.
- Follow supported YAML syntax.
- Use valid properties.
- Maintain consistent layouts.
- Reuse existing templates where appropriate.
- Explain where controls should be added.

Do not assume that individual YAML control examples are complete importable Canvas Apps.

## 13. Functional Requirements

The completed application should:

1. Display employee records from PeoplePulse.
2. Display attendance records from AttendanceLog.
3. Display performance reviews from PerformanceInsights.
4. Display employee goals from GrowthTracker.
5. Connect related records using EmployeeID.
6. Support employee searching and filtering.
7. Provide dashboard summaries.
8. Display charts and analytics.
9. Support navigation between screens.
10. Handle missing and empty records appropriately.

## 14. Non-Functional Requirements

The application should provide:

- Easy navigation.
- Consistent UI.
- Reliable SharePoint connectivity.
- Accurate calculations.
- Maintainable formulas.
- Reusable controls.
- Appropriate access permissions.
- Good performance.
- Clear error handling.

## 15. Development and Testing Plan

### Phase 1 – Preparation
- Verify SharePoint lists.
- Verify column names and data types.
- Review GitHub documentation.
- Select the design style.

### Phase 2 – UI Development
- Create application screens.
- Configure navigation.
- Add reusable controls.
- Apply the selected design.

### Phase 3 – Functionality
- Connect SharePoint lists.
- Add Power Fx formulas.
- Configure searching and filtering.
- Configure dashboard calculations.

### Phase 4 – Testing
- Test navigation.
- Test search and filters.
- Verify SharePoint data.
- Verify calculations.
- Test related employee records.
- Fix errors.

### Phase 5 – Finalization
- Improve UI consistency.
- Verify all screens.
- Check application performance.
- Complete final testing.

## 16. Expected Outcome

The final outcome should be a modern, professional Employee Performance Management Canvas App.

It should provide a centralized solution for employee information, attendance monitoring, performance analysis, and employee goal tracking using Microsoft Power Apps and SharePoint.
