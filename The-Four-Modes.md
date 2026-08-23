# The Four Modes

One corpus, four ways to interrogate it. They map to what a compliance
practitioner actually does in a week: **investigate**, **evidence**, **report**,
**review**.

Every example below is a real query against the bundled synthetic corpus.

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

**Nothing is hidden from you, and nothing is silently trusted.** The same path
runs for all four modes.

---

## 💬 Chat — investigate

**When you use it:** an auditor asked a question, or you need to remember what
was decided.

> *"What encryption do we use for data in transit to the website?"*

You get a grounded answer with the source filename cited inline, plus an
expandable panel showing every passage that was actually retrieved and how
strongly it matched. **Fastest mode** — it runs on the cheaper model tier by
default, because you are reading it interactively.

**Checked before you see it:** every cited filename was genuinely retrieved.

---

## 📌 Evidence — build the trail

**When you use it:** you need to show an auditor the words, not your summary of
them.

> *"evidence our incident response plan is tested annually"*

You get a bulleted list of **verbatim quotes**, each in quotation marks with its
source. Deliberately not paraphrased — an auditor needs the original wording,
and a summary is a claim about a document rather than the document.

**Checked before you see it:** every cited filename was genuinely retrieved.

---

## 📋 Briefing — report upward

**When you use it:** a committee or board needs the current state in a form
they can act on.

> *"SOC 2 readiness status for the audit committee"*

You get a 4–6 section outline, each section with tight decision-ready bullets
grounded in the corpus and cited.

**Checked before you see it:** citations, **plus deadline coverage.** ARIA reads
the structured remediation data — owner, target date, status — independently of
whatever the model wrote, and confirms that every **overdue** and **at-risk**
item is named somewhere in the draft.

> This is the check worth understanding. The dangerous failure in a board report
> is not a wrong sentence, it is a missing one. A model asked to "call out
> overdue items" usually does. *Usually* is not a control.

---

## 🏦 Underwriting — review against a checklist

**When you use it:** confirming a loan file is exam-ready.

> *"Review the Riverside Construction loan file for documentation completeness"*

You get three lines — one per required element — each tagged **PRESENT**,
**EXCEPTION**, or **DOCUMENTED DEVIATION** with a citation, then a summary
count.

```
- Repayment Source Analysis: PRESENT [underwriting_loan_riverside_construction.md] — coverage verified
- Cash Flow Analysis: EXCEPTION — projections not refreshed since origination
- Collateral Valuation: PRESENT [underwriting_loan_riverside_construction.md] — independent appraisal, dated
Overall: 2 of 3 elements documented, 1 exception(s), 0 documented deviation(s).
```

**Checked before you see it:** citations, **plus structure and arithmetic.**
All three required elements must be assessed; every PRESENT claim must cite a
retrieved source; and the *Overall* line must agree with the rows above it.

> A self-contradicting count is the failure that survives proofreading. The
> summary is what gets skimmed, and its number is what reaches the exam
> response. Comparing two integers catches what no amount of prose review does.

**One design detail:** this mode deliberately skips the query-rewriting step
that the other three use. Rewriting generalises a question to retrieve better —
which is exactly wrong when the question names a specific borrower. Generalising
*"the Riverside Construction loan file"* retrieves a different file, confidently.

---

## What happens when a check fails

Identical in every mode:

1. **First failure** → ARIA regenerates once at a stronger model tier, **telling
   the model what was wrong** — which citation it invented, which element it
   skipped, which overdue item it omitted. A retry with no feedback is a re-roll
   of the same dice.
2. **Second failure** → the answer is shown **with a warning above it**, naming
   precisely what did not check out.

You are never silently served an unverified answer, and you are never denied one
because a checker had an opinion. See
[Why It Warns Instead Of Refusing](Why-It-Warns).
