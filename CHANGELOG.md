# Money Map India — Precision Edition v2 (Upgraded Release)

## Summary of Bug Fixes
1. **Desktop Save-Status Pill & Recovery Banner Styling:** Extracted `.save-status` and `.storage-warning` CSS rules from the `@media(max-width:720px)` block so desktop viewports render the live storage status indicator and recovery alerts properly.
2. **Overview Donut Chart Legend Dots:** Added `.legend-dot` CSS dimensions (`9px × 9px`) so category color dots appear alongside every legend entry.
3. **12-Month Cash-Flow Forecast Loan EMI Cap:** Updated `scheduledCashflowMonths()` to simulate monthly interest and principal paydown per loan, capping outflows once a loan reaches ₹0 remaining balance.
4. **Account Card Reconciliation Status Isolation:** Filtered account-card status lines in `renderAccounts()` strictly to full-balance `statement-as-of-date-v1` checkpoints, and formatted `transaction-match` runs distinctly in Reconciliation History.
5. **Unified Cash Runway Baseline:** Standardized runway calculations in **Cash-Flow Forecast** on `liquidCash()` (bank, wallet, and physical cash) to match **Overview**, **Smart Insights**, and **Resilience Report**, while displaying `liquidHoldings()` separately.
6. **Indian Bank SMS & Quick-Add Parsers:**
   - Fixed `parseIndianBankSMS()` so credit alerts containing words like *"sent by"* or *"refund of purchase"* classify accurately as income unless paired with `debited`/`withdrawn`.
   - Fixed `parseQuickCommand()` to capture the first standalone numeric amount token rather than trailing item quantities (e.g., `"Paid 450 for 2 coffees"` now logs ₹450 instead of ₹2).
7. **Indian Bank Recurring Deposit (RD) Math:** Updated `calculateRecurringDeposit()` to beginning-of-month annuity-due compounding (`× (1 + monthlyRate)`) matching Indian bank RD conventions.
8. **Split-Aware Anomaly Detection:** Updated `detectUnusualExpenses()` so split expenses contribute their individual category parts to both the 6-month baseline and current-month anomaly checks.
9. **XIRR Multi-Root Sign Alignment:** Updated `solveXirr()` to prefer roots matching the net cash-flow sign when multiple mathematical roots exist.
10. **Calendar `.ics` Event UID Uniqueness:** Added deterministic indices to `.ics` `UID`s in `exportCalendarICS()` so same-day items sharing a name never collide on import.
11. **Browser Storage Quota Early Warning:** Added payload size monitoring in `save()` and `updateSaveStatus()` to alert when `localStorage` approaches the ~5 MB browser ceiling.

## Summary of New Features
1. **Global Command Palette (`Ctrl/Cmd + P` or Topbar `⌕`):** Instant keyboard-navigable search across all 48 pages/calculators, quick actions, accounts, goals, and loans.
2. **Sidebar Quick-Filter & Collapsible Sections:** Added an instant search filter (`Filter tools…`) and collapsible navigation groups in the sidebar so `Settings & Data` and backup controls remain easy to reach.
3. **FY 2026–27 Indian Income Tax Regime Comparator:** Added an interactive **New Regime (u/s 115BAC)** vs. **Old Regime** tax calculator inside **Income & Tax**, prefilled from recorded FY taxable income with Section 87A rebate, marginal relief, 4% cess, and CSV export.
4. **Overview Category Drill-Down:** Clicking any category in the **Where money goes** legend opens **Transactions** pre-filtered to that category and the selected month.

## Deployment
This package is a self-contained static web application (`index.html`) with zero external dependencies, ready to open directly in any modern browser or deploy on GitHub Pages / Cloudflare Pages.
