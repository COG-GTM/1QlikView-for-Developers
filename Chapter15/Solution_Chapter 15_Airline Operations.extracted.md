# Extracted contents — Solution_Chapter 15_Airline Operations.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (52.3 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-10-22 22:57:55
- **Sheets:** Dashboard (`Document\SH03`), Analysis (`Document\SH_Analysis`), Reports (`Document\SH05`), ='Details for ' & [Carrier Name] (`Document\SH17`), Associations (`Document\SH01`), Gauge Styles (`Document\SH04`), Other Charts (`Document\SH06`), Other representations (`Document\SH08`), Data Consistency (`Document\SH09`), Variables (`Document\SH10`), Advanced Expressions (`Document\SH11`), Set Analysis (`Document\SH12`), Point In Time Reporting (`Document\SH13`), Comparative Analysis (`Document\SH15`), Employment Data (`Document\SH16`)

## Data Sources (lineage)

- `AUTOGENERATE`
- `INLINE`
- `RESIDENT Main Data`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\1.source data\metadata\comments.xls`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\airlines.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\carrier groups.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\carrier operating region.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\destination airports.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\destination markets.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\distance groups.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\flight data.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\flight types.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\origin airports.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\source\origin markets.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\transformed\aircraft types transformed.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 12 - 14\qlikview development\airline operations\3.qvd\transformed\employment statistics.qvd`

## Tables

| Table | Fields | Key fields | Rows | Role |
|-------|-------:|-----------:|-----:|------|
| INLFED | 2 | 1 | 4 | dimension |
| Main Data | 68 | 11 | 1256075 | **fact (likely)** |
| Master Calendar | 7 | 1 | 1065 | dimension |
| Carrier Groups | 2 | 1 | 8 | dimension |
| Airlines | 2 | 1 | 336 | dimension |
| Carrier Operating Region | 2 | 1 | 7 | dimension |
| Flight Types | 2 | 2 | 4 | **fact (likely)** |
| Aircraft Types | 11 | 1 | 180 | dimension |
| Distance Groups | 2 | 1 | 22 | dimension |
| Origin Airports | 2 | 1 | 2124 | dimension |
| Destination Airports | 2 | 1 | 2185 | dimension |
| Origin Markets | 2 | 1 | 1859 | dimension |
| Destination Markets | 2 | 1 | 1917 | dimension |
| INLFED-1 | 2 | 0 | 3 | dimension |
| $$SysTable 14 | 3 | 2 | 108 | system/synthetic |
| $$SysTable 15 | 3 | 1 | 14 | system/synthetic |
| $$SysTable 16 | 2 | 1 | 96 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `Flight Type` | 4 | $key, $ascii, $text |
| `%Airline ID` | 337 | $key, $hidden, $numeric, $integer |
| `%Carrier Group ID` | 8 | $key, $hidden, $numeric, $integer |
| `%Region Code` | 7 | $key, $hidden, $ascii, $text |
| `%Origin Airport ID` | 2124 | $key, $hidden, $numeric, $integer |
| `%Origin Airport Market ID` | 1859 | $key, $hidden, $numeric, $integer, $timestamp, $date |
| `%Destination Airport ID` | 2185 | $key, $hidden, $numeric, $integer |
| `%Destination Airport Market ID` | 1917 | $key, $hidden, $numeric, $integer, $timestamp, $date |
| `%Aircraft Type ID` | 180 | $key, $hidden, $numeric, $integer |
| `%Distance Group ID` | 22 | $key, $hidden, $numeric, $integer |
| `%Datasource ID` | 4 | $key, $hidden, $ascii, $text |
| `Period` | 36 | $key, $numeric, $integer |

## Fields by table

- **INLFED** (2): `Flight Type`, `%FLIGHTTYPE`
- **Flight Types** (2): `Flight Type`, `%Datasource ID`
- **Main Data** (68): `%Airline ID`, `%Carrier Group ID`, `%Unique Carrier Code`, `%Unique Carrier Entity Code`, `%Region Code`, `%Origin Airport ID`, `%Origin Airport Sequence ID`, `%Origin Airport Market ID`, `%Origin World Area Code`, `%Destination Airport ID`, `%Destination Airport Sequence ID`, `%Destination Airport Market ID`, `%Destination World Area Code`, `%Aircraft Group ID`, `%Aircraft Type ID`, `%Aircraft Configuration ID`, `%Distance Group ID`, `%Service Class ID`, `%Datasource ID`, `# Departures Scheduled`, `# Departures Performed`, `# Payload`, `Distance`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`, `# Transported Mail`, `# Ramp-To-Ramp Time`, `# Air Time`, `Unique Carrier`, `Carrier Code`, `Carrier Name`, `Origin Airport Code`, `Origin City`, `Origin State Code`, `Origin State FIPS`, `Origin State`, `Origin Country Code`, `Origin Country`, `Destination Airport Code`, `Destination City`, `Destination State Code`, `Destination State FIPS`, `Destination State`, `Destination Country Code`, `Destination Country`, `Period`, `From - To Airport Code`, `From - To Airport ID`, `From - To City`, `From - To State Code`, `From - To State`, `# M-Delta Total Employees`, `# M-Delta Full Time Employees`, `# M-Delta Part Time Employees`, `# M-Delta Equivalent FTEs`, `# Q-Delta Total Employees`, `# Q-Delta Full Time Employees`, `# Q-Delta Part Time Employees`, `# Q-Delta Equivalent FTEs`, `# Y-Delta Total Employees`, `# Y-Delta Full Time Employees`, `# Y-Delta Part Time Employees`, `# Y-Delta Equivalent FTEs`, `# Total Employees`, `# Full Time Employees`, `# Part Time Employees`, `# Equivalent FTEs`
- **Airlines** (2): `%Airline ID`, `Airline`
- **Carrier Groups** (2): `%Carrier Group ID`, `Carrier Group`
- **Carrier Operating Region** (2): `%Region Code`, `Carrier's Operating Region`
- **Origin Airports** (2): `%Origin Airport ID`, `Origin Airport`
- **Origin Markets** (2): `%Origin Airport Market ID`, `Origin Market`
- **Destination Airports** (2): `%Destination Airport ID`, `Destination Airport`
- **Destination Markets** (2): `%Destination Airport Market ID`, `Destination Market`
- **Aircraft Types** (11): `%Aircraft Type ID`, `Aircraft Name`, `Aircraft Manufacturer`, `Aircraft Manufacturer Country`, `Aircraft Name Full`, `Aircraft Name Abbreviated`, `Aircraft Begin Date`, `Aircraft End Date`, `Aircraft Age Classification`, `Aircraft Engine Type`, `Aircraft Number Of Engines`
- **Distance Groups** (2): `%Distance Group ID`, `Distance Interval`
- **Master Calendar** (7): `Period`, `Year`, `Month`, `Year - Month`, `Quarter`, `QuarterID`, `PeriodID`
- **INLFED-1** (2): `Metric Name`, `eMetric`

## Drill-down / cyclic groups

- **Time** (drill-down): `Year` > `Month`
- **Airline_Origin_Destination** (cyclic): `Airline` > `Origin Country` > `Destination Country`

## Variables

**User / expression variables:**

| Variable | Definition |
|----------|------------|
| `eLoadFactor` | `(Sum ([# Transported Passengers]) / Sum ([# Available Seats]))` |
| `ePerformedVsScheduled` | `(Sum([# Departures Performed]) / Sum([# Departures Scheduled]))` |
| `eAirTime` | `(Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time]))` |
| `eEnplanedPassengers` | `(Sum ([# Transported Passengers]) / 1000000)` |
| `eDeparturesPerformed` | `(Sum ([# Departures Performed]) / 1000)` |
| `eRevenuePassengerMiles` | `(Sum ([# Transported Passengers] * Distance) / 1000000)` |
| `eAvailableSeatMiles` | `(Sum ([# Available Seats] * Distance) / 1000000)` |
| `eAvailableSeats` | `(Sum ([# Available Seats]) / 1000000)` |
| `vLoadMainData` | `Y` |
| `vFolderSourceData` | `..\Data Files\` |
| `vTop` | `10` |
| `vTotalFTEs` | `= Sum([# Equivalent FTEs])` |
| `eFTEs` | `Sum([# Equivalent FTEs])` |
| `eDeparturesPerformed_VarUnit` | `Sum([# Departures Performed]) / $1` |
| `vSetYTD` | `PeriodID = {"<=$(=Max(PeriodID))"},
Year = {$(=Max(Year))},
Quarter = ,
Period = ,
Month =` |
| `vSetQTD` | `PeriodID = {"<=$(=Max(PeriodID))"},
QuarterID = {$(=Max(QuarterID))},
Year = ,
Quarter = ,
Period = ,
Month =` |
| `vSetMTD` | `PeriodID = {$(=Max(PeriodID))},
Year = ,
Quarter = ,
Period = ,
Month =` |
| `vSetPreviousMonth` | `PeriodID = {$(=Max(PeriodID) - 1)},
Year = ,
Quarter = ,
Period = ,
Month =` |
| `vSetPreviousQuarter` | `QuarterID = {$(=Max(QuarterID) - 1)},
Year = ,
Quarter = ,
Period = ,
Month =` |
| `vSetLYMTD` | `PeriodID = {$(=Max(PeriodID) - 12)},
Year = {$(=Max(Year)-1)},
Quarter = ,
Period = ,
Month =` |
| `vSetLYQTD` | `QuarterID = {$(=Max(QuarterID) - 4)},
Year = ,
Quarter = ,
Period = ,
Month =` |
| `vSetLYYTD` | `PeriodID = {"<=$(=Max(PeriodID) - 12)"},
Year = {$(=Max(Year)-1)},
Quarter = ,
Period = ,
Month =` |
| `vSetRolling12` | `PeriodID = {">=$(=Max(PeriodID) - 11)<=$(=Max(PeriodID))"},
Year = ,
Quarter = ,
Period = ,
Month =` |
| `vSetPreviousNMonth` | `PeriodID = {$(=Max(PeriodID) - $1)},
Year = ,
Quarter = ,
Period = ,
Month =` |

<details><summary>Reserved / config variables (formatting & environment)</summary>

| Variable | Value |
|----------|-------|
| `CD` | `F:` |
| `QvPath` | `C:\PROGRA~1\QlikView` |
| `QvRoot` | `C:` |
| `QvWorkPath` | `C:\Users\Mike\Dropbox\QlikView Book\Book Files\Chapters 12 - 14\QlikView Development\Airline Operations\4.Applications` |
| `QvWorkRoot` | `C:` |
| `WinPath` | `C:\Windows` |
| `WinRoot` | `C:` |
| `ErrorMode` |  |
| `StripComments` |  |
| `OpenUrlTimeout` |  |
| `ScriptErrorCount` | `0` |
| `ScriptErrorList` |  |
| `ScriptError` |  |
| `ThousandSep` | `,` |
| `DecimalSep` | `.` |
| `MoneyThousandSep` | `,` |
| `MoneyDecimalSep` | `.` |
| `MoneyFormat` | `$#,##0.00;-$#,##0.00` |
| `TimeFormat` | `hh:mm:ss` |
| `DateFormat` | `YYYY-MM-DD` |
| `TimestampFormat` | `YYYY-MM-DD hh:mm:ss[.fff]` |
| `MonthNames` | `Jan;Feb;Mar;Apr;May;Jun;Jul;Aug;Sep;Oct;Nov;Dec` |
| `DayNames` | `Mon;Tue;Wed;Thu;Fri;Sat;Sun` |
| `FLOPPY` | `H:` |
| `HidePrefix` | `%` |
| `FLOPPY2` | `I:` |
| `FLOPPY3` | `I:` |

</details>

## Chart objects & expressions

### CH01 — Traffic per Year [Line Chart]
- **Dimensions:** `Time`
- **# of Flights**: `Sum ([# Departures Performed])`
- **# of Enplanned Passengers**: `Sum ([# Transported Passengers])`
- **Transported Freight**: `Sum ([# Transported Freight])`
- **Transported Mail**: `Sum ([# Transported Mail])`

### CH02 — Top 10 Routes [Straight Table]
- **Dimensions:** `From - To City`
- **Flights**: `Sum ([# Departures Performed])`
- **Passengers**: `Sum ([# Transported Passengers])`
- **Freight**: `Sum ([# Transported Freight])`
- **Mail**: `Sum ([# Transported Mail])`

### CH03 — # of Passengers/Available Seats (x 1 million) by Flight Type [Combo Chart]
- **Dimensions:** `Flight Type`
- **# of Passengers**: `$(eEnplanedPassengers)`
- **# of Available Seats**: `$(eAvailableSeats)`
- **Load Factor**: `=$(eLoadFactor)`

### CH04 — Transported passengers vs mail [Scatter Chart]
- **Dimensions:** `Carrier Name`
- **# Transported Mail**: `Sum ([# Transported Mail])`
- **# Transported Passengers**: `Sum ([# Transported Passengers])`
- **(no label)**: `Sum([# Departures Performed])`

### CH05 — Load Factor % [Gauge Chart]
- **Load Factor %**: `$(eLoadFactor)`

### CH06 — Performed vs Scheduled [Gauge Chart]
- **Performed vs Scheduled**: `$(ePerformedVsScheduled)`

### CH07 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH08 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH09 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH11 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH12 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH13 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH14 — Air Time % [Gauge Chart]
- **Air Time %**: `Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time])`

### CH15 — Market Share [Pie Chart]
- **Dimensions:** `Carrier Name`
- **Market Share**: `Sum([# Transported Passengers])`
- **Carrier**: `if(count(distinct [Carrier Name]) = 1, [Carrier Name], 'Others')`

### CH21 — KPIs per Airline [Straight Table]
- **Dimensions:** `Airline_Origin_Destination`
- **Load Factor %**: `$(eLoadFactor)`
- **Performed vs scheduled flights**: `$(ePerformedVsScheduled)`
- **Air time %**: `$(eAirTime)`

### CH22 — Passengers/departures per Airline/Period [Pivot Table]
- **Dimensions:** `Carrier Group` | `Airline` | `Year` | `Month`
- **Enplaned passengers (millions)**: `$(eEnplanedPassengers)`
- **Departures Performed (thousands)**: `$(eDeparturesPerformed)`

### CH24 — Radar Chart [Radar Chart]
- **Dimensions:** `Month`
- **(no label)**: `$(eEnplanedPassengers)`

### CH25 — Mekko Chart [Mekko Chart]
- **Dimensions:** `Flight Type` | `Year`
- **(no label)**: `$(eEnplanedPassengers)`

### CH26 — Grid Chart [Grid Chart]
- **Dimensions:** `Year` | `Quarter` | `Flight Type`
- **(no label)**: `$(eEnplanedPassengers)`

### CH27 — Funnel Chart [Funnel Chart]
- **Dimensions:** `=if([Flight Type]='Domestic, US Carriers Only', 'Open',
if([Flight Type]='International, Foreign Carriers', 'Negotiating', 'Closed'))`
- **Transported passengers**: `$(eEnplanedPassengers)`

### CH28 — Block Chart [Block Chart]
- **Dimensions:** `Destination Country` | `Destination City`
- **(no label)**: `$(eEnplanedPassengers)`

### CH38 — Other representations [Straight Table]
- **Dimensions:** `Aircraft Engine Type` | `Aircraft Number Of Engines`
- **Linear gauge**: `$(eLoadFactor)`
- **Load Factor %**: `$(eLoadFactor)`
- **Traffic light**: `$(ePerformedVsScheduled)`
- **Performed vs scheduled flights**: `$(ePerformedVsScheduled)`
- **Mini chart**: `$(eAirTime)`
- **Air time %**: `$(eAirTime)`

### CH41 — Traffic per Year by Flight Type [Line Chart]
- **Dimensions:** `Flight Type` | `Month`
- **Load factor %**: `$(eLoadFactor)`

### CH42 — Top N Flights [Bar Chart]
- **Dimensions:** `Carrier Name`
- **Flights**: `Sum([# Departures Performed])`

### CH43 — FTE % to Total [Straight Table]
- **Dimensions:** `Carrier Name`
- **FTE % to Total**: `Sum([# Equivalent FTEs]) / $(vTotalFTEs)`

### CH44 — FTEs [Straight Table]
- **Dimensions:** `Carrier Name`
- **FTEs**: `$(eFTEs)`

### CH45 — # of Flights [Straight Table]
- **Dimensions:** `Carrier Group`
- **# of Flights**: `$(eDeparturesPerformed_VarUnit(1))`
- **# of Flights (thousands)**: `$(eDeparturesPerformed_VarUnit(1000))`
- **# of Flights (millions)**: `$(eDeparturesPerformed_VarUnit(1000000))`

### CH46 — # of Flights by Carrier Group [Pie Chart]
- **Dimensions:** `Carrier Group`
- **(no label)**: `$($(=eMetric))`

### CH47 — Using the TOTAL Qualifier [Pivot Table]
- **Dimensions:** `Carrier Group` | `Airline` | `Year` | `Month`
- **Enplaned passengers (millions)**: `$(eEnplanedPassengers)`
- **Departures Performed (thousands)**: `$(eDeparturesPerformed)`
- **Participation to the whole**: `Sum([# Departures Performed]) / Sum(TOTAL [# Departures Performed])`
- **% vs the Carrier’s whole**: `Sum([# Departures Performed]) / Sum(TOTAL <[Carrier Group], [Carrier Name]> [# Departures Performed])`
- **% vs the Carrier’s whole per year**: `Sum([# Departures Performed]) / Sum(TOTAL <[Carrier Group], [Carrier Name], Year> [# Departures Performed])`

### CH48 — Carrier Classification by # of Interstate Routes [Straight Table]
- **Dimensions:** `=Aggr(Count(DISTINCT [From - To State Code]), [Carrier Name])`
- **# of Carriers**: `Count(DISTINCT [Carrier Name])`

### CH49 — Average Load Factor per Route per Airline [Straight Table]
- **Dimensions:** `Carrier Name`
- **Average Load Factor per Route**: `Avg(Aggr($(eLoadFactor), Airline, [From - To Airport ID]))`
- **Airline's Global Load Factor**: `$(eLoadFactor)`

### CH50 — Load Factor % Heat Map [Pivot Table]
- **Dimensions:** `Carrier Name` | `Year` | `Month`
- **Load Factor %**: `$(eLoadFactor)`

### CH51 — Load Factor % Heat Map [Pivot Table]
- **Dimensions:** `Carrier Name` | `Year` | `Month`
- **Load Factor %**: `$(eLoadFactor)`

### CH52 — # of Carriers by Interval [Straight Table]
- **Dimensions:** `=Replace(Aggr(Class(Count(DISTINCT [From - To State Code]), 100), [Carrier Name]), '<= x <', ' - ')`
- **# of Carriers**: `Count(DISTINCT [Carrier Name])`

### CH53 — # of Airlines vs Load Factor % [Bar Chart]
- **Dimensions:** `=Replace(Aggr(Class($(eLoadFactor)*100, 10), [Carrier Name]), '<= x <', ' - ')`
- **# of Airlines**: `Count(DISTINCT [Carrier Name])`

### CH54 — # of Airlines vs Load Factor % [Bar Chart]
- **Dimensions:** `=Replace(Aggr(Class($(eLoadFactor)*100, 10), [Carrier Name]), '<= x <', ' - ')`
- **# of Airlines**: `Count(DISTINCT [Carrier Name])`

### CH55 — The Dimensionality function [Pivot Table]
- **Dimensions:** `Carrier Group` | `Airline` | `Aircraft Name`
- **Departures Performed (thousands)**: `$(eDeparturesPerformed)`
- **Dimensionality**: `Dimensionality()`

### CH56 — Pick Function example: Avg Load Factor per Route [Pivot Table]
- **Dimensions:** `Flight Type` | `Carrier Group` | `Carrier Name`
- **Avg Load Factor per Route**: `Pick(Dimensionality() + 1,
	Avg(Aggr($(eLoadFactor), [From - To Airport ID])),
	Avg(Aggr($(eLoadFactor), [From - To Airport ID], [Flight Type])),
	Avg(Aggr($(eLoadFactor), [From - To Airport ID], [Flight Type], [Carrier Group])),
	Avg(Aggr($(eLoadFactor), [From - To Airport ID], [Carrier Group], [Flight Type], [Carrier Name])))`
- **Direct Load Factor**: `$(eLoadFactor)`

### CH57 — Basic Set Analysis Examples [Pivot Table]
- **Dimensions:** `Carrier Group` | `Carrier Name`
- **Foreign Carriers' flights**: `Sum({$<[Carrier Group] = {'Foreign Carriers'}>} [# Departures Performed])`
- **Domestic and Latin America (2010)**: `Sum({$<[Carrier's Operating Region] = {'Domestic', 'Latin America'}, Year = {2010}>} [# Departures Performed])`
- **2010 Flights**: `Sum({$<Year = {2010}>} [# Departures Performed])`
- **2011 Flights**: `Sum({$<Year = {2011}>} [# Departures Performed])`
- **='Current Year Flights (' & Max(Year) & ')'**: `Sum({$<Year = {$(=Max(Year))}>} [# Departures Performed])`
- **='Previous Year Flights (' & (Max(Year) - 1) & ')'**: `Sum({$<Year = {$(=Max(Year)-1)}>} [# Departures Performed])`

### CH58 — Set Operators Example [Pivot Table]
- **Dimensions:** `Carrier Group` | `Carrier Name`
- **This expression will result in the total number of flights performed during 2011 by carriers operating in Latin America plus flights performed during 2010 by carriers operating as Domestic, but excluding Foreign Carriers from both sets.**: `Sum({$<[Carrier's Operating Region] = {'Latin America'}, Year = {2011}> 
	+ <[Carrier's Operating Region] = {'Domestic'}, Year = {2010}>
	- <[Carrier Group] = {'Foreign Carrier'}>} [# Departures Performed])`

### CH59 — Element Functions example [Straight Table]
- **Dimensions:** `Year`
- **Total flights for years that are not selected/associated**: `Sum({1<Year = e(Year)>} [# Departures Performed])`

### CH60 — YTD Flights 2011 vs 2010
(Jan - Dec) [Gauge Chart]
- **Var %**: `(Sum({$<$(vSetYTD)> } [# Departures Performed])
	/
Sum({$<$(vSetLYYTD)> } [# Departures Performed]))
	- 1`

### CH61 — MTD Flights 2011 vs 2010
(Dec) [Gauge Chart]
- **Var %**: `(Sum({$<$(vSetMTD)> } [# Departures Performed])
	/
Sum({$<$(vSetLYMTD)> } [# Departures Performed]))
	- 1`

### CH62 — Dec, 2011 vs 
Nov, 2011 [Gauge Chart]
- **Var %**: `(Sum({$<$(vSetMTD)> } [# Departures Performed])
	/
Sum({$<$(vSetPreviousMonth)> } [# Departures Performed]))
	- 1`

### CH65 — Point In Time Analysis [Straight Table]
- **Dimensions:** `Carrier Name`
- **YTD Flights**: `Sum({$<$(vSetYTD)>} [# Departures Performed])`
- **Current Month Flights**: `Sum({$<$(vSetPreviousNMonth(0))>} [# Departures Performed])`
- **Flights Previous Month**: `Sum({$<$(vSetPreviousNMonth(1))>} [# Departures Performed])`
- **Flights Two Months Ago**: `Sum({$<$(vSetPreviousNMonth(2))>} [# Departures Performed])`

### CH66 — Group A vs Group B [Bar Chart]
- **Dimensions:** `Period`
- **Group A**: `Sum({[Group A] * $} [# Departures Performed])`
- **Group B**: `Sum({[Group B] * $} [# Departures Performed])`

### CH67 — Group A vs Group B [Straight Table]
- **Dimensions:** `Period`
- **Group A**: `Sum({[Group A] * $} [# Departures Performed])`
- **Group B**: `Sum({[Group B] * $} [# Departures Performed])`

### CH68 — Headcount change over time [Combo Chart]
- **Dimensions:** `Period`
- **Full Time HC Change**: `Sum([# M-Delta Full Time Employees])`
- **Part Time HC Change**: `Sum([# M-Delta Part Time Employees])`
- **Total HC Change**: `Sum([# M-Delta Total Employees])`

### CH69 — Total HC Change MTD [Bar Chart]
- **Dimensions:** `Carrier Name`
- **Total HC Change MTD**: `Sum({$<$(vSetMTD)>} [# M-Delta Total Employees])`
- **Total HC Change YTD**: `Sum({$<$(vSetYTD)>} [# M-Delta Total Employees])`
- **Total HC Change**: `Sum([# M-Delta Total Employees])`

### CH70 — Total FTEs MTD [Straight Table]
- **Dimensions:** `Carrier Name`
- **FTEs**: `Sum({$<$(vSetMTD)>} [# Equivalent FTEs])`

