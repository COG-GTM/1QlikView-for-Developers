# Extracted contents — Generic Load.qvw

> Auto-generated sidecar. Source `.qvw` is a proprietary QlikView binary (0.1 MB). This file mirrors the human-readable data-model and layout XML embedded in the binary so the app is searchable/indexable in git.

- **Last reload (embedded):** 2012-09-29 19:51:58
- **Sheets:** Main (`Document\SH01`)

## Data Sources (lineage)

- `C:\Users\Mike\Dropbox\QlikView Book MG\Chapter 9\6068_09 5th Draft\Workfiles\Generic DB.xlsx`

## Tables

| Table | Fields | Key fields | Rows | Role |
|-------|-------:|-----------:|-----:|------|
| GenericDB.Color | 2 | 1 | 3 | **fact (likely)** |
| GenericDB.Weight | 2 | 1 | 2 | dimension |
| GenericDB.Diameter | 2 | 1 | 3 | dimension |
| GenericDB.Value | 2 | 1 | 1 | dimension |
| GenericDB.Thickness | 2 | 1 | 1 | dimension |
| $$SysTable 5 | 3 | 2 | 10 | system/synthetic |
| $$SysTable 6 | 3 | 1 | 5 | system/synthetic |
| $$SysTable 7 | 2 | 1 | 6 | system/synthetic |

## Key fields (link fields)

| Key field | Cardinality | Tags |
|-----------|------------:|------|
| `Object` | 3 | $key, $ascii, $text |

## Fields by table

- **GenericDB.Color** (2): `Object`, `Color`
- **GenericDB.Weight** (2): `Object`, `Weight`
- **GenericDB.Diameter** (2): `Object`, `Diameter`
- **GenericDB.Value** (2): `Object`, `Value`
- **GenericDB.Thickness** (2): `Object`, `Thickness`

## Variables

<details><summary>Reserved / config variables (formatting & environment)</summary>

| Variable | Value |
|----------|-------|
| `CD` | `F:` |
| `QvPath` | `C:\Program Files\QlikView` |
| `QvRoot` | `C:` |
| `QvWorkPath` | `C:\Users\Mike\Dropbox\QlikView Book MG\Chapter 9\6068_09 5th Draft\Workfiles` |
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

_No chart expressions found._
