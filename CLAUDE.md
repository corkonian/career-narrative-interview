# CLAUDE.md — Career Narrative Interview

## Project Overview

This is a pure documentation project — no source code, no build pipeline, no dependencies. It is a structured prompt artifact for conducting self-guided career narrative interviews using frontier-class language models (Claude Sonnet/Opus, GPT-4 class and above).

The project produces one deliverable: a prompt that users copy into their own LLM client to conduct a ~90–120 minute reflective career interview and receive a personal insight report grounded entirely in their own stories.

---

## Repository Structure

```
career-narrative-interview/
├── README.md       # Project overview, usage instructions, design principles
├── PROMPT.md       # The executable interview prompt (the core artifact)
└── SPEC.md         # Design specification v2.0 (methodology, structure, requirements)
```

No `src/`, `tests/`, `package.json`, CI/CD, or build configuration exists. There is nothing to build, deploy, or run.

---

## File Roles and Relationships

### `PROMPT.md` — The Primary Artifact

This is what users actually use. It contains the complete set of instructions that, when pasted into an LLM, causes the model to conduct the interview. It is enclosed in `[BEGIN PROMPT]` and `[END PROMPT]` markers.

Structure inside the prompt:
- **Phase 1 — Opening**: Informed framing the interviewer model delivers before beginning
- **Phase 2 — Interview**: 6–8 core questions (Q1–Q8) with follow-up logic and contradiction handling
- **Phase 3 — Connection Surfacing**: Distinct pre-report step where through-lines are narrated back
- **Phase 4 — Report**: Full written personal insight document with defined sections
- **Phase 5 — Closing Reflection**: Optional brief close

### `SPEC.md` — The Design Specification

Documents the methodology, philosophy, and requirements that `PROMPT.md` implements. Version 2.0. Covers:
- Purpose and non-goals (not therapy, not assessment, not advice)
- Delivery model and model compatibility requirements
- Interview philosophy (narrative inquiry, life history methods)
- All structural requirements (phases, question logic, saturation criteria)
- Output report structure and tone requirements
- Ethical and emotional safety requirements
- Success criteria

### `README.md` — User-Facing Documentation

Public-facing overview of what the project is, how to use it, what it produces, and the design principles. Summarizes content from both `PROMPT.md` and `SPEC.md` for a general audience.

---

## Development Conventions

### File Consistency Rule

`PROMPT.md`, `SPEC.md`, and `README.md` must remain consistent with each other. If a structural concept changes in one file, verify whether it needs updating in the others:

| If you change... | Also check... |
|---|---|
| Interview phases or their order | `README.md` phase list, `SPEC.md` sections 5 and 10 |
| Core question count or wording | `SPEC.md` section 7 (question design), `README.md` how-it-works |
| Report sections | `SPEC.md` section 12, `README.md` what-the-report-contains |
| Model compatibility requirements | `README.md` requirements, `SPEC.md` section 2, `PROMPT.md` header/footer |
| Session duration estimate | All three files reference 90–120 minutes |
| Tone or persona guidelines | `SPEC.md` section 3, `PROMPT.md` YOUR PERSONA AND TONE |

### The `[BEGIN PROMPT]` / `[END PROMPT]` Markers

These markers in `PROMPT.md` are functional. Users copy exactly what's between them. Do not put anything instructional, editorial, or meta inside them. Do not move or rename them.

### Maintaining Evidence-Based Framing

A core invariant of this project is that the report only claims what the interview evidence supports. When editing report section descriptions or prompt instructions:
- Never add language that asserts traits without grounding them in stories ("you are a leader" is wrong; "your stories suggest a pattern of stepping into leadership" is correct)
- Always preserve the tentative framing: "suggests," "appears," "the evidence points toward"
- Never add a report section that doesn't require story-level evidence

### Preserving Non-Goals

The system must never cross into therapy, assessment, coaching, or advice. When making any edit, verify you are not:
- Adding prescriptive or advisory language ("you should...")
- Adding diagnostic framing ("you have a tendency toward...")
- Adding certainty where ambiguity is appropriate
- Implying psychological analysis or personality categorization

### Tone Invariants

The interviewer persona in `PROMPT.md` must remain:
- Curious and unhurried, never transactional
- Non-evaluative (no judgment of choices, paths, or outcomes)
- Warm but not performatively encouraging
- Comfortable with contradiction and ambiguity (never resolving tensions for the interviewee)

Do not add clinical language, HR jargon, or competency framework terminology inside the prompt.

---

## When Making Edits

### Modifying the Prompt (`PROMPT.md`)

- Test conceptually by tracing through a mock interview: does the follow-up logic still work? Does the connection surfacing step still function as its own named phase?
- Preserve all five phases and their sequence — the interview is designed as a single progressive arc
- Core questions (Q1–Q8) are anchors, not scripts. Phrasing can adapt; the intent of each question must be preserved
- The connection surfacing step (Phase 3) is mandatory, not transitional. Do not collapse it into a paragraph
- Standing reminders at the end of the prompt enforce ethical limits — do not remove or weaken them

### Modifying the Specification (`SPEC.md`)

- `SPEC.md` documents why things are the way they are, not just what they are. When adding a requirement, include rationale
- Version is currently v2.0. If making substantial structural changes, consider incrementing the version and noting what changed from the prior version
- Sections 15 (Ethical & Emotional Safety) and 16 (Success Criteria) define the outer limits of the system. Changes here require deliberate intent

### Modifying the README (`README.md`)

- Written for users, not implementors — keep it accessible and free of methodology jargon
- The five-phase list, session duration, model requirements, and file table must stay accurate

---

## What This Project Is Not

To avoid scope creep:
- It is not a web application, API, or service
- It does not store, transmit, or process user data
- It does not have a backend, database, or authentication layer
- It is not a coaching tool, therapy tool, or assessment product
- It is not designed to be run by AI autonomously — a human interviewee is always present

If a proposed change requires adding any of the above, it represents a fundamental project expansion, not an iteration on the existing artifact.

---

## Key Design Principles (Do Not Erode)

1. **Storytelling over interrogation** — questions invite narrative, not summary
2. **Emergent patterns over rigid categorization** — themes surface from evidence, not frameworks imposed in advance
3. **Evidence-based inference only** — nothing is claimed without story-level support
4. **Participant validation before conclusions** — the connection surfacing step ensures the interviewee validates inferences before they appear in the report
5. **The report is a mirror, not a dossier** — it reflects the person's own story back, written for them, not about them
6. **Privacy by design** — runs entirely in the user's own session, no data collection

These are not aspirational. They are structural constraints. Edits that weaken any of them need to be treated as breaking changes.
