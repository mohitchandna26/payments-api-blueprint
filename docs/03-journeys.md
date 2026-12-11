# 03 · The journeys

Each journey lists the **flow**, the **objects and statuses**, the **events**, and **what PSPs and direct merchants care about**. The endpoints match the sample [openapi.yaml](../openapi.yaml).

1. [Merchant onboarding](#1-merchant-onboarding)
2. [Payment method enrolment](#2-payment-method-enrolment)
3. [One-off payment: redirect, QR, app](#3-one-off-payment)
4. [Recurring payments](#4-recurring-payments)
5. [One-click / stored credentials](#5-one-click--stored-credentials)
6. [Refunds](#6-refunds)
7. [Disputes](#7-disputes)
8. [Settlement & reconciliation](#8-settlement--reconciliation)

---

## 1. Merchant onboarding

```mermaid
sequenceDiagram
  participant C as PSP / Merchant
  participant API as Payments API
  participant R as Risk & compliance
  C->>API: POST /merchants (company data, external_reference)
  API-->>C: 201 merchant (status: pending)
  API->>R: Screening & KYB checks
  alt documents needed
    API-->>C: webhook merchant.status_changed (action_required, requirements[])
    C->>API: POST /merchants/{id}/documents
  end
  R-->>API: Approved
  API-->>C: webhook merchant.status_changed (active)
```

**Statuses:** `pending` → `action_required` → `active` · `suspended` · `closed`

**Key fields:** `external_reference`, `status`, `status_reason`, `requirements[]` (what's missing, and by when)

| PSP cares about | Direct merchant cares about |
|---|---|
| Bulk creation with no manual steps; clear reasons for every rejection | Knowing what's missing and how long approval takes |

---

## 2. Payment method enrolment

```mermaid
sequenceDiagram
  participant C as PSP / Merchant
  participant API as Payments API
  participant S as Scheme
  C->>API: POST /merchants/{id}/enrolments (payment_method)
  alt scheme allows instant activation
    API-->>C: 201 enrolment (status: active)
  else scheme approval needed
    API-->>C: 201 enrolment (status: pending)
    API->>S: Register merchant
    S-->>API: Approved
    API-->>C: webhook enrolment.status_changed (active)
  end
```

**Statuses:** `pending` → `active` · `rejected` · `suspended` · `closed`

**Rules:** enrolment is checked against the platform's `allowed_payment_methods`, and a merchant must be `active` before an enrolment can go `active`.

| PSP cares about | Direct merchant cares about |
|---|---|
| Instant enrolment for as many methods as possible; per-method suspension (e.g. when a settlement account is closed) | "Can I switch on this method today?" |

---

## 3. One-off payment

One payment object for every method. The difference between redirect, QR and app flows lives in a single `next_action` field.

```mermaid
sequenceDiagram
  participant S as Shopper
  participant C as Merchant checkout
  participant API as Payments API
  participant M as Payment method
  C->>API: POST /payments (amount, method, return_url, Idempotency-Key)
  API-->>C: 201 payment (status: requires_action, next_action)
  C->>S: Redirect / show QR / open app
  S->>M: Authenticates & approves
  M-->>API: Result
  API-->>C: webhook payment.succeeded
  S->>C: Returns to return_url
  C->>API: GET /payments/{id} (confirm final status)
```

**Statuses:** `requires_action` → `processing` → `succeeded` · `failed` · `canceled` · `expired`

**`next_action` types:** `redirect` (with `url`), `display_qr` (with `qr_data` and `expires_at`), `open_app` (with `app_url`)

**Rule:** never trust the shopper's return to `return_url` as proof of payment. The webhook, or a `GET`, is the source of truth.

**Industry pattern:** Adyen returns a `resultCode` (e.g. `RedirectShopper`) with an `action` object that tells the integration where to send the shopper.

| PSP cares about | Direct merchant cares about |
|---|---|
| One integration for all methods; no per-method code | Conversion: fast pages, mobile app switching, clear failure messages |

---

## 4. Recurring payments

```mermaid
sequenceDiagram
  participant C as Merchant
  participant API as Payments API
  participant S as Shopper
  C->>API: POST /mandates (method, shopper, terms)
  API-->>C: mandate (status: pending, next_action)
  S->>API: Approves mandate in bank or wallet app
  API-->>C: webhook mandate.status_changed (active)
  loop each billing cycle
    C->>API: POST /payments (mandate_id, amount, Idempotency-Key)
    API-->>C: payment (status: processing → succeeded / failed)
  end
  S-->>API: Cancels in bank app
  API-->>C: webhook mandate.status_changed (revoked)
```

**Mandate statuses:** `pending` → `active` · `revoked` · `expired` · `failed`

**Rule:** a revoked mandate must reach the merchant as an event, because shoppers often cancel in their bank app, not on the merchant's site.

---

## 5. One-click / stored credentials

- First payment with `store_credentials: true` returns a `payment_token`
- Later payments use `payment_token` with `shopper_present: true` (one-click) or `false` (merchant-initiated)
- Tokens carry their own status (`active`, `expired`, `revoked`) and a `token.updated` event

**Rule:** separate shopper-present from merchant-initiated payments in the contract. Schemes, risk rules and strong customer authentication treat them differently.

---

## 6. Refunds

```mermaid
sequenceDiagram
  participant C as PSP / Merchant
  participant API as Payments API
  C->>API: POST /payments/{id}/refunds (amount, Idempotency-Key)
  API-->>C: refund (status: pending)
  API-->>C: webhook refund.succeeded / refund.failed
```

**Statuses:** `pending` → `succeeded` · `failed`

**Rules:**
- Partial refunds are allowed; the total can't exceed the captured amount
- If the method has no native refund, the API still accepts the refund and handles it another way (e.g. a bank transfer). The `refund_method` field shows which route was used
- Refund failures include a `next_action` (e.g. "shopper bank account closed: collect new details")

---

## 7. Disputes

```mermaid
sequenceDiagram
  participant M as Payment method / scheme
  participant API as Payments API
  participant C as PSP / Merchant
  M-->>API: Dispute raised
  API-->>C: webhook dispute.created (amount, reason, respond_by)
  C->>API: POST /disputes/{id}/evidence
  M-->>API: Decision
  API-->>C: webhook dispute.closed (won / lost)
```

**Statuses:** `needs_response` → `under_review` → `won` · `lost` · `accepted`

**Rules:** every dispute carries `respond_by` and `liability` (who carries the loss). Alerts must arrive within an hour of the scheme notice, not in a monthly file.

**Industry pattern:** Stripe's dispute object uses a similar status flow (`needs_response`, `under_review`, `won`, `lost`).

---

## 8. Settlement & reconciliation

- `GET /payouts` lists money sent to the merchant or PSP, with `status` (`scheduled`, `paid`, `failed`)
- `GET /payouts/{id}/transactions` lists every payment, refund, dispute and fee in that payout, each with its `external_reference`
- Daily reports are available by API and as files, in the same format

**Rule:** every money movement traces to exactly one payout. If a customer can't reconcile, they can't trust you with more volume.

| PSP cares about | Direct merchant cares about |
|---|---|
| Per-sub-merchant breakdowns, fees and FX shown separately | "Did all of yesterday's sales arrive?" |

---

## Sandbox scenarios (every journey)

| Journey | Must be testable |
|---|---|
| Onboarding | Approved · action required · rejected |
| Enrolment | Instant · pending then active · rejected · suspended |
| Payment | Success · decline · timeout · expired QR · shopper abandons |
| Recurring | Mandate approved · revoked · charge fails |
| Refund | Full · partial · failed |
| Dispute | Raised · won · lost |
| Settlement | Payout paid · payout failed |
