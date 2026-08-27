# What It Does Not Do

A tool whose whole argument is *"we check things"* has an obligation to be exact
about what it does not check. An overclaimed guarantee is worse than no
guarantee, because it converts an unknown risk into a false sense of safety.

---

## The checks, and their precise scope

| Check | Verifies | Does **not** verify |
|---|---|---|
| **Citation integrity** | Every cited filename was genuinely retrieved for this question | That the cited document *supports the claim*. This is not a caveat, it is **measured**: reverse one relationship in a correct answer and this check passes 100% of the results — see [Relational Inversion](Relational-Inversion) |
| **Checklist integrity** | All three required elements assessed; citations real; the summary count agrees with the rows | That `PRESENT` was the **correct call**. Only a human reading the file can judge whether the documentation is actually adequate |
| **Deadline coverage** | Every overdue / at-risk item is **mentioned** in the briefing | That it is covered **well**. The match is a deliberately blunt keyword test — it catches total omission, not thin treatment |

```mermaid
flowchart TD
  A["An answer<br/>reaches you"]
  A --> C1["Is every named source<br/>one that was actually used?"]
  A --> C2["Are all required elements<br/>addressed, and do the<br/>totals reconcile?"]
  A --> C3["Is every overdue item<br/>mentioned somewhere?"]
  A --> N1["Does the source actually<br/><b>support</b> the claim?"]
  A --> N2["Is the documentation<br/><b>adequate</b>?"]
  A --> N3["Is the coverage<br/><b>good</b>, not just present?"]

  style C1 fill:#E8F3EC,stroke:#2E7D4F
  style C2 fill:#E8F3EC,stroke:#2E7D4F
  style C3 fill:#E8F3EC,stroke:#2E7D4F
  style N1 fill:#EEEBE4,stroke:#8A8377,color:#5A554C
  style N2 fill:#EEEBE4,stroke:#8A8377,color:#5A554C
  style N3 fill:#EEEBE4,stroke:#8A8377,color:#5A554C
```

<sub>Green: checked automatically, every time. Grey: **not checked** — these
need a professional, and saying otherwise would be the most damaging thing this
project could do.</sub>

**The first row is the one most often misread.** "Every citation is verified"
means the source is real and was retrieved. It does not mean the source proves
the sentence. That is a different question — *faithfulness* — and it is measured
offline in the evaluation suite, not in the request path.

**How much does that gap matter?** It is no longer a matter of opinion. Take a
correct answer, reverse one relationship — `prior to` becomes `after` — and
change nothing else. Every value still comes from the retrieved context, the
citation still resolves, nothing is invented or negated. **The check passes
every one of them**, measured over 92 controls. In regulatory prose the
relationship *is* the requirement, so that is the difference between a control
and a finding.

→ **[Relational Inversion](Relational-Inversion)** has the experiment, the
controls that make it readable, and the two limits on what it claims.

---

## Not built yet

Stated as gaps rather than omitted:

- **No check that reads for meaning.** Every check in the request path verifies
  *provenance* or *structure* — that a citation resolves, that required elements
  are present, that totals reconcile. None of them reads an answer against its
  source and asks whether it says the same thing. This is the gap
  [Relational Inversion](Relational-Inversion) measures, and it is the largest
  one on this page.
- **No grounding floor.** If retrieval finds nothing relevant, ARIA still asks
  the model, relying on an instruction to decline. That usually works. A
  deterministic floor would be stronger and is planned.

> **Corrected 2026-08-27.** This section previously listed *"no input
> screening"* and *"no PII redaction"* as gaps. Both have been in the request
> path for some time — `PIIScreen` redacts identifiers and `InjectionScreen`
> refuses override attempts, in
> [`app/chain/admission.py`](https://github.com/MarioLazo/aria-compliance/blob/main/app/chain/admission.py).
> A page whose entire purpose is not overclaiming had drifted into
> *under*claiming, which is the same failure wearing a modest coat: either way
> the page was not describing the system.

See the [Roadmap](Roadmap).

---

## Structural limits

- **It answers only from your corpus.** Not the internet, not the model's
  training data. A question your documents do not cover gets "the context does
  not contain the answer" — which is the correct result.
- **Retrieval can miss.** If the right passage is not retrieved, no downstream
  check can rescue the answer. Verification confirms the answer used what it was
  given; it cannot know what it was not given.
- **Every output is a draft for a human.** Nothing here is a filing, an opinion,
  or a control. ARIA compresses hours of searching into seconds of reading —
  the reading is still yours.
- **It is not a system of record.** It reads documents and structured deadline
  data that something else maintains.

---

## Why this page exists

Because the alternative is a feature list that quietly implies more than it
delivers, and because the failure mode of a compliance tool is not *"it did not
help"* — it is *"someone trusted it further than it earned."*
