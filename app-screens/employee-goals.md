
# Employee Goals Screen

## 1. Overview

The Employee Goals screen displays employee goals and their progress using records stored in the GrowthTracker SharePoint list.

It allows users to monitor goal completion, track deadlines, and understand employee progress.

## 2. Screen Name

`Employee Goals`

## 3. Purpose

The purpose of this screen is to provide a centralized view of employee goals and their current progress.

Users should be able to identify completed goals, ongoing goals, pending goals, and overdue goals.

## 4. Data Source

SharePoint list: `GrowthTracker`

Fields used:
- Title
- EmployeeID
- DueDate
- GoalStatus
- Progress

## 5. Layout Structure

The screen should contain:

1. Header
2. Sidebar Navigation
3. Goal Summary Cards
4. Search Bar
5. Filter Section
6. Goal Records Table or Gallery
7. Progress Indicators

## 6. Goal Summary Cards

Display useful goal statistics.

Recommended cards:

- Total Goals
- Completed Goals
- In Progress Goals
- Overdue Goals

All values should be calculated from the connected GrowthTracker list.

## 7. Search Functionality

Provide a search input that allows users to search goals using:

- Goal Title
- EmployeeID

Search results should update dynamically.

## 8. Filter Functionality

### Goal Status Filter

Available choices:
- All Statuses
- Not Started
- In Progress
- Completed
- Overdue

### Employee Filter

Allow users to filter goals using EmployeeID.

### Due Date Filter

Allow users to filter goals using their due dates.

## 9. Goal Records Display

Display goal records in an organized table or gallery.

Recommended columns:

| Column | SharePoint Field |
|---|---|
| Goal Title | Title |
| Employee ID | EmployeeID |
| Due Date | DueDate |
| Goal Status | GoalStatus |
| Progress | Progress |

## 10. Goal Status Indicators

Use clear visual indicators for:

- Not Started
- In Progress
- Completed
- Overdue

Maintain consistent colors and readable labels.

## 11. Progress Indicators

Display the Progress value using a progress bar or percentage indicator.

Examples:
- 0%: Not Started
- 35%: In Progress
- 60%: In Progress
- 100%: Completed

Progress should be displayed using the actual Progress field from SharePoint.

## 12. Employee Details Navigation

When a goal record is selected, users should be able to open the corresponding employee's details.

Use EmployeeID to identify the employee in PeoplePulse.

## 13. Navigation

Provide navigation to:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

Highlight Employee Goals as the currently selected screen.

## 14. Power Fx Requirements

Use Power Fx formulas for:

- Searching goal records.
- Filtering by EmployeeID.
- Filtering by GoalStatus.
- Filtering by DueDate.
- Calculating goal statistics.
- Displaying progress percentages.
- Preparing chart data.
- Navigating to employee details.

Use actual SharePoint column names and delegation-friendly formulas wherever possible.

Handle empty records safely.

## 15. Expected Result

The final screen should provide a clear goal-tracking interface where users can monitor employee targets, deadlines, statuses, and progress.
