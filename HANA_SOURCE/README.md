# SAP HANA to BigQuery Migration Demo

## Financial Reporting & Controlling Demo

This repository contains a comprehensive set of SAP HANA CDS Views and Calculation Views demonstrating Financial Reporting scenarios. These artifacts are designed to showcase the full complexity of HANA data modeling for migration to Google BigQuery.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CALCULATION VIEWS (Layer 4)                         │
│  CV_FINANCIAL_STATEMENT   CV_COST_CENTER_REPORT   CV_PROFITABILITY_CUBE  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   ANALYTICAL CDS VIEWS (Layer 3)                         │
│  AN_TRIAL_BALANCE   AN_COST_ALLOCATION   AN_PROFIT_CENTER_PL             │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     BASIC CDS VIEWS (Layer 2)                            │
│  V_GL_BALANCE   V_JOURNAL_ENTRIES   V_COST_FLOW   V_INTERCOMPANY_ELIM    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     BASE CDS ENTITIES (Layer 1)                          │
│  E_GL_ACCOUNT   E_COST_CENTER   E_PROFIT_CENTER   E_JOURNAL_ENTRY        │
│  E_COMPANY_CODE   E_FISCAL_PERIOD   E_CURRENCY_RATES   E_ACCOUNT_HIERARCHY│
└─────────────────────────────────────────────────────────────────────────┘
```

## Directory Structure

```
HANA_SOURCE/
├── README.md
├── src/
│   ├── entities/                    # Base CDS Entities (Layer 1)
│   │   ├── E_GL_ACCOUNT.hdbcds
│   │   ├── E_COST_CENTER.hdbcds
│   │   ├── E_PROFIT_CENTER.hdbcds
│   │   ├── E_COMPANY_CODE.hdbcds
│   │   ├── E_JOURNAL_ENTRY.hdbcds
│   │   ├── E_JOURNAL_ENTRY_ITEM.hdbcds
│   │   ├── E_FISCAL_PERIOD.hdbcds
│   │   ├── E_CURRENCY_RATES.hdbcds
│   │   └── E_ACCOUNT_HIERARCHY.hdbcds
│   │
│   ├── views/                       # CDS Views (Layers 2 & 3)
│   │   ├── basic/                   # Layer 2 - Basic Views
│   │   │   ├── V_GL_BALANCE.hdbcds
│   │   │   ├── V_JOURNAL_ENTRIES_ENRICHED.hdbcds
│   │   │   ├── V_COST_FLOW.hdbcds
│   │   │   └── V_INTERCOMPANY_ELIMINATION.hdbcds
│   │   │
│   │   └── analytical/              # Layer 3 - Analytical Views
│   │       ├── AN_TRIAL_BALANCE.hdbcds
│   │       ├── AN_COST_ALLOCATION.hdbcds
│   │       └── AN_PROFIT_CENTER_PL.hdbcds
│   │
│   └── calculationviews/            # Calculation Views (Layer 4)
│       ├── CV_FINANCIAL_STATEMENT.hdbcalculationview
│       ├── CV_COST_CENTER_REPORT.hdbcalculationview
│       └── CV_PROFITABILITY_ANALYSIS.hdbcalculationview
```

## Layer Descriptions

### Layer 1: Base CDS Entities (9 entities)

Foundation tables representing core financial master data and transactional data:

| Entity | Description |
|--------|-------------|
| E_GL_ACCOUNT | General Ledger account master with account types and FS mapping |
| E_COST_CENTER | Cost center master with self-referential hierarchy |
| E_PROFIT_CENTER | Profit center master with segment reporting support |
| E_COMPANY_CODE | Company code configuration with currency settings |
| E_JOURNAL_ENTRY | Journal entry header (document level) |
| E_JOURNAL_ENTRY_ITEM | Journal entry line items with amounts |
| E_FISCAL_PERIOD | Fiscal calendar configuration |
| E_CURRENCY_RATES | Exchange rates for currency conversion |
| E_ACCOUNT_HIERARCHY | Financial statement hierarchy structure |

### Layer 2: Basic CDS Views (4 views)

Enriched views providing joined and calculated data:

| View | Description |
|------|-------------|
| V_GL_BALANCE | GL balances with currency conversion and running totals |
| V_JOURNAL_ENTRIES_ENRICHED | Fully enriched journal entries with master data |
| V_COST_FLOW | Cost flow analysis with sender/receiver logic |
| V_INTERCOMPANY_ELIMINATION | Intercompany transaction matching and elimination |

### Layer 3: Analytical CDS Views (3 views)

Analytics-ready views with complex calculations:

| View | Description |
|------|-------------|
| AN_TRIAL_BALANCE | Trial balance with opening/closing balances and YTD |
| AN_COST_ALLOCATION | Cost allocation analysis with assessment/distribution |
| AN_PROFIT_CENTER_PL | Profit & Loss by profit center with margins |

### Layer 4: Calculation Views (3 views)

OLAP cubes for multidimensional analysis:

| View | Description |
|------|-------------|
| CV_FINANCIAL_STATEMENT | Balance Sheet and Income Statement reporting |
| CV_COST_CENTER_REPORT | Cost center performance analysis |
| CV_PROFITABILITY_ANALYSIS | Profitability analysis by segment |

## HANA-Specific Features Demonstrated

| Feature | Where Used |
|---------|-----------|
| CE Functions (CE_CALC, CE_PROJECTION) | V_GL_BALANCE, V_COST_FLOW |
| Window Functions (SUM OVER, RANK) | V_GL_BALANCE, AN_TRIAL_BALANCE |
| Currency Conversion | V_GL_BALANCE, CV_FINANCIAL_STATEMENT |
| Input Parameters | AN_TRIAL_BALANCE, CV_FINANCIAL_STATEMENT |
| Hierarchies | CV_FINANCIAL_STATEMENT, CV_COST_CENTER_REPORT |
| Temporal Tables/Valid-From-To | E_COST_CENTER, E_CURRENCY_RATES |
| Annotations (@Analytics, @Semantics) | All CDS entities and views |
| Star Join | CV_FINANCIAL_STATEMENT |
| Union Node | CV_COST_CENTER_REPORT |
| Rank Node | CV_COST_CENTER_REPORT |
| Calculated Columns | All Calculation Views |
| Restricted Measures | CV_FINANCIAL_STATEMENT |
| Filter Expressions | CV_COST_CENTER_REPORT |

## Migration Considerations

When migrating these artifacts to BigQuery, consider:

1. **CDS Entities** → BigQuery Tables
2. **CDS Views** → BigQuery Views or Materialized Views
3. **Calculation Views** → BigQuery SQL Views with appropriate transformations
4. **Hierarchies** → BigQuery nested/repeated fields or separate hierarchy tables
5. **Currency Conversion** → Custom UDFs or reference tables
6. **Input Parameters** → Parameterized queries or stored procedures
7. **Window Functions** → Native BigQuery window functions (mostly compatible)
