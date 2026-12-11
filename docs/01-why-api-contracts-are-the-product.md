# 01 · Why API contracts are the product

## The argument

For a payments company selling to PSPs, platforms and merchants, the API is the **main user interface**. Product decisions show up there first:

| Product decision | Where the customer feels it |
|---|---|
| How merchants are onboarded | The merchant object, its statuses and what documents are requested |
| Which payment methods are offered | How enrolment works, and whether it's instant |
| How risk is managed | Suspension statuses, reasons and webhooks |
| How fast money moves | Settlement reports and reconciliation fields |
| How problems are handled | Error codes, retry behaviour and support load |

A strong contract makes an average feature feel great. A weak contract makes a great feature feel broken.

## Two customers, one contract

| | **PSP / platform** | **Direct merchant** |
|---|---|---|
| Who integrates | A payments engineering team | An e-commerce or product team |
| Scale | Thousands to millions of sub-merchants | One merchant, maybe several brands |
| What they fear most | Building something they'll have to rebuild; per-merchant manual work | A long integration; failed payments they can't explain |
| What wins them | Bulk onboarding by API, instant enrolment, webhooks for every state, consistent models across payment methods | Fast time to first payment, a clear sandbox, a hosted option, readable docs |
| Typical question | "Can I onboard a merchant and enable 10 payment methods with zero manual steps?" | "How long until my first live payment, and what happens when it fails?" |

**Design implication:** build the contract for the PSP's scale and the merchant's simplicity. A PSP needs the hierarchy (platform → merchant → payment method); a direct merchant should be able to ignore it.

## What they actually evaluate

When a PSP or merchant runs an RFP or a technical due diligence, these are the questions on the list.

### Integration effort
- How many endpoints do I need for my first payment?
- Is there one model across payment methods, or one integration per method?
- Are there SDKs, Postman collections and a sandbox that behaves like production?

### Reliability
- Are retries safe (idempotency)?
- Are webhooks signed, retried and replayable?
- What latency and uptime are committed?

### Operability
- Can I see every merchant's status, and the reason behind it, without emailing support?
- Can I suspend or re-enable a payment method per merchant?
- Do errors tell my team what to fix?

### Money
- Can I reconcile every payment, refund, fee and payout to my own IDs?
- How and when do disputes reach me?

### Change
- How do you version the API? How much notice before breaking changes?
- Will my integration keep working while you migrate your own systems?

## Scorecard

Use this to review your own API, or a provider's, before signing.

| Area | Question | Score 0–2 |
|---|---|---|
| Time to first payment | Can a developer make a sandbox payment in under a day? | |
| One model | Do all payment methods share one payment object and status model? | |
| Onboarding | Can merchants be created and verified fully by API? | |
| Enrolment | Is payment-method enrolment instant where the scheme allows it? | |
| Statuses | Is every object's lifecycle documented, small and stable? | |
| Webhooks | Is every state change an event, signed and retried? | |
| Idempotency | Do all writes accept an idempotency key? | |
| Errors | Does every error code have a documented next action? | |
| References | Can customers attach their own IDs to every object? | |
| Reconciliation | Can every money movement be traced to a payout? | |
| Versioning | Are breaking changes versioned, with a published deprecation policy? | |
| Sandbox | Can every success and failure path be simulated? | |

**18+:** enterprise-ready · **12–17:** workable with gaps · **under 12:** expect a long, expensive integration.
