
# Performance Reviews Power Fx Formulas

## 1. Overview

This file documents the Power Fx formulas used to search, filter, display, and summarize employee performance records.

## 2. Data Source

SharePoint list: `PerformanceInsights`

Fields used:
- Title
- EmployeeID
- ReviewDate
- OverallScore
- PerformanceRating

## 3. Required Controls

Create the following controls on the Performance Reviews screen.

| Control Name | Control Type | Purpose |
|---|---|---|
| txtSearchPerformance | Text Input | Search by employee name or ID |
| ddPerformanceRating | Dropdown | Filter by performance rating |
| dpReviewDate | Date Picker | Select review date |
| galPerformance | Vertical Gallery | Display performance records |

These are suggested control names. Use your actual control names if they are different.

## 4. Performance Rating Dropdown

Set the Items property of `ddPerformanceRating` to:

```powerfx
["All Ratings", "Excellent", "Good", "Average", "Needs Improvement"]
```

Set its Default property to:

```powerfx
"All Ratings"
```

This example assumes a classic Dropdown control.

## 5. Search and Filter Formula

Set the Items property of `galPerformance` to:

```powerfx
Filter(
    PerformanceInsights,
    (
        IsBlank(txtSearchPerformance.Text) ||
        StartsWith(Title, txtSearchPerformance.Text) ||
        StartsWith(EmployeeID, txtSearchPerformance.Text)
    ) &&
    (
        ddPerformanceRating.Selected.Value = "All Ratings" ||
        PerformanceRating.Value = ddPerformanceRating.Selected.Value
    )
)
```

This formula allows users to:
- Search by employee name.
- Search by EmployeeID.
- Filter by performance rating.
- Combine search and rating filters.

## 6. Review Date Filtering

To display records for a selected review date, use:

```powerfx
Filter(
    PerformanceInsights,
    ReviewDate >= dpReviewDate.SelectedDate &&
    ReviewDate < DateAdd(
        dpReviewDate.SelectedDate,
        1,
        TimeUnit.Days
    )
)
```

This checks the complete selected calendar day, including records with different time values.

Add this date condition to the main gallery formula when date filtering is required.

## 7. Displaying Performance Information

Use these formulas in the respective gallery labels.

Employee Name:

```powerfx
ThisItem.Title
```

Employee ID:

```powerfx
ThisItem.EmployeeID
```

Review Date:

```powerfx
Text(ThisItem.ReviewDate, "dd/mm/yyyy")
```

Overall Score:

```powerfx
ThisItem.OverallScore
```

Performance Rating:

```powerfx
ThisItem.PerformanceRating.Value
```

## 8. Performance Summary Cards

The following formulas provide basic performance statistics.

Total Performance Records:

```powerfx
CountRows(PerformanceInsights)
```

Average Performance Score:

```powerfx
If(
    IsEmpty(PerformanceInsights),
    0,
    Average(PerformanceInsights, OverallScore)
)
```

Excellent Ratings:

```powerfx
CountIf(
    PerformanceInsights,
    PerformanceRating.Value = "Excellent"
)
```

Needs Improvement Ratings:

```powerfx
CountIf(
    PerformanceInsights,
    PerformanceRating.Value = "Needs Improvement"
)
```

Note: These aggregate formulas may have delegation limitations with SharePoint. Validate the results against the complete list before using them for reporting.

## 9. Performance Rating Distribution

Use the following formula as a starting point for preparing chart data:

```powerfx
Table(
    {
        Rating: "Excellent",
        Total: CountIf(
            PerformanceInsights,
            PerformanceRating.Value = "Excellent"
        )
    },
    {
        Rating: "Good",
        Total: CountIf(
            PerformanceInsights,
            PerformanceRating.Value = "Good"
        )
    },
    {
        Rating: "Average",
        Total: CountIf(
            PerformanceInsights,
            PerformanceRating.Value = "Average"
        )
    },
    {
        Rating: "Needs Improvement",
        Total: CountIf(
            PerformanceInsights,
            PerformanceRating.Value = "Needs Improvement"
        )
    }
)
```

Use this table as the Items source for a suitable chart control. Configure its category and value fields according to the chart control being used.

## 10. Reset Filters

Set the OnSelect property of the Reset button to:

```powerfx
Reset(txtSearchPerformance);
Reset(ddPerformanceRating);
Reset(dpReviewDate)
```

## 11. Important Implementation Notes

- PerformanceRating is a SharePoint Choice field.
- Use `.Value` to access its displayed value.
- OverallScore is a Number field.
- ReviewDate is a Date and Time field.
- The date filter checks the entire selected calendar day.
- CountRows, CountIf, and Average may have delegation limitations with SharePoint.
- Chart configuration depends on the selected Power Apps chart control.
- Test all formulas using the actual SharePoint records.

## 12. Expected Result

Users should be able to search performance records, filter by rating and review date, view employee scores, and understand performance statistics through summary cards and charts.
