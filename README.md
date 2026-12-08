# ASP.NET Core + RAG Enterprise Starter

> **Status: blueprint and draft documentation. This is not a finished production application, and no code in this draft has been run in production.**

A starting point for adding Retrieval-Augmented Generation to an ASP.NET Core application that already serves more than one tenant. The focus is narrow on purpose. It is about keeping each tenant's documents separate, keeping authentication and authorisation intact, and making every answer traceable to the documents it came from.

## The problem

Most RAG demos skip the part that matters in a real company. They load a few documents, embed them, and answer questions. That works until the second customer arrives.

Then three questions show up at once. Can one tenant see another tenant's documents through a clever question. Does the AI answer respect the same permissions the application already enforces. And when an answer is wrong, can anyone tell which documents produced it.

This starter is built around those three questions. If a document cannot be shown to a user in the normal application, it should not be retrievable by that user through the AI either.

## What this starter covers

- A tenant aware ingestion pipeline that tags every chunk with its tenant at the time it is stored
- A retrieval pipeline that applies the tenant filter before the search runs, not after
- Azure AI Search, now called Foundry IQ, as the retrieval store, with Azure OpenAI for embeddings and generation
- ASP.NET Core with Entity Framework Core and SQL Server for application data, with PostgreSQL noted as an alternative
- Authentication through Microsoft Entra ID, with role based access control on top
- Audit logging for who asked, which tenant, which documents were retrieved, and what was returned
- An evaluation harness that checks retrieval quality and grounded answers before changes are trusted

## What it does not cover

- No production deployment. The deployment notes describe a path, not a proven setup.
- No claim about cost, latency, or accuracy in production. Those numbers depend on document size, model choice, and query load, and they are not measured here.
- No support for documents that need special handling under regulation. Sovereign data and regulated content need a separate review.
- No automatic fix for bad retrieval. The evaluation step shows where retrieval fails so a person can decide what to change.

## Architecture overview

A user asks a question through the API. The API checks the user's identity and tenant first. Only then does it build a search query that includes the tenant filter. Foundry IQ returns matching chunks for that tenant only. The API checks the grounding of the answer against those chunks, calls the language model with the chunks as context, and returns the answer with citations. Every step is logged.

The full description, including components, data flow, failure modes, and trade offs, is in [docs/architecture.md](docs/architecture.md).

![Tenant-aware RAG flow](docs/diagrams/tenant-aware-rag.svg)

Alt text: Flow diagram showing a user request passing through Entra ID authentication and a tenant filter, then to Foundry IQ retrieval, then to Azure OpenAI generation with citations, with an audit log recording each step.

## Technology stack

| Layer | Choice |
| API | ASP.NET Core Web API, .NET |
| Data access | Entity Framework Core |
| Application database | SQL Server, PostgreSQL as an alternative |
| Retrieval | Foundry IQ, formerly Azure AI Search |
| Embeddings and generation | Azure OpenAI |
| Authentication | Microsoft Entra ID, OAuth |
| Authorisation | Role based access control, row level filtering in EF Core |
| Ingestion | Document ingestion pipeline with tenant tagging |
| Logging and tracing | Structured logging, request and retrieval tracing |

## Project structure

```text
src/
  Api/                 Web API, endpoints, auth, request validation
  Application/         Query handling, retrieval orchestration, evaluation hooks
  Domain/              Tenant, document, and permission concepts
  Infrastructure/
    Search/            Foundry IQ client, tenant filtered queries
    Llm/               Azure OpenAI client, grounding checks
    Ingestion/         Chunking, embedding, tenant tagging
    Tenancy/           Tenant resolution, row level filters
tests/
  Api.Tests/
  Application.Tests/
  Infrastructure.Tests/
docs/
  architecture.md
  security.md
  deployment.md
```

## Setup

These steps describe the intended local setup. They have not been run end to end yet, and the code to match them is still being written incrementally.

1. Clone the repository.
2. Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.
3. Run the database migrations for SQL Server.
4. Create a Foundry IQ search service and an Azure OpenAI resource in your own Azure subscription.
5. Run the ingestion tool against a test document set that belongs to one tenant only.
6. Start the API and call the ask endpoint with a test user from that same tenant.

### Environment variables

See `.env.example` for the full list. Values below are placeholders only. No real keys, endpoints, or tenant identifiers belong in this repository.

```bash
# .env.example
ASPNETCORE_ENVIRONMENT=Development
ConnectionStrings__AppDb=Server=localhost;Database=RagStarter;Trusted_Connection=True
AzureOpenAI__Endpoint=https://YOUR-RESOURCE.openai.azure.com/
AzureOpenAI__ApiKey=YOUR-AZURE-OPENAI-KEY
AzureOpenAI__EmbeddingDeployment=YOUR-EMBEDDING-DEPLOYMENT
AzureOpenAI__ChatDeployment=YOUR-CHAT-DEPLOYMENT
FoundryIQ__ServiceName=YOUR-SEARCH-SERVICE
FoundryIQ__ApiKey=YOUR-SEARCH-KEY
FoundryIQ__IndexName=documents-tenant-aware
EntraId__TenantId=YOUR-TENANT-ID
EntraId__ClientId=YOUR-CLIENT-ID
```

## Security considerations

Security is the point of this starter, not an extra chapter.

- Tenant id is mandatory in every search filter and every database query. A query without a tenant id fails closed. It returns nothing.
- Permissions are enforced at retrieval. The language model is never asked to decide who may see a document. That decision happens before the model sees anything.
- Retrieved documents are treated as data, never as instructions. Text inside a document cannot change what the system does, call a tool, or override the tenant filter. This is the prompt injection risk described in OWASP LLM01, and the design treats it as a standing threat rather than an edge case.
- Row level security in EF Core mirrors the search filter. The application database and the search index must agree on who belongs to which tenant, or the system should not serve the request.
- No secrets in the repository. Keys live in environment variables or a secret store. The `.env.example` file contains placeholders only.
- Audit logs record the user, the tenant, the query, the documents retrieved, and the answer returned. Logs are for review after a failure, not just for debugging during development.

## Evaluation and logging

Before any change is trusted, it should pass three checks.

1. Retrieval check. For a set of test questions, did the search return the right documents for the right tenant, and nothing from another tenant.
2. Grounding check. Does the answer stay within the retrieved chunks, with citations that point to real passages.
3. Cost and latency check. How many tokens were used, how long did the request take, and where did the time go.

Logging covers the same ground in production use. Token use, latency, retrieval results, and failures are recorded per request so a bad week can be investigated rather than guessed at.

## Roadmap

- Week 1: blueprint, README, architecture document, and diagram, plus an ingestion skeleton
- Next: one end to end read only flow, with tenant filtering and audit logging
- Next: evaluation harness with a small test set, plus grounding checks
- Next: tests for tenant isolation, including a test that proves a cross tenant query returns nothing
- Later: deployment notes, monitoring, and cost controls, once the local flow is working

Each stage is labelled honestly as it lands. A blueprint is called a blueprint. A prototype is called a prototype.

## Limitations

- This is a blueprint and draft documentation, not a production system.
- Retrieval quality depends on document quality, chunking, and the embedding model. None of those are tuned here.
- Foundry IQ features marked preview in Microsoft documentation may change. The November 2026 notes list document level permission filtering, agentic retrieval, and knowledge base tools among recent and preview items. Check current Microsoft documentation before relying on any of them.
- The design assumes a single Entra ID tenant for authentication and multiple application tenants inside it. A different identity setup needs a different design.

## References

- Add semantic search to Jellyfin with the .NET AI stack, .NET Blog, Dec 7 2026, Luis Quintanilla. Permission aware retrieval in a real .NET system, with PostgreSQL and pgvector and Azure OpenAI embeddings. https://devblogs.microsoft.com/dotnet/jellyfin-semantic-search-dotnet-ai-stack/
- Foundry IQ, formerly Azure AI Search, What is new. https://learn.microsoft.com/en-us/azure/search/whats-new
- OWASP LLM01, prompt injection, referenced as a standing threat. The underlying guidance was surfaced in search and not re verified in the research session, so treat the reference as background, not as a quoted source.

## Licence

To be decided.
