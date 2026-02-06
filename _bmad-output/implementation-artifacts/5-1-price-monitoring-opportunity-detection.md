# Story 5.1: Price Monitoring & Opportunity Detection

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want the bot to continuously monitor prices and detect arbitrage opportunities,
So that profitable trades are identified automatically.

## Acceptance Criteria

**Given** the bot is running in monitoring mode
**When** the price monitor polls exchanges
**Then** AscendEX and Mt Pelerin prices are fetched every 5-10 seconds

**Given** prices are fetched
**When** the spread calculation runs
**Then** spread is calculated as: (Mt Pelerin sell price - AscendEX buy price) / AscendEX buy price

**Given** the spread exceeds the profitability threshold (1.5%)
**When** opportunity is detected
**Then** the bot logs: "Opportunity detected: xDai/USDT spread 1.8%"
**And** publishes opportunity event to internal event bus

**Given** API timeout occurs
**When** fetching prices takes >5 seconds
**Then** the API call is aborted and logged as WARNING

**And** Prices are cached in Redis with 10s TTL
**And** Rate limits are respected (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)

## Tasks / Subtasks

- [ ] Design price monitoring architecture (AC: #1)
  - [ ] Define PriceMonitor service interface
  - [ ] Design polling strategy (5-10 second intervals)
  - [ ] Define concurrent price fetching approach (goroutines)
  - [ ] Design event bus architecture (Go channels)
  - [ ] Document monitoring lifecycle (start, stop, pause)
  - [ ] Create system architecture diagram

- [ ] Create price data structures (AC: #1, #2)
  - [ ] Create `internal/models/price.go`
  - [ ] Define `Price` struct (symbol, bid, ask, timestamp, source)
  - [ ] Define `PriceSnapshot` struct (both exchange prices + metadata)
  - [ ] Define `OpportunityEvent` struct (spread, amounts, confidence)
  - [ ] Add JSON tags (snake_case) for all fields
  - [ ] Add validation methods (positive prices, recent timestamps)

- [ ] Implement exchange API clients (AC: #1, #4)
  - [ ] Create `internal/exchanges/ascendex/client.go`
  - [ ] Create `internal/exchanges/mtpelerin/client.go`
  - [ ] Implement `GetPrice(ctx, symbol) (*Price, error)` for both
  - [ ] Add API authentication (from env vars)
  - [ ] Add timeout handling (5 seconds max)
  - [ ] Add retry logic (max 2 retries, exponential backoff)
  - [ ] Add error wrapping with context

- [ ] Implement API rate limiting (AC: #6)
  - [ ] Create `internal/exchanges/ratelimiter.go`
  - [ ] Implement token bucket algorithm
  - [ ] Configure AscendEX: 20 requests/second
  - [ ] Configure Mt Pelerin: 5 requests/second
  - [ ] Add rate limit exceeded handling (429 response)
  - [ ] Add automatic 60-second pause on rate limit
  - [ ] Log rate limit violations (WARNING level)

- [ ] Implement Redis price cache (AC: #5)
  - [ ] Create `internal/cache/price_cache.go`
  - [ ] Implement `GetPrice(exchange, symbol) (*Price, error)`
  - [ ] Implement `SetPrice(exchange, symbol, price, ttl)`
  - [ ] Configure 10-second TTL for cached prices
  - [ ] Handle Redis connection errors gracefully
  - [ ] Add cache hit/miss metrics logging
  - [ ] Implement cache invalidation on stale data

- [ ] Implement spread calculation engine (AC: #2, #3)
  - [ ] Create `internal/monitoring/spread_calculator.go`
  - [ ] Implement `CalculateSpread(priceA, priceB) float64`
  - [ ] Formula: (sell_price - buy_price) / buy_price
  - [ ] Validate input prices (non-zero, positive)
  - [ ] Handle edge cases (identical prices, negative spreads)
  - [ ] Add spread calculation logging (DEBUG level)
  - [ ] Return error for invalid calculations

- [ ] Implement opportunity detection logic (AC: #3)
  - [ ] Create `internal/monitoring/opportunity_detector.go`
  - [ ] Define profitability threshold: 1.5% minimum spread
  - [ ] Implement `DetectOpportunity(snapshot) (*Opportunity, error)`
  - [ ] Consider trading fees in opportunity calculation
  - [ ] Estimate net profit after fees
  - [ ] Filter out false positives (stale prices, outliers)
  - [ ] Log opportunity details (INFO level)

- [ ] Implement price monitor service (AC: #1, #3, #4)
  - [ ] Create `internal/monitoring/price_monitor.go`
  - [ ] Implement `PriceMonitor` service struct
  - [ ] Implement `Start(ctx) error` (begin monitoring loop)
  - [ ] Implement `Stop() error` (graceful shutdown)
  - [ ] Implement `Pause() error` (pause monitoring)
  - [ ] Implement `Resume() error` (resume monitoring)
  - [ ] Use goroutines for concurrent price fetching
  - [ ] Respect polling interval (5-10 seconds configurable)

- [ ] Implement event bus for opportunity publishing (AC: #3)
  - [ ] Create `internal/events/event_bus.go`
  - [ ] Define `OpportunityEvent` struct
  - [ ] Implement typed Go channels (NOT interface{})
  - [ ] Create `opportunityCh chan OpportunityEvent` (buffer size: 100)
  - [ ] Implement `Publish(event OpportunityEvent) error`
  - [ ] Implement `Subscribe() <-chan OpportunityEvent`
  - [ ] Handle channel blocking (timeout on publish)
  - [ ] Log event publication (DEBUG level)

- [ ] Implement API timeout handling (AC: #4)
  - [ ] Use `context.WithTimeout` for all API calls
  - [ ] Set 5-second timeout for price fetching
  - [ ] Handle `context.DeadlineExceeded` error
  - [ ] Log timeout events (WARNING level)
  - [ ] Abort operation on timeout (no infinite wait)
  - [ ] Increment timeout metrics counter
  - [ ] Trigger circuit breaker on repeated timeouts

- [ ] Implement monitoring loop coordinator (AC: #1)
  - [ ] Create `internal/monitoring/coordinator.go`
  - [ ] Orchestrate price fetching from both exchanges
  - [ ] Aggregate prices into PriceSnapshot
  - [ ] Pass snapshot to spread calculator
  - [ ] Pass snapshot to opportunity detector
  - [ ] Publish detected opportunities to event bus
  - [ ] Handle errors without crashing loop
  - [ ] Respect pause/resume commands

- [ ] Implement health monitoring for price data (AC: #1, #4)
  - [ ] Detect stale prices (>30 seconds old)
  - [ ] Warn on repeated API failures (>20% error rate)
  - [ ] Track last successful price fetch timestamp
  - [ ] Trigger SAFE MODE on excessive failures
  - [ ] Log health status periodically (INFO level)
  - [ ] Expose health metrics via /health endpoint

- [ ] Add comprehensive unit tests
  - [ ] Test spread calculation (various scenarios)
  - [ ] Test opportunity detection (above/below threshold)
  - [ ] Test rate limiter (token bucket behavior)
  - [ ] Test cache operations (get, set, expiry)
  - [ ] Test timeout handling (context cancellation)
  - [ ] Test event bus (publish, subscribe, blocking)
  - [ ] Test exchange API clients (mocked responses)
  - [ ] Test monitoring loop (start, stop, pause)

- [ ] Create integration tests
  - [ ] Test full monitoring flow (fetch → calculate → detect → publish)
  - [ ] Test with mock exchange APIs
  - [ ] Test rate limiting under load
  - [ ] Test cache behavior with Redis
  - [ ] Test timeout scenarios
  - [ ] Test event bus with multiple subscribers
  - [ ] Test monitoring pause/resume
  - [ ] Test graceful shutdown

- [ ] Implement API response validation (AC: #1)
  - [ ] Validate price response schema
  - [ ] Check required fields present (price, timestamp)
  - [ ] Validate price values (positive, non-zero, reasonable range)
  - [ ] Validate timestamp freshness (<10 seconds old)
  - [ ] Reject malformed responses (log ERROR)
  - [ ] Increment validation failure metrics
  - [ ] Trigger SAFE MODE on repeated validation failures

- [ ] Create monitoring dashboards and logs (AC: #3)
  - [ ] Log opportunity detection events (INFO level)
  - [ ] Log price fetch success/failure (DEBUG level)
  - [ ] Log spread calculations (DEBUG level)
  - [ ] Log rate limit events (WARNING level)
  - [ ] Log timeout events (WARNING level)
  - [ ] Add metrics: opportunities_detected_total counter
  - [ ] Add metrics: price_fetch_duration_seconds histogram

- [ ] Implement configuration for monitoring (AC: #1)
  - [ ] Add `monitoring` section to config.yaml
  - [ ] Configure polling_interval_seconds (default: 5)
  - [ ] Configure profitability_threshold_percent (default: 1.5)
  - [ ] Configure max_api_timeout_seconds (default: 5)
  - [ ] Configure cache_ttl_seconds (default: 10)
  - [ ] Configure rate_limit_ascendex (default: 20)
  - [ ] Configure rate_limit_mtpelerin (default: 5)
  - [ ] Validate configuration on startup

- [ ] Create manual testing scripts
  - [ ] Script to test price fetching from exchanges
  - [ ] Script to simulate opportunity detection
  - [ ] Script to test rate limiting behavior
  - [ ] Script to test monitoring loop start/stop
  - [ ] Script to verify event bus publishing
  - [ ] Script to test cache operations
  - [ ] Document expected outputs for each scenario

- [ ] Update documentation
  - [ ] Document PriceMonitor service API
  - [ ] Document opportunity detection algorithm
  - [ ] Document spread calculation formula
  - [ ] Document rate limiting strategy
  - [ ] Document event bus architecture
  - [ ] Create troubleshooting guide (API failures, timeouts)
  - [ ] Add examples of monitoring logs

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements core price monitoring and opportunity detection:
- **FR8:** Détection auto opportunités Route #1 (xDai/USDT)
- **NFR-PERF-1:** Latence détection opportunités ≤5s (cible <2s)
- **NFR-PERF-4:** API timeout 5s max, pause si latence moyenne >3s
- **NFR-INT-1:** Respect strict rate limits API (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)
- **NFR-INT-2:** Safe mode si échecs API >20%
- **NFR-INT-3:** Validation schemas API responses
- **ARCH-8:** Redis Usage Patterns (cache + distributed locks)
- **ARCH-12:** Inter-Service Communication (Channels Go)
- **ARCH-17:** Concurrency (Goroutines natives, Channels, Context)

See: `_bmad-output/planning-artifacts/epics.md` lines 1260-1296 for Epic 5 Story 5.1 details.

### Price Data Structures

**Price represents a market price from an exchange:**

```go
// internal/models/price.go
package models

import (
	"fmt"
	"time"
)

// Price represents a market price from an exchange.
type Price struct {
	Symbol    string    `json:"symbol"`     // "xDai/USDT"
	Bid       float64   `json:"bid"`        // Best bid price (buy)
	Ask       float64   `json:"ask"`        // Best ask price (sell)
	Timestamp time.Time `json:"timestamp"`  // When price was fetched (ISO 8601)
	Source    string    `json:"source"`     // "ascendex" | "mtpelerin"
	Volume24h float64   `json:"volume_24h"` // 24-hour trading volume (USD)
}

// IsValid validates that price data is usable.
func (p *Price) IsValid() error {
	if p.Symbol == "" {
		return fmt.Errorf("symbol is required")
	}

	if p.Bid <= 0 {
		return fmt.Errorf("bid price must be positive, got %.6f", p.Bid)
	}

	if p.Ask <= 0 {
		return fmt.Errorf("ask price must be positive, got %.6f", p.Ask)
	}

	if p.Ask < p.Bid {
		return fmt.Errorf("ask price (%.6f) cannot be less than bid price (%.6f)", p.Ask, p.Bid)
	}

	if time.Since(p.Timestamp) > 30*time.Second {
		return fmt.Errorf("price data is stale (age: %v)", time.Since(p.Timestamp))
	}

	if p.Source == "" {
		return fmt.Errorf("source is required")
	}

	return nil
}

// IsFresh returns true if price is less than maxAge old.
func (p *Price) IsFresh(maxAge time.Duration) bool {
	return time.Since(p.Timestamp) <= maxAge
}

// MidPrice returns the mid-market price (average of bid and ask).
func (p *Price) MidPrice() float64 {
	return (p.Bid + p.Ask) / 2.0
}

// PriceSnapshot represents prices from both exchanges at a point in time.
type PriceSnapshot struct {
	AscendEXPrice  *Price    `json:"ascendex_price"`
	MtPelerinPrice *Price    `json:"mtpelerin_price"`
	SnapshotTime   time.Time `json:"snapshot_time"`
	IsValid        bool      `json:"is_valid"` // True if both prices are fresh
}

// Validate validates that snapshot has usable prices.
func (ps *PriceSnapshot) Validate() error {
	if ps.AscendEXPrice == nil {
		return fmt.Errorf("AscendEX price is missing")
	}

	if ps.MtPelerinPrice == nil {
		return fmt.Errorf("Mt Pelerin price is missing")
	}

	if err := ps.AscendEXPrice.IsValid(); err != nil {
		return fmt.Errorf("AscendEX price invalid: %w", err)
	}

	if err := ps.MtPelerinPrice.IsValid(); err != nil {
		return fmt.Errorf("Mt Pelerin price invalid: %w", err)
	}

	// Check price symbols match
	if ps.AscendEXPrice.Symbol != ps.MtPelerinPrice.Symbol {
		return fmt.Errorf("price symbol mismatch: %s vs %s",
			ps.AscendEXPrice.Symbol, ps.MtPelerinPrice.Symbol)
	}

	return nil
}

// OpportunityEvent represents a detected arbitrage opportunity.
type OpportunityEvent struct {
	EventID       string        `json:"event_id"`       // UUID for this opportunity
	Symbol        string        `json:"symbol"`         // "xDai/USDT"
	Spread        float64       `json:"spread"`         // Spread percentage (e.g., 1.8 = 1.8%)
	SpreadNet     float64       `json:"spread_net"`     // Spread after fees
	BuyExchange   string        `json:"buy_exchange"`   // "ascendex"
	SellExchange  string        `json:"sell_exchange"`  // "mtpelerin"
	BuyPrice      float64       `json:"buy_price"`      // Price to buy at
	SellPrice     float64       `json:"sell_price"`     // Price to sell at
	EstimatedProfit float64     `json:"estimated_profit_usd"` // Estimated profit in USD
	Amount        float64       `json:"amount"`         // Suggested trade amount
	DetectedAt    time.Time     `json:"detected_at"`    // When opportunity was detected
	Confidence    float64       `json:"confidence"`     // Confidence score (0.0 to 1.0)
	Snapshot      PriceSnapshot `json:"snapshot"`       // Full price snapshot
}

// IsAboveThreshold returns true if spread meets profitability threshold.
func (oe *OpportunityEvent) IsAboveThreshold(thresholdPercent float64) bool {
	return oe.SpreadNet >= thresholdPercent
}

// IsProfitable returns true if estimated profit is positive.
func (oe *OpportunityEvent) IsProfitable() bool {
	return oe.EstimatedProfit > 0
}
```

### Exchange API Client Implementation

**AscendEX API Client:**

```go
// internal/exchanges/ascendex/client.go
package ascendex

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges"
	"github.com/marcel/bot_Abritage/internal/models"
)

const (
	baseURL        = "https://ascendex.com/api/pro/v1"
	defaultTimeout = 5 * time.Second
)

// Client is an API client for AscendEX exchange.
type Client struct {
	httpClient  *http.Client
	apiKey      string
	apiSecret   string
	rateLimiter *exchanges.RateLimiter
}

// NewClient creates a new AscendEX API client.
func NewClient(rateLimiter *exchanges.RateLimiter) (*Client, error) {
	apiKey := os.Getenv("ASCENDEX_API_KEY")
	if apiKey == "" {
		return nil, fmt.Errorf("ASCENDEX_API_KEY environment variable is required")
	}

	apiSecret := os.Getenv("ASCENDEX_API_SECRET")
	if apiSecret == "" {
		return nil, fmt.Errorf("ASCENDEX_API_SECRET environment variable is required")
	}

	client := &Client{
		httpClient: &http.Client{
			Timeout: defaultTimeout,
		},
		apiKey:      apiKey,
		apiSecret:   apiSecret,
		rateLimiter: rateLimiter,
	}

	log.Info().
		Str("exchange", "ascendex").
		Msg("AscendEX API client initialized")

	return client, nil
}

// GetPrice fetches current price for a trading pair.
func (c *Client) GetPrice(ctx context.Context, symbol string) (*models.Price, error) {
	// Apply rate limiting
	if err := c.rateLimiter.Wait(ctx); err != nil {
		return nil, fmt.Errorf("rate limiter wait: %w", err)
	}

	// Create request with timeout
	ctx, cancel := context.WithTimeout(ctx, defaultTimeout)
	defer cancel()

	// Build request URL
	url := fmt.Sprintf("%s/ticker?symbol=%s", baseURL, symbol)

	req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Add authentication headers
	req.Header.Set("x-auth-key", c.apiKey)
	req.Header.Set("x-auth-signature", c.generateSignature(url))
	req.Header.Set("Content-Type", "application/json")

	// Execute request
	resp, err := c.httpClient.Do(req)
	if err != nil {
		if ctx.Err() == context.DeadlineExceeded {
			return nil, fmt.Errorf("AscendEX API timeout (>5s): %w", err)
		}
		return nil, fmt.Errorf("executing request: %w", err)
	}
	defer resp.Body.Close()

	// Check for rate limiting
	if resp.StatusCode == http.StatusTooManyRequests {
		log.Warn().
			Str("exchange", "ascendex").
			Int("status_code", resp.StatusCode).
			Msg("rate limit exceeded")
		return nil, exchanges.ErrRateLimitExceeded
	}

	// Check status code
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("AscendEX API returned status %d", resp.StatusCode)
	}

	// Parse response
	var apiResp AscendEXTickerResponse
	if err := json.NewDecoder(resp.Body).Decode(&apiResp); err != nil {
		return nil, fmt.Errorf("decoding response: %w", err)
	}

	// Validate response
	if err := apiResp.Validate(); err != nil {
		return nil, fmt.Errorf("invalid API response: %w", err)
	}

	// Convert to Price model
	price := &models.Price{
		Symbol:    symbol,
		Bid:       apiResp.Data.Bid,
		Ask:       apiResp.Data.Ask,
		Timestamp: time.Now().UTC(),
		Source:    "ascendex",
		Volume24h: apiResp.Data.Volume,
	}

	// Validate price
	if err := price.IsValid(); err != nil {
		return nil, fmt.Errorf("price validation failed: %w", err)
	}

	log.Debug().
		Str("exchange", "ascendex").
		Str("symbol", symbol).
		Float64("bid", price.Bid).
		Float64("ask", price.Ask).
		Msg("price fetched successfully")

	return price, nil
}

// generateSignature generates HMAC signature for authenticated requests.
func (c *Client) generateSignature(url string) string {
	// Implementation depends on AscendEX API signature requirements
	// Placeholder for actual signature generation
	return "signature_placeholder"
}

// AscendEXTickerResponse represents the API response for ticker data.
type AscendEXTickerResponse struct {
	Code int    `json:"code"`
	Data struct {
		Symbol string  `json:"symbol"`
		Bid    float64 `json:"bid,string"`
		Ask    float64 `json:"ask,string"`
		Volume float64 `json:"volume,string"`
	} `json:"data"`
}

// Validate validates the API response structure.
func (r *AscendEXTickerResponse) Validate() error {
	if r.Code != 0 {
		return fmt.Errorf("API error code: %d", r.Code)
	}

	if r.Data.Symbol == "" {
		return fmt.Errorf("missing symbol in response")
	}

	if r.Data.Bid <= 0 {
		return fmt.Errorf("invalid bid price: %.6f", r.Data.Bid)
	}

	if r.Data.Ask <= 0 {
		return fmt.Errorf("invalid ask price: %.6f", r.Data.Ask)
	}

	return nil
}
```

**Mt Pelerin API Client:**

```go
// internal/exchanges/mtpelerin/client.go
package mtpelerin

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"time"

	"github.rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges"
	"github.com/marcel/bot_Abritage/internal/models"
)

const (
	baseURL        = "https://api.mtpelerin.com/v1"
	defaultTimeout = 5 * time.Second
)

// Client is an API client for Mt Pelerin exchange.
type Client struct {
	httpClient  *http.Client
	apiKey      string
	apiSecret   string
	rateLimiter *exchanges.RateLimiter
}

// NewClient creates a new Mt Pelerin API client.
func NewClient(rateLimiter *exchanges.RateLimiter) (*Client, error) {
	apiKey := os.Getenv("MTPELERIN_API_KEY")
	if apiKey == "" {
		return nil, fmt.Errorf("MTPELERIN_API_KEY environment variable is required")
	}

	apiSecret := os.Getenv("MTPELERIN_API_SECRET")
	if apiSecret == "" {
		return nil, fmt.Errorf("MTPELERIN_API_SECRET environment variable is required")
	}

	client := &Client{
		httpClient: &http.Client{
			Timeout: defaultTimeout,
		},
		apiKey:      apiKey,
		apiSecret:   apiSecret,
		rateLimiter: rateLimiter,
	}

	log.Info().
		Str("exchange", "mtpelerin").
		Msg("Mt Pelerin API client initialized")

	return client, nil
}

// GetPrice fetches current price for a trading pair.
func (c *Client) GetPrice(ctx context.Context, symbol string) (*models.Price, error) {
	// Apply rate limiting
	if err := c.rateLimiter.Wait(ctx); err != nil {
		return nil, fmt.Errorf("rate limiter wait: %w", err)
	}

	// Create request with timeout
	ctx, cancel := context.WithTimeout(ctx, defaultTimeout)
	defer cancel()

	// Build request URL
	url := fmt.Sprintf("%s/rates/%s", baseURL, symbol)

	req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Add authentication
	req.Header.Set("Authorization", "Bearer "+c.apiKey)
	req.Header.Set("Content-Type", "application/json")

	// Execute request
	resp, err := c.httpClient.Do(req)
	if err != nil {
		if ctx.Err() == context.DeadlineExceeded {
			return nil, fmt.Errorf("Mt Pelerin API timeout (>5s): %w", err)
		}
		return nil, fmt.Errorf("executing request: %w", err)
	}
	defer resp.Body.Close()

	// Check for rate limiting
	if resp.StatusCode == http.StatusTooManyRequests {
		log.Warn().
			Str("exchange", "mtpelerin").
			Int("status_code", resp.StatusCode).
			Msg("rate limit exceeded")
		return nil, exchanges.ErrRateLimitExceeded
	}

	// Check status code
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("Mt Pelerin API returned status %d", resp.StatusCode)
	}

	// Parse response
	var apiResp MtPelerinRateResponse
	if err := json.NewDecoder(resp.Body).Decode(&apiResp); err != nil {
		return nil, fmt.Errorf("decoding response: %w", err)
	}

	// Validate response
	if err := apiResp.Validate(); err != nil {
		return nil, fmt.Errorf("invalid API response: %w", err)
	}

	// Convert to Price model
	price := &models.Price{
		Symbol:    symbol,
		Bid:       apiResp.Bid,
		Ask:       apiResp.Ask,
		Timestamp: time.Now().UTC(),
		Source:    "mtpelerin",
		Volume24h: apiResp.Volume,
	}

	// Validate price
	if err := price.IsValid(); err != nil {
		return nil, fmt.Errorf("price validation failed: %w", err)
	}

	log.Debug().
		Str("exchange", "mtpelerin").
		Str("symbol", symbol).
		Float64("bid", price.Bid).
		Float64("ask", price.Ask).
		Msg("price fetched successfully")

	return price, nil
}

// MtPelerinRateResponse represents the API response for rate data.
type MtPelerinRateResponse struct {
	Symbol string  `json:"symbol"`
	Bid    float64 `json:"bid"`
	Ask    float64 `json:"ask"`
	Volume float64 `json:"volume_24h"`
}

// Validate validates the API response structure.
func (r *MtPelerinRateResponse) Validate() error {
	if r.Symbol == "" {
		return fmt.Errorf("missing symbol in response")
	}

	if r.Bid <= 0 {
		return fmt.Errorf("invalid bid price: %.6f", r.Bid)
	}

	if r.Ask <= 0 {
		return fmt.Errorf("invalid ask price: %.6f", r.Ask)
	}

	return nil
}
```

### Rate Limiter Implementation

**Token Bucket Rate Limiter:**

```go
// internal/exchanges/ratelimiter.go
package exchanges

import (
	"context"
	"errors"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

var (
	// ErrRateLimitExceeded is returned when rate limit is exceeded.
	ErrRateLimitExceeded = errors.New("rate limit exceeded")
)

// RateLimiter implements a token bucket rate limiter.
type RateLimiter struct {
	name            string
	requestsPerSec  int
	bucketSize      int
	tokens          int
	lastRefillTime  time.Time
	mu              sync.Mutex
	pauseUntil      time.Time
	pauseDuration   time.Duration
}

// NewRateLimiter creates a new rate limiter.
func NewRateLimiter(name string, requestsPerSec int) *RateLimiter {
	rl := &RateLimiter{
		name:           name,
		requestsPerSec: requestsPerSec,
		bucketSize:     requestsPerSec * 2, // Allow burst up to 2x rate
		tokens:         requestsPerSec * 2,
		lastRefillTime: time.Now(),
		pauseDuration:  60 * time.Second, // Pause for 60 seconds on 429
	}

	log.Info().
		Str("rate_limiter", name).
		Int("requests_per_sec", requestsPerSec).
		Int("bucket_size", rl.bucketSize).
		Msg("rate limiter initialized")

	return rl
}

// Wait blocks until a request can be made within rate limits.
func (rl *RateLimiter) Wait(ctx context.Context) error {
	rl.mu.Lock()
	defer rl.mu.Unlock()

	// Check if in pause period (after 429 response)
	if time.Now().Before(rl.pauseUntil) {
		remaining := time.Until(rl.pauseUntil)
		log.Warn().
			Str("rate_limiter", rl.name).
			Dur("remaining_pause", remaining).
			Msg("rate limiter paused due to 429 response")
		return fmt.Errorf("rate limiter paused for %v: %w", remaining, ErrRateLimitExceeded)
	}

	// Refill tokens based on time elapsed
	rl.refillTokens()

	// Wait until a token is available
	for rl.tokens <= 0 {
		rl.mu.Unlock()

		// Check context cancellation
		select {
		case <-ctx.Done():
			rl.mu.Lock()
			return ctx.Err()
		case <-time.After(100 * time.Millisecond):
			// Brief sleep, then try again
		}

		rl.mu.Lock()
		rl.refillTokens()
	}

	// Consume one token
	rl.tokens--

	log.Debug().
		Str("rate_limiter", rl.name).
		Int("tokens_remaining", rl.tokens).
		Msg("rate limiter token consumed")

	return nil
}

// refillTokens refills the token bucket based on time elapsed.
// MUST be called with rl.mu held.
func (rl *RateLimiter) refillTokens() {
	now := time.Now()
	elapsed := now.Sub(rl.lastRefillTime)

	// Calculate tokens to add
	tokensToAdd := int(elapsed.Seconds() * float64(rl.requestsPerSec))

	if tokensToAdd > 0 {
		rl.tokens += tokensToAdd
		if rl.tokens > rl.bucketSize {
			rl.tokens = rl.bucketSize
		}
		rl.lastRefillTime = now
	}
}

// OnRateLimitExceeded is called when a 429 response is received.
func (rl *RateLimiter) OnRateLimitExceeded() {
	rl.mu.Lock()
	defer rl.mu.Unlock()

	rl.pauseUntil = time.Now().Add(rl.pauseDuration)

	log.Warn().
		Str("rate_limiter", rl.name).
		Dur("pause_duration", rl.pauseDuration).
		Time("pause_until", rl.pauseUntil).
		Msg("rate limit exceeded - pausing requests")
}

// GetTokenCount returns the current number of available tokens (for testing).
func (rl *RateLimiter) GetTokenCount() int {
	rl.mu.Lock()
	defer rl.mu.Unlock()
	return rl.tokens
}
```

### Redis Price Cache Implementation

**Price Cache with Redis:**

```go
// internal/cache/price_cache.go
package cache

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/go-redis/redis/v8"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/models"
)

const (
	defaultTTL = 10 * time.Second
)

// PriceCache handles caching of price data in Redis.
type PriceCache struct {
	redis *redis.Client
	ttl   time.Duration
}

// NewPriceCache creates a new price cache.
func NewPriceCache(redisAddr string, ttl time.Duration) (*PriceCache, error) {
	client := redis.NewClient(&redis.Options{
		Addr:         redisAddr,
		Password:     "",
		DB:           0,
		DialTimeout:  5 * time.Second,
		ReadTimeout:  5 * time.Second,
		WriteTimeout: 5 * time.Second,
	})

	// Test connection
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	if err := client.Ping(ctx).Err(); err != nil {
		return nil, fmt.Errorf("Redis connection failed: %w", err)
	}

	if ttl == 0 {
		ttl = defaultTTL
	}

	cache := &PriceCache{
		redis: client,
		ttl:   ttl,
	}

	log.Info().
		Str("redis_addr", redisAddr).
		Dur("ttl", ttl).
		Msg("price cache initialized")

	return cache, nil
}

// GetPrice retrieves a cached price.
func (pc *PriceCache) GetPrice(ctx context.Context, exchange string, symbol string) (*models.Price, error) {
	key := pc.buildKey(exchange, symbol)

	// Get from Redis
	data, err := pc.redis.Get(ctx, key).Result()
	if err == redis.Nil {
		// Cache miss
		log.Debug().
			Str("exchange", exchange).
			Str("symbol", symbol).
			Msg("price cache miss")
		return nil, nil
	}
	if err != nil {
		return nil, fmt.Errorf("Redis GET failed: %w", err)
	}

	// Unmarshal price
	var price models.Price
	if err := json.Unmarshal([]byte(data), &price); err != nil {
		return nil, fmt.Errorf("unmarshaling cached price: %w", err)
	}

	// Verify price is still fresh
	if !price.IsFresh(pc.ttl) {
		log.Debug().
			Str("exchange", exchange).
			Str("symbol", symbol).
			Dur("age", time.Since(price.Timestamp)).
			Msg("cached price is stale")
		return nil, nil
	}

	log.Debug().
		Str("exchange", exchange).
		Str("symbol", symbol).
		Dur("age", time.Since(price.Timestamp)).
		Msg("price cache hit")

	return &price, nil
}

// SetPrice caches a price.
func (pc *PriceCache) SetPrice(ctx context.Context, price *models.Price) error {
	key := pc.buildKey(price.Source, price.Symbol)

	// Marshal price
	data, err := json.Marshal(price)
	if err != nil {
		return fmt.Errorf("marshaling price: %w", err)
	}

	// Set in Redis with TTL
	if err := pc.redis.Set(ctx, key, data, pc.ttl).Err(); err != nil {
		return fmt.Errorf("Redis SET failed: %w", err)
	}

	log.Debug().
		Str("exchange", price.Source).
		Str("symbol", price.Symbol).
		Dur("ttl", pc.ttl).
		Msg("price cached")

	return nil
}

// InvalidatePrice invalidates a cached price.
func (pc *PriceCache) InvalidatePrice(ctx context.Context, exchange string, symbol string) error {
	key := pc.buildKey(exchange, symbol)

	if err := pc.redis.Del(ctx, key).Err(); err != nil {
		return fmt.Errorf("Redis DEL failed: %w", err)
	}

	log.Debug().
		Str("exchange", exchange).
		Str("symbol", symbol).
		Msg("price cache invalidated")

	return nil
}

// buildKey builds a Redis key for a price.
func (pc *PriceCache) buildKey(exchange string, symbol string) string {
	return fmt.Sprintf("price:%s:%s", exchange, symbol)
}

// Close closes the Redis connection.
func (pc *PriceCache) Close() error {
	return pc.redis.Close()
}
```

### Spread Calculator Implementation

**Spread Calculation Engine:**

```go
// internal/monitoring/spread_calculator.go
package monitoring

import (
	"fmt"
	"math"

	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/rs/zerolog/log"
)

// SpreadCalculator calculates arbitrage spreads between exchanges.
type SpreadCalculator struct {
	tradingFeePercent float64 // Trading fee as percentage (e.g., 0.1 = 0.1%)
}

// NewSpreadCalculator creates a new spread calculator.
func NewSpreadCalculator(tradingFeePercent float64) *SpreadCalculator {
	return &SpreadCalculator{
		tradingFeePercent: tradingFeePercent,
	}
}

// CalculateSpread calculates the spread percentage between two prices.
// Formula: (sell_price - buy_price) / buy_price * 100
func (sc *SpreadCalculator) CalculateSpread(buyPrice float64, sellPrice float64) (float64, error) {
	if buyPrice <= 0 {
		return 0, fmt.Errorf("buy price must be positive, got %.6f", buyPrice)
	}

	if sellPrice <= 0 {
		return 0, fmt.Errorf("sell price must be positive, got %.6f", sellPrice)
	}

	// Calculate raw spread
	spreadRaw := ((sellPrice - buyPrice) / buyPrice) * 100.0

	log.Debug().
		Float64("buy_price", buyPrice).
		Float64("sell_price", sellPrice).
		Float64("spread_raw", spreadRaw).
		Msg("spread calculated")

	return spreadRaw, nil
}

// CalculateSpreadNet calculates the net spread after trading fees.
func (sc *SpreadCalculator) CalculateSpreadNet(buyPrice float64, sellPrice float64) (float64, error) {
	// Calculate raw spread
	spreadRaw, err := sc.CalculateSpread(buyPrice, sellPrice)
	if err != nil {
		return 0, fmt.Errorf("calculating raw spread: %w", err)
	}

	// Subtract trading fees (buy fee + sell fee)
	spreadNet := spreadRaw - (2 * sc.tradingFeePercent)

	log.Debug().
		Float64("spread_raw", spreadRaw).
		Float64("trading_fee", sc.tradingFeePercent).
		Float64("spread_net", spreadNet).
		Msg("net spread calculated")

	return spreadNet, nil
}

// CalculateSpreadFromSnapshot calculates spread from price snapshot.
func (sc *SpreadCalculator) CalculateSpreadFromSnapshot(snapshot *models.PriceSnapshot) (float64, error) {
	if err := snapshot.Validate(); err != nil {
		return 0, fmt.Errorf("invalid snapshot: %w", err)
	}

	// Determine buy and sell prices
	// Buy on AscendEX (ask price), sell on Mt Pelerin (bid price)
	buyPrice := snapshot.AscendEXPrice.Ask
	sellPrice := snapshot.MtPelerinPrice.Bid

	// Calculate net spread
	return sc.CalculateSpreadNet(buyPrice, sellPrice)
}

// EstimateProfit estimates profit in USD for a given trade amount.
func (sc *SpreadCalculator) EstimateProfit(buyPrice float64, sellPrice float64, amountUSD float64) (float64, error) {
	if amountUSD <= 0 {
		return 0, fmt.Errorf("amount must be positive, got %.2f", amountUSD)
	}

	// Calculate quantity (how many tokens)
	quantity := amountUSD / buyPrice

	// Calculate proceeds from selling
	sellProceeds := quantity * sellPrice

	// Calculate total fees
	buyFee := amountUSD * (sc.tradingFeePercent / 100.0)
	sellFee := sellProceeds * (sc.tradingFeePercent / 100.0)

	// Calculate net profit
	profit := sellProceeds - amountUSD - buyFee - sellFee

	log.Debug().
		Float64("buy_price", buyPrice).
		Float64("sell_price", sellPrice).
		Float64("amount_usd", amountUSD).
		Float64("quantity", quantity).
		Float64("sell_proceeds", sellProceeds).
		Float64("buy_fee", buyFee).
		Float64("sell_fee", sellFee).
		Float64("profit", profit).
		Msg("profit estimated")

	return math.Round(profit*100) / 100, nil // Round to 2 decimals
}
```

### Opportunity Detector Implementation

**Opportunity Detection Logic:**

```go
// internal/monitoring/opportunity_detector.go
package monitoring

import (
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/rs/zerolog/log"
)

// OpportunityDetector detects arbitrage opportunities from price data.
type OpportunityDetector struct {
	spreadCalculator      *SpreadCalculator
	profitabilityThreshold float64 // Minimum spread percentage (e.g., 1.5%)
	minConfidence         float64 // Minimum confidence score (0.0 to 1.0)
}

// NewOpportunityDetector creates a new opportunity detector.
func NewOpportunityDetector(spreadCalc *SpreadCalculator, thresholdPercent float64) *OpportunityDetector {
	return &OpportunityDetector{
		spreadCalculator:      spreadCalc,
		profitabilityThreshold: thresholdPercent,
		minConfidence:         0.7, // Require 70% confidence minimum
	}
}

// DetectOpportunity analyzes a price snapshot for arbitrage opportunities.
func (od *OpportunityDetector) DetectOpportunity(snapshot *models.PriceSnapshot) (*models.OpportunityEvent, error) {
	// Validate snapshot
	if err := snapshot.Validate(); err != nil {
		return nil, fmt.Errorf("invalid snapshot: %w", err)
	}

	// Calculate spread
	spreadNet, err := od.spreadCalculator.CalculateSpreadFromSnapshot(snapshot)
	if err != nil {
		return nil, fmt.Errorf("calculating spread: %w", err)
	}

	// Check if spread meets threshold
	if spreadNet < od.profitabilityThreshold {
		log.Debug().
			Float64("spread_net", spreadNet).
			Float64("threshold", od.profitabilityThreshold).
			Msg("spread below threshold - no opportunity")
		return nil, nil
	}

	// Determine buy/sell exchanges and prices
	buyExchange := "ascendex"
	sellExchange := "mtpelerin"
	buyPrice := snapshot.AscendEXPrice.Ask
	sellPrice := snapshot.MtPelerinPrice.Bid

	// Estimate profit for default trade amount (e.g., $250)
	defaultAmount := 250.0
	estimatedProfit, err := od.spreadCalculator.EstimateProfit(buyPrice, sellPrice, defaultAmount)
	if err != nil {
		return nil, fmt.Errorf("estimating profit: %w", err)
	}

	// Calculate confidence score
	confidence := od.calculateConfidence(snapshot, spreadNet)

	// Check minimum confidence
	if confidence < od.minConfidence {
		log.Debug().
			Float64("confidence", confidence).
			Float64("min_confidence", od.minConfidence).
			Msg("confidence too low - no opportunity")
		return nil, nil
	}

	// Create opportunity event
	opportunity := &models.OpportunityEvent{
		EventID:         uuid.New().String(),
		Symbol:          snapshot.AscendEXPrice.Symbol,
		Spread:          spreadNet + (2 * od.spreadCalculator.tradingFeePercent), // Raw spread
		SpreadNet:       spreadNet,
		BuyExchange:     buyExchange,
		SellExchange:    sellExchange,
		BuyPrice:        buyPrice,
		SellPrice:       sellPrice,
		EstimatedProfit: estimatedProfit,
		Amount:          defaultAmount,
		DetectedAt:      time.Now().UTC(),
		Confidence:      confidence,
		Snapshot:        *snapshot,
	}

	log.Info().
		Str("event_id", opportunity.EventID).
		Str("symbol", opportunity.Symbol).
		Float64("spread_net", spreadNet).
		Float64("estimated_profit", estimatedProfit).
		Float64("confidence", confidence).
		Msg("opportunity detected")

	return opportunity, nil
}

// calculateConfidence calculates a confidence score for the opportunity.
// Factors: price freshness, volume, spread magnitude, price stability.
func (od *OpportunityDetector) calculateConfidence(snapshot *models.PriceSnapshot, spreadNet float64) float64 {
	score := 1.0

	// Factor 1: Price freshness (reduce confidence for older prices)
	maxAge := 10 * time.Second
	ascendexAge := time.Since(snapshot.AscendEXPrice.Timestamp)
	mtpelerinAge := time.Since(snapshot.MtPelerinPrice.Timestamp)

	if ascendexAge > maxAge {
		score *= 0.8
	}
	if mtpelerinAge > maxAge {
		score *= 0.8
	}

	// Factor 2: Spread magnitude (higher spread = higher confidence, up to a point)
	if spreadNet > 3.0 {
		// Very high spread may be suspicious (data error?)
		score *= 0.7
	} else if spreadNet > 2.0 {
		// Good spread
		score *= 1.0
	} else {
		// Marginal spread
		score *= 0.9
	}

	// Factor 3: Volume (higher volume = more confidence)
	minVolume := 10000.0 // $10k minimum daily volume
	if snapshot.AscendEXPrice.Volume24h < minVolume {
		score *= 0.8
	}
	if snapshot.MtPelerinPrice.Volume24h < minVolume {
		score *= 0.8
	}

	// Clamp score to [0.0, 1.0]
	if score > 1.0 {
		score = 1.0
	}
	if score < 0.0 {
		score = 0.0
	}

	return score
}
```

### Price Monitor Service Implementation

**Main Price Monitor Service:**

```go
// internal/monitoring/price_monitor.go
package monitoring

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/marcel/bot_Abritage/internal/cache"
	"github.com/marcel/bot_Abritage/internal/events"
	"github.com/marcel/bot_Abritage/internal/exchanges/ascendex"
	"github.com/marcel/bot_Abritage/internal/exchanges/mtpelerin"
	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/rs/zerolog/log"
)

// PriceMonitor monitors prices and detects arbitrage opportunities.
type PriceMonitor struct {
	// Configuration
	symbol           string
	pollingInterval  time.Duration

	// Exchange clients
	ascendexClient   *ascendex.Client
	mtpelerinClient  *mtpelerin.Client

	// Components
	priceCache       *cache.PriceCache
	spreadCalculator *SpreadCalculator
	opportunityDetector *OpportunityDetector
	eventBus         *events.EventBus

	// State
	running          bool
	paused           bool
	mu               sync.RWMutex

	// Context and cancellation
	ctx              context.Context
	cancel           context.CancelFunc
	wg               sync.WaitGroup

	// Metrics
	pricesFetched    int64
	opportunitiesDetected int64
	errors           int64
}

// NewPriceMonitor creates a new price monitor.
func NewPriceMonitor(
	symbol string,
	pollingInterval time.Duration,
	ascendexClient *ascendex.Client,
	mtpelerinClient *mtpelerin.Client,
	priceCache *cache.PriceCache,
	spreadCalc *SpreadCalculator,
	opportunityDetector *OpportunityDetector,
	eventBus *events.EventBus,
) *PriceMonitor {
	return &PriceMonitor{
		symbol:              symbol,
		pollingInterval:     pollingInterval,
		ascendexClient:      ascendexClient,
		mtpelerinClient:     mtpelerinClient,
		priceCache:          priceCache,
		spreadCalculator:    spreadCalc,
		opportunityDetector: opportunityDetector,
		eventBus:            eventBus,
		running:             false,
		paused:              false,
	}
}

// Start begins price monitoring.
func (pm *PriceMonitor) Start(ctx context.Context) error {
	pm.mu.Lock()
	if pm.running {
		pm.mu.Unlock()
		return fmt.Errorf("price monitor already running")
	}
	pm.running = true
	pm.paused = false
	pm.ctx, pm.cancel = context.WithCancel(ctx)
	pm.mu.Unlock()

	log.Info().
		Str("symbol", pm.symbol).
		Dur("polling_interval", pm.pollingInterval).
		Msg("price monitor started")

	// Start monitoring goroutine
	pm.wg.Add(1)
	go pm.monitoringLoop()

	return nil
}

// Stop stops price monitoring gracefully.
func (pm *PriceMonitor) Stop() error {
	pm.mu.Lock()
	if !pm.running {
		pm.mu.Unlock()
		return fmt.Errorf("price monitor not running")
	}
	pm.running = false
	pm.cancel()
	pm.mu.Unlock()

	// Wait for monitoring loop to finish
	pm.wg.Wait()

	log.Info().
		Str("symbol", pm.symbol).
		Int64("prices_fetched", pm.pricesFetched).
		Int64("opportunities_detected", pm.opportunitiesDetected).
		Int64("errors", pm.errors).
		Msg("price monitor stopped")

	return nil
}

// Pause pauses price monitoring.
func (pm *PriceMonitor) Pause() error {
	pm.mu.Lock()
	defer pm.mu.Unlock()

	if !pm.running {
		return fmt.Errorf("price monitor not running")
	}

	pm.paused = true

	log.Info().
		Str("symbol", pm.symbol).
		Msg("price monitor paused")

	return nil
}

// Resume resumes price monitoring.
func (pm *PriceMonitor) Resume() error {
	pm.mu.Lock()
	defer pm.mu.Unlock()

	if !pm.running {
		return fmt.Errorf("price monitor not running")
	}

	pm.paused = false

	log.Info().
		Str("symbol", pm.symbol).
		Msg("price monitor resumed")

	return nil
}

// monitoringLoop is the main monitoring loop.
func (pm *PriceMonitor) monitoringLoop() {
	defer pm.wg.Done()

	ticker := time.NewTicker(pm.pollingInterval)
	defer ticker.Stop()

	for {
		select {
		case <-pm.ctx.Done():
			log.Debug().Msg("monitoring loop context cancelled")
			return

		case <-ticker.C:
			// Check if paused
			pm.mu.RLock()
			paused := pm.paused
			pm.mu.RUnlock()

			if paused {
				log.Debug().Msg("monitoring paused - skipping cycle")
				continue
			}

			// Execute monitoring cycle
			if err := pm.monitoringCycle(); err != nil {
				pm.errors++
				log.Error().
					Err(err).
					Int64("error_count", pm.errors).
					Msg("monitoring cycle failed")
			}
		}
	}
}

// monitoringCycle executes one monitoring cycle.
func (pm *PriceMonitor) monitoringCycle() error {
	ctx, cancel := context.WithTimeout(pm.ctx, pm.pollingInterval)
	defer cancel()

	// Fetch prices concurrently
	snapshot, err := pm.fetchPriceSnapshot(ctx)
	if err != nil {
		return fmt.Errorf("fetching price snapshot: %w", err)
	}

	pm.pricesFetched += 2

	// Validate snapshot
	if err := snapshot.Validate(); err != nil {
		return fmt.Errorf("invalid price snapshot: %w", err)
	}

	// Detect opportunity
	opportunity, err := pm.opportunityDetector.DetectOpportunity(snapshot)
	if err != nil {
		return fmt.Errorf("detecting opportunity: %w", err)
	}

	// Publish opportunity if found
	if opportunity != nil {
		pm.opportunitiesDetected++

		if err := pm.eventBus.PublishOpportunity(ctx, opportunity); err != nil {
			return fmt.Errorf("publishing opportunity: %w", err)
		}
	}

	return nil
}

// fetchPriceSnapshot fetches prices from both exchanges concurrently.
func (pm *PriceMonitor) fetchPriceSnapshot(ctx context.Context) (*models.PriceSnapshot, error) {
	var (
		ascendexPrice  *models.Price
		mtpelerinPrice *models.Price
		ascendexErr    error
		mtpelerinErr   error
		wg             sync.WaitGroup
	)

	// Fetch AscendEX price
	wg.Add(1)
	go func() {
		defer wg.Done()
		ascendexPrice, ascendexErr = pm.fetchPriceWithCache(ctx, "ascendex", pm.ascendexClient)
	}()

	// Fetch Mt Pelerin price
	wg.Add(1)
	go func() {
		defer wg.Done()
		mtpelerinPrice, mtpelerinErr = pm.fetchPriceWithCache(ctx, "mtpelerin", pm.mtpelerinClient)
	}()

	// Wait for both fetches
	wg.Wait()

	// Check errors
	if ascendexErr != nil {
		return nil, fmt.Errorf("AscendEX price fetch: %w", ascendexErr)
	}
	if mtpelerinErr != nil {
		return nil, fmt.Errorf("Mt Pelerin price fetch: %w", mtpelerinErr)
	}

	// Create snapshot
	snapshot := &models.PriceSnapshot{
		AscendEXPrice:  ascendexPrice,
		MtPelerinPrice: mtpelerinPrice,
		SnapshotTime:   time.Now().UTC(),
		IsValid:        true,
	}

	return snapshot, nil
}

// fetchPriceWithCache fetches price with cache fallback.
func (pm *PriceMonitor) fetchPriceWithCache(ctx context.Context, exchange string, client interface{}) (*models.Price, error) {
	// Try cache first
	cachedPrice, err := pm.priceCache.GetPrice(ctx, exchange, pm.symbol)
	if err != nil {
		log.Warn().
			Err(err).
			Str("exchange", exchange).
			Msg("cache lookup failed")
	}
	if cachedPrice != nil {
		return cachedPrice, nil
	}

	// Cache miss - fetch from API
	var price *models.Price
	switch exchange {
	case "ascendex":
		price, err = client.(*ascendex.Client).GetPrice(ctx, pm.symbol)
	case "mtpelerin":
		price, err = client.(*mtpelerin.Client).GetPrice(ctx, pm.symbol)
	default:
		return nil, fmt.Errorf("unknown exchange: %s", exchange)
	}

	if err != nil {
		return nil, fmt.Errorf("API fetch failed: %w", err)
	}

	// Cache the price
	if err := pm.priceCache.SetPrice(ctx, price); err != nil {
		log.Warn().
			Err(err).
			Str("exchange", exchange).
			Msg("failed to cache price")
	}

	return price, nil
}

// GetMetrics returns monitoring metrics.
func (pm *PriceMonitor) GetMetrics() (pricesFetched int64, opportunitiesDetected int64, errors int64) {
	pm.mu.RLock()
	defer pm.mu.RUnlock()
	return pm.pricesFetched, pm.opportunitiesDetected, pm.errors
}
```

### Event Bus Implementation

**Go Channels Event Bus:**

```go
// internal/events/event_bus.go
package events

import (
	"context"
	"fmt"
	"time"

	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/rs/zerolog/log"
)

const (
	opportunityChannelBuffer = 100
	publishTimeout          = 5 * time.Second
)

// EventBus handles event publishing and subscription using Go channels.
type EventBus struct {
	opportunityCh chan models.OpportunityEvent
	subscribers   []chan<- models.OpportunityEvent
}

// NewEventBus creates a new event bus.
func NewEventBus() *EventBus {
	return &EventBus{
		opportunityCh: make(chan models.OpportunityEvent, opportunityChannelBuffer),
		subscribers:   make([]chan<- models.OpportunityEvent, 0),
	}
}

// PublishOpportunity publishes an opportunity event.
func (eb *EventBus) PublishOpportunity(ctx context.Context, event *models.OpportunityEvent) error {
	// Create timeout context
	ctx, cancel := context.WithTimeout(ctx, publishTimeout)
	defer cancel()

	// Publish with timeout protection
	select {
	case eb.opportunityCh <- *event:
		log.Debug().
			Str("event_id", event.EventID).
			Str("symbol", event.Symbol).
			Float64("spread_net", event.SpreadNet).
			Msg("opportunity event published")
		return nil

	case <-ctx.Done():
		return fmt.Errorf("publish timeout: channel full")
	}
}

// SubscribeOpportunities returns a read-only channel for opportunity events.
func (eb *EventBus) SubscribeOpportunities() <-chan models.OpportunityEvent {
	return eb.opportunityCh
}

// Close closes the event bus.
func (eb *EventBus) Close() {
	close(eb.opportunityCh)
	log.Info().Msg("event bus closed")
}
```

### Unit Tests

**Spread Calculator Tests:**

```go
// internal/monitoring/spread_calculator_test.go
package monitoring

import (
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestCalculateSpread(t *testing.T) {
	calc := NewSpreadCalculator(0.1) // 0.1% trading fee

	tests := []struct {
		name      string
		buyPrice  float64
		sellPrice float64
		want      float64
		wantErr   bool
	}{
		{
			name:      "positive spread",
			buyPrice:  100.0,
			sellPrice: 102.0,
			want:      2.0, // 2% spread
			wantErr:   false,
		},
		{
			name:      "small positive spread",
			buyPrice:  100.0,
			sellPrice: 101.5,
			want:      1.5, // 1.5% spread
			wantErr:   false,
		},
		{
			name:      "negative spread",
			buyPrice:  100.0,
			sellPrice: 98.0,
			want:      -2.0, // -2% spread
			wantErr:   false,
		},
		{
			name:      "zero spread",
			buyPrice:  100.0,
			sellPrice: 100.0,
			want:      0.0,
			wantErr:   false,
		},
		{
			name:      "invalid buy price (zero)",
			buyPrice:  0.0,
			sellPrice: 100.0,
			want:      0.0,
			wantErr:   true,
		},
		{
			name:      "invalid sell price (negative)",
			buyPrice:  100.0,
			sellPrice: -50.0,
			want:      0.0,
			wantErr:   true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := calc.CalculateSpread(tt.buyPrice, tt.sellPrice)

			if tt.wantErr {
				assert.Error(t, err)
			} else {
				require.NoError(t, err)
				assert.InDelta(t, tt.want, got, 0.01)
			}
		})
	}
}

func TestCalculateSpreadNet(t *testing.T) {
	tradingFee := 0.1 // 0.1% per trade
	calc := NewSpreadCalculator(tradingFee)

	tests := []struct {
		name      string
		buyPrice  float64
		sellPrice float64
		want      float64
		wantErr   bool
	}{
		{
			name:      "spread above fees",
			buyPrice:  100.0,
			sellPrice: 102.0,
			want:      1.8, // 2.0% - 0.2% fees = 1.8%
			wantErr:   false,
		},
		{
			name:      "spread equals fees",
			buyPrice:  100.0,
			sellPrice: 100.2,
			want:      0.0, // 0.2% - 0.2% fees = 0.0%
			wantErr:   false,
		},
		{
			name:      "spread below fees",
			buyPrice:  100.0,
			sellPrice: 100.1,
			want:      -0.1, // 0.1% - 0.2% fees = -0.1%
			wantErr:   false,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := calc.CalculateSpreadNet(tt.buyPrice, tt.sellPrice)

			if tt.wantErr {
				assert.Error(t, err)
			} else {
				require.NoError(t, err)
				assert.InDelta(t, tt.want, got, 0.01)
			}
		})
	}
}

func TestEstimateProfit(t *testing.T) {
	calc := NewSpreadCalculator(0.1) // 0.1% trading fee

	tests := []struct {
		name      string
		buyPrice  float64
		sellPrice float64
		amountUSD float64
		wantProfit float64
		wantErr   bool
	}{
		{
			name:       "profitable trade",
			buyPrice:   100.0,
			sellPrice:  102.0,
			amountUSD:  1000.0,
			wantProfit: 18.0, // ~$18 profit after fees
			wantErr:    false,
		},
		{
			name:       "breakeven trade",
			buyPrice:   100.0,
			sellPrice:  100.2,
			amountUSD:  1000.0,
			wantProfit: 0.0,
			wantErr:    false,
		},
		{
			name:       "loss trade",
			buyPrice:   100.0,
			sellPrice:  99.0,
			amountUSD:  1000.0,
			wantProfit: -12.0, // Loss
			wantErr:    false,
		},
		{
			name:       "invalid amount (zero)",
			buyPrice:   100.0,
			sellPrice:  102.0,
			amountUSD:  0.0,
			wantProfit: 0.0,
			wantErr:    true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := calc.EstimateProfit(tt.buyPrice, tt.sellPrice, tt.amountUSD)

			if tt.wantErr {
				assert.Error(t, err)
			} else {
				require.NoError(t, err)
				assert.InDelta(t, tt.wantProfit, got, 1.0) // Allow $1 tolerance
			}
		})
	}
}
```

### Integration Tests

**Full Monitoring Flow Integration Test:**

```go
//go:build integration
// +build integration

package integration

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/cache"
	"github.com/marcel/bot_Abritage/internal/events"
	"github.com/marcel/bot_Abritage/internal/exchanges"
	"github.com/marcel/bot_Abritage/internal/monitoring"
)

func TestPriceMonitor_FullFlow(t *testing.T) {
	// Setup test components
	rateLimiterAscendEX := exchanges.NewRateLimiter("ascendex", 20)
	rateLimiterMtPelerin := exchanges.NewRateLimiter("mtpelerin", 5)

	ascendexClient, err := ascendex.NewClient(rateLimiterAscendEX)
	require.NoError(t, err)

	mtpelerinClient, err := mtpelerin.NewClient(rateLimiterMtPelerin)
	require.NoError(t, err)

	priceCache, err := cache.NewPriceCache("localhost:6379", 10*time.Second)
	require.NoError(t, err)
	defer priceCache.Close()

	spreadCalc := monitoring.NewSpreadCalculator(0.1)
	opportunityDetector := monitoring.NewOpportunityDetector(spreadCalc, 1.5)
	eventBus := events.NewEventBus()
	defer eventBus.Close()

	// Create price monitor
	monitor := monitoring.NewPriceMonitor(
		"xDai/USDT",
		5*time.Second,
		ascendexClient,
		mtpelerinClient,
		priceCache,
		spreadCalc,
		opportunityDetector,
		eventBus,
	)

	// Start monitoring
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	err = monitor.Start(ctx)
	require.NoError(t, err)

	// Subscribe to opportunities
	opportunityCh := eventBus.SubscribeOpportunities()

	// Wait for at least one monitoring cycle
	time.Sleep(7 * time.Second)

	// Check metrics
	pricesFetched, opportunitiesDetected, errors := monitor.GetMetrics()
	assert.Greater(t, pricesFetched, int64(0), "should have fetched prices")

	// Optional: Check if opportunity was detected
	select {
	case opportunity := <-opportunityCh:
		t.Logf("Opportunity detected: %+v", opportunity)
		assert.Equal(t, "xDai/USDT", opportunity.Symbol)
		assert.Greater(t, opportunity.SpreadNet, 0.0)
	case <-time.After(1 * time.Second):
		t.Log("No opportunity detected in this cycle (expected if spread too low)")
	}

	// Stop monitoring
	err = monitor.Stop()
	require.NoError(t, err)

	t.Logf("Monitoring completed - prices: %d, opportunities: %d, errors: %d",
		pricesFetched, opportunitiesDetected, errors)
}

func TestRateLimiter_Behavior(t *testing.T) {
	rateLimiter := exchanges.NewRateLimiter("test", 5) // 5 requests per second

	ctx := context.Background()

	// Burst test - should allow 10 requests immediately (bucket size = 2x rate)
	for i := 0; i < 10; i++ {
		err := rateLimiter.Wait(ctx)
		require.NoError(t, err)
	}

	// 11th request should block briefly
	start := time.Now()
	err := rateLimiter.Wait(ctx)
	require.NoError(t, err)
	elapsed := time.Since(start)

	assert.Greater(t, elapsed, 100*time.Millisecond, "should have waited for token refill")
}
```

### Manual Testing Script

**scripts/test_price_monitoring.sh:**

```bash
#!/bin/bash
# Manual testing script for price monitoring

set -e

echo "=== Testing Price Monitoring ==="
echo

# Setup environment
export ASCENDEX_API_KEY="test_key_ascendex"
export ASCENDEX_API_SECRET="test_secret_ascendex"
export MTPELERIN_API_KEY="test_key_mtpelerin"
export MTPELERIN_API_SECRET="test_secret_mtpelerin"

# Test 1: Start price monitoring
echo "Test 1: Start price monitoring"
botctl start
sleep 5
echo "✓ Price monitoring started"
echo

# Test 2: Check monitoring logs
echo "Test 2: Check monitoring logs for price fetches"
tail -n 20 ~/.bot-abritage/logs/bot.log | grep "price fetched"
echo

# Test 3: Check opportunity detection logs
echo "Test 3: Check opportunity detection logs"
tail -n 20 ~/.bot-abritage/logs/bot.log | grep "opportunity detected"
echo

# Test 4: Verify cache operations
echo "Test 4: Verify Redis cache operations"
redis-cli KEYS "price:*"
echo

# Test 5: Check monitoring metrics
echo "Test 5: Check monitoring metrics"
botctl status --json | jq '.monitoring_metrics'
echo

# Test 6: Pause and resume monitoring
echo "Test 6: Pause and resume monitoring"
botctl pause
sleep 3
echo "Monitoring paused - no price fetches should occur"
sleep 5
botctl resume
echo "Monitoring resumed"
echo

# Test 7: Trigger rate limit warning (if possible)
echo "Test 7: Monitor rate limiting behavior"
tail -f ~/.bot-abritage/logs/bot.log | grep -i "rate limit"
echo

# Cleanup
echo "Cleanup: Stopping monitoring"
botctl stop

echo "=== All tests completed ==="
```

### Configuration

**Add monitoring section to config.yaml:**

```yaml
# Monitoring Configuration
monitoring:
  # Polling interval for price checks (seconds)
  polling_interval_seconds: 5

  # Profitability threshold (minimum spread %)
  profitability_threshold_percent: 1.5

  # API timeout (seconds)
  max_api_timeout_seconds: 5

  # Cache TTL (seconds)
  cache_ttl_seconds: 10

  # Rate limits
  rate_limit_ascendex: 20  # requests per second
  rate_limit_mtpelerin: 5   # requests per second

  # Trading pair
  symbol: "xDai/USDT"

  # Trading fee percentage (per trade)
  trading_fee_percent: 0.1  # 0.1%
```

### Critical Go Patterns

**🚨 PRICE MONITORING GOLDEN RULES:**

1. **ALWAYS use context.WithTimeout** → All API calls have 5-second timeout
2. **ALWAYS use goroutines for concurrent fetching** → Fetch both exchanges in parallel
3. **ALWAYS use typed channels** → `chan OpportunityEvent` (NEVER `chan interface{}`)
4. **ALWAYS validate prices before use** → Check positive, non-zero, fresh timestamps
5. **ALWAYS handle rate limits** → Token bucket algorithm, 60s pause on 429
6. **ALWAYS cache prices** → Redis with 10s TTL, reduce API load
7. **ALWAYS calculate net spread** → Account for trading fees in profitability
8. **ALWAYS log opportunity detection** → INFO level for all detected opportunities
9. **NEVER block on channel publish** → Use timeout context for event bus
10. **NEVER ignore API errors** → Wrap errors with context, increment metrics

### References

**Story Source:**
- Epic 5, Story 5.1: `_bmad-output/planning-artifacts/epics.md` lines 1260-1296

**Functional Requirements:**
- **FR8:** Détection auto opportunités Route #1 (xDai/USDT)

**Non-Functional Requirements:**
- **NFR-PERF-1:** Latence détection opportunités ≤5s (cible <2s)
- **NFR-PERF-4:** API timeout 5s max, pause si latence moyenne >3s
- **NFR-INT-1:** Respect strict rate limits API (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)
- **NFR-INT-2:** Safe mode si échecs API >20%
- **NFR-INT-3:** Validation schemas API responses (éviter données corrompues)

**Architecture Requirements:**
- **ARCH-8:** Redis Usage Patterns (cache + distributed locks)
- **ARCH-12:** Inter-Service Communication (Channels Go - type-safe, in-memory, fast)
- **ARCH-17:** Concurrency (Goroutines natives, Channels, Context pour cancellation/timeouts)

**Dependencies:**
- Story 1.1: Project structure & Go module initialization
- Story 1.4: Secrets management (API keys from env vars)
- Story 2.1: Daemon service architecture (integration point)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Concurrency patterns (goroutines, channels, context)
- Error handling (wrapping with context)
- API timeout handling (context.WithTimeout)
- Rate limiting (token bucket algorithm)

**External Documentation:**
- [Go Concurrency Patterns](https://go.dev/blog/pipelines)
- [Context Package](https://pkg.go.dev/context)
- [Redis Go Client](https://github.com/go-redis/redis)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/models/price.go (price data structures)
- internal/exchanges/ascendex/client.go (AscendEX API client)
- internal/exchanges/mtpelerin/client.go (Mt Pelerin API client)
- internal/exchanges/ratelimiter.go (rate limiter implementation)
- internal/cache/price_cache.go (Redis price cache)
- internal/monitoring/spread_calculator.go (spread calculation)
- internal/monitoring/opportunity_detector.go (opportunity detection)
- internal/monitoring/price_monitor.go (main monitoring service)
- internal/events/event_bus.go (Go channels event bus)
- internal/monitoring/spread_calculator_test.go (unit tests)
- tests/integration/price_monitoring_test.go (integration tests)
- scripts/test_price_monitoring.sh (manual testing script)
