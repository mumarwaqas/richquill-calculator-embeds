# RichQuill USA Financial Calculators (27 Tools)

A focused directory of **27 USA-tagged** browser-based financial calculators and market benchmarks from [RichQuill](https://www.richquill.com/tools). Zero signup or backend setup required—embed any tool directly with a 2-line JS widget or responsive iframe.

See also: [Complete 74-Calculator Catalog (`README.md`)](README.md) | [Interactive Demos (`demos/`)](demos/) | [Calculator Link & Embed Builder](https://www.richquill.com/tools/builder)

---

## Quick Start

### 1. 2-Line Universal JS Widget (Recommended)

Load the script once on your page, then drop any calculator slug anywhere in your HTML:

```html
<!-- 1. Include the universal script once (in <head> or before </body>) -->
<script src="https://www.richquill.com/assets/tools/richquill-tools.js"></script>

<!-- 2. Insert any calculator anywhere using its slug -->
<div data-rq-tool="retirement-401k"></div>
```

### 2. Responsive Iframe Embed

```html
<iframe
  src="https://www.richquill.com/tools/retirement-401k"
  width="100%"
  height="560"
  style="border:0; width:100%; max-width:960px;"
  loading="lazy"
  title="RichQuill 401(k) & Retirement Forecaster"
></iframe>
```

> Tip: You can customize theme, height (Auto-Resize, 480px–720px), and pre-filled query parameters (e.g. `?balance=45000&salary=85000&contrib=8`) using the [Embed Builder](https://www.richquill.com/tools/builder).

---

## 1. Taxes, Retirement & Investing (10)

| Calculator | Slug (`data-rq-tool`) | Demo | Description |
| :--- | :--- | :--- | :--- |
| Income Tax & Bracket Estimator | `income-tax` | [`income-tax.html`](demos/income-tax.html) | Estimate effective and marginal tax rates |
| Capital Gains Tax Calculator | `capital-gains-tax` | [`capital-gains-tax.html`](demos/capital-gains-tax.html) | Estimate short-term and long-term capital gains tax |
| Self-Employment Tax (1099) | `self-employment-tax` | [`self-employment-tax.html`](demos/self-employment-tax.html) | Estimate SE tax and quarterly obligations |
| LLC vs. Sole Proprietorship | `llc-vs-sole-prop` | [`llc-vs-sole-prop.html`](demos/llc-vs-sole-prop.html) | Compare entity taxes and structure costs |
| Sales Tax & VAT Calculator | `sales-tax` | [`sales-tax.html`](demos/sales-tax.html) | Add or strip sales tax/VAT from any price |
| 401(k) & Retirement Forecaster | `retirement-401k` | [`retirement-401k.html`](demos/retirement-401k.html) | Project retirement balance with salary and contribution % |
| HSA Retirement Calculator | `hsa-retirement-calculator` | [`hsa-retirement-calculator.html`](demos/hsa-retirement-calculator.html) | Project tax-advantaged HSA growth for healthcare and retirement |
| FIRE & Coast FIRE Planner | `fire-calc` | [`fire-calc.html`](demos/fire-calc.html) | Calculate 25x financial independence targets (4% rule) |
| Dividend Income & DRIP Snowball | `dividend-snowball` | [`dividend-snowball.html`](demos/dividend-snowball.html) | Forecast passive income and Yield on Cost |
| Stock Profit, Loss & ROI | `stock-profit` | [`stock-profit.html`](demos/stock-profit.html) | Net equity gain after entry, exit, and commissions |

---

## 2. Housing, Loans & Vehicles (9)

| Calculator | Slug (`data-rq-tool`) | Demo | Description |
| :--- | :--- | :--- | :--- |
| Mortgage Affordability | `mortgage-affordability` | [`mortgage-affordability.html`](demos/mortgage-affordability.html) | Estimate affordable home price from income, debts, and APR |
| 15 vs. 30 Year Mortgage | `mortgage-15-vs-30` | [`mortgage-15-vs-30.html`](demos/mortgage-15-vs-30.html) | Compare terms plus biweekly extra payments |
| Rent vs. Buy Wealth Analyzer | `rent-vs-buy` | [`rent-vs-buy.html`](demos/rent-vs-buy.html) | Compare 5–30 year equity against renting and investing |
| Rental Property ROI | `rental-property-roi` | [`rental-property-roi.html`](demos/rental-property-roi.html) | Cash flow, cap rate, and cash-on-cash yield |
| Debt-to-Income (DTI) Ratio | `dti` | [`dti.html`](demos/dti.html) | Assess mortgage readiness and borrowing capacity |
| Student Loan Repayment | `student-loan` | [`student-loan.html`](demos/student-loan.html) | Model standard and accelerated payoff amortization |
| Credit Card Payoff Calculator | `credit-card` | [`credit-card.html`](demos/credit-card.html) | Minimum vs. accelerated monthly repayment comparison |
| Car Affordability (20/4/10 Rule) | `car-affordability-20-4-10` | [`car-affordability-20-4-10.html`](demos/car-affordability-20-4-10.html) | Estimate max car budget from income and running costs |
| Car Loan vs. Lease Analyzer | `car-loan-lease` | [`car-loan-lease.html`](demos/car-loan-lease.html) | Compare financing, leasing, and opportunity cost |

---

## 3. Income, Protection & Everyday US Benchmarks (8)

| Calculator | Slug (`data-rq-tool`) | Demo | Description |
| :--- | :--- | :--- | :--- |
| Salary & Take-Home Pay | `salary` | [`salary.html`](demos/salary.html) | Calculate net paycheck and estimated tax deductions |
| Hourly Wage to Annual Salary | `hourly-salary` | [`hourly-salary.html`](demos/hourly-salary.html) | Convert hourly rate, weekly hours, and weeks worked |
| True Employee Cost | `employee-cost` | [`employee-cost.html`](demos/employee-cost.html) | Salary plus payroll taxes, benefits, and overhead |
| Life Insurance Needs (DIME) | `life-insurance` | [`life-insurance.html`](demos/life-insurance.html) | Calculate family protection coverage target |
| Fixed Deposit, HYSA & Sukuk Yield | `savings-yield-finder` | [`savings-yield-finder.html`](demos/savings-yield-finder.html) | After-tax yield comparison across fixed-income accounts |
| Tip & Bill Splitter | `tip-calc` | [`tip-calc.html`](demos/tip-calc.html) | Split restaurant bills with custom tip % |
| Cost of Living Comparison | `cost-of-living` | [`cost-of-living.html`](demos/cost-of-living.html) | Compare living expenses between locations |
| Gold Rate (United States) | `gold-rate-united-states` | [`gold-rate-united-states.html`](demos/gold-rate-united-states.html) | Benchmark US gold pricing page |

---

## Disclaimer

All calculators and embed examples in this repository are provided **for informational and educational purposes only**. Tax rules, contribution limits, interest rates, and market prices change frequently and vary by state and individual circumstances. Outputs do not constitute financial, tax, investment, or legal advice—please verify figures against official IRS/government sources or a qualified advisor.

---

## Navigation

- [Main Repository README (`README.md`)](README.md) — Complete 74-calculator directory and API overview
- [HTML Demo Pages (`demos/`)](demos/) — Individual live demo files for each calculator
- [Repository License (`LICENSE`)](LICENSE) — MIT License © 2026 RichQuill
