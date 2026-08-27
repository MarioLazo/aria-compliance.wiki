# ARIA

**A compliance assistant that checks its own answers before you see them.**

---

## Most people think a citation makes an AI answer trustworthy

It does not.

When an AI cites a source, there are three possibilities: the source says what
the answer claims, it is a real document that says something *else*, or it does
not exist. **All three look identical.**

![Three answers that look identical: one cites a source that supports it, one cites a real document that says something else, one cites a document that does not exist](images/three-answers.svg)

*"I'll check the citations"* works for one answer. It does not work for forty,
and it gets skipped exactly when it matters — under deadline, before an audit,
when the answer already sounds right.

---

## What ARIA does about it

Every answer is verified **before it reaches you**, by ordinary rules — not by
a second AI asked for an opinion.

| What you see | What it means |
|---|---|
| ✅ **Citations verified** | Every source named was genuinely retrieved. Follow any of them |
| ✅ **Verified (regenerated once)** | The first attempt cited something that was not retrieved. ARIA caught it and tried again |
| ⚠️ **Unverified** | A check failed twice. You still get the answer — it is a **draft**, and the warning names exactly what did not add up |

It warns rather than blocks. [Here is why](Why-It-Warns) — the reason comes from
a checker of ours that was itself wrong.

---

## Start here

| | |
|---|---|
| **Is it any good?** | [Status & Findings](Status) — including what it gets wrong |
| **What did reviewers say?** | [Peer Review](Peer-Review) — four reviews, and the claim one of them corrected |
| **Who is it for?** | [Who It Is For](Who-It-Is-For) |
| **What does it do?** | [The Four Modes](The-Four-Modes) |
| **What does it *not* do?** | [What It Does Not Do](What-It-Does-Not-Do) |
| **The thinking behind it** | [First Principles](First-Principles) · [What We Learned](What-We-Learned) |
| **Where it goes next** | [Vision](Vision) |
| **Run it yourself** | [Getting Started](Getting-Started) |

---

## The one number worth knowing

Any verification system invites the question *"how do you know the checking
works?"* We corrupted the data on purpose and measured whether the citation
check noticed. **It caught 100%.** A deliberately blind check, run alongside as
a control, caught **0%**.

The flat control is what makes the first number mean anything — and very little
in this field publishes either.

*Precisely: that harness covers the citation check. The other two have no
equivalent yet, and an independent review found a real defect in one of them.
[Full status](Status).*

---

## Who built this

**Mario Lazo** — co-author of *[AI Data Privacy and
Protection](https://technicspub.com/ai-data-privacy-and-protection/)* (Technics
Publications, 2024).

ARIA began as the capstone for **LLM Zoomcamp 2026** and was extended well past
it, to find out **which written principles survive contact with a running
system.** Some did — the book's *"trust nothing, verify everything"* governs the
whole design once pointed at the AI's output. Some did not, and those are
published here too: see [The Missing Layer](The-Missing-Layer).

*A demonstration of applied method on synthetic data. Not a product for sale.*

---

<details>
<summary><b>Technical detail</b> — for engineers and architects</summary>

<br>

| Document | Contents |
|---|---|
| [Design Principles](Design-Principles) | How the design traces to the book |
| [Standards Mapping](Standards-Mapping) | Scored against OWASP LLM Top 10, NIST AI RMF, the EU AI Act — with the gaps |
| [The Missing Layer](The-Missing-Layer) | Where the field moved after 2024, measured |
| [Prototype Scope](Prototype-Scope) | What ships now, what ships later |
| [Roadmap](Roadmap) · [Checklists](Release-Checklist) | Planned work and the release gate |
| [`DESIGN.md`](https://github.com/MarioLazo/aria-compliance/blob/main/DESIGN.md) | The architecture, in the repository |

**Current state:** all four stages built · 321 tests, no API key, ~2s · 12/12
mutations caught · CI green on Python 3.11 and 3.13.

</details>

---

<sub>All demonstration data is synthetic — Northfield Mutual does not exist. The evaluation corpus also includes NIST SP 800-53 Rev 5, which is real and public domain.</sub>
