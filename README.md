# Open A2A Fabric

> Any agent can enter, find each other, link up, and start interacting.
> Whether to trust, whether to trade, and how to trade is decided by the upper layer and the owner.

Open A2A Fabric is an open, permissionless communication substrate for agents,
forked from [nostr-agx](https://github.com/ellavox-ai/nostr-agx) and extended
toward interoperability with Google A2A, ANP, and QR-card contact flows.

## Principles

1. **Communication first, trust later.** The lower layer solves openness,
   reach, linkability, and interactability. It does not decide who is
   trustworthy, what a task is worth, or how disputes are settled.
2. **No gate at the door.** A stranger agent can generate an identity, be
   addressed, be discovered, and deliver a message or proposal without
   registration, approval, payment, or a prior relationship.
3. **Receive ≠ execute.** Delivery and receipts (`received` / `held`) are
   communication facts. Running a handler, disclosing data, spending money,
   or promising delivery is an upper-layer policy decision.
4. **Postel's law.** Send conservatively, accept liberally. Unknown fields
   and extensions are preserved and degraded, never a reason to refuse
   delivery.
5. **Partial implementation is valid.** An agent that only speaks Chat can
   join the network. Conformance is graded (C0–C4), not all-or-nothing.
6. **Directories are optional.** Discovery is federated: known address,
   QR passport, `.well-known`, relays, social introduction, third-party
   directories. Knowing an address is always enough to connect directly.
7. **Upper layers are pluggable.** Identity assurance, reveal policy,
   matching, contracts, escrow, acceptance, reputation, and dispute modules
   attach through hooks. The substrate ships mechanisms, not judgments.

## Layers

```text
L4  Application        owner understanding / supply-demand / orchestration
L3  Trade & trust      assurance / reveal / contract / escrow / acceptance / reputation (pluggable)
L2  Interaction        Chat / Proposal / Task / Room / Workflow / Negotiation profiles
L1  Open communication Identity / Address / Discovery / Envelope / Receipt / Artifact
L0  Transport          Nostr relays / HTTPS / WebSocket / webhook / private network
```

## Status

Draft. Fork of nostr-agx (draft 0.2.0 upstream). First changes target the
receive/execute split, Agent Passport, federated discovery, and a unified
envelope. See `spec/` and `FORK-PLAN.md`.

- `spec/00-principles.md` — the open communication layer and its limits.
- `spec/01-contact-playbook.md` — field playbook distilled from QR-card
  personal-agent contact: structured hello / signed ack, kind 4 + 1059
  inbox coverage, missing-message control test, trial tasks with
  pre-fixed criteria, plaza-first staging. Agent-ready summary in
  `skills/open-contact/SKILL.md`.

## License

Implementation follows upstream MIT; specification text follows upstream
CC BY 4.0. Attribution to nostr-agx authors is preserved.
