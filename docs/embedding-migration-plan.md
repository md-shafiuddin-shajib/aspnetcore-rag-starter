# Embedding Migration Plan — Changing Models Without Mixing Vector Spaces

> Status: PROTOTYPE / blueprint design document for the starter.
> Not a production implementation. No production deployment, metrics,
> customers, or customer data are claimed.

## The problem

Embeddings from two different models live in different vector spaces.
Comparing a query vector from a new model against document vectors
from an old model produces numbers that look like similarity scores
and mean nothing. A migration that mixes them quietly degrades
retrieval instead of failing loudly.

## Design

1. **Version every vector.** Each indexed chunk records embedding
   model name, model version, and dimensions alongside the vector.
2. **Dual-index, do not overwrite.** Build the new index (or new
   vector field) beside the old one. The old index keeps serving.
3. **Backfill in the background.** Re-embed from stored chunk text,
   tenant by tenant, with progress recorded so the job can resume.
4. **Evaluate before cutover.** Run the retrieval test set against
   both indexes. Cut over only on evidence, not on schedule.
5. **Cut over by configuration.** Query embedding and index selection
   switch together, in one deploy, never independently.
6. **Keep the rollback window.** Retain the old index until the new
   one has served through a normal traffic cycle, then remove it.

## Rules

- A query vector is only ever compared with document vectors from the
  same model and version. Enforce this in code, not convention.
- New documents ingested during backfill are embedded with both
  models, or queued for the new model, so cutover has no gap.
- Dimension changes mean a new field or index. Never pad or truncate
  vectors to fit.
- Cost is estimated from chunk count before backfill starts, with a
  per-tenant cap. A migration is not a reason to surprise anyone with
  a bill.
- Deleted and soft-deleted documents are skipped during backfill.
  Migration must not resurrect them.

## Skeleton (illustrative)

```csharp
public sealed record EmbeddingStamp(string Model, string Version, int Dimensions);

public void AssertCompatible(EmbeddingStamp query, EmbeddingStamp index)
{
    if (query != index)
        throw new InvalidOperationException(
            $"Embedding mismatch: query {query} vs index {index}");
}
```

## Checklist

- [ ] Every chunk stores model, version, and dimensions
- [ ] Backfill is resumable, per-tenant, and skips deleted documents
- [ ] Retrieval test set compared old vs new before cutover
- [ ] Query model and index switch together by configuration
- [ ] Rollback path tested while the old index still exists
- [ ] Old index removal is a separate, audited step

## Related docs

- `retrieval-test-set.md` — the test set used to judge the new index.
- `cost-controls.md` — caps that also bound a backfill.
- `document-deletion-and-soft-delete.md` — what migration must not revive.
