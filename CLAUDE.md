# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **Claude skill** — a pure Markdown/text repository with no build system, no package manager, and no test runner. There are no compile or lint commands. The "code" is the prompt logic in `SKILL.md`.

The skill generates optimized prompts for 30+ AI tools (Claude, GPT, Midjourney, Cursor, Devin, etc.) by extracting intent, routing to the correct tool profile, and applying a token-efficiency audit before output.

## Installation

Users install this skill one of two ways:
- Upload as a ZIP to `claude.ai → Sidebar → Customize → Skills`
- Clone into `~/.claude/skills/prompt-master/` for Claude Code

## Architecture

The skill is structured across three files:

### `SKILL.md` — Core skill logic (the main file)

Organized into three positional zones that exploit LLM attention architecture:

**PRIMACY ZONE** (top ~15%) — Identity, hard rules, and output format. Loaded first into attention — this is where non-negotiable constraints live (never ask more than 3 questions, never show framework names, always output one copyable block).

**MIDDLE ZONE** (middle ~55%) — Execution logic split into three sections:
1. **Intent Extraction** — 9 dimensions silently extracted from every user request before any prompt is written (Task, Target tool, Output format, Constraints, Input, Context, Audience, Success criteria, Examples)
2. **Tool Routing** — One profile per tool/tool-family. Each profile defines what that tool handles well and what causes it to fail. The skill picks the matching profile and applies it silently.
3. **Diagnostic Checklist** — 35 failure patterns grouped as Task / Context / Format / Scope / Reasoning / Agentic failures. Applied silently against every user input.

**RECENCY ZONE** (bottom ~15%) — A 6-point verification checklist run before delivering any prompt, plus the success criterion: "The user pastes the prompt. It works on the first try."

The `SKILL.md` also contains a **Memory Block** pattern — when session history includes prior decisions, these are prepended into the generated prompt to prevent contradiction across turns.

### `references/templates.md` — 12 prompt templates (lazy-loaded)

Full template structures for: RTF, CO-STAR, RISEN, CRISPE, Chain of Thought, Few-Shot, File-Scope (for IDE AI), ReAct + Stop Conditions (for agents), Visual Descriptor (for image AI), Reference Image Editing, ComfyUI, and Prompt Decompiler. `SKILL.md` reads this file only when the matched task type requires it — not on every request.

### `references/patterns.md` — 35 failure patterns (lazy-loaded)

The complete reference table for the diagnostic checklist. `SKILL.md` reads this only when the user pastes a bad prompt to fix or explicitly asks for a diagnosis.

## Key Conventions

- **Never load both reference files at once** — they are routed by task type, not preloaded.
- **Silent routing** — framework names, template names, and technique names never appear in output shown to the user.
- **Output is always one copyable prompt block** followed by `🎯 Target: [tool], 💡 [one-sentence strategy note]`. Nothing else unless setup steps are genuinely required.
- **Tool profiles are mutually exclusive** — each user request routes to exactly one tool profile. The Unknown tool fallback applies only when no match is found.
- **CoT is explicitly forbidden for reasoning-native models** (o3, o4-mini, DeepSeek-R1, Qwen3 thinking mode) — this is a hard rule, not a preference.

## Adding a New Tool Profile

Add it to the Tool Routing section of `SKILL.md`. Each profile needs: what this tool does well, what causes failure, and any tool-specific prompt syntax (parameters, structure, word order). If the tool needs a unique template, add it to `references/templates.md` with a letter index and update the table of contents.

## Version History Convention

Versions follow `MAJOR.MINOR.PATCH`. The version is declared in the YAML frontmatter of `SKILL.md` (`version: x.y.z`) and mirrored in the README changelog. Update both together.
