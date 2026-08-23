# Roadmap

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

**The verification stage is complete.** Every deterministic check this project
has written runs on every request. None is offline-only.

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

### 2 · "Refuse a hostile question at the door"

**Today:** nothing screens what you send in. Adversarial probes run offline and
measure how the model *responds*; they do not stop anything reaching it.

**Planned:** an input screen that halts on high-confidence instruction-override
attempts and flags the suspicious ones.

**Stated honestly up front:** this will be pattern-matching, which is a floor
and not a solution. It will say so in its own documentation.

*Node: `InjectionScreen` · Stage: Admission · Not built*

---

### 3 · "Don't send personal data to a model provider"

**Today:** what you type goes to the provider as typed.

**Planned:** detect and redact obvious personal identifiers before the query
leaves. The plumbing already exists and is tested — retrieval and the model read
a `effective_query` field precisely so a redaction cannot be bypassed
downstream. Nothing writes to it yet.

**Why this matters more than its size suggests:** the README calls privacy a
design constraint. Until this ships, that claim is about *stored documents*, not
about *your questions*. Closing the gap between the claim and the code is the
point.

**Stated honestly up front:** regex detection is a floor. Microsoft Presidio is
the real upgrade and will be named as such.

*Node: `PIIScreen` · Stage: Admission · Not built*

---

### 4 · "Delete my query history"

**Today:** every query and every generated answer is written to Postgres and
**kept forever.** There is no delete, no retention window, no purge — verified
across the whole codebase.

Unremarkable for a demo. Not acceptable for a tool whose users will quote
sensitive material into the query box.

**Planned:** a configurable retention window and a delete-by-interaction path.

**Why it is on this list at all:** found by mapping the system against *AI Data
Privacy and Protection*'s own section on the Right to Erasure — see
[Design Principles](Design-Principles). It is the cheapest item here and the
one with the worst optics if someone else finds it first.

*Stage: monitoring · Not built*

---

### 5 · "Don't let a document attack me"

**Today:** ingestion reads every `*.md` in a directory and indexes it with **no
provenance check and no content inspection.** A document carrying instructions
is indexed like any other, and the model reads it as context.

**Why this outranks the query-box case:** a direct attacker has to be a user of
your system. An indirect attacker only has to be **someone whose document you
file** — a vendor questionnaire, a supplier invoice, a submitted policy.

**Planned:** provenance recorded at ingest, externally-supplied documents held
in a distinct trust tier, and content screening at ingest rather than only at
query time.

**Partial mitigation already present, worth noting:** an injection whose payload
is a fabricated citation is caught by `CitationIntegrity`. That does not stop
the injection — it catches one of its most useful outputs.

*OWASP LLM04:2025 · [Standards Mapping](Standards-Mapping) · Not built*

---

### 6 · "Don't let one question cost me unbounded money"

**Today:** retries are capped at 1 and tokens are logged per interaction. There
is **no rate limit, no per-query cost ceiling, and no maximum input length.**

*OWASP LLM10:2025 · Not built*

---

### 7 · "Only let me retrieve what I'm allowed to see"

**Today:** one collection, no per-user filtering. Every question can reach every
document. Correct for a single team; wrong the moment two share an instance.

*OWASP LLM08:2025 · Not built — blocks multi-tenant use*

---

## 🧹 Known maintenance

Real findings, recorded rather than left to surprise someone:

| Item | Detail |
|---|---|
| **Gemini SDK is deprecated** | `google-generativeai` has reached end of support — no further updates or fixes. Migration to `google-genai` is required maintenance, not an enhancement. **This is also an OWASP LLM03 supply-chain finding**: an unmaintained dependency on the critical path |
| **Claude fallback key is invalid** | Verified 2026-08-23: the configured Anthropic key returns 401. Gemini is primary and a full four-mode run succeeded on it, but **the fallback path is untested in practice** — a Gemini outage would not degrade gracefully today |
| **Pinned `pandas` is one major version behind** | The dashboard is now 3.x-compatible; the pin is not. Bumping is safe and overdue |

---

## 🔭 Later

- **Public release** of the repository — see [Release Checklist](Release-Checklist)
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
