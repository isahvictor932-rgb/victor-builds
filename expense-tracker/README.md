# Expense Tracker

A small, private expense tracker that runs entirely in your browser.
Log spending in naira, see today's / this week's / this month's totals,
and check where the money went by category.

## Features

- Add and delete expenses with a name, amount, category, and date
- Totals for today, this week (from Monday), and this month
- Monthly category breakdown with bars
- Filter the list by category
- Export everything to CSV
- Data is saved in your browser's local storage — nothing is uploaded

## How to run it

Open `index.html` in any browser. That's it — no build step, no server.

## What I learned

- Working with forms and handling submit events in vanilla JavaScript
- Saving and loading data with `localStorage`
- Formatting currency with `Intl.NumberFormat` (`en-NG` / `NGN`)
- Rendering lists and simple charts from data

## Ideas to add next

- A monthly budget with a progress bar
- Edit an expense instead of deleting and re-adding it
- A chart of spending over the last 30 days
