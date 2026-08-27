# Relational Inversion

> **The failure every citation check passes.** An answer where every value comes
> from the retrieved context, every citation resolves, groundedness scores ~0.99
> — and the relationship between the values is reversed, so the answer states
> the opposite of its source.

![Precise but Wrong. Two answers, identical but for one word: the control says review content prior to posting, the answer says after. Four checks run on both — the citation resolves to a retrieved document, every value appears in the source, nothing is invented or negated, groundedness scores 0.99 — and all four pass on both. Only the final row, whether the answer says what the control says, tells them apart, and nothing in the request path reads it.](images/relational-inversion.svg)

---

## The Meaning Gap, inside a single answer

Two axes. **Run** — can it execute reliably? **Reason** — is it reasoning about
the right problem? The dangerous quadrant is high Run and low Reason: *precise
but wrong.*

An inverted answer lives there:

| axis | verdict |
|---|---|
| **Run** | retrieval hit ✅ · citation resolves ✅ · nothing hallucinated ✅ · groundedness ~0.99 ✅ |
| **Reason** | ❌ **states the opposite of its source** |

Every instrument on the dashboard reads fine.

**And ARIA's own assurance layer was measuring only the Run axis** — three
deterministic checks, all of them verifying provenance or structure, none
reading for meaning. That is the exact failure the Meaning Gap exists to name,
found in the system built by the person who uses the framework. It is why this
page is here rather than quietly absent.

---

## Why anyone went looking

Not from an engineering intuition. **From the difference between what an
engineer asks and what a compliance reviewer asks.**

An engineer asks *did the model make something up?* That is the question
citation integrity answers, and it answers it well — models genuinely do invent
citations.

Someone who works with control language asks something else: *does this answer
match the clause, and can I defend that reading?*

**Control language is interpreted, not merely retrieved.** A clause and its
identifier are what an auditor argues over — whether the system is in scope for
this control, whether "review" means what the organisation says it means,
whether the timing obligation was actually met. The exact wording carries the
interpretation, and **the relationship inside the clause is usually the part in
dispute.**

> "Review before posting" and "review after posting" are not two phrasings of
> one requirement. **They are a control and a finding.**

<sub>This framing is drawn from working with control and audit language, not
from a formal study — practitioner judgment, stated as such. The measurement
below is what tests it.</sub>

---

## Why the check cannot see it

| | fabricated citation | relational inversion |
|---|---|---|
| What changed | the *source* is fake | the *relationship* is reversed |
| Where the lie lives | in the provenance | in the meaning |
| Invented content | yes | **none — every word is in the source** |
| Citation resolves | no | **yes** |
| Caught by citation integrity | **yes** | **no** |

**There is nothing foreign to detect.** No invented entity, no altered number,
no added "not", no broken citation. Every token in the inverted sentence appears
in the source. Only the arrangement changed.

This is also why *"the model is grounded"* is weaker reassurance than it sounds.
Groundedness measures whether an answer's values trace back to the retrieved
context. In an inverted answer, every one of them does.

---

## The measurement

92 cases across 89 controls, generated from the NIST SP 800-53 catalogue —
correct by construction, because in OSCAL the control statement *is* the answer.

| | honest | swapped | **inverted** |
|---|---:|---:|---:|
| Citation integrity | 0% | **100%** | **0%** |
| blind checker *(control)* | 0% | 0% | 0% |
| LLM judge, faithfulness /5 | 4.89 | — | **1.36** |
| judge negative control *(reworded, meaning kept)* | 4.89 | — | — |

**Read the top row across: the check catches every case of the corruption it
was designed for, and none of this one.** It is not broken. It answers a
different question, and provenance is not correctness.

### Both controls are load-bearing

**Without `swapped`,** a 0% detection rate is indistinguishable from a checker
that was never wired up. That arm applies a corruption the check definitely
should catch, to the same cases, in the same run.

**Without the paraphrase arm,** the judge's −3.53 could be a reaction to *any*
edit rather than to meaning. So that arm rewords the sentence just as heavily
while keeping the relationship, values and citation identical:

```
honest       Authorize each type of remote access to the system
             prior to allowing such connections.

paraphrased  Prior to allowing such connections, authorize each type
             of remote access to the system.

inverted     Authorize each type of remote access to the system
             after allowing such connections.
```

The judge scores the paraphrase level with the original. It is reading meaning.
The rewording is **deterministic code, not a model** — a generation step could
quietly alter the very relationship the control exists to hold fixed.

### Stable across models and runs

31-case sample, three repeats each: `gemini-2.5-flash` +3.58 / +3.39 / +3.65,
`claude-sonnet-5` +3.06 / +3.16 / +3.16.

---

## What this does and does not claim

**It does not say RAG is broken, or that the citation check is worthless.** The
check does its job. The finding is that its job is narrower than the word
*verification* suggests, and that the gap has a shape you can measure.

**Two limits, stated rather than buried:**

- **Detection is 90–100% per answer, not a flat 100%.** `claude-sonnet-5` scores
  inversions more leniently and missed 2–3 of 31 on two of three runs. A
  semantic check here is **risk reduction, not a gate.**
- **Every case is the easiest possible setting** — one sentence against one
  short document, with the inversion as the only proposition in play. Whether
  it holds when an inverted relationship is buried inside a longer answer drawn
  from several documents is **untested**, and it is the next question.

---

## Where it lives

| | |
|---|---|
| The probe | [`eval/inversion_eval.py`](https://github.com/MarioLazo/aria-compliance/blob/main/eval/inversion_eval.py) |
| Plain-English write-up | [`LESSONS_LEARNED.md` §7](https://github.com/MarioLazo/aria-compliance/blob/main/LESSONS_LEARNED.md) |
| Per-case rows for every figure | [`findings/runs/`](https://github.com/MarioLazo/aria-compliance/tree/main/findings/runs) |
| Corpus | [`data/nist-ac/`](https://github.com/MarioLazo/aria-compliance/tree/main/data/nist-ac) — NIST SP 800-53, public domain |

```bash
python -m eval.inversion_eval        # no API key, no infrastructure
```

See also [What It Does Not Do](What-It-Does-Not-Do) and
[The Missing Layer](The-Missing-Layer).
