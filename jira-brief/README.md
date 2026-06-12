# Jira Morning Brief Skill

Generate your personalized Jira morning briefing with detailed change tracking.

## Usage

Invoke the skill by name in chat:

```
Generate my Jira morning briefing
```

or simply:

```
jira-brief
```

The skill will immediately generate a comprehensive briefing of your Jira tickets.

## What It Does

Generates a 5-section morning briefing:

1. **🏃 YOUR ACTIVE FOCUS** - Tickets you're currently working on
2. **🚨 BLOCKED, STALE, OR ATTENTION-NEEDED** - What needs immediate attention
3. **👁️ WATCHED & REPORTED TRACKING** - Critical updates on tickets you're watching or reported
4. **🎯 TODAY'S TOP 3 PRIORITIES** - What to focus on today
5. **💡 TIME-SAVING INSIGHTS** - Smart observations and patterns

## Features

- **Detailed Change Tracking**: Shows exactly what changed in the last 24 hours
  - Status transitions (e.g., "New → In Progress")
  - Priority escalations/de-escalations
  - Fix Version and Target Version changes
  - New comments and @mentions
  - Assignment changes
  - Blocker flags added/removed

- **Smart Filtering**: Automatically identifies:
  - Active work (In Progress, Code Review, QA)
  - Blocked tickets
  - Stale tickets (3+ days without updates)
  - Recent activity (last 24 hours)

- **Actionable Insights**: Clear "Action Needed" callouts for:
  - Unanswered @mentions
  - Questions requiring response
  - Blockers needing resolution
  - Stale tickets needing updates

## Prerequisites

- Claude Code with MCP support
- Atlassian MCP Server configured and authenticated
- Access to Jira Cloud instance

## Installation

### Manual Installation

1. Copy skill files to your Claude skills directory:
   ```bash
   cp -r jira-brief ~/.claude/skills/
   ```

2. Verify installation:
   ```bash
   ls -la ~/.claude/skills/jira-brief/
   ```

### MCP Configuration

Configure the Atlassian MCP Server in your Claude Code settings. Example:

**For Claude Code Desktop/CLI** - Add to your MCP configuration file:

```json
{
  "mcpServers": {
    "Atlassian-MCP-Server": {
      "type": "http",
      "url": "https://mcp.atlassian.com/v1/mcp/authv2"
    }
  }
}
```

**Authentication:** Follow the OAuth flow when prompted. You'll need to authorize Claude Code to access your Jira instance.

**Resources:**
- [Atlassian MCP Server Documentation](https://mcp.atlassian.com/docs)
- [Claude Code MCP Setup Guide](https://docs.anthropic.com/en/docs/claude-code/mcp)

## Example Output

```markdown
# 📧 Jira Morning Briefing — Tuesday, June 11, 2026

## 🏃 YOUR ACTIVE FOCUS (Assignee)

2 tickets currently in progress:

1. [PROJ-123] API integration — High Priority
   - Status: Code Review
   - Last updated: 2 hours ago

2. [PROJ-456] Database migration — Normal Priority
   - Status: In Progress
   - Last updated: yesterday

---

## 🚨 BLOCKED, STALE, OR ATTENTION-NEEDED ITEMS

My Blockers:
- [PROJ-789] Payment gateway — Blocked waiting on vendor

Stale Tickets (3+ days):
- [PROJ-234] Documentation — 5 days since last update
  ⚠️ Action Needed: Update or close

---

## 👁️ WATCHED & REPORTED TRACKING

**[PROJ-890]** Login timeout issue
- *What Changed:* Status: "New" → "In Progress" (by Jane, 2h ago)
- *What Changed:* Fix Version added: "v2.1.0"
- *What Changed:* New comment from Lead: "@You - ready for review?"
- *Action Needed:* Review and respond to Lead

---

## 🎯 TODAY'S TOP 3 PRIORITIES

1. Complete code review for PROJ-123
2. Follow up on PROJ-789 blocker
3. Update PROJ-234 (stale for 5 days)

---

## 💡 TIME-SAVING INSIGHTS

- You have 2 tickets in Code Review—block time for reviews
- PROJ-890 was just picked up—sync on approach
```

## Tips

- **Run every morning**: Make it part of your daily routine
- **Act on @mentions**: Respond within 24 hours
- **Address blockers first**: Unblock work immediately
- **Review stale tickets weekly**: Keep your backlog healthy

## Customization

To customize behavior, edit `SKILL.md`:

- **Stale threshold**: Change `-3d` to your preferred days
- **Status filters**: Modify the list of active statuses (In Progress, Dev, Code Review, QA)
- **Time windows**: Adjust from 24 hours to longer/shorter
- **Output format**: Change section structure or formatting

### Customization Examples

**Change stale threshold to 5 days:**
```jql
updated <= -5d
```

**Add custom statuses:**
```jql
status IN ("In Progress", "Dev", "Code Review", "QA", "Reviewing", "Testing")
```

**Extend recent activity window to 2 days:**
```jql
updated >= -2d
```

## Troubleshooting

**"Authentication failed"**
- Check Atlassian MCP Server is configured in your MCP settings
- Verify you're authenticated to your Jira Cloud instance
- Re-run MCP authentication flow

**"No tickets found"**
- This is normal if you have no assigned/watched/reported tickets
- The skill will acknowledge this gracefully

**"Skill not found"**
- Ensure `~/.claude/skills/jira-brief/` exists
- Verify SKILL.md has correct frontmatter

**JQL query errors**
- Verify your Jira instance uses the same status names (In Progress, Dev, Code Review, QA)
- Customize the JQL queries in SKILL.md to match your workflow

## Customization Notes

**Status names and workflows:** The default JQL queries assume common status names like "In Progress", "Dev", "Code Review", "QA", and "Blocked". If your Jira instance uses different status names:

1. Discover your project's workflow statuses in Jira
2. Edit `SKILL.md` to update the status filters in the JQL queries
3. Update the "Blocked" status name if your instance uses "Blocker" or another term

**Scalability:** For large backlogs, consider:
- Scoping stale tickets to active statuses only
- Capping detailed changelog fetches (e.g., top 10 by priority)
- Adjusting the stale threshold from `-3d` to a shorter window

## License

MIT License - See [LICENSE](../LICENSE) for details.

---

**Enjoy your daily productivity boost!** 🚀
