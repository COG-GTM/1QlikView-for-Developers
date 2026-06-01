# Extracted contents — Solution_Dimensionless Facts.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (0.2 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-07-17 21:17:32
- **Sheets:** Main (`Document\SH01`)

## Data Sources (lineage)

- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Side examples\Chapter 5\AIRCRAFT_TYPES.csv`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Side examples\Chapter 5\Aircrafts.csv`
- `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Side examples\Chapter 5\Flights.csv`
- `RESIDENT Aircrafts`
- `RESIDENT Flights`

## Tables

| Table | Fields | Key fields | Rows | Role |
|-------|-------:|-----------:|-----:|------|
| Aircrafts | 5 | 1 | 229 | dimension |
| Flights | 8 | 1 | 542 | **fact (likely)** |
| $$SysTable 2 | 3 | 2 | 13 | system/synthetic |
| $$SysTable 3 | 3 | 1 | 2 | system/synthetic |
| $$SysTable 4 | 2 | 1 | 12 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `%Aircraft Type ID` | 229 | $key, $numeric, $integer |

## Fields by table

- **Aircrafts** (5): `%Aircraft Type ID`, `Aircraft Group`, `Manufacturer`, `Aircraft Name`, `Aircraft Short Name`
- **Flights** (8): `%Aircraft Type ID`, `Year`, `Month (#)`, `# Departures Scheduled`, `# Departures Performed`, `# Available Seats`, `# Transported Passengers`, `# Transported Freight`

## Variables

<details><summary>Reserved / config variables (formatting & environment)</summary>

| Variable | Value |
|----------|-------|
| `CD` | `F:` |
| `QvPath` | `C:\Program Files\QlikView` |
| `QvRoot` | `C:` |
| `QvWorkPath` | `C:\Users\Mike\Projects\Other\Airlines\Book Files\Chapters 1 - 9\QlikView Development\Airline Operations\Side examples\Chapter 5` |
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
| `DateFormat` | `DD/MM/YY` |
| `TimestampFormat` | `DD/MM/YY hh:mm:ss[.fff]` |
| `MonthNames` | `ene;feb;mar;abr;may;jun;jul;ago;sep;oct;nov;dic` |
| `DayNames` | `lun;mar;mié;jue;vie;sáb;dom` |

</details>

## Chart objects & expressions

### CH01 — Flights by Group [Bar Chart]
- **Dimensions:** `Aircraft Group`
- **(no label)**: `Sum ([# Departures Performed]) /1000`

