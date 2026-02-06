# Story 7.4: Notification Anti-Spam & Rate Limiting

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want notification rate limiting to prevent spam,
So that critical alerts remain meaningful.

## Acceptance Criteria

**Given** multiple incidents occur rapidly
**When** notifications would exceed rate limit
**Then** messages are queued and sent at controlled rate (max 5/minute)

**Given** the same incident repeats
**When** duplicate detection runs
**Then** subsequent identical notifications are suppressed for 10 minutes

**Given** I receive a notification
**When** I read it
**Then** the message contains: timestamp, severity, summary, and optional action

**And** Notification history is logged for audit

## Tasks / Subtasks

- [ ] Design rate limiter architecture (AC: #1)
  - [ ] Create `internal/notifications/rate_limiter.go`
  - [ ] Define RateLimiter interface
  - [ ] Define RateLimiterConfig struct
  - [ ] Define rate limit rules (max 5 notifications/minute)
  - [ ] Define burst allowance (allow temporary bursts)
  - [ ] Support per-channel rate limits (Telegram separate from Email)
  - [ ] Support global rate limits (all channels combined)
  - [ ] Document rate limiting algorithm

- [ ] Implement token bucket rate limiter (AC: #1)
  - [ ] Create `internal/notifications/token_bucket.go`
  - [ ] Implement TokenBucketRateLimiter struct
  - [ ] Define bucket capacity (tokens available)
  - [ ] Define refill rate (tokens per second)
  - [ ] Implement TryAcquire(tokens) method
  - [ ] Implement Wait(ctx, tokens) method with timeout
  - [ ] Use atomic operations for thread-safety
  - [ ] Add metrics (tokens consumed, requests blocked)
  - [ ] Log rate limit hits

- [ ] Implement notification queue (AC: #1)
  - [ ] Create `internal/notifications/queue.go`
  - [ ] Define NotificationQueue struct
  - [ ] Use buffered channel for queue (capacity 100)
  - [ ] Implement Enqueue(notification) method
  - [ ] Implement Dequeue() method (blocking)
  - [ ] Implement worker goroutine for queue processing
  - [ ] Handle queue full scenario (drop oldest or reject new)
  - [ ] Persist queue state on shutdown (optional)
  - [ ] Log queue operations

- [ ] Design duplicate detection system (AC: #2)
  - [ ] Create `internal/notifications/deduplicator.go`
  - [ ] Define Deduplicator interface
  - [ ] Define deduplication key generation (hash of content)
  - [ ] Define suppression window (10 minutes default)
  - [ ] Support configurable suppression duration
  - [ ] Use in-memory cache for recent notifications
  - [ ] Implement cache eviction (LRU or TTL-based)
  - [ ] Document deduplication strategy

- [ ] Implement deduplicator with TTL cache (AC: #2)
  - [ ] Implement TTLDeduplicator struct
  - [ ] Use sync.Map for thread-safe cache
  - [ ] Generate notification fingerprint (hash content)
  - [ ] Store fingerprint with expiration timestamp
  - [ ] Implement IsDuplicate(notification) method
  - [ ] Implement background cleanup goroutine
  - [ ] Add metrics (duplicates detected, cache size)
  - [ ] Log duplicate detections

- [ ] Design notification priority system (AC: #3)
  - [ ] Define NotificationPriority enum (CRITICAL, HIGH, NORMAL, LOW)
  - [ ] CRITICAL: Always send immediately (bypass rate limit)
  - [ ] HIGH: Prefer sending, queue if rate limited
  - [ ] NORMAL: Queue and send when rate allows
  - [ ] LOW: Queue with low priority, may be dropped
  - [ ] Priority-based queue ordering
  - [ ] Document priority guidelines
  - [ ] Add priority field to Notification struct

- [ ] Implement priority queue (AC: #3)
  - [ ] Create `internal/notifications/priority_queue.go`
  - [ ] Use heap data structure (container/heap)
  - [ ] Define PriorityQueue struct
  - [ ] Implement Push(notification) with priority
  - [ ] Implement Pop() returns highest priority
  - [ ] Thread-safe operations (mutex protection)
  - [ ] Handle same-priority items (FIFO within priority)
  - [ ] Log priority queue operations

- [ ] Implement notification metadata (AC: #3)
  - [ ] Add timestamp field (ISO 8601)
  - [ ] Add severity field (CRITICAL, WARNING, INFO)
  - [ ] Add summary field (concise message)
  - [ ] Add action field (optional, suggested user action)
  - [ ] Add context field (additional details as JSON)
  - [ ] Add notification_id field (unique identifier)
  - [ ] Add retry_count field (for failed sends)
  - [ ] Document metadata structure

- [ ] Integrate rate limiter with notification service (AC: #1)
  - [ ] Update NotificationService to use RateLimiter
  - [ ] Check rate limit before sending notification
  - [ ] Queue notification if rate limit exceeded
  - [ ] Process queue with rate limit compliance
  - [ ] Handle CRITICAL priority (bypass rate limit)
  - [ ] Log rate limiting decisions
  - [ ] Add metrics (sent, queued, dropped)
  - [ ] Ensure graceful degradation

- [ ] Integrate deduplicator with notification service (AC: #2)
  - [ ] Update NotificationService to use Deduplicator
  - [ ] Check for duplicates before queueing
  - [ ] Suppress duplicate notifications within window
  - [ ] Log suppressed duplicates
  - [ ] Add counter to notification (e.g., "x3" for third occurrence)
  - [ ] Send aggregated summary for repeated events
  - [ ] Document deduplication behavior
  - [ ] Support manual override (force send)

- [ ] Implement notification formatting (AC: #3)
  - [ ] Create `internal/notifications/formatter.go`
  - [ ] Format timestamp (RFC3339 or human-readable)
  - [ ] Format severity with emoji indicators
  - [ ] Format summary (clear and concise)
  - [ ] Format action (if present, actionable instructions)
  - [ ] Format context (structured details)
  - [ ] Support different formats per channel (Telegram vs Email)
  - [ ] Ensure message length limits (Telegram 4096 chars)
  - [ ] Document formatting rules

- [ ] Implement notification history logging (AC: #4)
  - [ ] Create notification_history table in database
  - [ ] Schema: notification_id, timestamp, channel, priority, message, status, sent_at
  - [ ] Persist all notifications (sent, queued, suppressed, failed)
  - [ ] Index by timestamp for efficient queries
  - [ ] Support filtering (by channel, priority, status)
  - [ ] Implement retention policy (30 days default)
  - [ ] Background cleanup job for old records
  - [ ] Log history persistence operations

- [ ] Create database migration for notification history (AC: #4)
  - [ ] Create migrations/007_notification_history.up.sql
  - [ ] Create notification_history table
  - [ ] Add indexes (timestamp, channel, status)
  - [ ] Add foreign keys if applicable
  - [ ] Create migrations/007_notification_history.down.sql
  - [ ] Test migration up/down
  - [ ] Document schema design
  - [ ] Ensure PostgreSQL compatibility

- [ ] Implement notification history queries (AC: #4)
  - [ ] Create `internal/storage/queries/notification_queries.sql`
  - [ ] Query: GetNotificationHistory (with filters)
  - [ ] Query: GetNotificationStats (sent/queued/failed counts)
  - [ ] Query: GetRecentNotifications (last N notifications)
  - [ ] Query: GetNotificationsByChannel
  - [ ] Query: GetSuppressedNotifications
  - [ ] Generate type-safe code with sqlc
  - [ ] Add appropriate indexes
  - [ ] Document query usage

- [ ] Implement notification retry logic
  - [ ] Retry failed notifications with exponential backoff
  - [ ] Max retry attempts: 3
  - [ ] Backoff: 1s → 3s → 9s
  - [ ] Mark as permanently failed after max retries
  - [ ] Log retry attempts
  - [ ] Update notification history with retry status
  - [ ] Support manual retry via CLI
  - [ ] Document retry behavior

- [ ] Implement rate limit configuration (AC: #1)
  - [ ] Add rate_limit section to config.yaml
  - [ ] Config: max_notifications_per_minute (default: 5)
  - [ ] Config: burst_size (default: 10)
  - [ ] Config: queue_capacity (default: 100)
  - [ ] Config: deduplication_window_seconds (default: 600)
  - [ ] Config: enable_deduplication (default: true)
  - [ ] Validate configuration at startup
  - [ ] Support runtime config reload (SIGHUP)
  - [ ] Document configuration options

- [ ] Implement rate limiter metrics
  - [ ] Metric: notifications_sent_total (counter)
  - [ ] Metric: notifications_queued_total (counter)
  - [ ] Metric: notifications_dropped_total (counter)
  - [ ] Metric: notifications_deduplicated_total (counter)
  - [ ] Metric: notification_queue_size (gauge)
  - [ ] Metric: rate_limit_hits_total (counter)
  - [ ] Expose metrics via Prometheus endpoint
  - [ ] Log metrics periodically

- [ ] Implement notification aggregation (AC: #2)
  - [ ] Group similar notifications within time window
  - [ ] Send aggregated summary instead of multiple messages
  - [ ] Example: "5 API timeout errors in last 5 minutes"
  - [ ] Configure aggregation window (default: 5 minutes)
  - [ ] Configure aggregation threshold (default: 3 occurrences)
  - [ ] Preserve first and last occurrence details
  - [ ] Log aggregation operations
  - [ ] Document aggregation behavior

- [ ] Create rate limiter unit tests
  - [ ] Test TokenBucketRateLimiter initialization
  - [ ] Test TryAcquire with available tokens
  - [ ] Test TryAcquire with insufficient tokens
  - [ ] Test Wait with timeout
  - [ ] Test concurrent access (goroutine safety)
  - [ ] Test token refill rate
  - [ ] Test burst allowance
  - [ ] Test rate limit metrics

- [ ] Create deduplicator unit tests
  - [ ] Test deduplicator initialization
  - [ ] Test duplicate detection
  - [ ] Test suppression window
  - [ ] Test cache eviction
  - [ ] Test fingerprint generation
  - [ ] Test concurrent access
  - [ ] Test duplicate metrics
  - [ ] Test edge cases (empty notification)

- [ ] Create priority queue unit tests
  - [ ] Test priority queue initialization
  - [ ] Test Push/Pop operations
  - [ ] Test priority ordering (CRITICAL > HIGH > NORMAL > LOW)
  - [ ] Test FIFO within same priority
  - [ ] Test empty queue handling
  - [ ] Test concurrent access
  - [ ] Test heap invariants
  - [ ] Test large queue (stress test)

- [ ] Create notification queue unit tests
  - [ ] Test queue initialization
  - [ ] Test Enqueue/Dequeue operations
  - [ ] Test queue capacity handling
  - [ ] Test queue full scenarios
  - [ ] Test worker goroutine processing
  - [ ] Test graceful shutdown
  - [ ] Test concurrent access
  - [ ] Test queue metrics

- [ ] Create notification service integration tests
  - [ ] Test notification with rate limiting
  - [ ] Test notification queuing
  - [ ] Test duplicate suppression
  - [ ] Test priority handling
  - [ ] Test rate limit bypass (CRITICAL priority)
  - [ ] Test notification retry
  - [ ] Test notification history persistence
  - [ ] Test graceful degradation

- [ ] Create integration tests for notification flow
  - [ ] Test full notification flow (send → rate limit → queue → send)
  - [ ] Test burst scenario (many notifications at once)
  - [ ] Test duplicate detection in real scenario
  - [ ] Test priority queue behavior
  - [ ] Test notification aggregation
  - [ ] Test notification history queries
  - [ ] Test rate limiter reload on config change
  - [ ] Test concurrent notifications

- [ ] Implement CLI commands for notification management
  - [ ] Command: botctl notifications history
  - [ ] List recent notifications with filters
  - [ ] Command: botctl notifications stats
  - [ ] Display notification statistics
  - [ ] Command: botctl notifications test
  - [ ] Send test notification
  - [ ] Command: botctl notifications retry <id>
  - [ ] Retry failed notification
  - [ ] Format output for readability

- [ ] Implement dashboard API for notifications
  - [ ] Endpoint: GET /notifications/recent
  - [ ] Return last N notifications
  - [ ] Endpoint: GET /notifications/stats
  - [ ] Return notification statistics
  - [ ] Endpoint: POST /notifications/test
  - [ ] Send test notification
  - [ ] Include rate limit status in responses
  - [ ] Add authentication check

- [ ] Implement notification alerting thresholds
  - [ ] Alert if queue size exceeds threshold (e.g., >80% full)
  - [ ] Alert if rate limit frequently hit (e.g., >10 times/hour)
  - [ ] Alert if many duplicates detected (e.g., >50% suppressed)
  - [ ] Alert if notification failures exceed threshold (e.g., >5/hour)
  - [ ] Configure thresholds in config file
  - [ ] Send meta-notification for alerting issues
  - [ ] Log threshold breaches

- [ ] Document notification anti-spam system
  - [ ] Document rate limiting algorithm
  - [ ] Document deduplication strategy
  - [ ] Document priority system
  - [ ] Document configuration options
  - [ ] Provide troubleshooting guide
  - [ ] Document notification format
  - [ ] Create operator runbook
  - [ ] Document metrics and monitoring

- [ ] Create manual testing scenarios
  - [ ] Test rapid notification sending
  - [ ] Verify rate limiting behavior
  - [ ] Test duplicate detection
  - [ ] Test priority override
  - [ ] Test notification aggregation
  - [ ] Test notification history
  - [ ] Test graceful degradation
  - [ ] Document testing results

- [ ] Update dashboard to display notification status
  - [ ] Show recent notifications (last 10)
  - [ ] Show notification queue size
  - [ ] Show rate limit status
  - [ ] Show suppressed duplicates count
  - [ ] Show notification statistics
  - [ ] Add visual indicators (icons, colors)
  - [ ] Support filtering by severity
  - [ ] Real-time updates (optional)

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements notification anti-spam and rate limiting:
- **FR49:** Limitation notifications critiques uniquement (pas de spam)
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux
- **FR46:** Notification Telegram crash service
- **FR47:** Notification Telegram SAFE MODE
- **FR48:** Notification Telegram incident critique

See: `_bmad-output/planning-artifacts/epics.md` lines 1737-1760 for Epic 7 Story 7.4 details.

### Rate Limiter Architecture

**Token Bucket Rate Limiter:**

```go
// internal/notifications/rate_limiter.go
package notifications

import (
	"context"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// RateLimiter defines the interface for rate limiting.
type RateLimiter interface {
	// TryAcquire attempts to acquire a token.
	// Returns true if successful, false if rate limit exceeded.
	TryAcquire() bool

	// Wait waits until a token is available or context is cancelled.
	Wait(ctx context.Context) error

	// Reset resets the rate limiter state.
	Reset()

	// Stats returns current rate limiter statistics.
	Stats() RateLimiterStats
}

// RateLimiterConfig configures rate limiting behavior.
type RateLimiterConfig struct {
	MaxNotificationsPerMinute int           `yaml:"max_notifications_per_minute"`
	BurstSize                 int           `yaml:"burst_size"`
	RefillInterval            time.Duration `yaml:"refill_interval"`
}

// DefaultRateLimiterConfig returns default rate limiter configuration.
func DefaultRateLimiterConfig() RateLimiterConfig {
	return RateLimiterConfig{
		MaxNotificationsPerMinute: 5,
		BurstSize:                 10,
		RefillInterval:            time.Minute,
	}
}

// RateLimiterStats contains rate limiter statistics.
type RateLimiterStats struct {
	TokensAvailable   int       `json:"tokens_available"`
	TokensConsumed    int64     `json:"tokens_consumed"`
	RequestsBlocked   int64     `json:"requests_blocked"`
	LastRefillTime    time.Time `json:"last_refill_time"`
	RefillRate        float64   `json:"refill_rate"`
}
```

### Token Bucket Implementation

**Thread-safe token bucket:**

```go
// internal/notifications/token_bucket.go
package notifications

import (
	"context"
	"fmt"
	"sync"
	"sync/atomic"
	"time"

	"github.com/rs/zerolog/log"
)

// TokenBucketRateLimiter implements rate limiting using token bucket algorithm.
type TokenBucketRateLimiter struct {
	// Configuration
	capacity       int           // Max tokens in bucket
	refillRate     float64       // Tokens per second
	refillInterval time.Duration // How often to refill

	// State (atomic for thread-safety)
	tokens         int64     // Current tokens available (atomic)
	tokensConsumed int64     // Total tokens consumed (atomic)
	requestsBlocked int64    // Total requests blocked (atomic)
	lastRefill     int64     // Unix nano timestamp of last refill (atomic)

	// Synchronization
	mu     sync.Mutex    // Protects state updates
	cond   *sync.Cond    // Condition variable for Wait()
	ticker *time.Ticker  // Refill ticker
	done   chan struct{} // Shutdown signal
}

// NewTokenBucketRateLimiter creates a new token bucket rate limiter.
func NewTokenBucketRateLimiter(config RateLimiterConfig) *TokenBucketRateLimiter {
	// Calculate refill rate (tokens per second)
	refillRate := float64(config.MaxNotificationsPerMinute) / 60.0

	limiter := &TokenBucketRateLimiter{
		capacity:       config.BurstSize,
		refillRate:     refillRate,
		refillInterval: time.Second,
		done:           make(chan struct{}),
	}

	// Initialize tokens to full capacity
	atomic.StoreInt64(&limiter.tokens, int64(config.BurstSize))
	atomic.StoreInt64(&limiter.lastRefill, time.Now().UnixNano())

	// Create condition variable
	limiter.cond = sync.NewCond(&limiter.mu)

	// Start refill goroutine
	limiter.ticker = time.NewTicker(limiter.refillInterval)
	go limiter.refillLoop()

	log.Info().
		Int("capacity", limiter.capacity).
		Float64("refill_rate", limiter.refillRate).
		Msg("token bucket rate limiter initialized")

	return limiter
}

// TryAcquire attempts to acquire a token immediately.
func (l *TokenBucketRateLimiter) TryAcquire() bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	tokens := atomic.LoadInt64(&l.tokens)
	if tokens > 0 {
		// Token available - consume it
		atomic.AddInt64(&l.tokens, -1)
		atomic.AddInt64(&l.tokensConsumed, 1)

		log.Debug().
			Int64("tokens_remaining", tokens-1).
			Msg("token acquired")

		return true
	}

	// No tokens available - rate limit hit
	atomic.AddInt64(&l.requestsBlocked, 1)

	log.Warn().
		Int64("requests_blocked", atomic.LoadInt64(&l.requestsBlocked)).
		Msg("rate limit hit - no tokens available")

	return false
}

// Wait waits until a token is available or context is cancelled.
func (l *TokenBucketRateLimiter) Wait(ctx context.Context) error {
	l.mu.Lock()
	defer l.mu.Unlock()

	for {
		// Check if token available
		tokens := atomic.LoadInt64(&l.tokens)
		if tokens > 0 {
			atomic.AddInt64(&l.tokens, -1)
			atomic.AddInt64(&l.tokensConsumed, 1)
			return nil
		}

		// Check context cancellation
		select {
		case <-ctx.Done():
			return ctx.Err()
		default:
		}

		// Wait for refill
		l.cond.Wait()
	}
}

// refillLoop periodically refills tokens.
func (l *TokenBucketRateLimiter) refillLoop() {
	for {
		select {
		case <-l.ticker.C:
			l.refill()
		case <-l.done:
			l.ticker.Stop()
			return
		}
	}
}

// refill adds tokens to the bucket based on refill rate.
func (l *TokenBucketRateLimiter) refill() {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	lastRefillNano := atomic.LoadInt64(&l.lastRefill)
	lastRefill := time.Unix(0, lastRefillNano)

	// Calculate tokens to add based on elapsed time
	elapsed := now.Sub(lastRefill).Seconds()
	tokensToAdd := int64(elapsed * l.refillRate)

	if tokensToAdd > 0 {
		currentTokens := atomic.LoadInt64(&l.tokens)
		newTokens := currentTokens + tokensToAdd

		// Cap at capacity
		if newTokens > int64(l.capacity) {
			newTokens = int64(l.capacity)
		}

		atomic.StoreInt64(&l.tokens, newTokens)
		atomic.StoreInt64(&l.lastRefill, now.UnixNano())

		log.Debug().
			Int64("tokens_added", tokensToAdd).
			Int64("tokens_available", newTokens).
			Msg("tokens refilled")

		// Signal waiting goroutines
		l.cond.Broadcast()
	}
}

// Reset resets the rate limiter state.
func (l *TokenBucketRateLimiter) Reset() {
	l.mu.Lock()
	defer l.mu.Unlock()

	atomic.StoreInt64(&l.tokens, int64(l.capacity))
	atomic.StoreInt64(&l.tokensConsumed, 0)
	atomic.StoreInt64(&l.requestsBlocked, 0)
	atomic.StoreInt64(&l.lastRefill, time.Now().UnixNano())

	log.Info().Msg("rate limiter reset")
}

// Stats returns current rate limiter statistics.
func (l *TokenBucketRateLimiter) Stats() RateLimiterStats {
	lastRefillNano := atomic.LoadInt64(&l.lastRefill)

	return RateLimiterStats{
		TokensAvailable:  int(atomic.LoadInt64(&l.tokens)),
		TokensConsumed:   atomic.LoadInt64(&l.tokensConsumed),
		RequestsBlocked:  atomic.LoadInt64(&l.requestsBlocked),
		LastRefillTime:   time.Unix(0, lastRefillNano),
		RefillRate:       l.refillRate,
	}
}

// Close stops the rate limiter and releases resources.
func (l *TokenBucketRateLimiter) Close() error {
	close(l.done)
	l.cond.Broadcast() // Wake up any waiting goroutines
	return nil
}
```

### Deduplicator Implementation

**TTL-based duplicate detection:**

```go
// internal/notifications/deduplicator.go
package notifications

import (
	"crypto/sha256"
	"encoding/hex"
	"fmt"
	"sync"
	"sync/atomic"
	"time"

	"github.com/rs/zerolog/log"
)

// Deduplicator detects and suppresses duplicate notifications.
type Deduplicator interface {
	// IsDuplicate checks if a notification is a duplicate.
	IsDuplicate(notification *Notification) bool

	// MarkSeen marks a notification as seen.
	MarkSeen(notification *Notification)

	// Reset clears the deduplication cache.
	Reset()

	// Stats returns deduplication statistics.
	Stats() DeduplicatorStats
}

// DeduplicatorConfig configures deduplication behavior.
type DeduplicatorConfig struct {
	Enabled            bool          `yaml:"enabled"`
	SuppressionWindow  time.Duration `yaml:"suppression_window"`
	CleanupInterval    time.Duration `yaml:"cleanup_interval"`
}

// DefaultDeduplicatorConfig returns default configuration.
func DefaultDeduplicatorConfig() DeduplicatorConfig {
	return DeduplicatorConfig{
		Enabled:            true,
		SuppressionWindow:  10 * time.Minute,
		CleanupInterval:    1 * time.Minute,
	}
}

// DeduplicatorStats contains deduplication statistics.
type DeduplicatorStats struct {
	DuplicatesDetected int64     `json:"duplicates_detected"`
	CacheSize          int       `json:"cache_size"`
	LastCleanup        time.Time `json:"last_cleanup"`
}

// TTLDeduplicator implements deduplication with TTL-based cache.
type TTLDeduplicator struct {
	config DeduplicatorConfig

	// Cache: fingerprint -> expiration timestamp
	cache sync.Map

	// Statistics
	duplicatesDetected int64

	// Cleanup
	ticker *time.Ticker
	done   chan struct{}
}

// cacheEntry represents an entry in the deduplication cache.
type cacheEntry struct {
	fingerprint string
	expiresAt   time.Time
	count       int // Number of times seen
}

// NewTTLDeduplicator creates a new TTL-based deduplicator.
func NewTTLDeduplicator(config DeduplicatorConfig) *TTLDeduplicator {
	dedup := &TTLDeduplicator{
		config: config,
		done:   make(chan struct{}),
	}

	// Start cleanup goroutine
	dedup.ticker = time.NewTicker(config.CleanupInterval)
	go dedup.cleanupLoop()

	log.Info().
		Dur("suppression_window", config.SuppressionWindow).
		Msg("TTL deduplicator initialized")

	return dedup
}

// IsDuplicate checks if a notification is a duplicate within the suppression window.
func (d *TTLDeduplicator) IsDuplicate(notification *Notification) bool {
	if !d.config.Enabled {
		return false
	}

	fingerprint := d.generateFingerprint(notification)

	// Check if fingerprint exists in cache
	if entry, ok := d.cache.Load(fingerprint); ok {
		cached := entry.(*cacheEntry)

		// Check if entry is still valid
		if time.Now().Before(cached.expiresAt) {
			// Duplicate detected
			atomic.AddInt64(&d.duplicatesDetected, 1)
			cached.count++

			log.Debug().
				Str("fingerprint", fingerprint[:16]+"...").
				Int("count", cached.count).
				Msg("duplicate notification suppressed")

			return true
		}

		// Entry expired - remove it
		d.cache.Delete(fingerprint)
	}

	return false
}

// MarkSeen marks a notification as seen.
func (d *TTLDeduplicator) MarkSeen(notification *Notification) {
	if !d.config.Enabled {
		return
	}

	fingerprint := d.generateFingerprint(notification)
	expiresAt := time.Now().Add(d.config.SuppressionWindow)

	entry := &cacheEntry{
		fingerprint: fingerprint,
		expiresAt:   expiresAt,
		count:       1,
	}

	d.cache.Store(fingerprint, entry)

	log.Debug().
		Str("fingerprint", fingerprint[:16]+"...").
		Time("expires_at", expiresAt).
		Msg("notification marked as seen")
}

// generateFingerprint generates a unique fingerprint for a notification.
func (d *TTLDeduplicator) generateFingerprint(notification *Notification) string {
	// Create fingerprint from notification content
	// Include: channel, severity, summary (exclude timestamp)
	content := fmt.Sprintf("%s:%s:%s",
		notification.Channel,
		notification.Severity,
		notification.Summary,
	)

	hash := sha256.Sum256([]byte(content))
	return hex.EncodeToString(hash[:])
}

// cleanupLoop periodically removes expired cache entries.
func (d *TTLDeduplicator) cleanupLoop() {
	for {
		select {
		case <-d.ticker.C:
			d.cleanup()
		case <-d.done:
			d.ticker.Stop()
			return
		}
	}
}

// cleanup removes expired cache entries.
func (d *TTLDeduplicator) cleanup() {
	now := time.Now()
	removedCount := 0

	d.cache.Range(func(key, value interface{}) bool {
		entry := value.(*cacheEntry)
		if now.After(entry.expiresAt) {
			d.cache.Delete(key)
			removedCount++
		}
		return true
	})

	if removedCount > 0 {
		log.Debug().
			Int("removed_count", removedCount).
			Msg("deduplicator cache cleaned")
	}
}

// Reset clears the deduplication cache.
func (d *TTLDeduplicator) Reset() {
	d.cache.Range(func(key, value interface{}) bool {
		d.cache.Delete(key)
		return true
	})

	atomic.StoreInt64(&d.duplicatesDetected, 0)

	log.Info().Msg("deduplicator reset")
}

// Stats returns deduplication statistics.
func (d *TTLDeduplicator) Stats() DeduplicatorStats {
	cacheSize := 0
	d.cache.Range(func(key, value interface{}) bool {
		cacheSize++
		return true
	})

	return DeduplicatorStats{
		DuplicatesDetected: atomic.LoadInt64(&d.duplicatesDetected),
		CacheSize:          cacheSize,
		LastCleanup:        time.Now(),
	}
}

// Close stops the deduplicator and releases resources.
func (d *TTLDeduplicator) Close() error {
	close(d.done)
	return nil
}
```

### Priority Queue Implementation

**Heap-based priority queue:**

```go
// internal/notifications/priority_queue.go
package notifications

import (
	"container/heap"
	"sync"

	"github.com/rs/zerolog/log"
)

// NotificationPriority defines notification priority levels.
type NotificationPriority int

const (
	PriorityLow      NotificationPriority = 0
	PriorityNormal   NotificationPriority = 1
	PriorityHigh     NotificationPriority = 2
	PriorityCritical NotificationPriority = 3
)

// String returns the string representation of priority.
func (p NotificationPriority) String() string {
	switch p {
	case PriorityLow:
		return "LOW"
	case PriorityNormal:
		return "NORMAL"
	case PriorityHigh:
		return "HIGH"
	case PriorityCritical:
		return "CRITICAL"
	default:
		return "UNKNOWN"
	}
}

// PriorityQueue is a thread-safe priority queue for notifications.
type PriorityQueue struct {
	mu    sync.Mutex
	items priorityQueueHeap
}

// priorityQueueItem wraps a notification with priority and sequence number.
type priorityQueueItem struct {
	notification *Notification
	priority     NotificationPriority
	sequence     int64 // For FIFO within same priority
	index        int   // Index in heap (for heap.Interface)
}

// priorityQueueHeap implements heap.Interface.
type priorityQueueHeap []*priorityQueueItem

// Len returns the number of items in the heap.
func (h priorityQueueHeap) Len() int {
	return len(h)
}

// Less compares two items.
// Higher priority comes first. Within same priority, lower sequence (earlier) comes first.
func (h priorityQueueHeap) Less(i, j int) bool {
	// Compare by priority first (higher priority = smaller Less value)
	if h[i].priority != h[j].priority {
		return h[i].priority > h[j].priority
	}
	// Same priority - compare by sequence (FIFO)
	return h[i].sequence < h[j].sequence
}

// Swap swaps two items in the heap.
func (h priorityQueueHeap) Swap(i, j int) {
	h[i], h[j] = h[j], h[i]
	h[i].index = i
	h[j].index = j
}

// Push adds an item to the heap.
func (h *priorityQueueHeap) Push(x interface{}) {
	n := len(*h)
	item := x.(*priorityQueueItem)
	item.index = n
	*h = append(*h, item)
}

// Pop removes and returns the highest priority item.
func (h *priorityQueueHeap) Pop() interface{} {
	old := *h
	n := len(old)
	item := old[n-1]
	old[n-1] = nil  // Avoid memory leak
	item.index = -1 // Mark as removed
	*h = old[0 : n-1]
	return item
}

// NewPriorityQueue creates a new priority queue.
func NewPriorityQueue() *PriorityQueue {
	pq := &PriorityQueue{
		items: make(priorityQueueHeap, 0),
	}
	heap.Init(&pq.items)

	log.Info().Msg("priority queue initialized")

	return pq
}

// Push adds a notification to the queue with priority.
func (pq *PriorityQueue) Push(notification *Notification, priority NotificationPriority) {
	pq.mu.Lock()
	defer pq.mu.Unlock()

	item := &priorityQueueItem{
		notification: notification,
		priority:     priority,
		sequence:     notification.Timestamp.UnixNano(), // Use timestamp as sequence
	}

	heap.Push(&pq.items, item)

	log.Debug().
		Str("notification_id", notification.NotificationID).
		Str("priority", priority.String()).
		Int("queue_size", pq.items.Len()).
		Msg("notification pushed to priority queue")
}

// Pop removes and returns the highest priority notification.
// Returns nil if queue is empty.
func (pq *PriorityQueue) Pop() *Notification {
	pq.mu.Lock()
	defer pq.mu.Unlock()

	if pq.items.Len() == 0 {
		return nil
	}

	item := heap.Pop(&pq.items).(*priorityQueueItem)

	log.Debug().
		Str("notification_id", item.notification.NotificationID).
		Str("priority", item.priority.String()).
		Int("queue_size", pq.items.Len()).
		Msg("notification popped from priority queue")

	return item.notification
}

// Len returns the number of items in the queue.
func (pq *PriorityQueue) Len() int {
	pq.mu.Lock()
	defer pq.mu.Unlock()

	return pq.items.Len()
}

// IsEmpty returns true if the queue is empty.
func (pq *PriorityQueue) IsEmpty() bool {
	return pq.Len() == 0
}

// Clear removes all items from the queue.
func (pq *PriorityQueue) Clear() {
	pq.mu.Lock()
	defer pq.mu.Unlock()

	pq.items = make(priorityQueueHeap, 0)
	heap.Init(&pq.items)

	log.Info().Msg("priority queue cleared")
}
```

### Notification Service Integration

**Integrate rate limiting and deduplication:**

```go
// internal/notifications/service_with_rate_limiting.go
package notifications

import (
	"context"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/storage"
)

// NotificationServiceWithRateLimiting wraps NotificationService with rate limiting and deduplication.
type NotificationServiceWithRateLimiting struct {
	service       *NotificationService
	rateLimiter   RateLimiter
	deduplicator  Deduplicator
	queue         *PriorityQueue
	store         storage.Store

	// Configuration
	queueCapacity int
	autoPause     bool

	// Worker control
	workerDone chan struct{}
}

// NewNotificationServiceWithRateLimiting creates a new service with rate limiting.
func NewNotificationServiceWithRateLimiting(
	service *NotificationService,
	rateLimiterConfig RateLimiterConfig,
	deduplicatorConfig DeduplicatorConfig,
	store storage.Store,
) *NotificationServiceWithRateLimiting {

	svc := &NotificationServiceWithRateLimiting{
		service:       service,
		rateLimiter:   NewTokenBucketRateLimiter(rateLimiterConfig),
		deduplicator:  NewTTLDeduplicator(deduplicatorConfig),
		queue:         NewPriorityQueue(),
		store:         store,
		queueCapacity: 100,
		autoPause:     true,
		workerDone:    make(chan struct{}),
	}

	// Start queue worker
	go svc.queueWorker()

	log.Info().Msg("notification service with rate limiting initialized")

	return svc
}

// Send sends a notification with rate limiting and deduplication.
func (s *NotificationServiceWithRateLimiting) Send(ctx context.Context, notification *Notification) error {
	// Generate notification ID if not present
	if notification.NotificationID == "" {
		notification.NotificationID = uuid.New().String()
	}

	// Add timestamp if not present
	if notification.Timestamp.IsZero() {
		notification.Timestamp = time.Now()
	}

	// Check for duplicates
	if s.deduplicator.IsDuplicate(notification) {
		log.Info().
			Str("notification_id", notification.NotificationID).
			Msg("duplicate notification suppressed")

		// Persist suppressed notification to history
		if err := s.persistHistory(ctx, notification, "SUPPRESSED"); err != nil {
			log.Error().Err(err).Msg("failed to persist suppressed notification history")
		}

		return nil
	}

	// Mark as seen for future deduplication
	s.deduplicator.MarkSeen(notification)

	// Determine priority
	priority := s.determinePriority(notification)

	// CRITICAL priority bypasses rate limiting
	if priority == PriorityCritical {
		log.Info().
			Str("notification_id", notification.NotificationID).
			Msg("sending CRITICAL notification immediately (bypass rate limit)")

		return s.sendImmediately(ctx, notification)
	}

	// Check rate limit
	if !s.rateLimiter.TryAcquire() {
		// Rate limit hit - queue notification
		log.Warn().
			Str("notification_id", notification.NotificationID).
			Str("priority", priority.String()).
			Msg("rate limit hit - queueing notification")

		// Check queue capacity
		if s.queue.Len() >= s.queueCapacity {
			log.Error().
				Int("queue_size", s.queue.Len()).
				Int("capacity", s.queueCapacity).
				Msg("notification queue full - dropping oldest notification")

			// Drop oldest (lowest priority) notification
			// For MVP, just log the error
			// Production: implement proper queue overflow handling
		}

		// Push to queue
		s.queue.Push(notification, priority)

		// Persist queued notification to history
		if err := s.persistHistory(ctx, notification, "QUEUED"); err != nil {
			log.Error().Err(err).Msg("failed to persist queued notification history")
		}

		return nil
	}

	// Rate limit OK - send immediately
	return s.sendImmediately(ctx, notification)
}

// sendImmediately sends a notification without rate limiting.
func (s *NotificationServiceWithRateLimiting) sendImmediately(ctx context.Context, notification *Notification) error {
	// Send via underlying service
	err := s.service.Send(ctx, notification)

	// Persist to history
	status := "SENT"
	if err != nil {
		status = "FAILED"
	}

	if histErr := s.persistHistory(ctx, notification, status); histErr != nil {
		log.Error().Err(histErr).Msg("failed to persist notification history")
	}

	if err != nil {
		log.Error().
			Err(err).
			Str("notification_id", notification.NotificationID).
			Msg("failed to send notification")

		return fmt.Errorf("sending notification: %w", err)
	}

	log.Info().
		Str("notification_id", notification.NotificationID).
		Str("channel", notification.Channel).
		Msg("notification sent successfully")

	return nil
}

// queueWorker processes queued notifications.
func (s *NotificationServiceWithRateLimiting) queueWorker() {
	ticker := time.NewTicker(1 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			s.processQueue()
		case <-s.workerDone:
			return
		}
	}
}

// processQueue processes queued notifications respecting rate limits.
func (s *NotificationServiceWithRateLimiting) processQueue() {
	ctx := context.Background()

	for {
		// Check if queue is empty
		if s.queue.IsEmpty() {
			return
		}

		// Try to acquire rate limit token
		if !s.rateLimiter.TryAcquire() {
			// Rate limit still hit - wait for next tick
			return
		}

		// Pop highest priority notification
		notification := s.queue.Pop()
		if notification == nil {
			return
		}

		// Send notification
		if err := s.sendImmediately(ctx, notification); err != nil {
			log.Error().
				Err(err).
				Str("notification_id", notification.NotificationID).
				Msg("failed to send queued notification")

			// Retry logic could be added here
			// For MVP, just log the error
		}
	}
}

// determinePriority determines notification priority based on severity.
func (s *NotificationServiceWithRateLimiting) determinePriority(notification *Notification) NotificationPriority {
	switch notification.Severity {
	case "CRITICAL":
		return PriorityCritical
	case "WARNING":
		return PriorityHigh
	case "INFO":
		return PriorityNormal
	default:
		return PriorityLow
	}
}

// persistHistory persists notification to history database.
func (s *NotificationServiceWithRateLimiting) persistHistory(ctx context.Context, notification *Notification, status string) error {
	return s.store.InsertNotificationHistory(ctx, storage.InsertNotificationHistoryParams{
		NotificationID: notification.NotificationID,
		Timestamp:      notification.Timestamp,
		Channel:        notification.Channel,
		Priority:       s.determinePriority(notification).String(),
		Severity:       notification.Severity,
		Summary:        notification.Summary,
		Message:        notification.Message,
		Status:         status,
		SentAt:         time.Now(),
	})
}

// Stats returns rate limiting and deduplication statistics.
func (s *NotificationServiceWithRateLimiting) Stats() map[string]interface{} {
	rateLimiterStats := s.rateLimiter.Stats()
	deduplicatorStats := s.deduplicator.Stats()

	return map[string]interface{}{
		"rate_limiter": rateLimiterStats,
		"deduplicator": deduplicatorStats,
		"queue_size":   s.queue.Len(),
	}
}

// Close stops the service and releases resources.
func (s *NotificationServiceWithRateLimiting) Close() error {
	close(s.workerDone)

	if limiter, ok := s.rateLimiter.(*TokenBucketRateLimiter); ok {
		limiter.Close()
	}

	if dedup, ok := s.deduplicator.(*TTLDeduplicator); ok {
		dedup.Close()
	}

	return nil
}
```

### Database Schema for Notification History

**Notification history table:**

```sql
-- migrations/007_notification_history.up.sql

-- Create notification_history table
CREATE TABLE IF NOT EXISTS notification_history (
    id SERIAL PRIMARY KEY,
    notification_id VARCHAR(36) NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    channel VARCHAR(50) NOT NULL,
    priority VARCHAR(20) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    summary TEXT NOT NULL,
    message TEXT NOT NULL,
    status VARCHAR(20) NOT NULL, -- SENT, QUEUED, SUPPRESSED, FAILED
    sent_at TIMESTAMP,
    retry_count INTEGER DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create indexes for efficient queries
CREATE INDEX IF NOT EXISTS idx_notification_history_timestamp
ON notification_history(timestamp DESC);

CREATE INDEX IF NOT EXISTS idx_notification_history_channel
ON notification_history(channel);

CREATE INDEX IF NOT EXISTS idx_notification_history_status
ON notification_history(status);

CREATE INDEX IF NOT EXISTS idx_notification_history_priority
ON notification_history(priority);

CREATE INDEX IF NOT EXISTS idx_notification_history_notification_id
ON notification_history(notification_id);

-- Create partial index for failed notifications
CREATE INDEX IF NOT EXISTS idx_notification_history_failed
ON notification_history(timestamp DESC)
WHERE status = 'FAILED';

-- Create partial index for suppressed notifications
CREATE INDEX IF NOT EXISTS idx_notification_history_suppressed
ON notification_history(timestamp DESC)
WHERE status = 'SUPPRESSED';

COMMENT ON TABLE notification_history IS 'Complete history of all notifications sent, queued, or suppressed';
COMMENT ON COLUMN notification_history.status IS 'SENT: successfully sent, QUEUED: waiting in queue, SUPPRESSED: duplicate suppressed, FAILED: send failed';
COMMENT ON COLUMN notification_history.retry_count IS 'Number of retry attempts for failed notifications';
```

```sql
-- migrations/007_notification_history.down.sql

-- Drop indexes
DROP INDEX IF EXISTS idx_notification_history_suppressed;
DROP INDEX IF EXISTS idx_notification_history_failed;
DROP INDEX IF EXISTS idx_notification_history_notification_id;
DROP INDEX IF EXISTS idx_notification_history_priority;
DROP INDEX IF EXISTS idx_notification_history_status;
DROP INDEX IF EXISTS idx_notification_history_channel;
DROP INDEX IF EXISTS idx_notification_history_timestamp;

-- Drop table
DROP TABLE IF EXISTS notification_history;
```

### Notification History Queries (sqlc)

**Type-safe notification queries:**

```sql
-- internal/storage/queries/notification_queries.sql

-- name: InsertNotificationHistory :exec
INSERT INTO notification_history (
    notification_id,
    timestamp,
    channel,
    priority,
    severity,
    summary,
    message,
    status,
    sent_at
) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9);

-- name: GetNotificationHistory :many
SELECT
    id,
    notification_id,
    timestamp,
    channel,
    priority,
    severity,
    summary,
    message,
    status,
    sent_at,
    retry_count,
    error_message
FROM notification_history
WHERE
    (@from_time::timestamp IS NULL OR timestamp >= @from_time)
    AND (@to_time::timestamp IS NULL OR timestamp <= @to_time)
    AND (@channel::text IS NULL OR channel = @channel)
    AND (@status::text IS NULL OR status = @status)
    AND (@priority::text IS NULL OR priority = @priority)
ORDER BY timestamp DESC
LIMIT $1;

-- name: GetRecentNotifications :many
SELECT
    notification_id,
    timestamp,
    channel,
    priority,
    severity,
    summary,
    status,
    sent_at
FROM notification_history
ORDER BY timestamp DESC
LIMIT $1;

-- name: GetNotificationsByChannel :many
SELECT
    notification_id,
    timestamp,
    severity,
    summary,
    status
FROM notification_history
WHERE channel = $1
    AND timestamp >= $2
ORDER BY timestamp DESC;

-- name: GetSuppressedNotifications :many
SELECT
    notification_id,
    timestamp,
    channel,
    severity,
    summary
FROM notification_history
WHERE status = 'SUPPRESSED'
    AND timestamp >= $1
ORDER BY timestamp DESC
LIMIT $2;

-- name: GetNotificationStats :one
SELECT
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE status = 'SENT') AS sent_count,
    COUNT(*) FILTER (WHERE status = 'QUEUED') AS queued_count,
    COUNT(*) FILTER (WHERE status = 'SUPPRESSED') AS suppressed_count,
    COUNT(*) FILTER (WHERE status = 'FAILED') AS failed_count,
    COUNT(DISTINCT channel) AS unique_channels
FROM notification_history
WHERE timestamp >= $1;

-- name: GetFailedNotifications :many
SELECT
    notification_id,
    timestamp,
    channel,
    severity,
    summary,
    retry_count,
    error_message
FROM notification_history
WHERE status = 'FAILED'
    AND timestamp >= $1
ORDER BY timestamp DESC
LIMIT $2;

-- name: UpdateNotificationRetry :exec
UPDATE notification_history
SET
    retry_count = retry_count + 1,
    error_message = $2
WHERE notification_id = $1;

-- name: CleanupOldNotifications :exec
DELETE FROM notification_history
WHERE timestamp < $1;
```

### Unit Tests

**Rate Limiter Tests:**

```go
// internal/notifications/token_bucket_test.go
package notifications

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestTokenBucketRateLimiter_TryAcquire(t *testing.T) {
	config := RateLimiterConfig{
		MaxNotificationsPerMinute: 60, // 1 per second
		BurstSize:                 5,
		RefillInterval:            time.Minute,
	}

	limiter := NewTokenBucketRateLimiter(config)
	defer limiter.Close()

	// Should be able to acquire up to burst size
	for i := 0; i < 5; i++ {
		ok := limiter.TryAcquire()
		assert.True(t, ok, "should acquire token %d", i+1)
	}

	// Next acquire should fail (no tokens left)
	ok := limiter.TryAcquire()
	assert.False(t, ok, "should not acquire token when bucket empty")
}

func TestTokenBucketRateLimiter_Refill(t *testing.T) {
	config := RateLimiterConfig{
		MaxNotificationsPerMinute: 60, // 1 per second
		BurstSize:                 2,
		RefillInterval:            time.Minute,
	}

	limiter := NewTokenBucketRateLimiter(config)
	defer limiter.Close()

	// Consume all tokens
	limiter.TryAcquire()
	limiter.TryAcquire()

	// Wait for refill (should get 1 token after 1 second)
	time.Sleep(1200 * time.Millisecond)

	// Should be able to acquire again
	ok := limiter.TryAcquire()
	assert.True(t, ok, "should acquire token after refill")
}

func TestTokenBucketRateLimiter_Wait(t *testing.T) {
	config := RateLimiterConfig{
		MaxNotificationsPerMinute: 60,
		BurstSize:                 1,
		RefillInterval:            time.Minute,
	}

	limiter := NewTokenBucketRateLimiter(config)
	defer limiter.Close()

	// Consume token
	limiter.TryAcquire()

	// Wait for token (should get one after refill)
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	err := limiter.Wait(ctx)
	assert.NoError(t, err, "should acquire token via Wait")
}

func TestTokenBucketRateLimiter_ConcurrentAccess(t *testing.T) {
	config := RateLimiterConfig{
		MaxNotificationsPerMinute: 60,
		BurstSize:                 10,
		RefillInterval:            time.Minute,
	}

	limiter := NewTokenBucketRateLimiter(config)
	defer limiter.Close()

	// Concurrent goroutines trying to acquire tokens
	const goroutines = 20
	acquired := make([]bool, goroutines)

	for i := 0; i < goroutines; i++ {
		i := i
		go func() {
			acquired[i] = limiter.TryAcquire()
		}()
	}

	time.Sleep(100 * time.Millisecond)

	// Count successful acquisitions
	successCount := 0
	for _, ok := range acquired {
		if ok {
			successCount++
		}
	}

	// Should acquire exactly burst size (10)
	assert.Equal(t, 10, successCount, "should acquire exactly burst size tokens")
}

func TestTokenBucketRateLimiter_Stats(t *testing.T) {
	config := RateLimiterConfig{
		MaxNotificationsPerMinute: 60,
		BurstSize:                 5,
		RefillInterval:            time.Minute,
	}

	limiter := NewTokenBucketRateLimiter(config)
	defer limiter.Close()

	// Acquire some tokens
	limiter.TryAcquire()
	limiter.TryAcquire()
	limiter.TryAcquire()

	stats := limiter.Stats()
	assert.Equal(t, 2, stats.TokensAvailable, "should have 2 tokens remaining")
	assert.Equal(t, int64(3), stats.TokensConsumed, "should have consumed 3 tokens")
}

func TestTokenBucketRateLimiter_Reset(t *testing.T) {
	config := RateLimiterConfig{
		MaxNotificationsPerMinute: 60,
		BurstSize:                 5,
		RefillInterval:            time.Minute,
	}

	limiter := NewTokenBucketRateLimiter(config)
	defer limiter.Close()

	// Consume all tokens
	for i := 0; i < 5; i++ {
		limiter.TryAcquire()
	}

	// Reset
	limiter.Reset()

	stats := limiter.Stats()
	assert.Equal(t, 5, stats.TokensAvailable, "should have full tokens after reset")
	assert.Equal(t, int64(0), stats.TokensConsumed, "should have zero consumed after reset")
}
```

**Deduplicator Tests:**

```go
// internal/notifications/deduplicator_test.go
package notifications

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestTTLDeduplicator_IsDuplicate(t *testing.T) {
	config := DeduplicatorConfig{
		Enabled:           true,
		SuppressionWindow: 10 * time.Minute,
		CleanupInterval:   1 * time.Minute,
	}

	dedup := NewTTLDeduplicator(config)
	defer dedup.Close()

	notification := &Notification{
		Channel:  "telegram",
		Severity: "CRITICAL",
		Summary:  "Test notification",
	}

	// First occurrence - not a duplicate
	isDup := dedup.IsDuplicate(notification)
	assert.False(t, isDup, "first occurrence should not be duplicate")

	// Mark as seen
	dedup.MarkSeen(notification)

	// Second occurrence - should be duplicate
	isDup = dedup.IsDuplicate(notification)
	assert.True(t, isDup, "second occurrence should be duplicate")
}

func TestTTLDeduplicator_SuppressionWindow(t *testing.T) {
	config := DeduplicatorConfig{
		Enabled:           true,
		SuppressionWindow: 100 * time.Millisecond, // Short window for testing
		CleanupInterval:   50 * time.Millisecond,
	}

	dedup := NewTTLDeduplicator(config)
	defer dedup.Close()

	notification := &Notification{
		Channel:  "telegram",
		Severity: "WARNING",
		Summary:  "Test notification",
	}

	// Mark as seen
	dedup.MarkSeen(notification)

	// Immediate check - should be duplicate
	isDup := dedup.IsDuplicate(notification)
	assert.True(t, isDup)

	// Wait for suppression window to expire
	time.Sleep(150 * time.Millisecond)

	// Should not be duplicate after expiration
	isDup = dedup.IsDuplicate(notification)
	assert.False(t, isDup, "should not be duplicate after suppression window expires")
}

func TestTTLDeduplicator_DifferentNotifications(t *testing.T) {
	config := DefaultDeduplicatorConfig()
	dedup := NewTTLDeduplicator(config)
	defer dedup.Close()

	notification1 := &Notification{
		Channel:  "telegram",
		Severity: "CRITICAL",
		Summary:  "Notification 1",
	}

	notification2 := &Notification{
		Channel:  "telegram",
		Severity: "CRITICAL",
		Summary:  "Notification 2",
	}

	// Mark first as seen
	dedup.MarkSeen(notification1)

	// Second notification should not be duplicate (different summary)
	isDup := dedup.IsDuplicate(notification2)
	assert.False(t, isDup, "different notification should not be duplicate")
}

func TestTTLDeduplicator_Stats(t *testing.T) {
	config := DefaultDeduplicatorConfig()
	dedup := NewTTLDeduplicator(config)
	defer dedup.Close()

	notification := &Notification{
		Channel:  "telegram",
		Severity: "INFO",
		Summary:  "Test notification",
	}

	dedup.MarkSeen(notification)
	dedup.IsDuplicate(notification)

	stats := dedup.Stats()
	assert.Equal(t, int64(1), stats.DuplicatesDetected)
	assert.Equal(t, 1, stats.CacheSize)
}

func TestTTLDeduplicator_Reset(t *testing.T) {
	config := DefaultDeduplicatorConfig()
	dedup := NewTTLDeduplicator(config)
	defer dedup.Close()

	notification := &Notification{
		Channel:  "telegram",
		Severity: "INFO",
		Summary:  "Test notification",
	}

	dedup.MarkSeen(notification)

	// Reset
	dedup.Reset()

	// Should not be duplicate after reset
	isDup := dedup.IsDuplicate(notification)
	assert.False(t, isDup, "should not be duplicate after reset")

	stats := dedup.Stats()
	assert.Equal(t, int64(0), stats.DuplicatesDetected)
	assert.Equal(t, 0, stats.CacheSize)
}
```

**Priority Queue Tests:**

```go
// internal/notifications/priority_queue_test.go
package notifications

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestPriorityQueue_PushPop(t *testing.T) {
	pq := NewPriorityQueue()

	n1 := &Notification{NotificationID: "1", Summary: "Normal"}
	n2 := &Notification{NotificationID: "2", Summary: "Critical"}
	n3 := &Notification{NotificationID: "3", Summary: "High"}

	pq.Push(n1, PriorityNormal)
	pq.Push(n2, PriorityCritical)
	pq.Push(n3, PriorityHigh)

	// Should pop in priority order: CRITICAL > HIGH > NORMAL
	popped := pq.Pop()
	assert.Equal(t, "2", popped.NotificationID, "should pop CRITICAL first")

	popped = pq.Pop()
	assert.Equal(t, "3", popped.NotificationID, "should pop HIGH second")

	popped = pq.Pop()
	assert.Equal(t, "1", popped.NotificationID, "should pop NORMAL last")
}

func TestPriorityQueue_SamePriorityFIFO(t *testing.T) {
	pq := NewPriorityQueue()

	n1 := &Notification{NotificationID: "1", Timestamp: time.Now()}
	time.Sleep(1 * time.Millisecond)
	n2 := &Notification{NotificationID: "2", Timestamp: time.Now()}
	time.Sleep(1 * time.Millisecond)
	n3 := &Notification{NotificationID: "3", Timestamp: time.Now()}

	pq.Push(n1, PriorityNormal)
	pq.Push(n2, PriorityNormal)
	pq.Push(n3, PriorityNormal)

	// Should pop in FIFO order within same priority
	popped := pq.Pop()
	assert.Equal(t, "1", popped.NotificationID)

	popped = pq.Pop()
	assert.Equal(t, "2", popped.NotificationID)

	popped = pq.Pop()
	assert.Equal(t, "3", popped.NotificationID)
}

func TestPriorityQueue_EmptyQueue(t *testing.T) {
	pq := NewPriorityQueue()

	assert.True(t, pq.IsEmpty())
	assert.Equal(t, 0, pq.Len())

	popped := pq.Pop()
	assert.Nil(t, popped, "should return nil when queue is empty")
}

func TestPriorityQueue_Clear(t *testing.T) {
	pq := NewPriorityQueue()

	pq.Push(&Notification{NotificationID: "1"}, PriorityNormal)
	pq.Push(&Notification{NotificationID: "2"}, PriorityHigh)

	assert.Equal(t, 2, pq.Len())

	pq.Clear()

	assert.True(t, pq.IsEmpty())
	assert.Equal(t, 0, pq.Len())
}
```

### Critical Go Patterns

**🚨 NOTIFICATION RATE LIMITING GOLDEN RULES:**

1. **ALWAYS use token bucket algorithm** → Smooth rate limiting with burst support
2. **ALWAYS deduplicate notifications** → Suppress identical notifications within window
3. **ALWAYS use priority queue** → CRITICAL notifications bypass rate limit
4. **ALWAYS persist notification history** → Complete audit trail for troubleshooting
5. **ALWAYS use atomic operations** → Thread-safe rate limiter and deduplicator
6. **ALWAYS log rate limit hits** → Detect potential issues with notification volume
7. **ALWAYS handle queue overflow** → Graceful degradation when queue full
8. **NEVER block on notifications** → Async sending with queueing

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - No rate limiting
for incident := range incidents {
	telegram.Send(notification) // Spam!
}

// ❌ WRONG - Blocking rate limiter
rateLimiter.Wait(context.Background()) // No timeout!
telegram.Send(notification)

// ❌ WRONG - No deduplication
telegram.Send(notification) // Sends duplicates

// ❌ WRONG - No priority
queue.Push(notification) // All notifications treated equally

// ❌ WRONG - Non-thread-safe rate limiter
tokens--  // Race condition!
```

**Correct Patterns:**

```go
// ✅ CORRECT - Rate limiting with priority
if notification.Priority == PriorityCritical {
	// Bypass rate limit for CRITICAL
	send(notification)
} else if rateLimiter.TryAcquire() {
	send(notification)
} else {
	// Queue for later
	queue.Push(notification, priority)
}

// ✅ CORRECT - Deduplication
if deduplicator.IsDuplicate(notification) {
	log.Info().Msg("duplicate suppressed")
	return
}
deduplicator.MarkSeen(notification)

// ✅ CORRECT - Atomic operations for thread-safety
atomic.AddInt64(&tokens, -1)

// ✅ CORRECT - Graceful queue overflow
if queue.Len() >= capacity {
	log.Error().Msg("queue full - dropping oldest")
	queue.Pop() // Drop oldest
}
queue.Push(notification, priority)
```

### References

**Story Source:**
- Epic 7, Story 7.4: `_bmad-output/planning-artifacts/epics.md` lines 1737-1760

**Functional Requirements:**
- **FR46:** Notification Telegram crash service
- **FR47:** Notification Telegram SAFE MODE activé
- **FR48:** Notification Telegram incident critique
- **FR49:** Limitation notifications critiques uniquement (pas de spam)

**Non-Functional Requirements:**
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-MAINT-1:** Complexité code ≤50 lignes/fonction, cyclomatic ≤10

**Architecture Requirements:**
- **ARCH-12:** Inter-Service Communication (Channels Go)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)
- **ARCH-19:** Code Organization (Dependency Injection, Interface-based)

**Dependencies:**
- Story 2.6: SAFE MODE implementation (SAFE MODE notifications)
- Story 7.1: Telegram bot integration (notification sending)
- Story 7.2: Critical event notifications (notification types)
- Story 7.3: Symbolic trade notifications (notification types)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Concurrency (goroutines, channels, atomic operations)
- Error handling (context wrapping)
- Logging (zerolog structured logs)

**External Documentation:**
- [Go sync/atomic package](https://pkg.go.dev/sync/atomic)
- [Go container/heap package](https://pkg.go.dev/container/heap)
- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/notifications/rate_limiter.go (rate limiter interface)
- internal/notifications/token_bucket.go (token bucket implementation)
- internal/notifications/deduplicator.go (deduplicator interface)
- internal/notifications/ttl_deduplicator.go (TTL deduplicator implementation)
- internal/notifications/priority_queue.go (priority queue implementation)
- internal/notifications/queue.go (notification queue)
- internal/notifications/service_with_rate_limiting.go (service integration)
- internal/notifications/formatter.go (notification formatting)
- internal/notifications/token_bucket_test.go (rate limiter tests)
- internal/notifications/deduplicator_test.go (deduplicator tests)
- internal/notifications/priority_queue_test.go (priority queue tests)
- internal/storage/queries/notification_queries.sql (notification queries)
- migrations/007_notification_history.up.sql (database migration up)
- migrations/007_notification_history.down.sql (database migration down)
- cmd/botctl/notifications.go (CLI commands)
- tests/integration/notification_rate_limiting_test.go (integration tests)
