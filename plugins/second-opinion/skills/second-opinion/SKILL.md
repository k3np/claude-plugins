---
name: second-opinion
description: Use when the user asks for a second opinion, an outside view, a review by other models, an adversarial review of a design or plan, a review of a PR or diff, or new input on a hard problem, design fork or brainstorm. Runs Codex (GPT) and a Fable subagent on the same packet.
---

# Second opinion: Codex and Fable

Two reviewers from different model families answer one packet. Neither sees the session transcript or the main agent's reasoning. The Fable subagent still inherits the global and project instructions, so its independence from house rules is partial; Codex has none of them.

## Modes

| Case | Mode | Packet carries the proposal |
| --- | --- | --- |
| Design or plan | adversarial | yes |
| PR or diff | review | the diff range |
| Hard problem, fork, brainstorm | blind, then compare | only in the compare pass |

All modes use the same Codex prompt run. Do not use `codex exec review`: it rejects a prompt alongside `--base`, so Codex would miss the packet, and it diffs against the working tree, so it can review a different tree from Fable.

## 1. Write the packet

Create `<scratchpad>/second-opinion/<slug>/` and write `packet.md` there with the file-writing tool. Never put the packet inside a public repository.

In blind mode, first write the main agent's own provisional answer to `position.md` in the same directory, before launching either reviewer. The compare pass uses that file unchanged.

The packet has these sections, in this order:

```markdown
# Request
<mode>: <the question, one line>

# User's words
<every user message that bears on the question, verbatim, oldest first; redact secrets as [REDACTED]>

# Rulings
- <a binding decision the user made, stated as a fact>

# Proposal under review
<adversarial: the design or plan itself, or the path of its file; review and blind: "none">

# Material
- Repository: <absolute path>
- Read: <file paths | `git diff <base-sha>...<head-sha>` with full SHAs | "none">

# Task
<the task block for the mode, below>

# How to answer
- Read only the material named above. Do not open other files in this packet's directory.
- Verify before you advise: check each claim you rely on against the material. Label a claim you did not check as unverified.
- Challenge the question itself when the evidence points elsewhere.
- Pick one recommendation and defend it. Name an alternative only when the choice is close, with the evidence that would flip it.
- Read only. Do not edit files, commit, or run commands that change state.
- If the material is insufficient, list exactly what is missing.
- Answer in this shape: Verdict (one sentence), Reasoning (grounded in what you read, with file:line), Risks (what makes the verdict wrong, and the early signal), Next steps (numbered).
```

In blind mode, "User's words" and "Rulings" carry the problem, constraints and binding decisions. A preference the user voiced for one option is not binding; hold it back until the compare pass.

Task blocks:

- adversarial: `Find the strongest reasons the proposal should not proceed. Check every claim it makes against the material. Each finding: what goes wrong, evidence (file:line), impact, fix. Most severe first. Say so when nothing material remains.`
- review: `Review the change in the diff range for correctness bugs, broken contracts and missing tests. Read the surrounding code, not only the diff. Each finding: file:line, the input or state that breaks it, fix.`
- blind: `Propose how you would solve this. Name your approach, its two largest risks, the first thing you would check, and the options you would reject with the reason.`

## 2. Run both reviewers at once

Codex, as a background shell command, from the repository root. Outside a git repository add `--skip-git-repo-check` after `exec`.

```bash
codex exec --sandbox read-only -c model_reasoning_effort=high \
  -o "<dir>/codex.md" - < "<dir>/packet.md" > "<dir>/codex.log" 2>&1
```

Fable, in the same turn: Agent tool with `description: "Fable second opinion"`, `model: "fable"`, `subagent_type: "general-purpose"`, prompt `Read <dir>/packet.md and answer it as its "How to answer" section says.` Keep the agent id for the compare pass.

## 3. Compare pass (blind mode only)

After both blind answers are back, write `compare.md` from `position.md`:

```markdown
The main agent proposes:
<position.md, unchanged>

Where does this differ from your answer? Which is better, and why? What evidence would change your mind?
```

- Codex: `codex exec --sandbox read-only resume <session id> -c model_reasoning_effort=high -o "<dir>/codex-compare.md" - < "<dir>/compare.md" > "<dir>/codex-compare.log" 2>&1`. The session id is the `session id:` line of the `codex.log` header. `--last` can pick up another Codex run.
- Fable: send `compare.md`'s text to the kept agent id with SendMessage.

Keep the blind answers; report them separately from the compare answers.

## 4. Check the runs

Wait for the Codex process to exit before reading `codex.md`; the file exists, empty, while Codex runs. Read the first 16 lines of each log as the header.

| Observation | Action |
| --- | --- |
| Header shows `sandbox: read-only`, `reasoning effort: high` and a model | Report the model and effort with the answer |
| Header shows another sandbox or effort | Discard that answer and tell the user |
| Non-zero exit or empty `codex.md` | Show the end of the log to the user; do not retry blindly |
| Log contains `out of credits` outside the answer | Skip Codex, say so once, continue with Fable |
| Log contains `failed to spawn code-mode host` | Stop and tell the user; Codex could read no files |
| Adversarial or review answer cites no file from the material | Treat it as unverified |
| Agent result `resolvedModel` is not a Fable model | Attribute the answer to that model |

## 5. Report

1. Disagreements first: between the two reviewers, and between either reviewer and the main agent.
2. Each finding attributed (`Codex (<model>, high)`, `Fable (<resolvedModel>)`), with the main agent's verdict: agree, disagree with evidence, or unverified.
3. Verify a finding against the code before acting on it.

## Privacy

Codex sends the packet and every file it opens to OpenAI. The read-only sandbox does not stop it from opening files outside the material, such as a private repository next to the named one. The packet carries the user's words with secrets redacted, rulings, proposal, material and task; memory notes, email addresses and session context stay out. Delete the run directory when the user no longer needs it.
