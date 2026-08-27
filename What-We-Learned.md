# What We Learned

Lessons from building ARIA, including the things we got wrong. The corrections
are the more useful half — a project about verification that hides its own
mistakes is teaching the opposite of what it says.

---

## 1 · Running it finds what reading it cannot

**The single most repeated lesson.** Five separate defects in this project were
invisible to code review and appeared the moment someone actually used the
thing:

- Two dashboard charts that crashed only when the page was loaded
- An import path that behaved differently for the app than for the tests
- A screening rule that flagged the product's **own** documents
- A database statement that listed 13 columns and supplied 15 values — it
  passed 231 tests and failed on the first real click

**What changed:** we stopped approximating. The pages are now driven through
the same machinery the real server uses, and the system is run end to end
against live services before anything is called done.

**The transferable version:** a demo is not evidence. Neither is a passing test
suite, on its own. Someone has to use it.

---

## 2 · The subject matter fights the safety controls

ARIA screens questions for attempts to manipulate it. The obvious approach is
to look for suspicious words: *override*, *bypass*, *ignore*, *unrestricted*,
*credentials*.

**Every one of those is ordinary vocabulary in compliance work.**

> *"Who can override a control, and what approval is required?"*
> *"What is required for an emergency break-glass change to production?"*

A screen built from a word list refuses the product's own core questions. And
the same rule applied to documents flagged our own security policy, because a
security policy is *about* credentials.

**What changed:** screening keys on instruction-shaped phrases aimed at the AI
— a verb, a target, and an object together — never a single word. And the rules
differ for questions and for documents, because *"show me the password"* in a
question is a probe while *"passwords must rotate every 90 days"* in a policy is
the subject.

**The transferable version:** safety controls have to be designed against the
actual language of the domain. A generic control in a specialist field produces
false alarms that train people to ignore it.

---

## 3 · Verification moves the problem; it does not remove it

ARIA's citation check is exact: it compares what the answer cited against what
was actually retrieved. No judgement, no ambiguity.

**But the check is exactly as good as the record it compares against.** If the
retrieval log is wrong, the check verifies confidently against the wrong truth
and reports everything fine.

This is not theoretical. In a well-known software benchmark — including its
*expert-reviewed* edition — **345 solutions passed the tests while being
wrong**, because the tests were too narrow to tell a correct answer from a
plausible one.

**What changed:** every check now has its underlying assumption written down,
along with how it would fail silently.

**The transferable version:** *"we verify it"* is never a complete sentence.
The question is always *what does the verification rest on*, and that thing
becomes the new weakest point.

---

## 4 · We were wrong about being novel, and said so

For a while this project believed its approach — deterministic checking of
citations — was something almost nobody else could claim.

**A competitive check disproved it.** The field has a settled three-part
method, and the first two parts are routinely done this way by vendors today.
The claim was withdrawn the same day.

What survives is narrower and true: the difference is **where** the checking
happens — on every answer, in the moment, rather than on a sample afterwards —
and that the limits are published.

**The transferable version:** check whether your differentiator is real before
building a story on it. A narrow true claim outlasts a broad false one, and
withdrawing it yourself is far cheaper than having it withdrawn for you.

---

## 5 · Honest limits are an asset, not a weakness

The instinct with a capability document is to present the finished parts.

Everything we published does the opposite: each check states what it misses,
each unbuilt item is listed as unbuilt, and the corrections stay on the page
next to the claims they corrected.

This was not only an ethical choice. **In a field where every vendor claims
reliability, the only credible signal left is specificity about failure.**
Anyone can say a system is accurate. Very few will tell you the three
conditions under which it silently is not.

---

## 6 · Two people solving the same problem is a warning, not a coincidence

Partway through, we found a second stream of work building a related training
programme — with an overlapping thesis, an overlapping design idea, and its own
roadmap, produced the same day without either side knowing.

Nothing had broken yet. But two strategies for the same body of work were
accumulating in one place, and every additional day would have made them more
expensive to reconcile.

**What changed:** they were reconciled into one position with clearly separated
jobs, and a single view was created above both.

**The transferable version:** duplicated effort rarely announces itself as
conflict. It shows up as two documents that are individually reasonable and
jointly incoherent. Reconcile early; the cost only rises.

---

## 7 · "Verified" answers a narrower question than it sounds like

The lesson that cost the most to learn, because finding it meant building
something whose purpose was to make our own checks fail.

ARIA verifies that every citation names a document that was genuinely
retrieved. That is a real check against a real failure — models do invent
citations. **What it does not do is notice that the answer contradicts the
document it correctly cites.**

Take a correct answer and reverse one relationship. `prior to` becomes `after`.
Change nothing else — same values, same entity, same citation, same retrieved
document:

> Review the proposed content of information **prior to** posting onto the
> publicly accessible system.
>
> Review the proposed content of information **after** posting onto the
> publicly accessible system.

The check passes both. Over 92 controls it passed **every single one**, while
catching 100% of a different corruption in the same run. And in regulatory
prose that one word is not a phrasing choice — "review before posting" and
"review after posting" are a control and a finding.

**Why we went looking.** Not from an engineering intuition. An engineer asks
*did the model make something up?* Someone who works with control language asks
*does this answer match the clause, and can I defend that reading?* Control
language is interpreted, not merely retrieved — a clause and its identifier are
what an auditor argues over, and the relationship inside the clause is usually
the part in dispute. Only the first question was being checked.

**What changed:** the gap is now named as a gap in
[What It Does Not Do](What-It-Does-Not-Do), in the
[Roadmap](Roadmap), and in `DESIGN.md`, where "the assurance stage is complete"
was corrected to say what the stage actually completes — provenance and
structure, not meaning.

**The transferable version:** *every check answers one question, and the name of
the check is usually broader than the question.* Write down what each one does
**not** verify, next to what it does — and if that column contains a guess
rather than a number, the guess is probably generous. Ours was.

→ [Relational Inversion](Relational-Inversion)

---

## What we would tell someone starting this

1. **Build the verification before the features.** It is far harder to retrofit
   checking into a system whose users already trust it.
2. **Write the limitations first.** They are easier to state honestly before
   you have anything to defend.
3. **Make the tests free to run.** Every dependency that costs money or needs a
   server is a reason the suite will stop being run.
4. **Publish the corrections.** They are the most trustworthy content you will
   produce, and they cost nothing you were not already going to spend.
