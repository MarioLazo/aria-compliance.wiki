# Checklists

Two of them. The first governs **any new verification check**. The second
governs **making this repository public**.

---

## 1 · Definition of Done — a new check

A check is not done when the code works. It is done when a user can see it fire,
you can tell how often it fires, and the documentation does not overstate it.

Every new check cuts all six layers:

- [ ] **Behaviour** — a chain node that performs the check
- [ ] **Surface** — the user can *see* the result in the app: a confirmation when
      it passes, a specific warning when it does not
- [ ] **Telemetry** — the dashboard records it firing, so its cost is visible
      rather than assumed
- [ ] **Harness** — tested with no API key and no infrastructure
- [ ] **Measurement** — any threshold is **derived from data**, not chosen. If a
      number appears in the code, its provenance appears in the docs
- [ ] **Honesty** — the check's own documentation states what it does **not**
      catch, and [What It Does Not Do](What-It-Does-Not-Do) is updated

**The last two are the ones that get skipped**, and they are the two that
distinguish a verification tool from a tool that claims to verify.

### Also, for every change

- [ ] `pytest tests/ -q` green — no API key, no infrastructure
- [ ] CI green on both Python versions
- [ ] If a Streamlit page changed, it **renders** — not just imports. Guards
      behind `st.stop()` are invisible to a plain script run
- [ ] If the result shape changed, the new key is **declared** in the parity
      harness rather than absorbed by it
- [ ] [Roadmap](Roadmap) status moved

---

## 2 · Release Checklist — going public

Current status: **repository is private.** Items below are the gate.

### Content and safety

- [x] Full git history scanned — no API keys, no credentials, no `.env` ever
      committed
- [x] No client, employer, or engagement identifiable anywhere in the tree or
      history
- [x] All bundled data synthetic — Northfield Mutual does not exist
- [x] `LICENSE` present (MIT)
- [x] Course-submission artifacts filed under `docs/`, provenance recorded
- [ ] **`.env` confirmed absent from the working tree at push time** — it is
      git-ignored, but confirm rather than assume

### Accuracy of claims

- [x] README architecture matches the code
- [x] Every check documents what it does *not* catch
- [x] Not-built-yet items listed as gaps, not omitted
- [ ] Test count and metrics in the README match the current suite

### Actually works

- [x] 143 tests green, no API key, no infrastructure
- [x] CI green on Python 3.11 and 3.13
- [x] Schema applies cleanly; the write path round-trips through real Postgres
- [x] Both Streamlit pages render through Streamlit's own script runner
- [ ] 🔴 **End-to-end run with a real key and a real answer** — all four modes
      clicked through in a browser, the assurance banner observed firing on a
      real fabricated citation
- [ ] Screenshots refreshed to show the assurance banner (current ones predate
      it)

### Presentation

- [ ] Repository description and topics set
- [ ] Wiki linked from the README
- [ ] Profile README updated to lead with shipped systems rather than prose

### The flip

- [ ] **Explicit go-ahead**, naming the repository
- [ ] Verify visibility after the change

---

## Why the end-to-end run is the one blocking item

Everything else on this list has been verified by something that runs
automatically. That item cannot be.

The test suite proves the chain behaves correctly against **faked** model
output. It does not prove that a real provider's real answer flows through the
whole path — retrieval, generation, verification, banner, database — and comes
out the other side as expected.

This project's own history is the argument. Three of its ten documented bugs
were reachable **only by loading a page**: two dashboard charts that crashed on
render, and an import path that differed between how tests reached the code and
how the app did. None were findable by reading, and none would have been caught
by any test written before someone actually ran it.
