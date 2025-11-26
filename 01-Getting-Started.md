# Getting Started with Rust Rule Engine

Welcome! This guide will help you get started with rust-rule-engine in just 5 minutes.

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
rust-rule-engine = "1.0.4"
```

### Optional Features

```toml
# For streaming/async support
rust-rule-engine = { version = "1.0.4", features = ["streaming"] }

# For backward chaining (reasoning)
rust-rule-engine = { version = "1.0.4", features = ["backward-chaining"] }
```

## Choose Your Engine

The library provides 3 engines for different needs:

| Engine | Best For | Speed | Learning Curve |
|--------|----------|-------|-----------------|
| **Native** | Simple rules, plugin support | Good | Easy |
| **RETE-UL** | 50+ rules, complex patterns | Excellent | Medium |
| **Parallel** | High throughput, many cores | Best | Hard |

**Rule of thumb:**
- `< 20 rules` → Native Engine
- `50+ rules` → RETE-UL Engine  
- `100+ rules` or batch processing → Parallel Engine

## Your First Rule - Native Engine

### Step 1: Create a GRL File

Create `rules/discount.grl`:

```grl
rule "ApplyGoldDiscount" salience 10 {
    when
        customer.tier == "gold" &&
        order.amount > 100
    ## Next Steps

        order.discount = order.amount * 0.15;
        Log("Applied 15% gold discount");
}


    ## Troubleshooting

rule "ApplySilverDiscount" salience 5 {
    when
        customer.tier == "silver" &&
        order.amount > 50
    then
        order.discount = order.amount * 0.10;
        Log("Applied 10% silver discount");
}
```

### Step 2: Write Rust Code

```rust
use rust_rule_engine::{RustRuleEngine, Facts, Value};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create engine
    let mut engine = RustRuleEngine::new();
    
    // Load plugins (Log, etc)
    engine.load_default_plugins()?;
    
    // Load rules
    engine.load_rules_from_file("rules/discount.grl")?;
    
    // Create facts
    let mut facts = Facts::new();
    facts.set("customer.tier", Value::String("gold".to_string()));
    facts.set("order.amount", Value::Float(200.0));
    facts.set("order.discount", Value::Float(0.0));
    
    // Execute rules
    engine.execute(&mut facts)?;
    
    // Get result
    if let Some(Value::Float(discount)) = facts.get("order.discount") {
        println!("Discount applied: ${:.2}", discount);
    }
    
    Ok(())
}
```

### Step 3: Run It!

```bash
cargo run
# Output: Discount applied: $30.00
```

## Your First Rule - RETE-UL Engine

### Step 1: Same GRL File

Use the same `rules/discount.grl` from above.

### Step 2: Write RETE Code

```rust
use rust_rule_engine::rete::{
    IncrementalEngine, GrlReteLoader, TypedFacts, FactValue,
    TemplateBuilder, FieldType
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut engine = IncrementalEngine::new();
    
    // Optional: Define schema for type safety
    let order_template = TemplateBuilder::new("Order")
        .required_string("tier")
        .required_float("amount")
        .float_field("discount")
        .build();
    
    engine.templates_mut().register(order_template);
    
    // Load rules from GRL
    GrlReteLoader::load_from_file("rules/discount.grl", &mut engine)?;
    
    // Create facts
    let mut order = TypedFacts::new();
    order.set("tier", FactValue::String("gold".to_string()));
    order.set("amount", FactValue::Float(200.0));
    order.set("discount", FactValue::Float(0.0));
    
    // Insert and execute
    let handle = engine.insert_with_template("Order", order)?;
    engine.fire_all();
    
    // Get result
    if let Some(result) = engine.working_memory().get(&handle) {
        if let Some(FactValue::Float(discount)) = result.data.get("discount") {
            println!("Discount: ${:.2}", discount);
        }
    }
    
    Ok(())
}
```

## Common Patterns

### 1. Condition Types

```grl
// Equality
when customer.status == "active"

// Comparison
when order.amount > 100

// Logical AND
when customer.status == "active" && order.amount > 100

// Logical OR
when customer.status == "gold" || customer.status == "platinum"

// Negation
when order.status != "cancelled"

// Exists (collection contains)
when items contains "electronics"

// Empty check
when cart.items not_empty
```

### 2. Actions

```grl
// Set facts
then
    order.status = "processed";
    order.processedAt = "2024-01-01";

// Call function
then
    sendNotification(customer.email);
    calculateTax(order.amount);

// Remove from memory
then
    retract($session);
```

### 3. Multiple Rules

```grl
// Salience controls execution order (higher = sooner)
rule "CheckFraud" salience 100 {
    when transaction.amount > 10000
    then Alert.send("Verify transaction");
}

rule "ProcessPayment" salience 50 {
    when transaction.verified == true
    then transaction.status = "completed";
}

rule "NotifyCustomer" salience 10 {
    when transaction.status == "completed"
    then Email.send(customer.email);
}
```

## Next Steps

## Next Steps

- **[Engine Comparison](02-Engine-Comparison)** - Detailed comparison of all engines
- **[GRL Syntax Guide](03-GRL-Syntax-Guide)** - Complete rule language reference
- **[Examples](https://github.com/KSD-CO/rust-rule-engine/tree/main/examples)** - 60+ working examples
- **[API Reference](04-API-Reference)** - Full API documentation

## Troubleshooting

### Issue: Rules not firing

**Check:**
1. Are conditions matching? Add debug facts
2. Is `execute()` or `fire_all()` called?
3. Are plugins loaded (for functions like Log)?

```rust
// Debug: Print facts
for (k, v) in &facts.data {
    println!("{}: {:?}", k, v);
}
```

### Issue: Wrong result

**Check:**
1. Rule order (salience)
2. Condition logic (AND vs OR)
3. Fact values (types must match)

### Issue: Performance slow

**Check:**
1. Using Native engine with 100+ rules? Switch to RETE-UL
2. Complex nested conditions? Use RETE-UL engine
3. Many fact updates? Consider Parallel engine

## Where to Go From Here

- [Choose Your Engine](02-Engine-Comparison)
- [Learn GRL Syntax](03-GRL-Syntax-Guide)
- [Explore Examples](Examples)
- [Production Setup](04-Production-Deployment)
