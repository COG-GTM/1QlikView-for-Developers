# Extracted content: `Solution_Chapter 11_Airline Operations.qvw`

> Auto-extracted text sidecar for a binary QlikView `.qvw` application (33986560 bytes). The `.qvw` is a binary that code search/indexers skip; this file surfaces its embedded data sources, ETL, and expressions so they are searchable and reviewable. Open the `.qvw` in QlikView Desktop for the full app.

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

## Sheets / object titles

- Advanced Expressions
- Analysis
- Associations
- Dashboard
- Data Consistency
- Gauge Styles
- Interstate Routes
- Load Factor %
- Other Charts
- Other representations
- Reports
- Routes Interval
- Sales phase
- Variables

