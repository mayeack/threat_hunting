# MCP Skills Backup

Backup of Cursor AI agent skills.

## Structure

### `skills/` — Custom Skills

| Skill | Description |
|-------|-------------|
| **peak-threat-hunting-v2** | PEAK framework threat hunting in Splunk with Notable Event generation |
| **peak-threat-hunting** | Original PEAK threat hunting skill (disabled) |
| **splunk-dashboard-studio** | Build Splunk Dashboard Studio dashboards using JSON definitions |
| **splunk-ta-development** | Build Splunk Technology Add-ons (TAs) with props/transforms config |

### `skills-cursor/` — Cursor-Managed Skills

| Skill | Description |
|-------|-------------|
| **create-rule** | Create Cursor rules for persistent AI guidance |
| **create-skill** | Guide for authoring new Agent Skills |
| **create-subagent** | Create custom subagent types |
| **migrate-to-skills** | Migrate existing configurations to skills format |
| **shell** | Shell command execution specialist |
| **update-cursor-settings** | Modify Cursor/VSCode user settings |

## Restore

To restore, copy the directories back:

```bash
cp -r skills/* ~/.cursor/skills/
cp -r skills-cursor/* ~/.cursor/skills-cursor/
```
