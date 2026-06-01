# Airline Operations — Power BI project (.pbip / TMDL)

Text-based Power BI project migrated from `Chapter11/Solution_Chapter 11_Airline Operations.qvw`.
The model is serialized as **TMDL** (diffable, PR-reviewable) and the report as **PBIR** JSON.

```
PowerBI/
  AirlineOperations.pbip                         <- open this in Power BI Desktop (Developer mode)
  AirlineOperations.SemanticModel/
    definition.pbism
    definition/
      model.tmdl            database.tmdl
      expressions.tmdl      (SourceFolder parameter)
      relationships.tmdl    (star-schema relationships)
      cultures/en-US.tmdl
      tables/*.tmdl         (12 tables: 1 fact + 11 dimensions, with M partitions + DAX measures)
  AirlineOperations.Report/
    definition.pbir
    definition/report.json + pages/  (one blank "Dashboard" page; visuals to be built in Desktop)
```

> This project was **hand-authored as text** (no Power BI Desktop available in the build env).
> Open `AirlineOperations.pbip` in Power BI Desktop (with the *Power BI Project (.pbip)* / TMDL
> preview features enabled) to validate, build visuals, and refresh.

## Prerequisite: stage the source data to CSV

QlikView **QVDs** and the MS **Access** `.mdb` have no native Power BI connector, so each source
table must first be exported to a CSV (UTF-8, comma-delimited, header row) in one folder. Set the
**`SourceFolder`** parameter (`expressions.tmdl`) to that folder, then *Refresh*.

Required files and the column headers each query expects:

| File | From (QlikView source) | Required headers |
|------|------------------------|------------------|
| `flight_data.csv` | `Flight Data.qvd` (+ FTE data) | all 37 Main Data fields + 10 `%` keys (see `tables/Main Data.tmdl`) |
| `master_calendar.csv` | AUTOGENERATE calendar | `Period, Year, Month, Year - Month, Quarter` |
| `airlines.csv` | `Airlines.qvd` | `%Airline ID, Airline` |
| `carrier_groups.csv` | `Carrier Groups.qvd` | `%Carrier Group ID, Carrier Group` |
| `carrier_operating_region.csv` | `Carrier Operating Region.qvd` | `%Region Code, Carrier's Operating Region` |
| `flight_types.csv` | `Flight Types.qvd` | `%Datasource ID, Flight Type` |
| `aircraft_types.csv` | Aircraft CSVs combined | `%Aircraft Type ID` + 10 aircraft attributes |
| `distance_groups.csv` | `Distance Groups.qvd` | `%Distance Group ID, Distance Interval` |
| `origin_airports.csv` | Access `Origin Airports` | `%Origin Airport ID, Origin Airport` |
| `destination_airports.csv` | Access `Destination Airports` | `%Destination Airport ID, Destination Airport` |
| `origin_markets.csv` | `Origin Markets.csv` | `%Origin Airport Market ID, Origin Market` |
| `destination_markets.csv` | `Destination Markets.csv` | `%Destination Airport Market ID, Destination Market` |

Alternative connectors (instead of staging to CSV): `Access.Database` (ACE OLEDB) for the airport
dimensions, `Csv.Document`/`Folder` for the market & aircraft sources. The TMDL keeps a single
`SourceFolder`/CSV pattern for uniform, reproducible refresh.

## Data model (star schema)

Fact **Main Data** (~1,258,763 rows) → 11 single-direction relationships to dimensions
(`relationships.tmdl`). Keys mirror the QlikView `%`-prefixed associative link fields:

- Airlines `%Airline ID`, Carrier Groups `%Carrier Group ID`, Carrier Operating Region `%Region Code`,
  Aircraft Types `%Aircraft Type ID`, Distance Groups `%Distance Group ID`,
  Origin/Destination Airports `%Origin/%Destination Airport ID`,
  Origin/Destination Markets `%Origin/%Destination Airport Market ID`, Master Calendar `Period`.
- **Flight Types** links on **`%Datasource ID`** (BTS T-100 data-source segment = flight type;
  cardinality 4 matches the 4 Flight Type rows). Verify against your data after first refresh.
- Origin vs Destination Airports/Markets are role-playing dimensions kept as separate physical
  tables, so both relationships are active (no `USERELATIONSHIP` needed).

## DAX measures

All QlikView `eXxx` variables and chart expressions are implemented as DAX measures on the
**Main Data** table (`tables/Main Data.tmdl`). Core KPIs: `Load Factor %`, `Performed vs Scheduled`,
`Air Time %`, `Enplaned Passengers (M)`, `Revenue Passenger Miles (M)`, `Available Seat Miles (M)`,
`FTEs`, `FTE % to Total`, plus the CH47 `TOTAL <...>` set-analysis measures (`% of Grand Total (DP)`,
`% of Carrier (DP)`, `% of Carrier per Year (DP)`).

## Items that don't translate 1:1 (rebuild in Desktop)

These QlikView features were intentionally left as model-level measures/notes and need finishing in
the report layer (see `../Chapter11_to_PowerBI_Migration_Plan.md` for the full list):

- `Dimensionality()` / `Pick(Dimensionality(), …)` (CH55/56) → use `ISINSCOPE`/`SWITCH(TRUE(), …)` per visual.
- `Class()` binning (CH52/53/54) → calculated columns / groups (`FLOOR`, `SWITCH`).
- `Aggr()` used as a chart *dimension* (CH48/52/53) → calculated column or `SUMMARIZE`.
- Dynamic metric `$($(=eMetric))` / cyclic group → field parameters or calculation groups.
- `TOTAL <…>` set analysis → modeled with `REMOVEFILTERS()` + `VALUES()`; verify totals behavior.
- Exotic visuals (Mekko, Block, Grid, Funnel-as-used, Radar) & in-cell gauges/traffic-lights/
  mini-charts (CH38) → AppSource custom visuals or redesign.
- 2012 embedded data snapshot → point `SourceFolder` at a current, refreshable extract.
