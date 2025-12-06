---
name: ux-coverage
description: UX-centric coverage analysis for critical user flows. Use when analyzing coverage beyond code lines.
---

# UX Coverage Skill

Analyze coverage from a user journey perspective, not just code lines.

## Flow Definition Schema

```yaml
# .qa-cell/flows.yaml

flows:
  - id: login_flow
    name: User Login
    criticality: CRITICAL
    description: User authenticates and reaches dashboard
    states:
      - id: login_page
        name: Login Page
        entry_points: ["/login", "/signin"]

      - id: mfa_challenge
        name: MFA Challenge
        optional: true

      - id: dashboard
        name: Dashboard
        success_state: true

    transitions:
      - from: login_page
        to: mfa_challenge
        action: submit_credentials
        condition: mfa_enabled

      - from: login_page
        to: dashboard
        action: submit_credentials
        condition: mfa_disabled

      - from: mfa_challenge
        to: dashboard
        action: verify_mfa

    error_states:
      - id: invalid_credentials
        from: login_page
        trigger: wrong_password

      - id: mfa_timeout
        from: mfa_challenge
        trigger: timeout

  - id: checkout_flow
    name: Checkout
    criticality: CRITICAL
    states:
      - id: cart
        name: Shopping Cart
      - id: shipping
        name: Shipping Form
      - id: payment
        name: Payment Form
      - id: confirmation
        name: Order Confirmation
        success_state: true

    transitions:
      - from: cart
        to: shipping
        action: proceed_to_checkout
      - from: shipping
        to: payment
        action: submit_shipping
      - from: payment
        to: confirmation
        action: submit_payment
```

## Coverage Mapping

### From Test Files

```javascript
// Test annotation format
/**
 * @flow checkout_flow
 * @covers cart, shipping, payment, confirmation
 * @transitions cart->shipping, shipping->payment
 */
describe('Checkout E2E', () => {
  it('completes checkout', async () => {
    await addToCart(product);
    await goToCheckout();        // cart -> shipping
    await fillShipping(address);
    await submitShipping();      // shipping -> payment
    await fillPayment(card);
    await submitPayment();       // payment -> confirmation
    await expectConfirmation();
  });
});
```

### From Test Execution

```javascript
// Runtime coverage collection
const flowTracker = {
  currentFlow: null,
  statesVisited: [],
  transitionsExecuted: [],

  enterState(stateId) {
    this.statesVisited.push(stateId);
  },

  executeTransition(from, to, action) {
    this.transitionsExecuted.push({ from, to, action });
  },

  report() {
    return {
      flow: this.currentFlow,
      states: this.statesVisited,
      transitions: this.transitionsExecuted,
      coverage: this.calculateCoverage()
    };
  }
};
```

## Coverage Calculation

### State Coverage

```python
def calculate_state_coverage(flow, test_results):
    total_states = len(flow.states)
    covered_states = set()

    for test in test_results:
        covered_states.update(test.states_visited)

    coverage = len(covered_states) / total_states
    uncovered = set(s.id for s in flow.states) - covered_states

    return {
        "percentage": coverage * 100,
        "covered": len(covered_states),
        "total": total_states,
        "uncovered_states": list(uncovered)
    }
```

### Transition Coverage

```python
def calculate_transition_coverage(flow, test_results):
    total_transitions = len(flow.transitions)
    covered_transitions = set()

    for test in test_results:
        for t in test.transitions_executed:
            covered_transitions.add((t.from, t.to))

    coverage = len(covered_transitions) / total_transitions

    return {
        "percentage": coverage * 100,
        "covered": len(covered_transitions),
        "total": total_transitions,
        "uncovered": get_uncovered_transitions(flow, covered_transitions)
    }
```

### Error State Coverage

```python
def calculate_error_coverage(flow, test_results):
    error_states = flow.error_states
    covered_errors = set()

    for test in test_results:
        if test.tested_error_state:
            covered_errors.add(test.error_state_id)

    return {
        "percentage": len(covered_errors) / len(error_states) * 100,
        "covered_errors": list(covered_errors),
        "uncovered_errors": [e.id for e in error_states if e.id not in covered_errors]
    }
```

## Visualization

### Flow Diagram

```
┌─────────────┐     submit_credentials    ┌─────────────┐
│ Login Page  │ ─────────────────────────▶│  Dashboard  │
│    [✅]     │          [✅]             │    [✅]     │
└─────────────┘                           └─────────────┘
       │
       │ submit_credentials (mfa_enabled)
       ▼
┌─────────────┐     verify_mfa            ┌─────────────┐
│MFA Challenge│ ─────────────────────────▶│  Dashboard  │
│    [❌]     │          [❌]             │    [✅]     │
└─────────────┘                           └─────────────┘

Legend: [✅] Covered  [❌] Not Covered
```

### Coverage Heatmap

```
Flow Coverage Matrix

                 States    Transitions    Errors    Overall
login_flow       ███░░ 60%  ████░ 80%    ██░░░ 40%  ███░░ 60%
checkout_flow    ████░ 80%  ███░░ 60%    █░░░░ 20%  ███░░ 53%
password_reset   ██░░░ 40%  █░░░░ 25%    ░░░░░  0%  ██░░░ 22%
search_flow      █████100%  █████100%    ████░ 80%  █████ 93%

Overall          ████░ 70%  ███░░ 66%    ██░░░ 35%  ███░░ 57%
```

## Gap Analysis

### Priority Ranking

```python
def prioritize_gaps(gaps, flows):
    priorities = []

    for gap in gaps:
        flow = flows[gap.flow_id]
        priority_score = (
            flow.criticality_weight * 0.4 +
            gap.coverage_impact * 0.3 +
            gap.user_traffic_weight * 0.3
        )
        priorities.append((gap, priority_score))

    return sorted(priorities, key=lambda x: x[1], reverse=True)
```

### Gap Report

```markdown
## Coverage Gaps (Prioritized)

### 🔴 Critical Gaps

1. **Payment Confirmation** (checkout_flow)
   - Missing: `payment -> confirmation` transition
   - Risk: Payment success not verified
   - Impact: HIGH (affects all purchases)
   - Suggested: Add confirmation assertion in checkout.spec.ts

2. **MFA Flow** (login_flow)
   - Missing: MFA challenge state, verify_mfa transition
   - Risk: MFA path completely untested
   - Impact: HIGH (security-critical)
   - Suggested: Create mfa.spec.ts with MFA test user

### 🟡 Medium Gaps

3. **Password Reset Email** (password_reset)
   - Missing: email_sent state
   - Risk: Email delivery not verified
   - Impact: MEDIUM
   - Suggested: Add email mock in reset.spec.ts
```

## Integration

### PR Coverage Check

```python
def check_pr_coverage(pr, flows, current_coverage):
    # Get flows impacted by PR
    impacted_flows = get_impacted_flows(pr.changed_files, flows)

    # Check coverage for impacted flows
    results = []
    for flow in impacted_flows:
        coverage = current_coverage.get(flow.id)
        if coverage < flow.min_coverage:
            results.append({
                "flow": flow.id,
                "required": flow.min_coverage,
                "actual": coverage,
                "status": "FAIL"
            })

    return results
```
