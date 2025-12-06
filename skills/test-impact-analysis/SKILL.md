---
name: test-impact-analysis
description: Test Impact Analysis (TIA) for selecting minimal test sets based on code changes. Use when analyzing PR impact.
---

# Test Impact Analysis Skill

Select the minimal set of tests needed to validate code changes.

## TIA Algorithm

### Step 1: Parse Changes

```bash
# Get changed files from PR
git diff --name-only origin/main...HEAD

# Get detailed changes
git diff --stat origin/main...HEAD
```

### Step 2: Build Dependency Map

```javascript
// dependency-map.json
{
  "src/auth/login.ts": {
    "imports": ["src/services/user.ts", "src/utils/crypto.ts"],
    "imported_by": ["src/pages/LoginPage.tsx"],
    "tests": ["tests/auth/login.test.ts", "tests/e2e/login.spec.ts"]
  }
}
```

### Step 3: Calculate Impact Graph

```
Changed File → Direct Dependencies → Transitive Dependencies
     │              │                       │
     └──────────────┴───────────────────────┘
                    │
              All Impacted Files
                    │
              Relevant Tests
```

### Step 4: Select Tests

```python
def select_tests(changed_files, dependency_map, test_map):
    impacted = set()

    # Direct impact
    for file in changed_files:
        impacted.add(file)
        impacted.update(dependency_map[file].imported_by)

    # Transitive impact (1 level)
    for file in list(impacted):
        impacted.update(dependency_map[file].imported_by)

    # Map to tests
    selected_tests = set()
    for file in impacted:
        selected_tests.update(test_map.get(file, []))

    return selected_tests
```

## Selection Strategies

### Conservative (High Confidence)

- Include all direct + transitive dependencies
- Include related E2E tests
- Lower savings, higher confidence

### Balanced (Default)

- Include direct dependencies
- Include 1 level of transitive
- Skip unrelated E2E tests

### Aggressive (Max Savings)

- Direct dependencies only
- Require explicit test mapping
- Higher risk, maximum savings

## Test Mapping Methods

### 1. File Naming Convention

```
src/auth/login.ts → tests/auth/login.test.ts
src/components/Button.tsx → tests/components/Button.test.tsx
```

### 2. Import Analysis

```bash
# Find tests that import changed module
grep -r "import.*from.*'../src/auth/login'" tests/
```

### 3. Explicit Annotations

```javascript
/**
 * @covers src/auth/login.ts
 * @covers src/services/user.ts
 */
describe('Login', () => { ... });
```

### 4. Historical Correlation

Track which tests fail when files change:
```json
{
  "src/auth/login.ts": {
    "correlated_tests": [
      {"test": "login.test.ts", "correlation": 0.95},
      {"test": "auth.e2e.ts", "correlation": 0.78}
    ]
  }
}
```

## Precision Tracking

### Metrics

- **Precision**: Tests selected that found failures / Tests selected
- **Recall**: Failures caught by TIA / Total failures (if full suite ran)
- **Savings**: Tests skipped / Total tests

### Feedback Loop

```python
def update_model(pr, tia_results, full_suite_results):
    # If TIA missed a failure, record it
    missed = full_suite_results.failures - tia_results.failures
    if missed:
        for test in missed:
            # Strengthen connection between changed files and missed test
            update_correlation(pr.changed_files, test)
```

## Output Format

```markdown
## TIA Selection

### Changed Files (5)
- src/auth/login.ts (+45/-12)
- src/auth/session.ts (+10/-5)
- src/utils/validate.ts (+3/-1)
- tests/auth/login.test.ts (+20/-0)
- docs/auth.md (+15/-0)

### Impact Analysis
| File | Type | Impacted By |
|------|------|-------------|
| src/pages/Login.tsx | Direct | imports login.ts |
| src/api/auth.ts | Transitive | imports session.ts |

### Selected Tests (12 of 450)
| Test | Reason | Confidence |
|------|--------|------------|
| login.test.ts | Changed | 100% |
| Login.test.tsx | Direct import | 95% |
| auth.e2e.ts | Historical correlation | 85% |

### Estimated Impact
- **Tests**: 450 → 12 (97% reduction)
- **Time**: 25 min → 2 min (92% savings)
- **Confidence**: 94%
```
