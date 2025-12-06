---
description: Analyze a PR for test impact, coverage, and quality gates
---

# QA Analyze Command

Comprehensive PR analysis for test impact and quality gates.

## Task: $ARGUMENTS

If no PR number provided, analyze the current branch's PR.

## Execution

### 1. Get PR Information

```bash
# If PR number provided
gh pr view $ARGUMENTS --json number,title,body,files,additions,deletions

# If no PR number, get current branch's PR
gh pr view --json number,title,body,files,additions,deletions
```

### 2. Run Analysis Pipeline

Launch agents in sequence:

1. **PR Analyzer** - Map changes to impacted components
2. **Policy Engine** - Evaluate against org policies
3. **Flake Tracker** - Check for flaky tests in selection
4. **Coverage Radar** - Assess UX flow coverage

### 3. Generate Report

Combine all analysis into unified report:

```markdown
## QA Cell Analysis: PR #<number>

### Summary
| Metric | Value | Status |
|--------|-------|--------|
| Risk Level | HIGH/MED/LOW | 🔴/🟡/🟢 |
| Test Reduction | X% | ✅ |
| Policy Gate | PASS/FAIL | ✅/❌ |
| Flaky Tests | N | ⚠️ |

### Impact Analysis
[From PR Analyzer]

### Policy Evaluation
[From Policy Engine]

### Flake Report
[From Flake Tracker]

### Coverage Status
[From Coverage Radar]

### Gate Decision
**Decision**: ✅ ALLOW / ❌ BLOCK
**Reason**: [explanation]
**Remediation**: [if blocked]
```

### 4. Post Results

```bash
# Post as PR comment
gh pr comment $PR_NUMBER --body "$REPORT"

# Set commit status
gh api repos/{owner}/{repo}/statuses/{sha} \
  -f state=success/failure \
  -f context="QA Cell" \
  -f description="$SUMMARY"
```

## Options

- `--full` - Run full test suite instead of TIA
- `--skip-flakes` - Skip flake analysis
- `--dry-run` - Analyze without posting results
- `--verbose` - Show detailed selection reasoning
