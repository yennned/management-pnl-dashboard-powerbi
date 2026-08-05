# Manager's P&L Dashboard — Power BI

A 7-page interactive **management income statement (P&L / "výsledovka")** built in Power BI from raw accounting journals — with monthly, year-to-date (YTD) and year-over-year (YoY) views, a cost-decomposition tree, an EBITDA waterfall, and full drill-down to individual line items.

[![View live site](https://img.shields.io/badge/▶%20View%20live%20site-no%20install-2ea44f)](https://yennned.github.io/management-pnl-dashboard-powerbi/)
[![Made with Power BI](https://img.shields.io/badge/Made%20with-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Download .pbix](https://img.shields.io/badge/⬇%20Download-.pbix-0B3D5C)](Manager-PnL-Dashboard.pbix)
[![PDF preview](https://img.shields.io/badge/📄%20PDF-7--page%20preview-5B6770)](docs/Vysledovka.pdf)
[![Česky](https://img.shields.io/badge/🇨🇿-Česky-d7141a)](README.cs.md)

**🔗 Live portfolio site (open in any browser, no login): https://yennned.github.io/management-pnl-dashboard-powerbi/**

![Overview (KPI)](screenshots/01-overview-kpi.png)

---

## About this project

A case-study build: turn raw general-ledger journal exports into a **decision-ready manager's P&L**. The report translates accounting postings into KPIs (revenue, EBITDA, net profit, gross margin vs. goal), monthly and cumulative statements, a prior-year comparison, a decomposition tree and an EBITDA bridge — all in one model with drill-through to the underlying line items.

- **Domain:** Financial reporting / FP&A (income statement)
- **Tool:** Microsoft Power BI (Desktop)
- **Data:** synthetic / academic accounting data — shared as a portfolio piece (no confidential or production data)
- **UI language:** Czech (English guide in [`docs/Guide_EN.md`](docs/Guide_EN.md))

---

## The 7 pages

### 1. Overview (KPI)
Headline KPIs (Revenue, EBITDA, Net profit, Gross margin %) vs. goal, EBITDA by month, and a ranked breakdown of cost items.

![Overview (KPI)](screenshots/01-overview-kpi.png)

### 2. Monthly P&L
The full income statement broken down month by month.

![Monthly](screenshots/02-monthly.png)

### 3. YTD P&L
Cumulative (year-to-date) income statement.

![YTD](screenshots/03-ytd.png)

### 4. Current vs. previous year
Year-over-year change per line — absolute delta (Δ) and %, with data bars and conditional colour.

![Year over year](screenshots/04-year-over-year.png)

### 5. Item detail (drill-through)
Right-click any line → drill through to its underlying detail rows.

![Item detail](screenshots/05-item-detail.png)

### 6. Decomposition tree
Interactive decomposition of the result down to individual items.

![Decomposition tree](screenshots/06-decomposition-tree.png)

### 7. EBITDA waterfall
The bridge from revenue to EBITDA, item by item.

![EBITDA waterfall](screenshots/07-ebitda-waterfall.png)

---

## Key features

- **KPI cards vs. goal** — revenue, EBITDA, net profit (EAT) and gross-margin %, each with goal and variance.
- **Three time lenses** — monthly, cumulative YTD, and year-over-year, kept consistent across pages.
- **Drill-through** to line-item detail from any row.
- **Decomposition tree** for self-service root-cause analysis of the result.
- **EBITDA waterfall** that bridges revenue to EBITDA across cost categories.
- **Robust DAX** — report-level (extension) measures with `n/m` division guards so noisy ratios (e.g. tiny prior-year bases) render blank instead of `▼ -666%`.
- **Design** — custom theme, tight edge-to-edge layout, filter pane, and **phone layouts on all 7 pages**.

---

## Tech stack

| Layer | What I used |
|---|---|
| Report | Power BI Desktop, **PBIR** report format (7 pages, custom theme, mobile layouts) |
| Model | **TMDL** semantic model, Import mode |
| Logic | **DAX** measures, incl. report-level extension measures with division guards |
| Shaping | **Power Query / M** over the accounting journals |

---

## Control numbers (YTD 2026)

| Metric | Value |
|---|---:|
| Revenue (Tržby) | 26 266 254 Kč |
| EBITDA | 8 106 582 Kč |
| Net profit / EAT (Čistý zisk) | 8 085 590 Kč |
| Gross margin % | 50.7 % |

---

## How to view

1. **Open the [live portfolio site](https://yennned.github.io/management-pnl-dashboard-powerbi/)** — interactive gallery + PDF, in any browser, no login or install.
2. **Browse the screenshots above**, or open the full [7-page PDF preview](docs/Vysledovka.pdf) — no install needed.
3. **Open it interactively:** download [`Manager-PnL-Dashboard.pbix`](Manager-PnL-Dashboard.pbix) and open it in the **free** [Power BI Desktop](https://powerbi.microsoft.com/desktop/). The data is embedded (Import mode) — it opens offline, no data source or login required.

---

## Repository structure

```
Manager-PnL-Dashboard.pbix     Self-contained report + embedded data (open in Power BI Desktop)
screenshots/                   The 7 pages (PNG)
docs/
  Vysledovka.pdf               7-page PDF preview
  Guide_CS.pdf                 One-page guide (Czech)
  Guide_EN.md                  One-page guide (English)
README.md / README.cs.md       This page (EN / CZ)
AUTHORS                        Authorship
LICENSE                        MIT
```

---

## Author

**Oleksandr Yenin** — sole author of this project. The semantic model, DAX measures,
Power Query transformations, report design, theme, mobile layouts, the EN/CZ
documentation and this portfolio site were all designed and built by me, start to
finish. There are no co-authors or other contributors.

📧 [yenin.oleksandr@gmail.com](mailto:yenin.oleksandr@gmail.com) · 🐙 [github.com/yennned](https://github.com/yennned)

## License

[MIT](LICENSE) © 2026 Oleksandr Yenin

---

*Built by Oleksandr Yenin — case study, 2026. Data is synthetic; shared for portfolio purposes.*
