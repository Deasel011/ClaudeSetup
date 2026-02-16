---
name: review-azure-devops-pr
description: |
  Review Azure DevOps pull requests with comprehensive context gathering. Use when:
  - User provides an Azure DevOps PR URL (e.g., https://dev.azure.com/org/project/_git/repo/pullrequest/123)
  - User asks to review a PR in Azure DevOps
  - User wants code review feedback on an Azure DevOps pull request
  Extracts PR details, commits, threads, and code changes using Azure DevOps MCP tools.
---

# Azure DevOps Pull Request Review

## URL Parsing

Extract components from Azure DevOps PR URLs:
- Format: `https://dev.azure.com/{org}/{project}/_git/{repo}/pullrequest/{prId}`
- Extract: `org`, `project`, `repo`, `prId`

## Data Gathering Sequence

Execute these MCP calls in order:

### 1. Get Repository ID
```
mcp__azure-devops__repo_get_repo_by_name_or_id
  project: <project>
  repositoryNameOrId: <repo>
```
Store the `id` field as `repositoryId`.

### 2. Get PR Details (parallel calls)
Execute simultaneously:
```
mcp__azure-devops__repo_get_pull_request_by_id
  repositoryId: <repositoryId>
  pullRequestId: <prId>
  includeLabels: true
  includeWorkItemRefs: true

mcp__azure-devops__repo_list_pull_request_threads
  repositoryId: <repositoryId>
  pullRequestId: <prId>
  top: 100
```

### 3. Get Commits on Branch
```
mcp__azure-devops__repo_search_commits
  project: <project>
  repository: <repositoryId>
  version: <sourceRefName without refs/heads/>
  versionType: Branch
  top: 20
```

### 4. Search for Changed Files (parallel)
Based on PR description and commit messages, search for relevant code:
```
mcp__azure-devops__search_code
  searchText: <key class/file names from PR>
  repository: [<repo>]
  project: [<project>]
  top: 10
```

## Review Output Format

Present gathered information as:

```markdown
# PR Review: #{prId} - {title}

## Metadata
- **Author**: {createdBy.displayName}
- **Source**: {sourceRefName} → **Target**: {targetRefName}
- **Status**: {status}
- **Created**: {creationDate}

## Description
{description}

## Commits ({count})
| Commit | Author | Message |
|--------|--------|---------|
| {short_sha} | {author} | {message} |

## Existing Comments ({count})
{For each thread with comments, show file path, line numbers, and comment content}

## Code Context
{For each searched file, show relevant code snippets}
```

## Review Focus Areas

When reviewing, check for:
1. **Code quality** - naming, structure, readability
2. **Security** - vulnerabilities, input validation, secrets
3. **Error handling** - exceptions, edge cases, graceful degradation
4. **Performance** - caching, async patterns, resource usage
5. **Architecture** - separation of concerns, dependency injection
6. **Testing** - coverage gaps, edge cases
7. **Thread safety** - concurrent access, race conditions

## Posting Review Comments

To add a comment on a specific file/line:
```
mcp__azure-devops__repo_create_pull_request_thread
  repositoryId: <repositoryId>
  pullRequestId: <prId>
  content: <comment text>
  filePath: <path>
  rightFileStartLine: <line>
  rightFileEndLine: <line>
  status: Active
```

To add a general comment:
```
mcp__azure-devops__repo_create_pull_request_thread
  repositoryId: <repositoryId>
  pullRequestId: <prId>
  content: <comment text>
```

## Common Issues

- **Repository not found**: Include `project` parameter when getting repo by name
- **Code search returns master only**: Azure DevOps code search indexes default branch; use commit info for branch-specific changes
- **Large PRs**: Limit code search queries to key files mentioned in PR description
