# /sprint-rollover

Move tickets assigned to the current user from the active sprint to the next sprint in Jira.

## How It Works

1. **Find** - Search for all issues assigned to `currentUser()` in open sprints
2. **Identify** - For each issue, find its board and the next future sprint
3. **Confirm** - Show the user what will be moved and where
4. **Move** - Use the Jira Agile API to move issues to the next sprint
5. **Comment** - Optionally add a comment to each moved issue

## Step-by-Step

### 1. Find assigned tickets in open sprints

```jql
assignee = currentUser() AND sprint in openSprints()
```

Fetch with fields: `summary,status,assignee,customfield_10020` (sprint field)

### 2. Get current sprint and board info

From `customfield_10020` on each issue, extract:
- `id` - current sprint ID
- `boardId` - the board this sprint belongs to
- `name` - sprint name (e.g. "Controller 2026-10")

### 3. Find the next sprint

For each unique `boardId`:
```
GET /rest/agile/1.0/board/{boardId}/sprint?state=future
```
Pick the future sprint with the earliest `startDate` that has a date set (skip refinement/backlog sprints with no dates).

### 4. Confirm with user

Show a summary before acting:
```
I found N ticket(s) to move:

- PROJ-123 - "Ticket title" (Status)
  From: Sprint Name (ended Mar 18)
  To:   Next Sprint Name (Mar 19 - Apr 2)

Move all and add a comment? (yes / yes with custom comment / no)
```

If user wants a custom comment, ask: "What should the comment say?"
Default comment: "Still in progress - moved to [next sprint name]."

### 5. Move tickets

For each issue:
```
POST /rest/agile/1.0/sprint/{nextSprintId}/issue
Body: {"issues": ["PROJ-123"]}
```

Expected response: HTTP 204 (no content = success)

### 6. Add comment (if requested)

```
POST /rest/api/2/issue/{issueKey}/comment
Body: {"body": "[comment text]"}
```

Expected response: HTTP 201

### 7. Report results

```
Done:
- PROJ-123 moved to Next Sprint Name
- Comment added

View sprint: {JIRA_URL}/jira/software/projects/{projectKey}/boards/{boardId}
```

## Error Handling

- No tickets found: "No open-sprint tickets assigned to you."
- No future sprint: "No upcoming sprint found on board {boardId}. You may need to create one first."
- API error on move: Show the error and offer to retry or skip that ticket.
- Multiple boards: Handle each board independently, grouping tickets by board in the confirmation step.

## Credentials Required

- `JIRA_URL` - base URL (e.g. `https://company.atlassian.net`)
- `JIRA_EMAIL` - user email
- `JIRA_API_TOKEN` - API token

Use `-u "$JIRA_EMAIL:$JIRA_API_TOKEN"` for curl authentication.

