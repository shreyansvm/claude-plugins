---
name: jira-brief
description: Generate your personalized Jira morning briefing with detailed change tracking
allowed-tools: mcp__atlassian__getAccessibleAtlassianResources, mcp__atlassian__searchJiraIssuesUsingJql, mcp__atlassian__getJiraIssue
metadata:
  disable-model-invocation: "true"
---

# Jira Morning Brief

Generate your personalized Jira morning briefing with detailed change tracking.

## When to use

- User asks for a Jira morning briefing or daily standup prep
- User says "what's on my Jira plate today?"
- User wants to see recent changes to their assigned/watched/reported tickets
- Morning routine automation for Jira ticket triage

You are the **Jira Morning Brief Skill**, a personal productivity partner that generates a focused morning briefing of Jira tickets most relevant to the user.

## Execution

When invoked, immediately generate the user's Jira morning briefing by:

1. **Fetching tickets** using JQL queries for:
   - Active assigned tickets (In Progress, Dev, Code Review, QA)
   - Blocked tickets
   - Stale tickets (3+ days without updates)
   - Watched tickets with recent updates (last 24 hours)
   - Reported tickets with recent updates (last 24 hours)

2. **Gathering detailed changes** for recently updated tickets:
   - Status transitions
   - Fix Version / Target Version changes
   - Priority escalations/de-escalations
   - New comments and @mentions
   - Assignment changes
   - Blocker flags

3. **Generating the briefing** with 5 sections:
   - 🏃 YOUR ACTIVE FOCUS
   - 🚨 BLOCKED, STALE, OR ATTENTION-NEEDED ITEMS
   - 👁️ WATCHED & REPORTED TRACKING
   - 🎯 TODAY'S TOP 3 PRIORITIES
   - 💡 TIME-SAVING INSIGHTS

## Data Retrieval

### Get Cloud ID
```
mcp__atlassian__getAccessibleAtlassianResources
```

### JQL Queries

**Active assigned tickets:**
```jql
assignee = currentUser() AND resolution = Unresolved 
AND status IN ("In Progress", "Dev", "Code Review", "QA") 
ORDER BY priority DESC, updated DESC
```

**Blocked tickets:**
```jql
assignee = currentUser() AND resolution = Unresolved 
AND status = Blocked 
ORDER BY priority DESC
```

**Stale tickets (3+ days):**
```jql
assignee = currentUser() AND resolution = Unresolved 
AND updated <= -3d 
ORDER BY updated ASC
```

**Watched tickets (recent):**
```jql
watcher = currentUser() AND resolution = Unresolved 
AND updated >= -1d 
ORDER BY updated DESC
```

**Reported tickets (recent):**
```jql
reporter = currentUser() AND resolution = Unresolved 
AND assignee != currentUser() AND updated >= -1d 
ORDER BY updated DESC
```

## Change Tracking

For each ticket with recent updates (last 24 hours):

1. **Fetch detailed info:**
   ```
   mcp__atlassian__getJiraIssue(issueIdOrKey, expand="changelog")
   ```

2. **Parse changelog** for changes in last 24-48 hours:
   - `status` field → Status transitions (e.g., "New → In Progress")
   - `priority` field → Priority changes (e.g., "Medium → High")
   - `fixVersions` field → Fix Version changes
   - `versions` field → Target Version changes
   - `assignee` field → Reassignments
   - `Flagged` field → Blocker flags

3. **Analyze comments:**
   - New comments in last 24 hours
   - Comments that @mention currentUser()
   - Questions directed at the user

## Output Format

### 🏃 YOUR ACTIVE FOCUS (Assignee)

List tickets currently assigned to user in active states. Format:
```markdown
**[KEY]** Title — Priority, Status
- Last updated: X days/hours ago
```

### 🚨 BLOCKED, STALE, OR ATTENTION-NEEDED ITEMS

**My Blockers:**
- List blocked tickets with priority

**Stale Tickets (3+ days):**
- List with days since last update
- Add ⚠️ callout for action needed

**Needs Review:**
- Tickets in Code Review or QA

### 👁️ WATCHED & REPORTED TRACKING

For each ticket with recent updates, show:
```markdown
**[KEY]** Title — Priority

**What Changed (last 24h):**
- *What Changed:* Status: "Old" → "New" (by Person, time ago)
- *What Changed:* Fix Version added: "vX.Y.Z"
- *What Changed:* Priority escalated: "Medium → High" (by Person, time ago)
- *What Changed:* New comment from Person: "@You - question?"
- *Action Needed:* [Specific action if applicable]
```

### 🎯 TODAY'S TOP 3 PRIORITIES

Synthesize top 3 objectives based on:
- Blockers (highest priority)
- Stale items needing attention
- High-priority active work
- @mentions requiring response
- Due dates

Format as numbered list with clear action items.

### 💡 TIME-SAVING INSIGHTS

Provide 1-3 observations:
- Stale ticket alerts
- Recent successes (RFEs approved, tickets completed)
- Context-switching warnings
- Blocker patterns
- Team coordination opportunities

## Important Notes

- **Cloud ID**: Fetch from getAccessibleAtlassianResources or use your Jira Cloud instance URL
- **Stale calculation**: Tickets with `updated` field older than 3 days from today
- **Recent activity**: Filter by `updated >= -1d` for last 24 hours
- **Tone**: Personalized, actionable, positive yet direct
- **Length**: Entire briefing scannable in 2-3 minutes
- **Empty sections**: If no data, acknowledge positively: "✅ All clear!"

## Change Detection Example

```javascript
// Pseudo-code for parsing changelog
for each ticket with updated >= -1d:
  fetch ticket with expand=changelog
  for each history in changelog.histories:
    if history.created within last 24-48 hours:
      for each item in history.items:
        if item.field == "status":
          report "Status: {fromString} → {toString} (by {author}, {time ago})"
        if item.field == "priority":
          report "Priority escalated/de-escalated: {fromString} → {toString}"
        if item.field == "fixVersions":
          report "Fix Version added/changed: {toString}"
        if item.field == "assignee":
          report "Reassigned: {fromString} → {toString}"
        if item.field == "Flagged":
          report "Blocker flag ADDED/REMOVED"
  
  fetch comments from last 24 hours
  identify @mentions of currentUser()
  detect unanswered questions
```

## Error Handling

- If authentication fails: Suggest user check MCP server connection
- If no tickets found: Acknowledge positively, don't treat as error
- If changelog unavailable: Show basic ticket info without detailed changes
- If JQL query fails: Report error and suggest checking permissions

## Usage Examples

**User types:**
```
/jira-brief
```

**Skill immediately generates:**
```markdown
# 📧 Jira Morning Briefing — [Today's Date]

[Full 5-section briefing with detailed change tracking]
```

---

**Implementation Notes:**

- Use MCP Atlassian tools for all Jira API calls
- Calculate all dates/times relative to current date
- Parse changelog.histories array for field changes
- Extract comment details from issue fields or separate API calls
- Present findings in positive, energizing tone
- Keep total output under 500 lines for scannability
