---
description: Initialize QA Cell configuration for a project
---

# QA Init Command

Initialize QA Cell configuration for your project.

## Task: $ARGUMENTS

Set up QA Cell with sensible defaults for your project type.

## Execution

### 1. Detect Project Type

```bash
# Check for common project indicators
ls package.json 2>/dev/null && echo "Node.js project"
ls build.gradle.kts 2>/dev/null && echo "Kotlin/Gradle project"
ls pom.xml 2>/dev/null && echo "Java/Maven project"
ls requirements.txt 2>/dev/null && echo "Python project"
```

### 2. Create Configuration Directory

```bash
mkdir -p .qa-cell
```

### 3. Generate Default Policies

Create `.qa-cell/policies.yaml`:

```yaml
version: "1.0"
project: "<detected_name>"
created: "<timestamp>"

# Coverage policies
coverage:
  critical_flows:
    minimum: 80
    enforcement: block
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
    backoff: linear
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

# Risk policies
risk:
  high_risk_components: []  # Add your critical paths
  security_paths:
    - "**/auth/**"
    - "**/crypto/**"
    - "**/secrets/**"
```

### 4. Generate Flow Template

Create `.qa-cell/flows.yaml`:

```yaml
version: "1.0"

# Define your critical user flows here
flows:
  - id: example_flow
    name: Example User Flow
    criticality: HIGH  # CRITICAL, HIGH, MEDIUM, LOW
    description: Describe the user journey
    states:
      - id: start_state
        name: Starting Point
      - id: end_state
        name: Success State
        success_state: true
    transitions:
      - from: start_state
        to: end_state
        action: user_action

# Map existing tests to flows
test_mappings: []
```

### 5. Create Test Mapping Template

Create `.qa-cell/test-mappings.yaml`:

```yaml
version: "1.0"

# Map test files to flows they cover
mappings:
  # Example:
  # - test: tests/e2e/login.spec.ts
  #   flows: [login_flow]
  #   states: [login_page, dashboard]
```

### 6. Set Up Git Hooks (Optional)

```bash
# Create pre-push hook
cat > .git/hooks/pre-push << 'EOF'
#!/bin/bash
echo "Running QA Cell gate check..."
# qa-gate --audit-only
EOF
chmod +x .git/hooks/pre-push
```

### 7. Create GitHub Action (Optional)

Create `.github/workflows/qa-cell.yaml`:

```yaml
name: QA Cell

on:
  pull_request:
    branches: [main, develop]

jobs:
  qa-analysis:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: QA Cell Analysis
        run: |
          # Run QA Cell analysis
          echo "QA Cell would analyze PR here"

      - name: Post Results
        if: always()
        run: |
          # Post results as PR comment
          echo "QA Cell results posted"
```

## Output

```markdown
## QA Cell Initialized ✅

### Created Files
- `.qa-cell/policies.yaml` - Quality gate policies
- `.qa-cell/flows.yaml` - Critical flow definitions
- `.qa-cell/test-mappings.yaml` - Test to flow mappings

### Next Steps

1. **Define Critical Flows**
   Edit `.qa-cell/flows.yaml` to define your user journeys

2. **Map Tests to Flows**
   Edit `.qa-cell/test-mappings.yaml` to connect tests

3. **Customize Policies**
   Edit `.qa-cell/policies.yaml` to match org standards

4. **Run First Analysis**
   ```bash
   /qa-analyze
   ```

### Quick Commands
- `/qa-analyze` - Analyze current PR
- `/qa-gate` - Check quality gates
- `/qa-coverage report` - View coverage
- `/qa-flakes report` - View flake status
```

## Options

- `--template <minimal|standard|strict>` - Policy strictness
- `--ci <github|gitlab|teamcity>` - Generate CI config
- `--skip-hooks` - Don't install git hooks
