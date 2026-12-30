# Before / after

## Code comment

Before:
```ts
// If the order has no items we return early using the empty state
// so the summary is not rendered and the total is not calculated.
// This happens when the order was created from a quote.
```
After:
```ts
// Orders created from a quote have no items until the customer accepts it.
```
In Spanish:
```ts
// Los pedidos creados desde una cotización no tienen ítems hasta que el cliente la acepta.
```

## Jira comment (work done)

Before:
> Implemented a guard in useCheckoutForm, now disabling the submit handler before the request resolves, which fixes the duplicated orders caused by the double click...

After:
> Fixed: clicking "Pay" twice created two orders. Now it creates one. Ready for QA on the test build.

## Jira question to another team

Before:
> You need to update the orders service, and we will then change the web...

After:
> I tested the orders list filtered by store and it returns every store. The service ignores that filter today. How do we solve it: support the filter in the service, or filter in the web?

## PR description (no template)

> **Problem:** exported invoices sometimes show the previous day.
> **Change:**
> - Format dates in the store time zone instead of UTC.
> **How to test:** export an invoice created after 7 pm.
> **Ticket:** PROJ-123 (root cause there)

## PR review general comment

> 1. The migration drops a column that the current release still reads; split it in two releases.
> 2. The empty cart case has no test; please add one.
>
> Should fix:
> - Condense the generated comments to a short why.
>
> Minor suggestions (nits):
> - `o` -> `order` for readability (non-blocking).
