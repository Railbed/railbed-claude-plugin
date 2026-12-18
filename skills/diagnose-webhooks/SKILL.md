---
name: diagnose-webhooks
description: Investigate Railbed webhook problems. List endpoints and delivery outcomes, explain HTTP codes, retries and signature failures, and prepare an endpoint change or test send for the person to confirm in Railbed. Use when deliveries fail, a receiver gets nothing, a signature does not match, or an endpoint must be added, edited or removed.
---

# Diagnose webhooks

Check the exact event names in `webhooks/events`. Invoice, subscription, refund and Discord access events require explicit selection. A paid event alone does not prove a Discord role was granted or a Telegram member joined. Check community access separately using the guide in `agents` at `community-access`.

## Look before anything else

1. `railbed_get_connection`: name the business and mode. Test endpoints receive only Test events and Live endpoints only Live events, so a missing webhook is often in the other mode.
2. `railbed_list_webhooks`: each endpoint's id, URL (query values redacted), events and whether it is enabled. Check `events` before concluding that an event went missing: an endpoint receives only the types it lists. An older one may list only `payment.paid` and `payment.failed`, and the invoice events (`invoice.issued`, `invoice.sent`, `invoice.viewed`, `invoice.partially_paid`, `invoice.paid`, `invoice.voided`) go only to an endpoint that names them, until its events are edited. A payment toward an invoice still sends its own `payment.*` events.
3. `railbed_list_webhook_deliveries` with the `endpoint_id`, optionally `status` `pending`, `delivered` or `failed`: event type, payment id, attempts, HTTP status and times. Deliveries carry no payload and no secret.

## Read the evidence honestly

- A 2xx means the receiver answered within 10 seconds. It does not prove the signature was checked, the order was fulfilled or money settled.
- A 4xx usually comes from the receiver's own checks: a signature mismatch (a re-serialized body, a secret with a trailing newline or space, or the secret from the other mode), an unknown event type rejected instead of acknowledged, or a sample event (`metadata.sample` is `"true"`, order `ord_sample`) the receiver tried to read back and got a 404 for. An endpoint that a tool added through the API is removed, not retried, once its receiver answers 410 Gone.
- A 3xx is a failure: redirects are not followed. Use the final address.
- For a 5xx or timeout, check the receiver and its dependencies. A fast 503 can indicate a temporary refusal. Confirm the cause in the receiver logs.
- Normal retries wait at least 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours and 12 hours after successive failures. For Live `payment.paid` on Ethereum, a 503 can add up to four minutes to each of the first two waits. Queue pickup can take longer. Verify each fresh signature and deduplicate by event ID.
- Test sends and resends are never retried.

Confirm the scheme with `railbed_docs_search` and `railbed_docs_read` (`webhooks`, `webhooks/signatures`, `webhooks/events`) and cite the URL: `Railbed-Signature: t=…,v1=…`, HMAC-SHA256 over `{t}.{raw body}` with the `whsec_…` secret, a five-minute tolerance on `t`, every `v1` compared in constant time. If the person's receiver code is open, read it against those points. Without code, give the checklist and a snippet in their language.

Compare the paid time, webhook attempts, receiver acceptance and actual fulfilment for the same payment. Report each time you can verify and mark missing steps unknown. A 2xx confirms acceptance only. If the receiver is slow, check whether it verifies the signature and durably saves the event and pending work together before acknowledging. Deduplicate events by event id and guard the grant by payment and order. Check existing grants before considering a resend.

## Prepare a change only when asked

Reading history never authorizes changing an endpoint or sending an event.

1. Get the exact receiver URL from the person: a public `https://` address with no username or password. Do not propose `localhost`, a private hostname or a tunnel address the person has not named; Live endpoints refuse non-public addresses. A tunnel for local work is a Test endpoint the person chooses.
2. Check `railbed_list_webhooks` for an existing endpoint with that address or purpose, and edit it rather than adding a duplicate. A business can have up to 10 endpoints per mode.
3. Save one `idempotency_key` for this change (1–100 visible ASCII characters, no spaces). Call `railbed_configure_webhook` with `action` `create`, `update` or `remove`, the `endpoint_id` for update and remove, and the `url`, `description` and `events` the person wants. Leave `events` out on create for the seven payment events; explicitly list every additional event the receiver handles. For a send, call `railbed_test_webhook` with the `endpoint_id` and an `event`: `ping` by default; a Live endpoint accepts only `ping`, for Test use a supported sample event from the tool's current schema.
4. Give the person the returned confirmation URL and say the change is pending. It can be confirmed for 15 minutes. Webhooks send payment, customer and invoice data to the confirmed address, and editing an address moves pending retries to it. Never confirm on their behalf.
5. After they confirm, call `railbed_get_operation` with the `operation_id`. Report success only when `state` is `completed`. `canceled`, `expired` and `failed` mean what they say. `unknown` means the change may have happened: ask the person to look in Developers before proposing anything else, and never retry with a new key.
6. Repeat an interrupted call with the same key and the same arguments; it returns the same proposal.

A test send to a Test endpoint is a real external HTTP request to the person's server. Signing secrets are never returned; the person reads or rolls them in Railbed Developers.

## Close

State what was observed, what was changed and confirmed, and what remains unverified, such as whether the receiver verified the signature or the person's system fulfilled.
