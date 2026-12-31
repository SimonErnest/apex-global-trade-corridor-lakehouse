# Apex Global Freight & Logistics — 10-Country Trade Corridor Lakehouse

An end-to-end **Databricks SQL Medallion Architecture** project modeling **36 months (Jan 2024 – Dec 2026)** of international freight operations across **10 global trading nations** and **90 bilateral trade corridors**. Designed specifically to showcase multi-stage **Sankey flow visualizations**, **4-dimensional scatter plot matrices**, **Unity Catalog Metric Views**, and self-service **Databricks Genie** analytics.

---

## Business Scope & Global Coverage

* **14,400 International Shipments:** 36 months of granular shipment records (`2024–2026`) spanning 6 cargo verticals (`Agri-Fresh, Tea & Coffee`, `Automotive & Precision Robotics`, `Pharmaceuticals & Cold-Chain`, `Luxury Retail & Apparel`, `Industrial Minerals & Metals`, `Consumer Electronics`) and 4 transport modes.
* **10 Countries & 90 Bilateral Corridors:** Full import/export network connecting **East Africa** (`Kenya`, `Tanzania`, `Uganda`), **Middle East** (`United Arab Emirates`), **Asia-Pacific** (`Japan`, `Australia`), and **Europe** (`England`, `Germany`, `France`, `Spain`).
* **Purpose-Built Visual Marts:** Dedicated Gold tables engineered for multi-hop **Sankey diagrams** (`Origin Country → Transport Mode → Destination Country`) and **Scatter plots** (`Average Transit Days` vs. `Corridor Net Margin %`, sized by `Cargo Tonnage` and colored by `Origin Region`).

---

## Architecture Diagram

```mermaid
flowchart LR
    subgraph Bronze ["1. Bronze Layer (trade_bronze)"]
        direction TB
        B1[("raw_country_hubs")]
        B2[("raw_global_shipments")]
    end

    subgraph Silver ["2. Silver Layer (trade_silver)"]
        direction TB
        S1[("dim_country_hubs")]
        S2[("fact_global_shipments")]
        S1 --> S2
    end

    subgraph Gold ["3. Gold Layer (trade_gold)"]
        direction TB
        G1[("gold_sankey_trade_flows")]
        G2[("gold_scatter_corridor_matrix")]
        G3[("gold_country_trade_balance")]
    end

    subgraph Semantic ["4. Semantic & Consumption Layer"]
        direction TB
        M1{{"global_trade_metrics<br/>(Unity Catalog Metric View)"}}
        C1["AI/BI Dashboard<br/>(Sankey & Scatter)"]
        C2["Databricks Genie Space"]
        M1 --> C1
        M1 --> C2
    end

    B1 --> S1
    B2 --> S2

    S2 --> G1
    S2 --> G2
    S2 --> G3

    S2 --> M1
    G1 --> C1
    G2 --> C1
    G3 --> C1
    G1 --> C2
    G2 --> C2
    G3 --> C2
```

---

## Repository Structure

| File | Layer | Description |
| :--- | :--- | :--- |
| `01_bronze_global_trade_ingestion.sql` | **Bronze** | Creates `trade_bronze`, `trade_silver`, and `trade_gold` schemas and generates 14,400 raw shipments across 36 months and 10 countries. |
| `02_silver_global_trade_star_schema.sql` | **Silver** | Cleanses shipment data, joins port hub metadata, and computes `gross_revenue_usd`, `operating_cost_usd`, `net_profit_usd`, and `profit_margin_pct`. |
| `03_gold_sankey_and_scatter_marts.sql` | **Gold** | Builds dedicated marts for 3-stage Sankey diagrams (`gold_sankey_trade_flows`), 90-corridor scatter plots (`gold_scatter_corridor_matrix`), and national trade balances. |
| `04_global_trade_semantic_metrics.sql` | **Semantic / BI** | Defines the governed Unity Catalog Metric View (`global_trade_metrics`) powering the AI/BI Dashboard and Genie space. |

---

## AI/BI Dashboard & Databricks Genie

### AI/BI Dashboard Highlights
* **Global Trade Sankey Diagram:** Traces freight revenue and tonnage flows from `Origin Country` → `Transport Mode` → `Destination Country`.
* **90-Corridor Profit vs. Transit Scatter Plot:** Evaluates every bilateral route by `Avg Transit Days` (X-axis) and `Corridor Margin %` (Y-axis), sized by `Total Tonnage` and colored by `Origin Region`.
* **National Export vs. Import Scorecard:** Compares export tonnage, import volume, and net profit margins across all 10 countries.

<img width="1330" height="662" alt="P051" src="https://github.com/user-attachments/assets/b6ef9e4b-162b-4e17-8896-619389c430f6" />
<img width="1325" height="695" alt="P052" src="https://github.com/user-attachments/assets/4d24e2ba-db06-4591-aa79-706178df5dd5" />



### Self-Service Analytics with Databricks Genie
Connected to `global_trade_metrics`, `gold_sankey_trade_flows`, `gold_scatter_corridor_matrix`, and `gold_country_trade_balance` to answer natural-language questions such as:
* *"Which trade corridors originating from Kenya, Tanzania, and Uganda generate the highest net profit margin?"*
* *"Compare total export tonnage and net profit across Germany, France, Spain, and England."*
* *"How do customs delay hours impact net profit margins for shipments into Japan, Australia, and the United Arab Emirates?"*

<img width="985" height="628" alt="GP051" src="https://github.com/user-attachments/assets/5b1452f3-1e5c-437b-8e77-47c9ac38d895" />
<img width="1115" height="509" alt="GP052" src="https://github.com/user-attachments/assets/f6ee9c63-d4ba-4ed6-ad77-ee66471943e3" />
<img width="984" height="551" alt="GP053" src="https://github.com/user-attachments/assets/26b236f0-7d6f-4b8f-92bb-9c12ad6d8397" />
<img width="985" height="497" alt="GP054" src="https://github.com/user-attachments/assets/11d58fa5-d879-4a57-b59f-77b9b0f7633f" />

