# Sample Data

Place the two CSV files in this directory before importing into monday.com:

| File | Purpose | Board Name |
|------|---------|------------|
| `Deals.csv` | Sales pipeline data (deal values, sectors, stages, probabilities) | **Deals** |
| `Work_Orders.csv` | Project execution data (billing, collections, execution status) | **Work Orders** |

## Import Instructions

1. Log in to [monday.com](https://monday.com)
2. Create a new board named **"Deals"** → Import from CSV → select `Deals.csv`
3. Create a new board named **"Work Orders"** → Import from CSV → select `Work_Orders.csv`
4. The agent auto-detects boards by name — no column mapping needed

> **Note:** The data is intentionally messy (nulls, inconsistent dates, mixed formats). The agent handles this gracefully and surfaces data-quality caveats.
