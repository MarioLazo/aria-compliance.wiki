# Who It Is For

ARIA is built for the person who has to **defend an answer**, not just find one.

If nobody will ever ask you *"where did that come from?"*, you do not need this
tool — a general assistant is faster. If someone will, the difference between
"I found it" and "I can show you" is the entire job.

---

## Three people, three jobs

### 1 · The Compliance Program Manager

**Their week:** collecting evidence for an audit, mapping controls to criteria,
answering the auditor's follow-up questions before they become findings.

**What goes wrong today:** the evidence exists across interviews and policies
they personally sat through. Reconstructing it means re-reading. When an
auditor asks a question at 4pm, "I'll get back to you" costs a day.

**What they ask ARIA:**
> *"What encryption do we use for data in transit to the website?"*
> *"What SOC 2 evidence do we require from third-party vendors?"*

**Why the verification matters to them specifically:** an auditor will follow
the citation. If it points at a document that does not support the claim, the
conversation stops being about encryption and starts being about whether the
evidence process is trustworthy.

---

### 2 · The Risk or Audit Lead preparing board reporting

**Their week:** turning the current state of a remediation programme into
something a board committee can act on in ten minutes.

**What goes wrong today:** a board report is assembled from memory and a
spreadsheet. The failure mode is not a wrong sentence — it is a **missing**
one. An item slipped, nobody mentioned it, and the omission is discovered by
the regulator rather than the board.

**What they ask ARIA:**
> *"SOC 2 readiness status for the audit committee"*

**Why the verification matters to them specifically:** ARIA reads the structured
deadline data **independently of anything the model wrote** and checks that
every overdue and at-risk item is actually named in the draft. Silently omitting
a slipping item from a board report is itself a governance failure — so it is
checked against the data, not trusted to the instruction that asked for it.

---

### 3 · The reviewer preparing loan files for a regulatory exam

**Their week:** confirming that every file an examiner might pull has the three
required documentation elements, and that any gap is a *documented* deviation
rather than an oversight.

**What goes wrong today:** file-by-file review is slow and inconsistent, and
the summary count at the end of a review is written by hand.

**What they ask ARIA:**
> *"Review the Riverside Construction loan file for documentation completeness"*

**Why the verification matters to them specifically:** ARIA checks the model's
own arithmetic. If the answer lists three elements and then summarises
*"2 of 3 documented, 1 exception"* when the rows say something else, that is
caught before you read it. **The summary line is the part a reviewer skims** —
and the number that gets carried into an exam response.

---

## The one thing all three share

None of them can use an answer they cannot trace.

That is why ARIA's design puts the check **in the request path** rather than in
a quality report someone reads later. A verification that runs after the fact
tells you how often you were misled. A verification that runs before the answer
appears stops you being misled this time.

---

## Who it is *not* for

- **Anyone wanting a general research assistant.** ARIA only answers from the
  corpus you give it. Ask it something the documents do not cover and it will
  say so — that is correct behaviour, not a limitation to work around.
- **Anyone needing a system of record.** ARIA reads your documents; it does not
  own them, version them, or track remediation state. It reads deadline data
  someone else maintains.
- **Anyone who needs the answer to be final.** Every mode produces a **draft for
  a human**. See [What It Does Not Do](What-It-Does-Not-Do).

---

## A note on privacy, because it is a compliance tool

Interview transcripts contain personal, often un-consented, third-party voices —
exactly the data a compliance-minded design should not treat casually.

The repository ships with **synthetic** transcripts so it is fully reproducible
without exposing anyone. A real corpus goes in a git-ignored directory and is
never committed.

**Stated honestly:** ARIA does not yet screen the *questions you type* for
personal data before they reach a model provider. That work is on the
[Roadmap](Roadmap) and is not done. Today, treat your query box the way you
would treat any external service.
