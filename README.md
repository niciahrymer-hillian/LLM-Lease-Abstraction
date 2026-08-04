# LLM-Lease-Abstraction

### Turn a lease PDF into structured data with an LLM: extract dates, rent, escalations, and options — with citations and a confidence check.

![Chain N](https://img.shields.io/badge/Chain%20N-059669?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain N — PropTech & Real-Estate Engineering**.

## Why This Was Built

Lease abstraction is a real job that people do by hand: read a 30-page lease, pull out the commencement
date, base rent, escalation schedule, renewal options, and who pays which expense, and type it into a
system. It is slow, expensive, and error-prone, and it is exactly the shape of problem LLMs are good at.

The catch is that a wrong extraction is worse than no extraction — an incorrect escalation date costs real
money. So the interesting engineering isn't the prompt, it's the **verification**: making the model cite the
clause it pulled each value from, flagging low-confidence fields for human review, and validating that the
numbers are internally consistent. That's the version worth building.

## Why This Matters (Industry Application)

Document extraction is one of the highest-value applied-LLM use cases in existence — legal, insurance,
lending, and commercial real estate all run on it. Doing it responsibly (citations, confidence, human
review) is what separates a demo from something a business can rely on. I've read enough leases to know
where the traps are, which makes me a good judge of whether the output is right.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Extraction schema | Defining the fields a lease abstract must contain |
| Grounding | Making the model cite the source clause for every value |
| Confidence | Flagging uncertain fields for human review instead of guessing |
| Validation | Cross-checks — do the dates, term, and escalations agree? |
| PDF handling | Text extraction, layout quirks, and scanned documents |
| Evaluation | Building a labeled set and measuring field-level accuracy |

## How This Connects

Chain N (PropTech & Real-Estate Engineering). Applies **LLM-Apps-And-Agents** grounding and guardrails to a domain I know well; complements the document work in my Chain G projects.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
