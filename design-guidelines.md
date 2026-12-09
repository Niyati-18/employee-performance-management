
# Design Guidelines

## 1. Design Objective

The Employee Performance Management System should have a modern, professional, and easy-to-use interface.

The design should follow an enterprise SaaS dashboard style, with clear navigation, organized information, readable text, and consistent components.

## 2. Overall Design Style

- Modern enterprise dashboard
- Clean and minimal layout
- Professional appearance
- Consistent spacing and alignment
- Simple navigation
- Clear visual hierarchy
- Responsive layout where supported

## 3. Color Palette

Use the following colors as the primary design palette.

| Purpose | Color | Hex Code |
|---|---|---|
| Primary | Navy Blue | #172554 |
| Secondary | Indigo | #4F46E5 |
| Accent | Teal | #0D9488 |
| Background | Light Grey | #F8FAFC |
| Card Background | White | #FFFFFF |
| Main Text | Dark Slate | #1E293B |
| Secondary Text | Grey | #64748B |
| Success | Green | #16A34A |
| Warning | Amber | #D97706 |
| Error | Red | #DC2626 |

## 4. Typography

Use readable and professional fonts.

Recommended fonts:
- Segoe UI
- Aptos
- Arial

Typography guidelines:
- Screen titles should be prominent.
- Section headings should be clearly distinguishable.
- Body text should remain readable.
- Labels should use consistent font sizes.
- Important numbers should be highlighted.

## 5. Application Layout

The application should use a consistent layout across all screens.

### Sidebar Navigation

Include navigation options for:
- Dashboard
- Employee List
- Employee Details
- Attendance
- Performance Reviews
- Employee Goals

The sidebar should:
- Remain visually consistent.
- Highlight the currently selected screen.
- Use simple icons and labels.
- Allow easy movement between screens.

### Main Content Area

The main content area should:
- Display the screen title.
- Show relevant information.
- Use cards, galleries, tables, and charts where appropriate.
- Maintain consistent spacing.
- Avoid unnecessary visual clutter.

## 6. Dashboard Design

The dashboard should provide a quick overview of employee information.

Recommended layout:

### KPI Cards

Display:
- Total Employees
- Active Employees
- Employees on Leave
- Average Performance Score

### Charts

Recommended visualizations:
- Department-wise employee distribution
- Attendance status distribution
- Performance rating distribution
- Employee goal progress

### Additional Sections

- Recent attendance records
- Employee performance overview
- Goal completion summary

All dashboard information must be calculated from the connected SharePoint lists.

## 7. Employee List Design

The Employee List screen should display employee records in an organized table-like layout.

Recommended columns:
- Employee Name
- Employee ID
- Department
- Designation
- Email
- Employment Status

Include:
- Search bar
- Department filter
- Employment status filter
- Employee selection action

Use clear status indicators for Active, Inactive, and On Leave employees.

## 8. Employee Details Design

The Employee Details screen should display information in clearly separated sections.

### Personal and Employment Information
- Employee Name
- Employee ID
- Email
- Department
- Designation
- Manager Email
- Joining Date
- Employment Status

### Related Information
- Attendance summary
- Performance review summary
- Employee goals and progress

## 9. Attendance Screen Design

The Attendance screen should display records in a table or gallery.

Recommended columns:
- Employee Name
- Employee ID
- Attendance Date
- Attendance Status
- Check-In
- Check-Out
- Remarks

Include:
- Employee search
- Date filter
- Attendance status filter

Use visual indicators for Present, Absent, Half Day, Work From Home, and Leave.

## 10. Performance Reviews Screen Design

The Performance Reviews screen should display performance information clearly.

Recommended columns:
- Employee Name
- Employee ID
- Review Date
- Overall Score
- Performance Rating

Include:
- Performance rating indicators
- Score visualization
- Employee search
- Rating filter

Use charts to make performance information easier to understand.

## 11. Employee Goals Screen Design

The Employee Goals screen should display employee targets and progress.

Recommended columns:
- Goal Title
- Employee ID
- Due Date
- Goal Status
- Progress

Design elements:
- Progress bars
- Status indicators
- Due date labels
- Employee search
- Goal status filter

## 12. Cards and Components

Use reusable components wherever possible.

Recommended components:
- KPI cards
- Navigation buttons
- Search inputs
- Dropdown filters
- Employee information cards
- Status badges
- Progress bars
- Charts
- Data galleries

All components should use consistent colors, fonts, borders, and spacing.

## 13. Spacing and Alignment

- Maintain consistent margins.
- Use equal spacing between cards.
- Align labels and values properly.
- Keep tables and galleries organized.
- Avoid overcrowding the screen.
- Use consistent corner radius and padding.

## 14. Power Apps Implementation Guidelines

- Use Power Apps Canvas App controls.
- Prefer reusable components for repeated UI elements.
- Use containers to organize layouts.
- Use galleries or table controls for SharePoint records.
- Use charts for relevant dashboard analytics.
- Use Power Fx formulas for dynamic values.
- Connect controls to the actual SharePoint data sources.
- Use delegation-friendly formulas where possible.

## 15. Final Design Goal

The final application should look like a professional employee management dashboard.

It should be:
- Easy to understand.
- Easy to navigate.
- Visually consistent.
- Data-driven.
- Suitable for everyday employee management and performance monitoring.
