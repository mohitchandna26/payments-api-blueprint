# 02 · Ten design rules

Each rule comes with the **reason** behind it and an **industry example** from public documentation. The examples show the pattern is proven; they're not an endorsement of any one provider.

---

## 1. Keep the internal model rich and the external contract small

**Rule:** Internally you may track many states (screening, manual review, provisioning, retry). Expose only the few states a customer can act on.

**Why:** Every status you publish is a promise. Each one needs docs, webhooks and customer code to handle it. If you expose internal steps, every internal change becomes a breaking change for your customers.

**Example:** a merchant may pass through 8 internal states but expose 5 external ones:

| External status | Meaning for the customer | Internal states behind it |
|---|---|---|
| `pending` | We're reviewing; nothing for you to do | received, screening, manual review |
| `action_required` | We need something from you | awaiting documents |
| `active` | Can process | active |
| `suspended` | Temporarily blocked; see `status_reason` | risk hold, compliance hold |
| `closed` | Permanently ended | closed |

**Industry pattern:** Stripe's PaymentIntent uses a small, published set of statuses (`requires_payment_method`, `requires_action`, `processing`, `succeeded`, `canceled` and a few others) that work the same way across payment methods.

---

## 2. Every status change is an event

**Rule:** If a field can change without the customer calling you, send a webhook.

**Why:** Polling is slow, expensive and hides problems. PSPs running thousands of merchants can't poll each one.

**Design:**
- Event names are `object.change`, e.g. `merchant.status_changed`, `payment.succeeded`
- Events carry an `id`, the `created` time, the object type and the object's current state
- Delivery is **at least once**, so customers must dedupe by event `id`
- Order isn't guaranteed, so include a version or timestamp customers can compare
- Retry with exponential backoff, and let customers **replay** missed events

**Industry pattern:** Adyen signs webhooks with an HMAC key that the merchant validates on receipt.

---

## 3. All writes are idempotent

**Rule:** Every `POST` accepts an `Idempotency-Key` header. Same key and same body give the same result, without doing the work twice.

**Why:** Networks fail. Without idempotency, a timeout on "create payment" means the customer either retries and risks charging twice, or doesn't retry and risks losing the sale.

**Design:** keys are client-generated UUIDs, kept for at least 24 hours. If the same key arrives with a different body, return an error rather than guessing.

**Industry pattern:** Stripe and Adyen both support idempotency keys on write requests. Adyen recommends a random UUID per request. Stripe's v1 API keeps keys for at least 24 hours.

---

## 4. Errors tell people what to do next

**Rule:** Every error has a stable `code`, a human `message`, a `next_action` and a link to docs.

**Why:** Every unclear error becomes a support ticket. Clear errors let the customer's own team fix the issue, which lowers your cost to serve.

```json
{
  "type": "https://docs.example.com/errors/merchant_country_not_supported",
  "code": "merchant_country_not_supported",
  "message": "Payment method 'wallet_x' is not available for merchants registered in this country.",
  "next_action": "Choose a different payment method, or contact support to request coverage.",
  "request_id": "req_8f2c"
}
```

**Industry pattern:** the RFC 9457 "Problem Details" standard gives a common shape for HTTP API errors.

---

## 5. Let customers use their own IDs

**Rule:** Every object accepts an `external_reference` set by the customer, and every event and report echoes it back.

**Why:** PSPs and merchants reconcile against their own systems. Making them keep a mapping table of your IDs to theirs adds work and causes errors.

---

## 6. Separate the merchant from its payment methods

**Rule:** The merchant has a status. Each **enrolment** (merchant × payment method) has its own status.

**Why:** Real life is partial. A merchant can be fully active while one payment method is pending scheme approval, or suspended because a bank account was closed. One combined status forces you to either block everything or hide the problem.

**Design:** `merchant.status = active`, with `enrolments[wallet_x].status = suspended` and `status_reason = "settlement_account_closed"`.

**Industry pattern:** Stripe Connect tracks verification `requirements` (`currently_due`, `eventually_due`, `past_due`) on the account, separate from what the account is enabled to do.

---

## 7. Model the platform hierarchy, but let simple customers ignore it

**Rule:** Support `platform → merchant → enrolment`. A direct merchant is just a platform of one.

**Why:** PSPs need to control which payment methods their merchants may use, and to act in bulk. Direct merchants shouldn't pay a complexity tax for that.

**Design:** a platform-level `allowed_payment_methods` list. Enrolment requests outside it are rejected with a clear error.

---

## 8. Never break a live integration

**Rule:** Additive changes (new fields, new optional parameters, new event types) are not breaking. Everything else needs a new version.

**Why:** For a PSP, re-integrating means re-certifying, testing and releasing across its own customers. One breaking change can cost a quarter of their roadmap.

**Design:** pin each customer to a version and let them upgrade per request with a header. Publish a deprecation policy with a minimum notice period (e.g. 12 months). When you migrate your own back end, the public contract must not change: old and new systems must return identical statuses.

**Industry pattern:** Stripe versions its API and lets integrations pin a version with the `Stripe-Version` header.

---

## 9. The sandbox is part of the product

**Rule:** Every journey and every failure can be simulated: declines, timeouts, pending scheme approval, disputes, refunds after settlement.

**Why:** A PSP's go-live decision is made in the sandbox. If they can't test the unhappy paths, they find them in production, with real money.

**Design:** magic values (e.g. amount `1.33` triggers a decline), a "simulate event" endpoint, and test scenarios for every journey in [03 · The journeys](03-journeys.md).

---

## 10. Speed and uptime are features

**Rule:** Publish latency and availability targets for the main endpoints, and track them as product metrics.

**Why:** For PSPs onboarding merchants in bulk, throughput decides whether onboarding runs in minutes or overnight. For merchants, checkout latency directly affects conversion.

**Design:** e.g. p50 under 500 ms and p99 under 2 s for create-payment; a public status page; rate limits documented per endpoint, with `Retry-After` headers.
