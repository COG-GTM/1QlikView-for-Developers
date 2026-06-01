# Extracted contents — Solution_Chapter 8_Airline Operations.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (53.4 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-10-07 03:51:16
- **Sheets:** Dashboard (`Document\SH03`), Analysis (`Document\SH_Analysis`), Reports (`Document\SH05`), Associations (`Document\SH01`), Gauge Styles (`Document\SH04`), Other Charts (`Document\SH06`), Other representations (`Document\SH08`)

## Data Sources (lineage)

- `D:\QlikView Development\Airline Operations\Data Files\CSVs\Aircraft_2010_Update.csv`
- `D:\QlikView Development\Airline Operations\Data Files\CSVs\Aircraft_Base_File.csv`
- `D:\QlikView Development\Airline Operations\Data Files\CSVs\Aircraft_Group.csv`
- `D:\QlikView Development\Airline Operations\Data Files\CSVs\Aircraft_Manufacturers.csv`
- `D:\QlikView Development\Airline Operations\Data Files\CSVs\Destination Markets.csv`
- `D:\QlikView Development\Airline Operations\Data Files\CSVs\Origin Markets.csv`
- `D:\QlikView Development\Airline Operations\Data Files\Excel\Comments.xls`
- `D:\QlikView Development\Airline Operations\Data Files\QVDs\Airlines.qvd`
- `D:\QlikView Development\Airline Operations\Data Files\QVDs\Carrier Groups.qvd`
- `D:\QlikView Development\Airline Operations\Data Files\QVDs\Carrier Operating Region.qvd`
- `D:\QlikView Development\Airline Operations\Data Files\QVDs\Distance Groups.qvd`
- `D:\QlikView Development\Airline Operations\Data Files\QVDs\Flight Data.qvd`
- `D:\QlikView Development\Airline Operations\Data Files\QVDs\Flight Types.qvd`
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
  	LOAD `%Destination Airport ID`,
  	    `Destination Airport`;SQL SELECT *
  	FROM `Destination Airports`
  ```
- `Provider=Microsoft.Jet.OLEDB.4.0;Data Source=..\Data Files\MDBs\Dimension Tables.mdb;Mode=Share Deny None;Extended Properties="";Jet OLEDB:System database="";Jet OLEDB:Registry Path="";Jet OLEDB:Database Jet OLEDB:Engine Type=5;Jet OLEDB:Database Locking Mode=1;Jet OLEDB:Global Partial Bulk Ops=2;Jet OLEDB:Global Bulk Transactions=1;Jet OLEDB:New Database Jet OLEDB:Create System Database=False;Jet OLEDB:Encrypt Database=False;Jet OLEDB:Don't Copy Locale on Compact=False;Jet OLEDB:Compact Without Replica Repair=False;Jet OLEDB:SFP=False`

  ```qvw
  [Origin Airports]:
  	LOAD `%Origin Airport ID`,
  	    `Origin Airport`;SQL SELECT *
  	FROM `Origin Airports`
  ```

## Tables

| Table | Fields | Key fields | Rows | Role |
|-------|-------:|-----------:|-----:|------|
| Main Data | 56 | 10 | 1256075 | **fact (likely)** |
| Carrier Groups | 2 | 1 | 8 | dimension |
| Airlines | 2 | 1 | 1548 | dimension |
| Carrier Operating Region | 2 | 1 | 6 | dimension |
| Flight Types | 2 | 1 | 4 | dimension |
| Aircraft Types | 11 | 1 | 378 | dimension |
| Distance Groups | 2 | 1 | 25 | dimension |
| Origin Airports | 2 | 1 | 2104 | dimension |
| Destination Airports | 2 | 1 | 2169 | dimension |
| Origin Markets | 2 | 1 | 1841 | dimension |
| Destination Markets | 2 | 1 | 1903 | dimension |
| $$SysTable 11 | 3 | 2 | 85 | system/synthetic |
| $$SysTable 12 | 3 | 1 | 11 | system/synthetic |
| $$SysTable 13 | 2 | 1 | 75 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `%Airline ID` | 1549 | $key, $hidden, $numeric, $integer |
| `%Carrier Group ID` | 9 | $key, $hidden, $numeric, $integer |
| `%Region Code` | 7 | $key, $hidden, $ascii, $text |
| `%Origin Airport ID` | 2124 | $key, $hidden, $numeric, $integer |
| `%Origin Airport Market ID` | 1859 | $key, $hidden, $numeric, $integer, $timestamp, $date |
| `%Destination Airport ID` | 2185 | $key, $hidden, $numeric, $integer |
| `%Destination Airport Market ID` | 1917 | $key, $hidden, $numeric, $integer, $timestamp, $date |
| `%Aircraft Type ID` | 378 | $key, $hidden, $numeric, $integer |
| `%Distance Group ID` | 25 | $key, $hidden, $numeric, $integer |
| `%Datasource ID` | 4 | $key, $hidden, $ascii, $text |

## Fields by table

- **Main Data** (37): `# Departures Scheduled`, `# Departures Performed`, `# Payload`, `Distance`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`, `# Transported Mail`, `# Ramp-To-Ramp Time`, `# Air Time`, `Unique Carrier`, `Carrier Code`, `Carrier Name`, `Origin Airport Code`, `Origin City`, `Origin State Code`, `Origin State FIPS`, `Origin State`, `Origin Country Code`, `Origin Country`, `Destination Airport Code`, `Destination City`, `Destination State Code`, `Destination State FIPS`, `Destination State`, `Destination Country Code`, `Destination Country`, `Year`, `Period`, `Quarter`, `Month (#)`, `Month`, `From - To Airport Code`, `From - To Airport ID`, `From - To City`, `From - To State Code`, `From - To State`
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
| `CD` | `E:` |
| `QvPath` | `C:\PROGRA~1\QlikView` |
| `QvRoot` | `C:` |
| `QvWorkPath` | `D:\QlikView Development\Airline Operations\Apps` |
| `QvWorkRoot` | `D:` |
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

