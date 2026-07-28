# One-Shot Positioning

Turn messy work into a line people can understand fast.

**Use it when:** the work is real, but your explanation starts with tools, components, or unsupported outcome claims.

**Returns:** a 10-second explanation, a 30-second explanation, three proofs, the hard-part answer, a taste claim, what not to lead with, the best audience, and one line to memorize.

## Actual user case

> Help me explain this project to an AI infrastructure hiring manager. I made a local MCP tool, a context-health HUD, and a warm-start handoff because long coding sessions kept repeating file reads and losing decisions. I built and tested the full loop locally, but I do not have verified productivity or retention metrics.

## What the skill returns

> **10-second version**
>
> Long-running coding agents degrade as context fills, rereading files and losing prior decisions, so I built a local system that detects those failure signals and creates clean-session handoffs.
>
> **30-second version**
>
> AI coding systems often work well at first, then degrade during long sessions: context saturates, file reads repeat, and important decisions disappear from the active thread. I built a local MCP tool and context-health HUD that track those signals, plus a warm-start handoff that packages the current goal, relevant files, and latest instruction for a fresh session. I implemented and tested the full loop locally—from monitoring through handoff and restart. It is a working infrastructure prototype; I have not yet established measured productivity or retention gains.
>
> **Three proofs**
>
> - Built the complete local workflow: MCP integration, context-health monitoring, handoff generation, and warm-start recovery.
> - Instrumented concrete degradation signals, including context saturation and redundant file reads.
> - Defined an explicit session-boundary payload containing the active goal, relevant files, and last instruction, then tested that loop locally.
>
> **Hard-part answer**
>
> **Q: What is actually hard here?**
>
> The hard part is deciding when a session has degraded enough to restart and carrying forward the minimum useful state without dragging the saturated context into the new session. I implemented that mechanism; proving its effect on productivity and decision retention is the next validation step.
>
> **Taste claim**
>
> Most agent tooling optimizes the quality of a single response; I focused on what happens after prolonged use, when context management and session boundaries become infrastructure problems.
>
> **Do not lead with**
>
> - “I made an MCP tool.” That names the interface, not the problem.
> - “It improves productivity and retention.” You do not yet have evidence for those outcomes.
> - A component list such as “MCP, HUD, and handoff.” Explain the long-session failure first.
> - “It solves context loss.” The prototype detects signals and transfers selected state; it does not prove the problem is solved.
> - “It is a second brain for coding agents.” That framing is broad and obscures the infrastructure work.
>
> **Best audience fit**
>
> AI infrastructure, agent-runtime, and developer-tooling teams working on long-running agents, context management, observability, orchestration, or session recovery.
>
> **Memorize this**
>
> Long coding sessions degrade as context fills, so I built a local system that detects failure signals and creates clean-session handoffs.

The problem is understandable before the component list appears, while the evidence boundary stays honest.

## Try it

```text
Use $one-shot-positioning on this messy project description. Give me the 10-second version, proof, hard-part answer, and one line to memorize.
```

Give it the messy description, the audience, what you actually built, and any claims you cannot yet prove.

## Install

```bash
npx skills add myfeng10/one-shot-positioning
```

Restart your agent, then invoke it with `$one-shot-positioning`.
