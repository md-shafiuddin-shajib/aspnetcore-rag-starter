## Support Knowledge Assistant — Search Time, Not Answer Time

> Status: design document for the starter. The workflow and numbers below
> are a blueprint with labelled hypothetical maths, not production code.
> No production deployment, metrics, or customer data is claimed.

## The problem

Support teams do not lose time answering questions. They lose time
finding the answer first. An agent opens five tabs, searches three
systems, and asks a colleague. The customer waits. The answer was in
the docs all along, but the docs were hard to search.

An internal knowledge assistant helps only if it is built for this job:
permission-filtered retrieval, citations a reviewer can check, and a
human writing the reply.

## The three requirements

1. **Permission-aware retrieval.** The agent sees only the accounts and
   documents their role allows. The tenant and role filter runs in the
   retrieval query, before the model sees anything.
2. **Citations on every claim.** Each answer points at the source
   document and section, so the agent can verify in seconds instead of
   trusting fluency.
3. **Human in the loop.** The assistant drafts and cites. The support
   agent edits and sends. Nothing reaches a customer unread.

## Hypothetical maths, assumptions stated

This is an illustration, not a measured result.

- Assume 4 support agents, 20 tickets a day each, 12 minutes of search
  per ticket. That is 16 hours of search time a day across the team.
- Assume the assistant cuts search to 6 minutes and the agent still
  writes the reply. That saves 8 hours a day in this hypothetical case.
- If the assistant is wrong one time in ten, the agent rechecks every
  answer and the saving disappears. Accuracy is the whole business case.

## What to fix before the assistant

- Docs out of date will be quoted with confidence. Tag documents by
  product and tenant, and version them at ingestion.
- Retrieval quality must be measured weekly with a test set of real
  questions and known answers. See `retrieval-test-set.md`.
- Cost per question needs a cap, so a busy support day cannot become a
  surprise invoice. See `cost-controls.md`.

## What to log

Every question, the documents retrieved, the citations shown, whether
the agent accepted, edited, or rejected the draft, and the time from
question to sent reply. The accept rate and the edit rate tell you
whether the assistant is saving time or creating rework.

## Related docs

- `retrieval-test-set.md` — the test set that catches retrieval
  regressions before users do.
- `cost-controls.md` — per-request and per-tenant caps.
- `ingestion-pipeline.md` — identity, access, content, audit.
