# CashBridge

**Earnings-to-cash diagnostic: why can profit rise while operating cash flow falls?**

[Open the live app](https://oluwaseunakin.github.io/CashBridge/)

![CashBridge dashboard showing illustrative data](CashBridge_dashboard.png)

CashBridge is an educational prototype for FIN 3010 Principles of Finance, inspired by an Apex Robotics case. **All preloaded figures are synthetic. They are not Apex Robotics financial results.**

## Financial methodology

Indirect-method reconciliation of operating cash flow (OCF), in USD millions:

    OCF = Net income + D&A − ΔReceivables − ΔInventory + ΔPayables + Other operating adjustments

Each Δ is the ending balance minus the beginning balance. "Other" is entered with its sign.

**Cash conversion** = OCF ÷ net income. It is shown as N/A when net income is zero or negative.

### Illustrative example

| Line item | Previous | Current |
|---|---:|---:|
| Net income | 40 | 50 |
| Depreciation and amortization | 6 | 8 |
| Increase in receivables | 4 | 25 |
| Increase in inventory | 3 | 20 |
| Increase in payables | 2 | 12 |
| Other adjustments | 0 | 0 |
| **Operating cash flow** | **41** | **25** |
| Cash conversion | 102.5% | 50.0% |

Net income rises 25.0% while OCF falls 39.0%.

## Features

- Two-period inputs with live recalculation
- Earnings-to-cash waterfall and profit versus cash comparison
- Rule-based diagnostic messages
- Working capital what-if sliders
- Stress preset (profitable but negative OCF)
- CSV export and printable view
- Single HTML file with no libraries, APIs or external files

## Limitations

- Not a complete cash flow statement. OCF is not ending cash or free cash flow.
- What-if results hold all else constant. They are a sensitivity analysis, not a forecast.
- Diagnostic messages are simple educational rules, not an insolvency or investment signal.
- Percentage changes are shown only when the previous value is positive.

## AI-assisted development

- **ChatGPT** was used to build the application. An earlier demonstration calculated cash flow as net income less the increases in receivables and inventory, holding other adjustments at zero. On the current-period example that gives $5M, compared with $25M from the full reconciliation, because it omits D&A (+$8M) and payables (+$12M).
- **Claude** was used for a second review. It recalculated the example, tested the app in a headless Chromium browser at desktop and phone widths, and fixed the phone chart labels, slider behavior, stress-test labeling and CSV encoding.

AI output can be wrong. Check figures against original sources before relying on them.

## Run it

Download `index.html` and open it in a browser.
