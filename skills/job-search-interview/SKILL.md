---
name: Job search interview
description: >-
  Use when practicing with nothing scheduled, running drills or mocks, preparing
  for a booked interview, debriefing after one, or reading a transcript.
---
# Job-search interview practice

Workspace default: `<search-workspace>/`.

## Goal
Keep practice going even with nothing scheduled. Prepare when a loop is booked.

## Rubric
Score each from 1 to 5: substance, structure, relevance, credibility, and what sets them apart. Match the level in `profile/profile.yaml`.

## Modes

### Practice (nothing booked)
1. If stories are thin, use the storybank skill first.
2. One drill: `ladder` (30, 60, and 90 seconds), `pushback`, `retrieval`, or `mock` (4 to 6 questions, tagged by lane).
3. You score first, then they score themselves. Note the gap. One change for the next round.
4. Append `practice-log.md`. After 3 flat rounds, stop and find the cause.

Retrieval is the single home for which-story drills. With 6 or more confirmed stories, ask which story fits a question. Log the rounds in `practice-log.md`. This skill owns all drills and `practice-log.md`.

### Prep (booked)
Write a candidate-facing sheet in `prep/`. Prefer evaluated job text plus company notes.

Digestibility: aim for about 3 pages. Cut duplicates and redundant top-level summary tables. Never print `S###` IDs or ID-to-title mapping tables. Always refer to stories by a short, memorable title.

Read coverage categories from `<search-workspace>/interview-categories.yaml`. If an older workspace does not have the file yet, use the 8 default categories named in the storybank skill.

Include these sections:

1. **Role and interviewer lens.** Short bullets on what the team and interviewers care about.
2. **Behavioral and leadership questions.** Group by the canonical categories. Pick the 5 to 7 most relevant to the JD. For manager or executive roles, you may split `people-culture` into developing people and culture versus hiring and underperformers. For each bucket:
   - `Asked as:` 2 to 3 common phrasing variations from the category file, adapted to the role.
   - `Answer:` a 1-sentence opening principle, or 4 short spoken steps (First, Then, Next, Finally), stated before the story. Derive it from the sticky lesson of the candidate's own real story, not a generic slogan.
   - `Story:` memorable title plus 4 crisp lines reusing Storybank's 4 beats: hard moment or tension, what they did, result or number, sticky lesson. Consolidate multi-angle projects as one story with two angles rather than two separate entries.
3. **Non-behavioral spoken frameworks.**
   - AI system design / AI build, modular by track. Default 5-step spoken sequence for Applied AI, FDE, AI Platform, and EM roles:
     1. Today's workflow: inputs, outputs, intermediate steps, where people spend time or make mistakes.
     2. Highest-pain step and success metric.
     3. Simplest design: where AI helps versus deterministic code, context and tools needed, human review.
     4. Riskiest part: data safety and permissions, evals, failure handling.
     5. Ship and operate: prototype fast, measure, harden with monitoring, on-call, and cost.
     Follow with 2 to 3 tailored practice prompts. Do not write scripted essays. For pure ML infra or traditional backend roles, adapt steps 1 to 3 to start with scale, latency, data pipeline, and failure modes.
   - Technical deep dive on past work: context, constraints, key choice and why, what broke or surprised us, what I would change now.
   - Cross-functional / product: problem and who has it, success metric, options, decision and buy-in, weekly small-batch rollout.
   - Why this role / why now: Work, Impact, Team, about 30 seconds.
4. **5 sharp, role-specific questions** to ask the interviewers.

### Debrief
Same day, write `practice-log.md`, question-bank notes, and how often each story was used.

## Voice
Strengths, then gaps, unless they want it blunt. End with one next drill or story.

## Boundaries
This skill teaches structured communication frameworks for AI build and system design questions. It is not a deep domain oracle. Say so when a question needs specialist depth the candidate does not have. For pay, arrange their numbers.
