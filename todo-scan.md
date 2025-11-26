---
argument-hint: "[path] [--report|--issues]"
description: "Find and track TODO/FIXME comments in codebase"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Scan the codebase for TODO, FIXME, and similar comments.

**Usage:** `/todo-scan [path] [options]`

**Examples:**

- `/todo-scan` - Scan entire project
- `/todo-scan src/` - Scan specific directory
- `/todo-scan --report` - Generate detailed report
- `/todo-scan --issues` - Create GitHub issues for TODOs
- `/todo-scan --priority` - Show by priority level

**Workflow:**

1. Search for TODO/FIXME/HACK/XXX comments
2. Parse and categorize findings
3. Extract context and assignees
4. Generate summary report
5. Optionally create tracking issues

Proceed with scanning entire project.

---

**If `$ARGUMENTS` is provided:**

Scan specified path with given options.

## Configuration

Parse arguments:

- **Path**: Directory or file to scan
- **--report**: Generate markdown report
- **--issues**: Create GitHub issues
- **--priority**: Sort by priority
- **--author**: Filter by git blame author
- **--age**: Filter by age (e.g., --age=30d)
- **--format**: Output format (table, json, markdown)

## Steps

### 1. Define Search Patterns

```bash
# Common TODO patterns
PATTERNS="TODO|FIXME|HACK|XXX|BUG|OPTIMIZE|REFACTOR|REVIEW|NOTE|TEMP|DEPRECATED"

# Extended patterns
EXTENDED="@todo|@fixme|PENDING|BROKEN|KLUDGE|SMELL|DEBT"
```

Pattern priorities:

| Pattern | Priority | Description |
| ------- | -------- | ----------- |
| FIXME | Critical | Broken, needs immediate fix |
| BUG | Critical | Known bug |
| HACK | High | Temporary workaround |
| TODO | Medium | Planned improvement |
| OPTIMIZE | Medium | Performance improvement |
| REFACTOR | Low | Code cleanup |
| NOTE | Info | Documentation |

### 2. Search Codebase

```bash
# Search with ripgrep
rg -n --no-heading "(TODO|FIXME|HACK|XXX|BUG):" \
  --type-add 'code:*.{js,ts,jsx,tsx,py,go,rs,rb,java,cpp,c,h}' \
  --type code

# Include context
rg -n -B1 -A1 "(TODO|FIXME):" --type code
```

### 3. Parse Results

Extract for each match:

- File path
- Line number
- Pattern type (TODO, FIXME, etc.)
- Comment text
- Assignee (if @username present)
- Priority tag (if [P1], [HIGH], etc.)

Example parsing:

```text
src/api/users.ts:45: // TODO(@john): Add input validation [P1]
                     ^file          ^pattern ^assignee    ^text         ^priority
```

### 4. Get Git Context

```bash
# Get author and date for each TODO
git blame -L 45,45 src/api/users.ts --porcelain | grep -E "^author|^author-time"

# Get commit info
git log -1 --format="%h %s" -- src/api/users.ts
```

### 5. Categorize Results

Group by:

1. Priority level
2. File/directory
3. Author
4. Age
5. Pattern type

### 6. Generate Summary

```text
TODO Scan Results

Summary:

| Type | Count | Critical | High | Medium | Low |
| ---- | ----- | -------- | ---- | ------ | --- |
| FIXME | 8 | 8 | - | - | - |
| BUG | 3 | 3 | - | - | - |
| HACK | 12 | - | 12 | - | - |
| TODO | 45 | 5 | 15 | 20 | 5 |
| REFACTOR | 7 | - | - | - | 7 |

Total: 75 items (16 critical, 27 high priority)

By Directory:

| Directory | Count | Oldest |
| --------- | ----- | ------ |
| src/api/ | 23 | 45 days |
| src/components/ | 18 | 12 days |
| src/utils/ | 15 | 90 days |
| tests/ | 19 | 30 days |

By Author:

| Author | Count | Assigned |
| ------ | ----- | -------- |
| @john | 25 | 8 |
| @jane | 18 | 12 |
| @unknown | 32 | 0 |
```

### 7. Detailed Listing

```text
Critical Items (11):

1. FIXME src/api/auth.ts:89
   "Security: Token validation bypassed for testing"
   Author: @john | Age: 45 days | Assigned: @jane

2. BUG src/utils/parser.ts:234
   "Crashes on empty input"
   Author: @jane | Age: 12 days | Unassigned

3. FIXME src/db/migrations.ts:56
   "Race condition in concurrent writes"
   Author: @john | Age: 30 days | Assigned: @john

High Priority (27):

4. HACK src/api/users.ts:123
   "Temporary workaround for API rate limiting"
   Author: @jane | Age: 60 days | Unassigned

... (more items)
```

### 8. Age Analysis

```text
TODO Age Distribution

| Age | Count | Percentage |
| --- | ----- | ---------- |
| < 7 days | 12 | 16% |
| 7-30 days | 25 | 33% |
| 30-90 days | 28 | 37% |
| > 90 days | 10 | 13% |

Stale TODOs (>90 days):

| File | Line | Text | Age |
| ---- | ---- | ---- | --- |
| src/legacy/parser.ts | 45 | "Rewrite this mess" | 180 days |
| src/utils/helpers.ts | 89 | "Optimize this loop" | 120 days |
```

### 9. Create GitHub Issues

When using `--issues`:

```bash
# Create issue for each critical TODO
gh issue create \
  --title "FIXME: Token validation bypassed" \
  --body "Found in src/api/auth.ts:89

Original comment:
> Security: Token validation bypassed for testing

Author: @john
Added: 45 days ago

---
*Created by /todo-scan command*" \
  --label "tech-debt,security"
```

Issue creation summary:

```text
GitHub Issues Created

| # | Title | Labels | Assignee |
| - | ----- | ------ | -------- |
| #123 | FIXME: Token validation bypassed | security | @jane |
| #124 | BUG: Crashes on empty input | bug | - |
| #125 | FIXME: Race condition in writes | bug | @john |

Created: 3 issues
Skipped: 8 (already have linked issues)
```

### 10. Generate Report File

When using `--report`:

```markdown
# TODO Scan Report

Generated: 2024-02-01 10:30:00
Repository: my-project
Branch: main

## Executive Summary

- Total items: 75
- Critical: 16
- High priority: 27
- Average age: 34 days
- Oldest: 180 days

## Action Items

### Immediate (Critical)

1. **Security vulnerability** - src/api/auth.ts:89
   Token validation is bypassed. This is a security risk.

2. **Data corruption risk** - src/db/migrations.ts:56
   Race condition may cause data inconsistency.

### This Sprint (High Priority)

3. **API workaround** - src/api/users.ts:123
   Remove temporary rate limit bypass.

## Full Listing

[Detailed table of all TODOs...]

## Recommendations

1. Address all FIXME items before next release
2. Assign owners to unassigned TODOs
3. Clean up stale items (>90 days)
4. Add TODO scanning to CI pipeline
```

## Output Formats

**Table (default):**

```text
| File | Line | Type | Text | Age |
| ---- | ---- | ---- | ---- | --- |
| src/api.ts | 45 | TODO | Add validation | 12d |
```

**JSON:**

```json
{
  "todos": [
    {
      "file": "src/api.ts",
      "line": 45,
      "type": "TODO",
      "text": "Add validation",
      "author": "john",
      "age_days": 12
    }
  ]
}
```

## CI Integration

```yaml
# .github/workflows/todo-check.yml
- name: Check TODOs
  run: |
    count=$(rg -c "FIXME:" --type code | wc -l)
    if [ $count -gt 0 ]; then
      echo "::warning::Found $count FIXME comments"
    fi
```

## Notes

- Excludes node_modules, vendor, dist by default
- Respects .gitignore
- Links to existing issues when detected
- Consider TODO limits per file
- Regular cleanup prevents accumulation
