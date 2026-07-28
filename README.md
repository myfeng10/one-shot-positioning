# One-Shot Positioning

Turn messy work into a line people can understand fast.

One-Shot Positioning compresses projects, resumes, GitHub repos, portfolio notes, startup ideas, and raw self-descriptions into a usable narrative stack: a 10-second version, 30-second version, three proofs, hard-part answer, taste claim, and what not to lead with.

Built for the moment when the work is real but the explanation is too broad, too tool-heavy, or too long.

## What It Helps With

- Explain a project without drowning people in implementation details
- Find the hard part that makes the work worth caring about
- Turn shipped work into proof instead of adjectives
- Prepare GitHub, LinkedIn, personal site, resume, outreach, or interview copy
- Avoid generic positioning like "passionate about AI" or "building a second brain"
- Create one sentence you can actually memorize

## Install

```bash
npx skills add myfeng10/one-shot-positioning
```

Then restart your agent.

## Example Prompt

```text
Use $one-shot-positioning on this messy project description. Give me the 10-second version, 30-second version, three proofs, hard-part answer, and what not to lead with.
```

## Core Idea

Do not lead with the category.

Lead with the hard part you touched, then prove it.

The 10-second version now starts with the post-demo failure or constraint before naming the artifact. Surface-specific variants are returned only when explicitly requested, and the final memorization line stays under 25 words.

## Output Shape

The skill returns:

- 10-second version
- 30-second version
- three proofs
- hard-part answer
- taste claim
- what not to lead with
- best audience fit
- one sentence to memorize

## Origin

This skill is adapted from SmartPeoplePrep's one-shot language system: a way to turn raw project work into short, evidence-backed explanations for people who decide quickly.

## Actual before / after

The same context-continuity project description was run in isolated Codex sessions and judged blindly.

- Before: `9/10` — opened with the solution and added unrequested Resume, GitHub, and Outreach variants.
- After: `10/10` — led with the long-session reliability failure, kept the evidence boundary, returned only the requested stack, and ended with a short line to memorize.

See the [public evaluation note](https://github.com/myfeng10/myfeng10/blob/main/skills-evaluation.md#full-scorecard) for the frozen-suite method and full scorecard.
