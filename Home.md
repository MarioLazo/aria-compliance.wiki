# ARIA

**An AI assistant for compliance teams that checks its own answers before showing them to you.**

---

## Most people think a citation makes an AI answer trustworthy

It does not. And the reason is more uncomfortable than "AI sometimes gets
things wrong."

When an AI assistant gives you an answer with a source attached, there are
three possibilities. The source says what the answer claims. The source is a
real document that says something *else*. Or the source does not exist at all.

**All three look identical.**

![Three answers that look identical: one cites a source that supports it, one cites a real document that says something else, one cites a document that does not exist](images/three-answers.svg)

## Why that is worse than it sounds

The natural instinct is *"then I will check the citations."* That works for one
answer. It does not work for forty, and it does not work at the speed people
actually use these tools.

Worse, the checking gets skipped exactly when it matters most — under deadline,
before an audit, when the answer already sounds right. **A fluent answer with a
plausible source is the most convincing artifact a system can produce, and
convincingness is uncorrelated with correctness.**

For most uses that is an annoyance. For a compliance team it is a professional
risk: an auditor follows the citation, finds it does not support the claim, and
the conversation stops being about your controls and starts being about whether
your evidence can be trusted.

## What we built

ARIA answers questions about your own documents — policies, interview notes,
governance records — and **verifies every answer before you see it.**

The verification is ordinary software: it checks that each source the answer
names was genuinely used to produce it. If something does not add up, ARIA
tries again automatically, and if it still does not add up, it shows you the
answer **with a plain warning saying exactly what failed.**

You always get an answer. You always know whether it checked out.

### What happens to your question

```mermaid
flowchart LR
  Q["Your<br/>question"] --> A{"Screened<br/>on the way in"}
  A -->|"looks like misuse"| R["Refused<br/><i>nothing is sent</i>"]
  A -->|"cleared<br/>(personal data removed)"| RET["Relevant passages<br/>found in your documents"]
  RET --> INF["An answer is drafted"]
  INF --> AS{"Every source it<br/>names is checked"}
  AS -->|"checks out"| OK["Answer shown<br/><b>✓ verified</b>"]
  AS -->|"does not"| RETRY["Answered again,<br/>stronger model,<br/>told what was wrong"]
  RETRY --> AS2{"Checked again"}
  AS2 -->|"checks out"| OK
  AS2 -->|"still does not"| WARN["Answer shown<br/><b>⚠ with a warning<br/>saying what failed</b>"]

  style OK fill:#E8F3EC,stroke:#2E7D4F
  style WARN fill:#FDF3E7,stroke:#C87F0A
  style R fill:#FBEAE8,stroke:#C0392B
```

**Nothing is hidden from you, and nothing is silently trusted.**

## Who built this, and why

**Mario Lazo** — co-author of *[AI Data Privacy and Protection: The Complete
Guide to Ethical AI, Data Privacy, and
Security](https://technicspub.com/ai-data-privacy-and-protection/)* (Technics
Publications, 2024, foreword by Bill Inmon).

ARIA is where that writing gets tested. It began as the capstone project for
**LLM Zoomcamp 2026** and was then extended well past the coursework into a
working system — deliberately, because the interesting question is not whether
principles sound right on a page. It is **which of them survive contact with a
running system, and what they cost when they do.**

Some survived intact. The book's zero-trust principle — *"trust nothing, verify
everything"* — turned out to govern the whole design once it was pointed at the
AI's output rather than at a network.

Some did not survive contact unchanged, and those are documented here too. A
measured analysis of the book found that **"prompt injection" appears zero
times in its 105,843 words** — not an error, but a dating gap, since the
vocabulary of AI application security settled after the manuscript closed. That
finding is published on this wiki rather than quietly omitted, because a
project about verification that hides its own gaps is teaching the opposite of
what it says.

The same applies to the system. Every check states what it does **not** catch,
every unbuilt part is listed as unbuilt, and one claim this project made about
its own novelty was withdrawn the same day a competitive check disproved it.

*This is a demonstration of applied method, built on synthetic data. It is not
a product for sale.*

## Why this matters commercially

Industry surveys put the share of enterprise AI pilots that never reach
production at around **88%**. The most-cited blocker is not model quality — it
is **evaluation: 64% of leaders say they cannot demonstrate the system works
well enough to deploy it.**

That is the gap ARIA is built to close, and the reason the interesting part of
this project is not the AI. It is the checking.

## What makes it different

Most AI systems that check quality do it **afterwards, on a sample, in a
report**. ARIA checks **every answer, before it reaches the person asking.**

The distinction matters: sampling tells you how often you were misled last
month. Checking in the moment stops you being misled today.

![Two timelines. Sampling a few answers produces a report next month while the bad answer went unchecked. Checking every answer catches the same bad answer before anyone reads it](images/sampling-vs-every.svg)

And the checks are ordinary rules, **not a second AI grading the first.** An AI
asked to mark another AI's homework shares its blind spots and returns a
confident opinion about whether a confident answer can be trusted. A rule that
compares two lists cannot invent an answer.

---

## Start here

| If you want… | Read |
|---|---|
| **The thinking behind it** | **[First Principles](First-Principles)** — six beliefs, in plain terms |
| **What we learned building it** | **[What We Learned](What-We-Learned)** — including the things we got wrong |
| **Where it goes next** | **[Vision](Vision)** — from answering questions to assessing compliance |
| Who it is for, day to day | [Who It Is For](Who-It-Is-For) |
| What it actually does | [The Four Modes](The-Four-Modes) |
| What it deliberately does **not** do | [What It Does Not Do](What-It-Does-Not-Do) |
| Current state, honestly | [Status & Findings](Status) |

---

## Where it stands today

**Working, tested, and honest about its limits.**

| | |
|---|---|
| Every answer checked before display | ✅ |
| Questions screened for personal data and misuse | ✅ |
| Documents checked before they enter the system | ✅ |
| Records deletable and time-limited | ✅ |
| **The checks themselves independently tested** | ✅ — see below |
| Automated test suite | 247 tests, runs in about two seconds |

**The check on the checks.** A reasonable question about any verification
system is *"how do you know the checking works?"* We answered it for the
citation check by deliberately corrupting the data and measuring whether it
noticed. It caught **100%** of corrupted cases. A deliberately blind check, run
alongside as a control, caught **0%** — which is what makes the first number
mean anything.

**Stated precisely, because the distinction matters:** that harness exercises
the *citation* check. The other two checks have no equivalent harness yet — and
an independent review found a real defect in one of them that such a harness
would have caught. Building the other two is on the roadmap.

Very little in this category publishes that number at all. Publishing it also
means publishing where it does not reach.

---

## Technical detail

For engineers and architects assessing the build:

| Document | Contents |
|---|---|
| [Design Principles](Design-Principles) | How the design traces to *AI Data Privacy and Protection* (Ryan & Lazo, 2024) |
| [Standards Mapping](Standards-Mapping) | Scored against OWASP LLM Top 10, NIST AI RMF, and the EU AI Act — with the gaps |
| [The Missing Layer](The-Missing-Layer) | A measured analysis of where the field moved after 2024 |
| [Status & Findings](Status) | Test results, measurements, and the gotchas |
| [Prototype Scope](Prototype-Scope) | What ships now, what ships later, and why |
| [Roadmap](Roadmap) · [Checklists](Release-Checklist) | Planned work and the release gate |
| [Getting Started](Getting-Started) | Run it yourself |
| [`DESIGN.md`](https://github.com/MarioLazo/aria-compliance/blob/main/DESIGN.md) | The architecture, in the repository |

---

<sub>All bundled demonstration data is synthetic. Northfield Mutual does not exist.</sub>
