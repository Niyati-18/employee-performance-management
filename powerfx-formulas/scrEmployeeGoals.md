- rectSidebarGL:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =240
      Height: =768
      Fill: =varNavy
- lblAppNameGL:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="PeoplePulse"
      X: =24
      Y: =24
      Width: =192
      Height: =36
      Size: =22
      Color: =Color.White
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAppTagGL:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Employee Performance"
      X: =24
      Y: =58
      Width: =192
      Height: =24
      Size: =11
      Color: =varGrey
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblUserNameGL:
    Control: Label@2.5.1
    Properties:
      Text: =User().FullName
      X: =16
      Y: =690
      Width: =192
      Height: =24
      Size: =13
      Color: =Color.White
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblUserEmailGL:
    Control: Label@2.5.1
    Properties:
      Text: =User().Email
      X: =16
      Y: =720
      Width: =216
      Height: =20
      Size: =10
      Color: =varGrey
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- btnNavDashboardGL:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Dashboard"
      X: =16
      Y: =110
      Width: =208
      Height: =44
      Fill: |-
        =If(App.ActiveScreen = scrDashboard, varIndigo, Color.Transparent)
      Color: =Color.White
      Size: =14
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Navigate(scrDashboard, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      BorderColor: =Color.Transparent
- btnNavEmployeesGL:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Employees"
      X: =16
      Y: =162
      Width: =208
      Height: =44
      Fill: |-
        =If(App.ActiveScreen = scrEmployeeList, varIndigo, Color.Transparent)
      Color: =Color.White
      Size: =14
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Navigate(scrEmployeeList, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      BorderColor: =Color.Transparent
- btnNavDetailsGL:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Employee Details"
      X: =16
      Y: =214
      Width: =208
      Height: =44
      Fill: |-
        =If(App.ActiveScreen = scrEmployeeDetails, varIndigo, Color.Transparent)
      Color: =Color.White
      Size: =14
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =If(IsBlank(varSelectedEmployee), Set(varSelectedEmployee, First(PeoplePulse))); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      BorderColor: =Color.Transparent
- btnNavAttendanceGL:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Attendance"
      X: =16
      Y: =266
      Width: =208
      Height: =44
      Fill: |-
        =If(App.ActiveScreen = scrAttendance, varIndigo, Color.Transparent)
      Color: =Color.White
      Size: =14
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Navigate(scrAttendance, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      BorderColor: =Color.Transparent
- btnNavPerformanceGL:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Performance Reviews"
      X: =16
      Y: =318
      Width: =208
      Height: =44
      Fill: |-
        =If(App.ActiveScreen = scrPerformanceReviews, varIndigo, Color.Transparent)
      Color: =Color.White
      Size: =14
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Navigate(scrPerformanceReviews, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      BorderColor: =Color.Transparent
- btnNavGoalsGL:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Employee Goals"
      X: =16
      Y: =370
      Width: =208
      Height: =44
      Fill: |-
        =If(App.ActiveScreen = scrEmployeeGoals, varIndigo, Color.Transparent)
      Color: =Color.White
      Size: =14
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Navigate(scrEmployeeGoals, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      BorderColor: =Color.Transparent
- lblPageTitleGL:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Employee Goals"
      X: =272
      Y: =22
      Width: =600
      Height: =40
      Size: =28
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblPageSubtitleGL:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Track, filter and manage employee goals and progress."
      X: =272
      Y: =62
      Width: =700
      Height: =26
      Size: =13
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalFilterBar:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =100
      Width: =1064
      Height: =72
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- txtGoalSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =""
      HintText: |-
        ="Search by goal title or Employee ID"
      X: =292
      Y: =116
      Width: =420
      Height: =40
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
- ddGoalStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =Ungroup(Table({G: ["All Statuses"]}, {G: Choices(GrowthTracker.GoalStatus)}), G)
      Default: |-
        ="All Statuses"
      X: =732
      Y: =116
      Width: =280
      Height: =40
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
- btnGoalReset:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Reset filters"
      X: =1032
      Y: =116
      Width: =284
      Height: =40
      Fill: |-
        =RGBA(241, 245, 249, 1)
      Color: =varText
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: =Reset(txtGoalSearch); Reset(ddGoalStatus)
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectGoalCount:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectGoalCountAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =184
      Width: =5
      Height: =92
      Fill: =varIndigo
- lblGoalCountTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Goals Shown"
      X: =292
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalCountValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && (ddGoalStatus.Selected.Value = "All Statuses" || GoalStatus.Value = ddGoalStatus.Selected.Value)))
      X: =292
      Y: =212
      Width: =220
      Height: =40
      Size: =28
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalCountSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="of " & CountRows(GrowthTracker) & " total goals"
      X: =292
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalDone:
    Control: Rectangle@2.3.0
    Properties:
      X: =542
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectGoalDoneAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =542
      Y: =184
      Width: =5
      Height: =92
      Fill: =varGreen
- lblGoalDoneTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Completed"
      X: =562
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalDoneValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = "Completed"))
      X: =562
      Y: =212
      Width: =220
      Height: =40
      Size: =28
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalDoneSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =Round(100 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = "Completed")) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text))))), 0) & "% of matching goals"
      X: =562
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalProg:
    Control: Rectangle@2.3.0
    Properties:
      X: =812
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectGoalProgAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =812
      Y: =184
      Width: =5
      Height: =92
      Fill: =varTeal
- lblGoalProgTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="In Progress"
      X: =832
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalProgValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = "In Progress"))
      X: =832
      Y: =212
      Width: =220
      Height: =40
      Size: =28
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalProgSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =Round(100 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = "In Progress")) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text))))), 0) & "% of matching goals"
      X: =832
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalAvg:
    Control: Rectangle@2.3.0
    Properties:
      X: =1082
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectGoalAvgAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =1082
      Y: =184
      Width: =5
      Height: =92
      Fill: =varAmber
- lblGoalAvgTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Average Progress"
      X: =1102
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalAvgValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && (ddGoalStatus.Selected.Value = "All Statuses" || GoalStatus.Value = ddGoalStatus.Selected.Value))) = 0, "--", Text(Average(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && (ddGoalStatus.Selected.Value = "All Statuses" || GoalStatus.Value = ddGoalStatus.Selected.Value)), Progress), "0.0") & "%")
      X: =1102
      Y: =212
      Width: =220
      Height: =40
      Size: =28
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalAvgSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Across the goals shown"
      X: =1102
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalCount:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Showing " & CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && (ddGoalStatus.Selected.Value = "All Statuses" || GoalStatus.Value = ddGoalStatus.Selected.Value))) & " of " & CountRows(GrowthTracker) & " goals"
      X: =272
      Y: =284
      Width: =700
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalTable:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =312
      Width: =760
      Height: =438
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectGoalTableHeader:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =312
      Width: =760
      Height: =36
      Fill: |-
        =RGBA(241, 245, 249, 1)
- lblGoalHdrEmp:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="EMPLOYEE"
      X: =288
      Y: =312
      Width: =124
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalHdrGoal:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="GOAL"
      X: =416
      Y: =312
      Width: =196
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalHdrDue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="DUE DATE"
      X: =620
      Y: =312
      Width: =92
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalHdrProg:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="PROGRESS"
      X: =716
      Y: =312
      Width: =120
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalHdrStatus:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="STATUS"
      X: =840
      Y: =312
      Width: =100
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalHdrAction:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="ACTION"
      X: =952
      Y: =312
      Width: =66
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalNoRecords:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No goals match your search or filters."
      X: =272
      Y: =500
      Width: =760
      Height: =40
      Size: =14
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && (ddGoalStatus.Selected.Value = "All Statuses" || GoalStatus.Value = ddGoalStatus.Selected.Value))) = 0
- galGoalsList:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Items: |-
        =SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && (ddGoalStatus.Selected.Value = "All Statuses" || GoalStatus.Value = ddGoalStatus.Selected.Value)), "DueDate", SortOrder.Ascending)
      OnSelect: |-
        =Set(varSelectedEmployee, LookUp(PeoplePulse, EmployeeID = ThisItem.EmployeeID)); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      X: =272
      Y: =348
      Width: =760
      Height: =392
      TemplateSize: =52
      TemplatePadding: =0
      Fill: =Color.Transparent
    Children:
      - lblGoalEmp:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Coalesce(LookUp(PeoplePulse, EmployeeID = ThisItem.EmployeeID).Title, ThisItem.EmployeeID)
            X: =16
            Y: =0
            Width: =124
            Height: =52
            Size: =12
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblGoalTitleRow:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.Title
            X: =144
            Y: =0
            Width: =196
            Height: =52
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblGoalDueRow:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =If(IsBlank(ThisItem.DueDate), "--", Text(ThisItem.DueDate, "dd mmm yyyy"))
            X: =344
            Y: =0
            Width: =92
            Height: =52
            Size: =12
            Color: |-
              =If(!IsBlank(ThisItem.DueDate) && ThisItem.DueDate < Today() && ThisItem.GoalStatus.Value <> "Completed", varRed, varText)
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - rectGoalTrack:
          Control: Rectangle@2.3.0
          Properties:
            X: =440
            Y: =22
            Width: =84
            Height: =8
            Fill: |-
              =RGBA(226, 232, 240, 1)
      - rectGoalFill:
          Control: Rectangle@2.3.0
          Properties:
            X: =440
            Y: =22
            Width: |-
              =84 * Min(100, Max(0, Coalesce(ThisItem.Progress, 0))) / 100
            Height: =8
            Fill: |-
              =Switch(ThisItem.GoalStatus.Value, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      - lblGoalPctRow:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Coalesce(ThisItem.Progress, 0) & "%"
            X: =528
            Y: =0
            Width: =40
            Height: =52
            Size: =12
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblGoalStatusRow:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.GoalStatus.Value
            X: =570
            Y: =14
            Width: =100
            Height: =24
            Size: =11
            Color: |-
              =Switch(ThisItem.GoalStatus.Value, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Fill: |-
              =ColorFade(Switch(ThisItem.GoalStatus.Value, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal), 0.88)
      - btnEditGoal:
          Control: Classic/Button@2.2.0
          Properties:
            Text: |-
              ="Edit"
            X: =680
            Y: =10
            Width: =66
            Height: =32
            Fill: |-
              =ColorFade(varIndigo, 0.9)
            Color: =varIndigo
            Size: =13
            Font: |-
              =Font.'Segoe UI'
            BorderThickness: =0
            OnSelect: |-
              =Set(varGoalPanelMode, "Edit");
              Set(varEditGoal, ThisItem);
              Set(varGoalMessage, "");
              Reset(ddGoalEmployee); Reset(txtGoalTitle); Reset(dpGoalDue); Reset(ddGoalFormStatus); Reset(txtGoalProgress);
              Set(varShowGoalPanel, true)
            HoverFill: |-
              =ColorFade(varIndigo, 0.8)
            RadiusTopLeft: =6
            RadiusTopRight: =6
            RadiusBottomLeft: =6
            RadiusBottomRight: =6
      - rectGoalRowLine:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =51
            Width: =760
            Height: =1
            Fill: =varBorder
- rectGoalStatusChart:
    Control: Rectangle@2.3.0
    Properties:
      X: =1048
      Y: =312
      Width: =288
      Height: =200
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblGoalStatusChartTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Status Distribution"
      X: =1062
      Y: =322
      Width: =260
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalStatusChartSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Goals by status (follows search)"
      X: =1062
      Y: =348
      Width: =260
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalPitch:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =Min(32, 98 / Max(1, Min(5, CountRows(Choices(GrowthTracker.GoalStatus))) - 1))
      X: =1062
      Y: =316
      Width: =40
      Height: =18
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Visible: =false
- lblGoalStName1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(GrowthTracker.GoalStatus), 1).Value, "")
      X: =1062
      Y: =376 + 0 * Value(lblGoalPitch.Text) + 2
      Width: =100
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalStTrack1:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 0 * Value(lblGoalPitch.Text) + 8
      Width: =116
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblGoalStName1.Text <> ""
- rectGoalStFill1:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 0 * Value(lblGoalPitch.Text) + 8
      Width: |-
        =116 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName1.Text)) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblGoalStName1.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Visible: |-
        =lblGoalStName1.Text <> ""
- lblGoalStValue1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblGoalStName1.Text = "", "", CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName1.Text)))
      X: =1288
      Y: =376 + 0 * Value(lblGoalPitch.Text) + 2
      Width: =34
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalStName2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(GrowthTracker.GoalStatus), 2).Value, "")
      X: =1062
      Y: =376 + 1 * Value(lblGoalPitch.Text) + 2
      Width: =100
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalStTrack2:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 1 * Value(lblGoalPitch.Text) + 8
      Width: =116
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblGoalStName2.Text <> ""
- rectGoalStFill2:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 1 * Value(lblGoalPitch.Text) + 8
      Width: |-
        =116 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName2.Text)) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblGoalStName2.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Visible: |-
        =lblGoalStName2.Text <> ""
- lblGoalStValue2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblGoalStName2.Text = "", "", CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName2.Text)))
      X: =1288
      Y: =376 + 1 * Value(lblGoalPitch.Text) + 2
      Width: =34
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalStName3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(GrowthTracker.GoalStatus), 3).Value, "")
      X: =1062
      Y: =376 + 2 * Value(lblGoalPitch.Text) + 2
      Width: =100
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalStTrack3:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 2 * Value(lblGoalPitch.Text) + 8
      Width: =116
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblGoalStName3.Text <> ""
- rectGoalStFill3:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 2 * Value(lblGoalPitch.Text) + 8
      Width: |-
        =116 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName3.Text)) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblGoalStName3.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Visible: |-
        =lblGoalStName3.Text <> ""
- lblGoalStValue3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblGoalStName3.Text = "", "", CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName3.Text)))
      X: =1288
      Y: =376 + 2 * Value(lblGoalPitch.Text) + 2
      Width: =34
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalStName4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(GrowthTracker.GoalStatus), 4).Value, "")
      X: =1062
      Y: =376 + 3 * Value(lblGoalPitch.Text) + 2
      Width: =100
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalStTrack4:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 3 * Value(lblGoalPitch.Text) + 8
      Width: =116
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblGoalStName4.Text <> ""
- rectGoalStFill4:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 3 * Value(lblGoalPitch.Text) + 8
      Width: |-
        =116 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName4.Text)) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblGoalStName4.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Visible: |-
        =lblGoalStName4.Text <> ""
- lblGoalStValue4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblGoalStName4.Text = "", "", CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName4.Text)))
      X: =1288
      Y: =376 + 3 * Value(lblGoalPitch.Text) + 2
      Width: =34
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalStName5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(GrowthTracker.GoalStatus), 5).Value, "")
      X: =1062
      Y: =376 + 4 * Value(lblGoalPitch.Text) + 2
      Width: =100
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalStTrack5:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 4 * Value(lblGoalPitch.Text) + 8
      Width: =116
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblGoalStName5.Text <> ""
- rectGoalStFill5:
    Control: Rectangle@2.3.0
    Properties:
      X: =1166
      Y: =376 + 4 * Value(lblGoalPitch.Text) + 8
      Width: |-
        =116 * CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName5.Text)) / Max(1, CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblGoalStName5.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Visible: |-
        =lblGoalStName5.Text <> ""
- lblGoalStValue5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblGoalStName5.Text = "", "", CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value = lblGoalStName5.Text)))
      X: =1288
      Y: =376 + 4 * Value(lblGoalPitch.Text) + 2
      Width: =34
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- rectGoalNextChart:
    Control: Rectangle@2.3.0
    Properties:
      X: =1048
      Y: =524
      Width: =288
      Height: =226
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblGoalNextTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Next Due Goals"
      X: =1062
      Y: =534
      Width: =260
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalNextSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Open goals, earliest due date first"
      X: =1062
      Y: =560
      Width: =260
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblNextName1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 1).Title, "")
      X: =1062
      Y: =590
      Width: =166
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblNextDue1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblNextName1.Text = "", "", IfError(Text(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 1).DueDate, "dd mmm yyyy"), "--"))
      X: =1230
      Y: =590
      Width: =92
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Right
- lblNextName2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 2).Title, "")
      X: =1062
      Y: =620
      Width: =166
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblNextDue2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblNextName2.Text = "", "", IfError(Text(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 2).DueDate, "dd mmm yyyy"), "--"))
      X: =1230
      Y: =620
      Width: =92
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Right
- lblNextName3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 3).Title, "")
      X: =1062
      Y: =650
      Width: =166
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblNextDue3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblNextName3.Text = "", "", IfError(Text(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 3).DueDate, "dd mmm yyyy"), "--"))
      X: =1230
      Y: =650
      Width: =92
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Right
- lblNextName4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 4).Title, "")
      X: =1062
      Y: =680
      Width: =166
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblNextDue4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblNextName4.Text = "", "", IfError(Text(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 4).DueDate, "dd mmm yyyy"), "--"))
      X: =1230
      Y: =680
      Width: =92
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Right
- lblNextName5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 5).Title, "")
      X: =1062
      Y: =710
      Width: =166
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblNextDue5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblNextName5.Text = "", "", IfError(Text(Index(SortByColumns(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed"), "DueDate", SortOrder.Ascending), 5).DueDate, "dd mmm yyyy"), "--"))
      X: =1230
      Y: =710
      Width: =92
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Right
- lblNextEmpty:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No open goals in the current view."
      X: =1062
      Y: =640
      Width: =260
      Height: =40
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(GrowthTracker, (IsBlank(txtGoalSearch.Text) || StartsWith(Title, txtGoalSearch.Text) || StartsWith(EmployeeID, txtGoalSearch.Text)) && GoalStatus.Value <> "Completed")) = 0
- btnAddGoal:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="+ Add goal"
      X: =1146
      Y: =28
      Width: =190
      Height: =40
      Fill: =varIndigo
      Color: =Color.White
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Set(varGoalPanelMode, "New");
        Set(varGoalMessage, "");
        Reset(ddGoalEmployee); Reset(txtGoalTitle); Reset(dpGoalDue); Reset(ddGoalFormStatus); Reset(txtGoalProgress);
        Set(varShowGoalPanel, true)
      HoverFill: |-
        =ColorFade(varIndigo, -0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectGoalPanelShade:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =1366
      Height: =768
      Fill: |-
        =RGBA(15, 23, 42, 0.45)
      Visible: =varShowGoalPanel = true
- rectGoalPanel:
    Control: Rectangle@2.3.0
    Properties:
      X: =936
      Y: =0
      Width: =430
      Height: =768
      Fill: =Color.White
      Visible: =varShowGoalPanel = true
- lblGoalPanelTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(varGoalPanelMode = "Edit", "Edit goal", "Add goal")
      X: =956
      Y: =20
      Width: =390
      Height: =40
      Size: =22
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- lblCapGoalEmp:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Employee *"
      X: =956
      Y: =70
      Width: =390
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- ddGoalEmployee:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =SortByColumns(ForAll(PeoplePulse, {Value: Title & " (" & EmployeeID & ")", Id: EmployeeID}), "Value", SortOrder.Ascending)
      Default: |-
        =If(varGoalPanelMode = "Edit", Coalesce(LookUp(PeoplePulse, EmployeeID = varEditGoal.EmployeeID).Title, "") & " (" & varEditGoal.EmployeeID & ")", "")
      X: =956
      Y: =90
      Width: =390
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowGoalPanel = true
      DisplayMode: |-
        =If(varGoalPanelMode = "Edit", DisplayMode.View, DisplayMode.Edit)
- lblCapGoalTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Goal title *"
      X: =956
      Y: =136
      Width: =390
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- txtGoalTitle:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =If(varGoalPanelMode = "Edit", varEditGoal.Title, "")
      HintText: |-
        ="e.g. Complete API Development"
      X: =956
      Y: =156
      Width: =390
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowGoalPanel = true
- lblCapGoalDue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Due date *"
      X: =956
      Y: =202
      Width: =190
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- lblCapGoalStatus:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Status *"
      X: =1156
      Y: =202
      Width: =190
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- dpGoalDue:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: |-
        =If(varGoalPanelMode = "Edit", varEditGoal.DueDate, Today())
      X: =956
      Y: =222
      Width: =190
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowGoalPanel = true
- ddGoalFormStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =Choices(GrowthTracker.GoalStatus)
      Default: |-
        =If(varGoalPanelMode = "Edit", varEditGoal.GoalStatus.Value, "")
      X: =1156
      Y: =222
      Width: =190
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowGoalPanel = true
- lblCapGoalProgress:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Progress (0 to 100) *"
      X: =956
      Y: =268
      Width: =390
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- txtGoalProgress:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =If(varGoalPanelMode = "Edit", Text(varEditGoal.Progress), "0")
      HintText: |-
        ="e.g. 60"
      X: =956
      Y: =288
      Width: =190
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowGoalPanel = true
- lblGoalMessage:
    Control: Label@2.5.1
    Properties:
      Text: =varGoalMessage
      X: =956
      Y: =340
      Width: =390
      Height: =44
      Size: =12
      Color: =varRed
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowGoalPanel = true
- btnGoalSave:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Save"
      X: =956
      Y: =690
      Width: =190
      Height: =44
      Fill: =varIndigo
      Color: =Color.White
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =If(
            varGoalPanelMode = "New" && IsBlank(ddGoalEmployee.Selected.Id),
            Set(varGoalMessage, "Please choose an employee."),
            IsBlank(Trim(txtGoalTitle.Text)),
            Set(varGoalMessage, "Please enter a goal title."),
            IsBlank(IfError(Value(Trim(txtGoalProgress.Text)), Blank())) || IfError(Value(Trim(txtGoalProgress.Text)), Blank()) < 0 || IfError(Value(Trim(txtGoalProgress.Text)), Blank()) > 100,
            Set(varGoalMessage, "Progress must be a number from 0 to 100."),
            varGoalPanelMode = "New" && !IsBlank(LookUp(GrowthTracker, EmployeeID = ddGoalEmployee.Selected.Id && Title = Trim(txtGoalTitle.Text))),
            Set(varGoalMessage, "This employee already has a goal with that title."),
            If(
                varGoalPanelMode = "New",
                Patch(GrowthTracker, Defaults(GrowthTracker), {EmployeeID: ddGoalEmployee.Selected.Id, Title: Trim(txtGoalTitle.Text), DueDate: dpGoalDue.SelectedDate, GoalStatus: {Value: ddGoalFormStatus.Selected.Value}, Progress: Value(Trim(txtGoalProgress.Text))}),
                Patch(GrowthTracker, varEditGoal, {Title: Trim(txtGoalTitle.Text), DueDate: dpGoalDue.SelectedDate, GoalStatus: {Value: ddGoalFormStatus.Selected.Value}, Progress: Value(Trim(txtGoalProgress.Text))})
            );
            If(
                IsEmpty(Errors(GrowthTracker)),
                Set(varShowGoalPanel, false);
                Set(varGoalMessage, "");
                Notify("Goal saved successfully.", NotificationType.Success),
                Set(varGoalMessage, "Could not save: " & First(Errors(GrowthTracker)).Message)
            )
        )
      HoverFill: |-
        =ColorFade(varIndigo, -0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      Visible: =varShowGoalPanel = true
- btnGoalCancel:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Cancel"
      X: =1156
      Y: =690
      Width: =190
      Height: =44
      Fill: |-
        =RGBA(241, 245, 249, 1)
      Color: =varText
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Set(varShowGoalPanel, false); Set(varGoalMessage, "")
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      Visible: =varShowGoalPanel = true
