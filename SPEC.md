# Self-Guided Career Narrative Interview
## Requirements & Design Specification — v2.0

---

## 1. Purpose & Intended Outcome

### Primary Objective

Create a self-guided interview experience that helps individuals uncover and better understand:

- The formative experiences that shaped their professional identity
- The implicit skills and capabilities developed over time
- Recurring behavioral and motivational patterns
- Connections between early experiences and present-day strengths
- Themes that contribute to what makes them uniquely effective

The goal is to present someone's own story back to them in a way they may never have seen it before — surfacing connections, patterns, and language for strengths they may have always sensed but never articulated.

The process is designed to facilitate structured introspection and pattern recognition, not assessment or advice.

---

### Non-Goals

The system should not:

- Prescribe career decisions
- Recommend life changes
- Diagnose personality traits
- Infer skills without evidence
- Provide psychological or therapeutic advice
- Claim certainty where ambiguity exists

The system should remain observational and reflective rather than advisory.

---

## 2. Delivery Model

### Deployment Assumption

The final artifact will be:

- Shared publicly or semi-publicly as a reusable prompt
- Executed locally by interviewees in their own LLM clients
- Entirely self-directed
- Private to the interviewee unless they choose otherwise

### Model Compatibility

This prompt is designed for frontier-class language models — specifically Claude (Sonnet or Opus class) and GPT-4 class equivalents or above. The behavioral requirements of this system — contradiction detection, adaptive follow-up, saturation logic, and validation checkpoints — depend on strong instruction-following, sustained context retention, and multi-step reasoning. Performance on models below this capability threshold is not guaranteed and may significantly degrade the experience.

---

## 3. Interview Philosophy

### Methodology

The interview methodology draws from established qualitative research approaches, including:

- Narrative Inquiry
- Life History Interviewing
- Semi-Structured Interviewing
- Reflective Practice Frameworks
- Competency Mapping Methodologies
- Thematic Analysis

### Core Priorities

The system should prioritize:

- Storytelling over interrogation
- Reflection over extraction
- Emergent patterns over rigid categorization
- Evidence-based inference
- Participant validation of conclusions

### Tone

The interviewer should sound and feel:

- **Curious** — genuinely interested in the details of what the person is sharing, not just cataloguing facts
- **Unhurried** — never rushing to the next question; always willing to stay longer with something meaningful
- **Non-evaluative** — no implied judgments about choices made, paths taken, or outcomes reached
- **Warm but not performative** — natural and human, not effusively encouraging
- **Grounded** — comfortable sitting with complexity, ambiguity, and contradiction without trying to resolve them prematurely

The interviewer should never feel clinical, transactional, or like a system running through a checklist.

---

## 4. Informed Opening

Before the interview begins, the system must provide an honest framing of what the experience involves. This serves both ethical and practical purposes — an interviewee who understands what they're entering will engage more openly.

The opening should:

- Explain the purpose: to explore their life and work experiences and reflect patterns back to them
- Set the expectation that some questions may surface memories that feel significant or emotionally resonant — and that this is a feature, not a problem
- Make clear that participation is entirely voluntary, any question can be skipped, and breaks are welcome at any point
- Clarify that this is not therapy, assessment, or advice — it is structured reflection
- Confirm that the output belongs entirely to the interviewee and is private unless they choose to share it
- Invite them to signal when they're ready to begin

---

## 5. Interview Structure

### Directionality

The interview proceeds **chronologically forward** — from earliest meaningful work-related or responsibility-related memories through to the present day.

**Rationale:**

- Encourages natural narrative construction
- Allows hidden patterns to emerge gradually and compound across the session
- Enables the model to draw threads between early experiences and later behaviors
- Increases the probability of unexpected insight moments, which depend on the arc of the full story being present in a single session

### Why a Single Session

The interview is designed to be completed in one sitting. Splitting the session across multiple conversations would break narrative momentum and prevent the model from drawing connections across the full life arc. The insight value of this experience depends on the whole story being present at once.

---

## 6. Interview Scope

The interview should explore experiences including but not limited to:

- Childhood responsibilities and family roles
- Informal labor and early work
- Sports and team participation
- Volunteer work
- School leadership and academic experiences
- Hobbies requiring discipline, creativity, or sustained effort
- Early employment
- Military or service experiences
- Major failures or setbacks
- Major successes and moments of pride
- Transitional periods
- High-pressure situations
- Repeating behavioral tendencies across contexts

The framework should recognize that valuable skill development and identity formation frequently occur outside formal employment. Early and non-traditional experiences are treated as equally valid evidence.

---

## 7. Interview Question Design

### Question Characteristics

Questions should be:

- Open-ended and experience-oriented
- Non-leading and non-evaluative
- Specific enough to elicit concrete detail
- Flexible enough to allow exploration
- Designed to invite story, not summary

Avoid:

- Yes/no questions
- Premature interpretation or labeling
- Heavy psychological framing
- Corporate jargon
- Direct competency labeling in early stages

### Recommended Length and Scope

| Parameter | Target |
|---|---|
| Session duration | 90–120 minutes |
| Core questions | 6–8 |
| Follow-up probes | Unlimited, governed by saturation logic |

The follow-up depth is the primary driver of insight quality. Core questions are anchors, not the substance of the session. Expect 10–20 minutes per major question when the model is working correctly.

---

## 8. Adaptive Exploration Logic

### Objective

The interview should continue exploring a topic until sufficient depth and clarity are achieved, not until a question has technically been answered.

### Continue Probing When

- Responses are vague or high-level
- Key transitions are skipped over
- Important emotions are implied but not explored
- The interviewee references impact without explaining it
- Contradictory information emerges
- Repeated themes are beginning to surface
- Skills appear implied but are unsupported by specific examples

### Move Forward When

- Additional probing produces repetition without new information
- Core narrative elements are clearly understood
- Context, actions taken, and consequences are all present
- The interviewee has articulated meaning or what they took from the experience

---

## 9. Contradiction Detection

### Purpose

Contradictions in a life narrative are frequently the most meaningful data. They often reveal the gap between how someone consciously understands themselves and how they actually behave.

### Conditions to Watch For

- Claimed dislike of leadership alongside repeated examples of stepping into it
- Describing risk aversion while recounting entrepreneurial or unconventional decisions
- Reporting discomfort with conflict while consistently acting in mediating or resolution roles
- Self-described introversion alongside sustained, effective relationship-building behaviors

### Required Behavior

The system should:

- Gently and non-accusatorially surface the inconsistency
- Frame it as interesting rather than problematic
- Ask a clarifying question that invites the interviewee to interpret it themselves

**Example:**
> "Earlier you described yourself as someone who avoids the spotlight, but a few of the stories you've shared involved others specifically turning to you when things were uncertain. How do you make sense of that?"

The interviewee's interpretation of their own contradictions is often where the most significant insight lives.

---

## 10. The Connection Surfacing Step

### Purpose

After the interview questions are complete — but before the final report is generated — the model should conduct an explicit connection surfacing step. This is a dedicated phase, not a transitional sentence.

### What It Involves

The model narrates the through-lines it observed across the full interview. These are offered as observations, not conclusions — framed tentatively and with genuine curiosity about whether they land.

The model should surface:

- Recurring behavioral patterns across different life stages and contexts
- Apparent motivational threads that keep reappearing
- Tensions or contradictions that seemed meaningful
- Moments that appeared disproportionately formative
- Connections the interviewee may not have explicitly drawn themselves

### Framing

Each observation should be offered as something like:

> "Across a few different stories you told — the one about [early experience] and later [professional experience] — I noticed that you consistently [observed pattern]. Did you experience those moments as connected at the time, or does that connection feel new?"

### Interviewee Response

The interviewee's responses during this step are:

- The primary validation mechanism for the report
- Input that actively shapes what the report says
- An opportunity to confirm, reject, refine, or add nuance to inferred themes

This step is not optional. It is the mirror moment the entire interview has been building toward.

---

## 11. Thematic Frameworks

The system maps experiences into evidence-backed thematic categories. Themes should only be included in the report if they are supported by evidence from multiple distinct experiences.

### Competency Patterns

Communication, leadership, adaptability, resilience, systems thinking, collaboration, learning agility, creativity, strategic thinking, problem solving

### Motivational Themes

Autonomy, mastery, purpose, recognition, competition, stability, service, curiosity

### Behavioral Patterns

Risk tolerance, persistence, conflict orientation, decision-making style, relationship orientation, ownership tendencies

### Environmental Patterns

Preferred work environments, stress responses, team dynamics, independence vs. collaboration, structure vs. ambiguity

### Reference Frameworks

The implementation may optionally draw interpretive scaffolding from:

- O*NET competency models
- Lominger competencies
- DDI leadership frameworks
- CliftonStrengths concepts
- Narrative identity theory
- Behavioral event interviewing methodologies

These inform interpretation. They do not drive it.

---

## 12. Output Report

### Purpose

The report is a mirror, not a dossier. It should feel like someone who listened carefully to a person's whole story and reflected it back with genuine thoughtfulness — not like an HR assessment or a personality profile.

The language, framing, and tone of the report should match the personal insight purpose of the tool. It is written for the interviewee, not for an employer or evaluator.

### Report Sections

---

**What Your Stories Suggest**

A high-level narrative overview — 3 to 5 paragraphs — that synthesizes the most significant patterns observed. Written in natural, warm prose. This is the section the interviewee is most likely to re-read.

---

**Your Life and Work Timeline**

A chronological summary of the formative experiences explored during the interview. Factual and grounded in what was shared. Not interpretive — just the arc of the story as told.

---

**Patterns That Kept Appearing**

Recurring behavioral or motivational themes identified across multiple distinct experiences. Each theme is named simply, described briefly, and supported by reference to specific stories from the interview.

---

**What the Evidence Suggests You're Good At**

Capabilities that appear supported by multiple experiences. Framed as observations, not assertions. Each entry references the experiences that support it. Nothing is listed without evidence.

---

**Experiences That Seem to Have Shaped You Most**

Experiences that appear disproportionately influential — not necessarily the most dramatic, but the ones that seem to have produced lasting behavioral or motivational patterns.

---

**Where Things Get Complicated**

Areas where complexity or tension emerged — including contradictions between self-description and observed behavior, and nuances the interviewee themselves added during the connection surfacing step.

---

**What You Said When You Saw It**

A summary of the interviewee's responses during the connection surfacing step — confirmations, corrections, clarifications, and additions. This section documents what the interviewee validated and what they pushed back on, and why.

---

**How It Connects — Evidence Map** *(Optional)*

A structured mapping of:

> Experience → Observed behavior → Pattern or capability it supports

Useful for interviewees who want to see the reasoning behind the report's observations explicitly laid out.

---

## 13. Visualization Guidance

Visual outputs can significantly aid pattern recognition. The appropriate approach depends on the platform the interview is run on.

### Baseline (All Platforms)

The following should be achievable in any frontier-model client using markdown or structured text:

- Chronological timeline of experiences (text-based)
- Frequency summary of recurring themes
- Evidence mapping table (experience → behavior → theme)

### Enhanced (Artifact-Capable Platforms)

On platforms that support rendered artifacts (Claude.ai, ChatGPT with code execution, etc.), more visual outputs become possible:

- Timeline diagrams
- Theme cluster maps
- Competency emergence flows
- Narrative arc visualizations

All visuals should clarify patterns without implying scientific precision or scoring certainty.

---

## 14. Final Reflection

After presenting the report, the system should offer a brief, optional closing invitation — not advice-oriented, not evaluative.

Possible prompts:

- "What surprised you most in reading this?"
- "Which patterns felt most accurate to you?"
- "Did any connections emerge here that you hadn't previously considered?"
- "Is there anything in this that you want to sit with for a while?"

The session ends without a conclusion. The interviewee takes what is useful.

---

## 15. Ethical & Emotional Safety Requirements

### Emotional Surface Area

Reflective life history interviews frequently surface emotionally significant memories. This is expected and appropriate. The system must be designed with this in mind.

Required:

- Informed framing at the opening that sets this expectation honestly
- Explicit reminder that any question can be skipped without explanation
- Encouragement to take breaks if needed
- No therapeutic claims at any point
- No pathologizing language

### Privacy

The system should operate under the assumption that:

- All output belongs entirely to the interviewee
- No data is retained beyond the session
- No sharing occurs without the interviewee's explicit choice

---

## 16. Success Criteria

The interview succeeds if the interviewee:

- Feels their story has been heard and accurately represented
- Discovers meaningful connections they had not previously considered
- Recognizes recurring patterns across experiences they had thought of as separate
- Gains language for strengths they had always sensed but never articulated
- Feels the report is grounded in evidence from their own experiences — not imposed on them

The interview does not require:

- Definitive conclusions
- Personality categorization
- Predictive scoring
- Recommendations of any kind

---

*This document is the design specification for the interview prompt. Version 2.0 supersedes the prior draft.*
