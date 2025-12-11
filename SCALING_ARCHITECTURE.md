# Production-Grade Ticket Booking System: Scaling Architecture

## Executive Summary

This document outlines a scalable architecture for a production-grade ticket booking system (similar to RedBus, BookMyShow, or doctor appointment platforms). The current prototype uses in-memory mutexes; this design evolves it to handle millions of concurrent users, high transaction throughput, and strict consistency guarantees.

---

## 1. High-Level System Architecture

### 1.1 Component Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  (Web, Mobile, Third-party integrations)                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway / Load Balancer                 │
│  (nginx, HAProxy, or cloud-native ALB)                           │
│  - Request routing, rate limiting, SSL termination              │
└────────────────────────────┬────────────────────────────────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
    ┌─────────────┐     ┌─────────────┐    ┌──────────────┐
    │  API Pod 1  │     │  API Pod 2  │    │  API Pod N   │
    │ (Node.js /  │     │ (Node.js /  │    │ (Node.js /   │
    │  Express)   │     │  Express)   │    │  Express)    │
    └──────┬──────┘     └──────┬──────┘    └──────┬───────┘
           │                   │                  │
           └───────────────────┼──────────────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼
    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
    │  Redis Cache │    │  Message     │    │  Primary DB  │
    │  (Session,   │    │  Queue       │    │ (PostgreSQL) │
    │  Seat Data)  │    │ (RabbitMQ/   │    │ (Sharded)    │
    │              │    │  Kafka)      │    │              │
    └──────────────┘    └──────┬───────┘    └──────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Background Workers   │
                    │ (Payment, Email,     │
                    │  Notifications,      │
                    │  Expiry Check)       │
                    └──────────────────────┘
         
         ┌────────────────────────────────┐
         │  Search Index (Elasticsearch)  │
         │  (for show discovery)          │
         └────────────────────────────────┘
```

### 1.2 Key Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Load Balancer** | NGINX, AWS ALB, Cloudflare | Distribute requests across API instances |
| **API Servers** | Node.js/Express (Kubernetes pods) | Handle REST/GraphQL requests |
| **Primary Database** | PostgreSQL (Sharded) | Source of truth for shows, seats, bookings |
| **Read Replicas** | PostgreSQL, read-only | Serve read-heavy queries (show list, availability) |
| **Cache Layer** | Redis (cluster) | Session data, seat inventory, hot data |
| **Message Queue** | RabbitMQ / Apache Kafka | Decouple payment, email, notifications |
| **Search Index** | Elasticsearch | Fast show search & filtering |
| **Background Workers** | Bull Queue (Node.js), Celery (Python) | Async tasks (payment, expiry, cleanup) |
| **Monitoring** | Prometheus, Grafana, DataDog | Metrics, logs, alerting |

---

## 2. Database Design & Scaling

### 2.1 Core Schema

```sql
-- Shows/Trips
CREATE TABLE shows (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  start_time TIMESTAMP NOT NULL,
  total_seats INT NOT NULL,
  available_seats INT NOT NULL,
  route_id UUID,           -- for buses: route info
  vehicle_id UUID,         -- for buses/doctors: specific entity
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_start_time (start_time),
  INDEX idx_route_id (route_id)
);

-- Seats / Inventory
CREATE TABLE seat_inventory (
  id BIGSERIAL PRIMARY KEY,
  show_id UUID NOT NULL REFERENCES shows(id),
  seat_label VARCHAR(10),  -- A1, A2, etc.
  status VARCHAR(20) DEFAULT 'AVAILABLE',  -- AVAILABLE, BOOKED, BLOCKED
  booked_at TIMESTAMP,
  booking_id UUID,
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(show_id, seat_label),
  INDEX idx_show_id (show_id),
  INDEX idx_status (status)
);

-- Bookings (Core Transaction)
CREATE TABLE bookings (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  show_id UUID NOT NULL REFERENCES shows(id),
  status VARCHAR(20) DEFAULT 'PENDING',  -- PENDING, CONFIRMED, FAILED, CANCELLED
  total_price DECIMAL(10,2),
  payment_status VARCHAR(20) DEFAULT 'UNPAID',  -- UNPAID, PAID, REFUNDED
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,  -- 2 minutes after creation
  confirmed_at TIMESTAMP,
  UNIQUE(user_id, show_id, created_at),  -- prevent duplicate bookings per user/show
  INDEX idx_user_id (user_id),
  INDEX idx_show_id (show_id),
  INDEX idx_status (status),
  INDEX idx_expires_at (expires_at)
);

-- Booking Items (M:M with seats)
CREATE TABLE booking_items (
  id BIGSERIAL PRIMARY KEY,
  booking_id UUID NOT NULL REFERENCES bookings(id),
  seat_inventory_id BIGINT NOT NULL REFERENCES seat_inventory(id),
  price DECIMAL(10,2),
  UNIQUE(booking_id, seat_inventory_id),
  INDEX idx_booking_id (booking_id)
);

-- Transactions / Audit Log
CREATE TABLE booking_transactions (
  id BIGSERIAL PRIMARY KEY,
  booking_id UUID NOT NULL REFERENCES bookings(id),
  action VARCHAR(50),  -- CREATED, LOCKED, CONFIRMED, EXPIRED, CANCELLED
  status_before VARCHAR(20),
  status_after VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_booking_id (booking_id),
  INDEX idx_created_at (created_at)
);
```

### 2.2 Scaling Strategy: Horizontal Sharding

**Sharding Key:** `user_id` (or `show_id` for some queries)

```
Shard 0: user_id % N == 0  → Database shard-0.pg
Shard 1: user_id % N == 1  → Database shard-1.pg
Shard 2: user_id % N == 2  → Database shard-2.pg
...
Shard N: user_id % N == N  → Database shard-N.pg
```

**Schema per shard:**
- Each shard maintains local `bookings`, `booking_items`, `users` tables
- Global shard-0 hosts `shows` table (replicated to all shards)
- `seat_inventory` is co-located with `shows` (never sharded) but synced via CDC

**Advantages:**
- Scales writes horizontally (each shard handles ~1/N traffic)
- Reduces lock contention (users on different shards don't compete)
- Easier failover (one shard down ≠ system down)

**Challenges:**
- Cross-shard queries (e.g., "all bookings for a show") require aggregation
- Distributed transactions need 2PC or saga pattern

### 2.3 Replication & HA

**Primary + Read Replicas:**
```
Primary (Shard 0)
  ├─ Replica 0a (read-only)
  └─ Replica 0b (standby for failover)

Primary (Shard 1)
  ├─ Replica 1a (read-only)
  └─ Replica 1b (standby for failover)
```

**Replication Strategy:**
- Synchronous replication for critical writes (bookings, payments)
- Asynchronous for reads (show list, search)
- RTO (Recovery Time Objective): < 1 minute
- RPO (Recovery Point Objective): < 5 seconds

**Backup & PITR:**
- Continuous WAL archiving to S3
- Daily full backups
- Point-in-time recovery up to 30 days

---

## 3. Concurrency Control Mechanisms

### 3.1 Optimistic Locking (Row Versioning)

**Current approach (in-memory mutex) → Production approach (DB-level locks)**

Instead of per-show mutexes in Node.js, use database-level optimistic locks:

```sql
-- Add version column to seat_inventory
ALTER TABLE seat_inventory ADD COLUMN version INT DEFAULT 0;

-- Booking logic (seat reservation)
BEGIN TRANSACTION;
  -- Lock and check availability
  SELECT id, status, version FROM seat_inventory 
  WHERE show_id = $1 AND seat_label = $2
  FOR UPDATE;  -- Pessimistic lock (short duration)

  IF status = 'AVAILABLE' THEN
    UPDATE seat_inventory 
    SET status = 'BOOKED', booked_at = NOW(), booking_id = $3, version = version + 1
    WHERE id = $4 AND version = $5;  -- Check version (optimistic)
    
    IF rows_affected == 0 THEN
      ROLLBACK;  -- Conflict, retry
    ELSE
      COMMIT;    -- Success
    END IF;
  END IF;
COMMIT;
```

### 3.2 Pessimistic Locking for High-Contention Seats

For highly sought-after seats (premium, front-row), use row-level locks:

```javascript
// Node.js + node-postgres with connection pooling
async function bookSeats(userId, showId, seatLabels) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN ISOLATION LEVEL SERIALIZABLE');
    
    // Lock all seats atomically
    const seats = await client.query(
      `SELECT id, status FROM seat_inventory 
       WHERE show_id = $1 AND seat_label = ANY($2)
       FOR UPDATE NOWAIT`,  // Fail fast if locked
      [showId, seatLabels]
    );
    
    if (seats.rows.some(s => s.status !== 'AVAILABLE')) {
      await client.query('ROLLBACK');
      throw new Error('Some seats already booked');
    }
    
    // Book all seats atomically
    await client.query(
      `UPDATE seat_inventory SET status = 'BOOKED', booking_id = $1 
       WHERE id = ANY($2)`,
      [bookingId, seats.rows.map(s => s.id)]
    );
    
    // Create booking record
    await client.query(
      `INSERT INTO bookings (id, user_id, show_id, status, expires_at)
       VALUES ($1, $2, $3, 'PENDING', NOW() + INTERVAL '2 minutes')`,
      [bookingId, userId, showId]
    );
    
    await client.query('COMMIT');
    return bookingId;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

### 3.3 Isolation Levels

| Isolation Level | Use Case | Trade-off |
|-----------------|----------|-----------|
| `READ UNCOMMITTED` | Read-heavy (show list) | Dirty reads okay |
| `READ COMMITTED` (default) | Most operations | Good balance |
| `REPEATABLE READ` | Booking list, order history | Phantom read risk |
| `SERIALIZABLE` | Seat booking, payment | Highest safety, slower |

**Recommendation:** Use `SERIALIZABLE` for booking operations; `READ COMMITTED` for queries.

### 3.4 Distributed Transaction Coordination

For cross-shard scenarios (e.g., user on shard-0 booking a show on shard-1):

**Saga Pattern (preferred over 2PC):**
```javascript
async function bookAcrossShards(userId, showId, seatIds) {
  const bookingId = uuid();
  
  // Step 1: Reserve seats (on show shard)
  try {
    await reserveSeats(showId, seatIds, bookingId);
  } catch {
    return { status: 'FAILED', reason: 'Seats unavailable' };
  }
  
  // Step 2: Create booking record (on user shard)
  try {
    await createBooking(userId, bookingId, showId, seatIds);
  } catch {
    // Compensating transaction: release seats
    await releaseSeats(showId, seatIds, bookingId);
    return { status: 'FAILED', reason: 'Booking creation failed' };
  }
  
  // Step 3: Publish event (trigger payment, email)
  await messageQueue.publish('booking.created', { bookingId, userId, showId });
  
  return { status: 'CONFIRMED', bookingId };
}
```

---

## 4. Caching Strategy

### 4.1 Cache Hierarchy

```
L1: Client-side cache (browser, mobile app)
    └─ Show list, seat availability (TTL: 30s)

L2: Redis cache layer (in-memory)
    ├─ Session data (TTL: 24h)
    ├─ Show details (TTL: 5m)
    ├─ Seat inventory snapshot (TTL: 10s)
    ├─ User booking history (TTL: 1h)
    └─ Hot show data (premium routes, peak hours) (TTL: 1m)

L3: Database (source of truth)
    └─ All tables, with read replicas for scaling
```

### 4.2 Redis Cache Patterns

```javascript
// Cache-aside pattern (lazy loading)
async function getShowDetails(showId) {
  const cacheKey = `show:${showId}`;
  
  // Try cache
  let show = await redis.get(cacheKey);
  if (show) return JSON.parse(show);
  
  // Cache miss: fetch from DB
  show = await db.query('SELECT * FROM shows WHERE id = $1', [showId]);
  
  // Populate cache
  await redis.setex(cacheKey, 300, JSON.stringify(show));  // 5 min TTL
  
  return show;
}

// Write-through pattern (for critical data)
async function bookSeats(userId, showId, seatIds) {
  // Update database
  const booking = await db.bookSeats(userId, showId, seatIds);
  
  // Update cache (invalidate seat inventory for this show)
  await redis.del(`seats:${showId}`);
  await redis.del(`show:${showId}`);  // Invalidate show cache too
  
  // Publish update event (for other clients)
  await redis.publish(`show:${showId}:update`, JSON.stringify({
    event: 'booking_confirmed',
    seatIds: seatIds
  }));
  
  return booking;
}

// Distributed cache invalidation (cache stampede prevention)
async function invalidateShowCache(showId) {
  const lockKey = `lock:${showId}`;
  
  // Use atomic lock to prevent thundering herd
  const acquired = await redis.set(lockKey, '1', 'EX', 5, 'NX');
  if (!acquired) return;  // Another process is refreshing
  
  await redis.del(`show:${showId}`);
  await redis.del(`seats:${showId}`);
  
  // Preload critical data
  const show = await db.getShowDetails(showId);
  await redis.setex(`show:${showId}`, 300, JSON.stringify(show));
}
```

### 4.3 Cache Eviction & Warming

**Eviction Policies:**
- LRU (Least Recently Used) for general caches
- TTL-based for time-sensitive data (seat availability)
- Manual invalidation for critical updates

**Cache Warming:**
```javascript
// On system startup
async function warmCache() {
  // Cache all upcoming shows (next 7 days)
  const upcomingShows = await db.query(
    `SELECT * FROM shows WHERE start_time BETWEEN NOW() AND NOW() + INTERVAL '7 days'`
  );
  
  for (const show of upcomingShows) {
    await redis.setex(
      `show:${show.id}`,
      300,
      JSON.stringify(show)
    );
  }
}

// Run on schedule (e.g., every 6 hours)
cron.schedule('0 */6 * * *', warmCache);
```

---

## 5. Message Queue Architecture

### 5.1 Async Task Decoupling

```
User submits booking
       │
       ▼
[API Handler]
  1. Reserve seats (synchronous, critical)
  2. Create booking record (synchronous, critical)
  3. Publish event → Message Queue (async, non-blocking)
       │
       ├─→ [Payment Worker] → Charge card → publish payment.completed
       │
       ├─→ [Email Worker] → Send confirmation → booking.confirmed
       │
       ├─→ [Notification Worker] → SMS/push alert → booking.confirmed
       │
       └─→ [Inventory Worker] → Update seat counts → show.inventory_updated
```

### 5.2 Event Schema & Routing

```javascript
// RabbitMQ / Kafka topic design
const eventTopics = {
  'booking.created': {
    subscribers: ['payment', 'email', 'notification', 'analytics'],
    schema: {
      bookingId: UUID,
      userId: UUID,
      showId: UUID,
      seatIds: [UUID],
      totalPrice: Decimal,
      timestamp: ISO8601
    }
  },
  'booking.confirmed': {
    subscribers: ['email', 'notification', 'analytics'],
    schema: {
      bookingId: UUID,
      userId: UUID,
      timestamp: ISO8601
    }
  },
  'booking.expired': {
    subscribers: ['refund', 'notification'],
    schema: {
      bookingId: UUID,
      userId: UUID,
      seatIds: [UUID],
      timestamp: ISO8601
    }
  }
};
```

### 5.3 Message Queue Implementation

```javascript
// Using Bull (Node.js) backed by Redis
import Queue from 'bull';

const paymentQueue = new Queue('payments', {
  redis: { host: 'redis.internal', port: 6379 }
});

// Producer (API handler)
async function bookSeats(userId, showId, seatIds) {
  const bookingId = await reserveSeats(userId, showId, seatIds);
  
  // Enqueue payment job
  await paymentQueue.add(
    {
      bookingId,
      userId,
      amount: calculatePrice(seatIds),
      paymentMethod: 'credit_card'
    },
    {
      priority: 1,           // High priority
      attempts: 3,           // Retry 3 times
      backoff: {
        type: 'exponential',
        delay: 2000           // Start with 2s delay
      },
      removeOnComplete: true
    }
  );
  
  return bookingId;
}

// Consumer (Worker)
paymentQueue.process(async (job) => {
  const { bookingId, userId, amount } = job.data;
  
  try {
    const paymentResult = await paymentGateway.charge({
      customerId: userId,
      amount: amount,
      idempotencyKey: bookingId  // Prevent double-charging
    });
    
    if (paymentResult.success) {
      // Update booking status
      await db.query(
        `UPDATE bookings SET payment_status = 'PAID', status = 'CONFIRMED'
         WHERE id = $1`,
        [bookingId]
      );
      
      return { status: 'completed', paymentId: paymentResult.id };
    } else {
      throw new Error(`Payment declined: ${paymentResult.error}`);
    }
  } catch (err) {
    job.progress(0);  // Reset progress
    throw err;  // Re-queue with exponential backoff
  }
});

// Error handling
paymentQueue.on('failed', async (job, err) => {
  console.error(`Payment job ${job.id} failed:`, err.message);
  
  // After max retries, mark booking as failed
  if (job.attemptsMade >= job.opts.attempts) {
    await db.query(
      `UPDATE bookings SET status = 'FAILED' WHERE id = $1`,
      [job.data.bookingId]
    );
    
    // Release seats
    await releaseSeats(job.data.bookingId);
  }
});
```

---

## 6. Performance Optimization Techniques

### 6.1 Connection Pooling

```javascript
// PgBouncer (PostgreSQL connection pooler)
// Reduces connection overhead for high concurrency

const pool = new Pool({
  host: 'pgbouncer.internal',  // PgBouncer, not direct DB
  port: 6432,
  max: 20,  // Max connections per process
  min: 5,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});
```

### 6.2 Query Optimization

```sql
-- Indexes for hot paths
CREATE INDEX idx_booking_status ON bookings(status) 
  WHERE status = 'PENDING';  -- Partial index for expiry check

CREATE INDEX idx_seat_availability ON seat_inventory(show_id, status)
  WHERE status = 'AVAILABLE';  -- For fast availability checks

CREATE INDEX idx_booking_user_created ON bookings(user_id, created_at DESC);

-- Query plan analysis
EXPLAIN ANALYZE
SELECT COUNT(*) FROM bookings 
WHERE status = 'PENDING' AND expires_at < NOW();
```

### 6.3 Denormalization & Materialized Views

```sql
-- Materialized view for seat availability (updated every 1 min)
CREATE MATERIALIZED VIEW show_availability AS
SELECT 
  show_id,
  COUNT(*) as total_seats,
  COUNT(CASE WHEN status = 'AVAILABLE' THEN 1 END) as available_seats,
  COUNT(CASE WHEN status = 'BOOKED' THEN 1 END) as booked_seats
FROM seat_inventory
GROUP BY show_id;

CREATE INDEX idx_show_availability_show_id ON show_availability(show_id);

-- Refresh on schedule
SELECT pg_sleep(60);  -- Refresh every minute
REFRESH MATERIALIZED VIEW CONCURRENTLY show_availability;
```

---

## 7. Monitoring, Logging & Observability

### 7.1 Key Metrics

```
Latency:
  - Seat reservation time: p50, p95, p99
  - Booking creation time
  - Payment processing time
  
Throughput:
  - Bookings per second (TPS)
  - Seat reservations per second
  - API requests per second
  
Reliability:
  - Booking success rate
  - Payment success rate
  - Database connection pool utilization
  - Cache hit rate
  
Business:
  - Revenue per second
  - Booking cancellation rate
  - Seat fill rate per show
```

### 7.2 Distributed Tracing

```javascript
// OpenTelemetry + Jaeger
import { trace, context } from '@opentelemetry/api';

const tracer = trace.getTracer('booking-service');

async function bookSeats(userId, showId, seatIds) {
  const span = tracer.startSpan('bookSeats');
  
  return context.with(trace.setSpan(context.active(), span), async () => {
    try {
      const childSpan = tracer.startSpan('reserveSeats', { parent: span });
      const reservation = await reserveSeats(userId, showId, seatIds);
      childSpan.end();
      
      // More operations...
      
      span.setStatus({ code: SpanStatusCode.OK });
      return reservation;
    } catch (err) {
      span.setStatus({ 
        code: SpanStatusCode.ERROR, 
        message: err.message 
      });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

### 7.3 Alerting Rules

```yaml
# Prometheus alerting rules
- alert: HighBookingFailureRate
  expr: rate(bookings_failed[5m]) / rate(bookings_total[5m]) > 0.05
  for: 5m
  annotations:
    summary: "Booking failure rate > 5%"

- alert: DatabaseReplicationLag
  expr: pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) > 1000000
  for: 1m
  annotations:
    summary: "Replication lag > 1MB"

- alert: CacheHitRateLow
  expr: redis_keyspace_hits_total / (redis_keyspace_hits_total + redis_keyspace_misses_total) < 0.8
  for: 10m
  annotations:
    summary: "Redis cache hit rate < 80%"
```

---

## 8. Deployment & Infrastructure

### 8.1 Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: booking-api
spec:
  replicas: 20  # Auto-scale based on CPU/memory
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 5
      maxUnavailable: 2
  template:
    spec:
      containers:
      - name: api
        image: booking-api:v1.2.3
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
        env:
        - name: DB_SHARD_COUNT
          value: "4"
        - name: REDIS_CLUSTER_NODES
          value: "redis-0.redis:6379,redis-1.redis:6379"
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: booking-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: booking-api
  minReplicas: 10
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 8.2 Disaster Recovery

**Backup & Recovery:**
- Continuous WAL archiving to S3
- Daily snapshots
- RTO: < 5 minutes
- RPO: < 1 minute

**Failover Strategy:**
```
Primary datacenter (primary DB, API servers, cache)
     ↓ (async replication, WAL streaming)
Secondary datacenter (standby DB, warm cache)

On primary failure:
  1. Health checks detect outage (30s timeout)
  2. DNS failover → secondary datacenter
  3. Promote standby DB to primary
  4. Sync queues, restart workers
  5. Restore service (< 5 minutes)
```

---

## 9. Scalability Targets & Metrics

| Metric | Target | Current |
|--------|--------|---------|
| **Throughput (Bookings/sec)** | 100,000+ | ~10 (prototype) |
| **Concurrent Users** | 1,000,000+ | ~100 (prototype) |
| **Latency (p99)** | < 500ms | ~200ms |
| **Availability** | 99.99% (four 9s) | Not applicable |
| **Database size** | 10+ TB (sharded) | ~MB (prototype) |
| **Cache hit rate** | > 85% | N/A |

---

## 10. Cost Optimization

### 10.1 Infrastructure Costs
- **Compute:** K8s auto-scaling reduces idle capacity
- **Database:** Sharding spreads load, reduces per-shard cost
- **Storage:** Object storage (S3) for WAL archives, cheaper than EBS
- **Cache:** Redis cluster vs single instance (higher availability, modest cost increase)

### 10.2 Operational Efficiency
- **CDN:** CloudFront for static assets, show images
- **Compression:** gzip/brotli for API responses
- **Rate limiting:** Prevent abuse, reduce wasted compute
- **Batch operations:** Coalesce multiple requests into single DB query

---

## Conclusion

This production architecture transforms the prototype from handling ~10 concurrent bookings to **100,000+ bookings per second** while maintaining ACID guarantees and < 500ms latency at p99. Key pillars:

1. **Sharded PostgreSQL** for horizontal write scaling
2. **Optimistic & pessimistic locking** for concurrency safety
3. **Redis caching** for read performance
4. **Message queues** for async task decoupling
5. **Kubernetes orchestration** for reliability & auto-scaling
6. **Observability** (tracing, metrics, alerts) for operational insights

The system gracefully handles flash sales, peak hours, and geographical distribution across multiple datacenters.

---

## References

- PostgreSQL: https://www.postgresql.org/docs/
- Redis: https://redis.io/documentation
- Kafka: https://kafka.apache.org/documentation/
- Kubernetes: https://kubernetes.io/docs/
- OpenTelemetry: https://opentelemetry.io/docs/
