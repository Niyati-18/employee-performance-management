
# Employee List Screen

## 1. Overview

The Employee List screen displays all employee records stored in the PeoplePulse SharePoint list.

It allows users to search, filter, view, and select employee records.

## 2. Screen Name

`Employee List`

## 3. Purpose

The purpose of this screen is to provide an organized view of employee information and make it easy to find a particular employee.

## 4. Data Source

SharePoint list: `PeoplePulse`

Fields used:
- Title
- EmployeeID
- Email
- Department
- Designation
- ManagerEmail
- JoiningDate
- EmploymentStatus

## 5. Layout Structure

The screen should contain:

1. Header
2. Sidebar Navigation
3. Search Bar
4. Filter Section
5. Employee Records Table or Gallery
6. Employee Selection Action

## 6. Search Functionality

Provide a search input that allows users to search employees using:

- Employee Name
- EmployeeID

Search should update the displayed employee records dynamically.

## 7. Filter Functionality

Provide the following filters:

### Department Filter

Available choices:
- All Departments
- IT
- HR
- Finance
- Marketing

### Employment Status Filter

Available choices:
- All Statuses
- Active
- Inactive
- On Leave

Search and filters should work together.

## 8. Employee Records Display

Display employee information in a table-like layout.

Recommended columns:

| Column | SharePoint Field |
|---|---|
| Employee Name | Title |
| Employee ID | EmployeeID |
| Department | Department |
| Designation | Designation |
| Email | Email |
| Employment Status | EmploymentStatus |

## 9. Employee Selection

When a user selects an employee record:

- Store the selected employee record.
- Navigate to the Employee Details screen.
- Display information for the selected employee.

Use EmployeeID to identify related records in other SharePoint lists.

## 10. Status Indicators

Display clear visual indicators for:

- Active
- Inactive
- On Leave

Use consistent colors and readable labels.

## 11. Navigation

The screen should provide navigation to:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

Highlight Employee List as the currently selected screen.

## 12. Power Fx Requirements

Use Power Fx formulas for:

- Employee search.
- Department filtering.
- Employment status filtering.
- Combining search and filters.
- Selecting an employee.
- Navigating to the Employee Details screen.

Use the actual SharePoint column names.

Prefer delegation-friendly formulas to avoid incomplete results when the list grows.

## 13. Expected Result

The final screen should display employee records in a clean, organized, and searchable table-like layout.

Users should be able to quickly find an employee and open their detailed information.
