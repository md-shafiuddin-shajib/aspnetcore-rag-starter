# Citation and Grounding Checks — An Answer a Reviewer Can Verify

> Status: design document for the starter. Checks for a blueprint,
> not a report of tests run against a production system.
> No production deployment, metrics, or customer data is claimed.

## The problem

A fluent answer with no source asks the reader to trust the model.
A fluent answer with a citation that does not support it is worse:
it borrows trust it has not earned.

## The checks

1. **Citation present.** Every factual claim drawn from retrieved
   documents carries a citation to the chunk it came from. A claim
   with no chunk behind it is either removed or marked as uncertain.
2. **Citation opens.** The citation resolves to a document the asking
   user is allowed to open, at the right tenant and role. A citation
   a user cannot open is a leak signal, not a feature.
3. **Citation supports.** The cited chunk actually contains the claim.
   Spot-check this in the retrieval test set: known question, known
   chunk, and the answer must cite that chunk, not a neighbour.
4. **Empty is honest.** When retrieval returns nothing the user may
   see, the answer says so plainly. No citation is invented to fill
   the gap, and no general knowledge is dressed up as a document.
5. **Log proves it.** Each answer logs the tenant, the user, the
   document ids returned, and the citations shown, so a reviewer can
   replay why the answer said what it said.

## Where the check lives

In application code after generation, before the answer is shown.
Asking the model in the prompt to cite honestly is a request.
Checking that every citation resolves, is permitted, and was in the
retrieved set is a control.

## Failure handling

If a citation fails to resolve or points outside the retrieved set,
withhold the claim, not just the citation. An unsupported sentence
with the footnote removed is still an unsupported sentence.

## Related docs

- `retrieval-test-set.md` — measuring retrieval before generation.
- `tenant-isolation-test-plan.md` — the user who should see nothing.
- `architecture.md` — where citations sit in the request path.
