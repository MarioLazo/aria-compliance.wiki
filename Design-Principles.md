# Design Principles — and where they come from

ARIA is not a general RAG demo with a compliance theme painted on. Its design
decisions trace to a specific body of work: **[AI Data Privacy and Protection:
The Complete Guide to Ethical AI, Data Privacy, and Security](https://technicspub.com/ai-data-privacy-and-protection/)**
(Justin Ryan & Mario Lazo, Technics Publications, 2024, foreword by Bill Inmon).

This page maps the book's principles onto the running system — including,
deliberately, the places where the code does **not** yet live up to them.

> **Provenance, stated plainly.** Quotations below are verbatim from the
> manuscript (105,843 words). Section titles come from the publisher's own
> listing. Where a link is an interpretation rather than something the book
> says outright, it says so.

---

## The three strongest links

### 1 · Data gaps, and what a system does when it hits one → the citation check

> *"This cautionary tale is just one example of how data gaps can cripple even
> the most sophisticated AI systems."*
>
> — Ch. 2, *Understanding the AI Threat Landscape*

The chapter runs a sequence worth reading in order: *"How AI Can Exploit Data
Gaps"* → *"The Inherent Nature of AI to Compensate"* → *"The Perils of Unbridled
Faith in AI."*

That is the exact failure ARIA's core mechanism exists to catch. When retrieval
does not surface what a question needs, a language model does not stop — it
**compensates**. In a cited RAG system, the most common shape that compensation
takes is a citation that looks right and points at nothing.

`CitationIntegrity` is the operational answer: the gap is not assumed away, it
is detected, and the compensation is caught before a human acts on it.

*(Interpretation, flagged: the book develops this about data gaps in AI systems
generally. Applying it to RAG citations specifically is ARIA's reading, not a
claim the book makes.)*

### 2 · Zero-Trust → applied to model output

> *"The zero-trust model operates on a simple premise: **Trust nothing, verify
> everything.** Instead of relying on traditional perimeters like firewalls,
> zero-trust architectures require verification at every access point,
> regardless of whether it's inside or outside the organization's network."*
>
> — Ch. 4, *Foundations of AI-Proof Security*

**"Trust nothing, verify everything" is the sentence ARIA is built on.** The
book applies it to network and identity. ARIA applies the identical posture one
layer in.

ARIA applies the same posture one layer in. **The model's output is an
untrusted input.** It is not trusted because it came from a capable model, or
because it is well-formatted, or because it sounds right. It is verified —
against what was actually retrieved, against a required structure, against
independently-held deadline data.

This is why the checks are ordinary Python rather than a second model asked for
an opinion. A judge model reintroduces exactly the trust you were trying to
remove.

### 3 · Transparency → the retrieved-sources panel

> *"Only when an algorithm's workings are transparent can biases, intentional or
> otherwise, be detected and rectified. **An opaque system remains a black box,
> with its decisions unquestioned and unchecked.**"*
>
> — Ch. 10, *The Ethical Dimensions of AI and Data Management*

ARIA's answer to this is not a claim of transparency, it is a panel. Every
answer exposes the rewritten query, every retrieved passage, each passage's
match score, and the verification verdict. **You can see what the model was
given, so you can judge what it did with it.**

The book also anticipates this becoming a requirement rather than a courtesy:
*"Future regulations may enforce stricter data provenance requirements, audit
trails, and consent mechanisms."* ARIA's per-node trace is that audit trail,
built before anyone required it.

### 4 · Human Oversight → warn, don't withhold

The privacy chapter closes on *"The Role of Human Oversight in AI Privacy."*

ARIA's most-questioned decision follows from taking that seriously: when a check
fails twice, the answer is **shown with a warning**, not withheld. A system that
refuses on a checker's say-so has quietly made the checker the decision-maker.
A system that warns keeps the human in the seat and hands them the evidence.

Full argument, including the incident behind it:
[Why It Warns Instead Of Refusing](Why-It-Warns).

---

## The full mapping

| Book section (verbatim) | In ARIA | Status |
|---|---|---|
| *Data Transparency and Traceability* | Every answer cites its sources; an expandable panel shows every retrieved passage and its match score | ✅ **Implemented** |
| *Tracking Data Movement: From Collection to Processing* | The chain records a per-node trace — what ran, what it decided, how long it took | ✅ Implemented |
| *AI Decision-Making: Explaining the "Black Box"* | You see the rewritten query, the retrieved passages, the rerank scores, and the verification verdict | ✅ Implemented |
| *Robust Access Controls and Data Integrity Checks* | Integrity checks are the assurance stage. **Access controls are not implemented** | ⚠️ **Half** |
| *The Role of Human Oversight in AI Privacy* | Every mode produces a draft; warn-don't-withhold assumes a human reviewer | ✅ Implemented |
| *The Principle of Data Minimization* | Only retrieved chunks reach the model, never the corpus. **But the query itself is unfiltered** | ⚠️ **Half** |
| *The Importance of Zero-Trust Architecture* | Model output treated as untrusted input; verified, not accepted | ✅ Implemented |
| *Secure Software Development Lifecycle (SSDLC)* | 143 tests, CI on two Python versions, a golden parity harness, dependency-resolution job | ✅ Implemented |
| *Real-time Monitoring and Anomaly Detection* | Dashboard chart 7 — a rising escalation rate is the anomaly signal | ✅ Implemented |
| *AI Risk Communication and Reporting* | The assurance banner *is* risk communication: specific, above the answer, naming what failed | ✅ Implemented |
| *Board's Role in AI-driven Crisis Management* / *AI and Corporate Governance* | `briefing` mode plus `DeadlineCoverage` — a board report that cannot silently omit an overdue item | ✅ Implemented |
| *Data Masking and Anonymization* | — | ❌ **Not built** |
| *AI-Powered Data Anonymization Techniques* | — | ❌ **Not built** |
| *AI and The Right to Erasure ("Right to be Forgotten")* | — | ❌ **Not built** — see below |
| *Informed Consent: Beyond the Fine Print* | Out of scope: ARIA reads a corpus whose consent was settled upstream | ➖ Out of scope |

---

## What the mapping exposed

Doing this honestly surfaced a gap nothing else had caught.

### 🔴 Every query and answer is stored forever, with no way to delete it

> *"The 'Right to Erasure', also known as the 'Right to be Forgotten', is a
> foundational pillar of modern data protection regulations… this principle
> gives individuals the right to request the deletion or removal of personal
> data when there's no compelling reason for its continued processing. However,
> integrating artificial intelligence into digital infrastructures presents new
> challenges and considerations in upholding this right."*
>
> — Ch. 5, *Privacy Considerations in the Age of AI*

`app/monitoring.py` writes the full user query and the full generated answer to
Postgres on every interaction. It has four functions: two writes and two reads.

**There is no delete. No retention policy. No purge. No TTL.** Verified across
the entire codebase and schema.

For a monitoring dashboard on a demo corpus, that is unremarkable. For a tool
positioned at compliance teams — whose queries will quote the sensitive material
they are investigating — it is the *Right to Erasure* section of the book,
unimplemented, in a system co-authored by one of its authors.

**It is also the cheapest gap on the list to close:** a retention window and a
delete-by-id path, both small. It is now on the [Roadmap](Roadmap).

### ⚠️ Data minimization is half-done

Retrieval already minimises what reaches the model — five passages, not the
corpus. But **the query is passed through unfiltered**, so whatever a user types
goes to the provider as typed.

The plumbing for the fix exists and is tested: retrieval and generation read a
redacted `effective_query` field precisely so a redaction cannot be bypassed
downstream. Nothing writes to it yet. That is `PIIScreen`, on the roadmap.

---

## Why this matters beyond ARIA

Most privacy and governance material is read, agreed with, and filed. The gap
between *"we should minimise data"* and a line of code that does it is where
programmes die.

ARIA is one attempt to close that gap in public: take a chapter's worth of
principles and ask, for each one, **what would enforce this on every request?**
Some answers were satisfying. One of them — the erasure gap — was not, and it
was found by doing the mapping rather than by reading the code again.

That is the honest argument for the exercise, and it is available to anyone with
the book and a codebase.

---

## The book

**[AI Data Privacy and Protection: The Complete Guide to Ethical AI, Data
Privacy, and Security](https://technicspub.com/ai-data-privacy-and-protection/)**
· Justin Ryan & Mario Lazo · Technics Publications, 2024 · foreword by Bill
Inmon · 400 pages · ISBN 978-1-63462-465-7

Fifteen chapters — roughly 106,000 words — across the threat landscape, data
classification, AI-proof security foundations, privacy in the age of AI, the
human element, risk management, monitoring and response, ethics, regulation,
and the board's role.

Also on [Amazon](https://www.amazon.com/AI-Data-Privacy-Protection-Complete/dp/1634624653)
(print, Kindle, and Audible).
