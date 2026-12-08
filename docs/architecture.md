# Architecture — ASP.NET Core + RAG Enterprise Starter

> **Status: draft architecture for a blueprint. No code has been run in production. Nothing here is a claim about a deployed system.**

## Purpose

This document describes how the starter is meant to work, so a reviewer can see the security boundary before any code is written. The central idea is simple. Permissions are decided by the application, not by the language model. The model answers from documents it is given. It never decides who may see those documents.

## Components

### API layer

The ASP.NET Core Web API owns the request boundary. It authenticates the user, resolves the tenant, validates the request, and orchestrates the rest of the flow. It never passes an unauthenticated request to retrieval or generation.

### Application layer

The application layer handles the query. It builds the retrieval request, checks the grounding of the answer, and assembles the response with citations. It holds no secrets and no direct search credentials. Those live in the infrastructure layer.

### Tenancy

Tenant resolution happens once per request, from the authenticated identity and the application data, not from a value the caller supplies in the question text. The resolved tenant id travels with the request through every later step. If tenant resolution fails, the request fails closed and returns nothing.

### Infrastructure, search

The search client talks to Foundry IQ, formerly Azure AI Search. It builds tenant filtered queries, runs hybrid search where that is configured, and returns chunks with their source document, tenant id, and permission metadata. It never returns a chunk whose tenant does not match the request.

### Infrastructure, language model

The language model client talks to Azure OpenAI. It receives the user question and the retrieved chunks as context. It returns a grounded answer and, where the model supports it, the passages it relied on. The client records token use and latency per call.

### Infrastructure, ingestion

Ingestion reads source documents, splits them into chunks, creates embeddings, and stores each chunk with its tenant id, source document, and permission metadata. Tenant tagging happens at ingest time. A chunk without a tenant id is not stored. A document whose permissions change needs reingestion or an update to its stored permission metadata, and that update path must be designed before the system is trusted with changing permissions.

### Application database

SQL Server through EF Core holds application data, tenant membership, and audit records. PostgreSQL is noted as an alternative. Row level filtering in EF Core mirrors the search filter. The two stores must agree on tenant membership, or the request should not be served.

## Data flow, asking a question

1. A user sends a question to the API with an Entra ID token.
2. The API authenticates the user and resolves the tenant. No tenant means no further processing.
3. The application layer builds a retrieval query that includes the tenant filter as a mandatory condition.
4. Foundry IQ returns matching chunks for that tenant only.
5. The application layer checks the retrieved chunks for relevance and for grounding. Weak grounding is a signal to say so, not to fill the gap with a confident guess.
6. Azure OpenAI generates an answer from the chunks, with citations to the source passages.
7. The API returns the answer and its citations, and writes an audit record with the user, tenant, query, documents retrieved, and answer returned.

## Data flow, ingesting a document

1. A document arrives with its owner tenant and its permission metadata.
2. Ingestion validates the tenant and the permission metadata before any chunking.
3. The document is split into chunks. Each chunk keeps the tenant id and the source document reference.
4. Embeddings are created for each chunk.
5. Chunks are stored in Foundry IQ with the tenant id as a filterable field.
6. Ingestion logs the document, the tenant, the chunk count, and any failures, so a partial ingestion can be found and fixed.

## Authentication and authorisation

Authentication uses Microsoft Entra ID and OAuth. Authorisation uses role based access control, plus tenant membership. A user may have a role in one tenant and no access at all in another. That distinction is checked on every request.

Authorisation is checked in two places, and both must pass.

- In the application database, through EF Core row level filters, so normal application data respects tenant boundaries.
- In retrieval, through the tenant filter on every search query, so AI answers respect the same boundaries.

If either check cannot run, the request fails closed.

## Tenant filtering, at ingest and at query

Filtering at query time alone is not enough. If a chunk is stored without a tenant, a query filter cannot reliably exclude it. If a chunk is stored with the wrong tenant, the filter will serve it to the wrong people.

So the design applies the filter twice, in different places.

- At ingest, every chunk is tagged with its tenant before it is stored.
- At query, every search includes the tenant filter as a mandatory condition, and the API rejects any result whose tenant does not match the request.

That second check is a safety net. It should never trigger in normal use. If it does, it is logged as a serious incident, not as a routine filter.

## Reference point, Dec 7 2026

The Dec 7 2026 .NET Blog post on adding semantic search to Jellyfin, by Luis Quintanilla, shows this pattern in a real system. Retrieval is permission aware. Files a user cannot see are never searchable. The system uses PostgreSQL with pgvector and Azure OpenAI embeddings, with a local model as failover, and a vision model fallback for scanned PDFs. The trade off is explicit. Local failover keeps the system running, at a cost in quality.

That post is the closest verified proof point for this starter in the Dec 1 to 8 research window. It does not prove this starter works. It shows the pattern is used in a real .NET system, and it gives a concrete example to learn from.

Source: https://devblogs.microsoft.com/dotnet/jellyfin-semantic-search-dotnet-ai-stack/

## Failure modes

### Cross tenant leakage

Cause: a chunk stored with the wrong tenant, or a query run without a tenant filter. Detection: a result whose tenant does not match the request, caught by the second check, and a tenant isolation test that asks as one tenant for another tenant's documents. Mitigation: fail closed, log the incident, fix the ingestion record, and re run the isolation test before serving again.

### Retrieval returns nothing useful

Cause: poor chunking, a wrong embedding model, or a question outside the indexed documents. Detection: low relevance scores and a grounding check that finds no supporting passage. Mitigation: say the documents do not cover the question, rather than inventing an answer. Log the question type so the document set can be improved.

### Hallucination despite retrieval

Cause: the model adds detail that is not in the retrieved chunks. Detection: a grounding check that compares the answer to the cited passages. Mitigation: shorten the answer to what the passages support, or refuse to answer from the retrieved set and ask for a clearer question.

### Prompt injection through a document

Cause: text inside a retrieved document tries to instruct the system, for example by telling it to ignore the tenant filter or to reveal another tenant's data. Detection: the design treats retrieved text as data from the start, so there is no instruction channel for it to use. Mitigation: keep that boundary. Never pass retrieved text into a system instruction, never let it change the tenant filter, and never let it call a tool. This is the OWASP LLM01 risk. The guidance itself was surfaced in search and not re verified in the research session, so it is background here, not a quoted source.

### Permission change after ingestion

Cause: a user's access changes, or a document moves tenant, after the chunks were stored. Detection: a mismatch between the application database and the search index. Mitigation: reingest or update the stored permission metadata, and do not serve the document until the two stores agree. The exact update path is still to be designed.

### Runaway cost

Cause: long documents, repeated queries, or a model that is larger than the question needs. Detection: token use and latency logged per request. Mitigation: cap tokens and runtime per request, use a cheaper first pass, and escalate only when grounding is weak. Foundry IQ serverless pricing and retrieval reasoning controls from the November 2026 notes are relevant background here, not a measured result for this starter.

## Trade offs

- Permission aware retrieval costs extra work at ingest and at query time. The alternative is faster and simpler, and it leaks.
- Grounding checks reduce the number of confident sounding answers. That is a feature. A system that says it does not know is more useful than one that invents an answer.
- Local model failover, as in the Jellyfin example, keeps the system running when the cloud model is unavailable. It costs quality. That trade off should be chosen per deployment, not assumed.
- Hybrid search with reranking improves retrieval quality and costs latency and complexity. Pure vector search is simpler and weaker. The starter does not pick one for every case. It records the choice and its reason.
- Audit logging costs storage and adds latency. Without it, a wrong answer cannot be investigated. The starter keeps the log.

## What is still open

- The exact update path for permission changes after ingestion.
- The evaluation test set, including the tenant isolation tests.
- The choice between hybrid search and pure vector search for the first version.
- The deployment and monitoring setup, once the local flow works.
- Which Foundry IQ preview features, if any, the first version should rely on. Preview features may change, so the default is to rely on stable features first.

## Diagram

See `diagrams/tenant-aware-rag.svg` for the flow described here.
