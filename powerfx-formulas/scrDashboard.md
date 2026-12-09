- rectSidebar:
    Control: Rectangle
    Properties:
      X: =0
      Y: =0
      Width: =240
      Height: =768
      Fill: =varNavy
- lblAppName:
    Control: Label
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
- lblAppTag:
    Control: Label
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
- lblUserName:
    Control: Label
    Properties:
      Text: =User().FullName
      X: =24
      Y: =690
      Width: =192
      Height: =24
      Size: =13
      Color: =Color.White
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblUserEmail:
    Control: Label
    Properties:
      Text: =User().Email
      X: =24
      Y: =714
      Width: =192
      Height: =22
      Size: =10
      Color: =varGrey
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- btnNavDashboard:
    Control: Classic/Button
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
      BorderColor: =Color.Transparent
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      OnSelect: |-
        =Navigate(scrDashboard, ScreenTransition.Fade)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- btnNavEmployees:
    Control: Classic/Button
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
      BorderColor: =Color.Transparent
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      OnSelect: |-
        =Navigate(scrEmployeeList, ScreenTransition.Fade)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- btnNavDetails:
    Control: Classic/Button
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
      BorderColor: =Color.Transparent
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      OnSelect: |-
        =If(IsBlank(varSelectedEmployee), Set(varSelectedEmployee, First(PeoplePulse))); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- btnNavAttendance:
    Control: Classic/Button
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
      BorderColor: =Color.Transparent
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      OnSelect: |-
        =Navigate(scrAttendance, ScreenTransition.Fade)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- btnNavPerformance:
    Control: Classic/Button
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
      BorderColor: =Color.Transparent
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      OnSelect: |-
        =Navigate(scrPerformanceReviews, ScreenTransition.Fade)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- btnNavGoals:
    Control: Classic/Button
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
      BorderColor: =Color.Transparent
      HoverFill: |-
        =RGBA(255, 255, 255, 0.1)
      PressedFill: |-
        =RGBA(255, 255, 255, 0.2)
      OnSelect: |-
        =Navigate(scrEmployeeGoals, ScreenTransition.Fade)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- lblPageTitle:
    Control: Label
    Properties:
      Text: |-
        ="Dashboard"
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
- lblPageSubtitle:
    Control: Label
    Properties:
      Text: |-
        =If(IsBlank(User().FullName), "Welcome back! Here is your workforce overview.", "Welcome back, " & First(Split(User().FullName, " ")).Result & "! Here is your workforce overview.")
      X: =272
      Y: =62
      Width: =700
      Height: =26
      Size: =13
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- btnRefresh:
    Control: Classic/Button
    Properties:
      Text: |-
        ="Refresh data"
      X: =1186
      Y: =28
      Width: =150
      Height: =40
      Fill: =varIndigo
      Color: =Color.White
      Size: =13
      Font: |-
        =Font.'Segoe UI'
      HoverFill: |-
        =ColorFade(varIndigo, -0.15)
      BorderThickness: =0
      OnSelect: =Refresh(PeoplePulse); Refresh(AttendanceLog); Refresh(PerformanceInsights); Refresh(GrowthTracker)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectKpi1:
    Control: Rectangle
    Properties:
      X: =272
      Y: =110
      Width: =254
      Height: =112
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectKpi1Icon:
    Control: Rectangle
    Properties:
      X: =292
      Y: =130
      Width: =44
      Height: =44
      Fill: |-
        =ColorFade(varIndigo, 0.85)
- icoKpi1:
    Control: Classic/Icon
    Properties:
      Icon: =Icon.People
      X: =302
      Y: =140
      Width: =24
      Height: =24
      Color: =varIndigo
- lblKpi1Title:
    Control: Label
    Properties:
      Text: |-
        ="Total Employees"
      X: =348
      Y: =128
      Width: =166
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblKpi1Value:
    Control: Label
    Properties:
      Text: =CountRows(PeoplePulse)
      X: =348
      Y: =150
      Width: =166
      Height: =44
      Size: =30
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblKpi1Sub:
    Control: Label
    Properties:
      Text: |-
        ="Records in PeoplePulse"
      X: =292
      Y: =190
      Width: =222
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectKpi2:
    Control: Rectangle
    Properties:
      X: =542
      Y: =110
      Width: =254
      Height: =112
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectKpi2Icon:
    Control: Rectangle
    Properties:
      X: =562
      Y: =130
      Width: =44
      Height: =44
      Fill: |-
        =ColorFade(varGreen, 0.85)
- icoKpi2:
    Control: Classic/Icon
    Properties:
      Icon: =Icon.Check
      X: =572
      Y: =140
      Width: =24
      Height: =24
      Color: =varGreen
- lblKpi2Title:
    Control: Label
    Properties:
      Text: |-
        ="Active Employees"
      X: =618
      Y: =128
      Width: =166
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblKpi2Value:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PeoplePulse, EmploymentStatus.Value = "Active")
      X: =618
      Y: =150
      Width: =166
      Height: =44
      Size: =30
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblKpi2Sub:
    Control: Label
    Properties:
      Text: |-
        =If(CountRows(PeoplePulse) = 0, "0% of workforce", Text(CountIf(PeoplePulse, EmploymentStatus.Value = "Active") / CountRows(PeoplePulse), "0%") & " of workforce")
      X: =562
      Y: =190
      Width: =222
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectKpi3:
    Control: Rectangle
    Properties:
      X: =812
      Y: =110
      Width: =254
      Height: =112
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectKpi3Icon:
    Control: Rectangle
    Properties:
      X: =832
      Y: =130
      Width: =44
      Height: =44
      Fill: |-
        =ColorFade(varAmber, 0.85)
- icoKpi3:
    Control: Classic/Icon
    Properties:
      Icon: =Icon.Clock
      X: =842
      Y: =140
      Width: =24
      Height: =24
      Color: =varAmber
- lblKpi3Title:
    Control: Label
    Properties:
      Text: |-
        ="Employees on Leave"
      X: =888
      Y: =128
      Width: =166
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblKpi3Value:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PeoplePulse, EmploymentStatus.Value = "On Leave")
      X: =888
      Y: =150
      Width: =166
      Height: =44
      Size: =30
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblKpi3Sub:
    Control: Label
    Properties:
      Text: |-
        ="Inactive: " & CountIf(PeoplePulse, EmploymentStatus.Value = "Inactive")
      X: =832
      Y: =190
      Width: =222
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectKpi4:
    Control: Rectangle
    Properties:
      X: =1082
      Y: =110
      Width: =254
      Height: =112
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectKpi4Icon:
    Control: Rectangle
    Properties:
      X: =1102
      Y: =130
      Width: =44
      Height: =44
      Fill: |-
        =ColorFade(varTeal, 0.85)
- icoKpi4:
    Control: Classic/Icon
    Properties:
      Icon: =Icon.bookmark
      X: =1112
      Y: =140
      Width: =24
      Height: =24
      Color: =varTeal
- lblKpi4Title:
    Control: Label
    Properties:
      Text: |-
        ="Average Performance Score"
      X: =1158
      Y: =128
      Width: =166
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblKpi4Value:
    Control: Label
    Properties:
      Text: |-
        =If(IsEmpty(PerformanceInsights), "--", Text(Average(PerformanceInsights, OverallScore), "0.0"))
      X: =1158
      Y: =150
      Width: =166
      Height: =44
      Size: =30
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblKpi4Sub:
    Control: Label
    Properties:
      Text: |-
        ="Out of 100"
      X: =1102
      Y: =190
      Width: =222
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectCardDept:
    Control: Rectangle
    Properties:
      X: =272
      Y: =242
      Width: =524
      Height: =240
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblDeptTitle:
    Control: Label
    Properties:
      Text: |-
        ="Department Distribution"
      X: =292
      Y: =254
      Width: =400
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblDeptSub:
    Control: Label
    Properties:
      Text: |-
        ="Employees per department"
      X: =292
      Y: =280
      Width: =400
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblDeptName1:
    Control: Label
    Properties:
      Text: |-
        ="IT"
      X: =292
      Y: =314
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectDeptTrack1:
    Control: Rectangle
    Properties:
      X: =428
      Y: =320
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectDeptFill1:
    Control: Rectangle
    Properties:
      X: =428
      Y: =320
      Width: |-
        =290 * CountIf(PeoplePulse, Department.Value = "IT") / Max(1, CountRows(PeoplePulse))
      Height: =12
      Fill: =varIndigo
- lblDeptValue1:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PeoplePulse, Department.Value = "IT")
      X: =728
      Y: =314
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblDeptName2:
    Control: Label
    Properties:
      Text: |-
        ="HR"
      X: =292
      Y: =346
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectDeptTrack2:
    Control: Rectangle
    Properties:
      X: =428
      Y: =352
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectDeptFill2:
    Control: Rectangle
    Properties:
      X: =428
      Y: =352
      Width: |-
        =290 * CountIf(PeoplePulse, Department.Value = "HR") / Max(1, CountRows(PeoplePulse))
      Height: =12
      Fill: =varIndigo
- lblDeptValue2:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PeoplePulse, Department.Value = "HR")
      X: =728
      Y: =346
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblDeptName3:
    Control: Label
    Properties:
      Text: |-
        ="Finance"
      X: =292
      Y: =378
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectDeptTrack3:
    Control: Rectangle
    Properties:
      X: =428
      Y: =384
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectDeptFill3:
    Control: Rectangle
    Properties:
      X: =428
      Y: =384
      Width: |-
        =290 * CountIf(PeoplePulse, Department.Value = "Finance") / Max(1, CountRows(PeoplePulse))
      Height: =12
      Fill: =varIndigo
- lblDeptValue3:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PeoplePulse, Department.Value = "Finance")
      X: =728
      Y: =378
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblDeptName4:
    Control: Label
    Properties:
      Text: |-
        ="Marketing"
      X: =292
      Y: =410
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectDeptTrack4:
    Control: Rectangle
    Properties:
      X: =428
      Y: =416
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectDeptFill4:
    Control: Rectangle
    Properties:
      X: =428
      Y: =416
      Width: |-
        =290 * CountIf(PeoplePulse, Department.Value = "Marketing") / Max(1, CountRows(PeoplePulse))
      Height: =12
      Fill: =varIndigo
- lblDeptValue4:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PeoplePulse, Department.Value = "Marketing")
      X: =728
      Y: =410
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- rectCardAttendance:
    Control: Rectangle
    Properties:
      X: =812
      Y: =242
      Width: =524
      Height: =240
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblAttendanceTitle:
    Control: Label
    Properties:
      Text: |-
        ="Attendance Overview"
      X: =832
      Y: =254
      Width: =400
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblAttendanceSub:
    Control: Label
    Properties:
      Text: |-
        ="Records by attendance status"
      X: =832
      Y: =280
      Width: =400
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblAttendanceName1:
    Control: Label
    Properties:
      Text: |-
        ="Present"
      X: =832
      Y: =314
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttendanceTrack1:
    Control: Rectangle
    Properties:
      X: =968
      Y: =320
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectAttendanceFill1:
    Control: Rectangle
    Properties:
      X: =968
      Y: =320
      Width: |-
        =290 * CountIf(AttendanceLog, AttendanceStatus.Value = "Present") / Max(1, CountRows(AttendanceLog))
      Height: =12
      Fill: =varGreen
- lblAttendanceValue1:
    Control: Label
    Properties:
      Text: |-
        =CountIf(AttendanceLog, AttendanceStatus.Value = "Present")
      X: =1268
      Y: =314
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblAttendanceName2:
    Control: Label
    Properties:
      Text: |-
        ="Absent"
      X: =832
      Y: =346
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttendanceTrack2:
    Control: Rectangle
    Properties:
      X: =968
      Y: =352
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectAttendanceFill2:
    Control: Rectangle
    Properties:
      X: =968
      Y: =352
      Width: |-
        =290 * CountIf(AttendanceLog, AttendanceStatus.Value = "Absent") / Max(1, CountRows(AttendanceLog))
      Height: =12
      Fill: =varRed
- lblAttendanceValue2:
    Control: Label
    Properties:
      Text: |-
        =CountIf(AttendanceLog, AttendanceStatus.Value = "Absent")
      X: =1268
      Y: =346
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblAttendanceName3:
    Control: Label
    Properties:
      Text: |-
        ="Half Day"
      X: =832
      Y: =378
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttendanceTrack3:
    Control: Rectangle
    Properties:
      X: =968
      Y: =384
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectAttendanceFill3:
    Control: Rectangle
    Properties:
      X: =968
      Y: =384
      Width: |-
        =290 * CountIf(AttendanceLog, AttendanceStatus.Value = "Half Day") / Max(1, CountRows(AttendanceLog))
      Height: =12
      Fill: =varAmber
- lblAttendanceValue3:
    Control: Label
    Properties:
      Text: |-
        =CountIf(AttendanceLog, AttendanceStatus.Value = "Half Day")
      X: =1268
      Y: =378
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblAttendanceName4:
    Control: Label
    Properties:
      Text: |-
        ="Work From Home"
      X: =832
      Y: =410
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttendanceTrack4:
    Control: Rectangle
    Properties:
      X: =968
      Y: =416
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectAttendanceFill4:
    Control: Rectangle
    Properties:
      X: =968
      Y: =416
      Width: |-
        =290 * CountIf(AttendanceLog, AttendanceStatus.Value = "Work From Home") / Max(1, CountRows(AttendanceLog))
      Height: =12
      Fill: =varIndigo
- lblAttendanceValue4:
    Control: Label
    Properties:
      Text: |-
        =CountIf(AttendanceLog, AttendanceStatus.Value = "Work From Home")
      X: =1268
      Y: =410
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblAttendanceName5:
    Control: Label
    Properties:
      Text: |-
        ="Leave"
      X: =832
      Y: =442
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectAttendanceTrack5:
    Control: Rectangle
    Properties:
      X: =968
      Y: =448
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectAttendanceFill5:
    Control: Rectangle
    Properties:
      X: =968
      Y: =448
      Width: |-
        =290 * CountIf(AttendanceLog, AttendanceStatus.Value = "Leave") / Max(1, CountRows(AttendanceLog))
      Height: =12
      Fill: =varTeal
- lblAttendanceValue5:
    Control: Label
    Properties:
      Text: |-
        =CountIf(AttendanceLog, AttendanceStatus.Value = "Leave")
      X: =1268
      Y: =442
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- rectCardRating:
    Control: Rectangle
    Properties:
      X: =272
      Y: =498
      Width: =524
      Height: =252
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblRatingTitle:
    Control: Label
    Properties:
      Text: |-
        ="Performance Rating Distribution"
      X: =292
      Y: =510
      Width: =400
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRatingSub:
    Control: Label
    Properties:
      Text: |-
        ="Reviews by rating"
      X: =292
      Y: =536
      Width: =400
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRatingName1:
    Control: Label
    Properties:
      Text: |-
        ="Excellent"
      X: =292
      Y: =570
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack1:
    Control: Rectangle
    Properties:
      X: =428
      Y: =576
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectRatingFill1:
    Control: Rectangle
    Properties:
      X: =428
      Y: =576
      Width: |-
        =290 * CountIf(PerformanceInsights, PerformanceRating.Value = "Excellent") / Max(1, CountRows(PerformanceInsights))
      Height: =12
      Fill: =varGreen
- lblRatingValue1:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PerformanceInsights, PerformanceRating.Value = "Excellent")
      X: =728
      Y: =570
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName2:
    Control: Label
    Properties:
      Text: |-
        ="Good"
      X: =292
      Y: =602
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack2:
    Control: Rectangle
    Properties:
      X: =428
      Y: =608
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectRatingFill2:
    Control: Rectangle
    Properties:
      X: =428
      Y: =608
      Width: |-
        =290 * CountIf(PerformanceInsights, PerformanceRating.Value = "Good") / Max(1, CountRows(PerformanceInsights))
      Height: =12
      Fill: =varTeal
- lblRatingValue2:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PerformanceInsights, PerformanceRating.Value = "Good")
      X: =728
      Y: =602
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName3:
    Control: Label
    Properties:
      Text: |-
        ="Average"
      X: =292
      Y: =634
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack3:
    Control: Rectangle
    Properties:
      X: =428
      Y: =640
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectRatingFill3:
    Control: Rectangle
    Properties:
      X: =428
      Y: =640
      Width: |-
        =290 * CountIf(PerformanceInsights, PerformanceRating.Value = "Average") / Max(1, CountRows(PerformanceInsights))
      Height: =12
      Fill: =varAmber
- lblRatingValue3:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PerformanceInsights, PerformanceRating.Value = "Average")
      X: =728
      Y: =634
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName4:
    Control: Label
    Properties:
      Text: |-
        ="Needs Improvement"
      X: =292
      Y: =666
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack4:
    Control: Rectangle
    Properties:
      X: =428
      Y: =672
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectRatingFill4:
    Control: Rectangle
    Properties:
      X: =428
      Y: =672
      Width: |-
        =290 * CountIf(PerformanceInsights, PerformanceRating.Value = "Needs Improvement") / Max(1, CountRows(PerformanceInsights))
      Height: =12
      Fill: =varRed
- lblRatingValue4:
    Control: Label
    Properties:
      Text: |-
        =CountIf(PerformanceInsights, PerformanceRating.Value = "Needs Improvement")
      X: =728
      Y: =666
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingAvg:
    Control: Label
    Properties:
      Text: |-
        =If(IsEmpty(PerformanceInsights), "Average score: --", "Average score: " & Text(Average(PerformanceInsights, OverallScore), "0.0") & " / 100")
      X: =292
      Y: =700
      Width: =484
      Height: =22
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- rectRatingAvgTrack:
    Control: Rectangle
    Properties:
      X: =292
      Y: =726
      Width: =484
      Height: =10
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectRatingAvgFill:
    Control: Rectangle
    Properties:
      X: =292
      Y: =726
      Width: |-
        =If(IsEmpty(PerformanceInsights), 0, 484 * Average(PerformanceInsights, OverallScore) / 100)
      Height: =10
      Fill: =varTeal
- rectCardGoal:
    Control: Rectangle
    Properties:
      X: =812
      Y: =498
      Width: =524
      Height: =252
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblGoalTitle:
    Control: Label
    Properties:
      Text: |-
        ="Goal Progress Overview"
      X: =832
      Y: =510
      Width: =400
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblGoalSub:
    Control: Label
    Properties:
      Text: |-
        ="Goals by status"
      X: =832
      Y: =536
      Width: =400
      Height: =22
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblGoalName1:
    Control: Label
    Properties:
      Text: |-
        ="Not Started"
      X: =832
      Y: =570
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalTrack1:
    Control: Rectangle
    Properties:
      X: =968
      Y: =576
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectGoalFill1:
    Control: Rectangle
    Properties:
      X: =968
      Y: =576
      Width: |-
        =290 * CountIf(GrowthTracker, GoalStatus.Value = "Not Started") / Max(1, CountRows(GrowthTracker))
      Height: =12
      Fill: =varGrey
- lblGoalValue1:
    Control: Label
    Properties:
      Text: |-
        =CountIf(GrowthTracker, GoalStatus.Value = "Not Started")
      X: =1268
      Y: =570
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalName2:
    Control: Label
    Properties:
      Text: |-
        ="In Progress"
      X: =832
      Y: =602
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalTrack2:
    Control: Rectangle
    Properties:
      X: =968
      Y: =608
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectGoalFill2:
    Control: Rectangle
    Properties:
      X: =968
      Y: =608
      Width: |-
        =290 * CountIf(GrowthTracker, GoalStatus.Value = "In Progress") / Max(1, CountRows(GrowthTracker))
      Height: =12
      Fill: =varIndigo
- lblGoalValue2:
    Control: Label
    Properties:
      Text: |-
        =CountIf(GrowthTracker, GoalStatus.Value = "In Progress")
      X: =1268
      Y: =602
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalName3:
    Control: Label
    Properties:
      Text: |-
        ="Completed"
      X: =832
      Y: =634
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalTrack3:
    Control: Rectangle
    Properties:
      X: =968
      Y: =640
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectGoalFill3:
    Control: Rectangle
    Properties:
      X: =968
      Y: =640
      Width: |-
        =290 * CountIf(GrowthTracker, GoalStatus.Value = "Completed") / Max(1, CountRows(GrowthTracker))
      Height: =12
      Fill: =varGreen
- lblGoalValue3:
    Control: Label
    Properties:
      Text: |-
        =CountIf(GrowthTracker, GoalStatus.Value = "Completed")
      X: =1268
      Y: =634
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalName4:
    Control: Label
    Properties:
      Text: |-
        ="Overdue"
      X: =832
      Y: =666
      Width: =130
      Height: =24
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectGoalTrack4:
    Control: Rectangle
    Properties:
      X: =968
      Y: =672
      Width: =290
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectGoalFill4:
    Control: Rectangle
    Properties:
      X: =968
      Y: =672
      Width: |-
        =290 * CountIf(GrowthTracker, GoalStatus.Value = "Overdue") / Max(1, CountRows(GrowthTracker))
      Height: =12
      Fill: =varRed
- lblGoalValue4:
    Control: Label
    Properties:
      Text: |-
        =CountIf(GrowthTracker, GoalStatus.Value = "Overdue")
      X: =1268
      Y: =666
      Width: =48
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblGoalAvg:
    Control: Label
    Properties:
      Text: |-
        =If(IsEmpty(GrowthTracker), "Average progress: --", "Average progress: " & Text(Average(GrowthTracker, Progress), "0.0") & "%")
      X: =832
      Y: =700
      Width: =484
      Height: =22
      Size: =12
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- rectGoalAvgTrack:
    Control: Rectangle
    Properties:
      X: =832
      Y: =726
      Width: =484
      Height: =10
      Fill: |-
        =RGBA(226, 232, 240, 1)
- rectGoalAvgFill:
    Control: Rectangle
    Properties:
      X: =832
      Y: =726
      Width: |-
        =If(IsEmpty(GrowthTracker), 0, 484 * Average(GrowthTracker, Progress) / 100)
      Height: =10
      Fill: =varIndigo
