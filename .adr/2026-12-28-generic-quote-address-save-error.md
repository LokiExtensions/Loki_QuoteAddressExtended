# Keep quote address storage details out of checkout errors

- Date: 2026-12-28
- Status: Accepted

## Context
Checkout can display the localized error from `QuoteAddressExtendedRepository::save()`. Storage diagnostics are useful when investigating a failed save, but they do not belong in the message shown to shoppers.

## Decision
Use a generic translated message for `CouldNotSaveException` and retain the original exception as its cause. This separates the shopper-facing message from the diagnostic details without changing the exception type.

## Consequences
- Shoppers see a generic error when extended quote address data cannot be saved.
- Server-side exception handlers can still inspect the original cause. No method signature or configuration changes are required.
