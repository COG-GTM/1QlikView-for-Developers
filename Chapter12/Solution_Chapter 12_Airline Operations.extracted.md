# Extracted contents — Solution_Chapter 12_Airline Operations.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (32.4 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-10-21 18:48:28
- **Sheets:** Dashboard (`Document\SH03`), Analysis (`Document\SH_Analysis`), Reports (`Document\SH05`), Associations (`Document\SH01`), Gauge Styles (`Document\SH04`), Other Charts (`Document\SH06`), Other representations (`Document\SH08`), Data Consistency (`Document\SH09`), Variables (`Document\SH10`), Advanced Expressions (`Document\SH11`), Set Analysis (`Document\SH12`), Point In Time Reporting (`Document\SH13`), Comparative Analysis (`Document\SH15`)

## Data Sources (lineage)

- `AUTOGENERATE`
- `INLINE`
- `Provider=Microsoft.Jet.OLEDB.4.0;Data Source=..\Data Files\MDBs\Dimension Tables.mdb;Mode=Share Deny None;Extended Properties="";Jet OLEDB:System database="";Jet OLEDB:Registry Path="";Jet OLEDB:Database Jet OLEDB:Engine Type=5;Jet OLEDB:Database Locking Mode=1;Jet OLEDB:Global Partial Bulk Ops=2;Jet OLEDB:Global Bulk Transactions=1;Jet OLEDB:New Database Jet OLEDB:Create System Database=False;Jet OLEDB:Encrypt Database=False;Jet OLEDB:Don't Copy Locale on Compact=False;Jet OLEDB:Compact Without Replica Repair=False;Jet OLEDB:SFP=False`

  ```qvw
  SQL SELECT *
  	FROM `Destination Airports`
  ```
- `Provider=Microsoft.Jet.OLEDB.4.0;Data Source=..\Data Files\MDBs\Dimension Tables.mdb;Mode=Share Deny None;Extended Properties="";Jet OLEDB:System database="";Jet OLEDB:Registry Path="";Jet OLEDB:Database Jet OLEDB:Engine Type=5;Jet OLEDB:Database Locking Mode=1;Jet OLEDB:Global Partial Bulk Ops=2;Jet OLEDB:Global Bulk Transactions=1;Jet OLEDB:New Database Jet OLEDB:Create System Database=False;Jet OLEDB:Encrypt Database=False;Jet OLEDB:Don't Copy Locale on Compact=False;Jet OLEDB:Compact Without Replica Repair=False;Jet OLEDB:SFP=False`

  ```qvw
  SQL SELECT *
  	FROM `Origin Airports`
  ```
- `Provider=Microsoft.Jet.OLEDB.4.0;Data Source=..\Data Files\MDBs\Dimension Tables.mdb;Mode=Share Deny None;Extended Properties="";Jet OLEDB:System database="";Jet OLEDB:Registry Path="";Jet OLEDB:Database Jet OLEDB:Engine Type=5;Jet OLEDB:Database Locking Mode=1;Jet OLEDB:Global Partial Bulk Ops=2;Jet OLEDB:Global Bulk Transactions=1;Jet OLEDB:New Database Jet OLEDB:Create System Database=False;Jet OLEDB:Encrypt Database=False;Jet OLEDB:Don't Copy Locale on Compact=False;Jet OLEDB:Compact Without Replica Repair=False;Jet OLEDB:SFP=False`

  ```qvw
  [Destination Airports]:
  	Left Keep ([Main Data])
  	LOAD `%Destination Airport ID`,
  	    `Destination Airport`;SQL SELECT *
  	FROM `Destination Airports`
  ```
- `Provider=Microsoft.Jet.OLEDB.4.0;Data Source=..\Data Files\MDBs\Dimension Tables.mdb;Mode=Share Deny None;Extended Properties="";Jet OLEDB:System database="";Jet OLEDB:Registry Path="";Jet OLEDB:Database Jet OLEDB:Engine Type=5;Jet OLEDB:Database Locking Mode=1;Jet OLEDB:Global Partial Bulk Ops=2;Jet OLEDB:Global Bulk Transactions=1;Jet OLEDB:New Database Jet OLEDB:Create System Database=False;Jet OLEDB:Encrypt Database=False;Jet OLEDB:Don't Copy Locale on Compact=False;Jet OLEDB:Compact Without Replica Repair=False;Jet OLEDB:SFP=False`

  ```qvw
  [Origin Airports]:
  	Left Keep ([Main Data])
  	LOAD `%Origin Airport ID`,
  	    `Origin Airport`;SQL SELECT *
  	FROM `Origin Airports`
  ```
- `RESIDENT Main Data`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\csvs\aircraft_2010_update.csv`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\csvs\aircraft_base_file.csv`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\csvs\aircraft_group.csv`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\csvs\aircraft_manufacturers.csv`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\csvs\destination markets.csv`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\csvs\origin markets.csv`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\excel\comments.xls`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\airlines.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\carrier groups.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\carrier operating region.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\distance groups.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\flight data.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\flight types.qvd`
- `c:\users\mike\dropbox\qlikview book\book files\chapters 1 - 11\qlikview development\airline operations\data files\qvds\t_f41schedule_p1a_emp.qvd`

## Tables

| Table | Fields | Key fields | Rows | Role |
|-------|-------:|-----------:|-----:|------|
| Main Data | 56 | 11 | 1258763 | **fact (likely)** |
| Master Calendar | 7 | 1 | 1065 | dimension |
| Carrier Groups | 2 | 1 | 8 | dimension |
| Airlines | 2 | 1 | 337 | dimension |
| Carrier Operating Region | 2 | 1 | 8 | dimension |
| Flight Types | 2 | 1 | 4 | dimension |
| Aircraft Types | 11 | 1 | 180 | dimension |
| Distance Groups | 2 | 1 | 22 | dimension |
| Origin Airports | 2 | 1 | 2124 | dimension |
| Destination Airports | 2 | 1 | 2185 | dimension |
| Origin Markets | 2 | 1 | 1860 | dimension |
| Destination Markets | 2 | 1 | 1918 | dimension |
| INLFED | 2 | 0 | 3 | dimension |
| $$SysTable 13 | 3 | 2 | 94 | system/synthetic |
| $$SysTable 14 | 3 | 1 | 13 | system/synthetic |
| $$SysTable 15 | 2 | 1 | 83 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `%Airline ID` | 338 | $key, $hidden, $numeric, $integer |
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

- **Main Data** (37): `# Departures Scheduled`, `# Departures Performed`, `# Payload`, `Distance`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`, `# Transported Mail`, `# Ramp-To-Ramp Time`, `# Air Time`, `Unique Carrier`, `Carrier Code`, `Carrier Name`, `Origin Airport Code`, `Origin City`, `Origin State Code`, `Origin State FIPS`, `Origin State`, `Origin Country Code`, `Origin Country`, `Destination Airport Code`, `Destination City`, `Destination State Code`, `Destination State FIPS`, `Destination State`, `Destination Country Code`, `Destination Country`, `Period`, `From - To Airport Code`, `From - To Airport ID`, `From - To City`, `From - To State Code`, `From - To State`, `# Full Time Employees`, `# Part Time Employees`, `# Total Employees`, `# Equivalent FTEs`
- **Master Calendar** (7): `Period`, `Year`, `Month`, `Year - Month`, `Quarter`, `QuarterID`, `PeriodID`
- **Carrier Groups** (1): `Carrier Group`
- **Airlines** (1): `Airline`
- **Carrier Operating Region** (1): `Carrier's Operating Region`
- **Flight Types** (1): `Flight Type`
- **Aircraft Types** (10): `Aircraft Name`, `Aircraft Manufacturer`, `Aircraft Manufacturer Country`, `Aircraft Name Full`, `Aircraft Name Abbreviated`, `Aircraft Begin Date`, `Aircraft End Date`, `Aircraft Age Classification`, `Aircraft Engine Type`, `Aircraft Number Of Engines`
- **Distance Groups** (1): `Distance Interval`
- **Origin Airports** (1): `Origin Airport`
- **Destination Airports** (1): `Destination Airport`
- **Origin Markets** (1): `Origin Market`
- **Destination Markets** (1): `Destination Market`
- **INLFED** (2): `Metric Name`, `eMetric`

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
| `QvPath` | `C:\Program Files\QlikView` |
| `QvRoot` | `C:` |
| `QvWorkPath` | `C:\Users\Mike\Dropbox\QlikView Book\Book Files\Chapters 1 - 11\QlikView Development\Airline Operations\Apps` |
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
| `FLOPPY` | `G:` |
| `HidePrefix` | `%` |
| `FLOPPY2` | `H:` |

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

### CH22 — Enplaned passengers (millions) [Pivot Table]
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

