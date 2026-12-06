# QNu Labs 9-Box and Retention Planner

A single-file web app (`index.html`, no build step) for talent reviews: a 9-box of performance and potential, retention-risk scoring, recommended actions, approvals, audit log, calibration and CSV import.

**Fictional data only.** Do not enter real employee data until the app is on company-approved hosting with single sign-on.

## Run
Open `index.html` in a browser, or deploy the folder as a static site (e.g. Vercel). Click **Load sample data**.

## Files
- `index.html` - the whole app
- `qnu-people-template.xlsx` - Excel template for the Import screen (People + Instructions sheets)
- `sample-import.csv` - 12 valid fictional people to try **Import CSV**
- `sample-import-with-errors.csv` - 5 rows, 3 deliberately invalid, to see the error messages

## Financial years
Use the Financial year menu (2024-2025, 2025-2026, 2026-2027). **Load sample data (all years)** fills all three with fictional data. Import adds people to the selected year.

## Employment status and workflow
Every person is **Active**, **Resigned** or **Inactive** (filter buttons, headcount cards, Workforce status on the Retention Radar). The **Workflow** tab shows where each action is waiting (HR Head, CTO or CEO, manager, action owner), who it is pending with, and who can see it.

## Rules in brief
- Performance: rating 1-2 Low, 3 Medium, 4-5 High. Potential: average of four scores (<2.5 Low, 2.5-3.9 Medium, 4.0+ High).
- Retention risk: points table, max 95 (Low 0-24, Medium 25-44, High 45+). Visible only to HR and Leadership.
- HR has two positions: **HRBP** and **HR Head (CHRO)**. Pay, promotion and exit actions need HRBP review, then HR Head (CHRO), then CTO or CEO, in that order; other actions need the manager.
- Groups under 5 people show `n<5`.

## Limits
Data is stored in the browser (localStorage). The role switcher is a demo only; real access control needs single sign-on and a server.
