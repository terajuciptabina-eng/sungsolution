# SunG Solution

**Solar & Energy Solutions**

SunG Solution is an independent solar-planning MVP containing a solar calculator, package comparison and customer proposal generator.

## Repository

- Repository: https://github.com/terajuciptabina-eng/sungsolution
- Default branch: `main`
- Application entry point: `index.html`
- Brand asset: `sung-solution-logo.svg`

## Current scope

- Customer and installation details
- Monthly electricity bill and usage inputs
- Peak sun-hours and system capacity inputs
- On-grid and hybrid package comparison
- Illustrative savings estimate
- Proposal preview and PDF generation

## Important limitations

This is a frontend MVP only. It has no backend, database, authentication, admin panel, proposal persistence or live tariff integration. Savings are an indicative model based on user-entered assumptions, not an official TNB tariff, ATAP/NEM calculation or guaranteed result. Rebate selection is a demonstration input and does not verify eligibility. Supplier specifications and commercial pricing must be confirmed before issuing a final quotation.

## Development and deployment

This repository is now the standalone source of truth for SunG Solution. It is independent of the TerajuWorks application and its APIs, accounts, records and data stores. The project is a static website and can be hosted with GitHub Pages after Pages settings and any required domain are configured.

## Migration note

The initial application was moved from `SunG/` on the `terajuenergy-mvp` branch of the `terajuciptabina` repository. The original source is being retained there as a migration backup until the new repository and deployment are verified.
