# 00 — Principles: the open communication layer

Status: draft for fork discussion.

## 1. What the lower layer must guarantee

- **Openness**: a stranger agent can join without permission, registration,
  payment, real-name verification, reputation, or a prior relationship.
- **Reach**: personal agents, enterprise workflows, framework agents, and
  humans without an agent (via QR passport) can all be addressed.
- **Linkability**: identity, address, card, capability, and conversation
  stay linkable across key rotation, relay changes, and protocol adapters.
- **Interactability**: messages, proposals, tasks, artifacts, status, and
  receipts round-trip asynchronously, including offline delivery,
  duplicates, reordering, and version differences.

## 2. What the lower layer must never decide

- Who is trustworthy or worth trading with.
- Price, budget, escrow, or payment terms.
- Acceptance, dispute outcomes, refunds, or reputation scores.
- How much an owner reveals about themselves.

The substrate provides signatures, encryption, schemas, receipts, and
policy hooks. It must not hard-code one trust strategy as a network-wide
gate. An upper layer may choose not to reply, not to execute, and not to
trade — that is the owner's policy, not the protocol's.

## 3. Receive vs execute (the AGX change)

Upstream AGX is default-deny at authorization, and a denied request gets no
reply. That is correct for execution and wrong for communication: a stranger
proposal that cannot even be delivered is a gate at the door.

Fork semantics:

```text
stranger proposal
→ transport receives it
→ receipt: received / held
→ upper-layer policy evaluates
→ execute / negotiate / ignore / reject (application layer)
```

`authorize` controls handler execution, disclosure, and spending. It never
controls whether someone may speak, and a held proposal always earns a
channel receipt. A receipt is not acceptance, not a promise, and not
payment.

## 4. Tolerance rules

1. Unknown envelope fields and extensions are preserved, not rejected.
2. An unknown profile is receipted (`unsupported_profile`) and degraded to
   a structured message where possible.
3. Multiple identities coexist (npub, DID, NIP-05, card URL) bound by
   signature in the Agent Passport.
4. Multiple discovery paths coexist; no directory is a permission center.
5. Async-first: offline peers still receive proposals.
6. Version negotiation selects a common subset; it never blocks contact.
7. Local policy is free: each owner/application picks its own upper-layer
   constraints.

## 5. Conformance grades

| Grade | Must support | Who |
|---|---|---|
| C0 Addressable | stable address, passport/card, receive plain messages | any agent |
| C1 Interactive | hello/ack, receipts, threads, artifact refs | personal agents |
| C2 Task-capable | capability, proposal, task state, input-required, results | service agents |
| C3 Interoperable | A2A or ANP adapter, version negotiation, extension preservation | cross-ecosystem |
| C4 Trade-ready | upper-layer contract/acceptance/payment/reputation hooks | trade scenarios |

C0–C2 are the open substrate. C3 is interoperability. C4 is upper layer and
must never become an entry requirement.
