## Cost Controls — Caps, Logging, and Failover

> Status: design document for the starter. The caps, budgets, and sketches
> below are a blueprint, not production code. No production deployment,
> metrics, or customer data is claimed anywhere in this repo.

## The problem

A demo makes ten calls. Production makes ten thousand. Each call is cheap
on its own, and the total still surprises people. The cause is rarely one
expensive model. It is volume, context size, and retries that nobody
budgeted for.

A feature that is accurate but unaffordable will be turned off. A feature
that is affordable and honest about its limits will stay on. Cost control
is the difference between those two outcomes, and it has to be designed
in, not added after the first invoice.

## The per-request cap

Every question gets a token budget, set in advance. The budget covers
everything the request spends: retrieval, the cheap first pass, any
escalation to a stronger model, and retries. A request that spends its
budget stops spending. It does not borrow from the next request.

The cap is enforced in application code, not in the model. The code that
calls the model counts the tokens and refuses to make a call that would
break the budget. A model cannot be trusted to stay under a budget it
cannot see.

## The per-tenant cap

A cap per request is not enough. One tenant with a runaway feature can
spend the budget for everyone else. Set a cap per tenant per day, and
track spend per tenant separately.

When a tenant hits its cap, that tenant's requests stop escalating and
stop retrying. Other tenants are unaffected. The cap is per tenant, so a
single tenant's problem stays a single tenant's problem.

## What happens at the cap

Decide in advance what happens when a cap is hit. The answer is one of
two things, and both are honest.

The first option is a short answer with a clear statement: the full
answer needs a human, or the question is queued for later. The second
option is a queue: the question waits for a human to pick it up.

What never happens is a silent downgrade. The system never answers from
unretrieved text, and never swaps in a cheaper model without saying so.
A user who gets a short answer with a reason can wait. A user who gets a
confident answer built on nothing has been misled.

## Logging cost per call

Log the cost of every call, by feature and by tenant. Tokens in, tokens
out, latency, and the cost of the call. Measure cost the way latency is
measured. If cost cannot be seen per request, it cannot be controlled.

Three numbers are worth watching over time: cost per request type, the
share of questions that escalate to a stronger model, and the share of
spend that goes to retries. If half of all questions escalate, the cheap
pass is not doing its job. If retries are a large share of spend, the
retry policy is the problem, not the model.

## Review the cap with the test set

A cap set once and forgotten will be wrong within a month. Review it with
the retrieval test set, on the same weekly rhythm. The review asks three
questions. What share of questions escalated, and for which reasons. What
share of spend went to retries. Which tenants spent the most, and whether
their spend bought answers or retries.

If the escalation share climbs, the cheap pass may need better retrieval,
not a bigger cap. If one tenant dominates spend, that tenant may need its
own cap review, not a higher limit for everyone. A cap that never binds is
not a cap. A cap that binds every day is not a budget, it is a limit set
too low. The review is what keeps the number honest.

## Caching embeddings

Re-embedding the same documents on every deploy is work already done,
paid for twice. Cache embeddings for documents that have not changed. A
document's embedding is invalidated only when the document changes.

The cache key includes the document id and its version. A new version of
a document gets a new embedding. An unchanged document keeps its old one.
This is a small rule with a large effect on the bill for a system that
ingests documents every day.

## Failover for embeddings

Keep a local model as a failover for embeddings, the way the Jellyfin
work did. It trades some quality for resilience and cost control, and
that trade is worth naming in advance. A failover that nobody planned
for becomes a surprise. A failover that is part of the design is a
decision.

The failover has its own rule: it runs when the hosted embedding service
is down or too slow, and it stops when the service recovers. The switch
is logged, so the team knows when the system ran on the failover and for
how long.

## What caps do not fix

A cheap first pass does not fix bad retrieval. If the right document was
never retrieved, escalating the model will not find it. Run the retrieval
test set first. Escalation is a quality lever, not a retrieval fix.

Caps also do not fix a prompt that invites the model to guess. If the
prompt rewards a fluent answer over a grounded one, both models will
guess, and the expensive one will guess more fluently. Keep the prompt
strict: answer only from the retrieved text, cite the source, and say
when the text does not contain the answer.

## Related docs

- [retrieval-test-set.md](retrieval-test-set.md) — the twenty-question
  test set that catches retrieval regressions before users do.
- [architecture.md](architecture.md) — components, ask flow, ingestion
  flow, failure modes.
- [ingestion-pipeline.md](ingestion-pipeline.md) — the four-gate
  pipeline: identity, access, content, audit.
