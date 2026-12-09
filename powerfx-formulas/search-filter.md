
# Search and Filter Power Fx Formulas

## 1. Overview

This file documents the Power Fx formulas used for searching and filtering employee records in the Employee Performance Management System.

## 2. Data Source

SharePoint list: `PeoplePulse`

Fields used:
- Title
- EmployeeID
- Department
- EmploymentStatus

## 3. Required Controls

Create the following controls on the Employee List screen.

| Control Name | Control Type | Purpose |
|---|---|---|
| txtSearchEmployee | Text Input | Search by employee name or ID |
| ddDepartment | Dropdown | Filter by department |
| ddEmploymentStatus | Dropdown | Filter by employment status |
| galEmployees | Vertical Gallery | Display employee records |

These are suggested control names. Use the actual names if your controls are named differently.

## 4. Search Formula

Set the Items property of the employee gallery to:

```powerfx
Filter(
    PeoplePulse,
    IsBlank(txtSearchEmployee.Text) ||
    StartsWith(Title, txtSearchEmployee.Text) ||
    StartsWith(EmployeeID, txtSearchEmployee.Text)
)
```

This allows users to search by employee name or EmployeeID.

The search is performed from the beginning of the field value.

## 5. Department Filter

Set the Items property of the department dropdown to:

```powerfx
["All Departments", "IT", "HR", "Finance", "Marketing"]
```

## 6. Employment Status Filter

Set the Items property of the employment status dropdown to:

```powerfx
["All Statuses", "Active", "Inactive", "On Leave"]
```

## 7. Combined Search and Filter Formula

Use the following formula in the Items property of `galEmployees`:

```powerfx
Filter(
    PeoplePulse,
    (
        IsBlank(txtSearchEmployee.Text) ||
        StartsWith(Title, txtSearchEmployee.Text) ||
        StartsWith(EmployeeID, txtSearchEmployee.Text)
    ) &&
    (
        ddDepartment.Selected.Value = "All Departments" ||
        Department.Value = ddDepartment.Selected.Value
    ) &&
    (
        ddEmploymentStatus.Selected.Value = "All Statuses" ||
        EmploymentStatus.Value = ddEmploymentStatus.Selected.Value
    )
)
```

This combines:
- Employee name search.
- EmployeeID search.
- Department filtering.
- Employment status filtering.

## 8. Displaying Employee Information

Use these formulas in the respective gallery labels.

Employee Name:

```powerfx
ThisItem.Title
```

Employee ID:

```powerfx
ThisItem.EmployeeID
```

Department:

```powerfx
ThisItem.Department.Value
```

Designation:

```powerfx
ThisItem.Designation
```

Employment Status:

```powerfx
ThisItem.EmploymentStatus.Value
```

## 9. Reset Search and Filters

Set the OnSelect property of a Reset button to:

```powerfx
Reset(txtSearchEmployee);
Reset(ddDepartment);
Reset(ddEmploymentStatus)
```

Make sure the dropdown default values are configured as All Departments and All Statuses respectively.

## 10. Important Implementation Notes

- Department and EmploymentStatus are SharePoint Choice fields.
- Use `.Value` to access their selected text.
- The dropdown formulas above assume classic dropdown controls.
- Modern controls may use different properties.
- StartsWith is generally delegable for supported SharePoint text columns.
- Test the combined formula in the actual Power Apps environment.
- Check the delegation warning indicator and verify results against the SharePoint list.

## 11. Expected Result

Users should be able to search employees by name or EmployeeID and combine their search with department and employment status filters.
