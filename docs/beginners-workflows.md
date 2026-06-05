# Beginners Workflows

A beginner-friendly set of four commands that take a raw feature idea all the way to working code — one clear step at a time. Each command produces a self-contained HTML document and hands it off to the next command in the chain.

## The Flow

```
/create-prd  ──▶  /create-design  ──▶  /create-plan  ──▶  /run-plan
   (what & why)     (the how)          (who does what)     (build it)
```

Each step consumes the output of the previous one:

1. **`/create-prd`** turns your idea into a **PRD** (Product Requirements Document) — the *what* and the *why*.
2. **`/create-design`** turns that PRD into a **technical design** — the *how*, with a UML diagram.
3. **`/create-plan`** turns that design into a **phased implementation plan** — *who does what, in what order*.
4. **`/run-plan`** executes that plan **one phase at a time**, building the feature in line with the design.

---

## The Commands

### `/create-prd` — Idea → Product Requirements

Takes a raw feature idea (pasted text or a file like a PDF/doc) and produces a short, **product-focused** PRD. It describes *what* the feature is and *why* it matters — never the technical *how*.

- **Input:** pasted text, or a path to a `.pdf` / `.md` / `.txt` / `.docx`.
- **What it does:** ingests your idea, asks you a few **product** clarifying questions (one at a time), then writes the PRD.
- **Output:** a self-contained `.html` PRD (default `.notes/prd/<slug>-prd.html`) — readable in under 2 minutes, covering problem, target users, goals, user stories, requirements, and open questions.

### `/create-design` — PRD → Technical Design

Takes the PRD and produces a short, **solution-focused** design document — the *how* behind the *what*.

- **Input:** the PRD `.html` from `/create-prd` (or any doc describing the feature).
- **What it does:** asks what *kind* of design it is (frontend / backend / system / custom), proposes up to 5 focused sections, and strongly recommends a UML diagram.
- **Output:** a self-contained `.html` design (default `.notes/design/<slug>-design.html`) with an **animated UML diagram** (inline SVG + CSS) explaining the solution.

### `/create-plan` — Design → Implementation Plan

Takes the technical design and turns it into a concrete, **execution-ready plan** broken into **phases**, where each phase holds N discrete tasks and is sized so a single subagent can execute it.

- **Input:** the design `.html` from `/create-design` (or any doc describing the solution).
- **What it does:** drafts a first-pass phase/task breakdown, then reviews it with you to adjust granularity, ordering, and dependencies.
- **Output:** a self-contained `.html` plan (default `.notes/plan/<slug>-plan.html`) where each phase is a self-contained unit (Goal · Tasks · Touches · Depends on · Done when).

### `/run-plan` — Plan + Design → Working Code

Takes the implementation plan **and** the design, then executes the plan **one phase at a time** using subagents — making sure each phase is built to match the design guidelines.

- **Input:** the plan `.html` from `/create-plan` and the design `.html` from `/create-design`.
- **What it does:** for each phase, builds a focused execution prompt (baking in the design guidelines), runs a subagent for that phase, and waits for it to finish before starting the next.
- **Output:** the implemented feature, built phase by phase in order, plus a per-phase summary of what changed.

---

## ⚠️ Important: Run Each Command in a New Session

**Start a fresh session (a new chat) for each command** in the chain.

Each command does a lot of work and fills the context window with details from the previous step. Running the next command in the same session means it competes for context with everything that came before — which degrades quality. Because every command writes its output to a file and the next command reads that file, you lose nothing by starting fresh:

1. Run `/create-prd` → note the saved PRD path → **start a new session**.
2. Run `/create-design` (point it at the PRD) → note the design path → **start a new session**.
3. Run `/create-plan` (point it at the design) → note the plan path → **start a new session**.
4. Run `/run-plan` (point it at the plan + design).

> Tip: when a command finishes it prints where it saved the file. Pass that path as the argument to the next command, e.g. `/create-design .notes/prd/my-feature-prd.html`.

---

## Installing These Commands

Claude Code loads slash commands from a `.claude/commands/` folder. To make these four commands available:

1. Copy the four `.md` files from [.claude/beginners workflows/commands/](../.claude/beginners%20workflows/commands/) into your project's `.claude/commands/` folder:

   - `create-prd.md`
   - `create-design.md`
   - `create-plan.md`
   - `run-plan.md`

   On Windows (PowerShell), from your project root:

   ```powershell
   New-Item -ItemType Directory -Force .claude\commands
   Copy-Item ".claude\beginners workflows\commands\*.md" .claude\commands\
   ```

2. The file name becomes the command name — `create-prd.md` → `/create-prd`.

> **Project vs. user commands:** putting them in `<project>/.claude/commands/` makes them available only in that project (and shareable via git). To use them in **every** project, copy them into your home folder instead: `~/.claude/commands/` (Windows: `C:\Users\<you>\.claude\commands\`).

---

## Using Them After Install

Once the files are in `.claude/commands/`, just type the slash command in Claude Code. You can run a command with no argument (it will ask for input) or pass the input/file path directly:

```
/create-prd          # then paste your idea, or give a file path when asked
/create-prd ./idea.pdf

/create-design .notes/prd/my-feature-prd.html
/create-plan   .notes/design/my-feature-design.html
/run-plan      .notes/plan/my-feature-plan.html  .notes/design/my-feature-design.html
```

Remember: **new session per command**, and feed each command the file the previous one produced.
