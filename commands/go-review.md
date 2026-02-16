---
description: Review Go code for Effective Go compliance
argument-hint: [file or package path]
---

Use the go-reviewer subagent to review the following Go code for Effective Go compliance:
$ARGUMENTS

Focus on:
- Idiomatic Go patterns
- Naming conventions (packages, exports, getters, interfaces)
- Error handling
- Concurrency patterns
- Interface design
- Common anti-patterns

Run `gofmt -d` and `go vet` first, then provide detailed feedback with specific line numbers and fixes.
