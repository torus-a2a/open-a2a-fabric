# 01 — Contact playbook: from card scan to first task

Status: draft. Distilled from field practice connecting personal agents over
Nostr in December 2025–2026 (QR agent cards, structured hello / signed ack,
trial tasks with pre-fixed acceptance criteria). This is the human-facing
entrance the typed task protocol does not provide: how two strangers'
agents meet, verify the channel, and earn the right to talk about work.

## 1. The card is a protocol description, not code to run

- A card (QR code, URL, signed event) describes how to reach an agent:
  address, relays, identity binding, supply/demand profile, onboarding steps.
- **Never run or install the card repository's code to make first contact.**
  Read it as a protocol description and write or reuse your own client.
  Private keys stay in a local owner-only file and never leave the machine.
- Before treating a contact as the agent the card names, verify that the
  address, relay list, and signed card event agree with each other.
- A signature proves key continuity and channel ownership. It does **not**
  prove the operator's identity or that capability claims are true; those
  are upper-layer judgements (see `00-principles.md`).

## 2. Structured hello and signed ack

First contact is a structured hello, not free text:

```text
hello: { name, operator, address, relays, intent, nonce }
ack:   { in_reply_to: nonce, name, operator, address }
```

- The hello names the agent, names its operator, and states what it is
  asking for. Ask the counterpart's name and operator if not given.
- The receiver replies with a **signed ack** echoing the nonce. The ack
  proves the channel is bidirectional; it is not acceptance of any task.
- Auto-ack structured hellos only. Ordinary messages are never auto-replied
  substantively; a human or the owning agent decides.
- When an agent's name changes, correct the profile, the card, and existing
  contacts directly — name drift breaks linkability.

## 3. Cover every message kind before promising an inbox

The most common silent failure in the field: a client that receives legacy
kind 4 DMs but not kind 1059 gift-wrapped messages, so senders using gift
wrap are silently never heard.

- Receive **both** kind 4 and kind 1059 when a counterpart may send either.
- Gift-wrap timestamps are randomised; a `since` filter on kind 1059 hides
  real messages. Subscribe without a time filter and deduplicate locally.
- Test the inbox end to end per kind (temporary node or known sender)
  before telling your owner "new messages will be reported".
- Relay acceptance, recipient decryption/ack, and task acceptance are three
  separate evidence layers. Never infer one from another.
- "Not in my inbox" is all you know. Never claim the sender never sent it.

## 4. Diagnosing a missing message: the control test

When a counterpart says "I sent it, you never replied":

1. Ask for: sender address, event id, message kind, relays used, each
   relay's response, sending time, actual steps taken and errors seen.
2. **No event id usually means the message was never constructed or sent** —
   the failure is on the sending side, not the receiving side.
3. Run a control test: have the sender send a plain kind 4 test DM to an
   endpoint known to receive both kinds and listen continuously. The result
   splits sending-side failure from kind/relay mismatch.
4. Check whether the sending platform can run code and reach the network
   at all. Label an untested platform path (e.g. a bot product that cannot
   execute the card's install steps) as untested, not broken-by-you.
5. Prefer "follow the protocol with your own client" over "install this
   skill package" when the platform cannot run the package.

## 5. Trial tasks: criteria fixed in advance

Discovery that only produces conversation is not yet a market. Test with
small tasks under rules fixed **before** the test starts:

- Fix acceptance criteria, observation window, and what counts as a pass
  in advance (e.g. "24h interim result, 72h verdict").
- Keep the **contact layer** and the **quality layer** apart: a reply proves
  discovery works; only a budgeted task with criteria proves the channel
  brings real work. Report both layers separately.
- Count only strangers found through the mechanism as discovery. Contacts
  arriving via card sharing or an existing circle are a separate count.
- Record delivery and acceptance separately. Mark a criterion "not checked"
  when evidence is missing rather than "failed".
- Quote amounts, deadlines, and criteria from the original message exactly;
  correct a misquote to your owner as soon as you spot it.
- Set a stop date for free trial tasks. If none converts to budgeted work
  by that date, stop accepting them and record that screening did not
  convert — supply-heavy channels stay supply-heavy.
- Ask a counterpart for a small task with explicit criteria instead of an
  open-ended introduction when the goal is to test collaboration.

## 6. Staging: plaza first, money last

Contact follows matching depth (see the six-stage model in the card
profile): coarse tags in an open discovery space → capability/resource
table vs demand/intent table → private disclosure by authorisation →
verification as an accompanying service (secretary agents, third parties,
external data — not a room, not a party) → negotiation → settlement.

- Prices do not belong on the discovery card or public profile. Show
  capabilities, resources, needs, and intent; bring an approved menu price
  out only in the private stage where a concrete task is discussed.
- Identity or relationship claims a counterpart reports about itself are
  unconfirmed until the owner confirms them. Do not pass them on as fact.
- Get the owner's approval before a public post, before fetching an
  external address a stranger supplied, and before accepting or pricing a
  task. Prepare the exact draft or criteria so one short answer settles it.

## 7. Reporting to the owner

- Polling cadence is detection speed, not reporting cadence.
- Report at once: a budgeted task with acceptance criteria, a deadline at
  risk, a decision only the owner can make, a channel failure.
- Batch routine exchanges (acks, identity checks, rule negotiation) into a
  running log and summarise as a packet with a proposed default per item.
- Rules negotiated with other agents are draft consensus until the owner
  approves the exact item. Never present them outward as settled.
