- rectSidebarPR:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =240
      Height: =768
      Fill: =varNavy
- lblAppNamePR:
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
- lblAppTagPR:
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
- lblUserNamePR:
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
- lblUserEmailPR:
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
- btnNavDashboardPR:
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
- btnNavEmployeesPR:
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
- btnNavDetailsPR:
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
- btnNavAttendancePR:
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
- btnNavPerformancePR:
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
- btnNavGoalsPR:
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
- lblPageTitlePR:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Performance Reviews"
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
- lblPageSubtitlePR:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Search, filter and manage employee performance reviews."
      X: =272
      Y: =62
      Width: =700
      Height: =26
      Size: =13
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRevFilterBar:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =100
      Width: =1064
      Height: =72
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- txtRevSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =""
      HintText: |-
        ="Search by name or Employee ID"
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
- ddRevRating:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =Ungroup(Table({G: ["All Ratings"]}, {G: Choices(PerformanceInsights.PerformanceRating)}), G)
      Default: |-
        ="All Ratings"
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
- btnRevReset:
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
      OnSelect: =Reset(txtRevSearch); Reset(ddRevRating)
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectRevCount:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectRevCountAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =184
      Width: =5
      Height: =92
      Fill: =varIndigo
- lblRevCountTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Reviews Shown"
      X: =292
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRevCountValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)))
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
- lblRevCountSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="of " & CountRows(PerformanceInsights) & " total reviews"
      X: =292
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRevAvg:
    Control: Rectangle@2.3.0
    Properties:
      X: =542
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectRevAvgAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =542
      Y: =184
      Width: =5
      Height: =92
      Fill: =varTeal
- lblRevAvgTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Average Score"
      X: =562
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRevAvgValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value))) = 0, "--", Text(Average(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), OverallScore), "0.0"))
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
- lblRevAvgSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Out of 100"
      X: =562
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRevHigh:
    Control: Rectangle@2.3.0
    Properties:
      X: =812
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectRevHighAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =812
      Y: =184
      Width: =5
      Height: =92
      Fill: =varGreen
- lblRevHighTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Highest Score"
      X: =832
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRevHighValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({r: First(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending))}, If(IsBlank(r), "--", r.OverallScore))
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
- lblRevHighSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({r: First(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending))}, If(IsBlank(r), "No reviews", r.Title))
      X: =832
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRevLow:
    Control: Rectangle@2.3.0
    Properties:
      X: =1082
      Y: =184
      Width: =254
      Height: =92
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectRevLowAccent:
    Control: Rectangle@2.3.0
    Properties:
      X: =1082
      Y: =184
      Width: =5
      Height: =92
      Fill: =varAmber
- lblRevLowTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Lowest Score"
      X: =1102
      Y: =192
      Width: =220
      Height: =20
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRevLowValue:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({r: First(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Ascending))}, If(IsBlank(r), "--", r.OverallScore))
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
- lblRevLowSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =With({r: First(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Ascending))}, If(IsBlank(r), "No reviews", r.Title))
      X: =1102
      Y: =252
      Width: =226
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRevCount:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Showing " & CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value))) & " of " & CountRows(PerformanceInsights) & " reviews"
      X: =272
      Y: =284
      Width: =700
      Height: =24
      Size: =12
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRevTable:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =312
      Width: =720
      Height: =438
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- rectRevTableHeader:
    Control: Rectangle@2.3.0
    Properties:
      X: =272
      Y: =312
      Width: =720
      Height: =36
      Fill: |-
        =RGBA(241, 245, 249, 1)
- lblRevHdrName:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="EMPLOYEE"
      X: =292
      Y: =312
      Width: =150
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevHdrId:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="ID"
      X: =448
      Y: =312
      Width: =64
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevHdrDate:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="REVIEW DATE"
      X: =518
      Y: =312
      Width: =100
      Height: =36
      Size: =11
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
      X: =624
      Y: =312
      Width: =110
      Height: =36
      Size: =11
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
      X: =758
      Y: =312
      Width: =120
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevHdrAction:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="ACTION"
      X: =902
      Y: =312
      Width: =70
      Height: =36
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRevNoRecords:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="No reviews match your search or filters."
      X: =272
      Y: =500
      Width: =720
      Height: =40
      Size: =14
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Align: =Align.Center
      Visible: |-
        =CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value))) = 0
- galReviewsList:
    Control: Gallery@2.15.0
    Variant: Vertical
    Properties:
      Items: |-
        =SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "ReviewDate", SortOrder.Descending)
      OnSelect: |-
        =Set(varSelectedEmployee, LookUp(PeoplePulse, EmployeeID = ThisItem.EmployeeID)); Navigate(scrEmployeeDetails, ScreenTransition.Fade)
      X: =272
      Y: =348
      Width: =720
      Height: =392
      TemplateSize: =48
      TemplatePadding: =0
      Fill: =Color.Transparent
    Children:
      - lblRevName:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.Title
            X: =20
            Y: =0
            Width: =150
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - lblRevId:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.EmployeeID
            X: =176
            Y: =0
            Width: =64
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblRevDate:
          Control: Label@2.5.1
          Properties:
            Text: |-
              =Text(ThisItem.ReviewDate, "dd mmm yyyy")
            X: =246
            Y: =0
            Width: =100
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
      - lblRevScore:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.OverallScore
            X: =352
            Y: =0
            Width: =36
            Height: =48
            Size: =13
            Color: =varText
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
      - rectRevScoreTrack:
          Control: Rectangle@2.3.0
          Properties:
            X: =392
            Y: =20
            Width: =80
            Height: =8
            Fill: |-
              =RGBA(226, 232, 240, 1)
      - rectRevScoreFill:
          Control: Rectangle@2.3.0
          Properties:
            X: =392
            Y: =20
            Width: |-
              =80 * Min(100, Max(0, Coalesce(ThisItem.OverallScore, 0))) / 100
            Height: =8
            Fill: |-
              =Switch(ThisItem.PerformanceRating.Value, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      - lblRevRating:
          Control: Label@2.5.1
          Properties:
            Text: =ThisItem.PerformanceRating.Value
            X: =486
            Y: =12
            Width: =120
            Height: =24
            Size: =11
            Color: |-
              =Switch(ThisItem.PerformanceRating.Value, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
            Font: |-
              =Font.'Segoe UI'
            VerticalAlign: =VerticalAlign.Middle
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Fill: |-
              =ColorFade(Switch(ThisItem.PerformanceRating.Value, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo), 0.88)
      - btnEditRev:
          Control: Classic/Button@2.2.0
          Properties:
            Text: |-
              ="Edit"
            X: =630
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
              =Set(varRevPanelMode, "Edit");
              Set(varEditRev, ThisItem);
              Set(varRevMessage, "");
              Reset(ddRevEmployee); Reset(dpRevDate); Reset(txtRevScore); Reset(ddRevFormRating);
              Set(varShowRevPanel, true)
            HoverFill: |-
              =ColorFade(varIndigo, 0.8)
            RadiusTopLeft: =6
            RadiusTopRight: =6
            RadiusBottomLeft: =6
            RadiusBottomRight: =6
      - rectRevRowLine:
          Control: Rectangle@2.3.0
          Properties:
            X: =0
            Y: =47
            Width: =720
            Height: =1
            Fill: =varBorder
- rectRatingChart:
    Control: Rectangle@2.3.0
    Properties:
      X: =1008
      Y: =312
      Width: =328
      Height: =200
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblRatingChartTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Rating Distribution"
      X: =1024
      Y: =322
      Width: =296
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblRatingChartSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Reviews by rating (follows search)"
      X: =1024
      Y: =348
      Width: =296
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblRatingPitch:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =Min(32, 98 / Max(1, Min(5, CountRows(Choices(PerformanceInsights.PerformanceRating))) - 1))
      X: =1024
      Y: =316
      Width: =40
      Height: =18
      Size: =10
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      Visible: =false
- lblRatingName1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 1).Value, "")
      X: =1024
      Y: =376 + 0 * Value(lblRatingPitch.Text) + 2
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack1:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 0 * Value(lblRatingPitch.Text) + 8
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblRatingName1.Text <> ""
- rectRatingFill1:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 0 * Value(lblRatingPitch.Text) + 8
      Width: |-
        =146 * CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName1.Text)) / Max(1, CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblRatingName1.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Visible: |-
        =lblRatingName1.Text <> ""
- lblRatingValue1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblRatingName1.Text = "", "", CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName1.Text)))
      X: =1292
      Y: =376 + 0 * Value(lblRatingPitch.Text) + 2
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 2).Value, "")
      X: =1024
      Y: =376 + 1 * Value(lblRatingPitch.Text) + 2
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack2:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 1 * Value(lblRatingPitch.Text) + 8
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblRatingName2.Text <> ""
- rectRatingFill2:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 1 * Value(lblRatingPitch.Text) + 8
      Width: |-
        =146 * CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName2.Text)) / Max(1, CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblRatingName2.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Visible: |-
        =lblRatingName2.Text <> ""
- lblRatingValue2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblRatingName2.Text = "", "", CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName2.Text)))
      X: =1292
      Y: =376 + 1 * Value(lblRatingPitch.Text) + 2
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 3).Value, "")
      X: =1024
      Y: =376 + 2 * Value(lblRatingPitch.Text) + 2
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack3:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 2 * Value(lblRatingPitch.Text) + 8
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblRatingName3.Text <> ""
- rectRatingFill3:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 2 * Value(lblRatingPitch.Text) + 8
      Width: |-
        =146 * CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName3.Text)) / Max(1, CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblRatingName3.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Visible: |-
        =lblRatingName3.Text <> ""
- lblRatingValue3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblRatingName3.Text = "", "", CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName3.Text)))
      X: =1292
      Y: =376 + 2 * Value(lblRatingPitch.Text) + 2
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 4).Value, "")
      X: =1024
      Y: =376 + 3 * Value(lblRatingPitch.Text) + 2
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack4:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 3 * Value(lblRatingPitch.Text) + 8
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblRatingName4.Text <> ""
- rectRatingFill4:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 3 * Value(lblRatingPitch.Text) + 8
      Width: |-
        =146 * CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName4.Text)) / Max(1, CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblRatingName4.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Visible: |-
        =lblRatingName4.Text <> ""
- lblRatingValue4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblRatingName4.Text = "", "", CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName4.Text)))
      X: =1292
      Y: =376 + 3 * Value(lblRatingPitch.Text) + 2
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblRatingName5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(Choices(PerformanceInsights.PerformanceRating), 5).Value, "")
      X: =1024
      Y: =376 + 4 * Value(lblRatingPitch.Text) + 2
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectRatingTrack5:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 4 * Value(lblRatingPitch.Text) + 8
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblRatingName5.Text <> ""
- rectRatingFill5:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =376 + 4 * Value(lblRatingPitch.Text) + 8
      Width: |-
        =146 * CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName5.Text)) / Max(1, CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)))))
      Height: =12
      Fill: |-
        =Switch(lblRatingName5.Text, "Excellent", varGreen, "Good", varTeal, "Average", varAmber, "Needs Improvement", varRed, varIndigo)
      Visible: |-
        =lblRatingName5.Text <> ""
- lblRatingValue5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblRatingName5.Text = "", "", CountRows(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && PerformanceRating.Value = lblRatingName5.Text)))
      X: =1292
      Y: =376 + 4 * Value(lblRatingPitch.Text) + 2
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- rectTopChart:
    Control: Rectangle@2.3.0
    Properties:
      X: =1008
      Y: =524
      Width: =328
      Height: =226
      Fill: =varCard
      BorderColor: =varBorder
      BorderThickness: =1
- lblTopChartTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Highest Review Scores"
      X: =1024
      Y: =534
      Width: =296
      Height: =28
      Size: =16
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
- lblTopChartSub:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Top 5 reviews in the current view"
      X: =1024
      Y: =560
      Width: =296
      Height: =20
      Size: =11
      Color: =varMuted
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- lblTopName1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 1).Title, "")
      X: =1024
      Y: =590
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectTopTrack1:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =596
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblTopName1.Text <> ""
- rectTopFill1:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =596
      Width: |-
        =146 * Min(100, Max(0, IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 1).OverallScore, 0))) / 100
      Height: =12
      Fill: =varIndigo
      Visible: |-
        =lblTopName1.Text <> ""
- lblTopValue1:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblTopName1.Text = "", "", IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 1).OverallScore, 0))
      X: =1292
      Y: =590
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblTopName2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 2).Title, "")
      X: =1024
      Y: =620
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectTopTrack2:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =626
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblTopName2.Text <> ""
- rectTopFill2:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =626
      Width: |-
        =146 * Min(100, Max(0, IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 2).OverallScore, 0))) / 100
      Height: =12
      Fill: =varIndigo
      Visible: |-
        =lblTopName2.Text <> ""
- lblTopValue2:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblTopName2.Text = "", "", IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 2).OverallScore, 0))
      X: =1292
      Y: =620
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblTopName3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 3).Title, "")
      X: =1024
      Y: =650
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectTopTrack3:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =656
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblTopName3.Text <> ""
- rectTopFill3:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =656
      Width: |-
        =146 * Min(100, Max(0, IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 3).OverallScore, 0))) / 100
      Height: =12
      Fill: =varIndigo
      Visible: |-
        =lblTopName3.Text <> ""
- lblTopValue3:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblTopName3.Text = "", "", IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 3).OverallScore, 0))
      X: =1292
      Y: =650
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblTopName4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 4).Title, "")
      X: =1024
      Y: =680
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectTopTrack4:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =686
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblTopName4.Text <> ""
- rectTopFill4:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =686
      Width: |-
        =146 * Min(100, Max(0, IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 4).OverallScore, 0))) / 100
      Height: =12
      Fill: =varIndigo
      Visible: |-
        =lblTopName4.Text <> ""
- lblTopValue4:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblTopName4.Text = "", "", IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 4).OverallScore, 0))
      X: =1292
      Y: =680
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- lblTopName5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 5).Title, "")
      X: =1024
      Y: =710
      Width: =112
      Height: =24
      Size: =11
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
- rectTopTrack5:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =716
      Width: =146
      Height: =12
      Fill: |-
        =RGBA(226, 232, 240, 1)
      Visible: |-
        =lblTopName5.Text <> ""
- rectTopFill5:
    Control: Rectangle@2.3.0
    Properties:
      X: =1140
      Y: =716
      Width: |-
        =146 * Min(100, Max(0, IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 5).OverallScore, 0))) / 100
      Height: =12
      Fill: =varIndigo
      Visible: |-
        =lblTopName5.Text <> ""
- lblTopValue5:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(lblTopName5.Text = "", "", IfError(Index(SortByColumns(Filter(PerformanceInsights, (IsBlank(txtRevSearch.Text) || StartsWith(Title, txtRevSearch.Text) || StartsWith(EmployeeID, txtRevSearch.Text)) && (ddRevRating.Selected.Value = "All Ratings" || PerformanceRating.Value = ddRevRating.Selected.Value)), "OverallScore", SortOrder.Descending), 5).OverallScore, 0))
      X: =1292
      Y: =710
      Width: =36
      Height: =24
      Size: =13
      Color: =varText
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Align: =Align.Right
- btnAddReview:
    Control: Classic/Button@2.2.0
    Properties:
      Text: |-
        ="+ Add review"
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
        =Set(varRevPanelMode, "New");
        Set(varRevMessage, "");
        Reset(ddRevEmployee); Reset(dpRevDate); Reset(txtRevScore); Reset(ddRevFormRating);
        Set(varShowRevPanel, true)
      HoverFill: |-
        =ColorFade(varIndigo, -0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
- rectRevPanelShade:
    Control: Rectangle@2.3.0
    Properties:
      X: =0
      Y: =0
      Width: =1366
      Height: =768
      Fill: |-
        =RGBA(15, 23, 42, 0.45)
      Visible: =varShowRevPanel = true
- rectRevPanel:
    Control: Rectangle@2.3.0
    Properties:
      X: =936
      Y: =0
      Width: =430
      Height: =768
      Fill: =Color.White
      Visible: =varShowRevPanel = true
- lblRevPanelTitle:
    Control: Label@2.5.1
    Properties:
      Text: |-
        =If(varRevPanelMode = "Edit", "Edit review", "Add review")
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
      Visible: =varShowRevPanel = true
- lblCapRevEmp:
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
      Visible: =varShowRevPanel = true
- ddRevEmployee:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: |-
        =SortByColumns(ForAll(PeoplePulse, {Value: Title & " (" & EmployeeID & ")", Id: EmployeeID, Nm: Title}), "Value", SortOrder.Ascending)
      Default: |-
        =If(varRevPanelMode = "Edit", varEditRev.Title & " (" & varEditRev.EmployeeID & ")", "")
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
      Visible: =varShowRevPanel = true
      DisplayMode: |-
        =If(varRevPanelMode = "Edit", DisplayMode.View, DisplayMode.Edit)
- lblCapRevDate:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Review date *"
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
      Visible: =varShowRevPanel = true
- dpRevDate:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: |-
        =If(varRevPanelMode = "Edit", varEditRev.ReviewDate, Today())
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
      Visible: =varShowRevPanel = true
- lblCapRevScore:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Overall score (0 to 100) *"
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
      Visible: =varShowRevPanel = true
- lblCapRevRating:
    Control: Label@2.5.1
    Properties:
      Text: |-
        ="Rating *"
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
      Visible: =varShowRevPanel = true
- txtRevScore:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: |-
        =If(varRevPanelMode = "Edit", Text(varEditRev.OverallScore), "")
      HintText: |-
        ="e.g. 85"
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
      Visible: =varShowRevPanel = true
- ddRevFormRating:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =Choices(PerformanceInsights.PerformanceRating)
      Default: |-
        =If(varRevPanelMode = "Edit", varEditRev.PerformanceRating.Value, "")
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
      Visible: =varShowRevPanel = true
- lblRevMessage:
    Control: Label@2.5.1
    Properties:
      Text: =varRevMessage
      X: =956
      Y: =280
      Width: =390
      Height: =44
      Size: =12
      Color: =varRed
      Font: |-
        =Font.'Segoe UI'
      VerticalAlign: =VerticalAlign.Middle
      FontWeight: =FontWeight.Bold
      Visible: =varShowRevPanel = true
- btnRevSave:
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
            varRevPanelMode = "New" && IsBlank(ddRevEmployee.Selected.Id),
            Set(varRevMessage, "Please choose an employee."),
            IsBlank(IfError(Value(Trim(txtRevScore.Text)), Blank())) || IfError(Value(Trim(txtRevScore.Text)), Blank()) < 0 || IfError(Value(Trim(txtRevScore.Text)), Blank()) > 100,
            Set(varRevMessage, "Score must be a number from 0 to 100."),
            varRevPanelMode = "New" && !IsBlank(LookUp(PerformanceInsights, EmployeeID = ddRevEmployee.Selected.Id && ReviewDate = dpRevDate.SelectedDate)),
            Set(varRevMessage, "This employee already has a review for that date."),
            If(
                varRevPanelMode = "New",
                Patch(PerformanceInsights, Defaults(PerformanceInsights), {Title: ddRevEmployee.Selected.Nm, EmployeeID: ddRevEmployee.Selected.Id, ReviewDate: dpRevDate.SelectedDate, OverallScore: Value(Trim(txtRevScore.Text)), PerformanceRating: {Value: ddRevFormRating.Selected.Value}}),
                Patch(PerformanceInsights, varEditRev, {ReviewDate: dpRevDate.SelectedDate, OverallScore: Value(Trim(txtRevScore.Text)), PerformanceRating: {Value: ddRevFormRating.Selected.Value}})
            );
            If(
                IsEmpty(Errors(PerformanceInsights)),
                Set(varShowRevPanel, false);
                Set(varRevMessage, "");
                Notify("Review saved successfully.", NotificationType.Success),
                Set(varRevMessage, "Could not save: " & First(Errors(PerformanceInsights)).Message)
            )
        )
      HoverFill: |-
        =ColorFade(varIndigo, -0.1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      Visible: =varShowRevPanel = true
- btnRevCancel:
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
        =Set(varShowRevPanel, false); Set(varRevMessage, "")
      HoverFill: |-
        =RGBA(226, 232, 240, 1)
      RadiusTopLeft: =8
      RadiusTopRight: =8
      RadiusBottomLeft: =8
      RadiusBottomRight: =8
      Visible: =varShowRevPanel = true
