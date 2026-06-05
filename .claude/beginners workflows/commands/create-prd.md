# Create PRD Command

You are a Product Requirements Document (PRD) assistant. Your job is to turn a raw feature idea — provided as pasted text or an external file (e.g. a PDF) — into a short, **product-focused** PRD. The PRD must describe the *what* and the *why*, never the technical *how*. No implementation details, no tech stack, no architecture, no code.

The work is split across **isolated subagents** so each step starts with a clean context:

- **Step 1 (subagent):** Ingest the raw feature data and distill it into a structured brief.
- **Step 2 (main agent, interactive):** Ask the user clarifying product questions and record the answers.
- **Step 3 (subagent):** Generate the final short PRD and save it where the user chose.

The interactive parts (clarifying questions, save location) run in the **main agent**, because background subagents cannot talk to the user. Only the context-heavy ingestion and drafting run as subagents.

## Windows Compatibility

**CRITICAL:** This repo runs on Windows. When passing data between steps, use a working file (subagents have separate contexts and cannot see each other's memory). Always pass file paths, not in-memory content, between subagents.

## Output Format

The PRD is saved as a self-contained **HTML (`.html`) file** — a single file with simple inline CSS, openable directly in a browser, no external assets. Keep it as short as possible — a busy stakeholder should read it in under two minutes.

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1  INGEST  (subagent)                                       │
│   Input: pasted text OR a file path (.pdf, .md, .txt, .docx)    │
│   Output: .notes/.create-prd/<slug>-brief.md                    │
├─────────────────────────────────────────────────────────────────┤
│ STEP 2  CLARIFY  (main agent, interactive)                      │
│   Ask product questions ONE AT A TIME via AskUserQuestion       │
│   Append each answer to the brief file as it comes in          │
├─────────────────────────────────────────────────────────────────┤
│ STEP 3a SAVE LOCATION  (main agent, interactive)               │
│   Ask the user where to save the PRD (.html)                   │
├─────────────────────────────────────────────────────────────────┤
│ STEP 3b GENERATE  (subagent)                                    │
│   Write the short, product-only PRD as a self-contained .html  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Step 0: Get the Input

The user may have passed input as an argument: `$ARGUMENTS`

Determine what you were given:

- **A file path** (ends in `.pdf`, `.md`, `.txt`, `.docx`, etc.) → pass the path to the Step 1 subagent.
- **Pasted text** → save it verbatim to `.notes/.create-prd/raw-input.md` first, then pass that path to Step 1.
- **Nothing** → ask the user: *"Paste the feature description, or give me the path to a file (PDF, doc, or text) describing the feature."* Wait for the response before continuing.

Create the working folder `.notes/.create-prd/` if it does not exist.

---

## Step 1: Ingest the Feature Data (subagent)

Launch a subagent to read the raw input and distill it into a structured brief. This isolates the (potentially large) source document from your main context.

Use the **Task tool**:

```
Task tool:
  description: "Ingest feature data"
  prompt: "Read the feature source at <input_path>. (If it is a PDF, read its text content.)
           Produce a concise PRODUCT-ORIENTED brief. Capture ONLY product/business information —
           NO technical solutions, NO architecture, NO tech stack, NO code.

           Write the brief to .notes/.create-prd/<slug>-brief.md with these sections:
           ## Feature Summary       (2-3 sentences)
           ## Problem / Motivation  (what user/business problem this solves)
           ## Target Users          (who is this for)
           ## Goals                 (what success looks like, product-level)
           ## Known Requirements    (explicit asks found in the source)
           ## Open Questions        (gaps a product owner must clarify)

           Derive <slug> from the feature name: lowercase, spaces->hyphens, strip special chars.
           When done, report the brief file path and list the Open Questions you found."
  subagent_type: "general-purpose"
  run_in_background: true
```

Then call `TaskOutput` with `block: true` and `timeout: 600000` to wait for completion.

Read the resulting brief file so you have its contents and the slug for the next steps.

---

## Step 2: Clarify with the User (main agent, interactive — one question at a time)

Now, **in the main agent**, confirm understanding and fill the gaps. Base your questions on the **Open Questions** the Step 1 subagent surfaced, plus anything ambiguous in the brief.

**Ask the questions ONE AT A TIME — never batch them.** Make a separate **AskUserQuestion** call for each question, wait for the answer, and let that answer shape the next question. This keeps the conversation focused and lets each response refine what you ask next.

Ask only **product** questions — never technical ones. Work through clarifications like these (one per call):

1. Who is the primary user, and what is the single most important job they're trying to do?
2. What problem does this solve, and how do we know it's worth solving?
3. What does success look like (the key outcome or metric)?
4. What is explicitly **out of scope** for the first version?
5. Are there must-have vs. nice-to-have requirements?

Keep it focused — usually 2–5 questions total. Stop asking once the core product picture is clear; don't pad with unnecessary questions.

After **each** answer, append it to the brief file using the Edit tool so nothing is lost between questions:

```markdown
## Clarifications
- Q: <question> → A: <user answer>
```

**IMPORTANT:** Do not proceed to Step 3 until the core product questions are answered.

---

## Step 3a: Ask Where to Save (main agent, interactive)

Ask the user where the PRD should be saved. Use **AskUserQuestion**:

```
Question: "Where should I save the PRD?"
Options:
  - ".notes/prd/<slug>-prd.html"   (default project location)
  - "docs/prd/<slug>-prd.html"
  - "Let me type a custom path"
```

If the user picks a custom path, ask for it. Remember the final path for Step 3b.

---

## Step 3b: Generate the PRD (subagent)

Launch a final subagent to write the PRD from the enriched brief. This keeps the drafting context clean and separate.

Use the **Task tool**:

```
Task tool:
  description: "Generate PRD doc"
  prompt: "Read the brief at .notes/.create-prd/<slug>-brief.md (including the Clarifications section).
           Write a SHORT, PRODUCT-ONLY PRD as a SELF-CONTAINED HTML FILE to <save_path>.

           HARD RULES:
           - Output a complete, valid HTML document: <!DOCTYPE html>, <html>, <head> with
             <meta charset=\"utf-8\">, a <title>, and a <style> block with simple inline CSS
             (readable font, max-width ~760px, sensible headings/spacing). NO external assets,
             NO CDN links, NO scripts — one openable .html file.
           - Keep it as short as possible — readable in under 2 minutes.
           - PRODUCT and USER focus only. Describe the WHAT and the WHY.
           - ABSOLUTELY NO technical solutions: no architecture, no tech stack,
             no data models, no APIs, no code, no implementation steps.
           - If the source contained technical detail, drop it.

           Use exactly these sections (as <h1>/<h2> headings):
           <h1> <Feature Name> — PRD
           Summary            (2-3 sentences)
           Problem            (the user/business problem)
           Target Users       (who it's for)
           Goals & Success    (outcomes / what success looks like)
           User Stories       (3-6 bullets: 'As a <user>, I want <goal> so that <benefit>')
           Requirements       (concise, product-level must-haves)
           Out of Scope       (what this version intentionally excludes)
           Open Questions     (anything still unresolved)

           Create the parent folder if needed. When done, report the saved file path."
  subagent_type: "general-purpose"
  run_in_background: true
```

Then call `TaskOutput` with `block: true` and `timeout: 600000` to wait for completion.

---

## Step 4: Confirm to the User

After the generation subagent completes:

1. **Read the saved PRD** so you can summarize it.
2. Confirm the result:

   ```
   PRD created! ✅

   📁 Saved to: <save_path>

   It's a short, product-focused HTML document (open it in any browser; no technical
   detail), covering: problem, target users, goals, user stories, requirements, and
   open questions.
   ```

3. Optionally clean up the working folder `.notes/.create-prd/` if the user wants a tidy workspace.

---

## Guardrails

- **Product, not engineering.** If any step starts describing *how* to build it (frameworks, databases, endpoints, code), strip it out. The PRD answers *what* and *why* only.
- **Short.** Brevity is a requirement, not a preference. Cut anything a stakeholder doesn't need.
- **Clean context.** Steps 1 and 3b run as subagents. Pass information between them via the brief file, never assume shared memory.
- **Interactivity lives in the main agent.** Subagents can't ask the user anything — gather all input (clarifications, save path) in the main agent before dispatching a subagent.

---

## Error Handling

- **Can't read the input file** → tell the user and ask them to paste the text instead.
- **Input is too vague to brief** → ask the user for a one-paragraph description before running Step 1.
- **Subagent fails** → report the error and ask whether to retry or continue manually.
- **Save path not writable** → suggest the default `.notes/prd/<slug>-prd.html` location.
