# Roadmap

> **Updated 2026-08-26.** Four items previously listed under "Next" have
> shipped and moved up; the Gemini SDK migration and the public release are
> done. Corrected because a page that understates what is built is wrong in
> the same way as one that overstates it.

Framed as **what you will be able to do**, not as components. Every item says
plainly whether it is built.

Ordering principle: close the gap between what the tool *claims* and what it
*enforces*, cheapest and highest-consequence first.

---

## ✅ Shipped — what works today

| You can… | How it is enforced |
|---|---|
| Ask a question and get a cited answer from your own corpus | Hybrid search (dense + keyword, RRF-fused) → cross-encoder rerank → LLM |
| **Trust that every cited source is real** | `CitationIntegrity` — every mode |
| Pull verbatim quotes as an auditable evidence trail | `evidence` mode |
| Draft a board briefing **that cannot silently omit an overdue item** | `DeadlineCoverage` — checks structured deadline data independently of the model |
| Review a loan file against a fixed checklist, **with the arithmetic checked** | `ChecklistIntegrity` — required elements, real citations, self-consistent count |
| See a warning when something did not verify | Warning renders above the answer, naming specifics |
| Watch what verification is costing you | Dashboard chart 7 — verified / escalated / unverified |
| **Have a hostile question refused at the door** | `InjectionScreen` — instruction-shaped phrases, never single words; runs for every mode |
| **Keep personal data out of the provider call** | `PIIScreen` — redacts into `effective_query` before retrieval or generation can read it |
| **Delete query history, and have it expire on its own** | `app/retention.py` — configurable window, explicit purge command, text-off logging |
| **File a document without it becoming an attack** | Ingest records provenance and trust tier, screens content, and quarantines rather than sanitises |

**Every deterministic check this project has written runs on every request.**
None is offline-only. That used to read "the verification stage is complete",
and the claim was too strong.

What the stage completes is **provenance and structure**. It does not read for
**meaning**, and that is not a theoretical caveat: reverse one relationship in a
correct answer and every check in the request path passes it, measured over 92
controls. See [Relational Inversion](Relational-Inversion) — a check that reads
an answer against its source is now the largest named gap.

**The Admission stage is complete.** Both screens run for every mode, and each
has a test that pushes all 68 ground-truth queries through it and fails if any
legitimate compliance question is refused.

---

## 🔜 Next — in order

### 1 · "Tell me when the answer isn't in my corpus"

**Today:** if retrieval finds nothing relevant, ARIA asks the model anyway and
relies on an instruction to decline. Usually that works. *Usually* is not a
control — and you pay for the call either way.

**Planned:** a retrieval-score floor that stops before the model call and says
so.

**Why this is first:** it is the cheapest remaining item with a measurable
payoff, and the threshold is **derived, not guessed** — computed from the
68-query ground truth against deliberately out-of-corpus questions. Retrieval
never calls an LLM, so measuring it costs nothing.

*Node: `GroundingGate` · Stage: Retrieval · Not built*

---

### 2 · "Don't let one question cost me unbounded money"

**Today:** retries are capped at 1 and tokens are logged per interaction. There
is **no rate limit, no per-query cost ceiling, and no maximum input length.**

*OWASP LLM10:2025 · Not built*

---

### 3 · "Only let me retrieve what I'm allowed to see"

**Today:** one collection, no per-user filtering. Every question can reach every
document. Correct for a single team; wrong the moment two share an instance.

*OWASP LLM08:2025 · Not built — blocks multi-tenant use*

---

## 🧹 Known maintenance

Real findings, recorded rather than left to surprise someone:

| Item | Detail |
|---|---|
| **The cross-encoder pulls PyTorch** | The embedder is ONNX on CPU by design, but `app/rerank.py` imports `sentence-transformers`, which requires `torch` — and on `linux/amd64` that resolves to the CUDA wheels. Several gigabytes for a model that re-orders twenty passages. Raised in [peer review](Peer-Review) |
| **Ingest rebuilds the whole collection every run** | `ensure_collection` drops and recreates. Correct and cheap at 18 documents; wrong once the corpus is real |
| ~~Gemini SDK is deprecated~~ | **Done** — migrated to `google-genai`. Was an OWASP LLM03 supply-chain finding: an unmaintained dependency on the critical path |
| **Claude fallback key is invalid** | Verified 2026-08-23: the configured Anthropic key returns 401. Gemini is primary and a full four-mode run succeeded on it, but **the fallback path is untested in practice** — a Gemini outage would not degrade gracefully today |
| **Pinned `pandas` is one major version behind** | The dashboard is now 3.x-compatible; the pin is not. Bumping is safe and overdue |

---

## 🔭 Later

- ~~**Public release** of the repository~~ — **done**, 2026-08-23. See [Release Checklist](Release-Checklist)
- **Hosted demo** so it can be tried without Docker
- **Faithfulness in the request path** — today it is scored offline. Doing it live
  means a judge model, which conflicts with the deterministic-checks principle;
  it needs a design that does not simply reintroduce a model grading a model

---

## ✋ Not planned

| Not doing | Why |
|---|---|
| Becoming a system of record | ARIA reads documents and deadline data something else maintains. Owning that state is a different product |
| Answering from outside your corpus | The constraint *is* the product. A general assistant is one tab away |
| Removing the human | Every mode produces a draft for review. The warn-don't-withhold design [assumes a human in between](Why-It-Warns) |
| Switching to a frontier model tier | Measured, not assumed: on this corpus both current providers score at the top of the quality scale — a ceiling effect. There is nothing to buy at several times the cost |
