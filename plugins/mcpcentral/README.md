# mcpcentral Plugin (core)

The base plugin for the MCPCentral marketplace. Three skills:

- **`mcp-registry`** — discover and configure MCP servers from the official registry and mcpcentral.io. Pure HTTP, no authentication required.
- **`totext-local`** — universal local content extraction and summarization. Routes summarization-model selection through `mcpcentral-llm-info`; uses third-party local backends for execution (`local-vision`, `mcp-ollama`, `exa-mcp-server`); falls back to native Claude when those aren't installed.
- **`whoami`** — identity and tenancy introspection via `mcpcentral-mcp-gateway`.

## Install

```bash
/plugin marketplace add mcpcentral-io/skills
/plugin install mcpcentral@mcpcentral-skills
```

## Auto-wired MCP Servers

The plugin's `.mcp.json` connects three mcpcentral.io HTTP servers:

| Server | Used by |
|---|---|
| `mcpcentral-registry` | `mcp-registry` (semantic-search MCP variant only — REST endpoints don't need this) |
| `mcpcentral-mcp-gateway` | `whoami` |
| `mcpcentral-llm-info` | `totext-local` (model routing) |

## First-time Setup (OAuth)

`mcpcentral-registry` and `mcpcentral-mcp-gateway` use OAuth on first use. When you first invoke a skill that needs them, the skill detects pre-auth state (only `authenticate` / `complete_authentication` tools available) and walks you through:

1. Skill calls `mcp__<server>__authenticate` → returns a URL.
2. You open the URL in your browser and complete sign-in.
3. Skill calls `mcp__<server>__complete_authentication` → data tools become available.

This happens once per machine. `mcpcentral-llm-info` does not require OAuth.

## Third-party Dependencies (totext-local only)

`totext-local` orchestrates extraction backends that this plugin does **not** ship:

| Backend | Purpose | Install |
|---|---|---|
| `local-vision` MCP | Image OCR | `claude mcp add -s project local-vision local-vision serve .` |
| `mcp-ollama` | Local model inference | `uvx mcp-ollama` (with `ollama serve` running) |
| `exa-mcp-server` | URL extraction | `/plugin install exa-mcp-server` |

If any backend is missing, `totext-local` falls back to native Claude (Claude reads images / summarizes text directly) and tags the output with `metadata.summarizer.source = "claude-native"`. The skill stays usable on a stock install — it just uses Claude in-context instead of a dedicated backend.

## Evals

Each skill ships with `evals/evals.json` (skill-level) and `evals/mcp-server-evals.json` (MCP-tool-level).
