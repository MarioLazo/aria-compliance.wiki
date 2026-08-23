# ARIA

**An AI assistant for compliance teams that checks its own answers before showing them to you.**

---

## The problem in one paragraph

AI assistants sound confident whether or not they are right. Ask one a question
about your policies and it will give you a fluent answer with a source
attached. Sometimes the source says what the answer claims. Sometimes it says
something else. Sometimes the source does not exist at all. **You cannot tell
which from reading the answer** — all three look identical.

For most uses that is an annoyance. For a compliance team it is a professional
risk: an auditor follows the citation, finds it does not support the claim, and
the conversation stops being about your controls and starts being about whether
your evidence can be trusted.

![Three answers that look identical: one cites a source that supports it, one cites a real document that says something else, one cites a document that does not exist](images/three-answers.svg)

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
| Automated test suite | 232 tests, runs in about two seconds |

**The check on the checks.** A reasonable question about any verification
system is *"how do you know the checking works?"* We answered it by deliberately
corrupting the data and measuring whether the checks noticed. They caught
**100%** of corrupted cases. A deliberately blind check, run alongside as a
control, caught **0%** — which is what makes the first number mean anything.

Very little in this category can show that number at all.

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
