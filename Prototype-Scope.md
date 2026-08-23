# Prototype Scope — what ships now, what ships later

> **Decision page.** The gap analysis is complete. This triages every known gap
> into **v1 (publish)**, **v2**, or **documented-not-built**.

The governing rule: **ARIA claims assurance expertise, so a gap that makes that
claim look naive is ship-blocking. A gap that merely limits usefulness is not.**

---

## The triage

### 🔴 v1 — ship-blocking

Each of these is a place where **the claim and the code disagree**. Publishing
with them open is the one failure mode that costs credibility rather than
features.

| # | Gap | Standard | Why ship-blocking | Size |
|---|---|---|---|---|
| 1 | **No query retention or delete path** — every query and answer stored forever | GDPR erasure · LLM02 | It is the book's own Right to Erasure, unimplemented, in a system co-authored by one of its authors | **S** |
| 2 | **Ingest has no provenance or content screening** — indirect prompt injection | LLM04 | A RAG system claiming security awareness with the RAG-specific attack wide open | **M** |
| 3 | **No input screening** — direct prompt injection | LLM01 | The Admission stage is in the product's *name*. Shipping ARIA with an empty A is the gap people will notice first | **M** |
| 4 | **No PII screening on the query** | LLM02 | The README calls privacy a design constraint. Today that is true of stored documents and false of typed questions | **M** |
| 5 | **End-of-life SDK on the critical path** — `google-generativeai` | LLM03 | An unmaintained dependency in a security-positioned repo | **S** |

**v1 = the Admission stage exists, the corpus is not a trust hole, and data does
not accumulate forever.** That makes the four-stage name honest and the security
posture defensible.

### 🟡 v2 — real, not ship-blocking

Limits usefulness or breadth. Each is documented as not-built, which is
sufficient for a published prototype.

| Gap | Standard | Why it can wait |
|---|---|---|
| **Grounding floor** — weak retrieval still reaches the model | — | A cost and quality win, not a credibility gap. The prompt instruction usually holds |
| **No rate limit or cost ceiling** | LLM10 | Real, but a self-hosted single-team tool is not the exposure a hosted service is |
| **No per-user retrieval access control** | LLM08 | Correct for one team. Blocks multi-tenant use — which is a v2 use case, not a v1 one |
| **Semantic citation verification** (rubric 3 — does the source *support* the claim) | — | Genuinely needs entailment. See below |
| **NIST GOVERN / MANAGE artefacts** — incident response, decommissioning, named owner | NIST AI RMF | Paperwork written against real measurements. Better done once, later, than badly now |

### ⚪ Documented, not planned

| Item | Why |
|---|---|
| Multi-turn injection defence | ARIA is single-turn with no conversation memory — the class is removed by construction, not by a control |
| Agent/tool sandboxing | ARIA has no tool-calling surface at all. OWASP LLM06 satisfied by construction |
| ISO 42001 certification | A management-system standard for an *organisation*, not a repository. Relevant to a deployer, not to this codebase |

---

## The three rubrics — where ARIA stops, and why

Citation verification has a settled three-part taxonomy. Being precise about
which parts ARIA does is more valuable than claiming all three.

| Rubric | Question | ARIA | Method |
|---|---|:--:|---|
| **1 · Structural** | Did the model emit a citation in the expected shape? | ✅ | Regex, provider-format agnostic |
| **2 · Resolvability** | Does the citation name a source that was actually retrieved? | ✅ | Set comparison against the retrieval result |
| **3 · Semantic** | Does the cited passage actually **support** the claim? | ❌ | Requires entailment |

**Rubrics 1 and 2 are deterministic and are not a novel technique** — vendors do
this. ARIA's difference is **placement**: these run in the request path on every
answer, with a corrective retry and a user-facing verdict, rather than as
offline eval sampled at production traffic.

**Rubric 3 is the honest frontier.** The default industry answer is an LLM
judge — and in a survey of 92 evaluation vendors, **3 documented any validation
of their own judge.** The published literature agrees: *"no judge that we
evaluated is uniformly reliable."*

*(The vendor survey is unpublished research and cannot be linked here. The
figure is stated as an unverifiable claim rather than dressed as a citation.)*

**The design direction for v2:** a small, local **NLI / entailment model** rather
than an LLM judge. Cheap, inspectable, runs offline, and — critically —
**validatable against a held-out set**, which is exactly what the category does
not do. That is a roadmap item, not a claim.

---

## v1 build order

Dependency- and risk-ordered, not size-ordered:

1. **Retention + delete** *(S)* — independent of everything, closes the loudest
   principle gap
2. **SDK migration** *(S)* — do it before building on top of a dead dependency
3. **`PIIScreen`** *(M)* — the `effective_query` seam already exists and is
   tested; nothing writes to it
4. **`InjectionScreen`** *(M)* — first real consumer of `HALT`; reuses the
   Admission surface `PIIScreen` establishes
5. **Ingest provenance + screening** *(M)* — largest, and benefits from the
   screening patterns established in 3 and 4

Each follows the [definition of done](Release-Checklist): behaviour, surface,
telemetry, harness, measurement, and a published statement of what it does
**not** catch.

---

## What "working prototype" means here

Not feature-complete. **Honest and defensible:**

- Every claim in the README is enforced by code, or labelled as not-built
- The four stages in the name all exist
- No known gap where a reader could say *"it claims assurance and left the front
  door open"*
- Every limit published before someone else finds it

See [Standards Mapping](Standards-Mapping) for the full assessment and
[Roadmap](Roadmap) for the user-facing framing.
