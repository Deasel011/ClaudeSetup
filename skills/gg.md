---
name: gg
description: |
  Session handoff - update changelog and create resume file for continuity between sessions. Use when:
  - User is ending a work session
  - User wants to document what was accomplished
  - User wants to create a handoff for the next session
  - User says "goodnight" or wants to wrap up
---

# Session Handoff (Goodnight)

This skill documents the current session state and prepares a handoff for the next session.

## Arguments

- No arguments required

## Pre-flight Checks

1. Identify the project's `agenttasks/` directory (create if needed)
2. Check for existing `CHANGELOG.md` and `SESSION-RESUME.md`

## Step 1: Gather Session Information

### Get Recent Commits

```bash
git log --oneline --since="8 hours ago" --pretty=format:"%h - %s (%an, %ar)"
```

If no commits in 8 hours, expand to 24 hours or use last 10 commits.

### Get Changed Files Summary

```bash
git diff --stat HEAD~5..HEAD
```

### Check Current Branch and Status

```bash
git branch --show-current
git status --short
```

## Step 2: Update Changelog

Update or create `agenttasks/CHANGELOG.md` with new commits since last entry.

### Changelog Format

```markdown
# Changelog

## [Unreleased]

### YYYY-MM-DD

#### `<short-hash>` - <commit-message>
**Files:** X changed, +Y/-Z lines
- Description of what changed
- Why it was changed
- Related task IDs (TASK-XXX)
```

### Rules

- Group commits by date
- Most recent date at top
- Include file counts and line changes
- Reference task IDs where applicable
- Don't duplicate existing entries

## Step 3: Create Session Resume

Create or update `agenttasks/SESSION-RESUME.md` with current state.

### Session Resume Format

```markdown
# Session Resume

**Last Updated:** YYYY-MM-DD HH:MM
**Branch:** <current-branch>
**Last Commit:** <short-hash> - <message>

## Session Summary

Brief description of what was accomplished this session.

## Current State

### Completed This Session
- Task/feature 1
- Task/feature 2

### In Progress
- What's currently being worked on
- Any partially complete work

### Blockers / Issues
- Any problems encountered
- Things that need resolution

## Next Steps

1. Highest priority next action
2. Secondary tasks
3. Things to consider

## Context for Next Session

### Key Decisions Made
- Decision 1 and rationale
- Decision 2 and rationale

### Files of Interest
- `path/to/file.go` - Why it's relevant
- `path/to/another.go` - Context needed

### Commands to Remember
```bash
# Useful commands for picking up where we left off
go test ./...
```

## Rollback Reference

```bash
# View commit details
git show <last-known-good-hash> --stat

# Rollback to specific commit (keeps changes as uncommitted)
git reset --soft <hash>

# Full rollback (discards changes)
git reset --hard <hash>
```
```

## Step 4: Check Task Board

If `agenttasks/board.json` exists:

1. List any tasks that changed status this session
2. Note any new tasks created
3. Include current sprint progress if applicable

## Output to User

After completing all steps, provide a summary:

```markdown
## Session Handoff Complete

**Changelog:** Updated with X new commits
**Resume File:** Created/updated at agenttasks/SESSION-RESUME.md

### Quick Stats
- Commits this session: X
- Files changed: Y
- Tasks completed: Z

### Ready for Next Session
The following files have been updated for session continuity:
- `agenttasks/CHANGELOG.md`
- `agenttasks/SESSION-RESUME.md`

Goodnight! See you next session.
```

## Error Handling

- If no `agenttasks/` directory exists, create it
- If no commits found, note "No new commits this session"
- If git commands fail, report the error and continue with available info
- Always create the SESSION-RESUME.md even if partial information
