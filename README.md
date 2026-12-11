# TNMT Revenue Dashboard

An interactive Power BI dashboard for exploring revenue, profit, product performance, sales team performance, and state level revenue at a glance.

![TNMT Revenue Dashboard preview](assets/TNMT_DASHBOARD.png)

## Project overview

The dashboard brings key sales and revenue indicators together in one view. Users can filter the report by product category and explore how revenue changes over time, which products contribute most to revenue, which sales team members lead performance, and how revenue is distributed across states.

## At a glance

The screenshot shows the following headline metrics for the selected report context:

| Measure | Displayed value |
| --- | ---: |
| Total revenue | $13.32M |
| Total profit | $3.80M |
| Number of products | 14 |
| Sales team members | 28 |

These figures reflect the selection shown in the screenshot and may change when the report filters are adjusted.

## What you can explore

- **Revenue by month** — follow monthly revenue movement over time.
- **Top ten products by revenue** — compare the highest revenue generating products.
- **Top three performing sales team members** — see the leading contributors by revenue.
- **Revenue by state** — compare revenue across states.
- **Product category slicer** — filter the report to a category and review the corresponding results.

## Tools

- Microsoft Power BI

## Using the report

Open the `.pbix` file in Power BI Desktop to interact with the report. Select a product category in the slicer to update the dashboard visuals and headline figures. The preview above is a static screenshot; interaction requires the Power BI report file.

## Repository contents

```text
├── README.md
├── assets/
│   └── TNMT_DASHBOARD.png
└── TNMT_Revenue_Dashboard.pbix   # Add the Power BI report file here
```

## Notes

The repository README and screenshot document the dashboard experience. Add the `.pbix` file to this repository before publishing if you want visitors to download and explore the interactive report. Dataset details, refresh instructions, and measure definitions can be added here when available.
