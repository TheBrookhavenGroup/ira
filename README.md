# IRA and Roth retirement projection

Sponsored by [The Brookhaven Group, LLC](https://thebrookhavengroup.com/).

This calculator models annual traditional IRA withdrawals, required minimum
distributions (RMDs), Roth conversions, and federal and state income taxes.
The browser report includes a comparison with no Roth conversions.

- [Visit the project site](https://thebrookhavengroup.github.io/ira/)
- [Open the interactive calculator](https://thebrookhavengroup.github.io/ira/ira_browser.html)

## Browser version — no server required

Open [ira_browser.html](ira_browser.html) directly in a modern browser (for
example, double-click the file). It is a single self-contained file: the input
form, JavaScript calculations, tax rules, chart, and report are embedded.
It works offline without a build step, server, or account.
You can copy the file to another computer and open it there.

The standalone calculator embeds The Brookhaven Group sponsor logo so branding
works offline. The source image is retained in `assets/brookhaven-banner.png`.

The browser projection includes every year from the starting age through
**Expected Life Span**, which defaults to 100 and supports ages up to 120. Enter money in dollars and annual return as a percentage (`7` means 7%). Select
**Calculate** to update the report; **Reset** restores the bundled inputs.
The report includes the annual payout table, account-balance chart, comparison
with no conversions, and a notice for any payout shortfall. Use **Download CSV**
to export the calculated table in thousands or **Print report** to print/save a
PDF through your browser.

The browser version implements the same withdrawal, conversion, RMD, and Roth
payout rules described below. Account balances use integer cents. Choose any of
the 50 states or D.C. Maryland is the default. The projection applies the same
tax schedules to every projection year and treats IRA withdrawals and Roth
conversions as ordinary income. Other annual ordinary income defaults to zero.
Any amount entered counts as taxable cash toward each year’s payout. The model
omits income-source adjustments and payroll and self-employment taxes.

The bundled 2026 federal and Maryland rules come from PolicyEngine US 2.90.4.
Other states use the brackets and basic standard deductions from
[us-tax-engines](https://github.com/edyda99/us-tax-engines). These state
estimates omit retirement-income exclusions, credits, local taxes, and special
adjustments. They use single schedules for separate filers and joint schedules
for qualifying surviving spouses. The calculator displays each selected
state's source year. The bundled California, Nebraska, and Oklahoma tables are
labeled 2025 by the source.

**Check for updated tax tables** fetches the project's public 2026 JSON file
and applies validated updates for the current session. The update requires an
internet connection and sends only a request for the public file. Calculations
and financial inputs stay in the browser. The bundled tables work offline.
Failed or invalid downloads leave the active tables in place. The refresh
keeps the bundled Maryland standard deduction and exemptions and federal
separate-filer brackets because the public file's assumptions differ.

Select **Optimize Roth conversion** to see a suggested fixed annual conversion
amount, an explanation, and a comparison with the entered amount. Select
**Apply suggested amount** to use the recommendation in the projection. The search prioritizes funding the payout target. Among
projections with the same total unmet payout, it favors the highest ending
after-tax balance. The comparison shows both the estimated future tax and
the after-tax value. Both accounts continue to grow at the entered annual
return for ten years after the projection. Level year-end traditional IRA
withdrawals include growth, with a final adjustment for rounding. The estimate
holds other ordinary income and tax rules constant and withholds the
additional federal and state income tax attributable to each withdrawal. The
after-tax value adds the net withdrawals to the tax-free Roth balance at the
end of the ten years. It assumes no reinvestment of withdrawn cash and no
separate RMD schedule during that period. The optimizer uses a sampled search
with local refinement.

Reset restores the defaults bundled with the HTML. The default Social Security
benefit is $4,000 per month beginning at age 67. The calculator counts a full
year of benefits at the selected start age and keeps the amount constant.
To change the bundled defaults, edit the `default-inputs` JSON block in the HTML.
Its `annual_return` value uses a decimal rate (for example, `0.07` means 7%).

## Annual calculation

1. Apply growth to each account before year-end transactions. The Roth starts
   at zero.
2. Take any required minimum distribution from the traditional IRA, capped at
   the available balance. The RMD uses the prior December 31 balance and the
   IRS Uniform Lifetime Table III. RMDs begin at age 73 for owners born in
   1951–1959 and age 75 for owners born in 1960 or later.
3. Convert up to the annual target from the traditional IRA balance remaining
   after the RMD. Conversions are available for same-year Roth withdrawals
   and start earning returns the following year.
4. Calculate the gross traditional IRA cash withdrawal needed to meet the
   payout target after taxes, counting Social Security cash and other
   ordinary income toward that target. Cap withdrawals at available funds.
5. Cover any remaining after-tax gap from the Roth balance. A required
   distribution can push the payout above the target. When both balances
   are insufficient, the report shows the shortfall.

## Report columns

| Column | Meaning |
| --- | --- |
| Year and Age | Calendar year and age attained that year |
| SSA | Annual Social Security cash from the selected start age onward |
| IRA | Opening traditional IRA balance before growth |
| RMD | Calculated required minimum distribution |
| Roth conversion | Gross transfer from the traditional IRA to Roth |
| IRA withdrawal | Gross cash withdrawn from the traditional IRA |
| Roth withdrawal | Tax-free cash withdrawn from Roth |
| Taxable income | Traditional IRA withdrawals, conversions, and other ordinary income less the federal standard deduction, floored at zero |
| Federal and state taxes | Modeled taxes for the selected filing status and state |
| Payout | Social Security, other ordinary income, and IRA and Roth cash withdrawals, less modeled taxes |
| Roth and Balance | Ending Roth balance and combined ending account balance before future IRA tax |

Report amounts are in thousands of dollars, rounded to whole thousands except
taxes, which show two decimal places. Form amounts are in dollars, and
calculations keep cent precision. Highlighted rows have an IRA withdrawal
set by the RMD.

## Assumptions and limits

The model covers owners born in 1951 or later and uses the Uniform Lifetime
Table for RMDs. It assumes qualified Roth withdrawals and fully taxable
traditional IRA funds. It does not model Social Security entitlement,
claiming-age adjustments, COLA, Medicare deductions, Social Security taxes,
itemized deductions, senior deductions, early-withdrawal penalties, or inflation.

## Publishing

GitHub Pages serves the root of `main`. The landing page is `index.html`, and
`ira_browser.html` is the self-contained calculator. The `.nojekyll` file tells
GitHub Pages to serve the static files directly. Push updates to `main` to
publish them.

## Disclaimer

All inputs in this report are used for illustration purposes only. The
assumptions made may not apply to any particular individual. The author is not
a professional investment advisor and accepts no responsibility for decisions
made based on this report. The accuracy of the report and the applicability of
its conclusions must be independently assessed in light of each individual’s
circumstances.

Copyright © 2026 The Brookhaven Group, LLC.
