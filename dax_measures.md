# DAX measures

## Base measures and currency switch

```dax
Volume Cups Sales =
SUM ( 'Coffee_data'[Volume in cups Sales] )
```

```dax
Value Sales CHF =
SUMX (
    'Coffee_data',
    'Coffee_data'[Value Sales Local] * RELATED ( 'Dim_FOREX_CHF'[CHF] )
)
```

```dax
Value Sales EUR =
SUMX (
    'Coffee_data',
    'Coffee_data'[Value Sales Local] * RELATED ( 'Dim_FOREX_EUR'[EUR] )
)
```

```dax
Selected Value Sales =
VAR SelectedCurrency = SELECTEDVALUE('Currency_Selection'[Currency], "Sales EUR")
RETURN SWITCH(SelectedCurrency, "Sales CHF", [Value Sales CHF], [Value Sales EUR])
```

## MAT (moving annual total)

```dax
Sales MAT TY =
VAR MaxDATE = MAX('Calendar'[Date])
RETURN CALCULATE([Selected Value Sales], DATESINPERIOD('Calendar'[Date], MaxDATE, -12, MONTH))
```

```dax
Sales MAT YA =
VAR MaxDATE = MAX('Calendar'[Date]) VAR MaxDateYA = EDATE(MaxDATE, -12)
RETURN CALCULATE([Selected Value Sales], DATESINPERIOD('Calendar'[Date], MaxDateYA, -12,MONTH))
```

```dax
Sales MAT TY vs YA (Abs) =
[Sales MAT TY] - [Sales MAT YA]
```

```dax
Sales MAT TY vs YA (%) =
DIVIDE([Sales MAT TY vs YA (Abs)], [Sales MAT YA])
```

```dax
Share MAT TY =
DIVIDE ([Sales MAT TY],CALCULATE ( [Sales MAT TY], ALL ( 'Coffee_data' ) ))
```

## YTD (year to date)

```dax
Sales YTD TY =
TOTALYTD([Selected Value Sales], 'Calendar'[Date])
```

```dax
Sales YTD YA =
VAR MaxDATE = MAX ( 'Calendar'[Date] )
RETURN
    CALCULATE (
        [Selected Value Sales],
        DATESBETWEEN ( 'Calendar'[Date], DATE ( YEAR ( MaxDATE ) - 1, 1, 1 ), EDATE ( MaxDATE, -12 ) )
    )
```

```dax
Sales YTD TY vs YA (Abs) =
[Sales YTD TY] - [Sales YTD YA]
```

```dax
Sales YTD TY vs YA (%) =
DIVIDE([Sales YTD TY vs YA (Abs)], [Sales YTD YA])
```

```dax
Share YTD TY =
DIVIDE ([Sales YTD TY],CALCULATE ( [Sales YTD TY], ALL ( 'Coffee_data' )))
```

## MTD (month to date)

```dax
Sales MTD TY =
TOTALMTD([Selected Value Sales],'Calendar'[Date])
```

```dax
Sales MTD YA =
CALCULATE([Sales MTD TY], SAMEPERIODLASTYEAR('Calendar'[Date]))
```

```dax
Sales MTD TY vs YA (Abs) =
[Sales MTD TY] - [Sales MTD YA]
```

```dax
Sales MTD TY vs YA (%) =
DIVIDE([Sales MTD TY vs YA (Abs)], [Sales MTD YA])
```

```dax
Share MTD TY =
DIVIDE ([Sales MTD TY], CALCULATE ( [Sales MTD TY], ALL ( 'Coffee_data' ) ))
```

## MAT chart by periods

```dax
Chart MAT Sales =
VAR CurrentPeriod = SELECTEDVALUE ( 'Periods_Table'[Period_Name] )
RETURN
IF (
    CurrentPeriod = "MAT TY",
    [Sales MAT TY],
    CALCULATE (
        [Selected Value Sales],
        'Calendar'[MonthYear] = CurrentPeriod
    )
)
```

## Source reconciliation (NCB vs MASH)

```dax
NCB data =
VAR SelectedPeriod = SELECTEDVALUE ( 'Periods_Selection'[Period], "MAT" )
RETURN
SWITCH (
    SelectedPeriod,
    "MAT", SUM ( 'NCB Extraction'[Value MAT] ),
    "MAT LY", SUM ( 'NCB Extraction'[Value MAT LY] ),
    "YTD", SUM ( 'NCB Extraction'[Value YTD] ),
    "YTD LY", SUM ( 'NCB Extraction'[Value YTD LY] ),
    SUM ( 'NCB Extraction'[Value MAT] )
)
```

```dax
MASH data =
VAR SelectedPeriod = SELECTEDVALUE ( 'Periods_Selection'[Period], "MAT" )
RETURN
SWITCH (
    SelectedPeriod,
    "MAT", SUM ( 'MASH Extraction'[MAT Value Sales] ),
    "MAT LY", SUM ( 'MASH Extraction'[MAT Value Sales ly] ),
    "YTD", SUM ( 'MASH Extraction'[YTD Value Sales] ),
    "YTD LY", SUM ( 'MASH Extraction'[YTD Value Sales ly] ),
    SUM ( 'MASH Extraction'[MAT Value Sales] )
)
```

```dax
Data Mismatch =
[NCB data] - [MASH data]
```

```dax
% Difference =
DIVIDE ( [Data Mismatch], [MASH data] )
```

```dax
% Difference Duplicated =
DIVIDE ( [Data Mismatch], [MASH data] )
```

```dax
Color_Marker =
VAR AbsDiffPct = ABS ( [% Difference] )
RETURN
SWITCH (
    TRUE (),
    AbsDiffPct > 0.10, "#E60000",   // red
    AbsDiffPct > 0.05, "#FFC000",   // yellow
    "#00B050"                        // green
)
```

```dax
Visual1_Subtitle =
"Total NCB Value: $" & FORMAT ( [NCB data] / 1000000, "0.0" ) & "M" & UNICHAR(10) &
"Total MASH Value: $" & FORMAT ( [MASH data] / 1000000, "0.0" ) & "M" & UNICHAR(10) &
"Total Data Mismatch: $" & FORMAT ( [Data Mismatch] / 1000000, "0.0" ) & "M" & UNICHAR(10) &
"Total % Mismatch: " & FORMAT ( [% Difference], "0.0%" )
```

```dax
Label_Country_Diff =
SELECTEDVALUE ( 'DimCountries'[Country] ) & ": " & FORMAT ( [% Difference], "0.00%" )
```

```dax
Err Upper =
MAX([Data Mismatch], 0)
```

```dax
Err Lower =
MIN([Data Mismatch], 0)
```

```dax
Applied Filters Text =
"Filters Applied:" & UNICHAR(10) & UNICHAR(10) &
"Date: " & IF ( ISFILTERED ( 'Calendar_Advanced'[MonthYear] ), SELECTEDVALUE ( 'Calendar_Advanced'[MonthYear], "Multiple" ), "All" ) & UNICHAR(10) &
"Country: " & IF ( ISFILTERED ( 'DimCountries'[Country] ), SELECTEDVALUE ( 'DimCountries'[Country], "Multiple" ), "All" ) & UNICHAR(10) &
"Player: " & IF ( ISFILTERED ( 'DimPlayers'[Player] ), SELECTEDVALUE ( 'DimPlayers'[Player], "Multiple" ), "Total Market" )
```
