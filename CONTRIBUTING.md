# Contributing to PayslipNG

Thanks for helping improve PayslipNG, a small open-source, offline-first Nigerian payroll and payslip PWA. Contributions of all sizes are welcome, especially bug reports with reproducible payroll examples (use fictional data only).

## Run locally

No build step or dependencies. Serve the folder with any static server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 . Opening `index.html` directly also works for most features.

## Run tests

```bash
node tests/tax.test.js
```

Please add or update tests in `tests/tax.test.js` when you change tax, pension, NHF, or relief calculations, and cite the source for any rate or band change in your pull request.

## Pull requests

1. Fork the repo and create a branch from `main`.
2. Keep changes focused; avoid unrelated reformatting.
3. Run the tests above and check the app in a browser (including offline reload if you touched `sw.js`).
4. Describe what changed, why, and how you verified it. Screenshots help for UI changes.

## Reporting bugs and ideas

Use the issue templates. Never include real employee names, salaries, bank details, or other personal data in issues, tests, or screenshots.

## Code of conduct

Participation is governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).


## Add your country pack

PayslipNG is a global open-source payroll project organized as country packs; **Nigeria is the first pack** and reference implementation. To add a country:

1. Open or claim a country-pack issue (for example Ghana, Kenya, or the UK) so work is not duplicated.
2. Cite official sources for tax bands, statutory deductions, pension/social contributions, currency, payslip fields, and remittance outputs, with effective dates.
3. Keep calculations offline-first and local: no sign-up, no server, no real personal data in examples or tests.
4. Add tests with worked examples and document any assumptions or exclusions.
5. Open a pull request linking the issue.
