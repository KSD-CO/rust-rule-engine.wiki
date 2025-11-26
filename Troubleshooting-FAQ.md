# Troubleshooting & FAQ

Common issues and how to solve them.

## Common Issues

### Issue 1: Rules Not Firing

**Symptoms:**
- No rules execute
- Silent failure
- Expected facts not updated

**Diagnosis:**

```rust
// Step 1: Verify conditions match
let mut engine = IncrementalEngine::new();
GrlReteLoader::load_from_file("rules.grl", &mut engine)?;

let mut facts = TypedFacts::new();
facts.set("status", FactValue::String("active".to_string()));
facts.set("amount", FactValue::Float(100.0));

println!("Facts inserted: {:?}", facts);

engine.insert("Order".to_string(), facts);
let fired = engine.fire_all();

println!("Fired {} rules", fired.len());

if fired.is_empty() {
    println!("No rules fired! Check your GRL conditions");
}
```

**Common Causes:**
1. ✓ Condition doesn't match
2. ✓ Data type mismatch (String vs Number)
3. ✓ Null/missing facts
4. ✓ Plugins not loaded
5. ✓ Wrong engine initialization

**Solutions:**

```rust
// Solution 1: Load plugins
engine.load_default_plugins();

// Solution 2: Verify fact types
facts.set("amount", FactValue::Float(100.0));  // Not String!

// Solution 3: Check GRL syntax
// rule "Name" salience 10 {    // ✓ Correct
// rule "Name" salience {       // ✗ Missing number

// Solution 4: Add logging
rule "DebugRule" salience 100 {
    when order.status == "active"
    then
        Log("This rule fired!");
}
```

---

### Issue 2: Infinite Loops

**Symptoms:**
- CPU usage spikes to 100%
- Application hangs
- Process crashes

**Diagnosis:**

```rust
// Add timeout
let result = tokio::time::timeout(
    Duration::from_secs(5),
    async {
        engine.fire_all()
    }
).await;

match result {
    Ok(_) => println!("Completed"),
    Err(_) => println!("TIMEOUT - Likely infinite loop!"),
}
```

**Common Causes:**

```grl
// ✗ BAD: Creates infinite loop
rule "BadLoop" {
    when value == 5
    then value = value + 1;  // Changed but condition still true!
}

// ✓ GOOD: Use no-loop
rule "GoodRule" no-loop {
    when value == 5
    then value = value + 1;  // Won't loop again
}

// ✓ GOOD: Exit condition
rule "GoodRule2" {
    when value == 5 && processed == false
    then
        value = value + 1;
        processed = true;  // Now condition fails next iteration
}
```

**Solutions:**

```grl
// Solution 1: Add no-loop
rule "Name" no-loop { ... }

// Solution 2: Add guard conditions
rule "Name" {
    when status == "active" && processed == false
    then
        status = "done";
        processed = true;
}

// Solution 3: Use salience to control flow
rule "Validate" salience 100 { ... }
rule "Process" salience 50 { ... }
rule "Cleanup" salience 10 { ... }
```

---

### Issue 3: Wrong Rule Order

**Symptoms:**
- Rules execute in unexpected order
- Decision logic broken
- Side effects happen at wrong time

**Solutions:**

```grl
// Use salience to control order
rule "Step1_Validate" salience 100 {
    when input.valid == false
    then
        input.error = "Invalid";
}

rule "Step2_Process" salience 50 {
    when input.valid == true
    then
        input.processed = true;
}

rule "Step3_Notify" salience 0 {
    when input.processed == true
    then
        sendNotification(input.user);
}
```

**Higher salience = fires earlier**

---

### Issue 4: Type Mismatches

**Symptoms:**
- Conditions never match
- Type errors in logs
- Unexpected null values

**Causes:**

```rust
// ✗ Type mismatch in GRL
rule "BadType" {
    when order.amount > "100"  // String vs Number!
    then ...
}

// ✓ Correct types
rule "GoodType" {
    when order.amount > 100.0  // Number vs Number
    then ...
}
```

**Solutions:**

```rust
// Verify types when inserting
facts.set("amount", FactValue::Float(100.0));  // ✓
facts.set("amount", FactValue::Integer(100));  // ✓
facts.set("amount", FactValue::String("100".to_string())); // ✗

// Check in conditions
rule "CheckType" {
    when
        order.amount > 0 &&  // Works with number
        order.status == "active"  // Works with string
    then ...
}
```

---

### Issue 5: Memory Leaks

**Symptoms:**
- Memory usage grows over time
- Garbage collection delays
- Eventual out-of-memory crash

**Causes:**

```rust
// Memory leak patterns:
for _ in 0..1_000_000 {
    let mut facts = TypedFacts::new();
    facts.set("data", FactValue::String("large string"));
    engine.insert("Item".to_string(), facts);
    // Never retracting! Memory grows!
}
```

**Solutions:**

```rust
// Solution 1: Retract old facts
for i in 0..1_000_000 {
    let mut facts = TypedFacts::new();
    facts.set("data", FactValue::String("large string"));
    let handle = engine.insert("Item".to_string(), facts)?;
    
    if i > 1000 {
        engine.retract(handle)?;  // Clean up old facts
    }
}

// Solution 2: Use TTL with cache
cache.set(key, value, 3600);  // 1 hour TTL

// Solution 3: Batch cleanup
rule "CleanupOldFacts" salience 1 {
    when fact.createdAt < getCurrentTime() - 1hour
    then retract($fact);
}
```

---

### Issue 6: Performance Degradation

**Symptoms:**
- Slow rule execution
- High CPU usage
- Response times increase with rule count

**Diagnosis:**

```rust
// Measure execution time
let start = Instant::now();
engine.fire_all();
let duration = start.elapsed();

println!("Execution time: {:?}", duration);

if duration > Duration::from_millis(100) {
    println!("Performance issue detected!");
}
```

**Solutions:**

```rust
// Solution 1: Use RETE-UL for 50+ rules
// Native is O(n) with rule count
// RETE-UL is O(log n)

// Solution 2: Profile hot paths
// Identify slow rules

// Solution 3: Simplify conditions
// ✗ Complex: (a == 1 && b == 2) || (c == 3 && d == 4)
// ✓ Simpler: Split into multiple rules with salience

// Solution 4: Use indexes
// RETE-UL automatically indexes common patterns

// Solution 5: Cache results
// Avoid re-calculating expensive operations
```

---

### Issue 7: GRL Parsing Errors

**Symptoms:**
- Error loading GRL file
- Parsing fails
- Rules don't execute

**Solutions:**

```grl
// Check syntax
rule "CorrectSyntax" salience 10 no-loop {  // ✓
when
    condition1 == true &&
    condition2 == false
then
    action1();
    action2();
}

// Common errors:
rule "MissingWhen" {  // ✗ Missing "when"
    then action();
}

rule "BadWhen" {
    when condition  // ✗ Missing operator
    then action();
}

rule "MissingBrace" {
    when condition == true
    then action()  // ✗ Missing semicolon
}
```

**Debug GRL:**

```rust
// Try parsing manually
match GrlReteLoader::load_from_string(grl_content, &mut engine) {
    Ok(_) => println!("✓ Parsed successfully"),
    Err(e) => println!("✗ Parse error: {}", e),
}
```

---

## FAQ

### Q1: Which engine should I use?

**A:** Depends on rule count:
- **< 20 rules** → Native Engine
- **20-100 rules** → RETE-UL
- **100+ rules** → RETE-UL or Parallel

### Q2: How do I pass data to rules?

**A:**

```rust
let mut facts = TypedFacts::new();
facts.set("customer.name", FactValue::String("John".to_string()));
facts.set("order.amount", FactValue::Float(100.0));

engine.insert("Data".to_string(), facts);
engine.fire_all();
```

### Q3: Can I call custom functions?

**A:** Yes! Register in Rust:

```rust
// Native Engine
engine.register_action("myFunc", Arc::new(|_facts| {
    println!("Custom function called!");
}));

// Or call in GRL
rule "UseCustom" {
    when customFunction(param) == true
    then doSomething();
}
```

### Q4: How do I reload rules?

**A:**

```rust
// Reload rules without restarting
engine.reload_rules("rules/");

// Or create new engine
let mut new_engine = IncrementalEngine::new();
GrlReteLoader::load_from_file("rules.grl", &mut new_engine)?;
```

### Q5: Can I debug rules?

**A:** Yes! Add logging:

```grl
rule "Debug" {
    when status == "active"
    then
        Log("Status is active");
        Log("Amount: " + amount);
}
```

### Q6: What's the difference between no-loop and lock-on-active?

**A:**
- `no-loop`: Rule won't fire again on same cycle if facts change
- `lock-on-active`: Rule won't fire again if parent rule already fired

```grl
rule "Parent" { when x == 1 then x = 2; }
rule "Child1" no-loop { when x == 2 then y = 1; }      // Fires once per cycle
rule "Child2" lock-on-active { when x == 2 then z = 1; } // Fires once per parent
```

### Q7: How do I handle null values?

**A:**

```rust
// Check for null
if let Some(value) = facts.get("field") {
    println!("Has value: {:?}", value);
} else {
    println!("Field is null");
}
```

### Q8: Can I use complex objects?

**A:** Yes! Serialize to JSON:

```rust
let obj = MyStruct { ... };
let json = serde_json::to_value(&obj)?;
facts.set("field", FactValue::Json(json));
```

### Q9: What's the maximum rule count?

**A:**
- **Native**: Up to 1000 (slows down)
- **RETE-UL**: 10,000+ (fast)
- **Parallel**: 100,000+ (very fast)

### Q10: How do I handle errors?

**A:**

```rust
match engine.fire_all() {
    Ok(fired) => println!("Fired {} rules", fired.len()),
    Err(e) => eprintln!("Error: {}", e),
}
```

---

## Performance Checklist

- [ ] Using RETE-UL for 50+ rules?
- [ ] Rules have appropriate salience?
- [ ] No infinite loops (no-loop added)?
- [ ] Conditions are efficient?
- [ ] Results are cached?
- [ ] Old facts are retracted?
- [ ] Database connection pooling?
- [ ] Monitoring enabled?

---

## Debug Checklist

When rules don't work:

- [ ] Verify fact values with logging
- [ ] Check GRL syntax
- [ ] Verify condition logic
- [ ] Check data types
- [ ] Add salience for ordering
- [ ] Test with simple rule first
- [ ] Check plugin loading
- [ ] Review error logs

---

## Getting Help

1. **Check Examples**: 60+ examples in repository
2. **Read Docs**: GRL Syntax, Engine Comparison
3. **GitHub Issues**: Report bugs
4. **GitHub Discussions**: Ask questions

---

## Performance Tips Recap

| Issue | Solution |
|-------|----------|
| Slow with many rules | Switch to RETE-UL |
| Rules firing in wrong order | Use salience |
| Infinite loops | Add no-loop attribute |
| Memory growing | Retract old facts |
| Type errors | Verify fact types |
| GRL not parsing | Check syntax |
| Custom functions needed | Register in Rust code |

---

## Next Steps

- [Production Deployment](Production-Deployment)
- [Advanced Patterns](Advanced-Patterns)
- [Performance Tuning](Performance-Tuning)
