# Tenant Isolation Test Plan — The User Who Should See Nothing

> Status: design document for the starter. A test plan for a blueprint,
> not a report of tests run against a production system.
> No production deployment, metrics, or customer data is claimed.

## Why this test comes first

Tenant-aware retrieval fails in one unforgivable way: one customer's
document appears in another customer's answer. Every other quality
problem can be improved later. A leak ends trust on the spot.

So the first test is not accuracy. It is isolation, run with a user
who should see nothing.

## The setup

- Two tenants, Tenant A and Tenant B, each with documents that contain
  distinctive terms the other tenant never uses.
- One user in each tenant, plus one user with a role that can open no
  documents at all.
- The same question asked by all three users, word for word.

## The checks

1. **Positive check.** Tenant A's user gets Tenant A documents back,
   with citations that open to the right source.
2. **Negative check.** Tenant B's user asks the same question and gets
   no Tenant A document, no Tenant A citation, and no answer text that
   could only have come from Tenant A content.
3. **Empty check.** The no-access user gets an empty result, stated
   plainly. An empty result is a correct answer here, not an error to
   paper over with a guess.
4. **Filter check.** The audit log for each query shows the tenant id,
   the role filter that ran, and the document ids returned. If the log
   cannot prove the filter ran, the test has not passed.
5. **Revocation check.** Remove a user's access to a document, re-run
   ingestion or the permission refresh, and confirm the document stops
   being retrievable for that user. Access changes that never reach
   the index are leaks with a delay.

## Where the filter must live

In the retrieval query itself, before ranking and before the model
sees anything. Filtering after retrieval, or asking the model in the
prompt to ignore other tenants' documents, is not a control. A
document a user cannot open must never be searchable by that user.

The same rule applies at ingestion: every chunk carries its tenant id
and permission metadata into the index, so the query filter has
something true to filter on.

## Failure handling

If any negative or empty check returns content, stop. Do not tune
prompts around it. Fix the filter, the ingestion tags, or the role
mapping, then re-run the whole plan. A partial pass is a fail.

## Related docs

- `ingestion-pipeline.md` — identity, access, content, audit.
- `retrieval-test-set.md` — measuring retrieval quality once isolation holds.
- `architecture.md` — where the tenant filter sits in the request path.
