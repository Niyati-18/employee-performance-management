- rectSidebarEL:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varNavy
      Height: =768
      Width: =240
- lblAppNameEL:
    Control: Label@2.5.1
    Properties:
      Color: =Color.White
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =36
      Size: =22
      Text: ="PeoplePulse"
      Width: =192
      X: =24
      Y: =24
- lblAppTagEL:
    Control: Label@2.5.1
    Properties:
      Color: =varGrey
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: ="Employee Performance"
      Width: =192
      X: =24
      Y: =58
- lblUserNameEL:
    Control: Label@2.5.1
    Properties:
      Color: =Color.White
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =User().FullName
      Width: =192
      X: =16
      Y: =690
- lblUserEmailEL:
    Control: Label@2.5.1
    Properties:
      Color: =varGrey
      Font: =Font.'Segoe UI'
      Height: =20
      Size: =10
      Text: =User().Email
      Width: =216
      X: =16
      Y: =720
- btnNavDashboardEL:
    Control: Classic/Button@2.2.0
    Properties:
      BorderColor: =Color.Transparent
      BorderThickness: =0
      Color: =Color.White
      Fill: =If(App.ActiveScreen = scrDashboard, varIndigo, Color.Transparent)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(255, 255, 255, 0.1)
      OnSelect: =Navigate(scrDashboard, ScreenTransition.Fade)
      PressedFill: =RGBA(255, 255, 255, 0.2)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =14
      Text: ="Dashboard"
      Width: =208
      X: =16
      Y: =110
- btnNavEmployeesEL:
    Control: Classic/Button@2.2.0
    Properties:
      BorderColor: =Color.Transparent
      BorderThickness: =0
      Color: =Color.White
      Fill: =If(App.ActiveScreen = scrEmployeeList, varIndigo, Color.Transparent)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(255, 255, 255, 0.1)
      OnSelect: =Navigate(scrEmployeeList, ScreenTransition.Fade)
      PressedFill: =RGBA(255, 255, 255, 0.2)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =14
      Text: ="Employees"
      Width: =208
      X: =16
      Y: =162
- btnNavDetailsEL:
    Control: Classic/Button@2.2.0
    Properties:
      BorderColor: =Color.Transparent
      BorderThickness: =0
      Color: =Color.White
      Fill: =If(App.ActiveScreen = scrEmployeeDetails, varIndigo, Color.Transparent)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(255, 255, 255, 0.1)
      OnSelect: =If(IsBlank(varSelectedEmployee), Set(varSelectedEmployee, First(PeoplePulse))); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      PressedFill: =RGBA(255, 255, 255, 0.2)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =14
      Text: ="Employee Details"
      Width: =208
      X: =16
      Y: =214
- btnNavAttendanceEL:
    Control: Classic/Button@2.2.0
    Properties:
      BorderColor: =Color.Transparent
      BorderThickness: =0
      Color: =Color.White
      Fill: =If(App.ActiveScreen = scrAttendance, varIndigo, Color.Transparent)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(255, 255, 255, 0.1)
      OnSelect: =Navigate(scrAttendance, ScreenTransition.Fade)
      PressedFill: =RGBA(255, 255, 255, 0.2)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =14
      Text: ="Attendance"
      Width: =208
      X: =16
      Y: =266
- btnNavPerformanceEL:
    Control: Classic/Button@2.2.0
    Properties:
      BorderColor: =Color.Transparent
      BorderThickness: =0
      Color: =Color.White
      Fill: =If(App.ActiveScreen = scrPerformanceReviews, varIndigo, Color.Transparent)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(255, 255, 255, 0.1)
      OnSelect: =Navigate(scrPerformanceReviews, ScreenTransition.Fade)
      PressedFill: =RGBA(255, 255, 255, 0.2)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =14
      Text: ="Performance Reviews"
      Width: =208
      X: =16
      Y: =318
- btnNavGoalsEL:
    Control: Classic/Button@2.2.0
    Properties:
      BorderColor: =Color.Transparent
      BorderThickness: =0
      Color: =Color.White
      Fill: =If(App.ActiveScreen = scrEmployeeGoals, varIndigo, Color.Transparent)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(255, 255, 255, 0.1)
      OnSelect: =Navigate(scrEmployeeGoals, ScreenTransition.Fade)
      PressedFill: =RGBA(255, 255, 255, 0.2)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =14
      Text: ="Employee Goals"
      Width: =208
      X: =16
      Y: =370
- lblPageTitleEL:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =28
      Text: ="Employees"
      Width: =600
      X: =272
      Y: =22
- lblPageSubtitleEL:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =26
      Text: ="Search, filter and manage everyone in PeoplePulse."
      Width: =700
      X: =272
      Y: =62
- rectFilterBar:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =108
      Width: =1064
      X: =272
      Y: =100
- txtSearchEmployee:
    Control: Classic/TextInput@2.3.2
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =""
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      HintText: ="Search by name or Employee ID"
      Width: =380
      X: =292
      Y: =116
- ddDepartment:
    Control: Classic/DropDown@2.3.1
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: ="All Departments"
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Items: =["All Departments", "IT", "HR", "Finance", "Marketing"]
      Items.Value: =Value
      Width: =200
      X: =692
      Y: =116
- ddEmploymentStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: ="All Statuses"
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Items: =["All Statuses", "Active", "Inactive", "On Leave"]
      Items.Value: =Value
      Width: =200
      X: =912
      Y: =116
- btnResetFilters:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =varText
      Fill: =RGBA(241, 245, 249, 1)
      Font: =Font.'Segoe UI'
      HoverFill: =RGBA(226, 232, 240, 1)
      OnSelect: =Reset(txtSearchEmployee); Reset(ddDepartment); Reset(ddEmploymentStatus)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =13
      Text: ="Reset filters"
      Width: =184
      X: =1132
      Y: =116
- lblEmployeeCount:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =28
      Size: =12
      Text: ="Showing " & CountRows(galEmployees.AllItems) & " of " & CountRows(PeoplePulse) & " employees"
      Width: =700
      X: =292
      Y: =166
- rectTableCard:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =526
      Width: =1064
      X: =272
      Y: =214
- rectTableHeader:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =40
      Width: =1064
      X: =272
      Y: =214
- lblHdrName:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="EMPLOYEE"
      Width: =180
      X: =289
      Y: =211
- lblHdrID:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="ID"
      Width: =80
      X: =482
      Y: =210
- lblHdrDept:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="DEPARTMENT"
      Width: =110
      X: =557
      Y: =212
- lblHdrDesig:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="DESIGNATION"
      Width: =190
      X: =673
      Y: =211
- lblHdrEmail:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="EMAIL"
      Width: =220
      X: =876
      Y: =210
- lblHdrStatus:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="STATUS"
      Width: =100
      X: =1106
      Y: =210
- lblHdrAction:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =11
      Text: ="ACTION"
      Width: =90
      X: =1226
      Y: =209
- lblNoEmployees:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Size: =14
      Text: ="No employees match your search or filters."
      Visible: =CountRows(galEmployees.AllItems) = 0
      Width: =1064
      X: =272
      Y: =380
- galEmployees:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Fill: =Color.Transparent
      Height: =480
      Items: |-
        =SortByColumns(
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
            ),
            "EmployeeID",
            SortOrder.Ascending
        )
      OnSelect: =Set(varSelectedEmployee, ThisItem); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      TemplatePadding: =0
      TemplateSize: =52
      Width: =1064
      X: =272
      Y: =260
    Children:
      - lblEmpName:
          Control: Label@2.5.1
          Properties:
            Color: =varText
            Font: =Font.'Segoe UI'
            FontWeight: =FontWeight.Bold
            Height: =52
            Text: =ThisItem.Title
            Width: =180
            X: =20
      - lblEmpID:
          Control: Label@2.5.1
          Properties:
            Color: =varText
            Font: =Font.'Segoe UI'
            Height: =52
            Text: =ThisItem.EmployeeID
            Width: =80
            X: =208
      - lblEmpDept:
          Control: Label@2.5.1
          Properties:
            Color: =varText
            Font: =Font.'Segoe UI'
            Height: =52
            Text: =ThisItem.Department.Value
            Width: =90
            X: =298
      - lblEmpDesignation:
          Control: Label@2.5.1
          Properties:
            Color: =varText
            Font: =Font.'Segoe UI'
            Height: =52
            Text: =ThisItem.Designation
            Width: =190
            X: =398
      - lblEmpEmail:
          Control: Label@2.5.1
          Properties:
            Color: =varMuted
            Font: =Font.'Segoe UI'
            Height: =52
            Size: =12
            Text: =ThisItem.Email
            Width: =220
            X: =598
      - lblEmpStatus:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =Switch(ThisItem.EmploymentStatus.Value, "Active", varGreen, "On Leave", varAmber, varMuted)
            Fill: =ColorFade(Switch(ThisItem.EmploymentStatus.Value, "Active", varGreen, "On Leave", varAmber, varMuted), 0.88)
            Font: =Font.'Segoe UI'
            FontWeight: =FontWeight.Bold
            Height: =24
            Size: =11
            Text: =ThisItem.EmploymentStatus.Value
            Width: =90
            X: =828
            Y: =14
      - rectRowLine:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =varBorder
            Height: =1
            Width: =1064
            Y: =51
      - btnEditEmployee:
          Control: Classic/Button@2.2.0
          Properties:
            BorderThickness: =0
            Color: =varIndigo
            Fill: =ColorFade(varIndigo, 0.9)
            Font: =Font.'Segoe UI'
            Height: =32
            HoverFill: =ColorFade(varIndigo, 0.8)
            OnSelect: |-
              =Set(varEmpPanelMode, "Edit");
              Set(varEditEmployee, ThisItem);
              Set(varEmpMessage, "");
              Reset(txtEmpName); Reset(txtEmpID); Reset(txtEmpEmail); Reset(txtEmpDesignation); Reset(txtEmpManager);
              Reset(ddEmpDepartment); Reset(ddEmpStatus); Reset(dpEmpJoining);
              Set(varShowEmpPanel, true)
            RadiusBottomLeft: =6
            RadiusBottomRight: =6
            RadiusTopLeft: =6
            RadiusTopRight: =6
            Size: =13
            Text: ="Edit"
            Width: =90
            X: =950
            Y: =10
- btnAddEmployee:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =Color.White
      Fill: =varIndigo
      Font: =Font.'Segoe UI'
      HoverFill: =ColorFade(varIndigo, -0.1)
      OnSelect: |-
        =Set(varEmpPanelMode, "New");
        Set(varEmpMessage, "");
        Reset(txtEmpName); Reset(txtEmpID); Reset(txtEmpEmail); Reset(txtEmpDesignation); Reset(txtEmpManager); Reset(ddEmpDepartment); Reset(ddEmpStatus); Reset(dpEmpJoining);
        Set(varShowEmpPanel, true)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =13
      Text: ="+ Add employee"
      Width: =170
      X: =1166
      Y: =28
- rectEmpPanelShade:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(15, 23, 42, 0.45)
      Height: =768
      Visible: =varShowEmpPanel = true
      Width: =1366
- rectEmpPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =768
      Visible: =varShowEmpPanel = true
      Width: =430
      X: =936
- lblEmpPanelTitle:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =22
      Text: =If(varEmpPanelMode = "Edit", "Edit employee", "Add employee")
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =20
- lblCapName:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Full name *"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =70
- txtEmpName:
    Control: Classic/TextInput@2.3.2
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.Title, "")
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      HintText: ="e.g. Aarav Mehta"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =90
- lblCapID:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Employee ID *"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =136
- txtEmpID:
    Control: Classic/TextInput@2.3.2
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.EmployeeID, "")
      DisplayMode: =If(varEmpPanelMode = "Edit", DisplayMode.View, DisplayMode.Edit)
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      HintText: ="e.g. EMP011"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =156
- lblCapEmail:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Email *"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =202
- txtEmpEmail:
    Control: Classic/TextInput@2.3.2
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.Email, "")
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      HintText: ="name@company.com"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =222
- lblCapDesignation:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Designation"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =268
- txtEmpDesignation:
    Control: Classic/TextInput@2.3.2
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.Designation, "")
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      HintText: ="e.g. Backend Developer"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =288
- lblCapManager:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Manager email"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =334
- txtEmpManager:
    Control: Classic/TextInput@2.3.2
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.ManagerEmail, "")
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      HintText: ="manager@company.com"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =354
- lblCapDepartment:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Department"
      Visible: =varShowEmpPanel = true
      Width: =190
      X: =956
      Y: =400
- lblCapStatus:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Employment status"
      Visible: =varShowEmpPanel = true
      Width: =190
      X: =1156
      Y: =400
- ddEmpDepartment:
    Control: Classic/DropDown@2.3.1
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.Department.Value, "IT")
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      Items: =["IT", "HR", "Finance", "Marketing"]
      Items.Value: =Value
      Visible: =false
      Width: =190
      X: =697
      Y: =170
- ddEmpStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      BorderColor: =varBorder
      Color: =varText
      Default: =If(varEmpPanelMode = "Edit", varEditEmployee.EmploymentStatus.Value, "Active")
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      Items: =["Active", "Inactive", "On Leave"]
      Items.Value: =Value
      Visible: =false
      Width: =190
      X: =918
      Y: =168
- lblCapJoining:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =11
      Text: ="Joining date"
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =466
- dpEmpJoining:
    Control: Classic/DatePicker@2.6.0
    Properties:
      BorderColor: =varBorder
      Color: =varText
      DefaultDate: =If(varEmpPanelMode = "Edit", varEditEmployee.JoiningDate, Today())
      Fill: =Color.White
      Font: =Font.'Segoe UI'
      Height: =38
      Size: =13
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =486
- lblEmpMessage:
    Control: Label@2.5.1
    Properties:
      Color: =varRed
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =44
      Size: =12
      Text: =varEmpMessage
      Visible: =varShowEmpPanel = true
      Width: =390
      X: =956
      Y: =540
- btnEmpSave:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =Color.White
      Fill: =varIndigo
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =ColorFade(varIndigo, -0.1)
      OnSelect: |-
        =If(
            IsBlank(Trim(txtEmpName.Text)) || IsBlank(Trim(txtEmpID.Text)) || IsBlank(Trim(txtEmpEmail.Text)),
            Set(varEmpMessage, "Please fill in Full name, Employee ID and Email."),
            varEmpPanelMode = "New" && !IsBlank(LookUp(PeoplePulse, EmployeeID = Trim(txtEmpID.Text))),
            Set(varEmpMessage, "This Employee ID already exists."),
            If(
                varEmpPanelMode = "New",
                Patch(PeoplePulse, Defaults(PeoplePulse), {Title: Trim(txtEmpName.Text), EmployeeID: Trim(txtEmpID.Text), Email: Trim(txtEmpEmail.Text), Designation: Trim(txtEmpDesignation.Text), ManagerEmail: Trim(txtEmpManager.Text), Department: {Value: ddEmpDepartment.Selected.Value}, EmploymentStatus: {Value: ddEmpStatus.Selected.Value}, JoiningDate: dpEmpJoining.SelectedDate}),
                Patch(PeoplePulse, varEditEmployee, {Title: Trim(txtEmpName.Text), Email: Trim(txtEmpEmail.Text), Designation: Trim(txtEmpDesignation.Text), ManagerEmail: Trim(txtEmpManager.Text), Department: {Value: ddEmpDepartment.Selected.Value}, EmploymentStatus: {Value: ddEmpStatus.Selected.Value}, JoiningDate: dpEmpJoining.SelectedDate})
            );
            If(
                IsEmpty(Errors(PeoplePulse)),
                Set(varShowEmpPanel, false);
                Set(varEmpMessage, "");
                If(varEmpPanelMode = "Edit", Set(varSelectedEmployee, LookUp(PeoplePulse, ID = varEditEmployee.ID)));
                Notify("Employee saved successfully.", NotificationType.Success),
                Set(varEmpMessage, "Could not save: " & First(Errors(PeoplePulse)).Message)
            )
        )
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =13
      Text: ="Save"
      Visible: =varShowEmpPanel = true
      Width: =190
      X: =956
      Y: =690
- btnEmpCancel:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =varText
      Fill: =RGBA(241, 245, 249, 1)
      Font: =Font.'Segoe UI'
      Height: =44
      HoverFill: =RGBA(226, 232, 240, 1)
      OnSelect: =Set(varShowEmpPanel, false); Set(varEmpMessage, "")
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =13
      Text: ="Cancel"
      Visible: =varShowEmpPanel = true
      Width: =190
      X: =1156
      Y: =690
