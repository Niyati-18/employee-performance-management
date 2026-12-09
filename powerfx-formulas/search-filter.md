
# Search and Filter Formulas

These formulas allow users to find employees and filter employee records.

## Data Source
PeoplePulse

## Control Names

- txtEmployeeSearch – Search input.
- ddDepartment – Department dropdown.
- ddEmploymentStatus – Employment status dropdown.
- galEmployees – Employee gallery.

## 1. Search Employees

Set the Items property of `galEmployees` to:

```powerfx
Filter(
    PeoplePulse,
    IsBlank(txtEmployeeSearch.Text) ||
    StartsWith(Title, txtEmployeeSearch.Text) ||
    StartsWith(EmployeeID, txtEmployeeSearch.Text)
)
```

This searches employees using their name or Employee ID.

## 2. Department Filter

Department is a SharePoint Choice column.

```powerfx
Filter(
    PeoplePulse,
    IsBlank(ddDepartment.Selected.Value) ||
    Department.Value = ddDepartment.Selected.Value
)
```

## 3. Employment Status Filter

EmploymentStatus is also a SharePoint Choice column.

```powerfx
Filter(
    PeoplePulse,
    IsBlank(ddEmploymentStatus.Selected.Value) ||
    EmploymentStatus.Value = ddEmploymentStatus.Selected.Value
)
```

## 4. Combined Search and Filters

Use this formula in the Items property of `galEmployees` to combine all three:

```powerfx
Filter(
    PeoplePulse,
    (
        IsBlank(txtEmployeeSearch.Text) ||
        StartsWith(Title, txtEmployeeSearch.Text) ||
        StartsWith(EmployeeID, txtEmployeeSearch.Text)
    ) &&
    (
        IsBlank(ddDepartment.Selected.Value) ||
        Department.Value = ddDepartment.Selected.Value
    ) &&
    (
        IsBlank(ddEmploymentStatus.Selected.Value) ||
        EmploymentStatus.Value = ddEmploymentStatus.Selected.Value
    )
)
```

## Important Notes

- The formulas use the actual SharePoint list name `PeoplePulse`.
- `Title` stores the employee name.
- `EmployeeID` stores the employee ID.
- Department and EmploymentStatus are Choice columns.
- Dropdown control names must match the names used in these formulas.
- Configure dropdowns to allow an empty selection for showing all records.
