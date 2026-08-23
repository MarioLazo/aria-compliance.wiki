# Why It Warns Instead Of Refusing

## The obvious design is to block the answer. It is the wrong one.

If a check says an answer is suspect, surely you withhold it? That is the
instinct, it sounds like the responsible choice, and **it quietly hands a piece
of software the authority to decide what you are allowed to see.**

The question nobody asks first is: *what happens when the checker is the thing
that is wrong?*

We know the answer, because it happened here.

---

## What happened

An early version of the citation checker reported that one model provider was
**hallucinating citations in 40% of answers**.

The answers were correct. **The checker was wrong.**

The two providers format multi-source citations differently. One writes
`[a.md][b.md]` — separate brackets per file. The other writes `[a.md, b.md]` —
comma-joined in one. The checker's pattern only understood the first style, so
every correctly-cited answer from the second provider was read as a fabrication.

It was invisible until someone sat and read the output.

---

## What that means for the design

A validator that is itself wrong is not a hypothetical risk here. It has
happened, in this codebase, and it looked exactly like a real finding.

So consider what each design does when the checker is wrong:

| Design | When the checker is right | When the checker is **wrong** |
|---|---|---|
| **Refuse** | Correct — you are protected | Your work is destroyed silently. You asked a real question and got nothing, for a reason that was not true |
| **Warn** | Correct — you are told exactly what is suspect and can verify it in seconds | You are briefly inconvenienced by a false alarm you can immediately dismiss |

**The asymmetry is the whole argument.** A false alarm costs you thirty seconds.
A false refusal costs you the answer, and you never learn it was available.

```mermaid
flowchart TD
  C{"The checker<br/>says the answer<br/>is suspect"}

  C --> R1["<b>Design A — refuse</b>"]
  C --> R2["<b>Design B — warn</b>"]

  R1 --> A1["Checker was right:<br/>you are protected ✓"]
  R1 --> A2["Checker was wrong:<br/><b>your work is gone,</b><br/>and you never learn<br/>the answer existed"]

  R2 --> B1["Checker was right:<br/>you are told what is<br/>suspect and check it ✓"]
  R2 --> B2["Checker was wrong:<br/>a false alarm you<br/>dismiss in seconds"]

  style A1 fill:#E8F3EC,stroke:#2E7D4F
  style B1 fill:#E8F3EC,stroke:#2E7D4F
  style B2 fill:#FDF3E7,stroke:#C87F0A
  style A2 fill:#FBEAE8,stroke:#C0392B
```

Only one of those four boxes is genuinely bad — and it belongs to the design
that looks safer.

---

## Checked afterwards, or checked before you see it

![Two timelines. Sampling a few answers produces a report next month while the bad answer went unchecked. Checking every answer catches the same bad answer before anyone reads it](images/sampling-vs-every.svg)

Sampling audits the past. Checking in the moment changes what happens next.

---

## What makes the warning useful rather than noise

- **It names specifics.** Not "verification failed" but *"it cited ghost.md,
  which was not among the sources retrieved for this question."*
- **It renders above the answer**, not below. A caveat underneath a six-section
  briefing is a caveat nobody reaches.
- **It only appears after a retry.** ARIA regenerates once, with a correction,
  before it warns — so the warning means "this failed twice", not "this failed".
- **A verified answer says so too.** You get a positive confirmation, which is
  what makes the absence of one meaningful.

---

## The honest counter-argument

For a sufficiently high-stakes workflow, refusing is defensible. If an answer
could go straight into a regulatory filing with no human in between, a hard stop
is the safer default.

ARIA assumes there is a human in between — every mode produces a **draft for
review**, which is stated in [What It Does Not Do](What-It-Does-Not-Do). If that
assumption does not hold for your workflow, this is the design decision to
revisit first.
