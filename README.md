# Tabby POS Terminal — Interactive Prototype

A single-file HTML prototype of a **Tabby-branded POS terminal** with built-in BNPL scenarios — cashier-facing app on the left, customer-facing payment terminal on the right, synced state between them.

**Live demo →** [https://evgenymuravev-netizen.github.io/tabby-pos-prototype/](https://evgenymuravev-netizen.github.io/tabby-pos-prototype/)

## Scenarios

Five clickable end-to-end flows (no "Next" button required — every step has a click target or auto-advances):

| Scenario | What it shows |
|---|---|
| **Card payment + Refund** | Plain card sale, AED 590.47, with the receipt-method picker and a follow-up refund flow |
| **BNPL — Limited Time Offer** | Cashier enables Tabby; customer scans the QR on the terminal, picks a 4-payment plan |
| **BNPL — Subvention (0%)** | Big-ticket AED 30,000; merchant pays the financing so the customer sees 0% over 10 months |
| **BNPL — Declined → Pay in full** | Customer hits Tabby limit, terminal falls back to card payment without restarting the sale |
| **Refund** | History → BNPL transaction → POS PIN → AED 100 partial refund → customer taps card |

## How to drive it

- Click any scenario chip in the top bar
- Click the screens directly (keypad, toggles, QR, plan rows, status buttons) — they advance the flow
- Or use **Space / →** to step, **R** to reset, **T** to run all scenarios as tests
- `?test=1` URL parameter auto-runs the test suite on page load

## Built with

Pure HTML + CSS + vanilla JS — no build, no dependencies, ~94KB single file. Google Fonts for Inter / Inter Tight. Tabby brand colors and typography throughout.

Animations include: NFC contactless waves, SVG stroke-draw checkmarks, number-pop transitions, plan-row stagger, QR shimmer, Bluetooth-paired connector flow, and `prefers-reduced-motion` respect.

## Source design

Reverse-engineered from a Figma exploration of the Tabby POS terminal. The customer-facing terminal mirrors the cashier app's intent (charge / refund / Tabby mode) while keeping the customer's BNPL plan choice private from the merchant.
