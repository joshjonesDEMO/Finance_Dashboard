---
name: jira-fin-board
description: "JS/finance-dashboard Jira defaults on Flylo Air. ALWAYS load this skill when working in this repo and the user mentions Jira at all, including boards, backlogs, sprints, epics, stories, tickets, issue keys, the JS board, the JS project, Josh's Space, Flylo Jira, or creating, querying, triaging, and commenting on issues. Unless they name another project explicitly, every Jira board or project reference means project key JS on flylo-air.atlassian.net only. Never infer a different board or ask which project. Applies to Atlassian MCP and skills such as triage-issue, spec-to-backlog, capture-tasks-from-meeting-notes, generate-status-report, and search-company-knowledge. Force JS and project = JS in JQL, and use the Flylo Air cloud site."
---

# Jira conventions for finance-dashboard

## The only board to use

This codebase always uses the **JS board** (project key `JS`, "Josh's Space") on Flylo Air:

https://flylo-air.atlassian.net/jira/software/projects/JS/boards/13

Cloud site: `https://flylo-air.atlassian.net` (cloud id `17a82e8a-7a2e-44b6-8733-f94b2be18aef`).

Pass `cloudId: "https://flylo-air.atlassian.net"` on every Atlassian MCP call for this repo. Don't call `getAccessibleAtlassianResources` to look it up.

Never create, search, or move issues on any other board from this repo. Do not use `fe-anysphere-demo.atlassian.net` or project `JOSH` unless the user explicitly asks for that site on this turn.

## Rules

1. When creating any Jira issue (bug, task, story, epic, sub-task), set the project key to `JS` and the cloud id to Flylo Air. Do not prompt the user to choose a board. It is always JS.
2. When searching Jira (JQL or MCP search tools), scope queries to `project = JS` on Flylo Air unless the user explicitly asks otherwise.
3. When other Atlassian skills (e.g. `triage-issue`, `spec-to-backlog`) ask which project to target, answer `JS` on `flylo-air.atlassian.net` automatically without re-asking the user.
4. If a user references an issue key without a prefix (e.g. "ticket 123"), assume `JS-123`.
5. If the user explicitly names a different project, follow their instruction for that turn but do not change the default for subsequent turns.
6. JS has issue types Epic, Story, Task, Bug, and Subtask. It has no Feature type. Statuses are To Do, In Progress, Done, and Agent. There is no In Review status.

## Project shape

- **Issue types:** Epic, Story, Task, Bug, Subtask. There is no Feature type; use Story. Story, Task, and Bug can sit under an Epic via `parent`.
- **Statuses:** To Do, In Progress, Done, Agent. There is no In Review status. Get transition IDs from `listJiraIssueTransitions` before moving an issue.
- **Descriptions** use `## Context`, `## Goal`, `## Scope`, `## Out of scope`, `## Acceptance criteria`. Bugs add `## Steps to reproduce`, `## Expected`, `## Actual`.
- **Figma references** have no figma.com links. Tickets cite the file key `rJb9XS7DMeIaTRYtpH1RuK` and frames as name plus node ID, e.g. ``**Desktop - Pots** (`101:919`)``. Pass those straight to the Figma MCP as `fileKey` and `nodeId` (see `figma-fin-design`), and cite frames the same way in new tickets.

## Quick reference

| Action | Default |
|--------|---------|
| Board | [JS board](https://flylo-air.atlassian.net/jira/software/projects/JS/boards/13) |
| Site | `https://flylo-air.atlassian.net` |
| Cloud ID | `17a82e8a-7a2e-44b6-8733-f94b2be18aef` |
| Project key | `JS` |
| JQL scope | `project = JS` |
| Issue key prefix | `JS-` |

## Example MCP calls

Creating an issue:

```json
{ "cloudId": "https://flylo-air.atlassian.net", "projectKey": "JS", "issueType": "Task", "summary": "..." }
```

Searching:

```jql
project = JS AND status != Done ORDER BY updated DESC
```
