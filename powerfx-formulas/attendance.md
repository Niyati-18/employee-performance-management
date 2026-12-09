
# Attendance Formulas

## Data Source
AttendanceLog

## Control Names
- galAttendance – Attendance records gallery.
- txtAttendanceSearch – Search input.
- dpAttendanceDate – Attendance date picker.
- ddAttendanceStatus – Attendance status dropdown.

## 1. Display Attendance Records

Set the Items property of `galAttendance` to:

```powerfx
SortByColumns(
    AttendanceLog,
    "AttendanceDate",
    SortOrder.Descending
)
```

## 2. Search by Employee Name or ID

```powerfx
Filter(
    AttendanceLog,
    IsBlank(txtAttendanceSearch.Text) ||
    StartsWith(Title, txtAttendanceSearch.Text) ||
    StartsWith(EmployeeID, txtAttendanceSearch.Text)
)
```

## 3. Filter by Attendance Date

```powerfx
Filter(
    AttendanceLog,
    AttendanceDate = dpAttendanceDate.SelectedDate
)
```

## 4. Filter by Attendance Status

AttendanceStatus is a SharePoint Choice column.

```powerfx
Filter(
    AttendanceLog,
    AttendanceStatus.Value = ddAttendanceStatus.Selected.Value
)
```

## 5. Attendance Summary

### Present Employees

```powerfx
CountIf(
    AttendanceLog,
    AttendanceDate = Today() &&
    AttendanceStatus.Value = "Present"
)
```

### Absent Employees

```powerfx
CountIf(
    AttendanceLog,
    AttendanceDate = Today() &&
    AttendanceStatus.Value = "Absent"
)
```

### Employees on Leave

```powerfx
CountIf(
    AttendanceLog,
    AttendanceDate = Today() &&
    AttendanceStatus.Value = "Leave"
)
```

## Important Notes
- Title stores the employee name.
- EmployeeID stores the employee ID.
- AttendanceStatus is a Choice column.
- CheckIn and CheckOut are Date and Time columns.
- Control names must match the actual Power Apps controls.
- These formulas are references and must be tested in the app.
