# RichQuill Embeddable Financial Calculators

Free, browser-based financial calculators, live bullion/FX market portals, and embeddable HTML widgets from [RichQuill](https://www.richquill.com/). Built for bloggers, publishers, educators, and developers who want interactive calculators with zero signup or backend setup.

Try the interactive catalog: **[Open `demo.html`](demo.html)** or launch the **[Calculator Link & Embed Builder](https://www.richquill.com/tools/builder)**.

![RichQuill Calculator Link & Embed Builder Walkthrough](assets/loan-emi-builder-guide.png)

## Integration Options

### 1. 2-Line Universal JS Widget (Recommended)

Load the script once, then place any calculator tag anywhere on your page:

```html
<!-- 1. Include the universal script once (in <head> or before </body>) -->
<script src="https://www.richquill.com/assets/tools/richquill-tools.js"></script>

<!-- 2. Insert any calculator anywhere using its slug -->
<div data-rq-tool="loan-emi"></div>
<div data-rq-tool="budget-50-30-20"></div>
<div data-rq-tool="zakat"></div>
<div data-rq-tool="fire-calc"></div>
```

![JS Widget Embed Example — 50/30/20 Budget Calculator](assets/js-widget-budget-demo.png)

### 2. Pre-Filled Share URLs & Auto-Resize Iframes

Pass starting values directly as query parameters so readers open the exact scenario you want:

```text
https://www.richquill.com/tools/loan-emi?amount=75000&rate=5.8&years=15
```

![Display & Embed Settings Quick Reference](assets/embed-settings-annotated.png)

| Setting | Options |
| --- | --- |
| **Color Theme** | Light Mode, Dark Mode |
| **Iframe Height** | Auto-Resize (Responsive), Standard (`560px`), Spacious (`640px`), Tall (`720px`), Compact (`480px`), Compact Ticker (`280px`) |
| **Email Report Box** | Show (default) or **Hide Email Results Box in Embed** |
| **Output Formats** | Share URL, Iframe Embed, JS Widget, HTML Link, Markdown |
| **Preview & Actions** | Desktop / Tablet / Mobile preview, Save PNG, Copy Results, Copy Snippet, Test URL |

### 3. Client-Side & REST API

The standalone tools API supports CORS-enabled `GET` and `POST` JSON requests:

```javascript
// Client-side JS (instant, runs in the browser)
const budget = RichQuillTools.calculate('budget-50-30-20', { income: 6000 });

// Server-side API call (CORS enabled)
RichQuillTools.calculateServer('startup-cost', {
  equipment_tech: 5000,
  monthly_burn: 4000,
  runway_months: 6,
}, (res) => console.log(res.result));
```

## Complete Calculator Directory (74 Tools)

### Personal Finance & Loans (24)

| Calculator | Slug (`data-rq-tool`) | Description | Builder Query Params |
| --- | --- | --- | --- |
| [50/30/20 Budget Calculator](https://www.richquill.com/tools/budget-50-30-20) | `budget-50-30-20` | Split net income into Needs (50%), Wants (30%), and Savings (20%) | `income=7500` |
| [Savings Goal Calculator](https://www.richquill.com/tools/savings-goal) | `savings-goal` | Plan target balance, timeline, monthly deposit, and expected return | `target=25000&current=5000&monthly=500&months=60` … |
| [Emergency Fund Calculator](https://www.richquill.com/tools/emergency-fund) | `emergency-fund` | Calculate a 3–12 month liquid safety-net reserve | `expenses=3500&months=6` |
| [Debt Payoff (Snowball vs Avalanche)](https://www.richquill.com/tools/debt-payoff) | `debt-payoff` | Compare payoff order, timeline, and total interest saved | `balance=18000&rate=19.5&payment=550` |
| [Credit Card Payoff Calculator](https://www.richquill.com/tools/credit-card) | `credit-card` | Minimum vs. accelerated monthly repayment comparison | — |
| [Student Loan Repayment](https://www.richquill.com/tools/student-loan) | `student-loan` | Model standard and accelerated payoff amortization | `amount=42000&rate=5.5&years=10` |
| [Loan EMI & Repayment Calculator](https://www.richquill.com/tools/loan-emi) | `loan-emi` | Monthly payment, total interest, and principal/interest ratio | `amount=75000&rate=5.8&years=15` |
| [Loan Comparison Calculator](https://www.richquill.com/tools/loan-compare) | `loan-compare` | Compare two loan offers side by side | — |
| [Loan Amortization Schedule](https://www.richquill.com/tools/loan-amortization) | `loan-amortization` | Full principal and interest payoff schedule | `amount=25000&rate=10.0&years=3` |
| [Early Loan Repayment Savings](https://www.richquill.com/tools/early-repayment) | `early-repayment` | Measure interest and months saved with extra payments | — |
| [Monthly Installment Plan](https://www.richquill.com/tools/installment-calculator) | `installment-calculator` | Car, bike, mobile, solar, or property installment math | `item=car&amount=30000&down_pct=20&trade_in=0` … |
| [Flat vs. Reducing Rate Converter](https://www.richquill.com/tools/flat-vs-reducing-rate) | `flat-vs-reducing-rate` | Convert flat markup quotes into true effective APR | `amount=100000&flat_rate=14&months=36` |
| [Car Affordability (20/4/10 Rule)](https://www.richquill.com/tools/car-affordability-20-4-10) | `car-affordability-20-4-10` | Estimate max car budget from income and running costs | `income=6000&running_costs=180&rate=7.5&down_pct=20` … |
| [Car Loan vs. Lease Analyzer](https://www.richquill.com/tools/car-loan-lease) | `car-loan-lease` | Compare financing, leasing, and opportunity cost | `amount=35000&down=5000&rate=6.5&months=60` … |
| [Mortgage Affordability](https://www.richquill.com/tools/mortgage-affordability) | `mortgage-affordability` | Estimate affordable home price from income, debts, and APR | `income=6500&debts=800&down=50000&rate=6.5` … |
| [15 vs. 30 Year Mortgage](https://www.richquill.com/tools/mortgage-15-vs-30) | `mortgage-15-vs-30` | Compare terms plus biweekly extra payments | `amount=350000&rate30=6.5&rate15=5.75` |
| [Rent vs. Buy Wealth Analyzer](https://www.richquill.com/tools/rent-vs-buy) | `rent-vs-buy` | Compare 5–30 year equity against renting and investing | `home_price=400000&rent=2200&years=10` |
| [Rental Property ROI](https://www.richquill.com/tools/rental-property-roi) | `rental-property-roi` | Cash flow, cap rate, and cash-on-cash yield | `price=300000&down_pct=20&closing_costs=8000&rate=6.5` … |
| [Debt-to-Income (DTI) Ratio](https://www.richquill.com/tools/dti) | `dti` | Assess mortgage readiness and borrowing capacity | — |
| [Life Insurance Needs (DIME)](https://www.richquill.com/tools/life-insurance) | `life-insurance` | Calculate family protection coverage target | — |
| [Portfolio & Net Worth Tracker](https://www.richquill.com/tools/net-worth-tracker) | `net-worth-tracker` | Track total assets, liabilities, and liquid net worth | — |
| [Global Salary & PPP Comparator](https://www.richquill.com/tools/global-salary-comparator) | `global-salary-comparator` | Compare equivalent net salaries across cities | — |
| [Fixed Deposit, HYSA & Sukuk Yield](https://www.richquill.com/tools/savings-yield-finder) | `savings-yield-finder` | After-tax yield comparison across fixed-income accounts | — |
| [Zakat Wealth & Nisab Calculator](https://www.richquill.com/tools/zakat) | `zakat` | Annual 2.5% Zakat on cash, gold, silver, shares, and crypto | `cash=15000&gold_val=8000` |

### Retirement, Investing & Tax (12)

| Calculator | Slug (`data-rq-tool`) | Description | Builder Query Params |
| --- | --- | --- | --- |
| [Compound Interest & SIP](https://www.richquill.com/tools/compound-interest) | `compound-interest` | Project long-term compound growth with recurring deposits | `principal=10000&rate=8.0&years=20&contribution=500` |
| [SIP & Mutual Fund Forecaster](https://www.richquill.com/tools/sip-calculator) | `sip-calculator` | Estimate systematic monthly investment returns | `monthly=500&rate=12&years=10` |
| [401(k) & Retirement Forecaster](https://www.richquill.com/tools/retirement-401k) | `retirement-401k` | Project retirement balance with salary and contribution % | `balance=45000&salary=85000&contrib=8` |
| [FIRE & Coast FIRE Planner](https://www.richquill.com/tools/fire-calc) | `fire-calc` | Calculate 25x financial independence targets (4% rule) | `expenses=60000&savings=150000&monthly=2500` |
| [Dividend Income & DRIP Snowball](https://www.richquill.com/tools/dividend-snowball) | `dividend-snowball` | Forecast passive income and Yield on Cost | — |
| [CAGR Growth Calculator](https://www.richquill.com/tools/cagr) | `cagr` | Compound annual growth rate and total multiple | `beginning_value=10000&ending_value=25000&years=5` |
| [Stock Profit, Loss & ROI](https://www.richquill.com/tools/stock-profit) | `stock-profit` | Net equity gain after entry, exit, and commissions | `buy_price=150&sell_price=195&shares=100&commission=10` |
| [Crypto DCA Profit Tracker](https://www.richquill.com/tools/crypto-dca) | `crypto-dca` | Dollar-cost averaging return and average buy price | `amount=100&frequency=weekly&months=24&avg_buy_price=48000` … |
| [Income Tax & Bracket Estimator](https://www.richquill.com/tools/income-tax) | `income-tax` | Estimate effective and marginal tax rates | — |
| [Salary & Take-Home Pay](https://www.richquill.com/tools/salary) | `salary` | Calculate net paycheck and estimated tax deductions | — |
| [Hourly Wage to Annual Salary](https://www.richquill.com/tools/hourly-salary) | `hourly-salary` | Convert hourly rate, weekly hours, and weeks worked | `wage=45&hours=40&weeks=52` |
| [Pakistan Salary Tax (2026–27)](https://www.richquill.com/tools/pakistan-salary-tax) | `pakistan-salary-tax` | FBR monthly and annual salaried income tax in PKR | `monthly_salary=250000` |

### Gold, Silver, Forex & Remittance (8)

| Calculator | Slug (`data-rq-tool`) | Description | Builder Query Params |
| --- | --- | --- | --- |
| [Live Gold Rate & Jewelry Valuator](https://www.richquill.com/tools/gold-rate-live) | `gold-rate-live` | 24K, 22K, 21K, 18K rates per tola/gram with purity | `weight=5&unit=tola&purity=22&currency=PKR` |
| [Live Silver (Chandi) Rate](https://www.richquill.com/tools/silver-rate-live) | `silver-rate-live` | 999 fine & 925 sterling benchmarks plus Zakat Nisab | `weight=10&unit=tola&grade=999&making=0` |
| [Gold-to-Silver Ratio & Swap](https://www.richquill.com/tools/gold-to-silver-ratio) | `gold-to-silver-ratio` | Track GSR valuation zone and swap quantities | `gold_price=3700&silver_price=42.3` |
| [Gold Price Arbitrage](https://www.richquill.com/tools/gold-price-arbitrage) | `gold-price-arbitrage` | Compare Dubai vs. Pakistan and global gold parity | `weight=1&unit=tola&karat=24&currency=PKR` |
| [Gold Jewelry Bill Verifier](https://www.richquill.com/tools/gold-jewelry-bill-verifier) | `gold-jewelry-bill-verifier` | Audit karat, weight, making %, and wastage charges | `weight=11.664&karat=22&currency=PKR` |
| [Live Currency Converter](https://www.richquill.com/tools/currency) | `currency` | Convert across global currencies with live rates | `amount=1000&from=USD&to=PKR` |
| [Remittance Markup Finder](https://www.richquill.com/tools/remittance-markup-finder) | `remittance-markup-finder` | Compare market FX rate vs. transfer offer and fees | `amount=1000&market_rate=277.5&offer_rate=271.0&fee=15` |
| [Embeddable Live Rates Ticker](https://www.richquill.com/tools/live-rates-ticker) | `live-rates-ticker` | Compact scrolling ticker for gold, silver, and FX | — |

### Small Business & Costing (17)

| Calculator | Slug (`data-rq-tool`) | Description | Builder Query Params |
| --- | --- | --- | --- |
| [Startup Cost Estimator](https://www.richquill.com/tools/startup-cost) | `startup-cost` | Estimate launch capital, equipment, and runway | — |
| [Startup Cash Runway & Burn Rate](https://www.richquill.com/tools/startup-burn-rate) | `startup-burn-rate` | Months of runway from cash, burn, and revenue | `cash=250000&burn=35000&revenue=12000` |
| [Break-Even Sales Analyzer](https://www.richquill.com/tools/break-even) | `break-even` | Units and revenue needed to cover fixed costs | `fixed=12000&price=85&var=35` |
| [Profit Margin & Markup](https://www.richquill.com/tools/markup-margin) | `markup-margin` | Convert cost, selling price, margin %, and markup % | `cost=100&price=150` |
| [12-Month Cash Flow Forecast](https://www.richquill.com/tools/cash-flow-forecast) | `cash-flow-forecast` | Project monthly inflows, outflows, and net balance | — |
| [Customer Lifetime Value (CLV)](https://www.richquill.com/tools/clv-calc) | `clv-calc` | Estimate retention value per customer | — |
| [Customer Acquisition Cost (CAC)](https://www.richquill.com/tools/cac-calc) | `cac-calc` | Calculate cost to acquire a paying customer | — |
| [Marketing ROI & ROAS](https://www.richquill.com/tools/marketing-roi) | `marketing-roi` | Measure campaign return after spend | — |
| [Business Loan & DSCR](https://www.richquill.com/tools/business-loan) | `business-loan` | Commercial loan payments and interest totals | `amount=100000&rate=9.5&years=5` |
| [LLC vs. Sole Proprietorship](https://www.richquill.com/tools/llc-vs-sole-prop) | `llc-vs-sole-prop` | Compare entity taxes and structure costs | — |
| [Freelance Hourly Rate](https://www.richquill.com/tools/freelance-rate) | `freelance-rate` | Minimum billable rate from target income & hours | `income=120000&expenses=15000&hours=25` |
| [Freelancer Invoice-to-Pocket](https://www.richquill.com/tools/freelancer-payout-finder) | `freelancer-payout-finder` | Net payout after FX spreads and transfer fees | — |
| [Self-Employment Tax (1099)](https://www.richquill.com/tools/self-employment-tax) | `self-employment-tax` | Estimate SE tax and quarterly obligations | — |
| [Sales Tax & VAT Calculator](https://www.richquill.com/tools/sales-tax) | `sales-tax` | Add or strip sales tax/VAT from any price | — |
| [True Employee Cost](https://www.richquill.com/tools/employee-cost) | `employee-cost` | Salary plus payroll taxes, benefits, and overhead | — |
| [Instant Invoice Generator](https://www.richquill.com/tools/invoice-generator) | `invoice-generator` | Create clean itemized invoices in the browser | — |
| [Business Name Generator](https://www.richquill.com/tools/business-name-generator) | `business-name-generator` | Brainstorm brandable business name ideas | — |

### Economy & Macro (4)

| Calculator | Slug (`data-rq-tool`) | Description | Builder Query Params |
| --- | --- | --- | --- |
| [Inflation & Time Value](https://www.richquill.com/tools/inflation) | `inflation` | Measure future cost and purchasing power erosion | `amount=100000&inflation_rate=7.5&years=10` |
| [Cost of Living Comparison](https://www.richquill.com/tools/cost-of-living) | `cost-of-living` | Compare living expenses between locations | — |
| [Interest Rate Tracker](https://www.richquill.com/tools/interest-rate-tracker) | `interest-rate-tracker` | Central bank benchmark rate overview | — |
| [Economic Calendar](https://www.richquill.com/tools/economic-calendar) | `economic-calendar` | Track high-impact macroeconomic releases | — |

### Health & Everyday Utilities (9)

| Calculator | Slug (`data-rq-tool`) | Description | Builder Query Params |
| --- | --- | --- | --- |
| [BMI Health Calculator](https://www.richquill.com/tools/bmi) | `bmi` | Body Mass Index score and weight category | — |
| [Daily Water Intake](https://www.richquill.com/tools/water-intake) | `water-intake` | Hydration target in liters and glasses | — |
| [Calorie & TDEE Targets](https://www.richquill.com/tools/calorie-needs) | `calorie-needs` | Daily maintenance, deficit, and surplus calories | — |
| [Percentage Calculator](https://www.richquill.com/tools/percentage) | `percentage` | Percent of, change, increase, and decrease | — |
| [Universal Unit Converter](https://www.richquill.com/tools/unit-converter) | `unit-converter` | Convert weight, length, temperature, and speed | — |
| [Tip & Bill Splitter](https://www.richquill.com/tools/tip-calc) | `tip-calc` | Split restaurant bills with custom tip % | `bill=85&tip=18&people=2` |
| [Exact Age & Milestone](https://www.richquill.com/tools/age-calc) | `age-calc` | Years, months, days, and next birthday countdown | — |
| [Word & Reading Time Counter](https://www.richquill.com/tools/word-counter) | `word-counter` | Live word, character, and reading time stats | — |
| [Secure Password Generator](https://www.richquill.com/tools/password-generator) | `password-generator` | Generate strong random passwords locally | — |

## Additional Hubs & Market Portals

- [All Tools & Rates Hub](https://www.richquill.com/tools) — Full directory and search
- [Calculator Embed & Link Builder](https://www.richquill.com/tools/builder) — Live preview, themes, and embed generator
- [Gold Rate (United States)](https://www.richquill.com/tools/gold-rate/united-states) — Benchmark gold pricing page

## Repository Files

- `demo.html` — Interactive searchable directory of all 74 calculators with live embed preview toggle, filter tabs, dark mode, and 1-click copy buttons for HTML tags, preset URLs, and iframe snippets
- `assets/` — Annotated visual guides created from the live Embed Builder UI

## Contributing & License

Found a broken slug or want a new preset added? Open an issue in this repository. Documentation and embed examples are free for informational and educational use — powered by [RichQuill](https://www.richquill.com/).
