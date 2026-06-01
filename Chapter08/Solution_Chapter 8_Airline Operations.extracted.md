# Extracted content: `Solution_Chapter 8_Airline Operations.qvw`

> Auto-extracted text sidecar for a binary QlikView `.qvw` application (55948032 bytes). The `.qvw` is a binary that code search/indexers skip; this file surfaces its embedded data sources, ETL, and expressions so they are searchable and reviewable. Open the `.qvw` in QlikView Desktop for the full app.

## Data sources
Referenced source files:

- `Aircraft_2010_Update.csv`
- `Aircraft_Base_File.csv`
- `Aircraft_Group.csv`
- `Aircraft_Manufacturers.csv`
- `Airlines.qvd`
- `Carrier Groups.qvd`
- `Carrier Operating Region.qvd`
- `Comments.xls`
- `Destination Markets.csv`
- `Dimension Tables.mdb`
- `Distance Groups.qvd`
- `Flight Data.qvd`
- `Flight Types.qvd`
- `Origin Markets.csv`

Connection providers: `Microsoft.Jet.OLEDB.4.0`

## ETL / load statements

```sql
SQL SELECT *
	FROM `Destination Airports`

SQL SELECT *
	FROM `Origin Airports`

[Destination Airports]:
	LOAD `%Destination Airport ID`,
	    `Destination Airport`;SQL SELECT *
	FROM `Destination Airports`

[Origin Airports]:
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

## Sheets / object titles

- Analysis
- Associations
- Dashboard
- Gauge Styles
- Other Charts
- Other representations
- Reports
- Sales phase

