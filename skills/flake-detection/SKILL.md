---
name: flake-detection
description: Detect, classify, and manage flaky tests. Use when analyzing test reliability.
---

# Flake Detection Skill

Identify and manage flaky tests to improve CI reliability.

## Flake Indicators

### Statistical Patterns

| Pattern | Detection | Confidence |
|---------|-----------|------------|
| Pass/Fail Oscillation | PFPFPF in history | HIGH |
| Intermittent Failure | 10-90% failure rate | HIGH |
| Recent Regression | Was stable, now flaky | MEDIUM |
| First-time Fail | New failure, no history | LOW |

### Root Cause Patterns

```yaml
async_race_condition:
  signals:
    - "timeout" in error
    - "not found" after async op
    - varies with system load
  confidence: 85%

shared_state:
  signals:
    - passes alone, fails in suite
    - depends on test order
    - "already exists" errors
  confidence: 90%

time_dependency:
  signals:
    - fails at specific times
    - date/time in assertions
    - timezone-related errors
  confidence: 80%

external_service:
  signals:
    - network errors
    - timeout to external URL
    - varies with network conditions
  confidence: 85%

resource_exhaustion:
  signals:
    - fails after many tests
    - memory-related errors
    - connection pool errors
  confidence: 75%
```

## Detection Algorithm

```python
def analyze_test(test_name, history, recent_run):
    # Get last N runs
    runs = history.get_runs(test_name, limit=20)

    # Calculate metrics
    failure_rate = sum(1 for r in runs if not r.passed) / len(runs)
    oscillations = count_state_changes(runs)
    recent_failures = sum(1 for r in runs[-5:] if not r.passed)

    # Classify
    if oscillations >= 3 and 0.2 < failure_rate < 0.8:
        return FlakeResult(
            status="CONFIRMED_FLAKY",
            confidence=0.9,
            pattern="oscillation",
            recommendation="QUARANTINE"
        )

    if recent_failures >= 2 and was_stable(runs[:-5]):
        return FlakeResult(
            status="SUSPECTED_FLAKY",
            confidence=0.7,
            pattern="recent_regression",
            recommendation="MONITOR"
        )

    if failure_rate > 0 and failure_rate < 0.1:
        return FlakeResult(
            status="POSSIBLE_FLAKY",
            confidence=0.5,
            pattern="rare_failure",
            recommendation="WATCH"
        )

    return FlakeResult(status="STABLE", confidence=0.95)
```

## Self-Healing Patterns

### Async Race Condition Fix

```javascript
// Before (flaky)
await clickButton();
expect(element).toBeVisible();

// After (stable)
await clickButton();
await waitFor(() => expect(element).toBeVisible(), {
  timeout: 5000,
  interval: 100
});
```

### Shared State Fix

```javascript
// Before (flaky - shared state)
describe('User tests', () => {
  it('creates user', () => { createUser('test@example.com') });
  it('deletes user', () => { deleteUser('test@example.com') }); // Order dependent!
});

// After (stable - isolated)
describe('User tests', () => {
  let testEmail;

  beforeEach(() => {
    testEmail = `test-${Date.now()}@example.com`;
  });

  afterEach(async () => {
    await cleanupUser(testEmail);
  });

  it('creates user', () => { createUser(testEmail) });
  it('deletes user', () => { deleteUser(testEmail) });
});
```

### Time Dependency Fix

```javascript
// Before (flaky - real time)
expect(formatDate(new Date())).toBe('December 7, 2025');

// After (stable - mocked time)
beforeEach(() => {
  jest.useFakeTimers();
  jest.setSystemTime(new Date('2025-12-07'));
});

afterEach(() => {
  jest.useRealTimers();
});

it('formats date', () => {
  expect(formatDate(new Date())).toBe('December 7, 2025');
});
```

### External Service Fix

```javascript
// Before (flaky - real API)
const response = await fetch('https://api.external.com/data');

// After (stable - mocked)
jest.mock('node-fetch');
fetch.mockResolvedValue({ json: () => ({ data: 'mocked' }) });
```

## Quarantine Management

### Quarantine Rules

```yaml
quarantine:
  # When to quarantine
  trigger:
    failures_in_window: 3
    window_size: 10
    min_runs: 5

  # How long to quarantine
  duration:
    initial_days: 7
    extension_days: 7
    max_extensions: 2

  # Actions during quarantine
  behavior:
    skip_in_ci: true
    run_in_nightly: true
    notify_owner: true
    create_ticket: true

  # Exit conditions
  release:
    consecutive_passes: 5
    manual_approval: false
```

### Quarantine Lifecycle

```
STABLE → SUSPECTED → CONFIRMED → QUARANTINED → FIXED → MONITORING → STABLE
           │            │            │           │         │
           └────────────┴────────────┘           │         │
                        │                        │         │
                   [auto-quarantine]        [fix deployed] [passes 5x]
```

## Output Format

```markdown
## Flake Analysis Report

### Summary
- Total tests analyzed: 450
- Confirmed flaky: 5
- Suspected flaky: 8
- Currently quarantined: 3

### Confirmed Flaky Tests

| Test | Pattern | Failure Rate | Last 10 | Action |
|------|---------|--------------|---------|--------|
| test_async_notification | Race condition | 30% | ✅❌✅✅❌✅✅❌✅✅ | Quarantine |
| test_cache_invalidation | Shared state | 25% | ✅✅❌✅❌❌✅✅✅❌ | Fix suggested |

### Suggested Fixes

#### test_async_notification
**Root Cause**: Async race condition
**Fix**:
```javascript
// Add explicit wait
await waitFor(() => expect(notification).toBeVisible());
```

### Quarantine Status

| Test | Quarantined | Days Left | Owner | Ticket |
|------|-------------|-----------|-------|--------|
| test_payment_webhook | Dec 4 | 4 | @payments | QA-123 |
```
