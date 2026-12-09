
# Employee Goals Formulas

## Data Source
GrowthTracker

## Control Names
- galGoals – Employee goals gallery.
- txtGoalSearch – Search input.
- ddGoalStatus – Goal status dropdown.

## 1. Display Goals

Set the Items property of `galGoals` to:

```powerfx
SortByColumns(
    GrowthTracker,
    "DueDate",
    SortOrder.Ascending
)
```

## 2. Search by Goal Title or Employee ID

```powerfx
Filter(
    GrowthTracker,
    IsBlank(txtGoalSearch.Text) ||
    StartsWith(Title, txtGoalSearch.Text) ||
    StartsWith(EmployeeID, txtGoalSearch.Text)
)
```

## 3. Filter by Goal Status

GoalStatus is a SharePoint Choice column.

```powerfx
Filter(
    GrowthTracker,
    IsBlank(ddGoalStatus.Selected.Value) ||
    GoalStatus.Value = ddGoalStatus.Selected.Value
)
```

## 4. Calculate Total Goals

```powerfx
CountRows(GrowthTracker)
```

## 5. Count Completed Goals

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "Completed"
)
```

## 6. Count In-Progress Goals

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "In Progress"
)
```

## 7. Count Not-Started Goals

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "Not Started"
)
```

## 8. Count Overdue Goals

```powerfx
CountIf(
    GrowthTracker,
    GoalStatus.Value = "Overdue" ||
    (DueDate < Today() && GoalStatus.Value <> "Completed")
)
```

## Important Notes
- Title stores the goal title.
- EmployeeID stores the employee ID.
- DueDate is a Date column.
- GoalStatus is a SharePoint Choice column.
- Progress is a Number column.
- Control names must match the actual Power Apps controls.
- These formulas are reference formulas and must be tested in the app.
