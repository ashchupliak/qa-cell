---
name: qa-policies
description: Quality gate policies for coverage, flakes, budget, and risk. Use when evaluating PRs against organizational standards.
---

# QA Policies Skill

Define and evaluate organizational quality policies.

## Policy Schema

```yaml
# .qa-cell/policies.yaml

version: "1.0"
org: "your-org"

# Coverage policies
coverage:
  critical_flows:
    minimum: 80
    enforcement: block  # block | warn | track
  new_code:
    minimum: 70
    enforcement: warn
  regression:
    max_decrease: 2
    enforcement: block

# Flake policies
flakes:
  max_rate:
    threshold: 5
    window_days: 7
    enforcement: warn
  retry:
    max_attempts: 2
    backoff: linear  # linear | exponential | none
  quarantine:
    trigger: 3_in_10
    duration_days: 7
    require_owner: true

# Budget policies
budget:
  pr_time:
    max_minutes: 15
    enforcement: warn
    allow_override: true
  daily_limit:
    max_hours: 100
    enforcement: throttle

# Risk policies
risk:
  high_risk_components:
    - auth
    - payments
    - checkout
  expand_on_high_risk: true
  security_paths:
    - "**/auth/**"
    - "**/crypto/**"
  require_security_review: true

# Override rules
overrides:
  allowed: true
  approvers:
    - tech_lead
    - qa_lead
  require_ticket: true
  max_duration_hours: 48
```

## Policy Evaluation

### Evaluate Coverage

```python
def evaluate_coverage(pr_coverage, policies):
    results = []

    # Critical flows
    if pr_coverage.critical_flows < policies.coverage.critical_flows.minimum:
        results.append({
            "policy": "critical_flows",
            "status": "FAIL",
            "required": policies.coverage.critical_flows.minimum,
            "actual": pr_coverage.critical_flows,
            "enforcement": policies.coverage.critical_flows.enforcement
        })

    # New code
    if pr_coverage.new_code < policies.coverage.new_code.minimum:
        results.append({
            "policy": "new_code",
            "status": "WARN",
            "required": policies.coverage.new_code.minimum,
            "actual": pr_coverage.new_code
        })

    return results
```

### Evaluate Flakes

```python
def evaluate_flakes(test_results, policies):
    flake_rate = calculate_flake_rate(test_results, policies.flakes.max_rate.window_days)

    if flake_rate > policies.flakes.max_rate.threshold:
        return {
            "policy": "flake_rate",
            "status": "FAIL",
            "threshold": policies.flakes.max_rate.threshold,
            "actual": flake_rate,
            "flaky_tests": get_flaky_tests(test_results)
        }
    return {"status": "PASS"}
```

## Decision Logic

```
IF any policy.enforcement == "block" AND policy.status == "FAIL":
    decision = BLOCK
ELIF any policy.enforcement == "warn" AND policy.status == "FAIL":
    decision = WARN
ELSE:
    decision = ALLOW
```

## Remediation Templates

### Coverage Below Threshold

```markdown
**Policy Violation**: Coverage below threshold

**Required**: {threshold}%
**Actual**: {actual}%
**Gap**: {gap}%

**Files Below Threshold**:
{file_list}

**Suggested Actions**:
1. Add tests for uncovered methods in {primary_file}
2. Run `npm test -- --coverage` to verify locally
3. Focus on {critical_path} which has lowest coverage
```

### Flake Rate Exceeded

```markdown
**Policy Violation**: Flake rate exceeds threshold

**Threshold**: {threshold}%
**Actual**: {actual}%

**Top Flaky Tests**:
{flaky_test_list}

**Suggested Actions**:
1. Quarantine {most_flaky_test}
2. Add retry for {timing_sensitive_test}
3. Review shared state in {test_with_shared_state}
```
