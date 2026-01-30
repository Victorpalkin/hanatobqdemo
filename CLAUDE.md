# SAP HANA to BigQuery Migration Demo

SAP HANA CDS Views and Calculation Views for financial reporting, designed as migration examples to Google BigQuery.

## Deployment

**Prerequisites:**
- SAP HANA XS Advanced runtime
- HANA Database 2.0 SPS04+
- HDI Container

**Commands:**
```bash
cf push              # Cloud Foundry deployment
hdi-deploy           # HDI Container deployment
```

## Architecture

4-layer data modeling architecture under namespace `financial.*`:

```
Layer 4: Calculation Views (.hdbcalculationview)
    CV_FINANCIAL_STATEMENT, CV_COST_CENTER_REPORT, CV_PROFITABILITY_ANALYSIS
         |
Layer 3: Analytical CDS Views
    AN_TRIAL_BALANCE, AN_COST_ALLOCATION, AN_PROFIT_CENTER_PL
         |
Layer 2: Basic CDS Views
    V_GL_BALANCE, V_JOURNAL_ENTRIES_ENRICHED, V_COST_FLOW, V_INTERCOMPANY_ELIMINATION
         |
Layer 1: Base CDS Entities
    E_GL_ACCOUNT, E_COST_CENTER, E_PROFIT_CENTER, E_COMPANY_CODE,
    E_JOURNAL_ENTRY, E_JOURNAL_ENTRY_ITEM, E_FISCAL_PERIOD,
    E_CURRENCY_RATES, E_ACCOUNT_HIERARCHY
```

## Directory Structure

```
HANA_SOURCE/
├── src/
│   ├── entities/           # Layer 1 - Base CDS entities (.hdbcds)
│   ├── views/
│   │   ├── basic/          # Layer 2 - Enriched views (.hdbcds)
│   │   └── analytical/     # Layer 3 - Analytics-ready views (.hdbcds)
│   └── calculationviews/   # Layer 4 - OLAP cubes (.hdbcalculationview)
```

## Key HANA Features (Migration-Relevant)

| Feature | Example Location | Migration Notes |
|---------|------------------|-----------------|
| **CDS Annotations** (`@Analytics`, `@Semantics`) | All `.hdbcds` files | Map to BigQuery column descriptions/labels |
| **Window Functions** (`SUM OVER`, `RANK`) | V_GL_BALANCE, AN_TRIAL_BALANCE | Native BigQuery support |
| **Input Parameters** | AN_TRIAL_BALANCE, CV_FINANCIAL_STATEMENT | Parameterized queries or stored procedures |
| **Star Joins** | CV_FINANCIAL_STATEMENT | Standard BigQuery JOINs |
| **Parent-Child Hierarchies** | CV_FINANCIAL_STATEMENT, E_ACCOUNT_HIERARCHY | Nested/repeated fields or hierarchy tables |
| **Currency Conversion** | V_GL_BALANCE, CV_FINANCIAL_STATEMENT | Custom UDFs or reference tables |
| **Union/Rank Nodes** | CV_COST_CENTER_REPORT | UNION ALL with ROW_NUMBER() |
| **Restricted Measures** | CV_FINANCIAL_STATEMENT | CASE expressions or filtered aggregations |
| **Temporal Tables** (Valid-From-To) | E_COST_CENTER, E_CURRENCY_RATES | Date-range filtering patterns |
| **Calculated Columns** | All Calculation Views | BigQuery computed columns or view logic |

## File Types

- `.hdbcds` - CDS entities and views (SQL-like syntax)
- `.hdbcalculationview` - XML-based Calculation Views (graphical modeling)
