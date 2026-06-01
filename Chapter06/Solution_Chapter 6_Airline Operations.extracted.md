# Extracted content: `Solution_Chapter 6_Airline Operations.qvw`

> Auto-extracted text sidecar for a binary QlikView `.qvw` application (55878400 bytes). The `.qvw` is a binary that code search/indexers skip; this file surfaces its embedded data sources, ETL, and expressions so they are searchable and reviewable. Open the `.qvw` in QlikView Desktop for the full app.

## Data sources
Referenced source files:

- `Aircraft Groups.qvd`
- `Aircraft Types.qvd`
- `Airlines.qvd`
- `Carrier Groups.qvd`
- `Carrier Operating Region.qvd`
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

## Sheets / object titles

- Dashboard
- Main

