# Invoice Tax Calculator Architecture

## Modules
- rates.json: Maps ISO region codes (`NG`, `UK`) to statutory tax rates.
- tax.py: Exposes `calc_region_tax(amount, region)` with two-decimal rounding.

## Reusable CI Pipeline

- `.github/workflows/reusable-check.yml` defines a `workflow_call` verification job.
- `.github/workflows/ci.yml`invokes the reusable check on every push and pull request.