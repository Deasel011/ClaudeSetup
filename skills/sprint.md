---
name: sprint
description: |
  Parallel task execution workflow using coordinator-worker pattern. Use when:
  - User wants to execute multiple tasks from the board in parallel
  - User wants to run an autonomous work session
  - User wants to complete a batch of related tasks efficiently
  - User wants to work through a sprint or epic
---

# Sprint - Parallel Task Execution

This skill orchestrates parallel task execution using a coordinator-worker pattern for maximum throughput.

## Arguments

```
/sprint [board] [workers]
```

- `board` (optional): Path to board file. Default: `agenttasks/board.json`
- `workers` (optional): Number of parallel workers. Default: 3, Range: 1-5

### Examples

```
/sprint                           # 3 workers on agenttasks/board.json
/sprint myboard.json              # 3 workers on myboard.json
/sprint agenttasks/board.json 5   # 5 workers on board.json
```

## Pre-flight Checks

1. Verify board file exists and is valid JSON
2. Confirm there are tasks in `todo` or `backlog` status
3. Check for any blocked tasks and their dependencies
4. Identify tasks that can run in parallel (no conflicts)

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     COORDINATOR                          │
│  - Reads board.json                                      │
│  - Assigns tasks to workers                              │
│  - Monitors progress                                     │
│  - Handles task dependencies                             │
│  - Updates board status                                  │
└─────────────────────┬───────────────────────────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
   ┌─────────┐   ┌─────────┐   ┌─────────┐
   │ Worker 1│   │ Worker 2│   │ Worker 3│
   │ TASK-001│   │ TASK-002│   │ TASK-003│
   └─────────┘   └─────────┘   └─────────┘
```

## Step 1: Load and Analyze Board

Read the board file and categorize tasks:

```json
{
  "available": [],      // No blockers, no assignee, status=todo/backlog
  "in_progress": [],    // Currently being worked on
  "blocked": [],        // Has unresolved dependencies
  "completed": []       // Already done
}
```

### Task Selection Criteria

Tasks are available for assignment when:
- Status is `backlog` or `todo`
- No `assignee` set
- All `dependsOn` tasks are `completed`
- Not conflicting with other in-progress tasks (different modules/files)

## Step 2: Launch Workers

For each worker (up to the specified count):

1. Select next available task based on:
   - Priority (critical > high > medium > low)
   - Dependencies (tasks that unblock others first)
   - Module isolation (avoid conflicts)

2. Launch worker as background agent:

```
Task tool with:
- subagent_type: appropriate agent for task (go-craftsman, test-runner, etc.)
- run_in_background: true
- prompt: Task details including:
  - Task ID and title
  - Full description
  - Acceptance criteria
  - Related files/modules
  - Instructions to update task status on completion
```

3. Update board:
   - Set task `status` to `in_progress`
   - Set task `assignee` to worker identifier

## Step 3: Monitor and Coordinate

### Monitoring Loop

While tasks remain:

1. Check worker status (read output files)
2. For completed workers:
   - Mark task as `completed` or `review`
   - Record `completedAt` timestamp
   - Update `deliverables` with created/modified files
   - Clear `assignee`
   - Check if any blocked tasks are now unblocked
   - Assign new task if available

3. For failed workers:
   - Log error details
   - Reset task status to `todo`
   - Clear `assignee`
   - Note failure reason in task description

4. Report progress to user periodically

### Conflict Prevention

Before assigning a task, verify:
- Different module than other in-progress tasks
- No overlapping file modifications
- No shared resource contention

## Step 4: Handle Context Exhaustion

If a worker exhausts context:

1. Save current progress
2. Note stopping point in task description
3. Reset task status to `todo` with partial progress noted
4. Launch replacement worker to continue

## Step 5: Sprint Summary

When all tasks complete or no more available:

```markdown
## Sprint Complete

### Summary
- **Duration:** X minutes
- **Tasks Completed:** Y/Z
- **Workers Used:** N

### Completed Tasks
| Task ID | Title | Worker | Duration |
|---------|-------|--------|----------|
| TASK-001 | ... | Worker 1 | 5m |

### Deliverables
- `path/to/file1.go` - Created
- `path/to/file2.go` - Modified

### Remaining Tasks
| Task ID | Title | Status | Blocker |
|---------|-------|--------|---------|
| TASK-005 | ... | blocked | TASK-006 |

### Issues Encountered
- Any errors or problems
- Tasks that failed and why
```

## Board File Format

Expected structure for `board.json`:

```json
{
  "project": "project-name",
  "description": "Project description",
  "lastUpdated": "2024-01-15T10:30:00Z",
  "columns": ["backlog", "todo", "in_progress", "review", "done"],
  "labels": {
    "critical": "#dc3545",
    "architecture": "#6f42c1"
  },
  "tasks": [
    {
      "id": "TASK-001",
      "title": "Task title",
      "description": "Detailed description",
      "status": "todo",
      "priority": "high",
      "labels": ["architecture"],
      "module": "auth",
      "assignee": null,
      "dependsOn": null,
      "deliverables": []
    }
  ],
  "sprints": [
    {
      "id": "SPRINT-01",
      "name": "Sprint 1",
      "startDate": "2024-01-15",
      "endDate": "2024-01-29",
      "tasks": ["TASK-001", "TASK-002"]
    }
  ]
}
```

## Agent Selection

Map task types to specialized agents:

| Task Label/Type | Agent |
|-----------------|-------|
| Go implementation | `go-craftsman` |
| Testing | `test-runner` |
| Architecture | `principal-architect` |
| Code review | `code-guardian` |
| Access control | `physical-access-control-optimizer` |
| Documentation | `Explore` + direct writing |
| General | `general-purpose` |

## Error Recovery

### Worker Failure
1. Capture error output
2. Update task with failure notes
3. Reset to `todo` status
4. Continue with other workers

### Board Corruption
1. Attempt to load backup (`board.json.bak`)
2. If no backup, reconstruct from git history
3. Report issue to user

### Deadlock Detection
If no progress for extended period:
1. Check for circular dependencies
2. Report blocked tasks to user
3. Suggest manual intervention

## Commands During Sprint

While sprint is running, user can:
- Check status: Report current progress
- Pause: Complete current tasks, don't assign new ones
- Stop: Gracefully halt all workers
- Add task: Insert new task into queue
