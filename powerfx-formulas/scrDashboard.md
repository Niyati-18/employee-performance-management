- rectSidebar:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varNavy
      Height: =768
      Width: =240
- lblAppName:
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
- lblAppTag:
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
- lblUserName:
    Control: Label@2.5.1
    Properties:
      Color: =Color.White
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =User().FullName
      Width: =192
      X: =24
      Y: =690
- lblUserEmail:
    Control: Label@2.5.1
    Properties:
      Color: =varGrey
      Font: =Font.'Segoe UI'
      Height: =26
      Size: =10
      Text: =User().Email
      Width: =216
      X: =24
      Y: =714
- btnNavDashboard:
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
- btnNavEmployees:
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
- btnNavDetails:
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
- btnNavAttendance:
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
- btnNavPerformance:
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
- btnNavGoals:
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
- lblPageTitle:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Size: =28
      Text: ="Dashboard"
      Width: =600
      X: =272
      Y: =22
- lblPageSubtitle:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =26
      Text: |-
        =If(
            IsBlank(User().FullName),
            "Welcome back! Here is your workforce overview.",
            "Welcome back, " &
            First(Split(User().FullName, " ")).Value &
            "! Here is your workforce overview."
        )
      Width: =700
      X: =272
      Y: =62
- btnRefresh:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =Color.White
      Fill: =varIndigo
      Font: =Font.'Segoe UI'
      HoverFill: =ColorFade(varIndigo, -0.15)
      OnSelect: =Refresh(PeoplePulse); Refresh(AttendanceLog); Refresh(PerformanceInsights); Refresh(GrowthTracker)
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      RadiusTopLeft: =8
      RadiusTopRight: =8
      Size: =13
      Text: ="Refresh data"
      Width: =150
      X: =1186
      Y: =28
- rectKpi1:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =112
      Width: =254
      X: =272
      Y: =110
- rectKpi1Icon:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =ColorFade(varIndigo, 0.85)
      Height: =44
      Width: =44
      X: =292
      Y: =130
- icoKpi1:
    Control: Classic/Icon@2.5.0
    Properties:
      Color: =varIndigo
      Height: =24
      Icon: =Icon.People
      Width: =24
      X: =302
      Y: =140
- lblKpi1Title:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =12
      Text: ="Total Employees"
      Width: =166
      X: =348
      Y: =128
- lblKpi1Value:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =44
      Size: =30
      Text: =CountRows(PeoplePulse)
      Width: =166
      X: =348
      Y: =150
- lblKpi1Sub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: ="Records in PeoplePulse"
      Width: =222
      X: =292
      Y: =190
- rectKpi2:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =112
      Width: =254
      X: =542
      Y: =110
- rectKpi2Icon:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =ColorFade(varGreen, 0.85)
      Height: =44
      Width: =44
      X: =562
      Y: =130
- icoKpi2:
    Control: Classic/Icon@2.5.0
    Properties:
      Color: =varGreen
      Height: =24
      Icon: =Icon.Check
      Width: =24
      X: =572
      Y: =140
- lblKpi2Title:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =12
      Text: ="Active Employees"
      Width: =166
      X: =618
      Y: =128
- lblKpi2Value:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =44
      Size: =30
      Text: =CountIf(PeoplePulse, EmploymentStatus.Value = "Active")
      Width: =166
      X: =618
      Y: =150
- lblKpi2Sub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: =If(CountRows(PeoplePulse) = 0, "0% of workforce", Round(CountIf(PeoplePulse, EmploymentStatus.Value = "Active") / CountRows(PeoplePulse) * 100, 0) & "% of workforce")
      Width: =222
      X: =562
      Y: =190
- rectKpi3:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =112
      Width: =254
      X: =812
      Y: =110
- rectKpi3Icon:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =ColorFade(varAmber, 0.85)
      Height: =44
      Width: =44
      X: =832
      Y: =130
- icoKpi3:
    Control: Classic/Icon@2.5.0
    Properties:
      Color: =varAmber
      Height: =24
      Icon: =Icon.Clock
      Width: =24
      X: =842
      Y: =140
- lblKpi3Title:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =12
      Text: ="Employees on Leave"
      Width: =166
      X: =888
      Y: =128
- lblKpi3Value:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =44
      Size: =30
      Text: =CountIf(PeoplePulse, EmploymentStatus.Value = "On Leave")
      Width: =166
      X: =888
      Y: =150
- lblKpi3Sub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: |-
        ="Inactive: " & CountIf(PeoplePulse, EmploymentStatus.Value = "Inactive")
      Width: =222
      X: =832
      Y: =190
- rectKpi4:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =112
      Width: =254
      X: =1082
      Y: =110
- rectKpi4Icon:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =ColorFade(varTeal, 0.85)
      Height: =44
      Width: =44
      X: =1102
      Y: =130
- icoKpi4:
    Control: Classic/Icon@2.5.0
    Properties:
      Color: =varTeal
      Height: =24
      Icon: =Icon.Bookmark
      Width: =24
      X: =1112
      Y: =140
- lblKpi4Title:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =12
      Text: ="Avg Performance Score"
      Width: =178
      X: =1158
      Y: =128
- lblKpi4Value:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =44
      Size: =30
      Text: =If(IsEmpty(PerformanceInsights), "--", Text(Average(PerformanceInsights, OverallScore), "0.0"))
      Width: =166
      X: =1158
      Y: =150
- lblKpi4Sub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: ="Out of 100"
      Width: =222
      X: =1102
      Y: =190
- rectCardDept:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =240
      Width: =524
      X: =272
      Y: =242
- lblDeptTitle:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =28
      Size: =16
      Text: ="Department Distribution"
      Width: =400
      X: =292
      Y: =254
- lblDeptSub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: ="Employees per department"
      Width: =400
      X: =292
      Y: =280
- lblDeptName1:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PeoplePulse.Department), 1).Value, "")
      Width: =136
      X: =292
      Y: =314
- rectDeptTrack1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblDeptName1.Text <> ""
      Width: =290
      X: =428
      Y: =320
- rectDeptFill1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =12
      Visible: =lblDeptName1.Text <> ""
      Width: =290 * CountIf(PeoplePulse, Department.Value = lblDeptName1.Text) / Max(1, CountRows(PeoplePulse))
      X: =428
      Y: =320
- lblDeptValue1:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblDeptName1.Text = "", "", CountIf(PeoplePulse, Department.Value = lblDeptName1.Text))
      Width: =48
      X: =728
      Y: =314
- lblDeptName2:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PeoplePulse.Department), 2).Value, "")
      Width: =136
      X: =292
      Y: =341
- rectDeptTrack2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblDeptName2.Text <> ""
      Width: =290
      X: =428
      Y: =347
- rectDeptFill2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =12
      Visible: =lblDeptName2.Text <> ""
      Width: =290 * CountIf(PeoplePulse, Department.Value = lblDeptName2.Text) / Max(1, CountRows(PeoplePulse))
      X: =428
      Y: =347
- lblDeptValue2:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblDeptName2.Text = "", "", CountIf(PeoplePulse, Department.Value = lblDeptName2.Text))
      Width: =48
      X: =728
      Y: =341
- lblDeptName3:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PeoplePulse.Department), 3).Value, "")
      Width: =136
      X: =292
      Y: =368
- rectDeptTrack3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblDeptName3.Text <> ""
      Width: =290
      X: =428
      Y: =374
- rectDeptFill3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =12
      Visible: =lblDeptName3.Text <> ""
      Width: =290 * CountIf(PeoplePulse, Department.Value = lblDeptName3.Text) / Max(1, CountRows(PeoplePulse))
      X: =428
      Y: =374
- lblDeptValue3:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblDeptName3.Text = "", "", CountIf(PeoplePulse, Department.Value = lblDeptName3.Text))
      Width: =48
      X: =728
      Y: =368
- lblDeptName4:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PeoplePulse.Department), 4).Value, "")
      Width: =136
      X: =292
      Y: =395
- rectDeptTrack4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblDeptName4.Text <> ""
      Width: =290
      X: =428
      Y: =401
- rectDeptFill4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =12
      Visible: =lblDeptName4.Text <> ""
      Width: =290 * CountIf(PeoplePulse, Department.Value = lblDeptName4.Text) / Max(1, CountRows(PeoplePulse))
      X: =428
      Y: =401
- lblDeptValue4:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblDeptName4.Text = "", "", CountIf(PeoplePulse, Department.Value = lblDeptName4.Text))
      Width: =48
      X: =728
      Y: =395
- rectDeptTrack5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblDeptName5.Text <> ""
      Width: =290
      X: =428
      Y: =428
- rectDeptFill5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =12
      Visible: =lblDeptName5.Text <> ""
      Width: =290 * CountIf(PeoplePulse, Department.Value = lblDeptName5.Text) / Max(1, CountRows(PeoplePulse))
      X: =428
      Y: =428
- lblDeptValue5:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblDeptName5.Text = "", "", CountIf(PeoplePulse, Department.Value = lblDeptName5.Text))
      Width: =48
      X: =728
      Y: =422
- lblDeptName6:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PeoplePulse.Department), 6).Value, "")
      Width: =136
      X: =292
      Y: =449
- rectDeptTrack6:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblDeptName6.Text <> ""
      Width: =290
      X: =428
      Y: =455
- rectDeptFill6:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =12
      Visible: =lblDeptName6.Text <> ""
      Width: =290 * CountIf(PeoplePulse, Department.Value = lblDeptName6.Text) / Max(1, CountRows(PeoplePulse))
      X: =428
      Y: =455
- lblDeptValue6:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblDeptName6.Text = "", "", CountIf(PeoplePulse, Department.Value = lblDeptName6.Text))
      Width: =48
      X: =728
      Y: =449
- rectCardAttendance:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =240
      Width: =524
      X: =812
      Y: =242
- lblAttendanceTitle:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =28
      Size: =16
      Text: ="Attendance Overview"
      Width: =400
      X: =832
      Y: =254
- lblAttendanceSub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: ="Records by attendance status"
      Width: =400
      X: =832
      Y: =280
- lblAttendanceName1:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =First(AttendanceLog).AttendanceStatus
      Width: =136
      X: =832
      Y: =314
- rectAttendanceTrack1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblAttendanceName1.Text <> ""
      Width: =290
      X: =968
      Y: =320
- rectAttendanceFill1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblAttendanceName1.Text, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
      Height: =12
      Visible: =lblAttendanceName1.Text <> ""
      Width: =290 * CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName1.Text) / Max(1, CountRows(AttendanceLog))
      X: =968
      Y: =320
- lblAttendanceValue1:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblAttendanceName1.Text = "", "", CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName1.Text))
      Width: =48
      X: =1268
      Y: =314
- lblAttendanceName2:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: |-
        =IfError(
            Index(
                SortByColumns(
                    Distinct(AttendanceLog, AttendanceStatus),
                    "Value",
                    SortOrder.Ascending
                ),
                2
            ).Value,
            ""
        )
      Width: =136
      X: =832
      Y: =341
- rectAttendanceTrack2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblAttendanceName2.Text <> ""
      Width: =290
      X: =968
      Y: =347
- rectAttendanceFill2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblAttendanceName2.Text, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
      Height: =12
      Visible: =lblAttendanceName2.Text <> ""
      Width: =290 * CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName2.Text) / Max(1, CountRows(AttendanceLog))
      X: =968
      Y: =347
- lblAttendanceValue2:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblAttendanceName2.Text = "", "", CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName2.Text))
      Width: =48
      X: =1268
      Y: =341
- lblAttendanceName3:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: |-
        =IfError(
            Index(
                SortByColumns(
                    Distinct(AttendanceLog, AttendanceStatus),
                    "Value",
                    SortOrder.Ascending
                ),
                3
            ).Value,
            ""
        )
      Width: =136
      X: =832
      Y: =368
- rectAttendanceTrack3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblAttendanceName3.Text <> ""
      Width: =290
      X: =968
      Y: =374
- rectAttendanceFill3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblAttendanceName3.Text, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
      Height: =12
      Visible: =lblAttendanceName3.Text <> ""
      Width: =290 * CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName3.Text) / Max(1, CountRows(AttendanceLog))
      X: =968
      Y: =374
- lblAttendanceValue3:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblAttendanceName3.Text = "", "", CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName3.Text))
      Width: =48
      X: =1268
      Y: =368
- lblAttendanceName4:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: |-
        =IfError(
            Index(
                SortByColumns(
                    Distinct(AttendanceLog, AttendanceStatus),
                    "Value",
                    SortOrder.Ascending
                ),
                4
            ).Value,
            ""
        )
      Width: =136
      X: =832
      Y: =395
- rectAttendanceTrack4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblAttendanceName4.Text <> ""
      Width: =290
      X: =968
      Y: =401
- rectAttendanceFill4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblAttendanceName4.Text, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
      Height: =12
      Visible: =lblAttendanceName4.Text <> ""
      Width: =290 * CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName4.Text) / Max(1, CountRows(AttendanceLog))
      X: =968
      Y: =401
- lblAttendanceValue4:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblAttendanceName4.Text = "", "", CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName4.Text))
      Width: =48
      X: =1268
      Y: =395
- lblAttendanceName5:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: |-
        =IfError(
            Index(
                SortByColumns(
                    Distinct(AttendanceLog, AttendanceStatus),
                    "Value",
                    SortOrder.Ascending
                ),
                5
            ).Value,
            ""
        )
      Width: =136
      X: =832
      Y: =422
- rectAttendanceTrack5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblAttendanceName5.Text <> ""
      Width: =290
      X: =968
      Y: =428
- rectAttendanceFill5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblAttendanceName5.Text, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
      Height: =12
      Visible: =lblAttendanceName5.Text <> ""
      Width: =290 * CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName5.Text) / Max(1, CountRows(AttendanceLog))
      X: =968
      Y: =428
- lblAttendanceValue5:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblAttendanceName5.Text = "", "", CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName5.Text))
      Width: =48
      X: =1268
      Y: =422
- lblAttendanceName6:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: |-
        =IfError(
            Index(
                SortByColumns(
                    Distinct(AttendanceLog, AttendanceStatus),
                    "Value",
                    SortOrder.Ascending
                ),
                6
            ).Value,
            ""
        )
      Width: =136
      X: =832
      Y: =449
- rectAttendanceTrack6:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblAttendanceName6.Text <> ""
      Width: =290
      X: =968
      Y: =455
- rectAttendanceFill6:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblAttendanceName6.Text, "Present", varGreen, "Absent", varRed, "Half Day", varAmber, "Work From Home", varIndigo, "Leave", varTeal, varGrey)
      Height: =12
      Visible: =lblAttendanceName6.Text <> ""
      Width: =290 * CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName6.Text) / Max(1, CountRows(AttendanceLog))
      X: =968
      Y: =455
- lblAttendanceValue6:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblAttendanceName6.Text = "", "", CountIf(AttendanceLog, AttendanceStatus = lblAttendanceName6.Text))
      Width: =48
      X: =1268
      Y: =449
- rectCardRating:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =252
      Width: =524
      X: =272
      Y: =498
- lblRatingTitle:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =28
      Size: =16
      Text: ="Performance Rating Distribution"
      Width: =400
      X: =292
      Y: =510
- lblRatingSub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: ="Reviews by rating"
      Width: =400
      X: =292
      Y: =536
- lblRatingName1:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 1).Value, "")
      Width: =136
      X: =292
      Y: =570
- rectRatingTrack1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblRatingName1.Text <> ""
      Width: =290
      X: =428
      Y: =576
- rectRatingFill1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblRatingName1.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Height: =12
      Visible: =lblRatingName1.Text <> ""
      Width: =290 * CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName1.Text) / Max(1, CountRows(PerformanceInsights))
      X: =428
      Y: =576
- lblRatingValue1:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblRatingName1.Text = "", "", CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName1.Text))
      Width: =48
      X: =728
      Y: =570
- lblRatingName2:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 2).Value, "")
      Width: =136
      X: =292
      Y: =596
- rectRatingTrack2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblRatingName2.Text <> ""
      Width: =290
      X: =428
      Y: =602
- rectRatingFill2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblRatingName2.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Height: =12
      Visible: =lblRatingName2.Text <> ""
      Width: =290 * CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName2.Text) / Max(1, CountRows(PerformanceInsights))
      X: =428
      Y: =602
- lblRatingValue2:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblRatingName2.Text = "", "", CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName2.Text))
      Width: =48
      X: =728
      Y: =596
- lblRatingName3:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 3).Value, "")
      Width: =136
      X: =292
      Y: =622
- rectRatingTrack3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblRatingName3.Text <> ""
      Width: =290
      X: =428
      Y: =628
- rectRatingFill3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblRatingName3.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Height: =12
      Visible: =lblRatingName3.Text <> ""
      Width: =290 * CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName3.Text) / Max(1, CountRows(PerformanceInsights))
      X: =428
      Y: =628
- lblRatingValue3:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblRatingName3.Text = "", "", CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName3.Text))
      Width: =48
      X: =728
      Y: =622
- lblRatingName4:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 4).Value, "")
      Width: =136
      X: =292
      Y: =648
- rectRatingTrack4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblRatingName4.Text <> ""
      Width: =290
      X: =428
      Y: =654
- rectRatingFill4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblRatingName4.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Height: =12
      Visible: =lblRatingName4.Text <> ""
      Width: =290 * CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName4.Text) / Max(1, CountRows(PerformanceInsights))
      X: =428
      Y: =654
- lblRatingValue4:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblRatingName4.Text = "", "", CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName4.Text))
      Width: =48
      X: =728
      Y: =648
- lblRatingName5:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 5).Value, "")
      Width: =136
      X: =292
      Y: =674
- rectRatingTrack5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblRatingName5.Text <> ""
      Width: =290
      X: =428
      Y: =680
- rectRatingFill5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblRatingName5.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Height: =12
      Visible: =lblRatingName5.Text <> ""
      Width: =290 * CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName5.Text) / Max(1, CountRows(PerformanceInsights))
      X: =428
      Y: =680
- lblRatingValue5:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblRatingName5.Text = "", "", CountIf(PerformanceInsights, PerformanceRating.Value = lblRatingName5.Text))
      Width: =48
      X: =728
      Y: =674
- lblRatingAvg:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =12
      Text: |-
        =If(IsEmpty(PerformanceInsights), "Average score: --", "Average score: " & Text(Average(PerformanceInsights, OverallScore), "0.0") & " / 100")
      Width: =484
      X: =292
      Y: =704
- rectRatingAvgTrack:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =10
      Width: =484
      X: =292
      Y: =730
- rectRatingAvgFill:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varTeal
      Height: =10
      Width: =If(IsEmpty(PerformanceInsights), 0, 484 * Average(PerformanceInsights, OverallScore) / 100)
      X: =292
      Y: =730
- rectCardGoal:
    Control: Rectangle@2.3.0
    Properties:
      BorderColor: =varBorder
      BorderThickness: =1
      Fill: =varCard
      Height: =252
      Width: =524
      X: =812
      Y: =498
- lblGoalTitle:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =28
      Size: =16
      Text: ="Goal Progress Overview"
      Width: =400
      X: =832
      Y: =510
- lblGoalSub:
    Control: Label@2.5.1
    Properties:
      Color: =varMuted
      Font: =Font.'Segoe UI'
      Height: =22
      Size: =11
      Text: ="Goals by status"
      Width: =400
      X: =832
      Y: =536
- lblGoalName1:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(GrowthTracker.GoalStatus), 1).Value, "")
      Width: =136
      X: =832
      Y: =570
- rectGoalTrack1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblGoalName1.Text <> ""
      Width: =290
      X: =968
      Y: =576
- rectGoalFill1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblGoalName1.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Height: =12
      Visible: =lblGoalName1.Text <> ""
      Width: =290 * CountIf(GrowthTracker, GoalStatus.Value = lblGoalName1.Text) / Max(1, CountRows(GrowthTracker))
      X: =968
      Y: =576
- lblGoalValue1:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblGoalName1.Text = "", "", CountIf(GrowthTracker, GoalStatus.Value = lblGoalName1.Text))
      Width: =48
      X: =1268
      Y: =570
- lblGoalName2:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(GrowthTracker.GoalStatus), 2).Value, "")
      Width: =136
      X: =832
      Y: =596
- rectGoalTrack2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblGoalName2.Text <> ""
      Width: =290
      X: =968
      Y: =602
- rectGoalFill2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblGoalName2.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Height: =12
      Visible: =lblGoalName2.Text <> ""
      Width: =290 * CountIf(GrowthTracker, GoalStatus.Value = lblGoalName2.Text) / Max(1, CountRows(GrowthTracker))
      X: =968
      Y: =602
- lblGoalValue2:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblGoalName2.Text = "", "", CountIf(GrowthTracker, GoalStatus.Value = lblGoalName2.Text))
      Width: =48
      X: =1268
      Y: =596
- lblGoalName3:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(GrowthTracker.GoalStatus), 3).Value, "")
      Width: =136
      X: =832
      Y: =622
- rectGoalTrack3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblGoalName3.Text <> ""
      Width: =290
      X: =968
      Y: =628
- rectGoalFill3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblGoalName3.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Height: =12
      Visible: =lblGoalName3.Text <> ""
      Width: =290 * CountIf(GrowthTracker, GoalStatus.Value = lblGoalName3.Text) / Max(1, CountRows(GrowthTracker))
      X: =968
      Y: =628
- lblGoalValue3:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblGoalName3.Text = "", "", CountIf(GrowthTracker, GoalStatus.Value = lblGoalName3.Text))
      Width: =48
      X: =1268
      Y: =622
- lblGoalName4:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(GrowthTracker.GoalStatus), 4).Value, "")
      Width: =136
      X: =832
      Y: =648
- rectGoalTrack4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblGoalName4.Text <> ""
      Width: =290
      X: =968
      Y: =654
- rectGoalFill4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblGoalName4.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Height: =12
      Visible: =lblGoalName4.Text <> ""
      Width: =290 * CountIf(GrowthTracker, GoalStatus.Value = lblGoalName4.Text) / Max(1, CountRows(GrowthTracker))
      X: =968
      Y: =654
- lblGoalValue4:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblGoalName4.Text = "", "", CountIf(GrowthTracker, GoalStatus.Value = lblGoalName4.Text))
      Width: =48
      X: =1268
      Y: =648
- lblGoalName5:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      Height: =24
      Size: =11
      Text: =IfError(Index(Choices(GrowthTracker.GoalStatus), 5).Value, "")
      Width: =136
      X: =832
      Y: =674
- rectGoalTrack5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =12
      Visible: =lblGoalName5.Text <> ""
      Width: =290
      X: =968
      Y: =680
- rectGoalFill5:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Switch(lblGoalName5.Text, "Not Started", varGrey, "In Progress", varIndigo, "Completed", varGreen, "Overdue", varRed, varTeal)
      Height: =12
      Visible: =lblGoalName5.Text <> ""
      Width: =290 * CountIf(GrowthTracker, GoalStatus.Value = lblGoalName5.Text) / Max(1, CountRows(GrowthTracker))
      X: =968
      Y: =680
- lblGoalValue5:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =24
      Text: =If(lblGoalName5.Text = "", "", CountIf(GrowthTracker, GoalStatus.Value = lblGoalName5.Text))
      Width: =48
      X: =1268
      Y: =674
- lblGoalAvg:
    Control: Label@2.5.1
    Properties:
      Color: =varText
      Font: =Font.'Segoe UI'
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =12
      Text: |-
        =If(IsEmpty(GrowthTracker), "Average progress: --", "Average progress: " & Text(Average(GrowthTracker, Progress), "0.0") & "%")
      Width: =484
      X: =832
      Y: =704
- rectGoalAvgTrack:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(226, 232, 240, 1)
      Height: =10
      Width: =484
      X: =832
      Y: =730
- rectGoalAvgFill:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =varIndigo
      Height: =10
      Width: =If(IsEmpty(GrowthTracker), 0, 484 * Average(GrowthTracker, Progress) / 100)
      X: =832
      Y: =730
