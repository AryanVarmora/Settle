# Settle

A small player-wallet and payments-webhook service, built to explore how money-movement
systems stay correct under retries, races, and out-of-order events.

> **Status: in active development.** This README describes the intended design.
> Items are marked ✅ built / 🚧 in progress / ⬜ planned so the document stays honest
> as the code catches up.

## Why this exists

Payments systems fail in ways ordinary CRUD apps don't: the same webhook arrives twice,
two withdrawals race for the same balance, a "successful" bank payment bounces days later.
Settle is a focused implementation of the patterns that handle those cases correctly —
idempotency, pessimistic locking, and an append-only double-entry ledger.

## What it does

- Accepts checkout requests (deposits and withdrawals) for player wallets
- Receives and verifies signed webhooks, then updates balances
- Tracks funds across `available` and `held` buckets through a withdrawal's lifecycle
- Records every movement in a double-entry ledger where balances are derived, not stored

## Core design decisions

**Money is stored in integer cents, never floats.** Floating-point arithmetic can't
represent currency exactly (`0.1 + 0.2 != 0.3`), so every amount is an integer number of
cents. Conversion to and from dollars happens only at the boundary.

**Webhook signatures are verified against the raw request bytes.** Re-serializing a parsed
JSON body can change bytes (key order, whitespace, encoding), which breaks the signature.
Verification uses HMAC-SHA256 over the raw payload with a timing-safe comparison and a
timestamp tolerance window to reject replays.

**Event processing is idempotent, enforced by the database.** Each event carries a unique
`event_id`. Rather than "check if seen, then insert" (which races), the `event_id` has a
unique constraint and the duplicate insert is rejected — the database is the source of truth
for what's already been processed.

**Wallet mutations are row-locked.** Concurrent withdrawals against the same balance are
serialized with a row-level lock so two requests can't both read the same balance and
overspend it.

**Balances are a sum over an append-only ledger, not a mutable column.** Every economic
event writes balanced double-entry lines that sum to zero. A balance is computed by summing
entries, which means a bug can be detected (the books won't balance) and corrected (with a
compensating entry) rather than silently corrupting a stored number.

## Roadmap

- ⬜ Checkout creation with idempotency key
- ⬜ Signed webhook verification (valid / tampered / stale / malformed)
- ⬜ Idempotent event processing
- ⬜ Wallet with available/held buckets and row-level locking
- ⬜ Double-entry ledger with a balance-verification task
- ⬜ Checkout state machine (pending → succeeded / failed / returned …)
- ⬜ Test suite: signature, idempotency, concurrency race, ledger invariant

## Tech stack

- Ruby [+ Rails API-only]  ← _update once the stack is locked_
- [database]
- [test framework]

## Running locally

_To be added once the service runs._

## Notes

This is a learning project focused on correctness patterns in payments infrastructure, not a
production system.
