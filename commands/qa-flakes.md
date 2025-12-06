---
description: Analyze and manage flaky tests
---

# QA Flakes Command

Detect, analyze, and manage flaky tests.

## Task: $ARGUMENTS

Subcommands:
- `detect` - Analyze recent test runs for flakiness
- `report` - Generate flake report
- `quarantine <test>` - Quarantine a flaky test
- `release <test>` - Release test from quarantine
- `fix <test>` - Get fix suggestions for a flaky test

## Execution

### detect - Find Flaky Tests

```bash
# Get recent test history
cat .qa-cell/test-history.json

# Analyze for flake patterns
```

Output:
```markdown
## Flake Detection Results

### Newly Detected (3)
| Test | Pattern | Confidence | Failure Rate |
|------|---------|------------|--------------|
| test_async_upload | Race condition | 92% | 25% |
| test_cache_clear | Shared state | 88% | 30% |
| test_time_format | Time dependency | 75% | 15% |

### Recommended Actions
1. **Quarantine**: test_async_upload, test_cache_clear
2. **Monitor**: test_time_format
```

### report - Full Flake Report

```markdown
## Flake Report

### Summary
- **Flake Rate**: 3.2% (target: ≤5%)
- **Quarantined**: 5 tests
- **Mean Time to Deflake**: 4.2 days

### Flaky Tests by Status

#### 🔴 Quarantined (5)
| Test | Since | Owner | Ticket | Expires |
|------|-------|-------|--------|---------|
| test_payment_hook | Dec 4 | @pay | QA-123 | Dec 11 |

#### 🟡 Suspected (8)
| Test | Failure Rate | Pattern | Action |
|------|--------------|---------|--------|
| test_notify | 15% | Async | Monitor |

#### 🟢 Recently Fixed (3)
| Test | Fixed | Was Quarantined |
|------|-------|-----------------|
| test_login | Dec 5 | 5 days |

### Trends
```
Week    Rate    Quarantined    Fixed
Nov 25  4.5%    8              2
Dec 02  3.8%    6              3
Dec 09  3.2%    5              2
```
```

### quarantine <test> - Quarantine a Test

```bash
# Add to quarantine list
echo "$TEST_NAME" >> .qa-cell/quarantine.txt

# Create ticket
gh issue create --title "Flaky: $TEST_NAME" --body "..."

# Update CI config to skip
```

Output:
```markdown
## Test Quarantined

**Test**: test_async_upload
**Quarantined**: 2025-12-07
**Expires**: 2025-12-14
**Ticket**: QA-456
**Owner**: @developer (assigned)

The test will be:
- Skipped in PR CI runs
- Run in nightly builds
- Auto-released if passes 5x consecutively
```

### release <test> - Release from Quarantine

```bash
# Verify test is stable
# Check last N runs

# Remove from quarantine
sed -i "/$TEST_NAME/d" .qa-cell/quarantine.txt

# Close ticket
gh issue close $TICKET_NUMBER --comment "Test stable, releasing"
```

### fix <test> - Get Fix Suggestions

```markdown
## Fix Suggestions: test_async_upload

### Detected Pattern
**Type**: Async Race Condition
**Confidence**: 92%
**Evidence**:
- Failures correlate with CI load
- "Element not found" after async operation
- Passes with added delay

### Suggested Fix

**Current Code** (tests/upload.spec.ts:45):
```javascript
await uploadFile(file);
expect(progressBar).toHaveValue(100);
```

**Recommended Fix**:
```javascript
await uploadFile(file);
await waitFor(
  () => expect(progressBar).toHaveValue(100),
  { timeout: 10000, interval: 500 }
);
```

### Alternative Approaches
1. Add explicit wait for upload complete event
2. Mock the upload progress for faster tests
3. Split into unit test (logic) + E2E test (integration)
```

## Options

- `--json` - Output in JSON format
- `--ci` - Format for CI integration
- `--owner <user>` - Filter by owner
- `--severity <high|medium|low>` - Filter by severity
