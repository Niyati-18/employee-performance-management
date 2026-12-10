- rectSidebarED:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =240
      Height: =768
      Fill: =varNavy
- lblAppNameED:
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
- lblAppTagED:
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
- lblUserNameED:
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
- lblUserEmailED:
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
- btnNavDashboardED:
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
- btnNavEmployeesED:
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
- btnNavDetailsED:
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
- btnNavAttendanceED:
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
- btnNavPerformanceED:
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
- btnNavGoalsED:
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
- lblPageTitleED:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Employee Details"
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
- lblPageSubtitleED:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Profile, attendance, performance and goals for one employee."
      X: =272
      Y: =62
      Width: =600
      Height: =26
      Size: =13
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- ddEmployeePicker:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =SortByColumns(ForAll(PeoplePulse, {Value: Title & " (" & EmployeeID & ")", Id: EmployeeID}), "Value", SortOrder.Ascending)
      Default: |-
        =varSelectedEmployee.Title & " (" & varSelectedEmployee.EmployeeID & ")"
      OnChange: |-
        =Set(varSelectedEmployee, LookUp(PeoplePulse, EmployeeID = ddEmployeePicker.Selected.Id))
      X: =880
      Y: =28
      Width: =300
      Height: =40
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
- btnBackToList:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Back to list"
      X: =1196
      Y: =28
      Width: =140
      Height: =40
      Fill: |-
        =RGBA(241, 245, 249, 1)
      Color: =varText
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Navigate(scrEmployeeList, ScreenTransition.Fade)
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectProfileCard:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =100
      Width: =1064
      Height: =150
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- btnAvatar:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        =Upper(Left(varSelectedEmployee.Title, 1)) & Upper(Left(Last(Split(varSelectedEmployee.Title, " ")).Value, 1))
      X: =292
      Y: =120
      Width: =72
      Height: =72
      Fill: =varIndigo
      Color: =Color.White
      Size: =24
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: =false
      HoverFill: =varIndigo
      RadiusTopLeft: =36
      RadiusTopRight: =36
      RadiusBottomLeft: =36
      RadiusBottomRight: =36
      FontWeight: =FontWeight.Bold
      PressedFill: =varIndigo
- lblProfileName:
    Control: Label@2.5.1
    Properties:
      Text: =varSelectedEmployee.Title
      X: =384
      Y: =114
      Width: =500
      Height: =40
      Size: =24
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblProfileRole:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =varSelectedEmployee.Designation & " · " & varSelectedEmployee.Department.Value & " Department"
      X: =384
      Y: =154
      Width: =500
      Height: =24
      Size: =13
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblProfileStatus:
    Control: Label@2.5.1
    Properties:
      Text: =varSelectedEmployee.EmploymentStatus.Value
      X: =384
      Y: =186
      Width: =110
      Height: =26
      Size: =11
      Color: |-
        =Switch(varSelectedEmployee.EmploymentStatus.Value, "Active", varGreen, "On Leave", varAmber, varMuted)
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Center
      Fill: |-
        =ColorFade(Switch(varSelectedEmployee.EmploymentStatus.Value, "Active", varGreen, "On Leave", varAmber, varMuted), 0.88)
- lblFactCapId:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="EMPLOYEE ID"
      X: =700
      Y: =116
      Width: =120
      Height: =16
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactValId:
    Control: Label@2.5.1
    Properties:
      Text: =varSelectedEmployee.EmployeeID
      X: =700
      Y: =132
      Width: =120
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactCapJoined:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="JOINING DATE"
      X: =830
      Y: =116
      Width: =150
      Height: =16
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactValJoined:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(IsBlank(varSelectedEmployee.JoiningDate), "--", Text(varSelectedEmployee.JoiningDate, "dd mmm yyyy"))
      X: =830
      Y: =132
      Width: =150
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactCapTenure:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="TENURE"
      X: =990
      Y: =116
      Width: =150
      Height: =16
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactValTenure:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(IsBlank(varSelectedEmployee.JoiningDate), "--", With({m: DateDiff(varSelectedEmployee.JoiningDate, Today(), TimeUnit.Months)}, Int(m / 12) & " yrs " & Mod(m, 12) & " mos"))
      X: =990
      Y: =132
      Width: =150
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactCapEmail:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="EMAIL"
      X: =700
      Y: =176
      Width: =290
      Height: =16
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactValEmail:
    Control: Label@2.5.1
    Properties:
      Text: =varSelectedEmployee.Email
      X: =700
      Y: =192
      Width: =290
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactCapManager:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="MANAGER EMAIL"
      X: =1000
      Y: =176
      Width: =320
      Height: =16
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblFactValManager:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(IsBlank(varSelectedEmployee.ManagerEmail), "--", varSelectedEmployee.ManagerEmail)
      X: =1000
      Y: =192
      Width: =320
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- rectSumAtt:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =266
      Width: =344
      Height: =118
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectSumAttAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =266
      Width: =5
      Height: =118
      Fill: =varIndigo
- lblSumAttTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Days Present"
      X: =294
      Y: =278
      Width: =300
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblSumAttValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID, AttendanceStatus = "Present")) & " / " & CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID))
      X: =294
      Y: =300
      Width: =300
      Height: =46
      Size: =32
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblSumAttSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="WFH: " & CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID, AttendanceStatus = "Work From Home")) & " · Half day: " & CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID, AttendanceStatus = "Half Day")) & " · Absent: " & CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID, AttendanceStatus = "Absent")) & " · Leave: " & CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID, AttendanceStatus = "Leave"))
      X: =294
      Y: =350
      Width: =312
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectSumPerf:
    Control: Rectangle@2.3.0
    Properties:
      X: =632
      Y: =266
      Width: =344
      Height: =118
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectSumPerfAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =632
      Y: =266
      Width: =5
      Height: =118
      Fill: =varTeal
- lblSumPerfTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Latest Performance Score"
      X: =654
      Y: =278
      Width: =300
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblSumPerfValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({r: First(SortByColumns(Filter(PerformanceInsights, EmployeeID = varSelectedEmployee.EmployeeID), "ReviewDate", SortOrder.Descending))}, If(IsBlank(r), "--", r.OverallScore))
      X: =654
      Y: =300
      Width: =300
      Height: =46
      Size: =32
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblSumPerfSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({r: First(SortByColumns(Filter(PerformanceInsights, EmployeeID = varSelectedEmployee.EmployeeID), "ReviewDate", SortOrder.Descending))}, If(IsBlank(r), "No reviews yet", r.PerformanceRating.Value & " · " & CountRows(Filter(PerformanceInsights, EmployeeID = varSelectedEmployee.EmployeeID)) & " review(s)"))
      X: =654
      Y: =350
      Width: =312
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectSumGoal:
    Control: Rectangle@2.3.0
    Properties:
      X: =992
      Y: =266
      Width: =344
      Height: =118
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectSumGoalAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =992
      Y: =266
      Width: =5
      Height: =118
      Fill: =varGreen
- lblSumGoalTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Goals Completed"
      X: =1014
      Y: =278
      Width: =300
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblSumGoalValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(GrowthTracker, EmployeeID = varSelectedEmployee.EmployeeID, GoalStatus.Value = "Completed")) & " / " & CountRows(Filter(GrowthTracker, EmployeeID = varSelectedEmployee.EmployeeID))
      X: =1014
      Y: =300
      Width: =300
      Height: =46
      Size: =32
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblSumGoalSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(CountRows(Filter(GrowthTracker, EmployeeID = varSelectedEmployee.EmployeeID)) = 0, "No goals yet", "Average progress: " & Round(Average(Filter(GrowthTracker, EmployeeID = varSelectedEmployee.EmployeeID), Progress), 0) & "%")
      X: =1014
      Y: =350
      Width: =312
      Height: =24
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttCard:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =400
      Width: =400
      Height: =350
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblAttCardTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Attendance History"
      X: =292
      Y: =412
      Width: =360
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrDate:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="DATE"
      X: =292
      Y: =456
      Width: =92
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrStatus:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="STATUS"
      X: =388
      Y: =456
      Width: =96
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrIn:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="CHECK-IN"
      X: =488
      Y: =456
      Width: =80
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrOut:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="CHECK-OUT"
      X: =572
      Y: =456
      Width: =80
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- galAttendanceHistory:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Items: |-
        =SortByColumns(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID), "AttendanceDate", SortOrder.Descending)
      X: =292
      Y: =480
      Width: =360
      Height: =260
      TemplateSize: =40
      TemplatePadding: =0
      Fill: =Color.Transparent
    Children:
      - lblAttDate:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Text(ThisItem.AttendanceDate, "dd mmm yyyy")
            X: =0
            Y: =0
            Width: =92
            Height: =40
            Size: =11
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblAttStatus:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.AttendanceStatus
            X: =96
            Y: =9
            Width: =96
            Height: =22
            Size: =10
            Color: |-
              =Switch(ThisItem.AttendanceStatus, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Fill: |-
              =ColorFade(Switch(ThisItem.AttendanceStatus, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey), 0.88)
      - lblAttIn:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =If(IsBlank(ThisItem.CheckIn), "--", Text(ThisItem.CheckIn, "hh:mm AM/PM"))
            X: =196
            Y: =0
            Width: =80
            Height: =40
            Size: =11
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblAttOut:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =If(IsBlank(ThisItem.CheckOut), "--", Text(ThisItem.CheckOut, "hh:mm AM/PM"))
            X: =280
            Y: =0
            Width: =80
            Height: =40
            Size: =11
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - rectAttRowLine:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =39
            Width: =360
            Height: =1
            Fill: =varBorder
- lblAttEmpty:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No attendance records for this employee."
      X: =292
      Y: =560
      Width: =360
      Height: =40
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(AttendanceLog, EmployeeID = varSelectedEmployee.EmployeeID)) = 0
- rectRevCard:
    Control: Rectangle@2.3.0
    Properties:
      X: =688
      Y: =400
      Width: =300
      Height: =350
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblRevCardTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Performance Reviews"
      X: =708
      Y: =412
      Width: =260
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevHdrDate:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="REVIEW DATE"
      X: =708
      Y: =456
      Width: =90
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevHdrScore:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="SCORE"
      X: =802
      Y: =456
      Width: =50
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevHdrRating:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="RATING"
      X: =856
      Y: =456
      Width: =112
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- galReviews:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Items: |-
        =SortByColumns(Filter(PerformanceInsights, EmployeeID = varSelectedEmployee.EmployeeID), "ReviewDate", SortOrder.Descending)
      X: =708
      Y: =480
      Width: =260
      Height: =260
      TemplateSize: =40
      TemplatePadding: =0
      Fill: =Color.Transparent
    Children:
      - lblRevDate:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Text(ThisItem.ReviewDate, "dd mmm yyyy")
            X: =0
            Y: =0
            Width: =90
            Height: =40
            Size: =11
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblRevScore:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.OverallScore
            X: =94
            Y: =0
            Width: =50
            Height: =40
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblRevRating:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.PerformanceRating.Value
            X: =148
            Y: =9
            Width: =112
            Height: =22
            Size: =10
            Color: |-
              =Switch(ThisItem.PerformanceRating.Value, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Fill: |-
              =ColorFade(Switch(ThisItem.PerformanceRating.Value, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo), 0.88)
      - rectRevRowLine:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =39
            Width: =260
            Height: =1
            Fill: =varBorder
- lblRevEmpty:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No performance reviews yet."
      X: =708
      Y: =560
      Width: =260
      Height: =40
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(PerformanceInsights, EmployeeID = varSelectedEmployee.EmployeeID)) = 0
- rectGoalCard:
    Control: Rectangle@2.3.0
    Properties:
      X: =1004
      Y: =400
      Width: =332
      Height: =350
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblGoalCardTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Goals & Progress"
      X: =1024
      Y: =412
      Width: =292
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalHdr:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="GOAL, DUE DATE AND PROGRESS"
      X: =1024
      Y: =456
      Width: =292
      Height: =22
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- galGoals:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Items: |-
        =SortByColumns(Filter(GrowthTracker, EmployeeID = varSelectedEmployee.EmployeeID), "DueDate", SortOrder.Ascending)
      X: =1024
      Y: =480
      Width: =292
      Height: =260
      TemplateSize: =72
      TemplatePadding: =0
      Fill: =Color.Transparent
    Children:
      - lblGoalName:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.Title
            X: =0
            Y: =2
            Width: =292
            Height: =22
            Size: =12
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblGoalDue:
          Control: Label@2.5.1
          Properties:
            Text: |-
              ="Due " & Text(ThisItem.DueDate, "dd mmm yyyy")
            X: =0
            Y: =24
            Width: =292
            Height: =18
            Size: =10
            Color: =varMuted
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - rectGoalTrack:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =50
            Width: =170
            Height: =8
            Fill: |-
              =RGBA(226, 232, 240, 1)
      - rectGoalFill:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =50
            Width: |-
              =170 * Min(100, Max(0, Coalesce(ThisItem.Progress, 0))) / 100
            Height: =8
            Fill: |-
              =Switch(ThisItem.GoalStatus.Value, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      - lblGoalPct:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Coalesce(ThisItem.Progress, 0) & "%"
            X: =176
            Y: =44
            Width: =40
            Height: =20
            Size: =11
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblGoalStatus:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.GoalStatus.Value
            X: =220
            Y: =42
            Width: =72
            Height: =22
            Size: =10
            Color: |-
              =Switch(ThisItem.GoalStatus.Value, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Fill: |-
              =ColorFade(Switch(ThisItem.GoalStatus.Value, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal), 0.88)
      - rectGoalRowLine:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =71
            Width: =292
            Height: =1
            Fill: =varBorder
- lblGoalEmpty:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No goals assigned yet."
      X: =1024
      Y: =560
      Width: =292
      Height: =40
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(GrowthTracker, EmployeeID = varSelectedEmployee.EmployeeID)) = 0
