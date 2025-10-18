# Currency Exchange (React + Vite)

A small React app (Vite) that converts currency amounts using a public currency rates JSON hosted on jsDelivr. It demonstrates a minimal UI with two input boxes (From / To), currency selection, swapping, and conversion.

This README explains how to run the project locally, how the pieces fit together, and troubleshooting tips for the network fetch and input behavior.

## Features

- Convert an amount from one currency to another using the rate JSON fetched from a CDN.
- Two input boxes: "From" (editable) and "To" (result, non-editable).
- Swap currencies and amounts.
- Lightweight: React + Vite + Tailwind CSS for styles.

## Requirements

- Node.js (16+) and npm/yarn/pnpm
- Internet access to fetch currency data from jsDelivr

## Quick start

1. Install dependencies

```powershell
npm install
```

2. Run the dev server

```powershell
npm run dev
```

Open http://localhost:5173 in your browser (Vite's default). The port may differ if already in use.

## Project structure (key files)

- `index.html` - app root
- `src/main.jsx` - React entry that mounts `<App />`
- `src/App.jsx` - main app component (handles amount, from/to state, convert & swap)
- `src/components/inputBox.jsx` - reusable input component for amount + currency selector
- `src/components/index.js` - component barrel export
- `src/hooks/useCurrencyInfo.js` - custom hook that fetches currency rates JSON and returns a map of rates for the selected base currency
- `src/App.css`, `src/index.css` - styles (Tailwind)

## How it works (brief)

- `App` keeps these states: `amount`, `from`, `to`, `convertedAmount`.
- `useCurrencyInfo(from)` fetches rates for the `from` currency and returns an object where keys are currency codes and values are rates relative to the base currency.
- On form submit (Convert) the app computes `convertedAmount = amount * currencyInfo[to]` and displays it in the `To` input.

## Important implementation notes

- The project fetches rates from this URL pattern (see `useCurrencyInfo`):
  `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/{base}.json`

- The `InputBox` component accepts props:
  - `label`, `amount`, `onAmountChange`, `onCurrencyChange`, `currencyOptions`, `selectedCurrency`, `amountDisabled`, `currencyDisabled`.

### Input default/clearing behavior

To make the input show a default of `0`, clear when the user starts typing, and reset to `0` when the user clears the field, implement the following behavior in `inputBox.jsx`:

- Use controlled input value from `amount` prop. When `amount` is exactly `0`, you may render `""` in the input to make it appear empty while still representing the logical value `0` in state.
- On change, if the event value is empty string (`""`), call `onAmountChange(0)` so the parent keeps `0` as the logical default. Otherwise parse the number and call `onAmountChange(Number(value))`.

This ensures typing replaces the visible `0`, and leaving the field empty sets the logical value back to `0`.

## Troubleshooting

- If the currency dropdown stays stuck on `usd` or doesn't reflect the selected option, check prop name mismatches between parent and child. The `InputBox` prop must be `selectedCurrency` (camelCase) to match `App.jsx` where it's passed as `selectedCurrency={from}`.

- If fetching rates fails or returns unexpected data:
  - Confirm you have internet access and the CDN URL is reachable in the browser.
  - Check console/network tab for CORS or 404 errors.
  - Add error handling in `useCurrencyInfo` (e.g., check `res.ok` and add a `.catch()` to handle network failures).

## Suggested small improvements

- Add graceful error handling in `useCurrencyInfo` and show a UI message when rates cannot be loaded.
- Add form validation (e.g., non-negative amounts) and small unit tests for hook behavior.

## License

This project is a learning/demo project — adapt or copy as you like.
