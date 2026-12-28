# Sparpfad

**English** | [Deutsch](README.de.md)

Sparpfad is a personal budget and savings tracker, designed for the phone. I set a monthly limit for each category, log what I spend, and save towards goals.

This page shows the project. The source code is private, and the app is for my own use. All figures in the screenshots are made up.

<p>
<img src="screenshots/overview.png" width="240" alt="Overview screen with the amount left to spend this month and recent expenses">
<img src="screenshots/dashboard.png" width="240" alt="Dashboard with key figures and spending by month">
<img src="screenshots/savings.png" width="240" alt="Savings screen with progress towards two goals">
</p>

## What it does

- **Budget:** monthly limits per category, with a warning when one is exceeded
- **Expenses:** quick entry with category, date and note, and undo after deleting
- **Savings goals:** progress and the expected finish date at the planned monthly amount
- **Dashboard:** 3, 6 or 12 months of spending, categories and savings, plus this month against last
- **Backup:** save all data to a file and restore it on another device

It adapts to larger screens and has light and dark modes.

<img src="screenshots/dashboard-desktop.png" width="720" alt="Dashboard on a computer, with charts in two columns">

<p>
<img src="screenshots/budget.png" width="240" alt="Budget screen with a limit and progress bar for each category">
<img src="screenshots/dashboard-dark.png" width="240" alt="Dashboard in dark mode">
</p>

## How it's built

- Plain HTML, CSS and JavaScript, with no framework and no build step
- Installs to the Home Screen and works offline after the first visit
- Budget data is stored in the browser, not on a server
- The main flows are covered by an automated browser test

The app's interface is in English, and amounts are in euros.
