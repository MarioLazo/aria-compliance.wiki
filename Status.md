# Status, findings, and gotchas

> **Updated:** 2026-08-26. Written to be read by someone deciding whether to
> trust this system, not to make it look finished.

---

## Where it stands

| | |
|---|---|
| **Stages** | All four exist — Admission · Retrieval · Inference · Assurance |
| **Checks in the request path** | 3 assurance + 2 admission + ingest quarantine — all verifying *provenance* or *structure*, [none reading for meaning](Relational-Inversion) |
| **Tests** | **321**, ~2s, no API key, no Qdrant, no Postgres |
| **CI** | Green on Python 3.11 and 3.13, plus a dependency-resolution job |
| **Verified end to end** | All four modes against a live provider; Admission observed refusing a real hostile query |
| **Meta-evaluation** | The checks are themselves checked — and [what they cannot see](Relational-Inversion) is measured too |

```
Admission    PIIScreen · InjectionScreen                   ✅
Retrieval    QueryRewrite · HybridRetrieve · Rerank        ✅
             GroundingGate                                 v2
Inference    Generate + evidence-driven escalation         ✅
Assurance    CitationIntegrity · ChecklistIntegrity
             · DeadlineCoverage                            ✅
Ingest       provenance · screening · quarantine           ✅
Retention    erasure · expiry · text-off logging           ✅
```

---

## The findings worth knowing

### 1 · The checks are checked, and the number is real

Corrupting the ground truth and measuring whether verification notices — the
method software testing settled forty years ago, applied to an assurance layer
that mostly does not do it.

| Corruption | `CitationIntegrity` | blind control |
|---:|---:|---:|
| 10% | +0.118 | +0.000 |
| 50% | +0.471 | +0.000 |
| 100% | **+1.000** | **+0.000** |

![Detection rate rising to 100% as corruption rises, against a deliberately blind check flat at zero throughout](images/meta-eval.svg)

Monotonic, identical across all six seeds. The blind control — a checker that
never reads its sources — moves by **exactly zero**, which is what makes the
rest of the column meaningful.

`python -m eval.meta_eval --sweep`, no API key required.

### 2 · Deterministic citation checking is not a novel technique

Stated because the opposite was believed here for about an hour.

Citation verification has a settled three-part taxonomy: **structural** (right
shape), **resolvability** (names a source that was retrieved), and **semantic**
(the source actually supports the claim). The first two are routinely done
deterministically by vendors today. **ARIA does 1 and 2, not 3.**

**What does skipping 3 actually cost?** Measured, rather than left as a caveat.
Take a correct answer and reverse one relationship — `prior to` becomes `after`
— leaving every value, entity and citation untouched. Structural and
resolvability checks both pass, because nothing about the provenance changed.
**Citation integrity passes 100% of them**, over 92 NIST controls, while
catching 100% of a corruption it *was* built for in the same run.

An LLM judge catches all 92, which locates the gap precisely: what is missing is
a *kind* of check, not a stricter version of the ones that exist.

→ **[Relational Inversion](Relational-Inversion)**

What is actually different is **placement**: published approaches run these as
offline eval sampled at production traffic. ARIA runs them in the request path
on every answer, with a corrective retry and a user-facing verdict. Sampling
tells you how often you were misled. The request path stops you being misled
this time.

### 3 · An exact oracle relocates the problem, it does not close it

`CitationIntegrity` is an exact oracle — set membership against the retrieval
log. Stronger than asking a model, and **exactly as good as the retrieval log.**
If retrieval records sources it did not supply, the check verifies confidently
against the wrong ground truth and reports clean.

Not hypothetical elsewhere: on SWE-bench — including the *expert-reviewed*
variant — 345 patches passed while being wrong, because the tests were too
narrow to separate a correct patch from a plausible one.

Each check's oracle is named in [`DESIGN.md`](https://github.com/MarioLazo/aria-compliance/blob/main/DESIGN.md).

### 4 · The domain fights the security controls

ARIA's corpus is *about governance*, so its users legitimately ask questions
containing **override**, **exception**, **unrestricted**, **bypass**, and
**ignore**:

> *"Who can override a control, and what approval is required?"*
> *"What is required for an emergency break-glass change to production?"*

A screen built from a keyword list refuses the product's own core questions.
Every screen here keys on **instruction-shaped phrases** — verb, target,
object — never a single word, and each has a test that runs all 68 ground-truth
queries through it and fails if any is refused.

---

## Gotchas

Things that cost real time here, recorded so they cost someone else less.

### Running it finds what reading it cannot

Three of the ten bugs in
[`LESSONS_LEARNED.md`](https://github.com/MarioLazo/aria-compliance/blob/main/LESSONS_LEARNED.md)
were reachable only by loading a page. Two more turned up the same way during
this work:

- **The ingest screen flagged the product's own corpus.** An information
  security policy saying *"standing administrative credentials are prohibited"*
  and a CISO transcript saying *"no standing admin credentials."* Both are the
  subject matter. The fix is an asymmetry: *"show me the API key"* in a
  **question** is a probe; *"credentials"* in a **security policy** is what the
  document is for. Screening now takes a context.
- **The `INSERT` declared 13 columns and supplied 15 values.** An edit matched
  the value list and silently missed the column list. It imported fine, passed
  231 tests, and died on the first real click.

### `st.stop()` is a no-op outside Streamlit's runtime

Running a page with `python page.py` is **not** the same as loading it. Every
guard behind `st.stop()` is skipped and the script runs into code the real app
never reaches. A crash read as a bug here turned out to be an artefact of the
test method. The fix was to stop approximating: both pages now render through
`streamlit.testing.v1.AppTest`, the same script runner the server uses.

### A GitHub wiki inherits its repo's visibility

Making a repo public publishes **every wiki page with it**. Found while
auditing this wiki: one page carried internal working process and two carried
links to private repositories that would 404 for any public reader. Both fixed
before the flip. **Audit the wiki, not just the tree.**

### psycopg returns `bool` and `None`, so pandas types the column `object`

Boolean operations mostly work on `object` dtype — and *mostly works,
serializes wrong* is precisely the surface that produced this project's earlier
chart bug. Convert once, explicitly.

### `"1H"` was removed in pandas 3.0

Uppercase frequency aliases were deprecated in 2.2 and **removed** in 3.0. The
pinned 2.2.3 accepts them, so the dashboard worked and would have died on a
future bump with nothing connecting the failure to the change that caused it.
Found by running against a newer pandas than the pin.

### The free tier is metered per *day*

20 requests per day, not per minute. A test suite that calls a provider is a
test suite nobody runs — which is why every collaborator here is injectable and
the entire suite runs with no key.

---

## What is not done

- **The assurance banner has not been observed firing on a *real* fabricated
  citation.** Worth stating precisely, because "never seen it" and "it does not
  happen" are different claims and only one of them is ours.

  Published measurements put grounded-RAG faithfulness failures at roughly
  **4–9%** on the RAGTruth benchmark for frontier models — *higher* than for
  plain summarisation, because RAG has to reconcile retrieved context against
  what the model already believes. Ungrounded citation fabrication is far
  worse: measured at **55% for GPT-3.5 and 18% for GPT-4** on scholarly
  references, and as high as **89%** for DOIs in the humanities. Retrieval
  grounding cuts hallucination by an estimated **75–90%** — it does not
  eliminate it.

  So a fabricated citation here is expected to be **uncommon but not rare**.
  Our live runs total roughly a dozen queries against a small, clean, purpose-
  built corpus. **At a 4–9% rate, a dozen queries is far too few to expect
  one** — the absence is what the sample size predicts, not evidence the
  problem does not exist.

  What is verified instead: the check catches **100%** of deliberately
  corrupted cases, and a mutation that disables it is caught by the test suite.
  The path is exercised; the wild has not yet supplied a specimen.

  *Sources: [RAGTruth/benchmark reporting](https://presenc.ai/research/ai-hallucination-rate-benchmarks-2026) · [reference-hallucination study](https://arxiv.org/html/2604.03173v1)*
- **No grounding floor** — weak retrieval still reaches the model.
- **No consumption limits** — no rate limit, cost ceiling, or max input length.
- **No per-user retrieval access control** — correct for one team, wrong for
  two sharing an instance.
- **Semantic verification (rubric 3)** — the design direction is a small local
  NLI model rather than a judge, precisely because judges in this category are
  overwhelmingly unvalidated.

- **The retrieval evaluation cannot separate its four methods.** All four score
  1.000 on Hit@5 and the top two are 0.005 apart on MRR — less than one query's
  worth of rank movement across 68 queries. The comparison harness works; on an
  18-document corpus it has no resolution left to measure with. Found by peer
  review, and the README claim it invalidated has been corrected — see
  [Peer Review](Peer-Review) #1.

Full triage in [Prototype Scope](Prototype-Scope); user-facing framing in the
[Roadmap](Roadmap); external findings and responses in [Peer Review](Peer-Review).
