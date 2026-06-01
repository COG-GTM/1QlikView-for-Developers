# Extracted contents — Solution_Chapter 3_Airline Operations.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (53.1 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-07-20 15:54:52
- **Sheets:** Main (`Document\SH01`), Dashboard (`Document\SH02`)

## Data Sources (lineage)

- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Aircraft Groups.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Aircraft Types.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Airlines.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Carrier Groups.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Carrier Operating Region.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Distance Groups.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Flight Data.qvd`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Data Files\QVDs\Flight Types.qvd`

## Tables

| Table | Fields | Key fields | Rows | Role |
|-------|-------:|-----------:|-----:|------|
| Main Data | 56 | 7 | 1256075 | **fact (likely)** |
| Carrier Groups | 2 | 1 | 8 | dimension |
| Airlines | 2 | 1 | 1548 | dimension |
| Carrier Operating Region | 2 | 1 | 6 | dimension |
| Flight Types | 2 | 1 | 4 | dimension |
| Aircraft Groups | 2 | 1 | 10 | dimension |
| Aircraft Types | 2 | 1 | 379 | dimension |
| Distance Groups | 2 | 1 | 25 | dimension |
| $$SysTable 8 | 3 | 2 | 70 | system/synthetic |
| $$SysTable 9 | 3 | 1 | 8 | system/synthetic |
| $$SysTable 10 | 2 | 1 | 63 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `%Airline ID` | 1549 | $key, $numeric, $integer |
| `%Carrier Group ID` | 9 | $key, $numeric, $integer |
| `%Region Code` | 7 | $key, $ascii, $text |
| `%Aircraft Group ID` | 10 | $key, $numeric, $integer |
| `%Aircraft Type ID` | 379 | $key, $numeric, $integer |
| `%Distance Group ID` | 25 | $key, $numeric, $integer |
| `%Datasource ID` | 4 | $key, $ascii, $text |

## Fields by table

- **Main Data** (56): `%Airline ID`, `%Carrier Group ID`, `%Unique Carrier Code`, `%Unique Carrier Entity Code`, `%Region Code`, `%Origin Airport ID`, `%Origin Airport Sequence ID`, `%Origin Airport Market ID`, `%Origin World Area Code`, `%Destination Airport ID`, `%Destination Airport Sequence ID`, `%Destination Airport Market ID`, `%Destination World Area Code`, `%Aircraft Group ID`, `%Aircraft Type ID`, `%Aircraft Configuration ID`, `%Distance Group ID`, `%Service Class ID`, `%Datasource ID`, `# Departures Scheduled`, `# Departures Performed`, `# Payload`, `Distance`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`, `# Transported Mail`, `# Ramp-To-Ramp Time`, `# Air Time`, `Unique Carrier`, `Carrier Code`, `Carrier Name`, `Origin Airport Code`, `Origin City`, `Origin State Code`, `Origin State FIPS`, `Origin State`, `Origin Country Code`, `Origin Country`, `Destination Airport Code`, `Destination City`, `Destination State Code`, `Destination State FIPS`, `Destination State`, `Destination Country Code`, `Destination Country`, `Year`, `Period`, `Quarter`, `Month (#)`, `Month`, `From - To Airport Code`, `From - To Airport ID`, `From - To City`, `From - To State Code`, `From - To State`
- **Airlines** (2): `%Airline ID`, `Airline`
- **Carrier Groups** (2): `%Carrier Group ID`, `Carrier Group`
- **Carrier Operating Region** (2): `%Region Code`, `Carrier's Operating Region`
- **Aircraft Groups** (2): `%Aircraft Group ID`, `Aircraft Group`
- **Aircraft Types** (2): `%Aircraft Type ID`, `Aircraft Type`
- **Distance Groups** (2): `%Distance Group ID`, `Distance Interval`
- **Flight Types** (2): `%Datasource ID`, `Flight Type`

## Drill-down / cyclic groups

- **Time** (drill-down): `Year` > `Month`

## Variables

<details><summary>Reserved / config variables (formatting & environment)</summary>

| Variable | Value |
|----------|-------|
| `CD` | `F:` |
| `QvPath` | `C:\PROGRA~1\QlikView` |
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

### CH01 — Traffic per Year [Bar Chart]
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

