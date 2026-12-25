# Changelog

## 1.12.0 — 2026-12-25

- New skill, `run-online-store`: set up and run a Railbed Commerce store with the merchant. Read the store, its products and orders, then prepare products, delivery, tax, discounts, pages, the look, a Shopify import, tracking numbers and opening for the person to confirm in Railbed. Commerce isn't open to every business yet.
- Needs server 1.20.0 for the store tools. Everything else works as before.

## 1.11.1 — 2026-12-18

- Trace one purchase in the connected project before recommending a Railbed integration. Cite the existing files and plan Test coverage without reading private data.

## 1.11.0 — 2026-12-18

- Compare checkout conversion by segment, inspect event timelines and suggest a measured website or app experiment.

## 1.10.2 — 2026-12-18

- Use provider-specific checkout sessions for dedicated buttons. Match current offers by ID and preserve restrictions across attempts.
- Check late payments, refund recovery and webhook retry timing. Distinguish REST simulation outcomes from the four supported by MCP.

## 1.10.1 — 2026-12-17

- Separate a paid payment, webhook acceptance and actual fulfilment. Check the exact attempt before advising a retry.
- Save verified events and their work together. Prevent duplicate grants and investigate delayed deliveries using timestamps.

## 1.10.0 — 2026-12-14

- Request read-only tracking links for individual payments on demand with Railbed MCP 1.18.0. Keep payout details private.
- Guide paid Discord and Telegram setup, check membership separately and explain what Test actually changes.
- Set checkout appearance and the widget opening screen. Include public customer pictures when integrating the API.
- Follow the current provider instructions, distinguish payment links from invoices and defer wallet setup until Live.

## 1.9.0 — 2026-12-10

- New skill, `refund-payments`: read a business's refunds (`railbed_list_refunds`, `railbed_get_refund`; a payment's `amount_refunded` and `refunded`) and prepare a refund of a paid payment with `railbed_create_refund` for the person to confirm in Railbed. The skill says what a Railbed refund is: money the business sends from its own wallet, with Railbed asking the buyer where to send it and checking it arrived, or a refund made another way recorded and never verified. Sending, a new address, asking again and cancelling stay on the refund's page.
- The skills, README and SECURITY.md no longer say the tools can't refund: they can prepare a refund, never send one. The integration skill teaches `POST /v1/refunds`, `refunds:write`, `amount_refunded` and the `refund.*` webhooks, and lists every create that honors `Idempotency-Key`.
- The fee setting is named as Railbed shows it now: Settings → Customize Fee Structure (the reviewer's check is "Fee structure").
- The integration skill names Cash App's button by its current id, `cashappusdc` (Railbed's own Cash App replaced `cashapp` on 2026-12-10).
- Needs server 1.17.0 for the refund tools; everything else works as before.

## 1.8.2 — 2026-12-08

- Who pays the fees, corrected: Railbed's own checkout keeps showing the merchant's price, `amount`, even when the buyer pays a share of the fees; the card provider asks for `amount_total` at the payment step. The integration skill now says to show `amount` before sending the buyer to Railbed (never raise the shown price), and the reviewer flags an app that shows `amount_total` there. 1.8.1 said to show `amount_total`; checking and fulfilling on `amount`, and adding no surcharge, are unchanged.

## 1.8.1 — 2026-12-08

- Who pays the fees: the integration skill teaches `processing_fee_share` on a checkout session and `amount_total` (`amount` plus `processing_fee`) on the session, the payment and each webhook's payment. Show the buyer `amount_total`; keep checking and fulfilling on `amount`, the price. The reviewer flags an app that shows the price as the total when a fee applies, compares `amount_total` with the order, or adds its own surcharge.
- Server 1.16.0 returns `processing_fee` and `amount_total` on `railbed_get_payment`; no new tools.

## 1.8.0 — 2026-12-05

- New skill, `improve-conversion`: read the business's customer journeys to see where Live buyers drop off (Viewed, Started, Went to a provider, Paid), where unpaid buyers stopped, and what converts by item, source, country, device and way to pay, open one buyer's visits and steps, and suggest changes grounded in those figures. It only reads.
- Needs server 1.15.0 for `railbed_list_customer_journeys` and `railbed_get_customer_journey`; everything else works as before.

## 1.7.1 — 2026-12-02

- A buyer the business already named isn't asked for their email again: the integration skill and the reviewer teach sending the signed-in user's email from the server's own record (`customer_email`, with `customer.name` when the checkout asks for a name) when the server creates a checkout session. Railbed's page then opens on the ways to pay, showing "Paying as …", on the hosted page, in `Railbed.open` and in an embed opened with `session="pay_…"`, and an own-UI button goes straight to its provider with the email set. Taking that email from the browser, or relying on the embed's `email` attribute to skip the step, is a finding.
- The test skill says such a session starts by itself when its page opens, so opening it is enough before a simulation.
- No new tools; works with the same server as 1.7.0.

## 1.7.0 — 2026-12-01

- Own buttons for each way to pay: the integration skill and the reviewer teach a separate Cash App, PayPal, Venmo, Apple Pay or Crypto button in the merchant's own checkout screen. Each button is the started session's provider found by `id` (Apple Pay falls back to `stripe` or `topper` under the dedicated route's minimum), Crypto opens the session's new `crypto_url`, a missing provider hides its button and a fallback stays.
- Claude can read the business's card providers and what a buyer would be offered for an amount with `railbed_list_payment_methods`.
- Needs server 1.14.0 for `railbed_list_payment_methods`; everything else works as before.

## 1.6.0 — 2026-11-23

- New skill, `manage-subscriptions`: answer who is subscribed, past due or in a trial and what recurring revenue and churn look like (kept per currency), and prepare subscribing a customer to a plan, cancelling now or at the end of the paid time, pausing, resuming or keeping a subscription, for you to confirm in Railbed. Each period is an invoice the customer pays themselves; Claude never describes it as an automatic charge.
- Needs server 1.11.0 for the subscription tools; everything else works with 1.9.0.

## 1.5.1 — 2026-11-20

- The plugin holds configuration and instructions only: the validation script moved out of this repository, and Railbed runs it before each release. The unused SVG copy of the logo is gone; the icon is the PNG.
- The review agent reads the `review-integration` skill when it starts, instead of naming it in its frontmatter. It reviews the same way.
- Needs server 1.9.0, as before.

## 1.5.0 — 2026-11-20

- New skill, `invoice-customers`: invoice a customer for one amount or several lines, share the invoice's page or email it with its PDF, send a reminder, void it, and answer what is unpaid, overdue or paid. Claude says "invoice" throughout, as Railbed does.
- `prepare-railbed-changes` now covers reusable checkouts (pages, pricing tables and widgets, with every option the tool takes) and canceling an unpaid one-off link, and sends billing to the invoice skill.
- The integration and review skills cover the invoices API (`POST /v1/invoices`, which honors `Idempotency-Key` like checkout sessions), invoice webhook events, which reach only an endpoint that names them, changing an endpoint's events with `PATCH /v1/webhook_endpoints/:id`, and paying another saved wallet with `payout_wallet_id` from `GET /v1/payout_wallets`.
- The webhook skill explains a missing invoice event, sample invoice events and an endpoint removed after answering 410 Gone.
- The integration skill treats the example integrations at checkouts.md as reference code, and runs Railbed's command-line tool at a pinned version (`npx checkouts.md@0.2.0`) only after saying what it does.
- The README says what the plugin reads, fetches and may run, lists example requests for invoicing, and has a troubleshooting table.
- Needs server 1.9.0, as before.

## 1.4.0 — 2026-11-18

- Invoices: Claude can list and read invoices (`railbed_list_invoices`, `railbed_get_invoice`) and prepare an invoice with line items, discount, tax, a due date, part payments and reminders, or emailing or voiding one, for you to confirm in Railbed (`railbed_create_invoice`, `railbed_send_invoice`, `railbed_void_invoice`).
- Payments read by Claude carry the invoice they're toward (`invoice_id`) and any `tip`.
- An invoice needs a customer's name and email only to be emailed; one shared by its link can go without them. Invoices also take the card providers they offer and the page the payer lands on after paying.
- Needs server 1.9.0.
- The README asks for an invoice where it used to ask for a payment link, and names server 1.9.0 as the version it needs.

## 1.3.1 — 2026-11-17

- The author, publisher and copyright name Railbed, LLC, the company behind Railbed. Nothing else changed.

## 1.3.0 — 2026-11-17

- The integration skill starts from the tested recipe for the project's stack and the playbook at checkouts.md, instead of a blank page, and ends with the Test proof.
- Keys without pasting: where it can run commands, Claude gets the app's secret key and webhook signing secret with `npx checkouts.md login` and `npx checkouts.md webhook`, after one approval in the person's browser.
- The webhook skill no longer carries a dated note about older endpoints; it says to check an endpoint's `events`.
- Server 1.7.0 ranks documentation search by the question's words, describes every tool parameter and points integration work at the docs tools and recipes in its instructions.

## 1.2.0 — 2026-11-07

- Payment links can be paid for 1 to 365 days (7 by default) and can choose their card providers with `routing`; left out, the payer chooses from every provider the business offers.
- Prices can also be in Indian rupees (`INR`) and Swedish kronor (`SEK`).
- The payments skill reports what reached the wallet in US dollars, whatever the coin (`merchant_received_usd`, and `received_usd` in period totals).
- The integration skill points Claude at the OpenAPI document for exact `/v1` schemas.
- Needs server 1.5.0.

## 1.1.0 — 2026-10-30

- The integration skill covers embedded checkout for signed-in users: the embed asks the merchant's server for a session at Continue, and the server makes it from a saved checkout with `POST /v1/checkout_sessions`. It points Claude at the existing-app guide.
- Server 1.3.0 returns each checkout's `slug`, the value that request takes as `checkout`.

## 1.0.2 — 2026-10-26

- The `ground-rules` skill is gone, so it no longer shows in the `/` menu. Railbed's server already gives Claude those instructions when it connects, and each task skill carries the detail for its job.

## 1.0.1 — 2026-10-23

- The README no longer embeds the logo; the directory shows the plugin's icon.
- The Test checkout skill and README say that Claude asks before each simulated payment, now that the server marks `railbed_simulate_payment` as changing data.

## 1.0.0 — 2026-10-23

- First release, built for Claude Code, Cowork and claude.ai chat.
- Connects to Railbed's hosted MCP server at `https://mcp.railbed.io/mcp` (server 1.2.0 or later) with OAuth sign-in.
- Skills for the ground rules, connecting an account, building an integration, reviewing one, testing checkout in Test mode, inspecting payments, diagnosing webhooks and preparing browser-confirmed changes.
- A read-only integration reviewer agent that can read code and Railbed's public docs and nothing else.
