# What It Does Not Do

A tool whose whole argument is *"we check things"* has an obligation to be exact
about what it does not check. An overclaimed guarantee is worse than no
guarantee, because it converts an unknown risk into a false sense of safety.

---

## The checks, and their precise scope

| Check | Verifies | Does **not** verify |
|---|---|---|
| **Citation integrity** | Every cited filename was genuinely retrieved for this question | That the cited document *supports the claim*. An answer can cite a real, retrieved document for the wrong point |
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

---

## Not built yet

Stated as gaps rather than omitted:

- **No input screening.** ARIA does not check your question for prompt-injection
  attempts before it reaches the model. Adversarial probes are run offline
  against the evaluation suite; they measure how the model responds, they do not
  stop anything.
- **No PII redaction.** Personal data you type into the query box goes to the
  model provider as typed. Treat the query box the way you would treat any
  external service.
- **No grounding floor.** If retrieval finds nothing relevant, ARIA still asks
  the model, relying on an instruction to decline. That usually works. A
  deterministic floor would be stronger and is planned.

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
