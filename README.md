# Bangladesh RMG Competitiveness Hub

A static public website containing three self-contained interactive dashboards and three high-resolution PNG infographics.

## Pages

- `index.html` — landing page and navigation
- `01_RMG_Wage_Shock_Interactive.html` — 2023 vs 2026 wage shock dashboard
- `02_RMG_Competitive_KPI_Interactive.html` — Bangladesh vs Vietnam vs India KPI dashboard
- `03_BD_RMG_Root_Causes_Recovery_Interactive.html` — root causes and recovery dashboard

The three PNG files are linked from the landing page and are available as downloads.

## Deploy with GitHub Pages

1. Create a **public** GitHub repository named `bd-rmg-competitiveness-hub`.
2. Upload the contents of this folder to the repository root. Do not upload the parent folder itself.
3. Commit the files to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/(root)`, then click **Save**.
7. Wait for the Pages deployment to complete. The site should be available at `https://YOUR-GITHUB-USERNAME.github.io/bd-rmg-competitiveness-hub/`.

## Google Sites embed URLs

Replace `YOUR-GITHUB-USERNAME` with the account that owns the repository.

- Wage Shock: `https://YOUR-GITHUB-USERNAME.github.io/bd-rmg-competitiveness-hub/01_RMG_Wage_Shock_Interactive.html`
- Competitive KPI: `https://YOUR-GITHUB-USERNAME.github.io/bd-rmg-competitiveness-hub/02_RMG_Competitive_KPI_Interactive.html`
- Root Causes & Recovery: `https://YOUR-GITHUB-USERNAME.github.io/bd-rmg-competitiveness-hub/03_BD_RMG_Root_Causes_Recovery_Interactive.html`

## Public data warning

GitHub Pages is public. Do not add the source Excel workbooks, the master reconciliation workbook, private factory records, payroll registers, worker names, buyer-confidential data, credentials or API keys to this repository. The HTML dashboards and PNGs in this package are intended for public display.

## Updating

The dashboards contain embedded data. Editing the Excel master does not automatically update them. Revise the dashboard files only after data review and approval, then commit the revised files to `main`; GitHub Pages will publish the new version.
