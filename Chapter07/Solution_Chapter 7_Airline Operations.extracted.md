# Extracted contents — Solution_Chapter 7_Airline Operations.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (53.3 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-07-21 12:23:41
- **Sheets:** Main (`Document\SH01`), Dashboard (`Document\SH03`), Analysis (`Document\SH_Analysis`), Reports (`Document\SH05`), Gauge Styles (`Document\SH04`), Other Charts (`Document\SH06`), Other representations (`Document\SH08`)

## Data Sources (lineage)

- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\CSVs\Destination Markets.csv`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\CSVs\Origin Markets.csv`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Aircraft Groups.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Aircraft Types.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Airlines.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Carrier Groups.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Carrier Operating Region.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Distance Groups.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Flight Data.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Flight Types.qvd`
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
| Main Data | 56 | 11 | 1256075 | **fact (likely)** |
| Carrier Groups | 2 | 1 | 8 | dimension |
| Airlines | 2 | 1 | 1548 | dimension |
| Carrier Operating Region | 2 | 1 | 6 | dimension |
| Flight Types | 2 | 1 | 4 | dimension |
| Aircraft Groups | 2 | 1 | 10 | dimension |
| Aircraft Types | 2 | 1 | 379 | dimension |
| Distance Groups | 2 | 1 | 25 | dimension |
| Origin Airports | 2 | 1 | 2104 | dimension |
| Destination Airports | 2 | 1 | 2169 | dimension |
| Origin Markets | 2 | 1 | 1841 | dimension |
| Destination Markets | 2 | 1 | 1903 | dimension |
| $$SysTable 12 | 3 | 2 | 78 | system/synthetic |
| $$SysTable 13 | 3 | 1 | 12 | system/synthetic |
| $$SysTable 14 | 2 | 1 | 67 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `%Airline ID` | 1549 | $key, $numeric, $integer |
| `%Carrier Group ID` | 9 | $key, $numeric, $integer |
| `%Region Code` | 7 | $key, $ascii, $text |
| `%Origin Airport ID` | 2124 | $key, $numeric, $integer |
| `%Origin Airport Market ID` | 1859 | $key, $numeric, $integer, $timestamp, $date |
| `%Destination Airport ID` | 2185 | $key, $numeric, $integer |
| `%Destination Airport Market ID` | 1917 | $key, $numeric, $integer, $timestamp, $date |
| `%Aircraft Group ID` | 10 | $key, $numeric, $integer |
| `%Aircraft Type ID` | 379 | $key, $numeric, $integer |
| `%Distance Group ID` | 25 | $key, $numeric, $integer |
| `%Datasource ID` | 4 | $key, $ascii, $text |

## Fields by table

- **Main Data** (56): `%Airline ID`, `%Carrier Group ID`, `%Unique Carrier Code`, `%Unique Carrier Entity Code`, `%Region Code`, `%Origin Airport ID`, `%Origin Airport Sequence ID`, `%Origin Airport Market ID`, `%Origin World Area Code`, `%Destination Airport ID`, `%Destination Airport Sequence ID`, `%Destination Airport Market ID`, `%Destination World Area Code`, `%Aircraft Group ID`, `%Aircraft Type ID`, `%Aircraft Configuration ID`, `%Distance Group ID`, `%Service Class ID`, `%Datasource ID`, `# Departures Scheduled`, `# Departures Performed`, `# Payload`, `Distance`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`, `# Transported Mail`, `# Ramp-To-Ramp Time`, `# Air Time`, `Unique Carrier`, `Carrier Code`, `Carrier Name`, `Origin Airport Code`, `Origin City`, `Origin State Code`, `Origin State FIPS`, `Origin State`, `Origin Country Code`, `Origin Country`, `Destination Airport Code`, `Destination City`, `Destination State Code`, `Destination State FIPS`, `Destination State`, `Destination Country Code`, `Destination Country`, `Year`, `Period`, `Quarter`, `Month (#)`, `Month`, `From - To Airport Code`, `From - To Airport ID`, `From - To City`, `From - To State Code`, `From - To State`
- **Airlines** (2): `%Airline ID`, `Airline`
- **Carrier Groups** (2): `%Carrier Group ID`, `Carrier Group`
- **Carrier Operating Region** (2): `%Region Code`, `Carrier's Operating Region`
- **Origin Airports** (2): `%Origin Airport ID`, `Origin Airport`
- **Origin Markets** (2): `%Origin Airport Market ID`, `Origin Market`
- **Destination Airports** (2): `%Destination Airport ID`, `Destination Airport`
- **Destination Markets** (2): `%Destination Airport Market ID`, `Destination Market`
- **Aircraft Groups** (2): `%Aircraft Group ID`, `Aircraft Group`
- **Aircraft Types** (2): `%Aircraft Type ID`, `Aircraft Type`
- **Distance Groups** (2): `%Distance Group ID`, `Distance Interval`
- **Flight Types** (2): `%Datasource ID`, `Flight Type`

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

<details><summary>Reserved / config variables (formatting & environment)</summary>

| Variable | Value |
|----------|-------|
| `CD` | `F:` |
| `QvPath` | `C:\Program Files\QlikView` |
| `QvRoot` | `C:` |
| `QvWorkPath` | `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Apps` |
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
- **Dimensions:** `Aircraft Group`
- **Linear gauge**: `$(eLoadFactor)`
- **Load Factor %**: `$(eLoadFactor)`
- **Traffic light**: `$(ePerformedVsScheduled)`
- **Performed vs scheduled flights**: `$(ePerformedVsScheduled)`
- **Mini chart**: `$(eAirTime)`
- **Air time %**: `$(eAirTime)`

