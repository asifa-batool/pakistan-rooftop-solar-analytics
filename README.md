# pakistan-rooftop-solar-analytics
Synthetic dataset for analysing rooftop solar in Pakistan under net metering and net billing.
# Is Rooftop Solar Still Worth It in Pakistan?

A data analytics project on rooftop solar before and after Pakistan moved new users from **net metering** to **net billing**.

Author: Asifa Batool 

Status: work in progress. This repository currently contains the dataset only. The analysis will be added later.

> Note: the data is synthetic(generated with AI). It does not describe real households, installers or bills, and it is not evidence about the real market.

**Background**

Net metering credited exported units against imported ones. Net billing buys exports at a much lower rate than the price of imports. The new rules (NEPRA Prosumer Regulations 2026) were notified on 9 February 2026.

## Dataset

- **Download:** [Raw data (Google Drive)](https://drive.google.com/file/d/1haQO70B37p_hG0gz_Fgl8JQEFPumaisi/view?usp=sharing)
- **Domain:** renewable energy and utilities
- **Format:** 10 CSV files
- **Period:** January 2025 to November 2026
- **Size:** 463,901 raw rows

| Table | What it holds | Raw rows |
|---|---|---|
| `discos` | Electricity distribution companies | 6 |
| `areas` | Cities and feeders served by each company | 33 |
| `households` | Consumer type, usual consumption, sanctioned load | 15,655 |
| `installers` | Solar installation firms and ratings | 30 |
| `solar_systems` | Capacity, battery, install date, cost | 15,624 |
| `agreements` | Application and approval dates, billing regime | 15,500 |
| `monthly_readings` | Units generated, self-consumed, exported, imported | 206,737 |
| `tariffs` | Import and export rates by regime and date | 3 |
| `bills` | Import charge, export credit, net bill | 205,718 |
| `service_tickets` | Faults and delays, opened and closed dates | 4,595 |

### Assumptions

Tariffs (import Rs 52 to 55, export Rs 26 or Rs 11 per unit), system costs and usage patterns are simplified. They are not official figures.

## Entity relationship diagram

```mermaid
erDiagram
    discos ||--o{ areas : serves
    areas ||--o{ households : contains
    households ||--|| solar_systems : owns
    installers ||--o{ solar_systems : installs
    solar_systems ||--|| agreements : has
    solar_systems ||--o{ monthly_readings : records
    solar_systems ||--o{ service_tickets : raises
    monthly_readings ||--|| bills : billed_as
    tariffs ||--o{ bills : prices

    discos { int disco_id PK }
    areas { int area_id PK
            int disco_id FK }
    households { int household_id PK
                 int area_id FK }
    installers { int installer_id PK }
    solar_systems { int system_id PK
                    int household_id FK
                    int installer_id FK }
    agreements { int agreement_id PK
                 int system_id FK }
    monthly_readings { int reading_id PK
                       int system_id FK }
    bills { int bill_id PK
            int reading_id FK
            int tariff_id FK }
    tariffs { int tariff_id PK }
    service_tickets { int ticket_id PK
                      int system_id FK }
```

Primary keys are unique and foreign keys match once exact duplicate rows are removed.

## Data quality issues

The raw files contain deliberately added problems for cleaning practice:

- Duplicate rows
- Missing values (blank, `N/A`, `NULL`, `-`)
- Mixed date and month formats
- Inconsistent text (spaces, capitals, typos)
- Units or currency stored inside numbers
- Outliers, negative values and impossible dates

## Business questions

1. How much longer is the payback period under net billing than under net metering?
2. Do batteries shorten or lengthen payback under each regime?
3. Which system size, relative to household consumption, gives the fastest payback under net billing?
4. How do self-consumption, savings and payback differ by city, DISCO and consumer type?
5. Did battery adoption and system sizing change after 9 February 2026?
6. Which installers have high fault rates or slow resolution times?

## Key metrics

| KPI | Calculation |
|---|---|
| Specific yield | Generation (kWh) ÷ installed kW |
| Self-consumption ratio | Self-consumed ÷ generation |
| Self-sufficiency | Self-consumed ÷ (self-consumed + import) |
| Monthly saving | Bill without solar − net bill |
| Simple payback (years) | System cost ÷ annual saving |
| Approval time | Approval date − application date |
| Fault rate | Tickets ÷ systems installed |
| Resolution time | Closed date − opened date |

### Key terms

- **Prosumer:** a consumer who also produces electricity.
- **DISCO:** an electricity distribution company.
- **kW / kWh:** system capacity / energy (a "unit").
- **Feeder:** a power line that supplies a local area.
- **Hybrid system:** solar with battery storage.

## Planned approach

1. Clean the data with Python (pandas).
2. Load it into MySQL with primary and foreign keys.
3. Answer the business questions with SQL.
4. Build a Power BI dashboard.

## Reference

[California Distributed Generation Statistics](https://www.californiadgstats.ca.gov/downloads) publishes real solar interconnection records, useful for comparing adoption patterns. It is not Pakistani data.

## Limitations

- Findings from synthetic data reflect its built-in assumptions.
- Payback ignores financing, panel degradation and future tariff changes.
- Recently approved systems have only a few months of readings.
- Some missing values can only be estimated.
