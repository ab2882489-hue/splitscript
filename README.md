# SplitScript

**Say who paid. We'll settle the rest.**

SplitScript is a small domain-specific language (DSL) for shared expenses, with a browser playground. Write what happened; it computes exact balances, the minimum payments to settle up, and polite reminders.

**Live demo:** https://YOUR-USERNAME.github.io/splitscript/

## Example

```
currency PKR
group Trip = ali, sara, bilal, hina
account sara "JazzCash 0300-1234567"

expense Dinner 4500 paid by ali split equally
expense Hotel 12000 paid by sara split shares ali:2, sara:2, bilal:1, hina:1
expense Taxi 1800 paid by bilal split equally except hina

settle
remind all every 3 days
```

Result: ali −1,225.00 · sara +6,275.00 · bilal −1,925.00 · hina −3,125.00, settled in **3 payments instead of 8**.

## Language reference

| Statement | Example |
|---|---|
| currency | `currency PKR` |
| group | `group Trip = ali, sara, bilal` |
| account | `account sara "JazzCash 0300-1234567"` |
| expense | `expense Dinner 4500 paid by ali split equally` |
| payment | `payment bilal pays sara 1000` |
| settle | `settle` |
| remind | `remind all every 3 days` |

Split modes: `equally`, `shares a:2, b:1`, `exact a:800, b:700`, `percent a:60, b:40`.
Options: `except name`, `tax 10%`, `tip 5%`, `in GroupName`. `except` works only with `split equally`.
Comments start with `#`. Keywords and names are case-insensitive. Labels containing spaces need quotes.

## How it works

1. **Lexer** (Unicode-aware, line/column tracking)
2. **Parser** (recursive descent, per-line error recovery)
3. **Semantic analyser** (member checks, totals, "Did you mean…?" via Levenshtein distance)
4. **Interpreter** (integer paisa with `BigInt`; largest-remainder distribution so shares always sum exactly)
5. **Settlement optimiser** (greedy min-cash-flow; near-optimal in practice, exact minimisation is NP-hard)

Exports: JSON, CSV, plain text, WhatsApp message.

## Run locally

Open `index.html` in any modern browser. No build step, no dependencies, no backend.

## Tests

Open the app → **Under the Hood → Self-Tests** (15 tests).

## Built with

JavaScript, HTML, CSS. Interface generated with Google AI Studio (Gemini) from a written specification, then reviewed and refined.

## License

MIT
