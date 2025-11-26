# Advanced Patterns & Techniques

Learn advanced techniques for building sophisticated rule systems.

## Pattern 1: Multi-Stage Workflows

Process complex workflows through multiple rule stages.

### GRL Definition

```grl
rule "Validate_Input" salience 100 agenda-group "validation" {
    when
        Application.status == "submitted"
    then
        if (Application.amount <= 0) {
            Application.validationError = "Invalid amount";
            Application.status = "rejected";
        }
        else {
            Application.status = "validated";
        }
}

rule "Check_Credit" salience 90 agenda-group "evaluation" {
    when
        Application.status == "validated"
    then
        Application.creditScore = getCreditScore(Application.ssn);
        Application.status = "credit_checked";
}

rule "Calculate_Risk" salience 80 agenda-group "evaluation" {
    when
        Application.status == "credit_checked" &&
        Application.creditScore > 0
    then
        Application.riskScore = calculateRisk(Application);
        Application.status = "risk_assessed";
}

rule "Approve_Low_Risk" salience 70 agenda-group "decision" {
    when
        Application.riskScore < 30 &&
        Application.status == "risk_assessed"
    then
        Application.status = "approved";
        Application.approvedAt = getCurrentTime();
}

rule "Manual_Review_Medium" salience 65 agenda-group "decision" {
    when
        Application.riskScore >= 30 &&
        Application.riskScore < 70 &&
        Application.status == "risk_assessed"
    then
        Application.status = "pending_review";
}

rule "Reject_High_Risk" salience 60 agenda-group "decision" {
    when
        Application.riskScore >= 70 &&
        Application.status == "risk_assessed"
    then
        Application.status = "rejected";
        Application.rejectionReason = "High risk score";
}

rule "Notify_Customer" salience 10 agenda-group "notification" {
    when
        Application.status == "approved" ||
        Application.status == "rejected"
    then
        sendNotification(Application.customerId, Application.status);
        Application.notifiedAt = getCurrentTime();
}
```

### Rust Implementation

```rust
pub async fn process_application(app: Application) -> Result<Application> {
    let mut engine = IncrementalEngine::new();
    GrlReteLoader::load_from_file("workflows.grl", &mut engine)?;

    let mut facts = TypedFacts::from(app);

    // Stage 1: Validation
    engine.focus_group("validation");
    engine.fire_all();

    // Stage 2: Evaluation
    engine.focus_group("evaluation");
    engine.fire_all();

    // Stage 3: Decision
    engine.focus_group("decision");
    engine.fire_all();

    // Stage 4: Notification
    engine.focus_group("notification");
    engine.fire_all();

    Ok(Application::from(facts))
}
```

## Pattern 2: Dynamic Thresholds

Use fact-based thresholds for flexible rules.

```grl
// Define thresholds as facts
rule "InitializeThresholds" salience 100 no-loop {
    when
        System.initialized != true
    then
        System.minCreditScore = 650;
        System.maxDebtRatio = 0.40;
        System.minIncome = 30000;
        System.initialized = true;
}

// Use dynamic thresholds
rule "CheckEligibility" salience 50 {
    when
        Customer.creditScore > System.minCreditScore &&
        Customer.debtRatio < System.maxDebtRatio &&
        Customer.income > System.minIncome
    then
        Customer.eligible = true;
}

// Admin can update thresholds without changing rules
rule "UpdateThresholds" salience 10 {
    when
        ConfigUpdate.timestamp > System.lastUpdate
    then
        System.minCreditScore = ConfigUpdate.minCreditScore;
        System.maxDebtRatio = ConfigUpdate.maxDebtRatio;
        System.minIncome = ConfigUpdate.minIncome;
        System.lastUpdate = ConfigUpdate.timestamp;
}
```

## Pattern 3: Hierarchical Processing

Process data in hierarchy levels.

```grl
rule "Level1_BasicChecks" salience 100 {
    when
        Record.level < 1
    then
        Record.basicChecksPass = validateBasic(Record);
        Record.level = 1;
}

rule "Level2_BusinessRules" salience 90 {
    when
        Record.level == 1 &&
        Record.basicChecksPass == true
    then
        Record.businessRulesPass = validateBusiness(Record);
        Record.level = 2;
}

rule "Level3_RiskAssessment" salience 80 {
    when
        Record.level == 2 &&
        Record.businessRulesPass == true
    then
        Record.riskScore = assessRisk(Record);
        Record.level = 3;
}

rule "Level4_FinalDecision" salience 70 {
    when
        Record.level == 3 &&
        Record.riskScore < Record.threshold
    then
        Record.approved = true;
        Record.level = 4;
}
```

## Pattern 4: Cumulative Scoring

Accumulate points for decision-making.

```grl
rule "InitializeScore" salience 100 no-loop {
    when
        Evaluation.score == null
    then
        Evaluation.score = 0;
}

rule "AddPointForExperience" salience 50 no-loop {
    when
        Candidate.yearsExperience > 5
    then
        Evaluation.score = Evaluation.score + 20;
        Log("Added 20 points for experience");
}

rule "AddPointForEducation" salience 50 no-loop {
    when
        Candidate.degree == "master"
    then
        Evaluation.score = Evaluation.score + 15;
        Log("Added 15 points for master's degree");
}

rule "AddPointForCertifications" salience 50 no-loop {
    when
        accumulate(
            Certification($cert: type, owner == Candidate.id),
            count($cert)
        ) > 3
    then
        Evaluation.score = Evaluation.score + 10;
        Log("Added 10 points for multiple certifications");
}

rule "EvaluateFinal" salience 10 {
    when
        Evaluation.score > 75
    then
        Evaluation.result = "highly_qualified";
    then if (Evaluation.score > 50)
        Evaluation.result = "qualified";
    then if (Evaluation.score <= 50)
        Evaluation.result = "needs_improvement";
}
```

## Pattern 5: Finite State Machine

Implement state transitions with rules.

```grl
rule "InitializeWorkflow" salience 100 no-loop {
    when
        Order.status == null
    then
        Order.status = "created";
        Order.createdAt = getCurrentTime();
}

rule "Transition_Created_To_Validated" salience 80 no-loop {
    when
        Order.status == "created" &&
        validateOrder(Order) == true
    then
        Order.status = "validated";
        Order.validatedAt = getCurrentTime();
}

rule "Transition_Validated_To_Processing" salience 70 no-loop {
    when
        Order.status == "validated" &&
        Order.paymentVerified == true
    then
        Order.status = "processing";
        Order.processingAt = getCurrentTime();
}

rule "Transition_Processing_To_Shipped" salience 60 no-loop {
    when
        Order.status == "processing" &&
        Order.itemsReady == true &&
        Order.addressVerified == true
    then
        Order.status = "shipped";
        Order.shippedAt = getCurrentTime();
        sendTrackingEmail(Order.customerId, Order.trackingNumber);
}

rule "Transition_Processing_To_Failed" salience 55 no-loop {
    when
        Order.status == "processing" &&
        Order.retryCount >= 3
    then
        Order.status = "failed";
        Order.failureReason = "Max retries exceeded";
}

rule "Handle_Failed_Order" salience 10 {
    when
        Order.status == "failed"
    then
        issueRefund(Order.id);
        notifyCustomer(Order.customerId, "Order failed");
}
```

## Pattern 6: Complex Aggregations

Combine multiple aggregations for sophisticated analysis.

```grl
rule "Calculate_Customer_Metrics" {
    when
        accumulate(
            Order($total: total, customerId == $cid, status == "completed"),
            sum($total)
        ) as $revenue &&
        accumulate(
            Order($id: id, customerId == $cid),
            count($id)
        ) as $orderCount &&
        accumulate(
            Order($amt: amount, customerId == $cid),
            average($amt)
        ) as $avgOrder
    then
        Customer.lifetime_revenue = $revenue;
        Customer.order_count = $orderCount;
        Customer.average_order = $avgOrder;
        Customer.vip = $revenue > 10000;
}
```

## Pattern 7: Conflict Resolution Escalation

Escalate decisions when conflicts arise.

```grl
rule "Auto_Approve_Low_Risk" salience 100 {
    when
        Application.riskScore < 20
    then
        Application.decision = "auto_approved";
        Application.approver = "system";
}

rule "Auto_Reject_High_Risk" salience 95 {
    when
        Application.riskScore > 80
    then
        Application.decision = "auto_rejected";
        Application.approver = "system";
        Application.rejectionReason = "High risk";
}

rule "Escalate_To_Senior_Manager" salience 50 {
    when
        Application.riskScore >= 20 &&
        Application.riskScore <= 80 &&
        Application.amount > 50000
    then
        Application.escalatedTo = "senior_manager";
        Application.decision = "pending_manual_review";
        notifyManager(Application);
}

rule "Escalate_To_Director" salience 45 {
    when
        Application.riskScore >= 50 &&
        Application.riskScore <= 80 &&
        Application.amount > 100000
    then
        Application.escalatedTo = "director";
        Application.decision = "pending_director_review";
        notifyDirector(Application);
}
```

## Pattern 8: Time-Based Rules

Implement time-dependent logic.

```grl
rule "CheckTimeWindow" {
    when
        isWithinBusinessHours(getCurrentTime()) == true &&
        Request.priority == "high"
    then
        Request.processingTimeMax = 1;  // 1 hour
        Log("High priority - 1 hour SLA");
}

rule "CheckAfterHours" {
    when
        isWithinBusinessHours(getCurrentTime()) == false &&
        Request.priority == "high"
    then
        Request.processingTimeMax = 4;  // 4 hours
        Log("After hours - 4 hour SLA");
}

rule "EscalateExpiredSLA" salience 100 {
    when
        Request.createdAt != null &&
        getHoursElapsed(Request.createdAt, getCurrentTime()) > Request.processingTimeMax
    then
        Request.escalatedDueToSLA = true;
        Request.priority = "urgent";
        escalateRequest(Request);
}
```

## Pattern 9: Complex Expressions

Build sophisticated decision logic.

```grl
rule "CalculateCompoundScore" {
    when
        Application.basicScore > 0
    then
        Application.finalScore = 
            (Application.basicScore * 0.4) +
            (Application.creditScore * 0.3) +
            (Application.incomeScore * 0.2) +
            (Application.historyScore * 0.1);
        
        Application.approved = Application.finalScore > 700;
}
```

## Pattern 10: Rule Composition

Combine rules for complex workflows.

```rust
pub struct RuleComposition {
    validation_rules: Vec<Rule>,
    business_rules: Vec<Rule>,
    decision_rules: Vec<Rule>,
    notification_rules: Vec<Rule>,
}

impl RuleComposition {
    pub async fn execute(&self, context: &mut Context) -> Result<()> {
        // Execute validation
        for rule in &self.validation_rules {
            rule.evaluate(context)?;
            if context.has_errors() {
                return Ok(());
            }
        }

        // Execute business logic
        for rule in &self.business_rules {
            rule.evaluate(context)?;
        }

        // Make decisions
        for rule in &self.decision_rules {
            rule.evaluate(context)?;
        }

        // Notify
        for rule in &self.notification_rules {
            rule.evaluate(context)?;
        }

        Ok(())
    }
}
```

## Performance Tips

### 1. Minimize Re-evaluation

```grl
// ✓ GOOD: Evaluate once
rule "CheckOnce" no-loop {
    when status == "pending"
    then
        status = "processed";
        value = calculate();
}

// ✗ BAD: Re-evaluates constantly
rule "CheckRepeatedly" {
    when status == "pending"
    then
        status = "pending";  // Infinite loop risk
        value = calculate();
}
```

### 2. Use Appropriate Salience

```grl
// ✓ GOOD: Clear ordering
rule "First" salience 100 { ... }
rule "Second" salience 50 { ... }
rule "Third" salience 0 { ... }

// ✗ BAD: Undefined order
rule "Something" { ... }
rule "Another" { ... }
```

### 3. Index Hot Paths

```rust
// Pre-calculate frequently used values
engine.insert("Config".to_string(), config_facts);
engine.fire_all();

// Now all subsequent rules can use Config
```

## Testing Patterns

### Unit Test Template

```rust
#[test]
fn test_discount_calculation() {
    let mut engine = IncrementalEngine::new();
    GrlReteLoader::load_from_string(
        r#"
        rule "ApplyDiscount" {
            when
                order.amount > 100
            then
                order.discount = order.amount * 0.1;
        }
        "#,
        &mut engine,
    ).unwrap();

    let mut order = TypedFacts::new();
    order.set("amount", FactValue::Float(200.0));
    order.set("discount", FactValue::Float(0.0));

    engine.insert("order".to_string(), order);
    engine.fire_all();

    let result = engine.working_memory().get(&handle).unwrap();
    assert_eq!(result.data.get("discount"), Some(FactValue::Float(20.0)));
}
```

## Common Pitfalls & Solutions

| Pitfall | Solution |
|---------|----------|
| Infinite loops | Use `no-loop`, check condition exits |
| Performance degradation | Use RETE-UL, profile hot paths |
| Rule order dependency | Use salience explicitly |
| State management | Use FSM pattern |
| Complex conditions | Break into multiple rules |
| Memory leaks | Use TTLs, clean up facts |

## Next Steps

- [Production Deployment](Production-Deployment)
- [Performance Tuning](Performance-Tuning)
- [Monitoring & Debugging](Monitoring)
