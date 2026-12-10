- rectSidebarAT:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =240
      Height: =768
      Fill: =varNavy
- lblAppNameAT:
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
- lblAppTagAT:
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
- lblUserNameAT:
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
- lblUserEmailAT:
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
- btnNavDashboardAT:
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
- btnNavEmployeesAT:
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
- btnNavDetailsAT:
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
- btnNavAttendanceAT:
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
- btnNavPerformanceAT:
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
- btnNavGoalsAT:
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
- lblPageTitleAT:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Attendance"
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
- lblPageSubtitleAT:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Search, filter and manage daily attendance records."
      X: =272
      Y: =62
      Width: =700
      Height: =26
      Size: =13
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttFilterBar:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =100
      Width: =1064
      Height: =72
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- txtAttSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =""
      HintText: |-
        ="Search by name or Employee ID"
      X: =292
      Y: =116
      Width: =300
      Height: =40
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
- ddAttStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =Ungroup(Table({G: ["All Statuses"]}, {G: SortByColumns(Distinct(AttendanceLog, AttendanceStatus), "Value", SortOrder.Ascending)}), G)
      Default: |-
        ="All Statuses"
      X: =608
      Y: =116
      Width: =190
      Height: =40
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
- dpAttDate:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: =Today()
      X: =814
      Y: =116
      Width: =170
      Height: =40
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      OnChange: |-
        =Set(varAttDate, dpAttDate.SelectedDate)
- btnAnyDate:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        =If(IsBlank(varAttDate), "Any date: On", "Any date")
      X: =992
      Y: =116
      Width: =100
      Height: =40
      Fill: |-
        =If(IsBlank(varAttDate), varIndigo, RGBA(241, 245, 249, 1))
      Color: |-
        =If(IsBlank(varAttDate), Color.White, varText)
      Size: =11
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Set(varAttDate, Blank()); Reset(dpAttDate)
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- btnAttReset:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="Reset filters"
      X: =1108
      Y: =116
      Width: =208
      Height: =40
      Fill: |-
        =RGBA(241, 245, 249, 1)
      Color: =varText
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Reset(txtAttSearch); Reset(ddAttStatus); Set(varAttDate, Blank()); Reset(dpAttDate)
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectAttPresent:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectAttPresentAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =184
      Width: =5
      Height: =92
      Fill: =varGreen
- lblAttPresentTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Present"
      X: =292
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblAttPresentValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Present"))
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
- lblAttPresentSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({x: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Present")), t: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate)))}, Round(100 * x / Max(1, t), 0) & "% of records")
      X: =292
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttWfh:
    Control: Rectangle@2.3.0
    Properties:
      X: =542
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectAttWfhAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =542
      Y: =184
      Width: =5
      Height: =92
      Fill: =varIndigo
- lblAttWfhTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Work From Home"
      X: =562
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblAttWfhValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Work From Home"))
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
- lblAttWfhSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({x: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Work From Home")), t: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate)))}, Round(100 * x / Max(1, t), 0) & "% of records")
      X: =562
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttHalf:
    Control: Rectangle@2.3.0
    Properties:
      X: =812
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectAttHalfAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =812
      Y: =184
      Width: =5
      Height: =92
      Fill: =varAmber
- lblAttHalfTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Half Day"
      X: =832
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblAttHalfValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Half Day"))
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
- lblAttHalfSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({x: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Half Day")), t: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate)))}, Round(100 * x / Max(1, t), 0) & "% of records")
      X: =832
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttAway:
    Control: Rectangle@2.3.0
    Properties:
      X: =1082
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectAttAwayAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =1082
      Y: =184
      Width: =5
      Height: =92
      Fill: =varRed
- lblAttAwayTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Absent / Leave"
      X: =1102
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblAttAwayValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Absent")) + CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Leave"))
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
- lblAttAwaySub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({x: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Absent")) + CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && AttendanceStatus = "Leave")), t: CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate)))}, Round(100 * x / Max(1, t), 0) & "% of records")
      X: =1102
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblAttCount:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Showing " & CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && (ddAttStatus.Selected.Value = "All Statuses" || AttendanceStatus = ddAttStatus.Selected.Value))) & " of " & CountRows(AttendanceLog) & " records" & If(IsBlank(varAttDate), "", " on " & Text(varAttDate, "dd mmm yyyy"))
      X: =272
      Y: =284
      Width: =900
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttTable:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =312
      Width: =1064
      Height: =438
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectAttTableHeader:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =312
      Width: =1064
      Height: =36
      Fill: |-
        =RGBA(241, 245, 249, 1)
- lblAttHdrName:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="EMPLOYEE"
      X: =292
      Y: =312
      Width: =180
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrId:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="ID"
      X: =480
      Y: =312
      Width: =80
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrDate:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="DATE"
      X: =568
      Y: =312
      Width: =110
      Height: =36
      Size: =11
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
      X: =686
      Y: =312
      Width: =110
      Height: =36
      Size: =11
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
      X: =808
      Y: =312
      Width: =90
      Height: =36
      Size: =11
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
      X: =906
      Y: =312
      Width: =90
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrRemarks:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="REMARKS"
      X: =1004
      Y: =312
      Width: =220
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttHdrAction:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="ACTION"
      X: =1248
      Y: =312
      Width: =70
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttNoRecords:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No attendance records match your search or filters."
      X: =272
      Y: =500
      Width: =1064
      Height: =40
      Size: =14
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && (ddAttStatus.Selected.Value = "All Statuses" || AttendanceStatus = ddAttStatus.Selected.Value))) = 0
- galAttendance:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Items: |-
        =SortByColumns(Filter(AttendanceLog, (IsBlank(txtAttSearch.Text) || StartsWith(Title, txtAttSearch.Text) || StartsWith(EmployeeID, txtAttSearch.Text)) && (IsBlank(varAttDate) || AttendanceDate = varAttDate) && (ddAttStatus.Selected.Value = "All Statuses" || AttendanceStatus = ddAttStatus.Selected.Value)), "AttendanceDate", SortOrder.Descending)
      OnSelect: |-
        =Set(varSelectedEmployee, LookUp(PeoplePulse, EmployeeID = ThisItem.EmployeeID)); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      X: =272
      Y: =348
      Width: =1064
      Height: =392
      TemplateSize: =48
      TemplatePadding: =0
      Fill: =Color.Transparent
    Children:
      - lblAttName:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.Title
            X: =20
            Y: =0
            Width: =180
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblAttId:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.EmployeeID
            X: =208
            Y: =0
            Width: =80
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblAttDate:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Text(ThisItem.AttendanceDate, "dd mmm yyyy")
            X: =296
            Y: =0
            Width: =110
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblAttStatus:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.AttendanceStatus
            X: =414
            Y: =12
            Width: =110
            Height: =24
            Size: =11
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
            X: =536
            Y: =0
            Width: =90
            Height: =48
            Size: =12
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblAttOut:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =If(IsBlank(ThisItem.CheckOut), "--", Text(ThisItem.CheckOut, "hh:mm AM/PM"))
            X: =634
            Y: =0
            Width: =90
            Height: =48
            Size: =12
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblAttRemarks:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =If(IsBlank(ThisItem.Remarks), "--", ThisItem.Remarks)
            X: =732
            Y: =0
            Width: =230
            Height: =48
            Size: =12
            Color: =varMuted
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - btnEditAtt:
          Control: Classic/Button@2.2.0
          Properties:
            Text: |-
              ="Edit"
            X: =976
            Y: =8
            Width: =70
            Height: =32
            Fill: |-
              =ColorFade(varIndigo, 0.9)
            Color: =varIndigo
            Size: =13
            Font: |-
              =Font.'Segoe UI'
            BorderThickness: =0
            OnSelect: |-
              =Set(varAttPanelMode, "Edit");
              Set(varEditAtt, ThisItem);
              Set(varAttMessage, "");
              Reset(ddAttEmployee); Reset(dpAttFormDate); Reset(ddAttFormStatus); Reset(txtAttIn); Reset(txtAttOut); Reset(txtAttRemarks);
              Set(varShowAttPanel, true)
            HoverFill: |-
              =ColorFade(varIndigo, 0.8)
            RadiusTopLeft: =6
            RadiusTopRight: =6
            RadiusBottomLeft: =6
            RadiusBottomRight: =6
      - rectAttRowLine:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =47
            Width: =1064
            Height: =1
            Fill: =varBorder
- btnAddAttendance:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="+ Add attendance"
      X: =1126
      Y: =28
      Width: =210
      Height: =40
      Fill: =varIndigo
      Color: =Color.White
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      BorderThickness: =0
      OnSelect: |-
        =Set(varAttPanelMode, "New");
        Set(varAttMessage, "");
        Reset(ddAttEmployee); Reset(dpAttFormDate); Reset(ddAttFormStatus); Reset(txtAttIn); Reset(txtAttOut); Reset(txtAttRemarks);
        Set(varShowAttPanel, true)
      HoverFill: |-
        =ColorFade(varIndigo, -0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectAttPanelShade:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =1366
      Height: =768
      Fill: |-
        =RGBA(15, 23, 42, 0.45)
      Visible: =varShowAttPanel = true
- rectAttPanel:
    Control: Rectangle@2.3.0
    Properties:
      X: =936
      Y: =0
      Width: =430
      Height: =768
      Fill: =Color.White
      Visible: =varShowAttPanel = true
- lblAttPanelTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(varAttPanelMode = "Edit", "Edit attendance", "Add attendance")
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
      Visible: =varShowAttPanel = true
- lblCapAttEmp:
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
      Visible: =varShowAttPanel = true
- ddAttEmployee:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =SortByColumns(ForAll(PeoplePulse, {Value: Title & " (" & EmployeeID & ")", Id: EmployeeID, Nm: Title}), "Value", SortOrder.Ascending)
      Default: |-
        =If(varAttPanelMode = "Edit", varEditAtt.Title & " (" & varEditAtt.EmployeeID & ")", "")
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
      Visible: =varShowAttPanel = true
      DisplayMode: |-
        =If(varAttPanelMode = "Edit", DisplayMode.View, DisplayMode.Edit)
- lblCapAttDate:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Date *"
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
      Visible: =varShowAttPanel = true
- dpAttFormDate:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: |-
        =If(varAttPanelMode = "Edit", varEditAtt.AttendanceDate, Today())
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
      Visible: =varShowAttPanel = true
- lblCapAttStatus:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Status *"
      X: =956
      Y: =202
      Width: =390
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowAttPanel = true
- ddAttFormStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =["Present", "Work From Home", "Half Day", "Absent", "Leave"]
      Default: |-
        =If(varAttPanelMode = "Edit", varEditAtt.AttendanceStatus, "Present")
      X: =956
      Y: =222
      Width: =390
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowAttPanel = true
- lblCapAttIn:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Check-in (24h)"
      X: =956
      Y: =268
      Width: =190
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowAttPanel = true
- lblCapAttOut:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Check-out (24h)"
      X: =1156
      Y: =268
      Width: =190
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowAttPanel = true
- txtAttIn:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =If(varAttPanelMode = "Edit" && !IsBlank(varEditAtt.CheckIn), Text(varEditAtt.CheckIn, "HH:mm"), "")
      HintText: |-
        ="09:00"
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
      Visible: =varShowAttPanel = true
- txtAttOut:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =If(varAttPanelMode = "Edit" && !IsBlank(varEditAtt.CheckOut), Text(varEditAtt.CheckOut, "HH:mm"), "")
      HintText: |-
        ="18:00"
      X: =1156
      Y: =288
      Width: =190
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowAttPanel = true
- lblCapAttRemarks:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Remarks"
      X: =956
      Y: =334
      Width: =390
      Height: =18
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowAttPanel = true
- txtAttRemarks:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =If(varAttPanelMode = "Edit", varEditAtt.Remarks, "")
      HintText: |-
        ="e.g. Regular working day"
      X: =956
      Y: =354
      Width: =390
      Height: =38
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      BorderColor: =varBorder
      Fill: =Color.White
      Visible: =varShowAttPanel = true
- lblAttHint:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Use 24-hour time such as 09:00 or 18:30. Leave times empty for Absent or Leave."
      X: =956
      Y: =402
      Width: =390
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Visible: =varShowAttPanel = true
- lblAttMessage:
    Control: Label@2.5.1
    Properties:
      Text: =varAttMessage
      X: =956
      Y: =450
      Width: =390
      Height: =44
      Size: =12
      Color: =varRed
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowAttPanel = true
- btnAttSave:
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
            varAttPanelMode = "New" && IsBlank(ddAttEmployee.Selected.Id),
            Set(varAttMessage, "Please choose an employee."),
            !IsBlank(Trim(txtAttIn.Text)) && IsBlank(IfError(DateTimeValue(Text(dpAttFormDate.SelectedDate, "yyyy-mm-dd") & " " & Trim(txtAttIn.Text)), Blank())),
            Set(varAttMessage, "Check-in must look like 09:00 (24-hour time)."),
            !IsBlank(Trim(txtAttOut.Text)) && IsBlank(IfError(DateTimeValue(Text(dpAttFormDate.SelectedDate, "yyyy-mm-dd") & " " & Trim(txtAttOut.Text)), Blank())),
            Set(varAttMessage, "Check-out must look like 18:00 (24-hour time)."),
            varAttPanelMode = "New" && !IsBlank(LookUp(AttendanceLog, EmployeeID = ddAttEmployee.Selected.Id && AttendanceDate = dpAttFormDate.SelectedDate)),
            Set(varAttMessage, "This employee already has a record for that date."),
            If(
                varAttPanelMode = "New",
                Patch(AttendanceLog, Defaults(AttendanceLog), {Title: ddAttEmployee.Selected.Nm, EmployeeID: ddAttEmployee.Selected.Id, AttendanceDate: dpAttFormDate.SelectedDate, AttendanceStatus: ddAttFormStatus.Selected.Value, CheckIn: If(IsBlank(Trim(txtAttIn.Text)), Blank(), DateTimeValue(Text(dpAttFormDate.SelectedDate, "yyyy-mm-dd") & " " & Trim(txtAttIn.Text))), CheckOut: If(IsBlank(Trim(txtAttOut.Text)), Blank(), DateTimeValue(Text(dpAttFormDate.SelectedDate, "yyyy-mm-dd") & " " & Trim(txtAttOut.Text))), Remarks: Trim(txtAttRemarks.Text)}),
                Patch(AttendanceLog, varEditAtt, {AttendanceDate: dpAttFormDate.SelectedDate, AttendanceStatus: ddAttFormStatus.Selected.Value, CheckIn: If(IsBlank(Trim(txtAttIn.Text)), Blank(), DateTimeValue(Text(dpAttFormDate.SelectedDate, "yyyy-mm-dd") & " " & Trim(txtAttIn.Text))), CheckOut: If(IsBlank(Trim(txtAttOut.Text)), Blank(), DateTimeValue(Text(dpAttFormDate.SelectedDate, "yyyy-mm-dd") & " " & Trim(txtAttOut.Text))), Remarks: Trim(txtAttRemarks.Text)})
            );
            If(
                IsEmpty(Errors(AttendanceLog)),
                Set(varShowAttPanel, false);
                Set(varAttMessage, "");
                Notify("Attendance saved successfully.", NotificationType.Success),
                Set(varAttMessage, "Could not save: " & First(Errors(AttendanceLog)).Message)
            )
        )
      HoverFill: |-
        =ColorFade(varIndigo, -0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      Visible: =varShowAttPanel = true
- btnAttCancel:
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
        =Set(varShowAttPanel, false); Set(varAttMessage, "")
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      Visible: =varShowAttPanel = true
