# Find Code Command

`/find-code` checks if your repo already has the code you need, before anyone writes it again.

You describe what the code should do. Claude Code searches the repo, reads the matches, and tells you which one it would reuse. It does not write or change any code.

## Install

Run this in your project folder:

```bash
mkdir -p .claude/commands
curl -fsSL -o .claude/commands/find-code.md https://raw.githubusercontent.com/tomeraitz/dotclaude-templates/main/.claude/commands/find-code.md
```

To have it in all your projects, use `~/.claude/commands` instead of `.claude/commands` in both lines.

You can also copy the file [`find-code.md`](../.claude/commands/find-code.md) by hand. Then start a new Claude Code session.

## Usage

```
/find-code <what the code should do> [in <folder>]
```

The folder is optional. Claude looks there first, and then in the rest of the repo.

```
/find-code turns a date into "3 hours ago" in internal
/find-code cuts a long text and adds "..." at the end
```

**Tip:** describe what the code does, not the name you think it has. The function may have a name you would never guess.

## Example: Code That Exists

This is from a test on [cli/cli](https://github.com/cli/cli), the public repo of the GitHub CLI:

```
/find-code turns a date into "3 hours ago" in internal
```

It found 4 matches. Here are the first one and the advice at the end:

```
1. internal/text/text.go:46 FuzzyAgo
   What it does: Takes two times (now first, then the date) and returns text like "about 3 hours ago".
   Different from what you need: It adds the word "about", and it takes a time.Time, not a date string.

Reuse: FuzzyAgo. It is the closest fit, and many commands already use it (pr view, issue view, release view).
```

The function is called `FuzzyAgo`. Would you have searched for that name?

## Example: Code That Does Not Exist

In the same repo:

```
/find-code converts a temperature from Celsius to Fahrenheit
```

The answer was "Nothing found", with the words it tried, like `celsius`, `°F`, `9/5` and `273.15`, and the folders it searched. So you can see how well it looked before you believe it.

## Good to Know

- **Wrong folder:** if the folder does not exist, it tells you and searches the whole repo.
- **No description:** if you type only `/find-code`, it asks what the code should do.
- **Only when you ask:** Claude does not start this command by itself. You type it.
- **No file edits:** the command turns off the tools that write and edit files until your next message.
- **It can still miss things:** when it finds nothing, read the words it tried. If you know a better word, run it again with that word.

## Read More

How agents search a codebase, and why they sometimes miss code that is there: [Codebase Search: How Agents Find Code](https://vibki.com/blog/codebase-search-how-agents-find-code)
