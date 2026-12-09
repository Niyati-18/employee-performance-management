
# Performance Reviews Screen

## 1. Overview

The Performance Reviews screen displays employee performance information stored in the PerformanceInsights SharePoint list.

It allows users to review employee scores, understand performance ratings, and compare performance records.

## 2. Screen Name

`Performance Reviews`

## 3. Purpose

The purpose of this screen is to provide a centralized view of employee performance.

Users should be able to identify performance levels, review scores, and analyze employee performance information.

## 4. Data Source

SharePoint list: `PerformanceInsights`

Fields used:
- Title
- EmployeeID
- ReviewDate
- OverallScore
- PerformanceRating

## 5. Layout Structure

The screen should contain:

1. Header
2. Sidebar Navigation
3. Performance Summary Cards
4. Search Bar
5. Filter Section
6. Performance Records Table or Gallery
7. Performance Charts

## 6. Performance Summary Cards

Display useful performance statistics.

Recommended cards:

- Total Performance Records
- Average Performance Score
- Excellent Ratings
- Needs Improvement Ratings

All values should be calculated from the connected PerformanceInsights list.

## 7. Search Functionality

Provide a search input that allows users to search performance records using:

- Employee Name
- EmployeeID

Search results should update dynamically.

## 8. Filter Functionality

### Performance Rating Filter

Available choices:
- All Ratings
- Excellent
- Good
- Average
- Needs Improvement

### Employee Filter

Allow users to filter records using EmployeeID.

### Review Date Filter

Allow users to select a review date or date range.

## 9. Performance Records Display

Display performance records in an organized table or gallery.

Recommended columns:

| Column | SharePoint Field |
|---|---|
| Employee Name | Title |
| Employee ID | EmployeeID |
| Review Date | ReviewDate |
| Overall Score | OverallScore |
| Performance Rating | PerformanceRating |

## 10. Performance Rating Indicators

Use clear visual indicators for:

- Excellent
- Good
- Average
- Needs Improvement

Maintain consistent colors and readable labels.

## 11. Performance Charts

Include visualizations to make performance information easier to understand.

Recommended charts:

### Performance Rating Distribution

Display the number of records in each performance rating category.

### Employee Score Comparison

Compare OverallScore values across employees.

Use the connected PerformanceInsights data.

## 12. Employee Details Navigation

When a performance record is selected, users should be able to open the corresponding employee's details.

Use EmployeeID to identify the employee in PeoplePulse.

## 13. Navigation

Provide navigation to:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

Highlight Performance Reviews as the currently selected screen.

## 14. Power Fx Requirements

Use Power Fx formulas for:

- Searching performance records.
- Filtering by EmployeeID.
- Filtering by PerformanceRating.
- Filtering by ReviewDate.
- Calculating average performance scores.
- Counting performance ratings.
- Preparing chart data.
- Navigating to employee details.

Use actual SharePoint column names and delegation-friendly formulas wherever possible.

Handle empty records safely.

## 15. Expected Result

The final screen should provide an organized performance monitoring interface where users can review employee scores, understand ratings, and compare performance information.
