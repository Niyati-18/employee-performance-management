
# Attendance Screen

## 1. Overview

The Attendance screen displays employee attendance records stored in the AttendanceLog SharePoint list.

It allows users to monitor attendance, check-in and check-out times, and attendance statuses.

## 2. Screen Name

`Attendance`

## 3. Purpose

The purpose of this screen is to provide a centralized view of employee attendance records.

Users should be able to search, filter, and review attendance information easily.

## 4. Data Source

SharePoint list: `AttendanceLog`

Fields used:
- Title
- EmployeeID
- AttendanceDate
- AttendanceStatus
- CheckIn
- CheckOut
- Remarks

## 5. Layout Structure

The screen should contain:

1. Header
2. Sidebar Navigation
3. Attendance Summary Cards
4. Search Bar
5. Filter Section
6. Attendance Records Table or Gallery

## 6. Attendance Summary Cards

Display useful attendance statistics.

Recommended cards:

- Total Attendance Records
- Present Records
- Absent Records
- Leave Records

The values should be calculated from the connected AttendanceLog list.

## 7. Search Functionality

Provide a search input that allows users to search attendance records using:

- Employee Name
- EmployeeID

Search results should update dynamically.

## 8. Filter Functionality

Provide the following filters.

### Attendance Date Filter

Allow users to select a specific attendance date.

### Attendance Status Filter

Available choices:
- All Statuses
- Present
- Absent
- Half Day
- Work From Home
- Leave

### Employee Filter

Allow users to filter attendance records by EmployeeID.

## 9. Attendance Records Display

Display records in an organized table or gallery.

Recommended columns:

| Column | SharePoint Field |
|---|---|
| Employee Name | Title |
| Employee ID | EmployeeID |
| Attendance Date | AttendanceDate |
| Attendance Status | AttendanceStatus |
| Check-In | CheckIn |
| Check-Out | CheckOut |
| Remarks | Remarks |

## 10. Attendance Status Indicators

Use clear visual indicators for:

- Present
- Absent
- Half Day
- Work From Home
- Leave

Maintain consistent colors and readable labels.

## 11. Check-In and Check-Out Handling

Display the CheckIn and CheckOut values in a readable time format.

Some records may have blank check-in and check-out values, such as Absent or Leave records.

Display a suitable placeholder such as `--` when these values are blank.

Do not treat blank values as actual attendance times.

## 12. Navigation

Provide navigation to:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

Highlight Attendance as the currently selected screen.

## 13. Power Fx Requirements

Use Power Fx formulas for:

- Searching attendance records.
- Filtering by EmployeeID.
- Filtering by attendance date.
- Filtering by attendance status.
- Combining search and filters.
- Displaying formatted date and time values.
- Handling blank CheckIn and CheckOut values.
- Calculating attendance summaries.

Use actual SharePoint column names and delegation-friendly formulas wherever possible.

## 14. Expected Result

The final screen should provide a clear and organized attendance management interface.

Users should be able to quickly find attendance records and understand employee attendance information.
