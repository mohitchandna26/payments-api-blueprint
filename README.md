# Payments API Blueprint

**A reference design for payment API contracts, covering every journey from merchant onboarding to settlement.**

**[Browse the live API reference →](https://mohitchandna26.github.io/payments-api-blueprint/)**

In payments, the API *is* the product. A PSP or merchant never sees your roadmap, your architecture or your team. They see your endpoints, your statuses, your webhooks and your error messages. If those are confusing, slow or inconsistent, nothing else you build matters.

This blueprint captures what good looks like, drawing on public patterns from leading payment APIs and on my own experience building onboarding and payment-method APIs for global PSPs and merchants. Everything is generic: no employer data, no internal names.

## What's inside

| Document | What it covers |
|---|---|
| [01 · Why API contracts are the product](docs/01-why-api-contracts-are-the-product.md) | Who evaluates your API (PSPs vs direct merchants), what they look for, and a scorecard |
| [02 · Ten design rules](docs/02-design-rules.md) | Status models, idempotency, webhooks, errors, versioning and more, each with the reasoning behind it |
| [03 · The journeys](docs/03-journeys.md) | Onboarding, enrolment, payments, recurring, one-click, refunds, disputes, settlement: flows, statuses and events |
| [openapi.yaml](openapi.yaml) | A sample OpenAPI 3.1 spec implementing the rules |

## The one-page version

1. **Design for two customers.** A PSP integrates once and runs thousands of merchants through you; a direct merchant integrates for itself. Both need the same contract, used at different scale.
2. **Keep the internal model rich and the external contract small.** Customers need 5 clear statuses, not 8 internal ones.
3. **Every state change is an event.** If a status can change, a signed webhook tells the customer.
4. **Retries must be safe.** Every write accepts an idempotency key.
5. **Errors tell people what to do next.** Every error code has an action.
6. **Let customers use their own IDs.** Every object carries the customer's reference, so they can reconcile without a lookup table.
7. **Separate the merchant from its payment methods.** A merchant can be active while one payment method is suspended.
8. **Never break a live integration.** Version changes explicitly, and give customers time and tools to move.
9. **The sandbox is part of the product.** Every journey and every failure can be tested before go-live.
10. **Speed is a feature.** Publish latency and uptime targets, and meet them.

## Why this matters for building great products

- **It's where strategy becomes real.** "Win enterprise PSPs" only happens if a PSP's engineers can integrate in weeks, not quarters.
- **It reduces cost to serve.** Clear statuses and actionable errors cut support tickets and manual operations.
- **It compounds.** A consistent contract lets every new payment method plug into the same model, so the tenth launch is faster than the first.

---

Maintained by [Mohit Chandna](https://www.linkedin.com/in/mohitchandna26/). Part of my [payments product playbook](https://github.com/mohitchandna26/payments-product-playbook). Industry examples are referenced from public documentation. Licensed under CC BY 4.0.
