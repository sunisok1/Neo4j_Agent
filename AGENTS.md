# Neo4j_Agent — Agent Instructions

This file is the **tool-agnostic entry point** for any coding agent (Claude Code, Cursor,
Codex, DeepSeek, or others). It is not tied to a specific vendor's config format.

## Project overview

This repo manages a Neo4j graph, with `Instance/` running a local Neo4j (Docker) plus
scripts to pull/push data from/to a remote Neo4j Aura instance. See `Instance/README.md`
for setup details.

## Rules and skills (canonical source of truth)

All behavioral rules and reusable skills live under **`.agent/`**, independent of any
specific agent tool:

- `.agent/rules/` — always-apply behavioral rules (plain Markdown).
- `.agent/skills/` — task-specific skills, using the portable `SKILL.md` format
  (YAML frontmatter with `name` + `description`, then instructions).

Tool-specific directories (`.cursor/`, `.claude/`, etc.) either symlink into `.agent/`
or contain a thin adapter that points back to it, so the content is maintained in one
place. **When updating a rule or skill, edit the file under `.agent/`.**

### Active rules

- [`.agent/rules/neo4j-cypher-first.md`](.agent/rules/neo4j-cypher-first.md) — prefer
  emitting plain Cypher over full scripts when the user wants to change the graph.

### Active skills

- [`.agent/skills/neo4j-access/SKILL.md`](.agent/skills/neo4j-access/SKILL.md) — how to
  connect to the local (default) or remote/Aura Neo4j instance, credentials, and the
  Python driver pattern used in this repo.

## Notes for specific tools

- **Cursor**: reads `.cursor/rules/*.mdc` and `.cursor/skills/*/SKILL.md` (symlinked to
  `.agent/`), in addition to this file if AGENTS.md support is enabled.
- **Claude Code**: reads `CLAUDE.md` (which imports this file) and `.claude/skills/*/SKILL.md`
  (symlinked to `.agent/`).
- **Codex / other AGENTS.md-aware tools**: read this file directly.
