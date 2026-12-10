# ZedProcure

**Procurement, escrow and accounting for Zambian organisations, with MTN,
Airtel and Zamtel mobile-money payments built in.** A multi-tenant SaaS that
covers the full buying cycle: supplier onboarding and verification, bids and
awards, orders, escrow-held payments, double-entry accounting and digital
signatures.

[![CI](https://github.com/JamieWamz/zedprocure/actions/workflows/ci.yml/badge.svg)](https://github.com/JamieWamz/zedprocure/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-24%20%2B%20Express-339933)
![React](https://img.shields.io/badge/React-18%20%2B%20Ant%20Design-61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791)

---

## What it does

| Area | Implemented |
| --- | --- |
| **Procurement** | Bid wizard (requirements, BoQ, invitees, deadline, visibility), public noticeboard, invite-only bids restricted to verified suppliers, evaluation, award and order lifecycle |
| **Supplier compliance** | Self-registration with document tracking (PACRA, ZRA TPIN, tax clearance, business licence, director ID, bank reference) and admin verification |
| **Escrow** | Explicit collect → hold → dispute → release / refund / failure states. Buyer funds are held until fulfilment is confirmed |
| **Payments** | MTN MoMo and Airtel Money collection and disbursement, Zamtel Kwacha collection, and webhook-based bank transfer behind one payment layer |
| **Accounting** | Double-entry ledger with chart of accounts, trial balance, income statement, balance sheet, cash flow, and AR/AP invoicing with aging and PDF/CSV export |
| **Trust** | Paperless signatures on orders and invoices (signer, consent text, SHA-256 hash, timestamp, IP, user agent) plus a full audit log |
| **Portals** | Customer, Supplier, Business Admin and System Admin, responsive down to 320 px screens |

## Engineering highlights

- **Payment state machine.** STK-push style prompts with 4-second polling,
  provider callbacks on `/api/webhooks/{mtn,airtel,bank}`, and a reconciliation
  worker that re-checks transactions still pending after five minutes.
  Disbursement to suppliers runs asynchronously, only after release. All
  provider calls and secrets stay server-side.
- **Money correctness.** Escrow funding and release run in database transactions
  with row-level locks. Journal entries are immutable. Redis-backed locks fall
  back to PostgreSQL advisory locks.
- **Identity safety across account types.** Emails are normalised and checked
  across platform, organisation and supplier tables under transaction-scoped
  advisory locks. Ambiguous legacy identities fail closed on login, password
  reset and wallet lookup.
- **Security.** httpOnly SameSite cookie auth (no tokens in `localStorage`),
  login throttling, strict CORS, MIME and extension upload validation with random
  filenames, and enforcement of one active seat per admin role.
- **Delivery.** GitHub Actions CI/CD, Docker images for backend and frontend,
  Nginx, and a Render blueprint for one-click deployment.

## Architecture

```text
React SPA (4 portals) ──HTTPS, httpOnly cookies──▶ Express API
                                                   ├─ auth · bids · orders · invoices · ledger · signatures
                                                   └─ payment + escrow state machine
                                                        MTN · Airtel · Zamtel · Bank
                                                   ▼
                                PostgreSQL 15 + Redis-compatible lock store
```

## Run it locally

```bash
git clone https://github.com/JamieWamz/zedprocure.git && cd zedprocure
cp .env.example .env      # fill in database and auth values
docker compose up --build # frontend http://localhost · API http://localhost:4000
```

Manual setup, environment variables, API reference, branching strategy and
Render deployment are in the [technical reference](docs/REFERENCE.md).

## Status

Mobile-money and bank integrations are implemented and ready to activate, but
each provider needs merchant credentials before it can process live money. See
[docs/PAYMENT_INTEGRATION.md](docs/PAYMENT_INTEGRATION.md).

## Documentation

- [Technical reference](docs/REFERENCE.md)
- [Payment integration guide](docs/PAYMENT_INTEGRATION.md)
- [Relational database design](docs/RELATIONAL_DATABASE_COMPLIANCE.md)
- [Branching strategy](docs/BRANCHING_STRATEGY.md) · [Engineering history](docs/ENGINEERING_HISTORY.md)

## Author

Built by **Mundia Wamuyuwa**, a software engineer in Kitwe, Zambia. Open to
contract work integrating mobile money, escrow and accounting into African
fintech and procurement products.
Contact: [wamuyuwamundia@gmail.com](mailto:wamuyuwamundia@gmail.com)

## License

Internal use. Copyright 2026 Mundia Wamuyuwa. All rights reserved.
