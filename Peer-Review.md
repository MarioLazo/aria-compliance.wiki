# Peer review, and what we did about it

> **Reviewed:** LLM Zoomcamp 2026 capstone peer review, four reviewers.
> **Recorded:** 2026-08-26.

Four people read this project and wrote back. This page records what they
said, what we agreed with, what we declined, and what actually changed. It
exists because a project whose entire claim is *"the checking is real"* cannot
also be a project that quietly files its own review.

One of the four findings changed a published claim. That one is first.

---

## 1 · The retrieval evaluation cannot tell the four methods apart

**What the reviewer said:**

> All four methods hit 1.000 on Hit@5, so the right read isn't "hybrid won",
> it's that your eval can't tell these methods apart at all. Re-ranking only
> reorders candidates, so with the correct document already at rank 1 every
> time your eval gives it no room to help.

**Verdict: accepted in full. This was the most useful sentence in the review.**

The README reported a four-way comparison and concluded that `hybrid+rerank`
"wins outright" while `text` and `vector` alone "underperform it." Checked
against the numbers, that conclusion does not hold:

| Method | Hit@5 | MRR@5 | Recall@5 |
|---|---:|---:|---:|
| text (BM25) | 1.000 | 0.912 | **1.000** |
| vector | 1.000 | 0.885 | 0.933 |
| hybrid | 1.000 | 0.910 | 0.983 |
| hybrid+rerank | 1.000 | 0.917 | **1.000** |

BM25 alone ties the winner on Hit@5 **and** Recall@5. The entire margin is
**0.005 MRR**. On 68 queries, moving one single query from rank 2 to rank 1 is
worth 0.5 / 68 = **0.0074** — so the winning margin is smaller than one
query's worth of rank movement. That is noise reported as a result.

**Why the ceiling is structural, not bad luck.** The sample corpus is 18
documents. Top-5 is therefore **28% of the entire corpus** — Hit@5 = 1.000 is
close to guaranteed by arithmetic before any retrieval method is chosen. And
46 of the 68 ground-truth queries have exactly one relevant document, which
collapses Recall@5 into Hit@5 for two-thirds of the set. Only MRR has any
headroom left, and it has 0.005 of it.

**The honest reading:** all four methods saturate this evaluation. Re-ranking
is implemented and correct; this eval gives it nothing to fix, because the
right document is already at rank 1.

**What changed:** the README's retrieval section no longer names a winner. It
now states that the evaluation cannot separate the four methods, and shows the
0.005-versus-0.0074 arithmetic so a reader can check the claim rather than
take it. [Status](Status) records the same finding.

**What would be required to give re-ranking room to show up** — recorded
because understanding *why* the evaluation saturated is the useful half of
this finding:

- **Paraphrased queries that do not reuse the document's own wording.** The
  current set does reuse it. *"What are the three subnet tiers in the hosting
  VPC?"* is asked of a document that names three subnet tiers, in those words.
  That is a lexical gimme, and it is also why BM25 looks so strong — a
  keyword method rewarded for keyword overlap the query handed it.
- **Multi-answer queries where the ordering matters.** There is exactly one
  three-document query in 68. Raise that distribution and Recall@5 and nDCG
  start discriminating between methods.
- **Or a lower `k`.** At 18 documents, `k=5` has no headroom. `k=1` and `k=3`
  would separate the methods on the corpus that exists today, at zero cost —
  retrieval never calls an LLM.

This is the same lesson as [What We Learned](What-We-Learned) #1, arriving
from a new direction: **a metric that everything passes is not a passing
grade, it is a broken metric.** A ceiling effect and a success look identical
in a results table, which is exactly the failure mode this project claims to
be about. We caught it in the assurance layer and missed it in our own
evaluation.

---

## 2 · "The requirements pull several GBs of GPU libraries"

**What the reviewer said:** use a lighter encoder runtime such as ONNX on CPU
instead of pulling multi-gigabyte GPU wheels.

**Verdict: the diagnosis is right, the location is not — and the narrow
version of it is a real finding.**

The encoder is **already ONNX on CPU** and always has been.
[`app/embedder.py`](https://github.com/MarioLazo/aria-compliance/blob/main/app/embedder.py)
runs `all-MiniLM-L6-v2` through `onnxruntime` with an explicit
`CPUExecutionProvider`, and BM25 sparse vectors come from `fastembed`. No
PyTorch, no CUDA, on the path that runs for every query.

One dependency pulls the weight, and the reviewer was right that something
did: the **cross-encoder re-ranker**.
[`app/rerank.py`](https://github.com/MarioLazo/aria-compliance/blob/main/app/rerank.py)
imports `sentence_transformers.CrossEncoder`, and `sentence-transformers`
requires `torch`. On `linux/amd64` that resolves to the default PyPI wheel
plus the `nvidia-*` CUDA wheels — several gigabytes, for a model that runs on
CPU and re-orders twenty passages.

**What changed:** the README now states plainly that the embedder is ONNX on
CPU by design, and names the cross-encoder's `torch` dependency as the one
known exception — so the next reader does not have to infer either from a flat
`requirements.txt`. The dependency itself is recorded as a known issue, not
yet changed.

**Worth naming:** the reviewer read `requirements.txt` and reasoned correctly
from what it showed. `onnxruntime` and `sentence-transformers` sitting in one
flat list gives no indication that the first is the hot path and the second
runs once per query on twenty passages. The confusion was the file's fault,
not the reader's.

---

## 3 · "The sample corpus is quite small"

**What the reviewer said:** retrieval evaluation makes more sense against a
large corpus — is there a larger one?

**Verdict: the observation is correct. The proposed fix is declined, on
purpose, and here is the reasoning.**

There is no larger corpus. `data/sample/` is 18 synthetic documents and
`data/real/` is deliberately empty and git-ignored — the design forbids
committing real material, and there is no private corpus being quietly
evaluated against instead. The public number is the only number.

The reviewer is right that 18 documents is why finding #1 happened.

**More documents of the same shape is not the fix we want.** Padding the
corpus with additional markdown would raise the document count and change
nothing about what ARIA can actually be pointed at — the binding constraint is
not *how many* documents it can read but *which kinds*, and ingestion reads
`*.md` and nothing else today. That is a real limitation and it is recorded as
one.

**The honest caveat, stated because declining a proposed fix does not make its
reason go away:** every retrieval number on this project is measured against
18 short synthetic markdown files and should be read that way. It is a
demonstration that the evaluation harness works, not a claim about production
retrieval quality.

---

## 4 · "It was difficult locating your project from the repo"

**What two reviewers said:** the submission pointed somewhere that made the
project hard to find; one asked outright for the branch, subfolder, or repo
URL of the actual submission.

**Verdict: accepted, and it was a submission-link problem, not a code
problem.**

ARIA has been its own standalone public repository —
[`MarioLazo/aria-compliance`](https://github.com/MarioLazo/aria-compliance) —
since **2026-08-23**. Two reviewers landed somewhere else and were reviewing
around a project they could not fully see.

**Status of the fix:** nothing in the code moved, and nothing needs to. The
correct and canonical URL is
[`github.com/MarioLazo/aria-compliance`](https://github.com/MarioLazo/aria-compliance);
any link pointing elsewhere is stale.

**The transferable lesson:** two of four reviewers spent their attention on
navigation instead of on the work, and one of them still found finding #1
anyway. Reviewer attention is the scarcest input a project gets, and a wrong
URL spends it on nothing.

---

## 5 · What was praised — recorded, no action

Kept for the record, and because knowing which parts landed is as useful as
knowing which did not:

- **The 68-query, four-method retrieval evaluation** and the dual-provider
  LLM-as-judge comparison — named as evidence rather than assertion. (Finding
  #1 is a correction to the *conclusion* drawn from it, not to its existence.)
- **The MCP integration.**
- **The citation-integrity and prompt-injection probes** — "production systems
  would definitely have security probes."
- **The measured Claude-versus-Gemini provider comparison**, and choosing the
  more token-efficient model once quality was shown to be comparable.
- **Publishing the bugs.** Both the citation-regex mismatch across providers
  and the query-rewrite dropping entity names were called a standout,
  specifically because most projects hide them. That is
  [`LESSONS_LEARNED.md`](https://github.com/MarioLazo/aria-compliance/blob/main/LESSONS_LEARNED.md)
  doing its job.

One reviewer explicitly confirmed a judgement this project had made
nervously: **publishing a re-ranking result that did not win costs nothing.**
The best-practices criterion is awarded for implementing re-ranking, not for
re-ranking winning. Finding #1 goes further in the same direction — the
result was not a loss either, it was a measurement with no resolution.

---

## Where each finding stands

| # | Finding | Accepted? | Shipped? |
|---|---|---|---|
| 1 | Retrieval eval cannot separate the four methods | **Yes, in full** | **README claim corrected** — it no longer names a winner. Also recorded on [Status](Status) |
| 2 | Multi-GB GPU wheels in `requirements.txt` | **Yes, narrowed** — the embedder was already ONNX/CPU; the cross-encoder is the real one | **README now states the runtime and names the exception.** The dependency is recorded as a known issue, not yet changed |
| 3 | Corpus too small | **Observation yes** — it is the reason finding #1 happened | Recorded as a limitation. More markdown is not the fix |
| 4 | Project hard to locate | **Yes** | Nothing to change in code; the standalone repo is the canonical link |
| 5 | Praise | — | No action |

---

## Related

- [What We Learned](What-We-Learned) — the build-time lessons this extends
- [Status & Findings](Status) — including what it still gets wrong
- [What It Does Not Do](What-It-Does-Not-Do) — the limitations, stated plainly
