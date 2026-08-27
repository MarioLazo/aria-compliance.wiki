# First Principles

Six beliefs that decided how ARIA was built. Each one was a choice with a
cheaper alternative, and each is stated here with what it cost.

---

## 1 · Trust nothing, verify everything — including the AI

In security there is a well-established idea called **zero trust**: never
assume a request is safe because of where it came from; check it every time.
Organisations apply this to networks and to user accounts.

**ARIA applies the same rule to what the AI says.** The model's answer is
treated as an unverified claim, not as output from a trusted system. It is not
believed because the model is capable, or because the answer is well written,
or because it sounds right. It is checked.

*What it costs:* every answer does extra work before display. In practice,
milliseconds.

---

## 2 · Warn, don't block

When a check fails, ARIA shows the answer **with a warning** rather than
withholding it.

This is the opposite of the obvious design, and it comes from something that
happened here. An early version of our own checker reported that one AI
provider was inventing sources in 40% of answers. **The answers were fine. The
checker was wrong** — it misread a formatting difference between two providers.

So consider what each design does when the checker is the thing that is wrong:

| | Checker is right | **Checker is wrong** |
|---|---|---|
| **Block** | You are protected | Your work is destroyed silently, for a reason that was not true |
| **Warn** | You are told what is suspect and can verify it in seconds | You are briefly inconvenienced by a false alarm |

**The asymmetry is the whole argument.** A false alarm costs thirty seconds. A
false refusal costs you the answer, and you never learn it was available.

*What it costs:* a human still has to read the warning. ARIA assumes there is a
person in the loop, and says so.

---

## 3 · Check with rules, not with another AI

The common industry approach is to have a second AI grade the first — usually
called *LLM-as-judge*.

We do not do this in the live system. A judge model shares the blind spots of
the model it is judging, and returns a confident opinion about whether a
confident answer can be trusted. Worse, almost nobody validates their judge: in
a survey of 92 evaluation vendors, **three documented ever checking whether
their judge actually works.** Published research agrees — *"no judge that we
evaluated is uniformly reliable."*

ARIA's checks are ordinary rules: compare two lists, count three items, check
that a total matches its parts. **A rule that compares two lists cannot invent
an answer**, and any engineer can read it in a minute.

*What it costs:* rules cannot answer every question. See principle 4.

---

## 4 · Say plainly what it cannot do

A check that claims more than it delivers is worse than no check, because it
converts an unknown risk into false confidence.

So ARIA's documentation states, for every check, what it does **not** catch.
The citation check confirms that a source was genuinely used — it does **not**
confirm that the source proves the point. That is a harder question, it needs
different machinery, and pretending otherwise would be the most damaging thing
this project could do.

*What it costs:* the marketing is worse. The trust is better.

---

## 5 · Measure it; don't claim it

Where a number appears, it was measured.

The clearest example is the check on the checks. We corrupted the underlying
data on purpose and measured whether verification noticed — a technique
software testing settled forty years ago and this industry mostly skipped. The
checks caught 100% of corrupted cases; a deliberately blind check caught 0%.

**The blind control is the important half.** Without it, the first number is
just a number. With it, the measurement demonstrates the harness can tell a
real check from one that reads nothing.

*What it costs:* measuring takes longer than asserting, and sometimes the
number is unflattering. Those get published too.

---

## 6 · If the tests cost money, nobody runs them

ARIA's full test suite — **321 tests** — runs in about two seconds with no AI
service, no database, and no cloud account.

This is deliberate. AI providers meter usage, and one common free tier allows
only twenty requests **per day**. A test suite that calls a paid service is a
test suite that gets run once a sprint and trusted a little less each time.

*What it costs:* every part of the system had to be built so its dependencies
could be swapped out for stand-ins. That is more work upfront and the reason
the tests exist at all.

---

## The shape these principles make

Read together, they describe a system that is **cautious about what it claims,
generous about what it shows, and cheap to verify.**

That combination is unusual, and it is not an accident. It is what you get when
the goal is not to make an AI system look impressive, but to make one that a
professional could defend in front of an auditor.
