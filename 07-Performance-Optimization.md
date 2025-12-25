# Performance Optimization Guide

Comprehensive guide to optimizing rust-rule-engine for production workloads.

## RETE Indexing (v1.14.0+)

### Alpha Memory Indexing - 800x Faster Queries

**What it does:** Hash-based O(1) fact filtering instead of O(n) linear scans.

**When to use:**
- ✅ Dataset > 10K facts
- ✅ Read-heavy workload (queries > inserts)
- ✅ Same fields queried repeatedly
- ❌ Skip if < 1K facts or write-heavy

**Basic Usage:**
```rust
use rust_rule_engine::rete::{AlphaMemoryIndex, FactValue, TypedFacts};

let mut mem = AlphaMemoryIndex::new();

// Create index on frequently-queried field
mem.create_index("customer_status".to_string());
mem.create_index("order_status".to_string());

// Insert facts (index updated automatically)
for fact in facts {
    mem.insert(fact);
}

// Query using index - O(1) lookup!
let active = mem.filter("customer_status", &FactValue::String("active".to_string()));
```

**Auto-tuning (Recommended):**
```rust
let mut mem = AlphaMemoryIndex::new();

// Query many times...
for _ in 0..100 {
    mem.filter_tracked("status", &FactValue::String("active".to_string()));
}

// Auto-create index when query count > 50
mem.auto_tune();

// Monitor effectiveness
println!("{}", mem.stats());
```

**Performance Results:**

| Dataset | Linear Scan | Indexed | Speedup |
|---------|-------------|---------|---------|
| 1K facts | 310 µs | 396 ns | **782x** |
| 10K facts | 3.18 ms | 396 ns | **8,030x** |
| 50K facts | 15.9 ms | 396 ns | **40,151x** 🚀 |

**Memory Overhead:**

| Indexes | Memory | Overhead |
|---------|--------|----------|
| 0 | 59.31 MB | Baseline |
| 1 | 60.32 MB | +1.7% |
| 3 | 72.15 MB | +21.6% |
| 5 | 85.67 MB | +44.4% |

**Recommendation:** Use 1-3 indexes max (~20% overhead).

---

### Beta Memory Indexing - 1,235x Faster Joins

**What it does:** Hash-based join optimization, changes O(n²) to O(n).

**When to use:**
- ✅ **ALWAYS** - No downsides!
- ✅ Any multi-pattern rules with joins
- ✅ Production-critical performance

**Usage:**
```rust
use rust_rule_engine::rete::BetaMemoryIndex;

// Build index on join key
let mut index = BetaMemoryIndex::new("customer_id".to_string());

for (idx, fact) in facts.iter().enumerate() {
    index.add(fact, idx);  // O(1) insertion
}

// Probe with join key
let key = "String(\"C123\")";
let matches = index.lookup(key);  // O(1) lookup vs O(n²)!
```

**Performance Results:**

| Dataset | Nested Loop (O(n²)) | Indexed (O(n)) | Speedup |
|---------|---------------------|----------------|---------|
| 100 facts | 1.00 ms | 92 µs | **11x** |
| 1K facts | 113.79 ms | 672.76 µs | **169x** |
| 5K facts | **2.63 seconds** | **2.13 ms** | **1,235x** 🚀 |

**Memory Overhead:** ~0.1% (negligible)

---

## Optimization Decision Matrix

| Optimization | Always Use? | Best For | Memory Cost | Speedup |
|--------------|-------------|----------|-------------|---------|
| **Beta Indexing** | ✅ YES | Any joins | 0.1% | 11-1,235x |
| **Alpha Indexing** | Only if >10K facts | Read-heavy | 7-9% per index | 800-40,000x |
| Node Sharing | No | >10K rules | Minimal | 98% reduction |
| Token Pooling | No | >100K events/sec | Minimal | 99% fewer allocs |

---

## Production Configuration

### Recommended Setup

```rust
use rust_rule_engine::rete::{AlphaMemoryIndex, BetaMemoryIndex};

// 1. Alpha Memory (for filtering)
let mut alpha_mem = AlphaMemoryIndex::new();

// Index 1-3 most-queried fields only
alpha_mem.create_index("customer_status".to_string());
alpha_mem.create_index("order_priority".to_string());

// Or use auto-tuning
alpha_mem.auto_tune();  // After 50+ queries per field

// 2. Beta Memory (for joins) - ALWAYS
let mut beta_index = BetaMemoryIndex::new("customer_id".to_string());
```

### Monitoring

```rust
// Check alpha index effectiveness
println!("{}", alpha_mem.stats());
// Output:
// Alpha Index Stats:
// - Total queries: 1000
// - Indexed lookups: 950 (95.0%)
// - Linear scans: 50 (5.0%)
```

---

## Benchmark Your Workload

### Run Comprehensive Benchmarks

```bash
# Compare all optimization levels
cargo bench --bench engine_comparison_benchmark

# Alpha indexing details
cargo bench --bench alpha_indexing_benchmark

# Memory analysis
cargo run --bin memory_usage_benchmark --release
```

### Run Demos

```bash
# See alpha indexing in action
cargo run --example alpha_indexing_demo

# Beta memory indexing
cargo run --example rete_optimization_demo

# GRL with optimization
cargo run --example grl_optimization_demo
```

---

## Common Patterns

### Pattern 1: High-Traffic API
```rust
// Scenario: 100K requests/sec, 50K facts
let mut mem = AlphaMemoryIndex::new();

// Index frequently-filtered fields
mem.create_index("user_status".to_string());
mem.create_index("subscription_tier".to_string());

// Result: 95%+ queries use index (O(1))
```

### Pattern 2: Multi-Pattern Rules
```rust
// Scenario: Rules with customer + order joins
let mut beta_index = BetaMemoryIndex::new("customer_id".to_string());

// Build index on customers
for (idx, customer) in customers.iter().enumerate() {
    beta_index.add(customer, idx);
}

// Join orders with customers - O(n) vs O(n²)
for order in orders {
    let matches = beta_index.lookup(&order.customer_id);
    // Process matches...
}
```

### Pattern 3: Mixed Workload
```rust
// Scenario: 70% reads, 30% writes, 20K facts
let mut mem = AlphaMemoryIndex::new();

// Only index top 2 hot fields
mem.create_index("status".to_string());
mem.create_index("priority".to_string());

// Monitor and adjust
if mem.stats().index_hit_rate() < 80.0 {
    // Remove underused indexes
    mem.drop_index("priority");
}
```

---

## Troubleshooting

### Issue: Indexed queries slower than linear scan

**Cause:** Small dataset (<1K facts) or write-heavy workload  
**Solution:** Remove indexes, use linear scan

```rust
// If dataset < 1K, skip indexing
if fact_count < 1000 {
    // Use linear scan - faster for small data
} else {
    mem.create_index("field".to_string());
}
```

### Issue: High memory usage

**Cause:** Too many indexes (>3)  
**Solution:** Limit to 1-3 most critical fields

```rust
// Bad: 5 indexes = +44% memory
mem.create_index("field1".to_string());
mem.create_index("field2".to_string());
mem.create_index("field3".to_string());
mem.create_index("field4".to_string());
mem.create_index("field5".to_string());

// Good: 2 indexes = +15% memory
mem.create_index("hot_field_1".to_string());
mem.create_index("hot_field_2".to_string());
```

### Issue: Low index hit rate

**Cause:** Queries span many different fields  
**Solution:** Use auto-tuning to find hot fields

```rust
// Let system identify hot fields
mem.auto_tune();  // Creates indexes only where useful
```

---

## Advanced Topics

### Combining with Other Optimizations

```rust
// Full production setup
use rust_rule_engine::rete::{
    AlphaMemoryIndex,
    BetaMemoryIndex,
    NodeSharingRegistry,  // If >10K rules
};

// 1. Beta indexing (always)
let beta_index = BetaMemoryIndex::new("join_key".to_string());

// 2. Alpha indexing (if >10K facts)
let mut alpha_mem = AlphaMemoryIndex::new();
alpha_mem.auto_tune();

// 3. Node sharing (if >10K rules, memory-constrained)
let node_registry = NodeSharingRegistry::new();
```

### Performance Testing

```rust
use std::time::Instant;

// Measure your workload
let start = Instant::now();

for _ in 0..10_000 {
    let results = mem.filter("status", &FactValue::String("active".to_string()));
    black_box(results.len());
}

let duration = start.elapsed();
println!("10K queries: {:?}", duration);

// Compare with/without indexing
```

---

## Next Steps

- Read [Production Deployment Guide](04-Production-Deployment.md)
- See [Engine Comparison](02-Engine-Comparison.md)
- Check [Troubleshooting FAQ](06-Troubleshooting-FAQ.md)
