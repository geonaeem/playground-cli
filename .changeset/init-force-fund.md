---
"playground-cli": patch
---

`dot init --force-fund` now sends an Alice-signed top-up to the logged-in account regardless of its current balance. Useful when the `free` slice is technically above `MIN_BALANCE` (1 PAS) but the account still can't make forward progress — e.g. reserved funds locked in a prior deploy. `ensureFunded` gains a `{ force: true }` option under the hood that skips the balance pre-check and sends the transfer unconditionally; the default call shape is unchanged.
