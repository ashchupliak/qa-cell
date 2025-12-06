---
description: Analyze UX flow coverage and identify gaps
---

# QA Coverage Command

Analyze coverage from a UX flow perspective.

## Task: $ARGUMENTS

Subcommands:
- `report` - Generate full coverage report
- `flows` - List critical flows and their coverage
- `gaps` - Show coverage gaps prioritized by risk
- `diff <base>` - Compare coverage between branches
- `map <test>` - Show which flows a test covers

## Execution

### report - Full Coverage Report

```markdown
## UX Coverage Report

### Overall Metrics
| Metric | Coverage | Target | Status |
|--------|----------|--------|--------|
| Critical Flows | 85% | 80% | ✅ |
| All Flows | 72% | 60% | ✅ |
| States | 78% | - | - |
| Transitions | 68% | - | - |
| Error States | 45% | 50% | ⚠️ |

### Coverage by Flow

| Flow | Criticality | Coverage | Tests |
|------|-------------|----------|-------|
| login_flow | CRITICAL | 100% | 5 |
| checkout_flow | CRITICAL | 85% | 8 |
| password_reset | HIGH | 60% | 3 |
| search_flow | MEDIUM | 100% | 4 |
| admin_panel | LOW | 45% | 2 |

### Visual Coverage Map

```
Authentication
├── login_flow        ████████████ 100%
├── logout_flow       ██████████░░  85%
├── password_reset    ██████░░░░░░  60%
└── mfa_flow          ████░░░░░░░░  40%

Commerce
├── browse_products   ████████████ 100%
├── checkout_flow     ██████████░░  85%
└── order_history     ████████░░░░  70%
```
```

### flows - List Critical Flows

```markdown
## Critical Flows Status

### CRITICAL Flows (3)

#### login_flow ✅ 100%
```
[login_page] ──✅──> [mfa_challenge] ──✅──> [dashboard]
```
Tests: login.spec.ts, mfa.spec.ts, auth.e2e.ts

#### checkout_flow ⚠️ 85%
```
[cart] ──✅──> [shipping] ──✅──> [payment] ──❌──> [confirmation]
```
**Gap**: confirmation state not tested
Tests: checkout.spec.ts, payment.spec.ts

#### payment_processing ✅ 100%
```
[payment_form] ──✅──> [processing] ──✅──> [success/failure]
```
Tests: payment.spec.ts, payment-errors.spec.ts

### HIGH Flows (5)
[List with coverage...]

### MEDIUM Flows (8)
[List with coverage...]
```

### gaps - Prioritized Coverage Gaps

```markdown
## Coverage Gaps (Prioritized)

### 🔴 Critical (Fix Immediately)

1. **Order Confirmation** - checkout_flow
   - **Missing**: payment → confirmation transition
   - **Risk**: Can't verify successful orders
   - **Impact**: All purchases affected
   - **Effort**: Low (add 1 assertion)
   - **Suggested Test**:
     ```javascript
     expect(await page.locator('.confirmation-number')).toBeVisible();
     ```

2. **MFA Verification** - mfa_flow
   - **Missing**: Entire MFA flow untested
   - **Risk**: Security-critical path blind
   - **Impact**: All MFA users
   - **Effort**: Medium (new test file)
   - **Suggested**: Create mfa.spec.ts

### 🟡 High (Fix This Sprint)

3. **Password Reset Email** - password_reset
   - **Missing**: email_sent state verification
   - **Risk**: Email delivery not verified
   - **Suggested**: Mock email service, verify call

### 🟢 Medium (Backlog)

4. **Admin Bulk Operations** - admin_panel
   - **Missing**: bulk_delete transition
   - **Risk**: Low traffic feature
   - **Suggested**: Add to admin.spec.ts
```

### diff <base> - Coverage Comparison

```markdown
## Coverage Diff: main → feature/checkout-v2

### Summary
| Metric | main | feature | Change |
|--------|------|---------|--------|
| Critical Flows | 85% | 90% | +5% ✅ |
| All Flows | 72% | 75% | +3% ✅ |
| Error States | 45% | 50% | +5% ✅ |

### Improved Coverage
- checkout_flow: 85% → 95% (+10%)
  - Added: confirmation state test
  - Added: payment error handling

### Regressed Coverage
- None ✅

### New Flows Added
- express_checkout: 80% coverage
  - Missing: guest checkout path

### Flows Removed
- None
```

### map <test> - Test to Flow Mapping

```markdown
## Test Coverage Map: checkout.spec.ts

### Flows Covered
| Flow | Coverage Contribution |
|------|----------------------|
| checkout_flow | 70% of flow |
| cart_management | 30% of flow |
| payment_processing | 20% of flow |

### States Covered
- cart_with_items ✅
- shipping_form ✅
- payment_form ✅
- processing_payment ✅
- order_confirmation ❌

### Transitions Covered
- cart → shipping ✅
- shipping → payment ✅
- payment → processing ✅
- processing → confirmation ❌

### Gaps in This Test
- Order confirmation assertion missing
- Error state handling not tested
```

## Options

- `--format <md|json|html>` - Output format
- `--threshold <N>` - Highlight below threshold
- `--critical-only` - Show only critical flows
- `--export <file>` - Export report to file
