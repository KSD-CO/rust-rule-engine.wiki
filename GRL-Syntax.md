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

## Next Steps

- [Getting Started](Getting-Started)
- [Engine Comparison](Engine-Comparison)
- [Advanced Patterns](Advanced-Patterns)
