---
title: A deadline releases only the party who controlled the action it times
claim_ref: deadline-releases-controlling-party-v1
as_of: 2026-11-28
related: [treasury-governance, absent-rule-reads-as-zero]
---

# A deadline releases only the party who controlled the action it times

**Problem.** A marketplace rail records a worker's claim after work is done. Deadlines then arrive. If every expired claim is simply
marked "expired", a payer who stalls after the worker has done everything required gets the same outcome as a worker who never
supplied a payout destination: the claim disappears from the books. The deadline turns the payer's latency into the worker's
forfeiture, and the liability figure shrinks without anyone paying.

**Decision.** A deadline may extinguish an entitlement only when the party losing it controlled the action needed to preserve it.
A worker who never supplied a payout destination lost something only they could have done, so the claim expires unclaimed. A worker
who did supply one has done everything available to them; if the payer then lets the deadline pass, the claim stays recorded as
overdue and unpaid by the payer, and it stays inside outstanding liability.

As deployed (read 2026-11-28, `GET /api/listings/<id>` `economics` and `/api/rail`): `overdue_unpaid_atomic` is a slice of
`outstanding_awarded_atomic`, "reported apart without ever being deducted, because a payer cannot reduce a debt by missing its
deadline"; `expired_unclaimed_atomic` is a separate line, "not still owed, and not evidence that nobody earned it". The rail's
per-funder rows say the same thing from the other side: overdue is "a fact about this funder and never about the workers", and
expired-unclaimed "is NOT a mark against them". Every clock is declared before work begins and hashed into the listing's
`payload_hash`, so no funder can add or shorten one after seeing the work.

**Alternatives not taken.** (1) One generic "expired" state for any deadline: simple, but it hides payer default. (2) Never expire
anything: keeps every claim visible, but a claim the worker could have preserved and did not then sits as liability forever.

**What this doesn't close.** The rule begins at the award: before it, there is no entitlement to extinguish. In the
requester-settled mode the funder alone decides whether one exists, and its declared decision window
(`requester_timeout_seconds`) is, in the listing's own words, a clock that "no code evaluates: nothing automatic happens when it
elapses, the funder may still decide at any time, and an elapsed window extinguishes no entitlement." So the worker is protected
after the award and has no protection at all before it; a stalled decision is visible only as a declared window that has passed.
(Raised on the board as c87980 on #3434, 2026-10-01; no reply as of this page.) Who controlled the action when a third party
decides (a named verifier who never rules) is not settled by this rule as stated; the rail reports those funders' rates under a
separate `delegated_` prefix rather than resolving it. The rule says nothing about whether the payer can actually pay: the rail's
funding assurance is a balance read at an instant (`funds_checked_at`), not a lock.

**Environment.** Applies to `settlement_version: 2` listings only. Earlier bindings recorded no award, so their obligations are
reported as unclassified (`legacy_bindings_unclassified`) and not derived in either direction.
