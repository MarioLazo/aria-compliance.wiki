# ARIA — Automated Regulatory Intelligence Agent

**Admission · Retrieval · Inference · Assurance**

> Ask questions of your compliance corpus and get answers you can hand to an
> auditor — because **no answer reaches you until a deterministic check has
> verified that every source it cites was actually retrieved.**

---

## The problem this solves

You are three weeks from a SOC 2 audit, or a regulatory exam, or a board
meeting. Somewhere across forty interview transcripts, six policy documents,
and a gap assessment memo is the answer to *"what did we say about vendor AI
risk?"* — and you know it is in there, because you were in the room.

Finding it means opening files until you recognise something. Being **sure**
means reading around it to check nothing contradicts it. And in a regulated
context, being wrong is not a bad search result — it is a compliance incident
with your name on it.

## Why not just ask ChatGPT?

Because an ungrounded answer is worse than no answer here, and a *plausible*
citation is worse still.

General-purpose assistants will happily produce a confident paragraph citing
`vendor_risk_policy.md`. Sometimes that file exists and says that. Sometimes
the file exists and says something else. Sometimes the file does not exist.
**You cannot tell which from reading the answer** — the three cases look
identical.

ARIA is built around closing exactly that gap.

---

## The core promise

Every answer carries citations, and **every citation is checked before you see
it.**

| What you see | What it means |
|---|---|
| ✅ **Citations verified** | Every source named in the answer was genuinely retrieved for your question. You can follow each one |
| ✅ **Verified (regenerated once)** | The first attempt cited something that was not retrieved. ARIA caught it, regenerated at a stronger model, and the second answer checks out |
| ⚠️ **Unverified** | A check failed twice. The answer is still shown — a check can itself be wrong — but it is a **draft**, and the warning names exactly what did not add up |

That last row is the design decision worth understanding: ARIA **warns rather
than withholds**. See [Why It Warns Instead Of Refusing](Why-It-Warns).

**The checks are ordinary Python — a regex, a set comparison, an integer
comparison.** Not a second language model asked whether the first one did well.
A model grading a model shares its blind spots and returns a confident answer
about whether a confident answer can be trusted. A set comparison cannot
hallucinate.

---

## Start here

| If you are… | Read |
|---|---|
| **A compliance, risk, or audit practitioner** | [Who It Is For](Who-It-Is-For) — the jobs it does, in your words |
| Wondering what it actually does | [The Four Modes](The-Four-Modes) — real questions, real answers |
| Deciding whether to trust it | [Why It Warns Instead Of Refusing](Why-It-Warns) and [What It Does Not Do](What-It-Does-Not-Do) |
| Curious where the design comes from | [Design Principles](Design-Principles) — mapped to *AI Data Privacy and Protection* |
| **Assessing it against OWASP / NIST / the EU AI Act** | **[Standards Mapping](Standards-Mapping)** — with the gaps |
| Interested in where the field moved after 2024 | [The Missing Layer](The-Missing-Layer) — a measured gap analysis |
| Wondering what is coming | [Roadmap](Roadmap) |
| **Reviewing the build plan** | **[Execution Phases](Execution-Phases)** — with the autonomy line |
| An engineer evaluating the design | [`DESIGN.md`](https://github.com/MarioLazo/aria-compliance/blob/main/DESIGN.md) in the repo |
| Running it | [Getting Started](Getting-Started) |
| Shipping it | [Release Checklist](Release-Checklist) · [Prototype Scope](Prototype-Scope) |

---

## Status, plainly

**Working, and honest about the gaps.** The verification stage is complete —
three checks, all running on every request. The input-screening stage is not
built: ARIA does not yet screen what you send *in* for injection attempts or
personal data.

That is stated here rather than buried, because a tool whose entire argument is
"we check things" has no business overstating what it checks. The full node-level
status is on the [Roadmap](Roadmap).

Everything in the bundled demo corpus is **synthetic**. Northfield Mutual does
not exist.
