
# Attendance Power Fx Formulas

## 1. Overview

This file documents the Power Fx formulas used to display, search, filter, and summarize employee attendance records.

## 2. Data Source

SharePoint list: `AttendanceLog`

Fields used:
- Title
- EmployeeID
- AttendanceDate
- AttendanceStatus
- CheckIn
- CheckOut
- Remarks

## 3. Required Controls

Create the following controls on the Attendance screen.

| Control Name | Control Type | Purpose |
|---|---|---|
| txtSearchAttendance | Text Input | Search by employee name or ID |
| ddAttendanceStatus | Dropdown | Filter by attendance status |
| dpAttendanceDate | Date Picker | Select attendance date |
| galAttendance | Vertical Gallery | Display attendance records |

These are suggested control names. Use your actual control names if they are different.

## 4. Attendance Status Dropdown

Set the Items property of `ddAttendanceStatus` to:

```powerfx
["All Statuses", "Present", "Absent", "Half Day", "Work From Home", "Leave"]
```

Set its Default property to:

```powerfx
"All Statuses"
```

This example assumes a classic Dropdown control.

## 5. Search Formula

The search should allow users to search by employee name or EmployeeID.

The search can be combined with the attendance status filter.

## 6. Attendance Gallery Formula

Set the Items property of `galAttendance` to:

```powerfx
Filter(
    AttendanceLog,
    (
        IsBlank(txtSearchAttendance.Text) ||
        StartsWith(Title, txtSearchAttendance.Text) ||
        StartsWith(EmployeeID, txtSearchAttendance.Text)
    ) &&
    (
        ddAttendanceStatus.Selected.Value = "All Statuses" ||
        AttendanceStatus.Value = ddAttendanceStatus.Selected.Value
    )
)
```

This formula displays attendance records based on the search text and selected attendance status.

## 7. Date Filtering

To filter attendance records for a selected date, use:

```powerfx
Filter(
    AttendanceLog,
    AttendanceDate >= dpAttendanceDate.SelectedDate &&
    AttendanceDate < DateAdd(
        dpAttendanceDate.SelectedDate,
        1,
        TimeUnit.Days
    )
)
```

This checks the complete selected calendar day, including records with different time values.

To combine date filtering with search and status filtering, add the date condition to the gallery formula when the date filter is enabled.

## 8. Displaying Attendance Information

Use these formulas in the respective gallery labels.

Employee Name:

```powerfx
ThisItem.Title
```

Employee ID:

```powerfx
ThisItem.EmployeeID
```

Attendance Date:

```powerfx
Text(ThisItem.AttendanceDate, "dd/mm/yyyy")
```

Attendance Status:

```powerfx
ThisItem.AttendanceStatus.Value
```

Check-In:

```powerfx
If(
    IsBlank(ThisItem.CheckIn),
    "--",
    Text(ThisItem.CheckIn, "hh:mm AM/PM")
)
```

Check-Out:

```powerfx
If(
    IsBlank(ThisItem.CheckOut),
    "--",
    Text(ThisItem.CheckOut, "hh:mm AM/PM")
)
```

Remarks:

```powerfx
ThisItem.Remarks
```

## 9. Attendance Summary

The following formulas can be used for attendance summary cards.

Total Attendance Records:

```powerfx
CountRows(AttendanceLog)
```

Present Records:

```powerfx
CountIf(
    AttendanceLog,
    AttendanceStatus.Value = "Present"
)
```

Absent Records:

```powerfx
CountIf(
    AttendanceLog,
    AttendanceStatus.Value = "Absent"
)
```

Leave Records:

```powerfx
CountIf(
    AttendanceLog,
    AttendanceStatus.Value = "Leave"
)
```

These are basic examples. SharePoint delegation limitations may affect the accuracy of aggregate calculations on larger lists.

## 10. Reset Filters

Set the OnSelect property of the Reset button to:

```powerfx
Reset(txtSearchAttendance);
Reset(ddAttendanceStatus);
Reset(dpAttendanceDate)
```

## 11. Important Implementation Notes

- AttendanceStatus is a SharePoint Choice field.
- Use `.Value` to access its displayed value.
- CheckIn and CheckOut are Date and Time fields.
- Some attendance records may have blank CheckIn and CheckOut values.
- Display `--` for blank attendance times.
- The date filter assumes a date picker with a selected date.
- The formulas should be checked against the actual control properties.
- CountRows and CountIf may have delegation limitations with SharePoint.
- Test formulas with the actual SharePoint records before relying on summary totals.

## 12. Expected Result

Users should be able to search attendance records, filter by attendance status and date, view check-in and check-out times, and understand basic attendance statistics.
