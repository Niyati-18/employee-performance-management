
# Navigation Formulas

These formulas control navigation between screens in the Employee Performance Management app.

## Screen Names

- scrDashboard
- scrEmployeeList
- scrEmployeeDetails
- scrAttendance
- scrPerformanceReviews
- scrEmployeeGoals

## Navigation Formulas

### 1. Dashboard
```powerfx
Navigate(scrDashboard, ScreenTransition.Fade)
```

### 2. Employee List
```powerfx
Navigate(scrEmployeeList, ScreenTransition.Fade)
```

### 3. Employee Details
```powerfx
Navigate(scrEmployeeDetails, ScreenTransition.Fade)
```

### 4. Attendance
```powerfx
Navigate(scrAttendance, ScreenTransition.Fade)
```

### 5. Performance Reviews
```powerfx
Navigate(scrPerformanceReviews, ScreenTransition.Fade)
```

### 6. Employee Goals
```powerfx
Navigate(scrEmployeeGoals, ScreenTransition.Fade)
```

## Important Notes

- Screen names must match the actual screen names in Power Apps.
- Add each formula to the OnSelect property of its respective navigation button.
- These formulas will be used when building the app.
