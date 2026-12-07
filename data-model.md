
# Employee Performance Management – Data Model

The application will use Microsoft SharePoint Lists to store and manage employee-related information.

## 1. Employee Records

Purpose: Store basic employee information.

| Column Name | Data Type |
|---|---|
| Title | Single line of text (Employee Name) |
| EmployeeID | Single line of text |
| Email | Single line of text |
| Department | Choice |
| Designation | Single line of text |
| ManagerEmail | Single line of text |
| JoiningDate | Date |
| EmploymentStatus | Choice |

EmploymentStatus options:
- Active
- Inactive
- On Leave

## 2. Attendance Records

Purpose: Track employee attendance.

| Column Name | Data Type |
|---|---|
| Title | Single line of text (Employee Name) |
| EmployeeID | Single line of text |
| AttendanceDate | Date |
| AttendanceStatus | Choice |
| CheckIn | Date and Time |
| CheckOut | Date and Time |
| Remarks | Multiple lines of text |

AttendanceStatus options:
- Present
- Absent
- Half Day
- Work From Home
- Leave

## 3. Performance Reviews

Purpose: Store employee performance evaluations.

| Column Name | Data Type |
|---|---|
| Title | Single line of text (Employee Name) |
| EmployeeID | Single line of text |
| ReviewerEmail | Single line of text |
| ReviewPeriod | Single line of text |
| ReviewDate | Date |
| OverallScore | Number |
| PerformanceRating | Choice |
| Strengths | Multiple lines of text |
| ImprovementAreas | Multiple lines of text |
| Comments | Multiple lines of text |

PerformanceRating options:
- Excellent
- Good
- Average
- Needs Improvement

OverallScore: 1 to 100.

## 4. Employee Goals

Purpose: Track employee goals and achievements.

| Column Name | Data Type |
|---|---|
| Title | Single line of text (Goal Title) |
| EmployeeID | Single line of text |
| Description | Multiple lines of text |
| StartDate | Date |
| DueDate | Date |
| GoalStatus | Choice |
| Progress | Number |
| ManagerEmail | Single line of text |

GoalStatus options:
- Not Started
- In Progress
- Completed
- Overdue

Progress: 0 to 100.

## Data Relationship

EmployeeID will be used to associate records across the four SharePoint lists.

Employee Records
    |
    | EmployeeID
    |
    +---- Attendance Records
    |
    +---- Performance Reviews
    |
    +---- Employee Goals

## Important Notes

- EmployeeID must be unique in Employee Records.
- EmployeeID must match across related lists.
- SharePoint column names must match the names used in Power Apps formulas.
- The Title column is retained as the default SharePoint column.
- Performance scores and goal progress must be validated.
- These are proposed structures and must be created in SharePoint before application integration.
