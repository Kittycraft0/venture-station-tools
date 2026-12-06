# TZ-Safe Billing Date Desk

> See whether Stripe, Chargebee, or Paddle will invoice, trial-end, or lock a customer a calendar day early in their timezone.

- **Live Interactive Demo:** https://venture-station.pages.dev/projects/tz-safe-billing-date-desk/index.html
- **Offline Pro Kit (.zip — $9.00):** https://venture-station.pages.dev/checkout.html?slug=tz-safe-billing-date-desk
- **Support via Ko-fi:** https://ko-fi.com/venturestation

## Problem Solved
Period start/end, trial end, and invoice “issued on” are stored in UTC while customers read local calendar dates. A UTC-yesterday cutoff makes Pakistan/UTC+5 merchants lock or charge a day early, and Stripe/Chargebee CSV exports hide the mismatch until support tickets pile up.

## Run Offline
Open `index.html` directly in any browser — zero build step or external servers required.
