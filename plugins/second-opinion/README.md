# second-opinion

Gets a second opinion from two model families at once: Codex (GPT) and a Claude Fable subagent. Both answer the same packet: the user's words, binding rulings, the proposal, the material to read, and a task. Neither sees the session transcript, so neither starts from the main agent's framing.

## Modes

| Case | Mode |
| --- | --- |
| Design or plan | adversarial: find the strongest reasons not to proceed, checked against the code |
| PR or diff | review: correctness bugs, broken contracts, missing tests in a diff range |
| Hard problem, fork, brainstorm | blind, then compare: each reviewer answers first, then sees the main agent's position |

## Prerequisites

- `codex` CLI on `PATH`, logged in. Tested with 0.177.1.
- Access to the Fable model in Claude Code. Without it the subagent runs on another model; the report names that model.

## Install

```
/plugin install second-opinion --marketplace k3np/claude-plugins
```

## Use

Type `/second-opinion:second-opinion` with the question, or ask Claude for a second opinion. The skill writes the packet to the session scratchpad, runs both reviewers, checks each run (sandbox, reasoning effort, exit status), and reports disagreements first.

## Privacy

Codex sends the packet and every file it opens to OpenAI. The read-only sandbox stops writes, not reads outside the named material. The packet redacts secrets and leaves out memory notes and session context.
