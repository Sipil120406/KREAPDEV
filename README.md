# KREAP Business OS

Preserves the previous KREAP storefront design, catalog and product photography, adding prototype workspaces for customer, staff and investor roles.

## Deploy
Upload all files to one GitHub repository and import it into Vercel as a static site (Framework Other, build command empty, output `./`).

## Prototype boundaries
- Login and records currently use browser localStorage; not secure authentication and not shared across devices.
- The QR shown is a demo order reference, not a payable QRIS. Real mobile banking/e-wallet payments require a merchant account, trusted backend, Midtrans/Xendit API credentials stored server-side, and verified webhooks.
- Accounting UI is a first-pass transaction summary, not a complete double-entry accounting cycle. Production requires ledger posting, trial balance, adjustments, formal statements, closing entries, reconciliation and audit trail.
- ROI/BEP indicators are indicative and need validated financial inputs.
- Investor page is a simulation only; it does not issue or sell shares. Actual securities activity needs appropriate legal and regulatory compliance.
- Run `supabase-schema.sql` in Supabase SQL Editor, then implement secure Auth, role provisioning, RLS policies, backend actions and payment functions before using real customer or financial data.
