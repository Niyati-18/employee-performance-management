
# Navigation Power Fx Formulas

## 1. Overview

This file documents the Power Fx formulas used for navigation between the six screens of the Employee Performance Management System.

## 2. Application Screens

The application contains:

- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

## 3. Navigation Formulas

Use the following formulas in the OnSelect property of the respective navigation buttons.

### Dashboard Button

```powerfx
Navigate(scrDashboard, ScreenTransition.Fade)
```

### Employee List Button

```powerfx
Navigate(scrEmployeeList, ScreenTransition.Fade)
```

### Employee Details Button

```powerfx
Navigate(scrEmployeeDetails, ScreenTransition.Fade)
```

### Attendance Button

```powerfx
Navigate(scrAttendance, ScreenTransition.Fade)
```

### Performance Reviews Button

```powerfx
Navigate(scrPerformanceReviews, ScreenTransition.Fade)
```

### Employee Goals Button

```powerfx
Navigate(scrEmployeeGoals, ScreenTransition.Fade)
```

Note: These are suggested screen names. If the actual screen names in Power Apps are different, update the formulas accordingly.

## 4. Selecting an Employee

When a user selects an employee from the Employee List gallery, store the selected record in a variable.

Gallery OnSelect:

```powerfx
Set(varSelectedEmployee, ThisItem);
Navigate(scrEmployeeDetails, ScreenTransition.Fade)
```

This stores the complete selected PeoplePulse record.

## 5. Displaying Selected Employee Information

Use the following formulas in the Text property of labels on the Employee Details screen.

### Employee Name

```powerfx
varSelectedEmployee.Title
```

### Employee ID

```powerfx
varSelectedEmployee.EmployeeID
```

### Email

```powerfx
varSelectedEmployee.Email
```

### Department

```powerfx
varSelectedEmployee.Department.Value
```

### Designation

```powerfx
varSelectedEmployee.Designation
```

### Manager Email

```powerfx
varSelectedEmployee.ManagerEmail
```

### Joining Date

```powerfx
Text(varSelectedEmployee.JoiningDate, "dd/mm/yyyy")
```

### Employment Status

```powerfx
varSelectedEmployee.EmploymentStatus.Value
```

Note: Department and EmploymentStatus are SharePoint Choice fields, so their displayed values are accessed using `.Value`.

## 6. Back Navigation

Use this formula in the Back button's OnSelect property:

```powerfx
Back()
```

## 7. Refresh SharePoint Data

Use this formula when a refresh button is selected:

```powerfx
Refresh(PeoplePulse);
Refresh(AttendanceLog);
Refresh(PerformanceInsights);
Refresh(GrowthTracker)
```

## 8. Important Implementation Notes

- Create the six screens before using these navigation formulas.
- Use the actual screen names from Power Apps.
- Use `varSelectedEmployee` consistently across related screens.
- Ensure the selected employee record comes from PeoplePulse.
- Verify control properties before applying formulas.
- Test every navigation button in Power Apps.

## 9. Expected Result

Users should be able to navigate between all application screens, select an employee, view their details, and return to the previous screen easily.
