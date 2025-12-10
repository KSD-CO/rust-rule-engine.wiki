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

## Disjunction (OR Patterns)

> **Feature:** `backward-chaining`
> **Version:** 1.10.0+ (Implicit OR), 1.10.1+ (Explicit OR syntax)

Backward chaining supports **disjunction** - multiple alternative paths to prove a goal using OR logic.

**Two ways to use OR:**
1. **Implicit OR** - Multiple rules proving same conclusion (v1.10.0+)
2. **Explicit OR** - `||` operator in query goals (v1.10.1+)

### Implicit OR through Multiple Rules

When multiple rules can prove the same conclusion, the engine automatically tries all paths:

```grl
// Three ways to prove eligibility (implicit OR)
rule "EligibleIfManager" {
    when
        Employee.IsManager == true
    then
        Employee.IsEligible = true;
}

rule "EligibleIfSenior" {
    when
        Employee.IsSenior == true
    then
        Employee.IsEligible = true;
}

rule "EligibleIfDirector" {
    when
        Employee.IsDirector == true
    then
        Employee.IsEligible = true;
}

query "CheckEligibility" {
    goal: Employee.IsEligible == true
    // Engine tries all three rules automatically
}
```

### Discount Example (VIP OR High Spender)

```grl
rule "DiscountForVIP" {
    when
        Customer.IsVIP == true
    then
        Customer.GetsDiscount = true;
}

rule "DiscountForHighSpender" {
    when
        Customer.TotalSpent > 10000
    then
        Customer.GetsDiscount = true;
}

query "CheckDiscount" {
    goal: Customer.GetsDiscount == true
    // Succeeds if EITHER rule proves the goal

    on-success: {
        Customer.DiscountRate = 0.15;
        LogMessage("Discount applied");
    }
}
```

### Access Control (Employee OR Contractor with Badge)

```grl
rule "EmployeeAccess" {
    when
        Person.IsEmployee == true &&
        Person.HasActiveBadge == true
    then
        Person.HasAccess = true;
}

rule "ContractorAccess" {
    when
        Person.IsContractor == true &&
        Person.HasActiveBadge == true
    then
        Person.HasAccess = true;
}

query "CheckAccess" {
    goal: Person.HasAccess == true
    // Multiple paths: employee OR contractor (both need badge)
}
```

### How Disjunction Works

1. **Multiple Rules → Same Conclusion**: Engine tries each rule
2. **Success on ANY Path**: Goal is provable if any rule succeeds
3. **Result Merging**: Solutions from all successful branches are combined
4. **Deduplication**: Duplicate solutions are automatically removed

**Performance:**
- Searches all branches in parallel (logically)
- Memoization prevents redundant work
- Early termination when max-solutions reached

### Advanced OR Patterns

```grl
// Complex disjunction: Multiple qualification paths
rule "QualifyByExperience" {
    when
        Candidate.YearsExperience > 10
    then
        Candidate.Qualified = true;
}

rule "QualifyByEducation" {
    when
        Candidate.HasMastersDegree == true &&
        Candidate.YearsExperience > 5
    then
        Candidate.Qualified = true;
}

rule "QualifyByExpertise" {
    when
        Candidate.CertificationCount >= 5 &&
        Candidate.YearsExperience > 3
    then
        Candidate.Qualified = true;
}

query "CheckQualification" {
    goal: Candidate.Qualified == true
    strategy: breadth-first  // Explore all paths
    max-solutions: 10        // Find up to 10 ways to qualify

    on-success: {
        Application.Status = "Qualified";
        LogMessage("Candidate qualified via: " + Solution.Path);
    }
}
```

### Explicit OR Syntax (v1.10.1+)

Use the `||` operator directly in query goals:

```grl
// Simple OR
query "CheckEligibility" {
    goal: Employee.IsManager == true || Employee.IsSenior == true
    on-success: { LogMessage("Eligible!"); }
}

// Multiple OR branches
query "CheckDiscount" {
    goal: Customer.IsVIP == true ||
          Customer.TotalSpent > 10000 ||
          Customer.LoyaltyYears > 5
}

// Complex with parentheses
query "CheckBonus" {
    goal: (Employee.IsManager == true && Employee.Active == true) ||
          (Employee.IsSenior == true && Employee.YearsExperience > 5)
}

// Nested parentheses
query "ComplexCheck" {
    goal: ((A == true && B == true) || C == true) && D == true
}
```

**Features:**
- `||` operator for explicit OR logic
- Parentheses for grouping: `(A && B) || C`
- Nested parentheses: `((A || B) && C) || D`
- Operator precedence: AND (`&&`) before OR (`||`)
- Balanced parenthesis validation
- Error messages with position info

**Comparison:**

| Approach | Syntax | Use When |
|----------|--------|----------|
| **Implicit OR** | Multiple rules → same conclusion | Rules are independent, reusable |
| **Explicit OR** | `goal: A \|\| B` in query | Complex conditions in one place |

### When to Use Disjunction

Use OR patterns when:
- Multiple conditions can satisfy a requirement
- Alternative paths to a goal exist
- Flexible business rules with exceptions
- Fallback logic is needed

**Example Use Cases:**
- Employee eligibility (manager OR senior OR director)
- Discount qualification (VIP OR high spender OR loyalty member)
- Access control (employee OR contractor with badge)
- Loan approval (premium tier OR standard tier)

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

## Modules (v1.1.0) - NEW ⭐

Organize rules into modules for namespace isolation, controlled visibility, and layered system architecture.

### Module Definition

Declare modules at the top of your GRL file with export/import specifications:

```grl
;; Define module namespace
defmodule SENSORS {
  export: all
}

defmodule CONTROL {
  import: SENSORS (rules * (templates temperature humidity))
  export: all
}

defmodule ALERT {
  import: SENSORS (rules * (templates temperature))
  import: CONTROL (rules * (templates hvac light))
  export: all
}

defmodule LOGGER {
  import: SENSORS (rules * (templates *))
  import: CONTROL (rules * (templates *))
  import: ALERT (rules * (templates *))
  export: all
}
```

### Module Syntax

```grl
defmodule MODULE_NAME {
  export: all              ;; Or: none, or specific rules/templates
  import: SOURCE_MODULE (rules PATTERN (templates PATTERN))
  import: SOURCE_MODULE (rules PATTERN (templates PATTERN))
}
```

**Key Terms**:
- `MODULE_NAME`: Unique module identifier (UPPERCASE recommended)
- `export: all`: Export all rules, templates, and facts
- `export: none`: Module is private (not visible to others)
- `import: MODULE_NAME`: Import specific items from another module
- `rules PATTERN`: Rule names matching pattern (use `*` for all)
- `templates PATTERN`: Template names matching pattern (use `*` for all)

### Pattern Matching

Modules support wildcard patterns for flexible imports/exports:

```grl
;; Export specific rules matching pattern
defmodule AUTH {
  export: all
}

;; CONTROL imports only auth-related rules from AUTH
defmodule CONTROL {
  import: AUTH (rules auth-* (templates *))
  export: all
}

;; DASHBOARD imports only display-related rules
defmodule DASHBOARD {
  import: AUTH (rules * (templates user-*))
  export: all
}
```

**Pattern Examples**:
- `sensor-*`: All rules starting with "sensor-"
- `*-check`: All rules ending with "-check"
- `*`: All rules/templates
- `temperature`: Exact match

### Module Organization Strategies

#### Strategy 1: Layered Architecture
Best for IoT, data pipelines, or processing workflows:

```grl
;; Layer 1: Input Processing
defmodule INPUT {
  export: all
}

;; Layer 2: Data Validation
defmodule VALIDATION {
  import: INPUT (rules * (templates *))
  export: all
}

;; Layer 3: Business Logic
defmodule PROCESSING {
  import: VALIDATION (rules * (templates *))
  import: INPUT (rules * (templates *))
  export: all
}

;; Layer 4: Output/Notifications
defmodule OUTPUT {
  import: PROCESSING (rules * (templates *))
  import: VALIDATION (rules * (templates *))
  export: all
}
```

Rules organized by concern:
- **INPUT**: Check sensor data, validate input format
- **VALIDATION**: Verify business rules and constraints
- **PROCESSING**: Decision logic and transformations
- **OUTPUT**: Generate alerts, logs, side effects

#### Strategy 2: Domain-Based Modules
Organize by business domains:

```grl
;; User Management Domain
defmodule USER_DOMAIN {
  export: all
}

;; Order Management Domain  
defmodule ORDER_DOMAIN {
  import: USER_DOMAIN (rules * (templates user-*))
  export: all
}

;; Payment Domain
defmodule PAYMENT_DOMAIN {
  import: ORDER_DOMAIN (rules * (templates *))
  import: USER_DOMAIN (rules * (templates *))
  export: all
}

;; Shared Utilities
defmodule SHARED {
  export: all
}
```

#### Strategy 3: Multi-Tenant System
Isolate rules per customer or environment:

```grl
defmodule CUSTOMER_A {
  export: none  ;; Private rules
}

defmodule CUSTOMER_B {
  export: none  ;; Private rules
}

defmodule CUSTOMER_C {
  export: none  ;; Private rules
}

;; Shared validation across all customers
defmodule SHARED_VALIDATION {
  export: all
}

;; Core engine - imports from specific customer modules
defmodule ENGINE {
  import: CUSTOMER_A (rules * (templates *))
  import: SHARED_VALIDATION (rules * (templates *))
  export: all
}
```

### Rules Assignment to Modules

**Best Practice**: Use clear comment markers to indicate which module each rule belongs to:

```grl
defmodule SENSORS {
  export: all
}

defmodule CONTROL {
  import: SENSORS (rules * (templates temperature))
  export: all
}

defmodule ALERT {
  export: all
}

;; ============================================
;; MODULE: SENSORS
;; ============================================

rule "CheckTemperature" salience 100 {
  when temperature.value > 28
  then println("⚠️ High temperature");
}

rule "CheckHumidity" salience 90 {
  when humidity.value > 70
  then println("⚠️ High humidity");
}

;; ============================================
;; MODULE: CONTROL
;; ============================================

rule "ActivateCooling" salience 80 {
  when temperature.value > 28 && hvac.state == "OFF"
  then hvac.state = "ON";
}

rule "ActivateHeating" salience 80 {
  when temperature.value < 16 && hvac.state == "OFF"
  then hvac.state = "ON";
}

;; ============================================
;; MODULE: ALERT
;; ============================================

rule "CriticalTemperature" salience 110 {
  when temperature.value > 35
  then println("🚨 CRITICAL");
}
```

**How It Works**:
- Rules are assigned to the **last declared module** before they appear
- Use **clear comment sections** to make module boundaries obvious
- Parser automatically maps each rule to its module based on file order
- In Rust, you can verify with: `rule_modules.get("RuleName")`

### Complete Real-World Example

Smart home system with organized rule modules:

```grl
;; ============================================
;; MODULE DEFINITIONS
;; ============================================

defmodule SENSORS {
  export: all
}

defmodule CONTROL {
  import: SENSORS (rules * (templates temperature humidity motion))
  export: all
}

defmodule ALERT {
  import: SENSORS (rules * (templates temperature))
  import: CONTROL (rules * (templates hvac light))
  export: all
}

defmodule LOGGER {
  import: SENSORS (rules * (templates *))
  import: CONTROL (rules * (templates *))
  import: ALERT (rules * (templates *))
  export: all
}

;; ============================================
;; SENSORS MODULE - Temperature & Humidity
;; ============================================

rule "CheckHighTemperature" salience 100 {
  when temperature.value > 28
  then println("⚠️ TEMPERATURE: " + temperature.location + " = " + temperature.value + "°C");
}

rule "CheckLowTemperature" salience 100 {
  when temperature.value < 16
  then println("❄️ COLD: " + temperature.location + " = " + temperature.value + "°C");
}

rule "CheckHighHumidity" salience 90 {
  when humidity.value > 70
  then println("⚠️ HUMIDITY: " + humidity.location + " = " + humidity.value + "%");
}

;; ============================================
;; CONTROL MODULE - Decision Making
;; ============================================

rule "ActivateCooling" salience 80 {
  when temperature.value > 28 && hvac.state == "OFF"
  then
    println("🔧 CONTROL: AC activated");
    hvac.state = "ON";
    hvac.mode = "COOL";
}

rule "ActivateHeating" salience 80 {
  when temperature.value < 16 && hvac.state == "OFF"
  then
    println("🔧 CONTROL: Heating activated");
    hvac.state = "ON";
    hvac.mode = "HEAT";
}

rule "TurnOnLights" salience 70 {
  when motion.detected == true && light.state == "OFF"
  then
    println("💡 CONTROL: Lights ON");
    light.state = "ON";
}

;; ============================================
;; ALERT MODULE - Notifications
;; ============================================

rule "CriticalTemperature" salience 110 {
  when temperature.value > 35
  then println("🚨 ALERT: CRITICAL - " + temperature.value + "°C");
}

rule "LogACActivation" salience 50 {
  when hvac.state == "ON" && hvac.mode == "COOL"
  then println("📝 LOG: AC system activated");
}

rule "LogHeatingActivation" salience 50 {
  when hvac.state == "ON" && hvac.mode == "HEAT"
  then println("📝 LOG: Heating system activated");
}

;; ============================================
;; LOGGER MODULE - System Logging
;; ============================================

rule "LogAllTemperatureEvents" salience 40 {
  when temperature.value > 0
  then println("📝 LOGGER: Temperature event - " + temperature.value + "°C");
}

rule "LogSystemStatus" salience 30 {
  when hvac.state != ""
  then println("📝 LOGGER: HVAC Status - " + hvac.state + " (" + hvac.mode + ")");
}
```

### Loading and Using Modules in Rust

```rust
use rust_rule_engine::parser::grl::GRLParser;
use std::fs;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Load GRL file with modules
    let grl_content = fs::read_to_string("smart_home.grl")?;
    
    // Parse GRL with module support
    let parsed = GRLParser::parse_with_modules(&grl_content)?;
    
    // Access parsed components
    let mut module_manager = parsed.module_manager;
    let rules = parsed.rules;
    let rule_modules = parsed.rule_modules;  // rule_name -> module_name mapping
    
    // Get module structure
    println!("Modules: {:?}", module_manager.list_modules());
    
    // Check visibility
    println!("Can CONTROL see check-temperature? {}", 
        module_manager.is_rule_visible("CheckTemperature", "CONTROL")?);
    
    // Set module focus for execution
    module_manager.set_focus("SENSORS")?;
    println!("Current focus: {}", module_manager.get_focus());
    
    // Get visible rules in current module
    let visible = module_manager.get_visible_rules("CONTROL")?;
    println!("Rules visible to CONTROL: {:?}", visible);
    
    Ok(())
}
```

### Module Visibility Rules

How visibility is determined:

1. **Own Items**: Always visible
   - SENSORS can see all SENSORS rules/templates

2. **Imported Items**: Visible if pattern matches
   - CONTROL imports `SENSORS (rules *)` → sees all SENSORS rules
   - CONTROL imports `SENSORS (rules check-*)` → sees only rules starting with "check-"

3. **Unimported Items**: Not visible
   - CONTROL cannot see ALERT rules unless explicitly imported

4. **Private Modules**: Export none
   ```grl
   defmodule PRIVATE {
     export: none
   }
   ```
   - No other module can see PRIVATE rules/templates

### How Module Assignment Works

Rules are automatically assigned to modules based on **which module was declared last** before the rule appears:

```grl
defmodule SENSORS { export: all }

;; ✅ CheckTemperature belongs to SENSORS
rule "CheckTemperature" salience 100 {
  when temperature.value > 28
  then println("High temp");
}

defmodule CONTROL { 
  import: SENSORS (rules * (templates *))
  export: all 
}

;; ✅ ActivateCooling belongs to CONTROL
rule "ActivateCooling" salience 80 {
  when temperature.value > 28
  then hvac.state = "ON";
}

;; ❌ NO MODULE DECLARED - rule stays in MAIN
rule "UnassignedRule" {
  when true
  then println("This is in MAIN module");
}
```

**Key Points**:
- First rule after `defmodule SENSORS` → assigned to SENSORS
- Rules stay assigned until next `defmodule` declaration
- Rules before any `defmodule` → assigned to MAIN module
- **Always use clear comment sections** to make module boundaries visible

### Module Best Practices

#### 1. Always Use Clear Comment Markers for Module Boundaries ⭐ IMPORTANT

```grl
;; ============================================
;; MODULE: SENSORS - Data Collection
;; ============================================
;; Purpose: Collect and validate sensor data
;; Rules: Check temperature, humidity, motion
;; Exports: All
;; ============================================

defmodule SENSORS {
  export: all
}

rule "SensorCheckTemperature" salience 100 {
  when temperature.value > 28
  then println("High temp");
}

rule "SensorCheckHumidity" salience 90 {
  when humidity.value > 70
  then println("High humidity");
}

;; ============================================
;; MODULE: CONTROL - Decision Making
;; ============================================
;; Purpose: Make control decisions
;; Imports: SENSORS (all rules and templates)
;; Exports: All control rules
;; ============================================

defmodule CONTROL {
  import: SENSORS (rules * (templates *))
  export: all
}

rule "ControlActivateCooling" salience 80 {
  when temperature.value > 28 && hvac.state == "OFF"
  then hvac.state = "ON";
}

rule "ControlActivateHeating" salience 80 {
  when temperature.value < 16 && hvac.state == "OFF"
  then hvac.state = "ON";
}
```

**Why This Matters**:
- ✅ Easy to see which module each rule belongs to
- ✅ Documents purpose and dependencies
- ✅ Easy to navigate large GRL files
- ✅ Parser automatically groups rules by module

#### 2. Plan Module Hierarchy
```grl
;; Good: Clear dependency direction
SENSORS → CONTROL → ALERT → LOGGER
(top to bottom, no backtracking)

;; Avoid: Circular dependencies
MODULE_A → MODULE_B → MODULE_C → MODULE_A ❌
```

#### 2. Plan Module Hierarchy
```grl
;; Good: Clear dependency direction
SENSORS → CONTROL → ALERT → LOGGER
(top to bottom, no backtracking)

;; Avoid: Circular dependencies
MODULE_A → MODULE_B → MODULE_C → MODULE_A ❌
```

#### 3. Use Specific Imports
```grl
;; ✅ Good: Import only needed rules
defmodule CONTROL {
  import: SENSORS (rules temperature-* (templates temperature))
  export: all
}

;; ❌ Bad: Import everything
defmodule CONTROL {
  import: SENSORS (rules * (templates *))
  export: all
}
```

#### 3. Use Specific Imports
```grl
;; ✅ Good: Import only needed rules
defmodule CONTROL {
  import: SENSORS (rules temperature-* (templates temperature))
  export: all
}

;; ❌ Bad: Import everything
defmodule CONTROL {
  import: SENSORS (rules * (templates *))
  export: all
}
```

#### 4. Document Module Purpose
```grl
;; ============================================
;; SENSORS MODULE
;; ============================================
;; Purpose: Collect and validate sensor data
;; Input: Raw sensor readings
;; Output: Validated temperature, humidity, motion facts
;; Exports: All rules and templates
;; Imports: None
;; ============================================

defmodule SENSORS {
  export: all
}
```

#### 4. Document Module Purpose
```grl
;; ============================================
;; SENSORS MODULE
;; ============================================
;; Purpose: Collect and validate sensor data
;; Input: Raw sensor readings
;; Output: Validated temperature, humidity, motion facts
;; Exports: All rules and templates
;; Imports: None
;; ============================================

defmodule SENSORS {
  export: all
}
```

#### 5. Organize by Salience Within Module
```grl
defmodule CONTROL {
  import: SENSORS (rules * (templates *))
  export: all
}

;; Critical decisions first (salience 80-100)
rule "CriticalDecision" salience 100 { ... }

;; Normal decisions (salience 40-60)
rule "NormalDecision" salience 50 { ... }

;; Cleanup/logging (salience 1-20)
rule "LogDecision" salience 10 { ... }
```

#### 5. Organize by Salience Within Module
```grl
defmodule CONTROL {
  import: SENSORS (rules * (templates *))
  export: all
}

;; Critical decisions first (salience 80-100)
rule "CriticalDecision" salience 100 { ... }

;; Normal decisions (salience 40-60)
rule "NormalDecision" salience 50 { ... }

;; Cleanup/logging (salience 1-20)
rule "LogDecision" salience 10 { ... }
```

#### 6. Use Consistent Naming
```grl
;; Rule names reflect their module
defmodule SENSORS {
  export: all
}

rule "SensorCheckTemperature" { ... }
rule "SensorCheckHumidity" { ... }

defmodule CONTROL {
  import: SENSORS (rules * (templates *))
  export: all
}

rule "ControlActivateCooling" { ... }
rule "ControlActivateHeating" { ... }

defmodule ALERT {
  import: SENSORS (rules * (templates *))
  import: CONTROL (rules * (templates *))
  export: all
}

rule "AlertCriticalTemperature" { ... }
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
