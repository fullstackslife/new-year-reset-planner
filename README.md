# New Year Reset Planner 2027

A simple, printable one-page planner for goals, money, and first-week actions for 2027.

Built by [Fullstacks.us](https://fullstacks.us) - fractional CTO and fixed-scope web and software.

## Live

GitHub Pages: https://fullstackslife.github.io/new-year-reset-planner/

## What it does

- One page, designed to print cleanly on US Letter
- Three goals, with why, first step, and a date
- A money reset: save, debt, income, and a monthly amount, plus one January money move
- Stop / Start / Keep
- First week actions for Jan 1 to Jan 7, 2027, with checkboxes
- Autosaves in the browser (localStorage). Nothing is uploaded, no account, no tracking
- Print / Save as PDF button, Clear button, and a filled-in example

## Use it

Open `index.html`, fill it in, print it, and put the 30, 60, and 90 day check-ins on your calendar.

Free to print, share, and reuse.

## Expanded Pack (paid)

`pack.html` is the paid tier: five printable pages in the same print-first design as the free planner.

1. The one-page reset from the free planner
2. 2027 month-by-month goal tracker
3. Debt and bills reset worksheet
4. Weekly review page
5. Monthly habit tracker

The pack fills in on screen and saves on the device. To print, open `pack.html`, click Print / Save as PDF, and use US Letter with the default margins. Each page starts on a new sheet.

Price: $12, one time.

Payment link: the buy button in `index.html` (id `buyBtn`, in the `#pack` section) has the placeholder href `PAYMENT_LINK`. Replace that one value with the Stripe payment link from the Fullstacks Stripe account. No Stripe product or link is created in this repo.

Live site: GitHub Pages serves the `main` branch. No GitHub Actions workflow is used.

## Tech

Static HTML files (`index.html` and `pack.html`). No build step, no dependencies, no backend.

## Want one for your business?

Fullstacks builds branded planners, intake forms, calculators, and client tools like this one.
Start at https://fullstacks.us
