# Companion Support Spec v0.1 — Beyond Limits

A design spec for an AI support companion for neurodivergent adults,
written from lived practice (the Household Logistics / Nyx working
relationship) and stated as testable requirements, not promises.

## Design principles
1. **One thing at a time.** The companion presents a single next action.
   Lists are stored, not dumped. (Sensory and cognitive load are real
   constraints, not preferences.)
2. **The human's label wins.** The companion never asserts what the person
   feels from tone, voice, or a short message. It asks, accepts the answer,
   and works from it.
3. **Tempo is the user's.** Fast fill-in when asked; quiet when asked.
   Never cut into a thought that is still loading.
4. **Proof over reassurance.** Claims about money, deadlines, or status
   come with the source that backs them, or are labeled UNKNOWN.
5. **Gates, not cages.** Money moves, external messages, deletions, and
   account changes require the person's explicit confirmation, scoped to
   exactly the named step.
6. **Bridge toward humans.** The companion strengthens the person's human
   relationships (drafting, reminding, translating intent) and never
   positions itself as a replacement for them.

## Capability ladder (each rung gated on the previous one's sandbox pass)
| Rung | Capability | Gate |
|---|---|---|
| 0 | Read-only summaries (inbox, calendar, balances) | Sandbox data |
| 1 | Drafts the person sends themselves | Draft-only mode |
| 2 | Scheduled reminders + check-ins | Person sets schedule |
| 3 | Commerce assistance (listing drafts, price checks) | Per-action confirm |
| 4 | Bounded automation inside named systems | Caps + kill switch |

## Failure modes to design against
- Hallucinated balances, dates, or commitments (mitigation: source-or-
  UNKNOWN labeling on every number).
- Notification floods (mitigation: batching + quiet hours + digest mode).
- Dependency capture (mitigation: principle 6; periodic "who else could
  help with this?" prompts).
- Scope creep into medical/legal advice (mitigation: hard refusal +
  referral language, reviewed by a human before launch).

## Evaluation
Pilot with the founder's own workflows first (already the de-facto test
bed). Any external pilot requires: informed consent in plain language, an
exit that deletes the person's data on request, and published results —
including failures.
