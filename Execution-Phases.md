# Execution Phases

> **Status:** for review · **Updated:** 2026-08-23
> **Decided:** ARIA goes **public later**, and serves as the **capstone** the
> Agent Reliability Engineering course points at.

Phased so work can proceed without a decision at every step. Each phase states
what gets built **without asking** and what **stops for Mario**.

---

## The autonomy line

| ✅ Execute freely | 🔴 Stops for Mario |
|---|---|
| Anything inside `aria-compliance` — code, tests, docs, schema | **Making the repo public** — ask first, every time, show the diff, get an explicit yes |
| Anything inside `aria-compliance.wiki` | Any push to **any** public repo |
| Commit and push to the private remote | Publishing an article under his name |
| Running the stack locally with the existing keys | Spending money beyond the keys already provisioned |
| Refactors, test additions, dependency upgrades | Rewriting pushed history |
| Recording a finding, gap, or correction | Committing to a date, price, or cohort |

**Standing rule inside a phase:** if something is discovered that changes the
plan, record it and keep going. Stop only at a 🔴 line or if the *goal* of the
phase turns out to be wrong.

---

## Phase A — Close the credibility gaps  `1/5`

**Goal:** every claim in the README is enforced by code or labelled not-built,
and the Admission stage — which is in the product's own name — is no longer
empty.

| | Item | Standard | Size |
|---|---|---|---|
| ✅ | **A1** Retention, expiry, and per-answer erasure | GDPR erasure · LLM02 | S |
| ☐ | **A2** Migrate off end-of-life `google-generativeai` → `google-genai` | LLM03 | S |
| ☐ | **A3** `PIIScreen` — redact personal data before the query leaves | LLM02 | M |
| ☐ | **A4** `InjectionScreen` — refuse a hostile question at the door | LLM01 | M |
| ☐ | **A5** Ingest provenance + content screening | LLM04 | M |

**Order is dependency-driven:** A2 first so nothing is built on a dead SDK;
A3 before A4 because it establishes the Admission surface; A5 last because it
reuses the screening patterns from both.

**Exit:** all five done, CI green, and an end-to-end run showing the Admission
stage firing on a real hostile input.

**Note for A2:** the SDK's shape changed. The new API will be read from the
installed package rather than written from memory — an import that resolves and
then fails on the first real call is the expected failure mode of guessing.

---

## Phase B — Validate the checks themselves

**Goal:** answer the question a serious buyer asks second.

The first question is *"how do you know the answer is right?"* — ARIA answers
that with deterministic checks. **The second is "how do you know your checks
are any good?"** Almost nobody in the category can answer it.

This phase comes directly from
[`agentic-evals-benchmarks`](https://github.com/MarioLazo/agentic-evals-benchmarks)
Finding 6 — *mutation testing is the meta-evaluation nobody ships.*

> Software testing answered *"how do you know your tests are any good?"* forty
> years ago: **break the code and see what the tests notice.**

| | Item | Why |
|---|---|---|
| ☐ | **B1** **Swap harness** — permute which retrieved-source set goes with which answer, then re-run the checks | A check that genuinely reads the sources must flag violations. A check that does not returns **identical verdicts and moves by exactly zero** |
| ☐ | **B2** Corruption sweep across rates and seeds; publish the curve | The research already established that the naive `flip` variant is **seed-dependent and can clear a check that reads nothing**. Use `swap`, and say why |
| ☐ | **B3** Document where each check's oracle actually lives | See below — this is the honest part |
| ☐ | **B4** Publish the meta-eval results, including anything unflattering | The whole point |

### The oracle-relocation problem, stated honestly

The same research carries a caveat that lands squarely on ARIA:

> Recovering an exact oracle does not close the oracle problem; it
> **relocates it into the fixture.**

**ARIA's citation check is an exact oracle** — set membership against the
retrieval log. That is genuinely stronger than a judge. But it means the check
is **only as good as the retrieval log**. If retrieval records the wrong
sources, the check verifies confidently against the wrong ground truth.

On SWE-bench — including the *expert-reviewed* variant — 345 patches passed
while being wrong, because the tests were too narrow. **An exact oracle is
inspectable, which is progress. It is not arrival.** B3 exists to write that
down where a reader will find it, rather than letting the word "deterministic"
do work it has not earned.

**Exit:** a published meta-evaluation showing the checks move when the ground
truth is corrupted and by how much — plus a written statement of what each
check's oracle rests on.

---

## Phase C — Publish  🔴

**Every item here stops for Mario.**

| | Item | Gate |
|---|---|---|
| ☐ | **C1** Flip `aria-compliance` public | Explicit yes, naming the repo |
| ☐ | **C2** Refresh screenshots to show the assurance banner | Current ones predate it |
| ☐ | **C3** Repo description, topics, wiki linked from README | — |
| ☐ | **C4** Publish *The Missing Layer* | Under his name |
| ☐ | **C5** Profile README leads with shipped systems | — |

**One release-checklist item remains open** and should be closed or accepted
before C1: the assurance banner has not been observed firing on a *real*
fabricated citation. Tests cover it; the model has not produced one.

---

## Phase D — v2

Not before Phase C. Each is real but survivable behind a published *not-built*
label.

| Item | Standard |
|---|---|
| Grounding floor — stop before the model call when retrieval is weak | — |
| Semantic verification via a **local NLI model**, not a judge | Rubric 3 |
| Consumption limits — rate, cost ceiling, max input | LLM10 |
| Per-user retrieval access control | LLM08 |
| NIST GOVERN / MANAGE artefacts | AI RMF |

**Why a local NLI model and not an LLM judge:** 3 of 92 vendors document
validating their own judge, and the literature finds *"no judge that we
evaluated is uniformly reliable."* A small local entailment model is cheap,
inspectable, runs offline, and — the part that matters — **validatable against
a held-out set**, which is exactly what the category does not do.

---

## Other lessons carried across

From `agentic-evals-benchmarks`, applied here rather than restated:

| Lesson | How ARIA uses it |
|---|---|
| **The market buys observation, tolerates engineer-owned gates, accepts blocking when called security, and rejects imposed quality gates** | ARIA does not block. Warn-don't-withhold was argued from an engineering incident and turns out to be the commercially survivable posture |
| **Every fast-moving fact is a dated snapshot, never a current-state field** | Findings on these pages carry the date they were verified. A standards mapping without a date is worthless within months |
| **Publish the corrections next to the claim** | The withdrawn overclaim about deterministic verification being novel stays on the page, corrected in place |
| **3 of 92 validate their own judge** | Phase B exists because of this number |

---

## Sequence at a glance

```
A ──────────────► B ──────────────► C 🔴 ──────────► D
close the gaps    validate the      publish          v2
                  checks
   no gates          no gates        every item
                                     stops for Mario
```

**A and B need no decisions.** C is entirely gated. That is deliberate: the
work that can proceed without Mario is front-loaded, and everything requiring
his judgement is collected in one place rather than scattered.
