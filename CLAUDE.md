# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Claude Code skill/plugin** that provides "second opinion" functionality by integrating Google's Gemini CLI. When Claude Code creates a plan, Gemini automatically reviews it via a PostToolUse hook before the user approves. It also supports **Large Context Delegation** to process massive amounts of code or logs using Gemini's 1M-2M context window.

## Architecture

```
.claude-plugin/plugin.json   - Plugin metadata (name, version, skill paths)
skills/gemini/SKILL.md       - Skill definition (invoked via /gemini or hooks)
hooks/plan-review.sh         - Bash hook triggered on ExitPlanMode
hooks/settings-snippet.json  - Template for ~/.claude/settings.json hook config
```

### Context Delegation Pattern
When Claude needs to process a large number of files or massive log files:
- **Claude (Executor)** decides to use the `gemini` skill.
- **Gemini (Scout)** reads and analyzes the bulk data using its large context window.
- **Gemini** returns a concise summary or specific data points.
- **Claude** uses this summary to continue its task or inform the native `/advisor`.

- **No build system, no dependencies, no tests** — this is a configuration-only package
- Skills are Markdown files with YAML frontmatter (`name`, `description`)
- The hook reads plan content from stdin (JSON with `tool_input.planFile` and `cwd`), calls `gemini -p`, and outputs the review to stdout

## Key CLI Command

The core integration point is:
```bash
gemini -p "prompt here"
```
This is Gemini CLI's headless/non-interactive mode. Model selection uses `--model <name>`.

## Installation Flow

Users install by copying `skills/gemini/SKILL.md` to `~/.claude/skills/gemini/` and `hooks/plan-review.sh` to `~/.claude/hooks/`, then adding the hook config from `settings-snippet.json` to their `~/.claude/settings.json`.

## Models

- `gemini-3-flash-preview` — default, fast queries
- `gemini-3-pro-preview` — deep analysis, architecture decisions
