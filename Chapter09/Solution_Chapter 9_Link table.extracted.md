# Extracted contents — Solution_Chapter 9_Link table.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (29.5 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-10-21 12:38:19
- **Sheets:** Dashboard (`Document\SH03`), Analysis (`Document\SH_Analysis`), Reports (`Document\SH05`), Associations (`Document\SH01`), Gauge Styles (`Document\SH04`), Other Charts (`Document\SH06`), Other representations (`Document\SH08`), Data Consistency (`Document\SH09`)

## Data Sources (lineage)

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
- `RESIDENT Employment Statistics`
- `RESIDENT Link Table`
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
| Main Data | 46 | 9 | 1256075 | **fact (likely)** |
| Employment Statistics | 5 | 1 | 2688 | dimension |
| Link Table | 12 | 3 | 10073 | **fact (likely)** |
| Carrier Groups | 2 | 1 | 8 | dimension |
| Airlines | 2 | 1 | 337 | dimension |
| Carrier Operating Region | 2 | 1 | 7 | dimension |
| Flight Types | 2 | 1 | 4 | dimension |
| Aircraft Types | 11 | 1 | 180 | dimension |
| Distance Groups | 2 | 1 | 22 | dimension |
| Origin Airports | 2 | 1 | 2124 | dimension |
| Destination Airports | 2 | 1 | 2185 | dimension |
| Origin Markets | 2 | 1 | 1859 | dimension |
| Destination Markets | 2 | 1 | 1917 | dimension |
| $$SysTable 13 | 3 | 2 | 92 | system/synthetic |
| $$SysTable 14 | 3 | 1 | 13 | system/synthetic |
| $$SysTable 15 | 2 | 1 | 80 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `%Key Field` | 10068 | $key, $hidden, $ascii, $text |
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

## Fields by table

- **Main Data** (29): `# Departures Scheduled`, `# Departures Performed`, `# Payload`, `Distance`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`, `# Transported Mail`, `# Ramp-To-Ramp Time`, `# Air Time`, `Origin Airport Code`, `Origin City`, `Origin State Code`, `Origin State FIPS`, `Origin State`, `Origin Country Code`, `Origin Country`, `Destination Airport Code`, `Destination City`, `Destination State Code`, `Destination State FIPS`, `Destination State`, `Destination Country Code`, `Destination Country`, `From - To Airport Code`, `From - To Airport ID`, `From - To City`, `From - To State Code`, `From - To State`
- **Link Table** (8): `Unique Carrier`, `Carrier Code`, `Carrier Name`, `Year`, `Period`, `Quarter`, `Month (#)`, `Month`
- **Employment Statistics** (4): `# Full Time Employees`, `# Part Time Employees`, `# Total Employees`, `# Equivalent FTEs`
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

<details><summary>Reserved / config variables (formatting & environment)</summary>

| Variable | Value |
|----------|-------|
| `CD` | `F:` |
| `QvPath` | `C:\PROGRA~1\QlikView` |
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

