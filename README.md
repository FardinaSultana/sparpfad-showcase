<img src="icon.svg" width="72" alt="Sparpfad app icon: white letters SP on green">

# Sparpfad

**English** | [Deutsch](README.de.md)

Sparpfad is a personal budget and savings app, designed for the phone. I plan each month, log what comes in and goes out, and see what is left over for my savings.

This page shows the project. The source code is private, and the app is for my own use. All names and figures in the screenshots are made up.

<p>
<img src="screenshots/dashboard.png" width="240" alt="Dashboard with total savings, key figures and spending by month">
<img src="screenshots/overview.png" width="240" alt="Overview screen with the amount left to spend this month and recent expenses">
<img src="screenshots/budget.png" width="240" alt="Budget screen with two sources of income and a limit for each expense category">
</p>

## What it does

- **Monthly plan:** income, expenses and savings for this month or up to a year ahead, for every month or just one
- **Several incomes:** each source is listed separately, planned first and then marked as received
- **Expenses:** quick entry with category, date and note, one tap to mark a planned bill as paid, and a warning when a limit is exceeded
- **Savings:** goals with or without a target, and "Saved extra", which carries over whatever is left each month
- **Loans:** money borrowed and lent, with repayments, due dates and what is still open
- **Reminders:** a calendar file with alerts for bills, savings, loans and the start of each month
- **Dashboard:** 3, 6 or 12 months of spending, categories and savings, plus this month against last
- **Backup:** save all data to a file and restore it on another device

<p>
<img src="screenshots/savings.png" width="240" alt="Savings screen with the total, money in goals and what was saved extra">
<img src="screenshots/loans.png" width="240" alt="Loans screen with what is owed in each direction and the progress of a repayment">
<img src="screenshots/reminders.png" width="240" alt="Reminder settings with a day for each bill and savings goal">
</p>

## Design

A calm pastel theme gives each type its own color: green for savings, blue for income, peach for expenses and lavender for loans. The app has light and dark modes and adapts to larger screens.

<img src="screenshots/dashboard-desktop.png" width="720" alt="Dashboard on a computer, with charts in two columns">

<img src="screenshots/dashboard-dark.png" width="240" alt="Dashboard in dark mode">

## How it's built

- Plain HTML, CSS and JavaScript, with no framework and no build step
- Can be added to the Home Screen and works offline after the first visit
- Budget data is stored in the browser, not on a server
- An automated browser test covers the main flows

The app's interface is in English, and amounts are in euros.
