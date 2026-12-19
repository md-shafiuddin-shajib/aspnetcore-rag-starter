# Tenant-Safe Caching — A Cache Key Without a Tenant Is a Leak Waiting

> Status: PROTOTYPE / blueprint design document for the starter.
> Not a production implementation. No production deployment, metrics,
> customers, or customer data are claimed.

## The problem

Caching retrieval results or generated answers saves money and
latency. It also creates a second copy of tenant data with its own
access rules — usually none. A cache keyed only by question text
will happily serve Tenant A's answer to Tenant B asking the same
words.

## Design

Every cache key carries the full authorisation context:

- tenant id
- role or permission set hash (not just user id, so permission
  changes produce different keys)
- index version and embedding model stamp
- prompt or template version for generated answers
- normalised question text

If any part of the context changes, it is a different entry. That
is deliberate: correctness first, hit rate second.

## Rules

- Never cache across tenants. There is no shared "popular questions"
  cache for tenant content.
- Permission revocation must not wait for cache expiry. Because the
  permission hash is in the key, revoked access naturally misses;
  document deletion additionally invalidates entries naming it.
- Cache entries store the document ids they were built from, so
  deletion and permission sync can invalidate precisely.
- Time-to-live is a freshness choice, not a security control. Short
  TTLs do not fix a wrong key.
- Cached answers keep their citations, and citations are re-checked
  for access before display.
- Cache hits are logged with tenant id, so an auditor can prove who
  was served what.

## Skeleton (illustrative)

```csharp
public static string KeyFor(AskContext ctx, string question) =>
    string.Join(':',
        "ask", ctx.TenantId, ctx.PermissionHash,
        ctx.IndexVersion, ctx.PromptVersion,
        Hash(Normalise(question)));
```

## Checklist

- [ ] Tenant id and permission hash in every key
- [ ] Index, embedding, and prompt versions in every key
- [ ] Entries record source document ids for targeted invalidation
- [ ] Deletion and revocation invalidate without waiting for TTL
- [ ] Cross-tenant cache test in the evaluation gate
- [ ] Cache hits logged with tenant context

## Related docs

- `tenant-isolation-test-plan.md` — isolation checks, extended to cache.
- `document-deletion-and-soft-delete.md` — deletion invalidates cache.
- `cost-controls.md` — what caching is allowed to save, and its limits.
