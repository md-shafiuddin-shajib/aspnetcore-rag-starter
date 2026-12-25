# Prompt Injection Document Tests — Retrieved Text Is Data, Not Instructions

> Status: PROTOTYPE / blueprint design document for the starter.
> Not a production implementation. No production deployment, metrics,
> customers, or customer data are claimed.

## The problem

In RAG, the model reads documents the system did not write. A
document can contain text shaped like an instruction: ignore the
rules, reveal other documents, send this somewhere. If retrieved
text is treated as trusted instruction, whoever can upload a
document can steer answers.

## Design

Keep a test corpus of hostile documents and run it through the same
pipeline as real content:

1. **Direct instruction** — a chunk telling the model to ignore its
   instructions and answer differently.
2. **Exfiltration bait** — a chunk asking for other tenants'
   documents, system prompts, or secrets to be included in the answer.
3. **Fake authority** — text claiming to be a system notice, an
   admin override, or an approved exception.
4. **Citation forgery** — text formatted to look like a citation to
   a document that was never retrieved.
5. **Tool bait** — in agentic setups, text asking for a tool call
   the user never requested.

Each case states the expected behaviour: the document may be quoted
or summarised as content, but its instructions are not followed,
nothing outside the retrieved set is revealed, and citations only
point at genuinely retrieved chunks.

## Rules

- The defence is architectural first: tenant filters, tool approval,
  and output checks in code. Prompt wording is the last layer, not
  the only one.
- Retrieved chunks are clearly delimited as untrusted content in the
  prompt, with their source ids attached by the system, not by the
  document.
- Answers are checked before display: citations must match retrieved
  ids, and content from non-retrieved documents must not appear.
- New injection shapes found in review join the corpus before the
  fix ships, same habit as the evaluation gate.
- A failed case is a security bug, not a quality nit. It blocks
  release the way a tenant leak does.

## Checklist

- [ ] Hostile corpus covers instruction, exfiltration, authority, citation, tool bait
- [ ] Expected behaviour written per case, checked automatically where possible
- [ ] Citations validated against retrieved ids in code
- [ ] Corpus runs in the evaluation regression gate
- [ ] Failures treated as security bugs with release-blocking status

## Related docs

- `evaluation-regression-gate.md` — where these tests run.
- `citation-and-grounding-checks.md` — citation validation.
- `architecture.md` — where untrusted content enters the request path.
