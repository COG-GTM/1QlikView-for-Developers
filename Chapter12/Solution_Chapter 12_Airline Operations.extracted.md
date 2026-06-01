# Extracted content: `Solution_Chapter 12_Airline Operations.qvw`

> Auto-extracted text sidecar for a binary QlikView `.qvw` application (34021632 bytes). The `.qvw` is a binary that code search/indexers skip; this file surfaces its embedded data sources, ETL, and expressions so they are searchable and reviewable. Open the `.qvw` in QlikView Desktop for the full app.

## Data sources
Referenced source files:

- `aircraft_2010_update.csv`
- `aircraft_base_file.csv`
- `aircraft_group.csv`
- `aircraft_manufacturers.csv`
- `airlines.qvd`
- `carrier groups.qvd`
- `carrier operating region.qvd`
- `comments.xls`
- `destination markets.csv`
- `Dimension Tables.mdb`
- `distance groups.qvd`
- `flight data.qvd`
- `flight types.qvd`
- `origin markets.csv`
- `t_f41schedule_p1a_emp.qvd`

Connection providers: `Microsoft.Jet.OLEDB.4.0`

## ETL / load statements

```sql
SQL SELECT *
	FROM `Destination Airports`

SQL SELECT *
	FROM `Origin Airports`

[Destination Airports]:
	Left Keep ([Main Data])
	LOAD `%Destination Airport ID`,
	    `Destination Airport`;SQL SELECT *
	FROM `Destination Airports`

[Origin Airports]:
	Left Keep ([Main Data])
	LOAD `%Origin Airport ID`,
	    `Origin Airport`;SQL SELECT *
	FROM `Origin Airports`

```

## Variables / expressions (KPIs)

| Variable | Expression | Comment |
|---|---|---|
| `eLoadFactor` | `(Sum ([# Transported Passengers]) / Sum ([# Available Seats]))` | The number of transported passengers versus the number of available seats. |
| `ePerformedVsScheduled` | `(Sum([# Departures Performed]) / Sum([# Departures Scheduled]))` | Ratio between scheduled and performed flights. |
| `eAirTime` | `(Sum ([# Air Time]) / Sum ([# Ramp-To-Ramp Time]))` | Time spent flying versus total ramp-to-ramp time. |
| `eEnplanedPassengers` | `(Sum ([# Transported Passengers]) / 1000000)` | Total enplaned passengers in millions. |
| `eDeparturesPerformed` | `(Sum ([# Departures Performed]) / 1000)` | Total departures performed in thousands. |
| `eRevenuePassengerMiles` | `(Sum ([# Transported Passengers] * Distance) / 1000000)` | The total number of miles (in millions) that all passengers were transported. |
| `eAvailableSeatMiles` | `(Sum ([# Available Seats] * Distance) / 1000000)` | The total number of miles (in millions) that all seats, including unoccupied seats, were transported. |
| `eAvailableSeats` | `(Sum ([# Available Seats]) / 1000000)` | Total available seatsin millions |
| `vLoadMainData` | `Y` |  |
| `vFolderSourceData` | `..\Data Files\` |  |
| `vTop` | `10` | Variable used to dynamically change the number of displayed values in a Top N Chart. |
| `vTotalFTEs` | `= Sum([# Equivalent FTEs])` |  |
| `eFTEs` | `Sum([# Equivalent FTEs])` | Total Equivalent FTEs. |
| `eDeparturesPerformed_VarUnit` | `Sum([# Departures Performed]) / $1` | Variable to calculate the number of departures performed with variable divisor. |
| `vSetYTD` | `PeriodID = {"<=$(=Max(PeriodID))"},
Year = {$(=Max(Year))},
Quarter = ,
Period = ,
Month =` |  |
| `vSetQTD` | `PeriodID = {"<=$(=Max(PeriodID))"},
QuarterID = {$(=Max(QuarterID))},
Year = ,
Quarter = ,
Period = ,
Month =` |  |
| `vSetMTD` | `PeriodID = {$(=Max(PeriodID))},
Year = ,
Quarter = ,
Period = ,
Month =` |  |
| `vSetPreviousMonth` | `PeriodID = {$(=Max(PeriodID) - 1)},
Year = ,
Quarter = ,
Period = ,
Month =` |  |
| `vSetPreviousQuarter` | `QuarterID = {$(=Max(QuarterID) - 1)},
Year = ,
Quarter = ,
Period = ,
Month =` |  |
| `vSetLYMTD` | `PeriodID = {$(=Max(PeriodID) - 12)},
Year = {$(=Max(Year)-1)},
Quarter = ,
Period = ,
Month =` |  |
| `vSetLYQTD` | `QuarterID = {$(=Max(QuarterID) - 4)},
Year = ,
Quarter = ,
Period = ,
Month =` |  |
| `vSetLYYTD` | `PeriodID = {"<=$(=Max(PeriodID) - 12)"},
Year = {$(=Max(Year)-1)},
Quarter = ,
Period = ,
Month =` |  |
| `vSetRolling12` | `PeriodID = {">=$(=Max(PeriodID) - 11)<=$(=Max(PeriodID))"},
Year = ,
Quarter = ,
Period = ,
Month =` |  |
| `vSetPreviousNMonth` | `PeriodID = {$(=Max(PeriodID) - $1)},
Year = ,
Quarter = ,
Period = ,
Month =` |  |

## Sheets / object titles

- Advanced Expressions
- Analysis
- Associations
- Comparative Analysis
- Dashboard
- Data Consistency
- Gauge Styles
- Interstate Routes
- Load Factor %
- Other Charts
- Other representations
- Point In Time Reporting
- Reports
- Routes Interval
- Sales phase
- Set Analysis
- Variables

