
# Employee Goals Power Fx Formulas

## 1. Overview

This file documents the Power Fx formulas used to search, filter, display, and summarize employee goals.

## 2. Data Source

SharePoint list: `GrowthTracker`

Fields used:
- Title
- EmployeeID
- DueDate
- GoalStatus
- Progress

## 3. Required Controls

Create the following controls on the Employee Goals screen.

| Control Name | Control Type | Purpose |
|---|---|---|
| txtSearchGoals | Text Input | Search by goal title or EmployeeID |
| ddGoalStatus | Dropdown | Filter by goal status |
| dpGoalDueDate | Date Picker | Select goal due date |
| galEmployeeGoals | Vertical Gallery | Display employee goals |

These are suggested control names. Use your actual control names if they are different.

## 4. Goal Status Dropdown

Set the Items property of `ddGoalStatus` to:

```powerfx
["All Statuses", "Not Started", "In Progress", "Completed", "Overdue"]
```

Set its Default property to:

```powerfx
"All Statuses"
```

This example assumes a classic Dropdown control.

## 5. Search and Filter Formula

Set the Items property of `galEmployeeGoals` to:

```powerfx
Filter(
    GrowthTracker,
    (
        IsBlank(txtSearchGoals.Text) ||
        StartsWith(Title, txtSearchGoals.Text) ||
        StartsWith(EmployeeID, txtSearchGoals.Text)
    ) &&
    (
        ddGoalStatus.Selected.Value = "All Statuses" ||
        GoalStatus.Value = ddGoalStatus.Selected.Value
    )
)
```

This formula allows users to:
- Search by goal title.
- Search by EmployeeID.
- Filter by goal status.
- Combine search and status filters.

## 6. Due Date Filtering

To display goals due on a selected date, use:

```powerfx
Filter(
    GrowthTracker,
    DueDate >= dpGoalDueDate.SelectedDate &&
    DueDate < DateAdd(
        dpGoalDueDate.SelectedDate,
        1,
        TimeUnit.Days
    )
)
```

This checks the complete selected calendar day, including records with different time values.

Add this condition to the main gallery formula when date filtering is required.

## 7. Displaying Goal Information

Use these formulas in the respective gallery labels.

Goal Title:

```powerfx
ThisItem.Title
```

Employee ID:

```powerfx
ThisItem.EmployeeID
```

Due Date:

```powerfx
Text(ThisItem.DueDate, "dd/mm/yyyy")
```

Goal Status:

```powerfx
ThisItem.GoalStatus.Value
```

Progress:

```powerfx
ThisItem.Progress
```

Progress Percentage:

```powerfx
Text(ThisItem.Progress, "0") & "%"
```

## 8. Progress Bar

For a progress indicator, use a suitable progress control or a container with a colored fill.

The progress value should be based on the actual SharePoint Progress field.

For a progress bar whose maximum width is 200 pixels, use:

```powerfx
Max(
    0,
    Min(200, 200 * ThisItem.Progress / 100)
)
```

Apply this formula to the Width property of the inner progress bar element.

## 9. Goal Summary Cards

The following formulas provide basic goal statistics.

Total Goals:

```powerfx
CountRows(GrowthTracker)
```

Completed Goals:

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "Completed"
)
```

In Progress Goals:

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "In Progress"
)
```

Overdue Goals:

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "Overdue"
)
```

These aggregate formulas may have delegation limitations with SharePoint. Validate the results against the complete list.

## 10. Average Goal Progress

Use the following formula to calculate average progress:

```powerfx
If(
    IsEmpty(GrowthTracker),
    0,
    Average(GrowthTracker, Progress)
)
```

Format the result as a percentage value out of 100.

## 11. Reset Filters

Set the OnSelect property of the Reset button to:

```powerfx
Reset(txtSearchGoals);
Reset(ddGoalStatus);
Reset(dpGoalDueDate)
```

## 12. Important Implementation Notes

- GoalStatus is a SharePoint Choice field.
- Use `.Value` to access its displayed value.
- Progress is a Number field between 0 and 100.
- DueDate is a Date and Time field.
- The date filter checks the entire selected calendar day.
- CountRows, CountIf, and Average may have delegation limitations with SharePoint.
- Progress indicators should use the actual Progress field.
- Test all formulas in the actual Power Apps environment.

## 13. Expected Result

Users should be able to search goals, filter by status and due date, view progress percentages, and understand employee goal completion through summary cards and progress indicators.
