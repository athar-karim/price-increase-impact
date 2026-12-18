# Price-Increase Impact and Letter Campaign

Models a yearly price increase across 40 invented clients: each client's increase capped by its contract, valued against what the forecast already assumes, an impact ladder to choose the percent, and the notice-letter campaign planned in batches against every contract's deadline.

<p align="center">
  <a href="https://athar-karim.github.io/price-increase-impact/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/FP%26A-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: FP&A">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/price-increase-impact/"><img src="https://athar-karim.github.io/img/price-increase-impact.png" alt="Price-Increase Impact and Letter Campaign live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/price-increase-impact/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Contracts often let a company raise fees once a year, up to a cap and after a notice period. If nobody sends the notice, the increase does not happen, and the forecast either overstates revenue or leaves money on the table. This model builds the increase list from the contract clauses, values it against the increase the forecast already assumes, and plans the notice letters against every deadline.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Impact** | FY27 impact and full-year impact after caps, the increase the forecast already assumes, the net change against the forecast, letters sent and deadlines missed, with controls for the increase percent, scope and effective date. |
| **Impact Ladder** | FY27 impact at every increase from 0 to 6 percent, with and without caps, set beside what the forecast assumes, plus a bridge from the forecast's assumed increase to the list. |
| **By Client** | Each client's list increase against the current base, with its contract cap or index clause and notice period; the largest clients are flagged for checking notice dates first. |
| **Price-Increase List** | The list built from the contract clauses: increase used = the lower of the selected percent and the cap; no cap uses the percent; an index-linked clause uses the index. Each client is marked Yes, No or not decided. |
| **Notice Deadlines** | Each contract's notice deadline against the letter sent or planned send date; a letter after its deadline, or none once the deadline has passed, loses the increase for the year. |
| **Letter Campaign** | One letter per client, batches sent by notice deadline, largest impact first; a refusal goes back into the list as a waiver. |
| **Checks and Method** | Checks before trusting it, such as every forecast client on the list, caps applied and every letter sent before its deadline, plus the method behind the list, valuation and batches. |

**Screens in the Demo:** Impact · By Client · Price-Increase List · Notice Deadlines · Letter Campaign · Checks · Method

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **FY27 Impact and Full-Year Impact** | Revenue impact of the price increase in FY27 and over a full year, after contract caps. |
| **Increase the Forecast Assumes** | The price increase already built into the forecast. |
| **Net Change Against the Forecast** | The difference between the planned price-increase impact and the increase the forecast assumes. |
| **Increase Used per Client** | The lower of the selected percent and the contract cap; the percent where there is no cap; the index for index-linked clauses. |
| **Letters Sent and Deadlines Missed** | Letters sent, and letters sent after the notice deadline or not sent once it passed, which lose the increase for the year. |

## How It Works

```text
price-increase-impact/
├── index.html         # the whole demo: synthetic data, calculation logic, charts and interface
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **One self-contained file.** All data, logic and charts live in `index.html`; there are no external scripts, packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/price-increase-impact.git
cd price-increase-impact
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html`, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.
- **Scope.** This is a browser demonstration on synthetic data, not a production application or a release of any private workbook or service. The demo is not contract advice; real contract terms need verification.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
