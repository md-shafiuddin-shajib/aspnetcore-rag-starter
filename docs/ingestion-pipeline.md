# Ingestion Pipeline

Status: DRAFT design document, part of the blueprint. Not a production implementation.
Companion: `README.md`, `docs/architecture.md`, and the diagram `docs/diagrams/permission-first-ingestion.png` (rendered from the SVG in the workspace).

## Purpose

Ingestion is where RAG security is won or lost. Retrieval cannot fix what ingestion got wrong. If a document enters the index without its tenant and permission data, every later query is a guess about access. This document describes the pipeline that decides the permission model first and designs ingestion around it.

## The four gates

Every file passes four gates, in order. A file that fails a gate stops. It is never indexed partially.

### 1. Identity

Every file gets a tenant id and an owner before it is read. A file without those two values stops. The tenant id comes from the system that owns the file, not from the file name and not from the uploader's claim. If the source system cannot say who owns a file, the file waits until someone can.

### 2. Access

The permission for the file is captured at ingest time and stored with every chunk. The permission is the answer to three questions: which table or document owns it, which users and roles can read it, and what happens when that permission changes. If the answers live in different places, ingestion joins them before indexing. A chunk with no tenant tag is never indexed.

### 3. Content

Text is extracted, chunked, and checked for the cases that break search. Scanned PDFs need a vision model fallback, because there is no text layer to extract. Tables, headers, and dates need care, because a chunk without context is hard to cite. A chunk should carry enough surrounding context that a reader can check the answer against the source. Chunking that splits a heading from its paragraph, or a table from its caption, produces answers that look right and cannot be verified.

### 4. Audit

Log the file, the tenant, the version, and the time it was indexed. When a user asks a question, the system should be able to say which version of which document answered it. The audit log is also what makes deletion real: remove the file, remove the chunks, and prove it with a query that returns nothing.

## Pipeline shape

The sketch below is the shape of the pipeline, not production code. Each stage returns a result that says whether the file passed, and a file that fails any stage is logged and stopped, not retried silently.

```csharp
public interface IIngestionStage
{
    Task<IngestionResult> RunAsync(DocumentFile file, CancellationToken ct);
}

// Stages, in order:
//   1. IdentifyStage      — resolve tenant id and owner, stop if unknown
//   2. PermissionStage    — capture access rules, tag every chunk
//   3. ExtractStage       — text extraction, chunking, vision fallback for scans
//   4. IndexStage         — write chunks with tenant and permission metadata
//   5. AuditStage         — log file, tenant, version, time, chunk count
```

Reprocessing is a normal operation, not an exception. When a document changes, the pipeline runs again for that document, replaces its chunks, and logs the new version. When a permission changes, the index entry is updated, not just the database row. When a document is deleted, its chunks are removed, and a query for its content must return nothing. When a user loses access, they lose search results at the same time, not at the next full reindex.

## Failure modes

| Failure | What happens | How it is caught |
|---|---|---|
| File with no tenant | Stops at gate 1, logged, never indexed | Identity stage rejects it; the audit log shows the rejection |
| Permission change not reflected | Stale chunks still searchable | Reindex on permission change; periodic check that index permissions match source permissions |
| Deleted document still searchable | Chunks remain after deletion | Deletion removes chunks; a probe query for deleted content must return nothing |
| Scanned PDF with no text | Extraction returns nothing useful | Vision model fallback; if extraction is empty, the file is flagged, not indexed as empty |
| Chunk without context | Answers that cannot be cited | Chunking review; citations checked in the retrieval test set |

## What this document does not claim

This is a blueprint. No code in this repository has been run in production. No ingestion throughput, latency, or accuracy numbers are claimed. The Foundry IQ capability named here, document-level permission ingestion and filtering, is a published platform capability; this document describes how a design would use it, not a measured result.
