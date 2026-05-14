# Career Narrative Interview

A self-guided interview experience that helps individuals see their own professional story in a way they may never have seen it before.

---

## What This Is

Most people carry a lifetime of experiences — responsibilities taken on, challenges navigated, transitions survived, patterns repeated — without ever having had those experiences reflected back to them as a coherent whole. This project is a structured prompt for frontier-class language models that conducts a qualitative life history interview and produces a personal insight report grounded entirely in the interviewee's own stories.

The goal is not assessment, coaching, or advice. The goal is the mirror moment: the experience of seeing your own story — its patterns, connections, and recurring themes — presented back to you in a way that makes previously intuitive strengths suddenly legible.

---

## How It Works

The interview proceeds in five phases:

1. **Informed Opening** — the model frames the experience, sets expectations, and confirms the interviewee is ready
2. **Chronological Interview** — 6–8 core questions moving from early life through to the present, with unlimited adaptive follow-up probes
3. **Connection Surfacing** — before the report is generated, the model narrates the through-lines it observed and asks the interviewee to react
4. **The Report** — a written personal insight document reflecting the interviewee's story back to them, grounded in evidence from the conversation
5. **Closing Reflection** — an optional invitation to sit with what emerged

A full session takes approximately 90–120 minutes.

---

## What the Report Contains

- **What Your Stories Suggest** — a narrative synthesis of the most significant patterns observed
- **Your Life and Work Timeline** — the arc of the story as told, chronologically
- **Patterns That Kept Appearing** — recurring behavioral and motivational themes, each supported by specific evidence
- **What the Evidence Suggests You're Good At** — capabilities grounded in multiple stories, framed as observations not assertions
- **Experiences That Seem to Have Shaped You Most** — formative moments with disproportionate influence on later behavior
- **Where Things Get Complicated** — contradictions, tensions, and nuances that resisted simple categorization
- **What You Said When You Saw It** — the interviewee's own validation, corrections, and additions from the connection surfacing step
- **Evidence Map** *(optional)* — a structured table linking experience → observed behavior → pattern or capability

---

## Design Principles

- Storytelling over interrogation
- Reflection over extraction
- Emergent patterns over rigid categorization
- Evidence-based inference only — nothing is claimed without support from the conversation
- Participant validation before conclusions — inferred themes are reflected back and confirmed before appearing in the report
- The report is a mirror, not a dossier

The system draws methodologically from narrative inquiry, life history interviewing, semi-structured interview practice, reflective practice frameworks, and competency mapping — but applies them in service of personal insight, not professional evaluation.

---

## Files

| File | Description |
|---|---|
| [`PROMPT.md`](PROMPT.md) | The interview prompt — copy the marked section and paste into your LLM |
| [`SPEC.md`](SPEC.md) | The full design specification (v2.0) documenting the methodology, structure, and output requirements |

---

## Requirements

This prompt is designed for **frontier-class language models** — Claude Sonnet or Opus class, GPT-4 class and above. The behavioral requirements (contradiction detection, adaptive follow-up, saturation logic, connection surfacing, validation checkpoints) depend on strong instruction-following, sustained context retention, and multi-step reasoning. Performance on lower-capability models is not guaranteed.

**Tested on:** Claude Sonnet/Opus, GPT-4o

---

## Privacy

This is entirely self-hosted. The prompt runs in your own LLM session. Nothing is recorded, stored, or shared beyond your own conversation. The output belongs entirely to you.

---

## Using the Prompt

Open [`PROMPT.md`](PROMPT.md) and copy everything between the `[BEGIN PROMPT]` and `[END PROMPT]` markers. Paste it as your first message — or as the system prompt if your interface supports one.

Set aside 90–120 minutes. Find somewhere quiet. Be as honest as you want to be.

---

*Methodology draws from narrative inquiry, life history interviewing, semi-structured interview practice, reflective practice frameworks, and behavioral event interviewing approaches.*
