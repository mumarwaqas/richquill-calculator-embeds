# RichQuill Embeddable Financial Calculators

Free, browser-based financial calculators, live bullion/FX market portals, and embeddable HTML widgets from [RichQuill](https://www.richquill.com/). Built for bloggers, publishers, educators, and developers who want interactive calculators with zero signup or backend setup.

![RichQuill Calculator Link & Embed Builder Walkthrough](assets/loan-emi-builder-guide.png)

## Highlights

- **96 calculators & market tools** searchable right inside the [Interactive Calculator Link & Embed Builder](https://www.richquill.com/tools/builder)
- **Live 2-way parameter sync** — pre-fill loan amounts, rates, income, or tenures and share exact scenarios via URL
- **5 output formats** — Share URL, Auto-Resize Iframe Embed, Native JS Widget, HTML Link, and Markdown
- **Built-in device preview & export** — switch between Desktop, Tablet, and Mobile previews, export results as a high-DPI PNG, or copy a summary
- **Optional minimalist widget** — toggle **Hide Email Results Box in Embed** for a clean, distraction-free card

## 2-Line Universal JS Widget Embed

Drop any supported RichQuill calculator into an HTML page or blog post using the universal script from [richquill.com/tools](https://www.richquill.com/tools):

```html
<!-- 1. Include the universal script in your page head or footer -->
<script src="https://www.richquill.com/assets/tools/richquill-tools.js"></script>

<!-- 2. Insert any calculator anywhere on your page -->
<div data-rq-tool="loan-emi"></div>
<div data-rq-tool="budget-50-30-20"></div>
<div data-rq-tool="savings-goal"></div>
<div data-rq-tool="mortgage-affordability"></div>
<div data-rq-tool="sales-tax"></div>
<div data-rq-tool="unit-converter"></div>
<div data-rq-tool="percentage"></div>
```

![JS Widget Embed Example — 50/30/20 Budget Calculator](assets/js-widget-budget-demo.png)

## Display, Theme & Embed Settings

Configure appearance and output format directly in Step 3 of the [Calculator Embed Builder](https://www.richquill.com/tools/builder):

![Display & Embed Settings Quick Reference](assets/embed-settings-annotated.png)

| Setting | Options |
| --- | --- |
| **Color Theme** | Light Mode, Dark Mode |
| **Iframe Height** | Auto-Resize (Responsive), Standard (`560px`), Spacious (`640px`), Tall (`720px`), Compact (`480px`), Compact Ticker (`280px`) |
| **Email Report Box** | Show (default) or **Hide Email Results Box in Embed** |
| **Output Formats** | Share URL, Iframe Embed, JS Widget, HTML Link, Markdown |
| **Preview & Actions** | Desktop / Tablet / Mobile preview, Save PNG, Copy Results, Copy Snippet, Test URL |

## Custom Parameters & Preset Share URLs

Pre-fill starting values directly in the URL so clients, readers, or students land on your exact scenario:

```text
https://www.richquill.com/tools/loan-emi?amount=75000&rate=5.8&years=15
```

1. Open the [Calculator Embed Builder](https://www.richquill.com/tools/builder).
2. Search and select a calculator (e.g., Loan EMI, 50/30/20 Budget, Zakat, FIRE).
3. Enter default inputs — both the preview and generated link update immediately.
4. Choose **Share URL**, **Iframe Embed**, **JS Widget**, **HTML Link**, or **Markdown**, then click **Copy** or **Test URL**.

## Featured Calculators & Direct Links

| Tool | Category | What It Calculates |
| --- | --- | --- |
| [Calculator Embed & Link Builder](https://www.richquill.com/tools/builder) | Publisher Suite | Custom presets, themes, auto-resize iframes, JS widgets, and PNG previews |
| [Full Calculators & Rates Hub](https://www.richquill.com/tools) | All Tools | Browse interactive finance, business, costing, health, and utility tools |
| [50/30/20 Budget Calculator](https://www.richquill.com/tools/budget-50-30-20) | Personal Finance | Splits take-home income into Needs (50%), Wants (30%), and Savings (20%) |
| [Zakat Wealth & Nisab Calculator](https://www.richquill.com/tools/zakat) | Islamic Finance | Annual 2.5% Zakat across cash, 24K/22K gold, silver, shares, and crypto |
| [FIRE & Coast FIRE Planner](https://www.richquill.com/tools/fire-calc) | Retirement | Regular, Coast, Lean, and Fat FIRE targets using the 4% rule |
| [15 vs. 30 Year Mortgage Simulator](https://www.richquill.com/tools/mortgage-15-vs-30) | Mortgages | Side-by-side loan term comparison with biweekly extra payments |
| [Capital Gains Tax Calculator](https://www.richquill.com/tools/capital-gains-tax) | Investing & Tax | Short-term vs. long-term capital gains and 3.8% NIIT estimates |
| [HSA vs. Roth IRA Calculator](https://www.richquill.com/tools/hsa-retirement-calculator) | Retirement | Triple-tax-advantage HSA comparison against Roth IRA growth |
| [Gold Rate (United States)](https://www.richquill.com/tools/gold-rate/united-states) | Precious Metals | Benchmark gold pricing and purity conversion reference |

## Market Portals & Companion Suites

Available directly from the [RichQuill Tools Hub](https://www.richquill.com/tools):

- **Live Forex & Currency Matrix** — Real-time benchmark conversions with 7-day sparklines and markup estimator
- **City & Country Gold Rates** — 24K & 22K bullion rates across 60+ cities per tola and gram
- **Live Silver (Chandi) Rates** — 999 fine and 925 sterling benchmarks plus 52.5-tola Zakat Nisab reference
- **Gold Jewelry Bill Verifier** — Audit karat, weight, stone deduction, making %, and wastage charges
- **Remittance Markup Finder** — Compare transfer fees and net payouts across services and banks
- **Bank Cards Comparison** — Filter 110+ cards across Pakistan, the US, and the UK by fees and rewards
- **Business & Costing Calculators** — Break-even, unit cost (COGM), ABC overhead, standard cost variance, SaaS Rule of 40 & NDR, landed cost & customs duty
- **Document & Template Suites** — Browser-based PDF & Text Editor, Merge/Split/Compress PDF, and Excel & CSV Templates Hub

## Contributing

Spot a broken link or want a specific preset added to this guide? Open an issue in this repository.

## License & Attribution

Documentation and embed examples are free for informational and educational use. Powered by [RichQuill](https://www.richquill.com/).
