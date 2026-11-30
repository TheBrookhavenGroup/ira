# Repository guidance

The IRA and Roth retirement projection is a single HTML file, `ira.html`.
It runs directly under `file://` with JavaScript and bundled data, without a build
step, runtime dependencies, external scripts or fonts, or a server.

## Project files and behavior

- Use the embedded federal and state tax tables for offline use. The report
  uses one set of tax rules for every projection year and shows the selected
  state's source year. It starts with the bundled tables. The optional refresh
  requests public tables for the device's current calendar year. Financial
  inputs stay on the device.
- Preserve The Brookhaven Group, LLC sponsor banner, logo, "Since 1991," and
  disclaimer. Keep the logo embedded for offline use.
- Form amounts are in dollars. Return inputs are percentages, and bundled
  return defaults are decimal rates. Keep account calculations in integer cents
  and display results in $000, rounded to integers except taxes, which show
  two decimals. Keep years, ages, and percentages in their own units.
- Preserve the annual table and no-conversion comparison. IRA shows the opening
  traditional balance. Roth and Balance show ending balances. SSA shows annual
  cash. Taxable income shows federal taxable income after the standard deduction.
  Show gross conversions before IRA cash withdrawals and show Roth withdrawals.
- Apply growth before year-end transactions. Priority is RMDs, conversions,
  then discretionary IRA withdrawals. Cap transactions at available funds.
  Conversions do not satisfy RMDs. Same-year conversions can fund Roth withdrawals
  and earn returns starting the following year. Assume qualified Roth withdrawals.
- Count 12 months of entered SSA cash from the selected SSA start age onward.
  Do not calculate SSA entitlement, claiming adjustments, COLA, Medicare
  deductions, or taxes on SSA. Count other ordinary income toward payout and
  include it in taxable income alongside IRA cash withdrawals and conversions.
- The optimizer suggests a fixed annual conversion amount. It prioritizes
  funding the payout target, then considers after-tax value based on a ten-year
  payout of the remaining traditional IRA, with both accounts earning the
  configured return. See the README for the full assumptions.

## Changes and validation

- Keep changes focused and do not add test code unless requested.
- Check JavaScript syntax and use the actual local file in a browser when
  available. Verify affected inputs, validation, report updates, and exports.
- For calculation changes, check that balances stay nonnegative, qualified Roth
  withdrawals stay tax free, and transactions respect available funds.
- Keep validation scripts and browser dependencies outside the repository.

# Global environment protection

Added by Marc Schwarzschild.

## Python virtual environments

- Treat all repository-local Python environments as user-owned.
- Never create, recreate, modify, delete, or install packages into `.venv`, `venv`,
  `.venv-*`, or `venv-*` unless the user explicitly requests it.
- Never run `uv venv`, `python -m venv`, `virtualenv`, `pip`, or `uv pip` against
  a repository-local environment without explicit permission.
- Never use `uv` unless the user explicitly requests it, except as authorized by
  the Docker sandbox exception below.
- When an isolated Python environment is needed for agent validation, create or
  use it outside the repository under `/opt/venv/`.
- Name that environment after the repository and platform.
- Before creating any Python environment, report its intended absolute path and
  confirm that it is outside the repository.
- Do not modify an existing virtual environment merely because its Python
  executable is incompatible with the agent runtime. Create a separate
  agent-only environment.

## Tests

- Do not add test code unless requested.

## Docker sandbox Python authorization

Inside the Docker sandbox, the user authorizes using uv for project startup,
dependency installation, and validation without requesting permission again.
This is an exception to inherited instructions prohibiting uv use.

Repository-local Python environments remain user-owned: do not create or modify
them without an explicit request. `UV_PROJECT_ENVIRONMENT` points to a
container-only environment under `/opt/venv/` named for the launch project and
Linux platform. Use that location for uv project commands; if changing projects,
select a different project-specific path under `/opt/venv/` first.

Report the absolute path before creating an environment and state that it is
outside the repository. Do not use `uv pip` or other installers against a
repository-local environment. This authorization applies only inside the Docker
sandbox; it does not authorize changes to Mac Python environments.
