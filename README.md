# MCP Skills

Splunk threat-hunting and dashboard-building Agent Skills, packaged for four agent platforms:
**Claude Code**, **Cursor**, **Google Antigravity**, and **OpenAI Codex**.

Each platform directory is self-contained — copy the one you need into your skills directory and it works as-is.

## Skills

| Skill | Description |
|-------|-------------|
| **peak-threat-hunting-v2** | Threat hunting in Splunk via the PEAK framework (Prepare, Execute, Act with Knowledge). Supports hypothesis-driven, baseline, and model-assisted (M-ATH) hunts, maps findings to MITRE ATT&CK, and creates Notable Events in Splunk ES via `sendalert notable`. Every hunt delivers a paired Markdown + self-contained HTML report (charts, severity badges, executive summary) for CISO review. |
| **splunk-dashboard-studio** | Build Splunk Dashboard Studio dashboards from JSON definitions. Covers visualization selection, layout, tokens, interactivity, dynamic options syntax (DOS), and conditional formatting. |

The two are designed to work together: a PEAK hunt that reaches Detection Hierarchy Level 2 hands its queries and findings to `splunk-dashboard-studio` to produce a monitoring dashboard.

## Layout

```
claude-code/ | cursor/ | antigravity/ | codex/
├── peak-threat-hunting-v2/
│   ├── SKILL.md
│   ├── HUNT_TEMPLATES.md      # hunt report + metrics templates
│   ├── HTML_REPORT.md         # CISO-ready HTML report template + chart specs
│   ├── MITRE_MAPPING.md       # ATT&CK technique hunting guidance
│   └── SPL_PATTERNS.md        # common hunting SPL patterns
└── splunk-dashboard-studio/
    ├── SKILL.md
    ├── viz-reference.md       # visualization type catalog
    └── examples.md            # full dashboard definition examples
```

## Install

Copy the skill directories from your platform's folder into the target path below.

| Platform | Personal scope | Project scope |
|----------|----------------|---------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |

```bash
# Claude Code (personal scope)
mkdir -p ~/.claude/skills && cp -R claude-code/* ~/.claude/skills/

# Cursor
mkdir -p ~/.cursor/skills && cp -R cursor/* ~/.cursor/skills/

# Antigravity
mkdir -p ~/.gemini/config/skills && cp -R antigravity/* ~/.gemini/config/skills/

# Codex
mkdir -p ~/.agents/skills && cp -R codex/* ~/.agents/skills/
```

Never install into `~/.cursor/skills-cursor/` — that directory is reserved for Cursor's built-in skills and is managed automatically.

## Requirements

- **A Splunk MCP server**, connected to your agent. The skills call its tools directly.
- **Splunk Enterprise Security**, for Notable Event creation only. `peak-threat-hunting-v2` checks for ES at the start of a hunt and degrades gracefully to findings-and-dashboards if it is absent.

### MCP tool names

The skills are not tied to any particular Splunk MCP server implementation. They refer to tools by **logical name** and instruct the agent to resolve each one against the connected server's actual tool list at the start of a session:

| Logical name | Capability |
|--------------|------------|
| `run_query` | Execute an SPL search |
| `list_indexes` | List available indexes |
| `list_knowledge_objects` | List saved searches, alerts, macros |

Any Splunk MCP server that can run SPL works — whether it names its query tool `run_splunk_query`, `splunk_run_query`, `search`, or something else.

## What differs between the versions

The skill content is substantially identical across platforms. The versions diverge only where the platforms genuinely differ:

| | Claude Code | Cursor | Antigravity | Codex |
|---|---|---|---|---|
| Dashboard build | Optional `dashboard-studio-builder` subagent via the Agent tool, else inline | Optional `dashboard-studio-builder` subagent, else inline | Inline (no subagent primitive) | Inline (no subagent primitive) |
| User confirmation | `AskUserQuestion` tool | `AskQuestion` tool | Conversational | Conversational |
| Skill invocation | Implicit, by description | Implicit, by description | Implicit, by description | Implicit, or explicit via `$skill-name` |
| MCP tool naming | `mcp__<server>__<tool>` namespacing | Server-exposed names | Server-exposed names | Server-exposed names |

### Builder subagent

`splunk-dashboard-studio` can delegate dashboard construction to a `dashboard-studio-builder` subagent. **That subagent is not distributed with this repo** — it is an optional accelerator. Every version builds dashboards inline without it, using the schema, visualization reference, and design standards in the skill itself. The Antigravity and Codex versions are written for the inline path only, since neither platform has a subagent equivalent; on Antigravity you can register a workflow in `.agents/workflows/` to make the sequence repeatable.

## Safety note

`peak-threat-hunting-v2` writes to Splunk ES. Creating a Notable Event raises an alert that pages downstream on-call, so every version requires explicit per-finding user confirmation before calling `sendalert notable`.

## References

- [Agent Skills in Antigravity](https://antigravity.google/docs/skills) · [Authoring Antigravity Skills codelab](https://codelabs.developers.google.com/getting-started-with-antigravity-skills)
- [Build skills — Codex](https://learn.chatgpt.com/docs/build-skills)
- [Splunk Dashboard Studio](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports/dashboard-studio/) · [Splunk UI Design System](https://splunkui.splunk.com/DesignSystem/Overview)
