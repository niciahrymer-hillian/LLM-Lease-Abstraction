# 📖 Lesson Plan — LLM-Lease-Abstraction

> **Chain N — PropTech & Real-Estate Engineering** | Turn a lease PDF into structured data with an LLM: extract dates, rent, escalations, and options — with citations and a confidence check.

## What This Project Is

Extract structured lease data from PDFs with an LLM — and build the verification layer that makes the output trustworthy enough to use.

## Learning Objectives

By the end I can:

1. Define an extraction **schema** for a lease abstract.
2. Extract text from PDFs, including awkward layouts.
3. Prompt for structured output that code can parse reliably.
4. Require the model to **cite the source clause** for every value.
5. Flag low-confidence fields for human review instead of guessing.
6. Validate internal consistency (term, dates, escalations) and measure field-level accuracy.

## Software You Will Use

- Anthropic or OpenAI SDK.
- pypdf / pdfplumber for text extraction.
- Pydantic for schema validation.
- A small hand-labeled lease set for evaluation.

## Build Order

1. Define the target schema in Pydantic.
2. Extract text from a sample lease and inspect the quality.
3. Prompt for structured extraction; validate against the schema.
4. Add clause citations for each extracted value.
5. Add consistency checks and a confidence flag.
6. Build a labeled set and measure per-field accuracy.

## Common Mistakes to Avoid

- Trusting extracted values with no citation or verification.
- Parsing free-form model output instead of enforcing a schema.
- Ignoring scanned leases that need OCR.
- Measuring overall accuracy instead of per-field accuracy.
- Auto-applying extracted financial terms with no human review step.

## Check Your Understanding

The quiz covers schema-enforced output, why citations matter, confidence flagging, and per-field evaluation.

## Why This Matters (Industry Application)

Document extraction is one of the highest-value applied-LLM use cases in existence — legal, insurance,
lending, and commercial real estate all run on it. Doing it responsibly (citations, confidence, human
review) is what separates a demo from something a business can rely on. I've read enough leases to know
where the traps are, which makes me a good judge of whether the output is right.

## Reflection Questions

- Which fields would you never auto-apply without a human check, and why those specifically?
- What is the real cost of a wrong escalation date, and how does that shape the review workflow?
