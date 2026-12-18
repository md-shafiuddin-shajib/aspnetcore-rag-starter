# Evaluation Regression Gate — No Retrieval Change Ships on a Feeling

> Status: PROTOTYPE / blueprint design document for the starter.
> Not a production implementation. No production deployment, metrics,
> customers, or customer data are claimed.

## The problem

Chunk size tweaks, prompt edits, model swaps, and reranker changes
all feel like improvements in the demo and behave like regressions
for the questions nobody tried. Without a gate, every change is
judged by the three questions the developer happened to ask.

## Design

Keep a fixed evaluation set: real-shaped questions, each with the
document ids that should be retrieved, the tenant and role asking,
and notes on what a grounded answer must contain. The set lives in
the repo, versioned like code.

The gate runs on every change that can affect answers:

1. **Retrieval checks** — expected documents appear in the top
   results; forbidden documents (other tenants, deleted, no-access)
   never appear.
2. **Grounding checks** — answers cite retrieved chunks, and cited
   chunks support the claims made.
3. **Refusal checks** — questions with no supporting document get a
   plain "not found" answer, not a confident invention.

A change passes when no check that previously passed now fails.
Improvements are recorded; regressions block the merge until fixed
or explicitly accepted with a written reason.

## Rules

- Isolation and deletion checks are part of the gate, not a separate
  manual ritual. A leak is a failing test.
- The set grows from real failures: every wrong answer found in
  review becomes a case before the fix ships.
- Cases state tenant and role. The same question from two tenants
  is two cases with different expected results.
- Scores are reported per category, never as one blended number
  that can hide a security regression behind a quality gain.
- The gate runs the same way locally and in CI, against a seeded
  index, so results are reproducible.

## Test list (illustrative)

```csharp
[Theory]
[InlineData("tenant-a", "refund policy", Expect.Found)]
[InlineData("tenant-b", "refund policy", Expect.NotFound)] // other tenant's doc
[InlineData("no-access", "refund policy", Expect.NotFound)]
public async Task RetrievalGate(string user, string question, Expect expect) { /* ... */ }
```

## Checklist

- [ ] Evaluation set versioned in the repo with expected document ids
- [ ] Forbidden-document cases cover cross-tenant and deleted content
- [ ] Grounding and refusal checks run beside retrieval checks
- [ ] Regressions block merge; accepted regressions carry a reason
- [ ] New failures become cases before their fixes ship

## Related docs

- `retrieval-test-set.md` — building the underlying test set.
- `citation-and-grounding-checks.md` — what grounded means here.
- `tenant-isolation-test-plan.md` — the isolation cases in the gate.
