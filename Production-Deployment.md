# Production Deployment Guide

Ready to take rust-rule-engine to production? This guide covers everything you need.

## Pre-Production Checklist

- [ ] Test coverage > 80%
- [ ] All edge cases handled
- [ ] Performance benchmarked
- [ ] Error handling in place
- [ ] Logging configured
- [ ] Database integration tested
- [ ] API rate limiting set
- [ ] Monitoring enabled
- [ ] Backup/recovery plan
- [ ] Security audit passed

## Architecture Setup

### High-Level Architecture

```
┌─────────────────────────────────────────────┐
│ Client Application                          │
│ (Web, Mobile, Desktop, Service)             │
└──────────────┬──────────────────────────────┘
               │ HTTP/gRPC
┌──────────────▼──────────────────────────────┐
│ Rust Rule Engine Service                    │
│ ┌────────────────────────────────────────┐  │
│ │ Request Handler                        │  │
│ └────────────┬─────────────────────────┬─┘  │
│              │                         │    │
│    ┌─────────▼───────┐     ┌──────────▼──┐ │
│    │ Rule Engine     │     │ Cache       │ │
│    │ (RETE-UL)       │     │ (Redis)     │ │
│    └──────────┬──────┘     └─────────────┘ │
│              │                              │
│    ┌─────────▼──────────────────────────┐  │
│    │ Database (Postgres/MySQL)          │  │
│    │ - Rules storage                    │  │
│    │ - Audit logs                       │  │
│    │ - Results history                  │  │
│    └────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Directory Structure

```
production-app/
├── src/
│   ├── main.rs                 # Entry point
│   ├── config/                 # Configuration
│   │   └── mod.rs
│   ├── handlers/               # HTTP handlers
│   │   └── rule_handler.rs
│   ├── engines/                # Rule engine wrapper
│   │   └── mod.rs
│   ├── cache/                  # Caching layer
│   │   └── mod.rs
│   ├── models/                 # Data models
│   │   └── mod.rs
│   ├── db/                     # Database layer
│   │   └── mod.rs
│   └── middleware/             # Request middleware
│       ├── logging.rs
│       └── auth.rs
│
├── rules/                      # Rule files
│   ├── base/
│   ├── workflows/
│   └── policies/
│
├── tests/                      # Tests
│   ├── integration/
│   └── performance/
│
├── Cargo.toml                  # Dependencies
├── Dockerfile                  # Container setup
├── docker-compose.yml          # Local development
└── config.yaml                 # Configuration
```

## Core Setup

### 1. Dependencies

```toml
[dependencies]
rust-rule-engine = "1.0.4"
actix-web = "4.0"          # Web framework
tokio = "1"                # Async runtime
serde = { version = "1", features = ["derive"] }
serde_json = "1"
sqlx = { version = "0.7", features = ["postgres"] }
redis = "0.24"
tracing = "0.1"            # Logging
tracing-subscriber = "0.3"
async-trait = "0.1"
```

### 2. Configuration Management

Create `src/config/mod.rs`:

```rust
use serde::{Deserialize, Serialize};
use std::env;

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct Config {
    pub server: ServerConfig,
    pub database: DatabaseConfig,
    pub cache: CacheConfig,
    pub engine: EngineConfig,
    pub logging: LoggingConfig,
}

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct ServerConfig {
    pub host: String,
    pub port: u16,
    pub workers: usize,
    pub timeout_ms: u64,
}

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct DatabaseConfig {
    pub url: String,
    pub pool_size: u32,
    pub timeout_ms: u64,
}

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct CacheConfig {
    pub enabled: bool,
    pub url: String,
    pub ttl_seconds: u64,
}

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct EngineConfig {
    pub rules_dir: String,
    pub reload_interval_secs: u64,
    pub cache_enabled: bool,
}

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct LoggingConfig {
    pub level: String,
    pub format: String,
    pub file_path: Option<String>,
}

impl Config {
    pub fn from_env() -> Self {
        // Load from environment variables or config file
        serde_yaml::from_str(
            &std::fs::read_to_string("config.yaml")
                .unwrap_or_default()
        ).unwrap_or_default()
    }
}
```

### 3. Logging Setup

Create `src/logging.rs`:

```rust
use tracing_subscriber::prelude::*;
use tracing::Level;

pub fn init_logging(level: &str) {
    let level = match level.to_lowercase().as_str() {
        "debug" => Level::DEBUG,
        "info" => Level::INFO,
        "warn" => Level::WARN,
        "error" => Level::ERROR,
        _ => Level::INFO,
    };

    tracing_subscriber::registry()
        .with(
            tracing_subscriber::fmt::layer()
                .with_writer(std::io::stdout)
                .with_level(true)
                .with_target(true)
        )
        .with(tracing_subscriber::filter::EnvFilter::new(level.to_string()))
        .init();

    tracing::info!("Logging initialized at level: {}", level);
}
```

### 4. Database Layer

```rust
use sqlx::postgres::PgPool;
use chrono::Utc;

#[derive(Clone)]
pub struct Database {
    pool: PgPool,
}

impl Database {
    pub async fn new(connection_string: &str, pool_size: u32) -> Self {
        let pool = PgPool::connect(connection_string)
            .await
            .expect("Failed to create pool");
        
        // Run migrations
        sqlx::migrate!("./migrations")
            .run(&pool)
            .await
            .expect("Failed to run migrations");

        Database { pool }
    }

    pub async fn save_rule_result(
        &self,
        rule_name: &str,
        input: &str,
        output: &str,
        execution_time_ms: i32,
    ) -> Result<(), sqlx::Error> {
        sqlx::query(
            r#"
            INSERT INTO rule_executions (rule_name, input, output, execution_time_ms, created_at)
            VALUES ($1, $2, $3, $4, $5)
            "#
        )
        .bind(rule_name)
        .bind(input)
        .bind(output)
        .bind(execution_time_ms)
        .bind(Utc::now())
        .execute(&self.pool)
        .await?;

        Ok(())
    }

    pub async fn get_execution_history(
        &self,
        rule_name: &str,
        limit: i32,
    ) -> Result<Vec<ExecutionRecord>, sqlx::Error> {
        sqlx::query_as::<_, ExecutionRecord>(
            "SELECT * FROM rule_executions WHERE rule_name = $1 ORDER BY created_at DESC LIMIT $2"
        )
        .bind(rule_name)
        .bind(limit)
        .fetch_all(&self.pool)
        .await
    }
}
```

### 5. Cache Layer

```rust
use redis::Commands;

pub struct Cache {
    client: redis::Client,
}

impl Cache {
    pub fn new(redis_url: &str) -> Self {
        let client = redis::Client::open(redis_url)
            .expect("Failed to create Redis client");
        Cache { client }
    }

    pub fn get(&self, key: &str) -> Option<String> {
        let mut con = self.client.get_connection().ok()?;
        con.get(key).ok()
    }

    pub fn set(&self, key: &str, value: &str, ttl_seconds: u64) -> Result<(), redis::RedisError> {
        let mut con = self.client.get_connection()?;
        con.set_ex(key, value, ttl_seconds as usize)?;
        Ok(())
    }

    pub fn invalidate(&self, pattern: &str) -> Result<(), redis::RedisError> {
        let mut con = self.client.get_connection()?;
        let keys: Vec<String> = con.keys(pattern)?;
        for key in keys {
            con.del(key)?;
        }
        Ok(())
    }
}
```

### 6. Rule Engine Wrapper

```rust
use rust_rule_engine::rete::{IncrementalEngine, GrlReteLoader};
use std::sync::{Arc, RwLock};

pub struct RuleEngineManager {
    engine: Arc<RwLock<IncrementalEngine>>,
}

impl RuleEngineManager {
    pub async fn new(rules_dir: &str) -> Self {
        let mut engine = IncrementalEngine::new();

        // Load rules from directory
        for entry in std::fs::read_dir(rules_dir).expect("Failed to read rules dir") {
            let entry = entry.expect("Failed to read entry");
            let path = entry.path();
            
            if path.extension().map_or(false, |ext| ext == "grl") {
                tracing::info!("Loading rules from: {:?}", path);
                GrlReteLoader::load_from_file(path.to_str().unwrap(), &mut engine)
                    .expect("Failed to load rules");
            }
        }

        RuleEngineManager {
            engine: Arc::new(RwLock::new(engine)),
        }
    }

    pub async fn execute(&self, facts: TypedFacts) -> Result<TypedFacts, String> {
        let mut engine = self.engine.write().map_err(|e| e.to_string())?;
        
        let handle = engine.insert("Input".to_string(), facts)
            .map_err(|e| format!("Insert failed: {}", e))?;
        
        engine.fire_all();
        
        let result = engine.working_memory()
            .get(&handle)
            .ok_or_else(|| "Result not found".to_string())?;

        Ok(result.data.clone())
    }

    pub fn reload_rules(&self, rules_dir: &str) -> Result<(), String> {
        let mut engine = self.engine.write().map_err(|e| e.to_string())?;
        *engine = IncrementalEngine::new();

        for entry in std::fs::read_dir(rules_dir)
            .map_err(|e| e.to_string())? 
        {
            let entry = entry.map_err(|e| e.to_string())?;
            let path = entry.path();
            
            if path.extension().map_or(false, |ext| ext == "grl") {
                GrlReteLoader::load_from_file(path.to_str().unwrap(), &mut engine)
                    .map_err(|e| format!("Load failed: {}", e))?;
            }
        }

        tracing::info!("Rules reloaded successfully");
        Ok(())
    }
}
```

### 7. HTTP Handlers

```rust
use actix_web::{web, HttpResponse, Result};
use serde_json::json;
use std::time::Instant;

pub async fn execute_rules(
    req: web::Json<ExecuteRequest>,
    engine: web::Data<Arc<RuleEngineManager>>,
    cache: web::Data<Arc<Cache>>,
    db: web::Data<Arc<Database>>,
) -> Result<HttpResponse> {
    let start = Instant::now();
    let cache_key = format!("rule_result:{}", serde_json::to_string(&req)?);

    // Check cache first
    if let Some(cached) = cache.get(&cache_key) {
        tracing::info!("Cache hit for: {}", cache_key);
        return Ok(HttpResponse::Ok().json(serde_json::from_str(&cached)?));
    }

    // Execute rules
    let facts = TypedFacts::from_json(&req.input)?;
    let result = engine.execute(facts).await?;
    
    let execution_time_ms = start.elapsed().as_millis() as i32;

    // Save to database
    db.save_rule_result(
        &req.rule_name,
        &serde_json::to_string(&req.input)?,
        &serde_json::to_string(&result)?,
        execution_time_ms,
    ).await.ok();

    // Cache result
    let response = json!({
        "status": "success",
        "result": result,
        "execution_time_ms": execution_time_ms,
    });
    
    cache.set(&cache_key, &response.to_string(), 3600).ok();

    Ok(HttpResponse::Ok().json(response))
}

pub async fn health_check() -> Result<HttpResponse> {
    Ok(HttpResponse::Ok().json(json!({
        "status": "healthy",
        "timestamp": chrono::Utc::now().to_rfc3339(),
    })))
}

pub async fn reload_rules(
    engine: web::Data<Arc<RuleEngineManager>>,
    cache: web::Data<Arc<Cache>>,
) -> Result<HttpResponse> {
    match engine.reload_rules("./rules") {
        Ok(_) => {
            cache.invalidate("rule_result:*").ok();
            tracing::info!("Rules reloaded by admin request");
            Ok(HttpResponse::Ok().json(json!({"status": "success"})))
        }
        Err(e) => {
            tracing::error!("Failed to reload rules: {}", e);
            Ok(HttpResponse::InternalServerError().json(json!({"error": e})))
        }
    }
}
```

### 8. Main Application Setup

```rust
use actix_web::{web, App, HttpServer};
use std::sync::Arc;

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // Configuration
    let config = Config::from_env();
    
    // Initialize logging
    init_logging(&config.logging.level);
    
    tracing::info!("Starting Rust Rule Engine Service");
    tracing::info!("Config: {:?}", config);

    // Database
    let db = Arc::new(Database::new(&config.database.url, config.database.pool_size).await);
    tracing::info!("Database connected");

    // Cache
    let cache = Arc::new(Cache::new(&config.cache.url));
    tracing::info!("Cache initialized");

    // Rule Engine
    let engine = Arc::new(RuleEngineManager::new(&config.engine.rules_dir).await);
    tracing::info!("Rule engine loaded");

    // Start HTTP server
    let server_config = config.clone();
    let http_server = HttpServer::new(move || {
        App::new()
            .app_data(web::Data::new(engine.clone()))
            .app_data(web::Data::new(cache.clone()))
            .app_data(web::Data::new(db.clone()))
            .route("/health", web::get().to(health_check))
            .route("/execute", web::post().to(execute_rules))
            .route("/admin/reload", web::post().to(reload_rules))
    })
    .workers(server_config.server.workers)
    .bind(format!("{}:{}", server_config.server.host, server_config.server.port))?
    .run()
    .await?;

    Ok(())
}
```

## Docker Deployment

### Dockerfile

```dockerfile
# Build stage
FROM rust:latest as builder

WORKDIR /app

COPY . .

RUN cargo build --release

# Runtime stage
FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y \
    ca-certificates \
    libssl3 \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /app/target/release/rule-engine /usr/local/bin/

EXPOSE 8080

CMD ["rule-engine"]
```

### Docker Compose

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: rules_db
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

  rule-engine:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://postgres:password@postgres:5432/rules_db
      REDIS_URL: redis://redis:6379
      RUST_LOG: info
    depends_on:
      - postgres
      - redis
    volumes:
      - ./rules:/app/rules

volumes:
  pgdata:
  redisdata:
```

## Monitoring & Observability

### Prometheus Metrics

```rust
use prometheus::{Counter, Gauge, Histogram, Registry};

lazy_static::lazy_static! {
    pub static ref RULE_EXECUTIONS: Counter = 
        Counter::new("rule_executions_total", "Total rule executions").unwrap();
    
    pub static ref EXECUTION_DURATION: Histogram =
        Histogram::new("rule_execution_duration_ms", "Execution duration").unwrap();
    
    pub static ref ACTIVE_RULES: Gauge =
        Gauge::new("active_rules", "Number of active rules").unwrap();
    
    pub static ref CACHE_HITS: Counter =
        Counter::new("cache_hits_total", "Cache hits").unwrap();
    
    pub static ref CACHE_MISSES: Counter =
        Counter::new("cache_misses_total", "Cache misses").unwrap();
}
```

### Health Checks

```rust
pub async fn detailed_health() -> Result<HttpResponse> {
    Ok(HttpResponse::Ok().json(json!({
        "status": "healthy",
        "database": check_database().await?,
        "cache": check_cache().await?,
        "rules_loaded": get_rule_count(),
        "uptime_seconds": get_uptime(),
    })))
}
```

## Performance Optimization

### Best Practices

1. **Use RETE-UL Engine for Production**
   - 10-100x faster than Native
   - Better for complex rules

2. **Implement Caching**
   - Cache frequent rule results
   - Invalidate on rule changes

3. **Connection Pooling**
   - Database: 10-50 connections
   - Cache: Persistent connections

4. **Batch Processing**
   - For high-volume scenarios
   - Use Parallel engine

5. **Rule Optimization**
   - Index hot paths
   - Optimize complex patterns
   - Use salience wisely

## Scaling Strategies

### Vertical Scaling
- Increase CPU/RAM on single machine
- Good for up to 10K rules

### Horizontal Scaling
- Load balance across instances
- Share cache layer (Redis)
- Shared database

### Architecture Pattern

```
┌─────────────┬─────────────┬─────────────┐
│  Service 1  │  Service 2  │  Service 3  │
│ Rule Engine │ Rule Engine │ Rule Engine │
└──────┬──────┴──────┬──────┴──────┬──────┘
       │             │             │
       └─────┬───────┴─────┬───────┘
             │             │
        ┌────▼─────────────▼────┐
        │  Shared Cache (Redis)  │
        └────┬─────────────┬────┘
             │             │
        ┌────▼─────────────▼────┐
        │  Shared DB (Postgres)  │
        └────────────────────────┘
```

## Security Considerations

1. **Input Validation**
   ```rust
   pub fn validate_facts(facts: &TypedFacts) -> Result<(), String> {
       // Validate structure, types, sizes
   }
   ```

2. **Rate Limiting**
   - Use actix rate limiting middleware
   - Per-client or per-IP limits

3. **Authentication**
   - JWT tokens
   - API keys

4. **Audit Logging**
   - Log all rule executions
   - Track who changed rules

## Troubleshooting

### High CPU Usage
- Profile rules for inefficiencies
- Check for infinite loops
- Use appropriate salience values

### Memory Leaks
- Monitor cache growth
- Set appropriate TTLs
- Watch database connections

### Slow Queries
- Check database indexes
- Optimize rule patterns
- Consider caching

## Next Steps

- [Performance Tuning](Performance-Tuning)
- [Monitoring & Alerts](Monitoring)
- [Scaling Guide](Scaling)
