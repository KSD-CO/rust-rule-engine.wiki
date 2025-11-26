# GRL Syntax Guide - Complete Reference

GRL (Grule Rule Language) is the rule syntax used by rust-rule-engine. It's inspired by CLIPS and Drools.

## Rule Structure

Every rule follows this pattern:

```grl
rule "RuleName" [attributes] {
    when
        [conditions]
    then
        [actions]
}
```

## Basic Example

```grl
rule "ApplyDiscount" salience 100 no-loop {
    when
        order.status == "active" &&
        order.amount > 100
    then
        order.discount = order.amount * 0.10;
        Log("Discount applied");
}
```

## Conditions (WHEN Clause)

### Comparison Operators

```grl
// Equality
when customer.status == "gold"

// Inequality
when customer.status != "bronze"

// Greater than
when order.amount > 100

// Greater than or equal
when order.amount >= 100

// Less than
when order.amount < 50

// Less than or equal
when order.amount <= 50
```

### Logical Operators

```grl
// AND - All conditions must be true
when
    customer.status == "gold" &&
    order.amount > 100

// OR - Any condition can be true
when
    customer.status == "gold" ||
    customer.status == "platinum"

// NOT - Negate condition
when
    order.status != "cancelled"

// Combinations
when
    (customer.status == "gold" || customer.status == "platinum") &&
    order.amount > 50
```

### Collection Operations

```grl
// Check if collection contains value
when cart.items contains "electronics"

// Check if collection is empty
when cart.items empty

// Check if collection is not empty
when cart.items not_empty

// Count elements
when order.items count >= 5

// Get first element
when queue.tasks first $task

// Get last element
when stack.items last $item

// Index access
when items[2] == "book"

// Slice range
when items[1:3] contains "book"
```

### Test CE (Custom Functions)

Call functions directly in conditions:

```grl
// Call function in condition
when testEmailFormat(user.email) == true

// With multiple arguments
when calculateScore(customer.history, order.amount) > 700

// Negate function result
when !isFraudulent(transaction.amount)

// In complex conditions
when
    testEmailFormat(user.email) &&
    user.status == "active" &&
    calculateScore(customer, order) > 600
```

### Aggregation (Accumulate)

Aggregate values across multiple facts:

```grl
// Sum values
when
    accumulate(
        Order($amt: amount, status == "completed"),
        sum($amt)
    ) > 10000

// Count matching facts
when
    accumulate(
        Product($id: id, category == "electronics"),
        count($id)
    ) > 5

// Average
when
    accumulate(
        Order($amt: amount),
        average($amt)
    ) > 500

// Min/Max
when
    accumulate(
        Sensor($temp: temperature),
        max($temp)
    ) > 80
```

### Variable Binding (Pattern Matching)

Extract values from facts:

```grl
// Simple variable binding
when
    Order($orderId: order_id, $amount: amount, status == "pending")
then
    ...

// Use in conditions
when
    Customer($id: customer_id, $score: credit_score) &&
    $score > 750
then
    ...

// Multi-step matching
when
    Customer($cid: id, status == "active") &&
    Order($oid: id, customer_id == $cid, amount > 100)
then
    ...
```

## Actions (THEN Clause)

### Setting Facts

```grl
// Set simple value
then
    order.status = "processed";

// Mathematical expression
then
    order.total = order.quantity * order.price;

// Arithmetic operations
then
    order.tax = order.total * 0.08;
    order.final = order.total + order.tax;

// String operations
then
    customer.name = "John Doe";

// Boolean values
then
    order.isPriority = true;
```

### Calling Functions

```grl
// No arguments
then
    Log("Order processed");

// With arguments
then
    sendEmail(customer.email, "Order confirmed");

// Multiple function calls
then
    Log("Processing order...");
    sendEmail(customer.email, "Order confirmed");
    updateInventory(order.items);
```

### Retracting Facts

Remove facts from working memory:

```grl
// Retract current fact
then
    retract($Session);

// Retract specific variable
then
    retract($Customer);
    Log("Customer removed");
```

### Setting Workflow State

```grl
// Mark workflow complete
then
    CompleteWorkflow("OrderProcess");

// Set workflow data
then
    SetWorkflowData("OrderProcess", "status", "shipped");
```

## Rule Attributes

Control rule behavior:

### Salience (Priority)

Higher = fires earlier:

```grl
rule "HighPriority" salience 100 {
    // Fires first
}

rule "MediumPriority" salience 50 {
    // Fires second
}

rule "LowPriority" salience 0 {
    // Fires last
}
```

Default: 0 (lower priority)

### No-Loop

Prevent rule from firing multiple times on same cycle:

```grl
rule "NoLoopExample" no-loop {
    when customer.status == "active"
    then customer.points = customer.points + 10;
    // Won't fire again on same cycle even if points change
}
```

### Lock-On-Active

Prevent re-firing if parent rule already fired:

```grl
rule "Parent" {
    when
        Order.status == "pending"
    then
        Order.status = "processing";
}

rule "Child" lock-on-active {
    when
        Order.status == "processing"
    then
        Order.status = "completed";
        // Won't re-fire even if other rules change status
}
```

### Agenda Group

Group related rules:

```grl
rule "Validate" agenda-group "validation" {
    when order.amount <= 0
    then order.error = "Invalid amount";
}

rule "Process" agenda-group "processing" {
    when order.status == "valid"
    then order.status = "processing";
}

// Activate groups in code:
// engine.focus_group("validation");
// engine.fire_all();
// engine.focus_group("processing");
// engine.fire_all();
```

## Advanced Examples

### E-Commerce Discount

```grl
rule "VIPDiscount" salience 100 no-loop {
    when
        customer.tier == "vip" &&
        order.amount > 500
    then
        order.discount = order.amount * 0.25;
        Log("VIP: 25% discount applied");
}

rule "SeasonalDiscount" salience 50 no-loop {
    when
        customer.tier != "vip" &&
        order.amount > 100
    then
        order.discount = order.amount * 0.10;
        Log("Seasonal: 10% discount applied");
}

rule "CalculateFinal" salience 10 no-loop {
    when
        order.discount > 0
    then
        order.final = order.amount - order.discount;
        Log("Final amount: " + order.final);
}
```

### Loan Approval Workflow

```grl
rule "CheckIncome" salience 100 {
    when
        Application.monthlyIncome > 0
    then
        Application.incomeVerified = true;
        Log("Income verified");
}

rule "CheckCredit" salience 90 {
    when
        $score: creditScore(Application.ssn) &&
        $score > 650
    then
        Application.creditScoreVerified = true;
        Log("Credit score verified: " + $score);
}

rule "ApproveBasic" salience 50 {
    when
        Application.incomeVerified == true &&
        Application.creditScoreVerified == true &&
        Application.amount < 50000
    then
        Application.status = "APPROVED";
        Application.approvedAt = "2024-01-01";
        Log("Loan approved!");
}

rule "PendingManualReview" salience 45 {
    when
        Application.amount >= 50000 &&
        Application.incomeVerified == true &&
        Application.creditScoreVerified == true
    then
        Application.status = "PENDING_REVIEW";
        Log("Pending manual review");
}

rule "NotifyApplicant" salience 10 {
    when
        Application.status == "APPROVED"
    then
        sendEmail(Application.email, "Your loan is approved!");
}
```

### Fraud Detection

```grl
rule "HighAmountAlert" salience 100 {
    when
        transaction.amount > 5000 &&
        transaction.type == "wire"
    then
        transaction.riskScore = transaction.riskScore + 30;
        Log("High amount detected");
}

rule "UnusualLocation" salience 90 {
    when
        transaction.location != customer.usualLocation &&
        transaction.type == "atm"
    then
        transaction.riskScore = transaction.riskScore + 20;
        Log("Unusual location");
}

rule "HighRiskThreshold" salience 10 {
    when
        transaction.riskScore > 70
    then
        transaction.status = "BLOCKED";
        Log("Transaction blocked due to fraud risk");
        sendAlert(admin.email, "Fraud alert: " + transaction.id);
}
```

### Multi-Field Collections

```grl
rule "BulkOrderDiscount" {
    when
        Order.items count >= 10
    then
        Order.discount = Order.total * 0.15;
        Log("Bulk discount applied");
}

rule "ElectronicsCategory" {
    when
        Product.tags contains "electronics"
    then
        Product.shippingCost = Product.shippingCost * 1.5;
        Log("Electronics shipping premium");
}

rule "ValidateCart" {
    when
        ShoppingCart.items not_empty
    then
        ShoppingCart.status = "ready_to_checkout";
        Log("Cart ready");
}

rule "FirstTaskProcessing" {
    when
        Queue.tasks not_empty &&
        Queue.tasks first $task
    then
        Queue.currentTask = $task;
        Queue.status = "processing";
}
```

## Tips & Best Practices

### 1. Use Salience for Control Flow

```grl
// Control execution order with salience
rule "First" salience 100 { ... }   // Runs 1st
rule "Second" salience 50 { ... }   // Runs 2nd
rule "Third" salience 0 { ... }     // Runs 3rd
```

### 2. Use no-loop to Prevent Cycles

```grl
rule "UpdateStatus" no-loop {
    when status == "pending"
    then
        status = "active";  // Won't loop infinitely
}
```

### 3. Break Complex Logic into Multiple Rules

```grl
// ✓ GOOD: Separated concerns
rule "ValidateInput" { ... }
rule "CalculateValue" { ... }
rule "ApplyBusinessLogic" { ... }

// ✗ AVOID: Too complex
rule "Everything" {
    when ...complex conditions...
    then ...long action block...
}
```

### 4. Use Test CE for Custom Validation

```grl
// ✓ Use functions for complex logic
rule "CheckEmailFormat" {
    when validateEmail(user.email) == true
    then user.emailVerified = true;
}

// ✗ AVOID: Can't express complex logic in GRL
rule "CheckEmailFormat" {
    when ...can't check regex...
    then ...
}
```

### 5. Name Rules Clearly

```grl
// ✓ GOOD: Clear intent
rule "ApplyGoldCustomerDiscount"
rule "CheckCreditScoreThreshold"
rule "ProcessFraudAlert"

// ✗ AVOID: Vague names
rule "Rule1"
rule "Check"
rule "Process"
```

## Common Patterns

### Pattern: Step-by-Step Validation

```grl
rule "Step1_ValidateInput" salience 100 {
    when input.value > 0
    then context.step1_done = true;
}

rule "Step2_CalculateValue" salience 90 {
    when context.step1_done == true
    then context.step2_done = true;
}

rule "Step3_ApplyBusiness" salience 80 {
    when context.step2_done == true
    then context.step3_done = true;
}
```

### Pattern: Escalating Responses

```grl
rule "LowRisk" salience 50 no-loop {
    when score < 30
    then action = "approve";
}

rule "MediumRisk" salience 40 no-loop {
    when score >= 30 && score < 70
    then action = "review";
}

rule "HighRisk" salience 30 no-loop {
    when score >= 70
    then action = "block";
}
```

## Troubleshooting

### Rule Not Firing

Check:
1. Conditions match actual fact values
2. Data types match (string vs number)
3. All mandatory plugins loaded (Log, etc)

```grl
// Debug: Log facts to verify
rule "Debug" {
    when fact.value > 0
    then
        Log("Fact value is: " + fact.value);
        Log("Fact status is: " + fact.status);
}
```

### Infinite Loop

Use `no-loop` or `lock-on-active`:

```grl
// Problem: Infinite loop
rule "Loop" {
    when value == 5
    then value = value + 1;  // Will loop!
}

// Solution: Add no-loop
rule "Loop" no-loop {
    when value == 5
    then value = value + 1;  // Won't loop
}
```

### Wrong Execution Order

Use `salience`:

```grl
// Before: Order not guaranteed
rule "Rule1" { ... }
rule "Rule2" { ... }

// After: Guaranteed order
rule "Rule1" salience 100 { ... }
rule "Rule2" salience 50 { ... }
```

# Query Syntax: Backward Chaining Queries

> **Feature:** `backward-chaining`  
> **Version:** 0.20.0+

## What is Backward Chaining?

Backward chaining works **backwards** from a goal to find facts that prove it:

```
Goal: IsVIP == true
← Find rules that prove IsVIP = true
← Find conditions those rules need
← Find facts satisfying conditions
→ Success: Goal is provable
```

**When to use:**
- Medical diagnosis (start with symptom, find disease)
- Investigation (start with goal, find evidence)
- Troubleshooting (start with problem, find root cause)
- Decision making (start with decision, find justification)

## Basic Query Syntax

### Simplest Query
```grl
query "IsUserVIP" {
    goal: User.IsVIP == true
}
```

### Query with Success/Failure Actions
```grl
query "ApprovalCheck" {
    goal: Application.Approved == true
    
    on-success: {
        LogMessage("Application approved");
        Application.Status = "Approved";
    }
    
    on-failure: {
        LogMessage("Application rejected");
        Application.Status = "Rejected";
    }
}
```

### Complete Query with All Options
```grl
query "CompleteExample" {
    goal: Customer.IsVIP == true
    strategy: breadth-first
    max-depth: 15
    max-solutions: 5
    enable-memoization: true
    
    on-success: {
        Customer.DiscountRate = 0.2;
        LogMessage("VIP status confirmed");
    }
    
    on-failure: {
        LogMessage("Not a VIP customer");
    }
    
    on-missing: {
        LogMessage("Missing customer data");
        Request.AdditionalInfo = ["PurchaseHistory"];
    }
}
```

## Query Attributes

### `goal` ⭐ (Required)
The target pattern to prove.

```grl
// Simple equality
goal: User.IsVIP == true

// Comparison
goal: Order.Total > 1000
goal: Score >= 700

// Complex expressions
goal: User.IsVIP == true && User.LoyaltyYears > 5
goal: Order.Total > 500 || Order.ItemCount > 20
```

### `strategy` (Optional - Default: `depth-first`)

**Depth-First:** Explore one path completely first
```grl
query "QuickSearch" {
    goal: Customer.Eligible == true
    strategy: depth-first  // Fast for simple goals
}
```

**Breadth-First:** Explore all possibilities at each level
```grl
query "FindAll" {
    goal: Customer.Eligible == true
    strategy: breadth-first  // Best for multiple solutions
}
```

**Iterative:** Balanced approach
```grl
query "Balanced" {
    goal: Customer.Eligible == true
    strategy: iterative  // Good default for production
}
```

### `max-depth` (Optional - Default: 10)
Maximum recursion depth to prevent infinite loops.

```grl
// Simple queries
query "Simple" {
    goal: Result == true
    max-depth: 5
}

// Complex chains
query "Complex" {
    goal: Diagnosis.Final == true
    max-depth: 20
}
```

### `max-solutions` (Optional - Default: 1)
Stop after finding N solutions.

```grl
// Find first only
query "FirstMatch" {
    goal: Product.InStock == true
    max-solutions: 1
}

// Find up to 10
query "FindMany" {
    goal: Customer.Eligible == true
    max-solutions: 10
}
```

### `enable-memoization` (Optional - Default: true)
Cache proven goals to avoid re-computation.

```grl
// With caching (faster)
query "Cached" {
    goal: ExpensiveCheck == true
    enable-memoization: true
}

// Without caching (for dynamic data)
query "Live" {
    goal: CurrentStatus == true
    enable-memoization: false
}
```

## Action Handlers

### `on-success`
Execute when goal is **provable**.

```grl
query "VIPCheck" {
    goal: User.IsVIP == true
    
    on-success: {
        User.DiscountRate = 0.2;
        User.FreeShipping = true;
        SendWelcomeEmail();
    }
}
```

### `on-failure`
Execute when goal is **not provable**.

```grl
query "CreditCheck" {
    goal: Applicant.CreditScore > 700
    
    on-failure: {
        Application.Status = "Rejected";
        Application.Reason = "Low credit score";
        SendRejectionNotice();
    }
}
```

### `on-missing`
Handle when required facts are **missing**.

```grl
query "DataValidation" {
    goal: Document.Verified == true
    
    on-missing: {
        Request.RequiredFields = ["Document.ID", "Document.Date"];
        SendUploadRequest();
    }
}
```

## Real-World Examples

### Example 1: Medical Diagnosis

```grl
rule "HasViralSymptoms" {
    when
        Patient.HasFever == true &&
        Patient.HasCough == true
    then
        Patient.ViralSymptoms = true;
}

rule "DiagnoseFlu" {
    when
        Patient.Temperature > 38.5 &&
        Patient.ViralSymptoms == true
    then
        Diagnosis.Disease = "Influenza";
}

query "DiagnoseFlu" {
    goal: Diagnosis.Disease == "Influenza"
    strategy: depth-first
    max-depth: 10
    
    on-success: {
        Treatment.Recommended = "Rest and antiviral";
        Patient.MonitoringRequired = true;
    }
    
    on-failure: {
        Testing.Required = ["BloodTest", "CXRay"];
    }
}
```

### Example 2: Loan Approval

```grl
rule "CalculateDebtRatio" {
    when
        Applicant.MonthlyIncome > 0
    then
        Applicant.DebtRatio = 
            Applicant.MonthlyDebt / Applicant.MonthlyIncome;
}

rule "QualifiesPremium" {
    when
        Applicant.CreditScore > 750 &&
        Applicant.DebtRatio < 0.25
    then
        Applicant.PremiumEligible = true;
}

rule "QualifiesStandard" {
    when
        Applicant.CreditScore > 600 &&
        Applicant.DebtRatio < 0.4
    then
        Applicant.StandardEligible = true;
}

query "ApproveLoan" {
    goal: (Applicant.PremiumEligible == true || 
            Applicant.StandardEligible == true)
    strategy: breadth-first
    max-depth: 8
    
    on-success: {
        Application.Status = "Approved";
        Application.Tier = "Premium";
        Application.InterestRate = 0.045;
    }
    
    on-failure: {
        Application.Status = "Rejected";
        SuggestImprovements();
    }
}
```

### Example 3: E-Commerce VIP Status

```grl
rule "IsFrequentBuyer" {
    when
        Customer.PurchaseCount >= 20 &&
        Customer.LastPurchaseMonths <= 3
    then
        Customer.FrequentBuyer = true;
}

rule "IsHighSpender" {
    when
        Customer.TotalSpent > 5000
    then
        Customer.HighSpender = true;
}

rule "IsVIP" {
    when
        Customer.MemberMonths > 24 &&
        (Customer.FrequentBuyer == true ||
         Customer.HighSpender == true)
    then
        Customer.IsVIP = true;
}

query "CheckVIPEligibility" {
    goal: Customer.IsVIP == true
    strategy: breadth-first
    max-depth: 5
    
    on-success: {
        Customer.DiscountRate = 0.2;
        Customer.PrioritySupport = true;
        SendVIPWelcomeEmail();
    }
    
    on-failure: {
        Recommendation.NeededAmount = 5000 - Customer.TotalSpent;
        LogMessage("Customer not VIP eligible yet");
    }
}
```

## Performance Tips

### 1. Enable Memoization
```grl
query "Optimized" {
    goal: Result == true
    enable-memoization: true  // Cache results
}
```
**Improvement:** 10-100x faster for repeated queries

### 2. Set Appropriate Depth
```grl
// Too deep - slower
query "Deep" {
    goal: Result == true
    max-depth: 100
}

// Optimized
query "Fast" {
    goal: Result == true
    max-depth: 10
}
```

### 3. Choose Right Strategy
```grl
// Simple goals - fast
query "Quick" {
    goal: Simple.Check == true
    strategy: depth-first
}

// Multiple solutions - complete
query "Complete" {
    goal: AllMatches == true
    strategy: breadth-first
}
```

## Best Practices

### ✅ DO: Use Descriptive Names
```grl
query "CheckCustomerVIPStatus" { ... }
query "DiagnoseFlu" { ... }
query "ValidateLoanApplication" { ... }
```

### ✅ DO: Set Reasonable Depth
```grl
query "Safe" {
    goal: Result == true
    max-depth: 10  // Explicit limit
}
```

### ✅ DO: Provide Meaningful Actions
```grl
query "ValidateOrder" {
    goal: Order.Valid == true
    
    on-success: {
        Order.Status = "Validated";
        Notification.SendConfirmation();
    }
    
    on-failure: {
        Order.Status = "Invalid";
        Error.Details = ValidationErrors.Get();
    }
}
```

### ❌ DON'T: Skip Depth Limit
```grl
query "Risky" {
    goal: Result == true
    // No max-depth - risk of infinite loop!
}
```

## Troubleshooting

### Query Always Returns False
**Solution:** Verify goal pattern matches rule conclusions
```grl
query "Debug" {
    goal: Result == true
    on-failure: {
        Debug.PrintAllFacts();
        Debug.PrintAllRules();
    }
}
```

### Query Very Slow
**Solution:** Optimize strategy and depth
```grl
query "Fast" {
    goal: Result == true
    strategy: depth-first
    enable-memoization: true
    max-depth: 8
    max-solutions: 1
}
```

### Stack Overflow
**Solution:** Reduce depth or detect circular dependencies
```grl
query "Safe" {
    goal: Result == true
    max-depth: 5  // Lower limit
    enable-memoization: true  // Prevent re-exploration
}
```

---

## Next Steps

- [Getting Started](01-Getting-Started)
- [Engine Comparison](02-Engine-Comparison)
- [Advanced Patterns](05-Advanced-Patterns)

---

**Version:** 1.0.4  
**Last Updated:** November 26, 2025  
**Status:** Production Ready ✅
