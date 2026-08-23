# Vision — from answering questions to assessing compliance

> **Status: proposal for review. Nothing here is committed or being built.**
> Captured 2026-08-23 from Mario's idea, developed enough to be argued with.

---

## The idea

Today ARIA answers questions about a document set. The proposal is to go
further:

> Ingest the company's own material — policies, meeting notes, emails,
> documents, spreadsheets — and then **assess** a specific thing against it. Is
> this process compliant? Is this application? Is this plan? And where it falls
> short, **recommend what to do about it.**

The shift is from *"what do our documents say?"* to *"does this meet the
standard, and what should we do?"*

---

## Why this is closer than it looks

**ARIA already does a small version of this.** The `underwriting` mode takes a
loan file and assesses it against three required documentation elements, tagging
each **PRESENT**, **EXCEPTION**, or **DOCUMENTED DEVIATION**, with a citation
for every claim — and then a deterministic check confirms the citations are
real and the totals reconcile.

That is a compliance assessment engine with a checklist of three items
hard-coded into it. The proposal is, essentially: **make the checklist an
input rather than a constant.**

That reframing is useful because it makes the work concrete. Most of the
machinery already exists: retrieval, citation verification, structured output,
arithmetic checking, and the honesty conventions around all of it.

---

## What is genuinely new

Four things, in increasing difficulty.

### 1 · More kinds of document *(hard-ish, well understood)*

Spreadsheets, emails, and office documents rather than markdown. Mostly
engineering, but two real consequences:

- **Emails are the highest-risk input this system could take.** They are full
  of personal data, and they are the classic route for a hostile instruction to
  enter a document set — someone outside the company writes the text.
- **Spreadsheets carry meaning in structure**, not just words. A control matrix
  is a grid; flattening it to text loses the thing that made it useful.

### 2 · Criteria from two sources *(the interesting problem)*

An assessment needs something to assess *against*, and there are two kinds:

| Source | Example | Difficulty |
|---|---|---|
| **External best practice** | SOC 2 criteria, ISO 42001 controls, NIST functions | Published, stable, citable — the easy half |
| **Internal policy** | "our change management policy requires two approvers" | **Has to be extracted from the company's own documents** |

The second is the hard one, and it is worth being blunt: **extracting a
requirement from a policy document is itself an AI task that can be wrong.** An
assessment built on a misread requirement is confidently wrong at the
foundation, and every citation downstream will check out perfectly.

Any serious version of this needs the extracted requirement set to be
**reviewable and approved by a human before it is used** — a control library
someone owns, not a by-product of a scan.

### 3 · Judgement, not membership *(the honest frontier)*

This is the real difficulty, and it should shape how the whole idea is scoped.

ARIA's current checks work because they ask questions with exact answers:
*was this source retrieved?* *do these three numbers add up?* Those cannot be
argued with.

![A dividing line. On the left, questions with exact answers that software can settle. On the right, questions requiring professional judgement. ARIA operates entirely on the left](images/judgement-boundary.svg)

**"Is this control satisfied?" has no exact answer.** It is a judgement, and
judgement is precisely what deterministic checking cannot supply. The honest
options are:

- **Narrow the question** until it is checkable — *"does a documented approval
  step exist and is it cited?"* rather than *"is change management adequate?"*
- **Assess evidence presence, not adequacy** — report what supports each
  requirement and let a professional judge sufficiency. This is what
  `underwriting` mode already does, and why it works.
- **Accept a judgement component and validate it** — including a small
  entailment model, held to a measured accuracy figure on a held-out set.

**The first two preserve everything that makes ARIA defensible. The third is
where the value is.** They are not exclusive, and the sequencing matters more
than the choice.

### 4 · Recommendations change what the system is

Today ARIA informs. A recommendation engine **advises** — and that is a
different thing to regulators, to auditors, and to anyone who acts on it.

Two consequences worth deciding early rather than discovering:

- **A wrong recommendation has a consequence a wrong answer does not.** Someone
  changes a process because the system said to.
- **It moves the risk conversation.** Under the EU AI Act — whose main
  obligations became operative on 2 August 2026 — the classification of a
  system depends on what it is used *for*. An assistant that retrieves evidence
  and a system that recommends compliance actions are not obviously the same
  thing. **That is a question for counsel, early, not after it is built.**

---

## A shape for it

Deliberately sequenced so each step is useful alone and the hardest problem
comes last.

| Step | What it delivers | Builds on |
|---|---|---|
| **1. Make the checklist an input** | Assess against a control set supplied as a file, not hard-coded. Same verification as today | `underwriting` mode |
| **2. A reviewable control library** | Requirements extracted from internal policy, **presented for human approval** before use, each traced to its source | Retrieval + citation checking |
| **3. More document types** | Spreadsheets and office documents, structure preserved | Ingestion, screening |
| **4. Evidence mapping** | For each requirement: what supports it, what contradicts it, what is missing — cited, no adequacy judgement | The whole existing stack |
| **5. Judgement, measured** | Sufficiency assessment with a stated, tested accuracy | Step 4 + validated entailment |
| **6. Recommendations** | What to do about a gap — the highest value and the highest risk | Everything above |

```mermaid
flowchart LR
  S1["1 · Checklist<br/>becomes an input"] --> S4
  S2["2 · Reviewable<br/>control library"] --> S4
  S3["3 · Spreadsheets<br/>and documents"] --> S4
  S4["4 · Evidence mapping<br/><i>cited, no judgement</i>"] --> S5
  S5["5 · Judgement,<br/>with a measured<br/>accuracy figure"] --> S6
  S6["6 · Recommendations"]

  style S4 fill:#E8F3EC,stroke:#2E7D4F
  style S5 fill:#FDF3E7,stroke:#C87F0A
  style S6 fill:#FBEAE8,stroke:#C0392B
```

<sub>Green is achievable with what exists. Amber needs a validated judgement
step. Red changes what the system legally is.</sub>

**Emails deliberately do not appear until they have to.** They carry the most
personal data and the largest injection surface of any source on the list, and
nothing in steps 1–4 needs them.

---

## What would make this genuinely valuable rather than another dashboard

Three things, and they are the same three that make the current system worth
anything:

1. **Every finding traceable.** *"This requirement is met, and here is the
   sentence in the document that meets it."* Not a score.
2. **The gaps stated as gaps.** A compliance assessment that reports 94%
   without saying which 6% and why is worse than no assessment.
3. **The system's own reliability measured and published.** If it says a
   control is satisfied, how often is it right? Nobody in this category
   publishes that number. It would be the most persuasive thing on the page.

---

## Open questions

For the review, not for now:

1. **Who is this for?** An internal team assessing themselves, or an advisor
   assessing a client? Different products.
2. **Assessment or evidence-gathering?** The second is achievable now and
   defensible. The first needs step 5 and a validated accuracy figure.
3. **Where do external standards come from?** Some are licensed and cannot
   simply be ingested.
4. **What is the smallest version worth building?** Steps 1 and 4 together
   might be it — assess against a supplied checklist, report cited evidence per
   requirement, judge nothing.

---

## The one-line summary

**The gap between what ARIA does today and this idea is not the retrieval or
the interface. It is the difference between checking a fact and forming a
judgement** — and the whole value of the current system comes from having
refused to blur that line.

Any version of this that keeps the line visible will be worth having. Any
version that hides it will be another confident dashboard.
