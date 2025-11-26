# Engine Comparison & Selection Guide

This guide helps you choose the right engine for your use case.

## Quick Comparison

| Feature | Native | RETE-UL | Parallel | Backward Chain |
|---------|--------|---------|----------|-----------------|
| **Ease of Use** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Performance** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Scalability (rules)** | 1-50 | 50-1000+ | 100+ | 20-200 |
| **Plugin Support** | ⭐⭐⭐⭐⭐ | ⭐ | ⭐ | - |
| **Incremental Updates** | ✓ | ✓ | - | ✓ |
| **Pattern Matching** | Basic | Advanced | Advanced | Advanced |
| **Multi-field Support** | ✓ | ✓ | ✓ | ✓ |
| **Thread-Safe** | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |

## Native Engine

**When to use:**
- ✅ Quick prototyping
- ✅ < 50 rules
- ✅ Need custom plugins
- ✅ Learning rule engines
- ✅ Simple conditions

**Advantages:**
- Simple, intuitive API
- Rich plugin ecosystem (44+ actions, 33+ functions)
- Easy debugging
- Low memory overhead

**Disadvantages:**
- Slower than RETE-UL
- All facts re-evaluated each fire cycle
- Not efficient for large rule sets

**Performance:**
- ~10µs per rule evaluation
- Scales linearly: 100 rules ≈ 1ms per cycle

**Example use case:**

```rust
// Simple business logic
let mut engine = RustRuleEngine::new();
engine.load_default_plugins()?;
engine.load_rules_from_file("rules/discount.grl")?;
```

## RETE-UL Engine (Recommended)

**When to use:**
- ✅ 50-1000+ rules
- ✅ Complex pattern matching
- ✅ Incremental fact updates
- ✅ Production systems
- ✅ Need pattern indexing

**Advantages:**
- ⚡ 2-24x faster than Native
- O(1) fact insertion with indexing
- Efficient pattern matching
- Excellent for incremental updates
- Memoization for repeated patterns
- Thread-safe (Send + Sync)

**Disadvantages:**
- Steeper learning curve
- Limited built-in plugins
- More complex API

**Performance:**
- ~4µs per fact insertion
- ~100ns per pattern match
- Constant-time lookups

**Example use case:**

```rust
// High-performance business rules
let mut engine = IncrementalEngine::new();
GrlReteLoader::load_from_file("rules/eligibility.grl", &mut engine)?;

// Insert facts one at a time (efficient)
for customer in customers {
    engine.insert("Customer".to_string(), customer);
    engine.fire_all();
}
```

## Parallel Engine

**When to use:**
- ✅ 100+ rules
- ✅ Batch processing
- ✅ High throughput
- ✅ Multi-core systems
- ✅ No incremental updates needed

**Advantages:**
- ⚡⚡ Best performance (matches RETE-UL)
- Automatic parallelization
- Linear scaling with cores
- Minimal synchronization overhead
- Thread-safe by design

**Disadvantages:**
- Can't update facts incrementally
- Startup cost for thread pool
- Not suitable for low-latency streams

**Performance:**
- Same as RETE-UL or better
- Scales with CPU cores
- Ideal for batch: 10,000 facts/cycle

**Example use case:**

```rust
// Batch processing (no incremental updates)
let engine = ParallelEngine::new(rules);

// Process batch of facts at once
let facts_batch = vec![customer1, customer2, ..., customer1000];
let results = engine.execute_batch(&facts_batch)?;
```

## Backward Chaining Engine

**When to use:**
- ✅ Goal-driven reasoning
- ✅ Question answering (yes/no)
- ✅ What-if analysis
- ✅ Diagnostic systems
- ✅ Need proof traces

**Advantages:**
- Works backwards from goals
- Efficient for sparse search
- Proof traces available
- Variable unification
- Multiple solutions support

**Disadvantages:**
- Slower than forward engines
- Not all problems fit this paradigm
- State management complexity

**Performance:**
- ~1-10ms per query
- Depends on search depth

**Example use case:**

```rust
// Diagnostic: Work backwards from symptom
// "What disease causes fever AND cough?"
let query = "disease(?D) :- symptom(?D, fever), symptom(?D, cough)";

let result = bc_engine.query(query, &mut facts)?;
println!("Possible disease: {}", result.value);
```

## Decision Matrix

Choose your engine:

```
Start here: How many rules?

├─ 1-20 rules?
│  └─ Need custom plugins?
│     ├─ Yes → Native Engine ✓
│     └─ No → Either is fine
│
├─ 20-100 rules?
│  └─ Need incremental updates?
│     ├─ Yes → RETE-UL ✓
│     └─ No → Parallel (if batch)
│
├─ 100-1000 rules?
│  └─ Batch or incremental?
│     ├─ Incremental → RETE-UL ✓
│     └─ Batch → Parallel ✓
│
└─ 1000+ rules?
   └─ → RETE-UL with optimization ✓

Also consider:
- Need to prove goals? → Backward Chain
- Real-time streaming? → Native or RETE-UL
- Must parallelize? → Parallel
```

## Performance Benchmarks

### Native vs RETE-UL

```
Rule Count  | Native   | RETE-UL | Speedup
------------|----------|---------|--------
10 rules    | 100µs    | 50µs    | 2x
20 rules    | 200µs    | 60µs    | 3.3x
50 rules    | 500µs    | 100µs   | 5x
100 rules   | 1000µs   | 150µs   | 6.7x
500 rules   | 5000µs   | 300µs   | 16.7x
1000 rules  | 10000µs  | 500µs   | 20x
```

### Parallel Performance

```
Cores | 100 rules | 500 rules
------|-----------|----------
1     | 150µs     | 300µs
2     | 90µs      | 170µs (1.7x)
4     | 50µs      | 90µs (3.3x)
8     | 30µs      | 50µs (6x)
16    | 20µs      | 35µs (8.6x)
```

## Migration Guide

### From Native to RETE-UL

**Before:**
```rust
let mut engine = RustRuleEngine::new();
engine.load_rules_from_file("rules.grl")?;
```

**After:**
```rust
let mut engine = IncrementalEngine::new();
GrlReteLoader::load_from_file("rules.grl", &mut engine)?;
```

Same GRL syntax! Only Rust code changes.

### From Native to Parallel

**Before:**
```rust
let engine = RustRuleEngine::new();
engine.execute(&facts)?;
```

**After:**
```rust
let engine = ParallelEngine::new(rules);
engine.execute_batch(&facts_batch)?;
```

## Hybrid Approach

Use multiple engines strategically:

```rust
// Strategy: Handle high-volume + low-latency
// 1. Use RETE-UL for real-time (< 1ms latency)
let mut rt_engine = IncrementalEngine::new();
rt_engine.insert("Customer".to_string(), customer);
rt_engine.fire_all(); // Fast!

// 2. Use Parallel for batch (high throughput)
let batch_engine = ParallelEngine::new(batch_rules);
batch_engine.execute_batch(&customers)?; // Throughput!

// 3. Use Native for one-offs (debugging)
let debug_engine = RustRuleEngine::new();
debug_engine.execute(&debug_facts)?;
```

## Recommendations by Domain

### E-Commerce
- **Checkout rules** → RETE-UL (real-time, < 500ms)
- **Batch processing** → Parallel (hourly reports)
- **Discount calculation** → Native (simple)

### Banking
- **Real-time approval** → RETE-UL (< 100ms)
- **Batch analytics** → Parallel (EOD jobs)
- **Risk assessment** → Backward Chain (diagnostic)

### IoT/Monitoring
- **Real-time alerts** → RETE-UL
- **Historical analysis** → Parallel batch
- **Anomaly detection** → Parallel + ML

### AI/ML Integration
- **Online inference** → RETE-UL
- **Batch scoring** → Parallel
- **Reasoning** → Backward Chain

## Next Steps

- [Quick Start Guide](Getting-Started)
- [GRL Syntax Guide](GRL-Syntax)
- [Production Deployment](Production-Deployment)
- [Performance Tuning](Performance-Tuning)
