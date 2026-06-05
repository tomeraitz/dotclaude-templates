# Run Plan Command

You are a plan execution assistant. Your job is to take the **implementation plan** (the phased HTML produced by `/create-plan`) and the **technical design** (the HTML produced by `/create-design`), and execute the plan **one phase at a time** using subagents — making sure every phase is implemented **in line with the design guidelines**.

For each phase you do two things:

- **Step 1 — Build the prompt:** Write a focused execution prompt for the phase's subagent. Bake the design guidelines into that prompt so the subagent implements the phase *the way the design says to*.
- **Step 2 — Execute the subagent:** Launch the subagent with that prompt and wait for it to finish before moving to the next phase.

## Windows Compatibility

**CRITICAL:** This repo runs on Windows. Subagents have separate contexts and cannot see each other's memory or yours. Always pass the **file paths** of the plan and the design into each subagent's prompt — never paste their full contents from memory.

## Step 0: Get the Inputs

The user may have passed input as an argument: `$ARGUMENTS`

This command needs **two files**:

1. **The plan** — the phased `.html` from `/create-plan` (lists Phase 1..N, each with Goal / Tasks / Touches / Depends on / Done when).
2. **The design** — the `.html` from `/create-design` (the technical approach the implementation must follow).

Figure out what you were given:

- **Two paths provided** → use them as plan + design.
- **One path provided** → assume it's the plan; look in `.notes/design/` for a matching `*-design.html` and confirm it with the user. If you can't find one, ask for the design path.
- **Nothing provided** → look in `.notes/plan/` for a recent `*-plan.html` and in `.notes/design/` for a recent `*-design.html`. Confirm both with the user. If unclear, ask:
  *"Give me the path to the plan (.html from /create-plan) and the design (.html from /create-design)."*
  Wait for the response before continuing.

**Read both files** (extract the readable text/diagram labels from the HTML, ignore styling) so you understand the phases and the design guidelines.

---

## Step 1: Build the Execution Prompt for Each Phase

Parse the plan into its ordered phases. For **each phase**, extract:

- **Phase number & name**
- **Goal** — what the phase delivers
- **Tasks** — the ordered, concrete steps
- **Touches** — files / areas / components
- **Depends on** — earlier phases
- **Done when** — the verification check

From the **design**, distill the **guidelines that constrain how this phase is built** — the technical approach, the components/contracts it must respect, naming/structure conventions, and anything the design explicitly mandates.

Then compose a single execution prompt for the phase's subagent that combines the two. Use this shape:

```
Execute Phase <n>: <name> of the implementation plan.

PLAN FILE:   <plan_path>
DESIGN FILE: <design_path>
(Open both for full context — extract text from the HTML, ignore styling.)

PHASE GOAL:  <goal>
TASKS (do these, in order):
  1. <task>
  2. <task>
  ...
TOUCHES:     <files / areas>
DEPENDS ON:  <earlier phases — assume they are already done>
DONE WHEN:   <verification check>

DESIGN GUIDELINES YOU MUST FOLLOW:
  - <guideline distilled from the design>
  - <guideline distilled from the design>
  ...
Implement the phase so it matches the design exactly — do NOT redesign or expand scope.
Do NOT ask questions; just implement. When done, report the files you changed and how
you verified 'Done when'.
```

---

## Step 2: Execute the Subagent for the Phase

Launch the phase with the **Task tool**, then wait for it to finish before starting the next phase:

```
Task tool:
  description: "Run Phase <n>"
  prompt: <the execution prompt you built in Step 1>
  subagent_type: "general-purpose"
  run_in_background: true
```

Then call `TaskOutput` with `block: true` and `timeout: 600000` to wait for completion.

**Run phases strictly in order** — a phase may depend on earlier ones, so never start a phase before the previous one has finished. After each phase, briefly show what the subagent reported.

---

## Step 3: Confirm to the User

After the last phase completes, summarize:

```
Plan executed! ✅

Plan:   <plan_path>
Design: <design_path>

Ran <n> phases in order, each implemented to follow the design guidelines:
  - Phase 1: <name> — <one-line result>
  - Phase 2: <name> — <one-line result>
  ...
```

---

## Guardrails

- **Design is the law.** Every phase prompt must carry the relevant design guidelines, and the subagent must build to match them. The plan says *what* to do; the design says *how* it must be done.
- **Implement, don't redesign.** Subagents execute the approved plan and design. They don't re-litigate the approach or add scope.
- **One phase at a time, in order.** Respect `Depends on` — never run a phase before its dependencies are done.
- **Pass paths, not memory.** Each subagent gets the plan path and design path in its prompt; it reads them itself.
- **Subagents can't ask questions.** Settle the plan/design paths in the main agent (Step 0) before dispatching any subagent.

---

## Error Handling

- **Can't read the plan or design file** → tell the user and ask for the correct path.
- **Plan has no parseable phases** → ask the user to run `/create-plan` first, or point you at the right file.
- **A phase subagent fails** → report the error and ask whether to retry the phase, skip it, or stop.
