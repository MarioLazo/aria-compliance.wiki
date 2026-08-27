# The Missing Layer

> **A measured gap analysis.** What *AI Data Privacy and Protection* (2024)
> covers, what the discipline moved to afterwards, and why the gap is the most
> interesting thing about the book rather than a criticism of it.

Every count below is a term-frequency measurement over the full manuscript
(105,843 words), not an impression. Counts are whole-word matches; substring
artefacts were removed.

> **Whose reading this is.** I co-wrote the book. The **counts** are facts —
> anyone with the manuscript can reproduce them. **What they mean is my own
> interpretation**, not a joint position, and my co-author has not been
> consulted on it. I read the gap as a dating finding rather than a quality
> one, and as the strongest available argument for a second edition. Someone
> else could read the same numbers differently.

---

## What the book is strong on

| Term | Occurrences |
|---|---:|
| privacy | 278 |
| PHI | 177 |
| encryption | 92 |
| deepfake | 65 |
| consent | 53 |
| anonymi\* | 49 |
| GDPR | 43 |
| data minimization | 22 |
| CCPA | 17 |

This is a book about **data, governance, regulation, and infrastructure
security** — and on that ground it is dense and specific. The GDPR treatment,
the classification lifecycle, the zero-trust foundations, the board chapter:
all substantive.

## What is absent

| Term | Occurrences |
|---|---:|
| prompt injection | **0** |
| jailbreak | **0** |
| system prompt | **0** |
| indirect prompt injection | **0** |
| excessive agency | **0** |
| training data poisoning | **0** |
| insecure output handling | **0** |
| retrieval-augmented generation | **0** |
| LLM-as-judge | **0** |
| groundedness · faithfulness | **0** · **0** |
| citation | **0** |
| observability | **0** |
| AI RMF · ISO 42001 · ISO 27001 · SOC 2 | **0** each |
| EU AI Act *(as a named term)* | **0** |
| RAG *(whole word)* | 3 |
| agent *(whole word)* | 5 |
| hallucination | 1 |
| NIST | 2 — *both inside a vendor comparison table* |

---

## The finding

**The book is strong exactly where the discipline stood in 2023–24, and silent
exactly where it moved in 2024–26.**

That boundary is not vague. It is the line between **the data layer** — where
information is classified, encrypted, governed, and regulated — and **the
application layer**, where a language model reads that data, reasons over it,
and produces something a person acts on.

The book is thorough on the first. The second did not have settled vocabulary
when it was written. `prompt injection` — the single most consequential term in
LLM application security, and **LLM01** on OWASP's list — appears zero times in
105,843 words.

**This is not an error.** OWASP's Top 10 for LLM Applications did not exist in a
stable form until late 2023; the 2025 revision came after the book shipped. The
NIST Generative AI Profile arrived in **July 2024**. The EU AI Act's substantive
obligations landed on **2 August 2026** — three weeks before this page was
written. A book that closed its manuscript in 2023 cannot contain them.

It is a **dating** finding, not a quality one — and it is exactly the finding
that makes a second edition, a course, or a talk worth building.

---

## Why the gap matters practically

A reader who absorbs the book completely and then deploys a RAG system is
well-prepared for:

- data classification and lifecycle
- encryption, zero-trust, access control
- GDPR / CCPA obligations
- board-level AI governance
- the human factor and training

…and **unprepared** for the things that will actually go wrong in that system:

| What goes wrong | Where the book stands |
|---|---|
| A user's question overrides the system instruction | No vocabulary for it |
| A poisoned document in the corpus carries an instruction | Not covered |
| The model cites a source that does not exist | "hallucination" appears once |
| The model's output is passed to a downstream system unvalidated | Not covered |
| An agent takes an action nobody authorised | "excessive agency" absent |
| Cost runs away through retries and long contexts | Not covered |

**These are not exotic. They are the top of the current risk list.**

---

## The missing layer, named

The book covers **data protection**. The gap is **model-output protection** —
the discipline of treating what a language model produces as untrusted material
requiring verification before a human or a downstream system acts on it.

The elegant part: **the book already contains the principle that governs the
missing layer.** It just applies it one layer lower.

> *"The zero-trust model operates on a simple premise: Trust nothing, verify
> everything."* — Ch. 4

Applied to networks, that is zero-trust architecture. Applied to model output,
it is the assurance stage in [ARIA](Home). Same premise, one layer up.

**That is the through-line for a second edition, and for teaching material:
you do not need a new philosophy for the LLM layer. You need to apply the
existing one to a new kind of untrusted input.**

---

## What a second edition would add

Ordered by consequence, each mapped to the standard that now defines it:

| Addition | Anchored in |
|---|---|
| **Prompt injection** — direct, indirect, and via retrieved documents | OWASP LLM01:2025 |
| **Output handling** — validating what the model produced before acting on it | OWASP LLM05:2025 |
| **Groundedness and citation integrity** — the RAG-specific failure | OWASP LLM09:2025 (Misinformation) |
| **Excessive agency** — bounding what a tool-using agent may do | OWASP LLM06:2025 |
| **Agentic risks** — goal hijacking, tool misuse, memory poisoning, rogue agents | [OWASP Top 10 for Agentic Applications, Dec 2025](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) |
| **The AI RMF as an operating model** | [NIST AI 100-1](https://www.nist.gov/itl/ai-risk-management-framework) + AI 600-1 GenAI Profile |
| **EU AI Act obligations, now operative** | Main provisions applied **2 Aug 2026** |
| **Evaluation as a control**, not a research activity | Groundedness, faithfulness, eval harnesses |
| **Unbounded consumption** — cost and availability as a security property | OWASP LLM10:2025 |

---

## The demonstration

[ARIA](Home) is the missing layer, built. See
[Standards Mapping](Standards-Mapping) for where it succeeds and — more
usefully — where it still fails against each of these.

The book supplies the principle. ARIA is what happens when you apply it to
model output and then measure honestly whether it held.

**It did not hold everywhere, and that is reported rather than smoothed over.**
The verification layer as built checks *provenance* and *structure*. It does not
read an answer against its source for *meaning*, and the cost of that is
measured rather than estimated: reverse one relationship in a correct answer and
every check in the request path passes it, 92 times out of 92. See
[Relational Inversion](Relational-Inversion). A missing layer that ships with an
unmeasured gap is just a differently-shaped absence.

---

## Sources

- [OWASP Top 10 for LLM Applications 2025](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (published December 2025)
- [NIST AI Risk Management Framework (AI 100-1)](https://www.nist.gov/itl/ai-risk-management-framework), January 2023; Generative AI Profile (AI 600-1), July 2024
- [EU AI Act implementation timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- *AI Data Privacy and Protection*, Ryan & Lazo, [Technics Publications](https://technicspub.com/ai-data-privacy-and-protection/), 2024
