# QA Cell

**AI-powered quality control agent for CI/CD pipelines.**

QA Cell is a composable set of AI agents that sit between source control and CI to ensure every merge meets organizational standards for risk, coverage, flake rate, and cost.

## Features

- **PR Analyzer** - Maps code changes to impacted components and tests with full explainability
- **Test Impact Analysis (TIA)** - Selects minimal test sets based on change impact
- **Policy Engine** - Enforces org-level quality gates with audit trail
- **Flake Tracker** - Detects, quarantines, and helps fix flaky tests
- **UX Coverage Radar** - Visualizes coverage of critical user flows (not just code lines)

## Quick Start

### Plugin Installation

```bash
/plugin marketplace add ashchupliak/qa-cell
/plugin install qa-cell
```

### Manual Installation

```bash
git clone https://github.com/ashchupliak/qa-cell.git
cd qa-cell
cp -r agents/ ~/.claude/agents/
cp -r commands/ ~/.claude/commands/
cp -r skills/ ~/.claude/skills/
```

### Initialize in Your Project

```bash
/qa-init
```

This creates `.qa-cell/` directory with default policies and flow definitions.

---

## Commands

| Command | Description |
|---------|-------------|
| `/qa-analyze [PR]` | Comprehensive PR analysis |
| `/qa-gate [PR]` | Evaluate against quality policies |
| `/qa-flakes <subcommand>` | Manage flaky tests |
| `/qa-coverage <subcommand>` | UX flow coverage analysis |
| `/qa-init` | Initialize QA Cell in project |

### qa-analyze

Analyze a PR for test impact, coverage, and policy compliance:

```bash
/qa-analyze 123
```

Output:
```
## QA Cell Analysis: PR #123

### Summary
| Metric | Value | Status |
|--------|-------|--------|
| Risk Level | MEDIUM | 🟡 |
| Test Reduction | 94% | ✅ |
| Policy Gate | PASS | ✅ |
| Flaky Tests | 2 | ⚠️ |

### Gate Decision: ✅ ALLOW
```

### qa-flakes

Manage flaky tests:

```bash
/qa-flakes detect          # Find flaky tests
/qa-flakes report          # Full flake report
/qa-flakes quarantine <test>  # Quarantine a test
/qa-flakes fix <test>      # Get fix suggestions
```

### qa-coverage

Analyze UX flow coverage:

```bash
/qa-coverage report        # Full coverage report
/qa-coverage flows         # List critical flows
/qa-coverage gaps          # Prioritized coverage gaps
/qa-coverage diff main     # Compare to branch
```

---

## Agents

| Agent | Model | Role |
|-------|-------|------|
| `qa-cell` | Opus | Main orchestrator - coordinates all QA functions |
| `pr-analyzer` | Sonnet | Analyzes PR impact and selects tests |
| `policy-engine` | Opus | Evaluates quality gates |
| `flake-tracker` | Sonnet | Manages flaky tests |
| `coverage-radar` | Sonnet | UX flow coverage analysis |

---

## Configuration

### Policies (`.qa-cell/policies.yaml`)

```yaml
coverage:
  critical_flows:
    minimum: 80
    enforcement: block

flakes:
  max_rate:
    threshold: 5
    enforcement: warn

budget:
  pr_time:
    max_minutes: 15
    enforcement: warn

risk:
  high_risk_components:
    - auth
    - payments
```

See `config/policies.example.yaml` for full reference.

### Critical Flows (`.qa-cell/flows.yaml`)

```yaml
flows:
  - id: checkout_flow
    name: Checkout
    criticality: CRITICAL
    states:
      - id: cart
      - id: payment
      - id: confirmation
        success_state: true
    transitions:
      - from: cart
        to: payment
      - from: payment
        to: confirmation
```

See `config/flows.example.yaml` for full reference.

---

## Skills

| Skill | Description |
|-------|-------------|
| `qa-policies` | Quality gate policy evaluation |
| `test-impact-analysis` | TIA algorithms and mapping |
| `flake-detection` | Flaky test detection patterns |
| `ux-coverage` | UX flow coverage analysis |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        QA Cell                                │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │
│  │ PR Analyzer │  │   Policy    │  │    Flake    │           │
│  │             │  │   Engine    │  │   Tracker   │           │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘           │
│         │                │                │                   │
│         └────────────────┼────────────────┘                   │
│                          │                                    │
│                  ┌───────┴───────┐                           │
│                  │   Coverage    │                           │
│                  │    Radar      │                           │
│                  └───────────────┘                           │
│                                                               │
├──────────────────────────────────────────────────────────────┤
│  Integrations: GitHub • TeamCity • YouTrack/JIRA             │
└──────────────────────────────────────────────────────────────┘
```

---

## Metrics & SLOs

| Metric | Description | Target |
|--------|-------------|--------|
| CI Efficiency | Minutes saved per PR | >50% |
| Selection Quality | TIA precision/recall | >90% |
| Gate Quality | False block rate | <5% |
| Reliability | Flake rate | <5% |
| Coverage | Critical flows covered | >80% |

---

## Integrations

### GitHub

QA Cell integrates with GitHub via MCP:
- Read PR diffs and files
- Post analysis as PR comments
- Set commit statuses
- Create issues for flaky tests

### TeamCity

Integration with TeamCity for:
- Triggering builds with selected tests
- Reading test results
- Tracking CI timing

### Issue Trackers

Auto-file tickets for:
- Flaky tests requiring attention
- Coverage gaps in critical flows
- Policy violations needing review

---

## Roadmap

### Phase 1 (MVP) ✅
- PR Analyzer with TIA
- Policy Engine with gates
- Flake Tracker
- UX Coverage Radar v0

### Phase 2 (Next)
- Self-healing test suggestions
- Rich flow/state modeling
- Requirements/Prompt Testing agent

### Phase 3 (Future)
- Production quality telemetry
- Release verification
- Error budgets

---

## License

MIT
