# EMI Ledger — Free Loan EMI Calculator

A free, single-page EMI (Equated Monthly Instalment) calculator. Enter loan amount, annual interest rate, and tenure to instantly see your monthly EMI, total interest, total payment, and a year-by-year amortization schedule. No sign-up, no spreadsheet, no backend — pure HTML/CSS/JS.

**Live:** [emi-ledger-calculator.vercel.app](https://emi-ledger-calculator.vercel.app)

## Features

- Monthly EMI, total interest, and total payment — calculated instantly as you type or drag sliders
- Years ⇄ Months tenure toggle
- **Extra payments** — see how much interest you save and how much sooner you finish the loan by paying extra each month
- **Interactive SVG Timeline Chart** — dynamic chart comparing the standard payoff timeline vs. the prepayment payoff timeline, with hoverable nodes and detailed tooltips
- **Export Ledger (CSV)** — export the calculated amortization schedule to a CSV file locally with a single click
- **Monochrome Print Styles** — clean print/PDF layout (Ctrl + P) that hides inputs and displays a high-contrast printed ledger
- **Year-by-year amortization schedule** — collapsible table showing principal paid, interest paid, and balance remaining per year
- Fully responsive, keyboard accessible, works on mobile

## How EMI is calculated

```
EMI = P × r × (1+r)^n / ((1+r)^n − 1)
```
where `P` = principal (loan amount), `r` = monthly interest rate (annual rate ÷ 12 ÷ 100), `n` = tenure in months.

## Run locally

Just open `index.html` in any browser. No install, no build step, no server needed.

## Tech

Plain HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies, no build tooling. Deployed on [Vercel](https://vercel.com)'s free Hobby plan, directly from this GitHub repo.

## Author

**Raghav Kakrania**
raghavkakrania5@gmail.com

---

[Built for Digital Heroes](https://digitalheroesco.com)
