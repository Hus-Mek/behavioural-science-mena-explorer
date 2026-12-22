# AGENTS.md — Behavioural Science MENA Explorer

> Auto-loaded by Hermes Agent from the working directory at session start.
> This file has priority over CLAUDE.md and .cursorrules.

---

## Obsidian vault (mandatory)

**Vault path:** `C:\Users\USER\ObsidianVault`. This path wins over any path a skill gives.

- **Before work:** search `wiki/index.md` and `Claude Sessions/` for this project.
- **After meaningful work:** write `Claude Sessions/YYYY-MM-DD-HHMM-localled.md` with frontmatter (`date`, `project`, `tags`) and the sections Topic, Key Decisions, Files Modified, and Open Issues. Then add a line to `wiki/log.md`.
- **History before September 2026** is in the old vault. Read it, don't write there: `C:\Users\USER\Documents\Obsidian Vault\01_Projects\Behavioural Science MENA Explorer.md`

---

## Delegation Pattern — MANDATORY

For ALL coding tasks (anything touching server.py, index.html, scraper.py, or any file):

1. **PLAN first.** Write out the approach: files to change, exact edits, edge cases. Do NOT write any code yet.
2. **DELEGATE implementation.** Use `delegate_task` with `goal` (what to build), `context` (the plan + all relevant background), `file paths to modify`, `edge cases`, `verification steps`.
3. **REVIEW results.** Read the changed files, verify they compile/parse, then report to user.

**Exception:** Simple one-liner fixes (typos, single-line config changes, trivial edits) can be done directly. If the task requires patching more than 1 file or more than 10 lines, delegate.

Before delegating, read the relevant code to understand the current state. Pass all context the subagent needs in the `context` field.

---

## Project: Behavioural Science MENA Explorer

**Location:** `C:\Users\USER\localled`
**Port:** 3000 (binds 127.0.0.1 only — do NOT change back to `("", port)`, that exposed config.json and both API keys to the LAN)
**LLM:** poolside/laguna-s-2.1:free (reasoning model — needs max_tokens=2000+, timeout=300s). Verified live 2026-08-05; the previous `laguna-m.1:free` 404s ("No endpoints found"), as do `qwen3-coder:free` (paid-only now) and `gemini-2.0-flash-001`. Re-verify the chain against `https://openrouter.ai/api/v1/models` when AI features misbehave — free model IDs rot without warning.
**Stack:** server.py (Python HTTP), index.html (single-file dark mode frontend), scraper.py
**Data:** `data/raw/papers_*.json`

### Key Gotchas
- Reasoning model returns `content: null` when max_tokens too low — always check `reasoning` field fallback
- Server auto-shutdown on tab close via `navigator.sendBeacon('/api/shutdown')`
- Analysis cached: `data/analysis_cache.json` + `data/analyses/{paper_id}.json`
- Clustering: batch mode for >50 papers, merge with existing clusters
- Chat: phrase matching for keyword pre-filter (prevents "com-b" matching "combinations")

### System Prompt Priority
Hermes loads ONE project context file: `.hermes.md` > `AGENTS.md` > `CLAUDE.md` > `.cursorrules`.
This AGENTS.md is the one that wins. Put ALL persistent rules here.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, invoke the `skill` tool with `skill: "graphify"` before doing anything else.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
