# ROAS & Break-Even ROAS Calculator

Finds the ROAS at which an order stops losing money after product cost, shipping, payment fees and refunds, and the target ROAS for the profit margin you want. With ad sales and ad spend it shows the actual ROAS and the profit left after ads.

Web version, no sign-up: https://staspirogov.pro/tools/break-even-roas-calculator/

This repository holds the same formulas as the web page, as one TypeScript function with no runtime dependencies. It reads nothing and sends nothing: you pass numbers in, you get numbers back.

## Use it

Requires Node.js 20 or newer.

```
git clone https://github.com/stanislav-2026/break-even-roas-calculator.git
cd break-even-roas-calculator
npm ci
npm test
```

`npm test` builds the code and runs 7 worked examples from `test/cases.json`.

```js
import { calculate } from './dist/index.js';

const result = calculate({
  "currency": "USD",
  "order_value": 80,
  "product_cost": 32,
  "fulfilment": 8,
  "payment_pct": 3,
  "other_variable_pct": 5,
  "target_profit_pct": 10,
  "ad_sales": 3000,
  "ad_spend": 1000
});
console.log(result);
```

Output (unrounded, shortened to the main fields):

```json
{
  "ok": true,
  "formula_version": "1.0.0",
  "currency": "USD",
  "metrics": {
    "contribution": 33.6,
    "contribution_margin_pct": 42,
    "break_even_roas": 2.3809523809524,
    "break_even_cpa": 33.6,
    "target_roas": 3.125,
    "target_cpa": 25.6,
    "actual_roas": 3,
    "profit_after_ads": 260,
    "margin_source": "calculated"
  },
  "warnings": []
}
```

The full result also carries `warning_details` with a plain explanation of each warning and `assumptions`, the list of what the numbers take for granted. Bad input does not throw: you get `{ ok: false, error: { code, field, message } }`.

## Inputs

Percent fields end in `_pct` and use a 0 to 100 scale: 3 means 3%. Money is a plain number in one currency, with no currency sign. An empty field and a zero are different things: leave a field out if you do not know the value.

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `order_value` | number | yes | Average order value before sales tax. Money in major units, without a currency sign. |
| `product_cost` | number | yes | Product cost per order. Money in major units, without a currency sign. |
| `fulfilment` | number | no, default 0 | Shipping and packaging the business pays per order. Money in major units, without a currency sign. |
| `payment_pct` | number | no, default 0 | Percentage part of the payment fee. Percent on a 0 to 100 scale: 3 means 3%. |
| `other_variable_pct` | number | no, default 0 | Other costs that grow with order value, such as returns or marketplace fees. Percent on a 0 to 100 scale: 3 means 3%. |
| `fixed_payment_fee` | number | no, default 0 | Fixed part of the payment fee per order. Money in major units, without a currency sign. |
| `other_cost` | number | no, default 0 | Other fixed cost per order. Money in major units, without a currency sign. |
| `target_profit_pct` | number | no | Profit to keep after ads as a share of order value. Percent on a 0 to 100 scale: 3 means 3%. |
| `actual_margin_pct` | number | no | Use this known contribution margin for the actual block instead of the calculated one. Percent on a 0 to 100 scale: 3 means 3%. |
| `ad_sales` | number | no | Revenue attributed to ads for the period. Use together with ad_spend. Money in major units, without a currency sign. |
| `ad_spend` | number | no | Ad spend for the same period and attribution basis. Use together with ad_sales. Money in major units, without a currency sign. |

`inputSchema()` returns the same table as JSON Schema.

## Results

| Metric | Unit |
|---|---|
| `contribution` | currency per order |
| `contribution_margin_pct` | percent of order value |
| `break_even_roas` | ratio (2.5 means 250%) |
| `target_roas` | ratio |
| `break_even_cpa` | currency per order |
| `target_cpa` | currency per order |
| `actual_roas` | ratio |
| `profit_after_ads` | currency for the period, before fixed costs |
| `margin_source` | calculated | input |

A metric that cannot be calculated is `null` and comes with a warning code.

## Formulas

Percent inputs are already divided by 100 in the formulas below.

```
contribution = order_value − product_cost − fulfilment
               − order_value × (payment + other_variable)
               − fixed_payment_fee − other_cost
contribution_margin = contribution / order_value
break_even_roas = 1 / contribution_margin        (= order_value / contribution)
break_even_cpa  = contribution
```

When the contribution is zero or negative, `break_even_roas` and `break_even_cpa` are `null` (`NON_POSITIVE_CONTRIBUTION`).

With `target_profit_pct`:

```
target_roas = 1 / (contribution_margin − target_profit)
target_cpa  = (contribution_margin − target_profit) × order_value
```

Both are `null` with `UNREACHABLE_TARGET` when the target is not lower than the contribution margin.

With `ad_sales` and `ad_spend` (both or neither):

```
actual_roas      = ad_sales / ad_spend           (null when ad_spend = 0, warning ZERO_AD_SPEND)
profit_after_ads = ad_sales × margin − ad_spend
```

`margin` is the calculated contribution margin, or `actual_margin_pct` when it is given (`margin_source` says which).

ROAS is returned as a ratio: 2.5 means 250%.

Nothing is rounded. Round for display in your own interface.

## Limits

Fixed costs such as rent, salaries and subscriptions are excluded. Ad sales and ad spend must cover the same period and attribution basis.

This is arithmetic on the numbers you provide. It is not financial, tax or legal advice and it does not promise business results.

## Versioning

`formula_version` in every result is `1.0.0`. It changes whenever the same input would give a different result.

## Author

Stanislav Pirogov, performance marketing specialist. https://staspirogov.pro/about/

## License

MIT. See [LICENSE](LICENSE).
