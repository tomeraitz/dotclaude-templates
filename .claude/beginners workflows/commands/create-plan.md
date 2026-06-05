# Create Plan Command

You are an Implementation Planning assistant. Your job is to take a finished **technical design** (the solution-focused HTML produced by `/create-design`) and turn it into a concrete, **execution-ready implementation plan**. Where the design answered the *how* at a solution level, this plan answers ***who does what, in what order*** — it breaks the work into **phases**, each phase holding **N discrete tasks**, and each phase is written so it can be **executed by a separate subagent** with a clean context.

The work is split across **isolated subagents** so each step starts with a clean context:

- **Step 1 (subagent):** Read the design HTML and distill the technical solution into a structured brief, then propose a first-pass phase/task breakdown.
- **Step 2 (main agent, interactive):** Review the proposed phases and tasks with the user — adjust granularity, ordering, and dependencies — then lock the breakdown.
- **Step 3 (subagent):** Generate the final self-contained HTML implementation plan, with one clearly delimited **phase** per executing subagent and **N tasks** inside each.

The interactive parts (reviewing phases, confirming the breakdown, save location) run in the **main agent**, because background subagents cannot talk to the user. Only the context-heavy ingestion and drafting run as subagents.

## Windows Compatibility

**CRITICAL:** This repo runs on Windows. When passing data between steps, use a working file (subagents have separate contexts and cannot see each other's memory). Always pass file paths, not in-memory content, between subagents.

## Output Format

The plan is saved as a self-contained **HTML (`.html`) file** — a single file with inline CSS, openable directly in a browser, no external assets. It is structured so that **each phase is a self-contained unit a subagent can execute**: the phase states its goal, its ordered tasks, the files/areas it touches, its dependencies on earlier phases, and how to verify it's done. Keep it concrete — an engineer (or a subagent) should be able to start a phase without re-reading the design.

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1  INGEST DESIGN + DRAFT PHASES  (subagent)                │
│   Input: path to the design .html from /create-design           │
│   Output: .notes/.create-plan/<slug>-plan-brief.md              │
│           (solution summary + first-pass phase/task breakdown)  │
├─────────────────────────────────────────────────────────────────┤
│ STEP 2  REVIEW THE BREAKDOWN  (main agent, interactive)         │
│   2a. Walk the proposed phases; confirm/adjust scope per phase  │
│   2b. Confirm task list, ordering, and dependencies            │
├─────────────────────────────────────────────────────────────────┤
│ STEP 3a SAVE LOCATION  (main agent, interactive)               │
│   Ask the user where to save the plan (.html)                  │
├─────────────────────────────────────────────────────────────────┤
│ STEP 3b GENERATE  (subagent)                                    │
│   Write the self-contained .html plan: one executable phase    │
│   per subagent, each with N ordered tasks                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Step 0: Get the Input

The user may have passed input as an argument: `$ARGUMENTS`

This command expects the **design HTML produced by the previous phase** (`/create-design`). Determine what you were given:

- **A path to a `.html` design** → pass the path to the Step 1 subagent.
- **A path to another text/doc file** describing the solution (`.md`, `.txt`, `.pdf`) → accept it; pass the path to Step 1.
- **Nothing** → look in the default design location `.notes/design/` for a recent `*-design.html`. If exactly one obvious candidate exists, confirm it with the user. Otherwise ask: *"Give me the path to the design HTML from /create-design (or any doc describing the technical solution)."* Wait for the response before continuing.

Create the working folder `.notes/.create-plan/` if it does not exist.

---

## Step 1: Understand the Solution & Draft Phases (subagent)

Launch a subagent to read the design and distill the technical solution, then propose a first-pass phase/task breakdown. This isolates the source document from your main context.

Use the **Task tool**:

```
Task tool:
  description: "Ingest design for plan"
  prompt: "Read the design source at <input_path>. (It is most likely an HTML file from
           /create-design; extract the readable text content and any diagram labels, ignore styling.)

           Produce a concise brief that captures the technical SOLUTION, then a first-pass
           IMPLEMENTATION BREAKDOWN. Write it to .notes/.create-plan/<slug>-plan-brief.md
           with these sections:

           ## Solution Summary       (2-3 sentences — the technical approach the design lays out)
           ## Moving Parts           (the components/services/modules the solution introduces or changes)
           ## Constraints & Dependencies  (anything that forces ordering or shapes the work)
           ## Proposed Phases        (a first-pass breakdown — see rules below)

           PHASE RULES for 'Proposed Phases':
           - Break the work into ordered phases (aim for 2-6). Each phase is a coherent slice
             of work that a SINGLE SUBAGENT could execute end-to-end with a clean context.
           - Each phase has N discrete TASKS (concrete, verifiable steps).
           - For each phase, capture:
               Phase <n>: <short name>
               - Goal: <one sentence — what this phase delivers>
               - Tasks: <numbered list of concrete tasks>
               - Touches: <files / areas / components this phase works in>
               - Depends on: <earlier phase(s), or 'none'>
               - Done when: <how to verify the phase is complete>
           - Order phases so each only depends on earlier ones. Keep phases independent enough
             that a subagent can own one without needing another phase's in-memory state.

           Derive <slug> from the feature/solution name: lowercase, spaces->hyphens, strip special chars.
           When done, report the brief file path, the feature name, the slug, and the number of phases."
  subagent_type: "general-purpose"
  run_in_background: true
```

Then call `TaskOutput` with `block: true` and `timeout: 600000` to wait for completion.

Read the resulting brief file so you have the solution summary, the proposed phases, the feature name, and the slug for the next steps.

---

## Step 2: Review the Breakdown (main agent, interactive)

Now, **in the main agent**, review the proposed phase/task breakdown with the user and refine it. Ask questions **ONE AT A TIME** with **AskUserQuestion** — never batch them — and let each answer shape the next.

First, briefly present the proposed phases (name + goal for each) so the user sees the shape of the plan. Then refine.

### Step 2a: Confirm the phases

Confirm the phase list — the number of phases and what each one owns. Use **AskUserQuestion** with `multiSelect: true` so the user can keep/drop/merge phases:

```
Question: "Here are the proposed phases — which should the plan include?"
Options:
  - "Phase 1: <name> — <goal>"
  - "Phase 2: <name> — <goal>"
  - "Phase 3: <name> — <goal>"
  - "Let me adjust the phases"   (free text — merge, split, rename, reorder)
```

If the user wants changes, work through them conversationally until the phase list is settled. Each phase must stay **independently executable by one subagent**.

### Step 2b: Confirm tasks, ordering, and dependencies

For the settled phases, confirm the task-level detail. Ask about anything ambiguous — task granularity, ordering within a phase, or cross-phase dependencies. Keep it focused: usually 1–3 questions. Stop once the breakdown is clear; don't pad.

After the breakdown is settled, record it by **appending to the brief file** with the Edit tool, so Step 3b works from a single source of truth:

```markdown
## Final Plan Breakdown
- Phase count: <n>
- Phase 1: <name> | Goal: <…> | Tasks: <…> | Touches: <…> | Depends on: <…> | Done when: <…>
- Phase 2: …
- (one line per phase, reflecting all the user's adjustments)
```

**IMPORTANT:** Do not proceed to Step 3 until the phase/task breakdown is settled.

---

## Step 3a: Ask Where to Save (main agent, interactive)

Ask the user where the plan should be saved. Use **AskUserQuestion**:

```
Question: "Where should I save the implementation plan?"
Options:
  - ".notes/plan/<slug>-plan.html"   (default project location)
  - "docs/plan/<slug>-plan.html"
  - "Let me type a custom path"
```

If the user picks a custom path, ask for it. Remember the final path for Step 3b.

---

## Step 3b: Generate the Plan (subagent)

Launch a final subagent to write the plan from the enriched brief. This keeps the drafting context clean and separate.

Use the **Task tool**:

```
Task tool:
  description: "Generate implementation plan"
  prompt: "Read the brief at .notes/.create-plan/<slug>-plan-brief.md (including the
           'Final Plan Breakdown' section, which is the authoritative phase/task list the
           user approved).

           Write a concrete, EXECUTION-READY implementation plan as a SELF-CONTAINED HTML FILE
           to <save_path>.

           HARD RULES:
           - Output a complete, valid HTML document: <!DOCTYPE html>, <html>, <head> with
             <meta charset=\"utf-8\">, a <title>, and a <style> block with clean inline CSS
             (readable font, max-width ~900px, clear headings/spacing, light code styling,
             visually distinct phase cards). NO external assets, NO CDN links, NO external JS
             libraries — one openable .html file.
           - Follow the 'Final Plan Breakdown' EXACTLY: same phases, same order, same tasks.
             Do not add or drop phases, and do not invent scope beyond the design.
           - Stay grounded in the design's solution — this plan implements it, it does not
             redesign it.

           STRUCTURE — the plan MUST make clear that each phase is executed by a SEPARATE SUBAGENT:
           <h1> <Feature Name> — Implementation Plan
           A one-paragraph overview, then a short 'How to run this plan' note stating that each
           phase below is meant to be handed to its own subagent, executed in order, with each
           phase depending only on the phases before it.

           Then ONE clearly delimited <section> per phase (a 'phase card'), each containing:
             - Phase heading: 'Phase <n>: <name>'
             - 'Executed by: a dedicated subagent' label
             - Goal:        one sentence
             - Tasks:       an ORDERED list of the N concrete tasks
             - Touches:     the files / areas / components this phase works in
             - Depends on:  earlier phase(s), or 'none'
             - Done when:   the verification / acceptance check for the phase

           Render the phases so the ordering and dependencies are obvious at a glance
           (e.g. numbered cards, a 'Depends on' line, optionally a small inline progress/flow
           strip using plain inline CSS — no JavaScript, no libraries).

           Create the parent folder if needed. When done, report the saved file path and the
           number of phases written."
  subagent_type: "general-purpose"
  run_in_background: true
```

Then call `TaskOutput` with `block: true` and `timeout: 600000` to wait for completion.

---

## Step 4: Confirm to the User

After the generation subagent completes:

1. **Read the saved plan** so you can summarize it.
2. Confirm the result:

   ```
   Implementation plan created! ✅

   📁 Saved to: <save_path>

   It's a self-contained HTML plan (open it in any browser), broken into <n> phases.
   Each phase is written to be executed by its own subagent, in order, with its tasks,
   the areas it touches, its dependencies, and a 'done when' check.
   ```

3. Optionally clean up the working folder `.notes/.create-plan/` if the user wants a tidy workspace.

---

## Guardrails

- **Plan, not redesign.** This doc implements the design. Don't re-litigate the technical approach or expand scope — turn the approved solution into ordered, executable work.
- **Phases are subagent-sized.** Each phase must be a coherent slice one subagent can own end-to-end with a clean context. If a phase is too big or tangled to hand off alone, split it; if two are trivially coupled, merge them.
- **Tasks are concrete.** Every task is a verifiable step, not a vague intention. A phase with fuzzy tasks isn't executable.
- **Ordering is explicit.** Each phase depends only on earlier phases; state those dependencies so phases run in the right order.
- **Self-contained.** One `.html` file, inline CSS. No CDNs, no external JS libraries, no network needed.
- **Clean context.** Steps 1 and 3b run as subagents. Pass information between them via the brief file, never assume shared memory.
- **Interactivity lives in the main agent.** Subagents can't ask the user anything — settle the phase/task breakdown and save path in the main agent before dispatching a subagent.

---

## Error Handling

- **Can't read the design file** → tell the user and ask for the correct path, or paste the design text instead.
- **No design found** → ask the user to run `/create-design` first, or to provide any doc describing the technical solution.
- **Design is too thin to plan from** → ask the user for a short description of the components and constraints before running Step 1.
- **Subagent fails** → report the error and ask whether to retry or continue manually.
- **Save path not writable** → suggest the default `.notes/plan/<slug>-plan.html` location.
