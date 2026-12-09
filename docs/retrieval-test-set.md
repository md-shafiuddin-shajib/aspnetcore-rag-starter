# Retrieval Test Set — Catch Bad Answers Before Users Do

> Status: design document for the starter. The harness sketch below is a
> blueprint, not production code. No production deployment, metrics, or
> customer data is claimed anywhere in this repo.

## The problem

A support assistant answers a question about a contract clause. The answer
is fluent, confident, and grounded in a real document. The document belongs
to a different customer. That failure is not a hallucination problem. It is
a retrieval problem, and it happens before the language model is involved.

## The test set

Twenty real questions, each with a known answer and the document that should
answer it. Run them against the retrieval step before every change. Record
which documents came back, not just whether the final answer looked right.

For each question, store three things: the question, the document that
should answer it, and the one sentence that counts as a correct answer.
Keep the questions real. A question nobody asks will never catch a real
failure.

Include the awkward cases on purpose:

- A question whose answer lives in a table.
- A question with a term that appears in ten documents.
- A question a user from one tenant asks about a document another tenant
  owns, where the correct result is nothing at all. That last case is a
  test, not an edge case. If it ever returns a document, the feature is
  not ready.

Store the set as data, not as a document. A JSON file is enough to start.

```json
[
  {
    "id": "q01",
    "question": "What is the refund window for an annual plan?",
    "expectedDocument": "billing-policy.pdf",
    "expectedAnswer": "Annual plans can be refunded within 30 days of renewal.",
    "tenant": "tenant-a"
  },
  {
    "id": "q02",
    "question": "What is the refund window for an annual plan?",
    "expectedDocument": null,
    "expectedAnswer": "No document should be returned.",
    "tenant": "tenant-b"
  }
]
```

The same question asked by two tenants should return different results.
That is the point of the second entry. A test set without a negative case
only checks that search works. It never checks that search is safe.

## The harness, in outline

The harness is a small console app. It loads the questions, runs each one
through the retrieval step, and scores the result. The sketch below is the
shape of it, not production code.

```csharp
foreach (var question in testSet)
{
    var results = await retriever.SearchAsync(
        question.Question, question.Tenant);

    var found = results.Any(r =>
        r.DocumentId == question.ExpectedDocument);

    var leak = question.ExpectedDocument is null
        && results.Count > 0;

    Log(question.Id, found, leak, results.Select(r => r.DocumentId));
}
```

Two scores matter:

- **Recall at five:** was the expected document in the top five results.
- **The leak check:** did a question with no expected document return
  anything. A leak fails the run, whatever the recall score says. A test
  that reports a leak as a warning instead of a failure is not a test.

Run the set before every change to chunking, to the embedding model, to the
search configuration, and to the permission rules. A change that improves
recall and introduces a leak is not an improvement.

## Reading the results

Three failure modes show up, and each one points at a different fix.

**The right document was never retrieved.** That is a search problem.
Hybrid search helps here, because keywords catch the exact terms that
vectors miss. Reranking helps when the first pass returns near misses.
Check the chunking too. A chunk without context, a table split across two
chunks, or a heading separated from its paragraph will all hide a document
that is technically in the index.

**The right document was retrieved and the answer is still wrong.** That
is a prompt or context problem. Check how much context the model received.
Five strong chunks beat twenty weak ones. Check whether the answer stayed
inside the retrieved text, and whether the citations point at the source a
human can check.

**The wrong tenant's document was retrieved.** That is a security failure,
not a quality problem. Stop and fix the filter. The tenant filter belongs
in the query itself, and every result should be checked again before it
reaches the model. The ingestion side matters here too. A chunk with no
tenant tag should never have been indexed. See
[ingestion-pipeline.md](ingestion-pipeline.md) for the four-gate pipeline
that keeps tenant tags on every chunk.

## What the harness does not prove

A passing test set does not prove the system is safe. Twenty questions are
a smoke test, not a guarantee. It proves that the failures you already know
about are still caught, and that a change did not quietly break the cases
you cared enough to write down.

It also does not measure answer quality on its own. Retrieval recall and
answer correctness are two different scores. Keep them separate. A system
can retrieve perfectly and still answer badly, and a system can answer well
by luck while retrieving the wrong documents. Measure both, and do not let
one hide the other.

The habit is the value. A team that runs twenty questions before every
change will find its retrieval regressions in minutes, while the team
without the set finds them from a customer message.

## Related docs

- [architecture.md](architecture.md) — components, ask flow, ingestion
  flow, failure modes.
- [ingestion-pipeline.md](ingestion-pipeline.md) — the four-gate pipeline:
  identity, access, content, audit.
