---
description: Evaluate PR against quality gate policies
---

# QA Gate Command

Evaluate a PR against organizational quality policies.

## Task: $ARGUMENTS

Evaluate the specified PR (or current branch's PR) against all configured policies.

## Execution

### 1. Load Policies

```bash
# Read org policies
cat .qa-cell/policies.yaml

# Read project overrides if any
cat .qa-cell/policies.local.yaml 2>/dev/null || echo "No local overrides"
```

### 2. Gather Metrics

Collect current state for evaluation:

```bash
# Coverage metrics
cat .qa-cell/coverage-report.json

# Flake metrics
cat .qa-cell/flake-report.json

# CI timing estimates
cat .qa-cell/timing-estimates.json
```

### 3. Evaluate Each Policy

For each policy category:

#### Coverage Policies
- [ ] Critical flow coverage ≥ threshold
- [ ] New code coverage ≥ threshold
- [ ] No coverage regression > limit

#### Flake Policies
- [ ] Flake rate ≤ threshold
- [ ] All quarantined tests have owners
- [ ] No unmanaged flaky tests

#### Budget Policies
- [ ] Estimated CI time ≤ limit
- [ ] Within daily budget

#### Risk Policies
- [ ] High-risk changes have expanded tests
- [ ] Security-sensitive changes flagged

### 4. Make Decision

```python
decision = "ALLOW"
blockers = []
warnings = []

for policy in evaluated_policies:
    if policy.status == "FAIL" and policy.enforcement == "block":
        decision = "BLOCK"
        blockers.append(policy)
    elif policy.status == "FAIL" and policy.enforcement == "warn":
        warnings.append(policy)

return {
    "decision": decision,
    "blockers": blockers,
    "warnings": warnings
}
```

### 5. Output Report

```markdown
## Quality Gate Evaluation

### Decision: ✅ ALLOW / ❌ BLOCK

### Policy Results

| Policy | Required | Actual | Status |
|--------|----------|--------|--------|
| Critical Coverage | ≥80% | 85% | ✅ |
| Flake Rate | ≤5% | 3% | ✅ |
| CI Budget | ≤15min | 12min | ✅ |

### Blockers
[List of blocking issues with remediation]

### Warnings
[List of warnings]

### Audit Log
```json
{
  "evaluated_at": "2025-12-07T10:00:00Z",
  "decision": "ALLOW",
  "pr": 123,
  "policies_checked": 8,
  "passed": 7,
  "warned": 1,
  "blocked": 0
}
```
```

## Options

- `--strict` - Treat warnings as blockers
- `--override` - Request policy override (requires approval)
- `--audit-only` - Evaluate without blocking
