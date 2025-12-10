# Home - Rust Rule Engine Wiki

Welcome to the Rust Rule Engine documentation wiki! This is your complete guide to building powerful rule-based systems.

## 📚 Documentation Overview

### For Beginners
Start here to get up and running quickly:

1. **[Getting Started](01-Getting-Started)** ⭐ START HERE
   - 5-minute quick start
   - Installation guide
   - Your first rule
   - Common patterns

2. **[Engine Comparison & Selection](02-Engine-Comparison)**
   - Choose your engine (Native, RETE-UL, Parallel)
   - Performance benchmarks
   - Decision matrix
   - When to use each

3. **[GRL Syntax Guide](03-GRL-Syntax-Guide)**
   - Complete rule language reference
   - Conditions (WHEN clause)
   - Actions (THEN clause)
   - Advanced examples

### For Practitioners
Build sophisticated systems:

4. **[Advanced Patterns & Techniques](05-Advanced-Patterns)**
   - Multi-stage workflows
   - Finite state machines
   - Complex aggregations
   - Rule composition
   - 10 advanced patterns

5. **[Production Deployment](04-Production-Deployment)**
   - Architecture setup
   - Database integration
   - Caching layer
   - Docker deployment
   - Monitoring & observability
   - Scaling strategies
   - Security considerations

### For Troubleshooting
Fix problems and optimize:

6. **[Troubleshooting & FAQ](06-Troubleshooting-FAQ)**
   - Common issues & solutions
   - Performance tips
   - Memory management
   - Debug checklist
   - Frequently asked questions

---

## 🚀 Quick Navigation

### By Use Case

**Building a Business Rules Engine?**
→ [Getting Started](01-Getting-Started) → [GRL Syntax Guide](03-GRL-Syntax-Guide) → [Advanced Patterns](05-Advanced-Patterns)

**Need High Performance?**
→ [Engine Comparison](02-Engine-Comparison) → [Performance Tuning](Performance-Tuning)

**Deploying to Production?**
→ [Production Deployment](04-Production-Deployment) → [Monitoring](Monitoring)

**Debugging Issues?**
→ [Troubleshooting & FAQ](06-Troubleshooting-FAQ)

**Learning Advanced Topics?**
→ [Advanced Patterns](05-Advanced-Patterns) → [Production Deployment](04-Production-Deployment)

---

## 🎯 Choose Your Path

### Path 1: Beginner (1-2 hours)
Perfect for learning the basics:
1. [Getting Started](01-Getting-Started) - 10 min
2. [Engine Comparison](02-Engine-Comparison) - 15 min
3. [GRL Syntax Guide](03-GRL-Syntax-Guide) - 45 min
4. Run examples from repository

**Result:** Can write simple rules and understand engines

### Path 2: Intermediate (4-6 hours)
Build real applications:
1. Complete Path 1
2. [Advanced Patterns](05-Advanced-Patterns) - 45 min
3. [Production Deployment](04-Production-Deployment) - 60 min
4. Set up local development environment

**Result:** Can build production-ready systems

### Path 3: Advanced (2-3 days)
Master the system:
1. Complete Path 2
2. Study all 60+ examples
3. Deep dive into each engine
4. Performance optimization
5. Deploy to production

**Result:** Can architect complex rule systems

---

## 📖 Key Concepts

### The Four Engines

| Engine | Best For | Speed | Learn Time |
|--------|----------|-------|-----------|
| **Native** | Simple rules, plugins | Good | 10 min |
| **RETE-UL** | 50-1000 rules | Excellent | 30 min |
| **Parallel** | Batch processing | Best | 45 min |
| **Backward Chain** | Goal reasoning | Medium | 1 hour |

### GRL Basics

A rule has three parts:

```grl
rule "RuleName" salience 100 no-loop {
    when                    // Conditions
        status == "active"
    then                    // Actions
        result = calculate(amount);
}
```

### Rule Execution

1. **Match** - Find facts matching conditions
2. **Fire** - Execute actions
3. **Update** - Update working memory
4. **Repeat** - Continue until no new matches

---

## 🔍 Feature Highlights

### Native Engine
✅ Plugin system (44+ actions)  
✅ Custom functions  
✅ GRL support  
✅ Template system  
✅ Simple API

### RETE-UL Engine
✅ High performance (10-100x faster)  
✅ Pattern matching  
✅ Incremental updates  
✅ Memory efficiency  
✅ Memoization

### Advanced Features
✅ Multi-field collections
✅ Expression evaluation
✅ Accumulate functions
✅ Backward chaining with Disjunction (OR)
✅ Truth maintenance system
✅ Proof explanations with export

---

## 💡 Real-World Examples

### E-Commerce Discounts
```grl
rule "VIPDiscount" {
    when
        customer.tier == "vip" &&
        order.amount > 500
    then
        order.discount = order.amount * 0.25;
}
```
[See more examples →](05-Advanced-Patterns)

### Loan Approval
Multi-stage workflow checking income, credit score, and risk.  
[See detailed example →](05-Advanced-Patterns#Pattern%201%20Multi-Stage%20Workflows)

### Fraud Detection
Real-time detection of suspicious transactions.  
[See detailed example →](03-GRL-Syntax-Guide#Fraud%20Detection)

### IoT Monitoring
Alert on sensor readings exceeding thresholds.  
[See detailed example →](03-GRL-Syntax-Guide#IoT%20Monitoring)

---

## 🛠️ Development Environment

### Minimum Requirements
- Rust 1.70+
- Cargo package manager

### Installation
```bash
# Create new project
cargo new my-rules-app
cd my-rules-app

# Add dependency
cargo add rust-rule-engine
```

### First Run
```bash
cargo run
```

[Full setup guide →](01-Getting-Started#Installation)

---

## 📚 Additional Resources

### Repository
- 🔗 [GitHub Repository](https://github.com/KSD-CO/rust-rule-engine)
- 📦 [Crates.io](https://crates.io/crates/rust-rule-engine)
- 📖 [API Documentation](https://docs.rs/rust-rule-engine)

### Code Examples
- 60+ working examples in `examples/` directory
- Real-world use cases
- Performance demonstrations
- Integration patterns

### Community
- 💬 [GitHub Discussions](https://github.com/KSD-CO/rust-rule-engine/discussions)
- 🐛 [Bug Reports](https://github.com/KSD-CO/rust-rule-engine/issues)
- 📧 Contact: ttvuhm@gmail.com

---

## 📊 Learning Resources

### Video Tutorials
- Introduction to Rule Engines (coming soon)
- RETE-UL Performance Deep Dive (coming soon)
- Production Deployment Walkthrough (coming soon)

### Articles & Blog Posts
- [Rule Engine Basics](https://medium.com/@rust-rule-engine)
- [Performance Optimization Guide](https://medium.com/@rust-rule-engine)
- [Production Best Practices](https://medium.com/@rust-rule-engine)

### Benchmarks & Comparisons
- [Performance Benchmarks](Performance-Tuning)
- [Engine Comparison Matrix](02-Engine-Comparison)
- [Real-World Performance Data](Performance-Tuning)

---

## 🎓 Learning Outcomes

After studying this wiki, you'll be able to:

- ✅ Choose appropriate engine for your use case
- ✅ Write complex GRL rules
- ✅ Debug rule execution
- ✅ Optimize for performance
- ✅ Deploy to production
- ✅ Handle edge cases
- ✅ Build sophisticated workflows
- ✅ Scale to thousands of rules

---

## 🏁 Getting Started Right Now

### Option 1: Quick Start (5 minutes)
1. Read [Getting Started](01-Getting-Started)
2. Run first example
3. Modify and experiment

### Option 2: Deep Dive (2 hours)
1. Read [Engine Comparison](02-Engine-Comparison)
2. Study [GRL Syntax Guide](03-GRL-Syntax-Guide)
3. Review [Advanced Patterns](05-Advanced-Patterns)
4. Run and modify examples

### Option 3: Production Ready (1 day)
1. Complete Option 2
2. Study [Production Deployment](04-Production-Deployment)
3. Set up development environment
4. Write and test your rules
5. Deploy locally with Docker

---

## 📋 Wiki Structure

```
Home (You are here)
├── Getting Started
├── Engine Comparison & Selection
├── GRL Syntax Guide
├── Advanced Patterns & Techniques
├── Production Deployment
└── Troubleshooting & FAQ
```

---

## ⚡ Quick Reference

### Common Tasks

| Task | Reference |
|------|-----------|
| Write first rule | [Getting Started](01-Getting-Started) |
| Choose engine | [Engine Comparison](02-Engine-Comparison) |
| Learn GRL syntax | [GRL Syntax Guide](03-GRL-Syntax-Guide) |
| Build workflows | [Advanced Patterns](05-Advanced-Patterns) |
| Deploy to prod | [Production Deployment](04-Production-Deployment) |
| Fix problems | [Troubleshooting & FAQ](06-Troubleshooting-FAQ) |

---

## 🎯 Next Step

Ready to get started?

→ **[Go to Getting Started Guide](01-Getting-Started)** ⭐

---

**Last Updated:** December 10, 2025
**Version:** 1.10.1
**Status:** Production Ready
