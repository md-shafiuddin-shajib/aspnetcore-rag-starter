# Document Deletion and Soft Delete in RAG — Deleted Must Mean Unretrievable

> Status: PROTOTYPE / blueprint design document for the starter.
> Not a production implementation. No production deployment, metrics,
> customers, or customer data are claimed.

## The problem

Deleting a document row while its chunks stay in the search index is
not deletion. It is a hidden copy that answers questions, produces
citations that no longer open, and can resurface content the owner
believed was gone. In a tenant-aware system the risk is sharper: a
soft-deleted document from one tenant must never answer another
tenant, and must stop answering its own tenant too.

## Design

Treat deletion as a state machine, not a flag flip:

1. **Active** — indexed, retrievable under tenant and role filters.
2. **Soft-deleted** — removed from retrieval immediately, source row
   kept for a defined retention window, chunks tombstoned.
3. **Purged** — chunks, embeddings, cached answers, and source file
   removed; only an audit record remains.

The order matters. Retrieval stops first, cleanup follows. If chunk
removal fails halfway, the document stays unretrievable and the job
retries; it never flips back to active to "fix" the failure.

## Rules

- The query filter excludes soft-deleted documents in the retrieval
  query itself, before ranking. Prompt instructions are not a control.
- Every chunk carries document id and tenant id, so deletion can find
  all copies, including chunks created by re-chunking.
- Cached answers and cached retrieval results keyed to the document
  are invalidated at soft-delete time, not at purge time.
- Citations to a deleted document return a plain "no longer
  available" response. They never silently point to a similar chunk.
- Restore is an explicit action that re-indexes from source. A
  restored document gets fresh chunks, not resurrected tombstones.
- Purge is idempotent: running it twice deletes nothing extra and
  errors on nothing.

## Skeleton (illustrative)

```csharp
public async Task SoftDeleteAsync(Guid tenantId, Guid documentId, CancellationToken ct)
{
    var doc = await db.Documents
        .SingleOrDefaultAsync(d => d.TenantId == tenantId && d.Id == documentId, ct)
        ?? throw new NotFoundException(documentId);

    doc.State = DocumentState.SoftDeleted;   // retrieval filter excludes this state
    doc.DeletedAt = clock.UtcNow;
    await db.SaveChangesAsync(ct);           // retrieval stops here

    await jobs.EnqueueAsync(new TombstoneChunks(tenantId, documentId), ct);
    await cache.InvalidateDocumentAsync(tenantId, documentId, ct);
    await audit.WriteAsync("document.soft_deleted", tenantId, documentId, ct);
}
```

## Checklist

- [ ] Soft-delete excludes the document from retrieval in the same request
- [ ] Chunk tombstone job retries safely and reports leftovers
- [ ] Answer and retrieval caches invalidated per document
- [ ] Citation endpoint handles deleted sources plainly
- [ ] Restore re-indexes; purge is idempotent and audited
- [ ] Cross-tenant test: deleted Tenant A content never answers Tenant B

## Related docs

- `tenant-isolation-test-plan.md` — isolation checks, including revocation.
- `ingestion-pipeline.md` — how chunks and permission tags enter the index.
- `index-permission-sync.md` — keeping index permissions in step with source.
