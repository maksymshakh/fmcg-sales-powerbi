# FMCG Coffee Sales Analysis (Power BI)

Power BI dashboard built as a marketing analytics assignment for an FMCG company. It covers global coffee sales across segments, regions, countries and manufacturers, with multi-currency reporting, time intelligence and a reconciliation of two market data sources.

**Tools:** Power BI Desktop, DAX, Power Query, data modeling (star schema, calendar tables)

## Data model

- **Fact tables:** coffee sales (value in local currency, volume in cups), two market data extractions (NCB and MASH) for the reconciliation page
- **Dimensions:** Calendar, Countries, Players, FX rates (EUR, CHF)
- **Helper tables:** currency selection, period selection (MAT / MAT LY / YTD / YTD LY), periods axis for the MAT chart

## Pages

### 1. Sales overview
![Sales overview](screenshots/01_basic_overview.png)

- Value Sales converted from local currency to EUR and CHF row by row (`SUMX` + `RELATED` to FX tables)
- Matrix by segment and zone, sales and volume by country, top manufacturers treemap, monthly volume trend
- Segment slicer applies to all visuals except the total cards (edited interactions)

### 2. Time intelligence
![Time intelligence](screenshots/02_time_intelligence.png)

- **MAT, YTD, MTD** for this year and year ago, absolute and % change, share of total
- Currency switch (EUR / CHF) through one measure (`SELECTEDVALUE` + `SWITCH`), used by all other measures
- Shares ignore filters (`CALCULATE` + `ALL`), top 5 manufacturers by share
- Ready to Drink and Roast & Ground grouped into one segment

### 3. MAT by period and country
![MAT by period and country](screenshots/03_mat_by_period_country.png)

- Monthly sales with a MAT TY total column on the same axis (separate periods table)
- MAT TY and share by country (combo chart), slicers synced with page 2

### 4. Data source reconciliation
![Data source reconciliation](screenshots/04_source_reconciliation.png)

- Compares Value Sales from two market data sources (NCB vs MASH) for MAT, MAT LY, YTD, YTD LY via a period slicer
- Absolute and % difference, traffic-light colors by mismatch size (> 10% red, 5–10% yellow, < 5% green)
- Mismatch heatmap by country and month, dynamic subtitle with totals, card showing applied filters

## DAX

All measures: [dax_measures.md](dax_measures.md)

Example: MAT (moving annual total) for the selected currency

```dax
Sales MAT TY =
VAR MaxDATE = MAX ( 'Calendar'[Date] )
RETURN
    CALCULATE (
        [Selected Value Sales],
        DATESINPERIOD ( 'Calendar'[Date], MaxDATE, -12, MONTH )
    )
```
