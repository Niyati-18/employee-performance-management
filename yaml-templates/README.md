# YAML Control Templates

This folder contains reusable YAML examples for common Power Apps controls used in the Employee Performance Management application.

## Available Templates

| File | Purpose |
|---|---|
| label-control.yaml | Displays text such as employee names and headings. |
| button-control.yaml | Provides buttons for actions such as navigation and submission. |
| text-input-control.yaml | Accepts user input such as employee details and search text. |
| dropdown-control.yaml | Allows users to select values from a list. |
| employee-gallery.yaml | Displays employee records in a gallery layout. |
| container-control.yaml | Organizes controls into structured sections. |
| chart-control.yaml | Provides an example configuration for displaying charts. |

## How to Use These Templates

1. Open the YAML file for the control you want to understand.
2. Review its properties and configuration.
3. Use the example as a reference while creating the corresponding control in Power Apps.
4. Adjust the properties according to your screen layout and data sources.

## Important Notes

- These YAML files are reference examples, not a complete importable Power Apps application.
- Control names and properties may need to be adjusted according to the Power Apps editor.
- Connect the required SharePoint lists before configuring data-bound controls.
- Update formulas and control properties to match your actual application.

## Application Data Sources

The application uses four SharePoint lists:

- PeoplePulse
- AttendanceLog
- PerformanceInsights
- GrowthTracker

Refer to the `data-model.md` file in the root folder for the list columns and data structure.
