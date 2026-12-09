
# Performance Review Formulas

## Data Source
PerformanceInsights

## Control Names
- galPerformance – Performance records gallery.
- txtPerformanceSearch – Search input.
- ddPerformanceRating – Rating dropdown.

## 1. Display Performance Records

Set the Items property of `galPerformance` to:

```powerfx
SortByColumns(
    PerformanceInsights,
    "ReviewDate",
    SortOrder.Descending
)
```

## 2. Search by Employee Name or ID

```powerfx
Filter(
    PerformanceInsights,
    IsBlank(txtPerformanceSearch.Text) ||
    StartsWith(Title, txtPerformanceSearch.Text) ||
    StartsWith(EmployeeID, txtPerformanceSearch.Text)
)
```

## 3. Filter by Performance Rating

PerformanceRating is a SharePoint Choice column.

```powerfx
Filter(
    PerformanceInsights,
    IsBlank(ddPerformanceRating.Selected.Value) ||
    PerformanceRating.Value = ddPerformanceRating.Selected.Value
)
```

## 4. Calculate Average Performance Score

```powerfx
Round(
    Average(PerformanceInsights, OverallScore),
    1
)
```

## 5. Count Excellent Ratings

```powerfx
CountIf(
    PerformanceInsights,
    PerformanceRating.Value = "Excellent"
)
```

## 6. Count Good Ratings

```powerfx
CountIf(
    PerformanceInsights,
    PerformanceRating.Value = "Good"
)
```

## 7. Count Average Ratings

```powerfx
CountIf(
    PerformanceInsights,
    PerformanceRating.Value = "Average"
)
```

## 8. Count Needs Improvement Ratings

```powerfx
CountIf(
    PerformanceInsights,
    PerformanceRating.Value = "Needs Improvement"
)
```

## Important Notes
- Title stores the employee name.
- EmployeeID stores the employee ID.
- OverallScore is a Number column.
- PerformanceRating is a SharePoint Choice column.
- Control names must match the actual controls in Power Apps.
- These formulas are reference formulas and must be tested in the app.
