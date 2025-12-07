# QA Cell Architecture

## Vision

QA Cell is the quality control station — a minimal, composable set of AI-enabled services that sit between source control and CI to ensure every merge meets defined organizational standards for risk, coverage, flake rate, and cost.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              SOURCE CONTROL                                  │
│                           (GitHub / GitLab)                                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      │ PR Created / Updated
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│                              QA CELL AGENT                                   │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                         ORCHESTRATION LAYER                            │  │
│  │                                                                        │  │
│  │   ┌─────────────┐    Coordinates analysis pipeline, aggregates        │  │
│  │   │   QA Cell   │    results, makes final gate decisions              │  │
│  │   │   (Opus)    │                                                      │  │
│  │   └──────┬──────┘                                                      │  │
│  │          │                                                             │  │
│  └──────────┼─────────────────────────────────────────────────────────────┘  │
│             │                                                                │
│  ┌──────────┼─────────────────────────────────────────────────────────────┐  │
│  │          │              ANALYSIS LAYER                                 │  │
│  │          │                                                             │  │
│  │    ┌─────┴─────┬─────────────┬─────────────┬─────────────┐            │  │
│  │    │           │             │             │             │            │  │
│  │    ▼           ▼             ▼             ▼             ▼            │  │
│  │ ┌──────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │  │
│  │ │  PR  │  │  Policy  │  │  Flake   │  │ Coverage │  │   TIA    │     │  │
│  │ │Analyz│  │  Engine  │  │ Tracker  │  │  Radar   │  │  Engine  │     │  │
│  │ │  er  │  │  (Opus)  │  │ (Sonnet) │  │ (Sonnet) │  │ (Sonnet) │     │  │
│  │ │(Son) │  │          │  │          │  │          │  │          │     │  │
│  │ └──┬───┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘     │  │
│  │    │           │             │             │             │            │  │
│  └────┼───────────┼─────────────┼─────────────┼─────────────┼────────────┘  │
│       │           │             │             │             │                │
│  ┌────┼───────────┼─────────────┼─────────────┼─────────────┼────────────┐  │
│  │    │           │      SKILLS LAYER         │             │            │  │
│  │    │           │                           │             │            │  │
│  │    ▼           ▼             ▼             ▼             ▼            │  │
│  │ ┌──────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │  │
│  │ │ TIA  │  │    QA    │  │  Flake   │  │    UX    │  │ Depend-  │     │  │
│  │ │Skill │  │ Policies │  │Detection │  │ Coverage │  │  ency    │     │  │
│  │ │      │  │  Skill   │  │  Skill   │  │  Skill   │  │  Graph   │     │  │
│  │ └──────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │  │
│  │                                                                       │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      │ Gate Decision + Results
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                                CI SYSTEM                                     │
│                        (TeamCity / GitHub Actions)                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Component Architecture

### 1. PR Analyzer

```
┌─────────────────────────────────────────────────────────────────┐
│                        PR ANALYZER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Input: PR Diff                                                  │
│    │                                                             │
│    ▼                                                             │
│  ┌──────────────────┐                                           │
│  │  Change Parser   │  Extract changed files, lines, hunks      │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Component Mapper │  Map files → components (auth, cart...)   │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Dependency Graph │  Build import/dependency relationships    │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │  Risk Scorer     │  Calculate risk based on criticality      │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  Output: Impact Report                                           │
│    • Changed components                                          │
│    • Risk score (HIGH/MED/LOW)                                  │
│    • Dependency graph                                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Test Impact Analysis (TIA) Engine

```
┌─────────────────────────────────────────────────────────────────┐
│                      TIA ENGINE                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Input: Impact Report + Test Registry                            │
│    │                                                             │
│    ▼                                                             │
│  ┌──────────────────┐                                           │
│  │  Test Mapper     │  Map components → tests                   │
│  │                  │  (naming, imports, annotations)           │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Confidence Calc  │  Score each test's relevance              │
│  │                  │  Direct: 100%, Transitive: 80%, etc.      │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │  Test Selector   │  Apply thresholds, always-include rules   │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Savings Calc     │  Estimate time/cost reduction             │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  Output: Selected Tests                                          │
│    • Test list with confidence scores                            │
│    • Selection reasoning (explainability)                        │
│    • Estimated savings                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Policy Engine

```
┌─────────────────────────────────────────────────────────────────┐
│                      POLICY ENGINE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Input: Metrics + Policies Config                                │
│    │                                                             │
│    ▼                                                             │
│  ┌──────────────────┐                                           │
│  │  Policy Loader   │  Load org + project policies              │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ├─────────────────────────────────────────┐           │
│           │                                         │           │
│           ▼                                         ▼           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │Coverage Evaluator│  │ Flake Evaluator │  │Budget Evaluator │ │
│  │  • Critical flows│  │  • Rate check   │  │  • Time limit   │ │
│  │  • New code      │  │  • Quarantine   │  │  • Resource cap │ │
│  │  • Regression    │  │  • Owner check  │  │  • Override     │ │
│  └────────┬─────────┘  └────────┬────────┘  └────────┬────────┘ │
│           │                     │                    │           │
│           └─────────────────────┼────────────────────┘           │
│                                 │                                │
│                                 ▼                                │
│                      ┌──────────────────┐                       │
│                      │ Decision Maker   │                       │
│                      │ ALLOW/WARN/BLOCK │                       │
│                      └────────┬─────────┘                       │
│                               │                                  │
│                               ▼                                  │
│  Output: Gate Decision                                           │
│    • Decision (ALLOW/WARN/BLOCK)                                │
│    • Policy results table                                        │
│    • Remediation hints                                           │
│    • Audit log entry                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4. Flake Tracker

```
┌─────────────────────────────────────────────────────────────────┐
│                      FLAKE TRACKER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Input: Test History + Current Results                           │
│    │                                                             │
│    ▼                                                             │
│  ┌──────────────────┐                                           │
│  │  Pattern Detector│  Identify flake patterns                  │
│  │  • Oscillation   │  (pass/fail/pass/fail)                    │
│  │  • Intermittent  │  (random failures)                        │
│  │  • Time-based    │  (fails at specific times)                │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Root Cause       │  Analyze failure patterns                 │
│  │ Analyzer         │  • Async race conditions                  │
│  │                  │  • Shared state                           │
│  │                  │  • External dependencies                  │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Action Selector  │  Determine response                       │
│  │  • Retry         │                                           │
│  │  • Quarantine    │                                           │
│  │  • Fix suggest   │                                           │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  Output: Flake Report                                            │
│    • Flaky test list with patterns                              │
│    • Quarantine actions                                          │
│    • Fix suggestions                                             │
│    • Metrics (flake rate, MTTD)                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 5. UX Coverage Radar

```
┌─────────────────────────────────────────────────────────────────┐
│                    COVERAGE RADAR                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Input: Flow Definitions + Test Results                          │
│    │                                                             │
│    ▼                                                             │
│  ┌──────────────────┐                                           │
│  │  Flow Parser     │  Parse critical flow definitions          │
│  │                  │  (states, transitions, error states)      │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │  Test Mapper     │  Map tests → flows via:                   │
│  │                  │  • Annotations                            │
│  │                  │  • Config mappings                        │
│  │                  │  • Runtime detection                      │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │ Coverage Calc    │  Calculate:                               │
│  │                  │  • State coverage                         │
│  │                  │  • Transition coverage                    │
│  │                  │  • Error state coverage                   │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  ┌──────────────────┐                                           │
│  │  Gap Analyzer    │  Find and prioritize gaps                 │
│  └────────┬─────────┘                                           │
│           │                                                      │
│           ▼                                                      │
│  Output: Coverage Report                                         │
│    • Flow coverage visualization                                 │
│    • Gap list (prioritized)                                     │
│    • Trend data                                                  │
│    • Suggested tests                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### PR Analysis Pipeline

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  GitHub  │────▶│    PR    │────▶│   TIA    │────▶│  Policy  │
│    PR    │     │ Analyzer │     │  Engine  │     │  Engine  │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                      │                │                │
                      ▼                ▼                ▼
                 ┌─────────┐     ┌─────────┐     ┌─────────┐
                 │ Impact  │     │Selected │     │  Gate   │
                 │ Report  │     │  Tests  │     │Decision │
                 └─────────┘     └─────────┘     └─────────┘
                      │                │                │
                      └────────────────┼────────────────┘
                                       │
                                       ▼
                              ┌─────────────────┐
                              │  Unified Report │
                              │  Posted to PR   │
                              └─────────────────┘
```

### Flake Management Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│   Test   │────▶│  Flake   │────▶│ Classify │────▶│  Action  │
│ Results  │     │ Detector │     │ Pattern  │     │ Selector │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                                                        │
                      ┌─────────────────────────────────┤
                      │                                 │
                      ▼                                 ▼
                 ┌─────────┐                      ┌─────────┐
                 │  Retry  │                      │Quarantine│
                 │  Test   │                      │  + Ticket│
                 └─────────┘                      └─────────┘
```

---

## Integration Points

### External Systems

```
┌─────────────────────────────────────────────────────────────────┐
│                      QA CELL                                     │
│                                                                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │ GitHub  │  │TeamCity │  │YouTrack │  │  Slack  │            │
│  │  MCP    │  │   API   │  │   API   │  │ Webhook │            │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │
│       │            │            │            │                   │
└───────┼────────────┼────────────┼────────────┼───────────────────┘
        │            │            │            │
        ▼            ▼            ▼            ▼
   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
   │ GitHub  │  │TeamCity │  │YouTrack │  │  Slack  │
   │         │  │         │  │         │  │         │
   │• PR data│  │• Trigger│  │• Create │  │• Notify │
   │• Status │  │  builds │  │  issues │  │  alerts │
   │• Comment│  │• Results│  │• Update │  │         │
   └─────────┘  └─────────┘  └─────────┘  └─────────┘
```

### MCP Tools Used

| Tool | Purpose |
|------|---------|
| `mcp__github__get_pull_request` | Fetch PR details |
| `mcp__github__get_pull_request_files` | Get changed files |
| `mcp__github__create_pull_request_review` | Post analysis |
| `mcp__github__add_issue_comment` | Post comments |
| `mcp__github__create_issue` | Create flake tickets |

---

## Configuration Architecture

### Policy Hierarchy

```
┌─────────────────────────────────────────────────────────────────┐
│                     POLICY HIERARCHY                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    ORG DEFAULTS                          │    │
│  │              (shared across all projects)                │    │
│  │                                                          │    │
│  │  coverage.critical_flows.minimum: 80                     │    │
│  │  flakes.max_rate.threshold: 5                           │    │
│  │  budget.pr_time.max_minutes: 15                         │    │
│  └────────────────────────┬────────────────────────────────┘    │
│                           │                                      │
│                           │ inherits + overrides                 │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                  PROJECT CONFIG                          │    │
│  │            (.qa-cell/policies.yaml)                      │    │
│  │                                                          │    │
│  │  coverage.critical_flows.minimum: 85  # stricter        │    │
│  │  budget.pr_time.max_minutes: 20       # relaxed         │    │
│  └────────────────────────┬────────────────────────────────┘    │
│                           │                                      │
│                           │ inherits + overrides                 │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                   LOCAL OVERRIDES                        │    │
│  │          (.qa-cell/policies.local.yaml)                  │    │
│  │                                                          │    │
│  │  # Developer-specific, git-ignored                       │    │
│  │  budget.pr_time.enforcement: track  # don't block       │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Model Distribution

| Agent | Model | Reasoning |
|-------|-------|-----------|
| **qa-cell** | Opus | Complex orchestration, final decisions |
| **policy-engine** | Opus | Policy interpretation requires deep reasoning |
| **pr-analyzer** | Sonnet | Pattern matching, file analysis |
| **flake-tracker** | Sonnet | Pattern detection, classification |
| **coverage-radar** | Sonnet | Coverage calculation, visualization |

---

## Deployment Options

### 1. Claude Code Plugin (Default)

```
Developer Machine
├── Claude Code
│   └── QA Cell Plugin
│       ├── Agents
│       ├── Commands
│       └── Skills
└── Project
    └── .qa-cell/
        ├── policies.yaml
        └── flows.yaml
```

### 2. CI Integration (Future)

```
CI Pipeline
├── QA Cell Service
│   ├── PR Webhook Handler
│   ├── Analysis Engine
│   └── Results Publisher
└── GitHub/GitLab Integration
```

### 3. Standalone Service (Future)

```
QA Cell Server
├── REST API
├── Analysis Workers
├── Results Database
└── Dashboard UI
```

---

## Security Considerations

### Data Access

- Read-only access to source code
- No credential storage
- Audit logging of all gate decisions

### Permissions

```yaml
allow:
  - Read(**)           # Read any file for analysis
  - Write(.qa-cell/**) # Write only to config dir
  - mcp__github__*     # GitHub integration

deny:
  - Write(.env*)       # No secrets access
  - Edit(**/*secret*)  # No credential modification
```

---

## Metrics & Observability

### Key Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| `tia_savings_percent` | Tests skipped by TIA | >50% |
| `tia_precision` | Selected tests that found issues | >90% |
| `gate_false_block_rate` | Incorrect blocks | <5% |
| `flake_rate` | Flaky test percentage | <5% |
| `mean_time_to_deflake` | Days to fix flaky test | <7 days |
| `critical_flow_coverage` | UX flow coverage | >80% |

### Logging

```
.qa-cell/
├── activity.log      # All QA Cell actions
├── sessions.log      # Session start/end
├── decisions.log     # Gate decisions (audit)
└── metrics.json      # Aggregated metrics
```

---

## Future Architecture (Phase 2+)

```
┌─────────────────────────────────────────────────────────────────┐
│                    QA CELL PLATFORM                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    AGENT LAYER                            │   │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │   │
│  │  │   PR   │ │ Policy │ │ Flake  │ │Coverage│ │  Test  │ │   │
│  │  │Analyzer│ │ Engine │ │Tracker │ │ Radar  │ │  Gen   │ │   │
│  │  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   SERVICE LAYER                           │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐            │   │
│  │  │  Webhook   │ │  Analysis  │ │  Results   │            │   │
│  │  │  Handler   │ │  Queue     │ │  Store     │            │   │
│  │  └────────────┘ └────────────┘ └────────────┘            │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                 INTEGRATION LAYER                         │   │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │   │
│  │  │ GitHub │ │ GitLab │ │TeamCity│ │Jenkins │ │  Jira  │ │   │
│  │  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```
