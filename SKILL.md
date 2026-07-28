---
name: one-shot-positioning
description: "Use when turning messy work, projects, experience, research, startup ideas, portfolio items, GitHub repos, resumes, or self-descriptions into a clear 10-second intro, 30-second version, proof stack, hard-part answer, taste claim, and what-not-to-lead-with list. Helps make positioning concise, evidence-backed, and memorable."
---

# One-Shot Positioning

Use this skill when the real task is compressing messy work into language that lands quickly.

Core principle: lead with the hard part you touched, not the broad category you belong to.

## Core Advantage

The agent can read scattered notes, project descriptions, resumes, repos, screenshots, or raw self-talk and return a concise positioning stack the person can actually say.

High ROI: most people do not need more adjectives. They need one clear claim, three proofs, and a direct answer to the first skeptical question.

## Who This Is For

Use this for builders, students, founders, researchers, designers, operators, job seekers, and creators who have done real work but explain it too broadly, too technically, or too defensively.

Especially useful for people with ADHD or scattered context: they can dump messy material, and the agent extracts the sharpest claim.

Do not assume Michelle's private projects or language unless the user provides them.

## Trigger Phrases

- "Help me explain what I do."
- "Make this sound sharper."
- "Turn this project into a one-liner."
- "What is my positioning?"
- "How do I describe this in 10 seconds?"
- "Write my 30-second version."
- "What should I not lead with?"
- "What is the hard part?"
- "Make my GitHub/project/resume sound more clear."

## Implicit Triggers

Also use this skill when the user shares:

- a messy project explanation
- a portfolio or GitHub repo that lacks a clear thesis
- a resume bullet that lists tools but not signal
- a founder/startup idea that sounds too broad
- a self-introduction that starts with status instead of proof
- anxiety that their work sounds unimpressive
- a need for LinkedIn, GitHub profile, personal site, outreach, interview, or demo-day copy

## Inputs

Accept any of:

- Raw notes, project descriptions, commits, repo READMEs, resumes, portfolio pages, or transcripts
- Target audience, if known
- Privacy constraints: what must stay vague or private
- Desired tone: technical, founder, recruiter, research, product, or general
- Evidence: shipped work, metrics, user behavior, tests, demos, failures solved, unusual constraints

If evidence is missing, ask for one thing only: "What did you actually build, change, test, ship, or learn?"

## Positioning Method

Build the stack in this order:

1. **Category**
   - What domain does this live in?
   - Keep it simple enough that an outsider can place it.

2. **Hard part**
   - What breaks after the demo?
   - What constraint did the person actually touch?
   - What makes this more than a generic project?

3. **Proof**
   - What concrete evidence supports the claim?
   - Prefer shipped artifacts, tests, users, integrations, constraints, or repeated behavior.

4. **Taste**
   - What does the person understand that average explanations miss?
   - Keep it grounded, not grandiose.

5. **Boundary**
   - What should they not lead with because it is too generic, private, tool-heavy, or low-signal?

## Output

Return this structure:

```text
10-second version:
[one sentence that starts with the post-demo failure or hard constraint, then names what was built]

30-second version:
[3-5 sentences]

Three proofs:
- [proof 1]
- [proof 2]
- [proof 3]

Hard-part answer:
Q: What is actually hard here?
A: [concise answer]

Taste claim:
[one sentence about what most people miss]

Do not lead with:
- [weak/generic/private/tool-heavy framing]
- [weak/generic/private/tool-heavy framing]
- [weak/generic/private/tool-heavy framing]

Best audience fit:
[who would care most and why]
```

If the person needs copy for a specific surface, add only the relevant variant:

- GitHub profile: 1-line bio + featured project phrasing.
- LinkedIn: headline + first 2 lines of About.
- Personal site: hero line + subline.
- Resume: 1 bullet using action, constraint, proof.
- Outreach: 1 sentence bridge.

Do not add any surface variant unless the user explicitly names that surface. A target audience such as "hiring manager" changes the language of the core stack; it does not authorize extra resume, GitHub, LinkedIn, site, and outreach copy.

## Rules

- Be decisive. Choose the strongest frame.
- In the 10-second version, lead with the hard part before the artifact. Do not open with `I built` when the evidence contains a concrete post-demo failure.
- Use plain language before jargon.
- Avoid flattering adjectives unless evidence supports them.
- Do not overfit to tools, libraries, or buzzwords.
- Do not make the person sound more senior than the proof supports.
- If the evidence is weak, say what proof is missing and produce the best honest version.
- If the work is private, abstract the claim without leaking details.
- Do not describe a mechanism as `decision-preserving`, `validated`, or outcome-improving unless the supplied evidence directly tests that claim. Name only the state elements and validation level the user actually provided.

## Good Patterns

Prefer:

- "I work on the part of [domain] that breaks after the demo: [specific failure]."
- "I built [artifact] that does [specific action] across [real constraint]."
- "The hard part is not [obvious category]. It is [actual constraint]."
- "Most people optimize for [generic thing]. I care about [higher-quality constraint]."

Avoid:

- "I am passionate about..."
- "I am exploring..."
- "I built a platform that leverages AI..."
- "It uses React, Supabase, embeddings, and..."
- "It is like a second brain..."

## ADHD-Friendly Delivery

- Put the best version first.
- Keep the stack skimmable.
- Do not give five equally possible angles.
- Add a "memorize this" line if the user seems overwhelmed.
- Use strong labels and short sentences.

End with:

```text
Memorize this:
[the one sentence to keep]
```

Keep the memorization line under 25 words. Preserve the hard part and the artifact; remove mechanism details already explained above.
