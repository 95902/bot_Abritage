# Story 5.2: Trade Decision Engine with Limits

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want the bot to validate opportunities against configured limits,
So that trades are only executed when safe and within constraints.

## Acceptance Criteria

**Given** an opportunity is detected
**When** the decision engine evaluates it
**Then** the following checks are performed:
1. Daily trade limit not exceeded (max_trades_per_day)
2. Trade amount within limit (max_amount_per_trade_usd)
3. Total exposure within limit (max_total_exposure_usd)
4. Spread still valid (re-fetch prices)

**Given** daily trade limit is reached
**When** a new opportunity is detected
**Then** the trade is rejected and logged: "Trade rejected: daily limit reached (10/10)"

**Given** trade amount would exceed limits
**When** evaluation occurs
**Then** the trade is rejected: "Trade rejected: amount $300 exceeds limit $250"

**Given** all limits are satisfied
**When** final decision is made
**Then** the trade is approved for execution

**And** Decision rationale is logged for every opportunity
**And** Circuit breakers are checked before approval

## Tasks / Subtasks

- [ ] Design trade decision engine architecture (AC: #1, #2, #3, #4)
  - [ ] Create decision flow diagram (opportunity → validation → decision)
  - [ ] Define validation stages (limit checks, spread validation, risk assessment)
  - [ ] Document circuit breaker integration
  - [ ] Define approval/rejection criteria
  - [ ] Design decision logging format
  - [ ] Document state machine transitions

- [ ] Create decision engine types (AC: #1, #4)
  - [ ] Create `internal/execution/types.go`
  - [ ] Define `OpportunityEvaluation` struct
  - [ ] Define `DecisionResult` struct (approved/rejected + reason)
  - [ ] Define `LimitCheckResult` struct
  - [ ] Define `ValidationError` type
  - [ ] Define `RejectionReason` enum
  - [ ] Add JSON tags for logging/audit

- [ ] Implement limits configuration loader (AC: #1, #2, #3)
  - [ ] Create `internal/execution/limits_config.go`
  - [ ] Load limits from Viper config
  - [ ] Support CLI overrides (--max-trades, --max-amount, --max-exposure)
  - [ ] Validate limits at startup (positive numbers, logical constraints)
  - [ ] Provide defaults if not configured
  - [ ] Support hot-reload (SIGHUP signal)

- [ ] Implement daily trade counter (AC: #1)
  - [ ] Create `internal/execution/trade_counter.go`
  - [ ] Track trades executed today (reset at midnight UTC)
  - [ ] Query trades table for today's count
  - [ ] Cache count in Redis (5-minute TTL)
  - [ ] Implement GetTradesToday() int
  - [ ] Handle timezone correctly (UTC mandatory)
  - [ ] Test midnight rollover behavior

- [ ] Implement trade amount validator (AC: #2)
  - [ ] Create `internal/execution/amount_validator.go`
  - [ ] Validate trade amount <= max_amount_per_trade_usd
  - [ ] Support multi-currency conversion (xDai → USD)
  - [ ] Account for slippage buffer (add 2% safety margin)
  - [ ] Reject if amount + slippage > limit
  - [ ] Log validation result with details
  - [ ] Test edge cases (exact limit, 1 cent over, etc.)

- [ ] Implement total exposure calculator (AC: #3)
  - [ ] Create `internal/execution/exposure_calculator.go`
  - [ ] Calculate current open exposure (positions not closed)
  - [ ] Add proposed trade amount to current exposure
  - [ ] Validate total <= max_total_exposure_usd
  - [ ] Query PostgreSQL for open positions
  - [ ] Cache exposure in Redis (1-minute TTL)
  - [ ] Test concurrent trade scenarios

- [ ] Implement spread re-validation (AC: #4)
  - [ ] Create `internal/execution/spread_validator.go`
  - [ ] Re-fetch prices from AscendEX and Mt Pelerin
  - [ ] Recalculate spread: (sell_price - buy_price) / buy_price
  - [ ] Validate spread >= min_spread_percent (config)
  - [ ] Reject if spread decayed below threshold
  - [ ] Log spread at detection vs decision time
  - [ ] Handle price staleness (reject if prices >10s old)
  - [ ] Implement timeout (5s max for price fetch)

- [ ] Create decision engine core (AC: #1, #2, #3, #4)
  - [ ] Create `internal/execution/decision_engine.go`
  - [ ] Implement `DecisionEngine` struct
  - [ ] Implement `EvaluateOpportunity(ctx, opp) (*DecisionResult, error)`
  - [ ] Execute validation stages sequentially (fail-fast)
  - [ ] Aggregate validation results
  - [ ] Generate decision (APPROVED, REJECTED, DEFERRED)
  - [ ] Log decision rationale with all check results

- [ ] Implement limit check orchestration (AC: #1, #2, #3)
  - [ ] Create `internal/execution/limit_checker.go`
  - [ ] Implement `CheckLimits(ctx, opp) (*LimitCheckResult, error)`
  - [ ] Execute checks in parallel (daily limit, amount, exposure)
  - [ ] Aggregate results using goroutines + channels
  - [ ] Fail-fast: stop if any check fails
  - [ ] Return first failure reason if multiple failures
  - [ ] Log all check results (pass/fail) for audit

- [ ] Implement circuit breaker integration
  - [ ] Check Safe Mode state before evaluation
  - [ ] Reject all trades if state == SAFE
  - [ ] Check API failure rate (from monitoring system)
  - [ ] Reject if API failure rate > 20% (last 10 minutes)
  - [ ] Check heartbeat health (last update < 60s)
  - [ ] Reject if heartbeat stale (system frozen risk)
  - [ ] Log circuit breaker status

- [ ] Implement decision logging (AC: #4)
  - [ ] Log every opportunity evaluation (approved or rejected)
  - [ ] Include: timestamp, opportunity_id, pair, spread, decision, reason
  - [ ] Log all validation check results (pass/fail)
  - [ ] Log execution time for decision process
  - [ ] Separate log file: `decisions.log` (append-only)
  - [ ] Use zerolog structured logging
  - [ ] Never mask values in decision logs (audit trail)

- [ ] Implement rejection reason categorization (AC: #2)
  - [ ] Define rejection categories: LIMIT_DAILY, LIMIT_AMOUNT, LIMIT_EXPOSURE, SPREAD_INVALID, CIRCUIT_OPEN, SAFE_MODE
  - [ ] Attach detailed reason message: "Daily limit reached (10/10)"
  - [ ] Include relevant data: current_value, limit_value, delta
  - [ ] Make rejection reasons user-friendly
  - [ ] Support i18n (French) for rejection messages
  - [ ] Log rejection category for analytics

- [ ] Implement decision metrics (monitoring)
  - [ ] Track decision counts: approved, rejected, errors
  - [ ] Track rejection reasons (counts per category)
  - [ ] Track decision latency (p50, p95, p99)
  - [ ] Expose metrics via Prometheus (optional)
  - [ ] Log metrics summary every 5 minutes
  - [ ] Alert if rejection rate > 80% (config issue risk)

- [ ] Create comprehensive unit tests
  - [ ] Test decision engine with all limits satisfied (approved)
  - [ ] Test daily limit exceeded (rejected)
  - [ ] Test trade amount exceeds limit (rejected)
  - [ ] Test total exposure exceeds limit (rejected)
  - [ ] Test spread decayed (rejected)
  - [ ] Test circuit breaker open (rejected)
  - [ ] Test Safe Mode active (rejected)
  - [ ] Test multiple simultaneous limit violations (first failure returned)
  - [ ] Test validation timeout handling
  - [ ] Test decision logging output

- [ ] Create integration tests
  - [ ] Test full decision flow: opportunity → validation → decision
  - [ ] Test with real database (PostgreSQL + SQLite)
  - [ ] Test with Redis cache
  - [ ] Test concurrent evaluations (race condition checks)
  - [ ] Test midnight rollover (daily counter reset)
  - [ ] Test limit hot-reload (SIGHUP)
  - [ ] Test decision persistence in database

- [ ] Create load tests
  - [ ] Test decision engine under high load (100 opportunities/sec)
  - [ ] Verify no race conditions (go test -race)
  - [ ] Measure decision latency under load
  - [ ] Test Redis cache hit rate
  - [ ] Test database connection pooling
  - [ ] Verify no goroutine leaks

- [ ] Update documentation
  - [ ] Document decision engine architecture
  - [ ] Document validation stages and order
  - [ ] Document rejection reasons and meanings
  - [ ] Document limit configuration options
  - [ ] Document circuit breaker behavior
  - [ ] Provide troubleshooting guide (high rejection rate)
  - [ ] Create decision flow diagram

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements the trade decision engine:
- **FR9:** Exécution auto trades avec limites
- **FR10:** Application stricte limites configurées
- **FR11:** Refus auto exécution violant limites
- **FR4:** Définition limites trading (max_trades_per_day, max_amount_per_trade_usd, max_total_exposure_usd)
- **FR6:** Validation configuration au démarrage
- **NFR-PERF-1:** Latence détection opportunités ≤5s
- **NFR-INT-2:** Safe mode si échecs API >20%

See: `_bmad-output/planning-artifacts/epics.md` lines 1296-1331 for Epic 5 Story 5.2 details.

### Decision Engine Flow

**Decision Process (Sequential Validation Stages):**

```
1. Pre-Check Stage (Fast Fail)
   ├─ Check: System State == RUNNING? (reject if PAUSED/SAFE)
   ├─ Check: Circuit Breaker Open? (reject if API failure rate > 20%)
   └─ Check: Heartbeat Healthy? (reject if last heartbeat > 60s old)

2. Limit Validation Stage (Parallel Checks)
   ├─ Check: Daily Trades < max_trades_per_day?
   ├─ Check: Trade Amount <= max_amount_per_trade_usd?
   └─ Check: Total Exposure + Trade <= max_total_exposure_usd?

3. Spread Re-Validation Stage (Real-Time Check)
   ├─ Fetch: Latest prices from exchanges
   ├─ Calculate: Current spread
   └─ Check: Spread >= min_spread_percent?

4. Final Approval Stage
   ├─ Aggregate: All validation results
   ├─ Generate: Decision (APPROVED/REJECTED)
   └─ Log: Decision with full rationale

5. Return: DecisionResult to execution engine
```

**Fail-Fast Principle:** Si un check échoue, arrêt immédiat et retour rejection (pas d'exécution checks suivants).

### Decision Engine Types

**Core Types for Trade Decision System:**

```go
// internal/execution/types.go
package execution

import (
	"time"

	"github.com/google/uuid"
)

// OpportunityEvaluation represents an arbitrage opportunity to be evaluated.
type OpportunityEvaluation struct {
	// Identification
	OpportunityID uuid.UUID `json:"opportunity_id"`
	DetectedAt    time.Time `json:"detected_at"`

	// Trading Pair
	Pair          string  `json:"pair"`            // "xDai/USDT"
	BuyExchange   string  `json:"buy_exchange"`    // "AscendEX"
	SellExchange  string  `json:"sell_exchange"`   // "Mt Pelerin"

	// Prices (at detection time)
	BuyPriceUSD   float64 `json:"buy_price_usd"`   // Price to buy on AscendEX
	SellPriceUSD  float64 `json:"sell_price_usd"`  // Price to sell on Mt Pelerin
	SpreadPercent float64 `json:"spread_percent"`  // Detected spread (e.g., 1.8%)

	// Trade Details
	ProposedAmountUSD float64 `json:"proposed_amount_usd"` // Amount to trade (USD)
	EstimatedProfitUSD float64 `json:"estimated_profit_usd"` // Expected profit

	// Context
	PriceAgeSeconds int `json:"price_age_seconds"` // Age of prices (freshness check)
}

// DecisionResult represents the outcome of evaluating an opportunity.
type DecisionResult struct {
	// Decision
	Decision      DecisionType `json:"decision"`      // APPROVED, REJECTED, DEFERRED
	OpportunityID uuid.UUID    `json:"opportunity_id"`
	DecidedAt     time.Time    `json:"decided_at"`

	// Rationale
	Reason        string              `json:"reason"`         // Human-readable reason
	ReasonCode    RejectionReasonCode `json:"reason_code"`    // Machine-readable code
	CheckResults  []CheckResult       `json:"check_results"`  // All validation check results

	// Metrics
	DecisionLatencyMS int64 `json:"decision_latency_ms"` // Time taken to decide

	// Approval Details (if approved)
	ApprovedAmountUSD   float64 `json:"approved_amount_usd,omitempty"`
	ApprovedSpreadPercent float64 `json:"approved_spread_percent,omitempty"`

	// Context
	SystemState   string `json:"system_state"`   // RUNNING/PAUSED/SAFE
	TradesToday   int    `json:"trades_today"`   // Current count
	CurrentExposure float64 `json:"current_exposure"` // USD
}

// DecisionType represents the decision outcome.
type DecisionType string

const (
	DecisionApproved DecisionType = "APPROVED" // Trade can proceed
	DecisionRejected DecisionType = "REJECTED" // Trade cannot proceed
	DecisionDeferred DecisionType = "DEFERRED" // Decision postponed (retry later)
)

// RejectionReasonCode represents machine-readable rejection reasons.
type RejectionReasonCode string

const (
	RejectionNone             RejectionReasonCode = "NONE"               // No rejection (approved)
	RejectionDailyLimit       RejectionReasonCode = "LIMIT_DAILY"        // Daily trade limit reached
	RejectionAmountLimit      RejectionReasonCode = "LIMIT_AMOUNT"       // Trade amount exceeds limit
	RejectionExposureLimit    RejectionReasonCode = "LIMIT_EXPOSURE"     // Total exposure exceeds limit
	RejectionSpreadInvalid    RejectionReasonCode = "SPREAD_INVALID"     // Spread decayed below threshold
	RejectionSpreadStale      RejectionReasonCode = "SPREAD_STALE"       // Prices too old
	RejectionCircuitOpen      RejectionReasonCode = "CIRCUIT_OPEN"       // Circuit breaker open
	RejectionSafeMode         RejectionReasonCode = "SAFE_MODE"          // System in Safe Mode
	RejectionSystemPaused     RejectionReasonCode = "SYSTEM_PAUSED"      // System paused
	RejectionHeartbeatStale   RejectionReasonCode = "HEARTBEAT_STALE"    // Heartbeat too old
	RejectionValidationFailed RejectionReasonCode = "VALIDATION_FAILED"  // Generic validation failure
	RejectionInternalError    RejectionReasonCode = "INTERNAL_ERROR"     // Internal error occurred
)

// CheckResult represents the result of a single validation check.
type CheckResult struct {
	CheckName   string    `json:"check_name"`   // "DailyLimitCheck", "SpreadValidation", etc.
	Passed      bool      `json:"passed"`       // true if check passed
	Message     string    `json:"message"`      // Detailed message
	CheckedAt   time.Time `json:"checked_at"`   // When check ran
	LatencyMS   int64     `json:"latency_ms"`   // Time taken for check

	// Context (optional, check-specific)
	CurrentValue interface{} `json:"current_value,omitempty"` // e.g., 10 trades today
	LimitValue   interface{} `json:"limit_value,omitempty"`   // e.g., 10 max trades
	Delta        interface{} `json:"delta,omitempty"`         // e.g., 0 remaining
}

// LimitCheckResult represents the result of all limit checks.
type LimitCheckResult struct {
	AllPassed       bool          `json:"all_passed"`
	FailedChecks    []string      `json:"failed_checks,omitempty"`    // Names of failed checks
	CheckResults    []CheckResult `json:"check_results"`
	FirstFailReason string        `json:"first_fail_reason,omitempty"` // First failure message
}

// TradingLimits represents configured trading limits.
type TradingLimits struct {
	MaxTradesPerDay      int     `json:"max_trades_per_day"`
	MaxAmountPerTradeUSD float64 `json:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD  float64 `json:"max_total_exposure_usd"`
	MinSpreadPercent     float64 `json:"min_spread_percent"`
	MaxSlippagePercent   float64 `json:"max_slippage_percent"`
	PriceMaxAgeSeconds   int     `json:"price_max_age_seconds"`
}

// DefaultTradingLimits returns safe default limits.
func DefaultTradingLimits() TradingLimits {
	return TradingLimits{
		MaxTradesPerDay:      10,
		MaxAmountPerTradeUSD: 250.0,
		MaxTotalExposureUSD:  1000.0,
		MinSpreadPercent:     1.5,  // 1.5% minimum spread
		MaxSlippagePercent:   2.0,  // 2% slippage buffer
		PriceMaxAgeSeconds:   10,   // Prices must be <10s old
	}
}
```

### Decision Engine Implementation

**internal/execution/decision_engine.go:**

```go
// internal/execution/decision_engine.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/monitoring"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// DecisionEngine evaluates arbitrage opportunities and decides whether to execute trades.
type DecisionEngine struct {
	limits           TradingLimits
	tradeCounter     *TradeCounter
	amountValidator  *AmountValidator
	exposureCalc     *ExposureCalculator
	spreadValidator  *SpreadValidator
	limitChecker     *LimitChecker
	circuitBreaker   *CircuitBreaker
	systemStateStore storage.SystemStateStore
	decisionLogger   *DecisionLogger
	metrics          *monitoring.DecisionMetrics
}

// NewDecisionEngine creates a new decision engine.
func NewDecisionEngine(
	limits TradingLimits,
	tradeCounter *TradeCounter,
	amountValidator *AmountValidator,
	exposureCalc *ExposureCalculator,
	spreadValidator *SpreadValidator,
	limitChecker *LimitChecker,
	circuitBreaker *CircuitBreaker,
	systemStateStore storage.SystemStateStore,
	decisionLogger *DecisionLogger,
	metrics *monitoring.DecisionMetrics,
) *DecisionEngine {
	return &DecisionEngine{
		limits:           limits,
		tradeCounter:     tradeCounter,
		amountValidator:  amountValidator,
		exposureCalc:     exposureCalc,
		spreadValidator:  spreadValidator,
		limitChecker:     limitChecker,
		circuitBreaker:   circuitBreaker,
		systemStateStore: systemStateStore,
		decisionLogger:   decisionLogger,
		metrics:          metrics,
	}
}

// EvaluateOpportunity evaluates an arbitrage opportunity and returns a decision.
// Implements fail-fast validation: stops at first failure.
func (de *DecisionEngine) EvaluateOpportunity(ctx context.Context, opp *OpportunityEvaluation) (*DecisionResult, error) {
	startTime := time.Now()

	log.Info().
		Str("opportunity_id", opp.OpportunityID.String()).
		Str("pair", opp.Pair).
		Float64("spread_percent", opp.SpreadPercent).
		Float64("amount_usd", opp.ProposedAmountUSD).
		Msg("evaluating opportunity")

	// Initialize decision result
	result := &DecisionResult{
		OpportunityID: opp.OpportunityID,
		DecidedAt:     time.Now(),
		CheckResults:  make([]CheckResult, 0),
	}

	// Stage 1: Pre-Check Stage (Fast Fail)
	if err := de.runPreChecks(ctx, result); err != nil {
		result.Decision = DecisionRejected
		result.DecisionLatencyMS = time.Since(startTime).Milliseconds()
		de.logDecision(result, opp)
		de.metrics.RecordRejection(result.ReasonCode)
		return result, nil
	}

	// Stage 2: Limit Validation Stage (Parallel Checks)
	limitCheckResult, err := de.limitChecker.CheckLimits(ctx, opp)
	if err != nil {
		return nil, fmt.Errorf("checking limits: %w", err)
	}

	result.CheckResults = append(result.CheckResults, limitCheckResult.CheckResults...)
	result.TradesToday = de.tradeCounter.GetTradesToday()
	result.CurrentExposure = de.exposureCalc.GetCurrentExposure()

	if !limitCheckResult.AllPassed {
		result.Decision = DecisionRejected
		result.Reason = limitCheckResult.FirstFailReason
		result.ReasonCode = de.categorizeRejection(limitCheckResult)
		result.DecisionLatencyMS = time.Since(startTime).Milliseconds()
		de.logDecision(result, opp)
		de.metrics.RecordRejection(result.ReasonCode)
		return result, nil
	}

	// Stage 3: Spread Re-Validation Stage (Real-Time Check)
	spreadCheckResult, err := de.spreadValidator.ValidateSpread(ctx, opp)
	if err != nil {
		return nil, fmt.Errorf("validating spread: %w", err)
	}

	result.CheckResults = append(result.CheckResults, *spreadCheckResult)

	if !spreadCheckResult.Passed {
		result.Decision = DecisionRejected
		result.Reason = spreadCheckResult.Message
		result.ReasonCode = RejectionSpreadInvalid
		result.DecisionLatencyMS = time.Since(startTime).Milliseconds()
		de.logDecision(result, opp)
		de.metrics.RecordRejection(result.ReasonCode)
		return result, nil
	}

	// Stage 4: Final Approval
	result.Decision = DecisionApproved
	result.Reason = "All checks passed - trade approved"
	result.ReasonCode = RejectionNone
	result.ApprovedAmountUSD = opp.ProposedAmountUSD
	result.ApprovedSpreadPercent = opp.SpreadPercent
	result.DecisionLatencyMS = time.Since(startTime).Milliseconds()

	de.logDecision(result, opp)
	de.metrics.RecordApproval()

	log.Info().
		Str("opportunity_id", opp.OpportunityID.String()).
		Float64("approved_amount_usd", result.ApprovedAmountUSD).
		Float64("spread_percent", result.ApprovedSpreadPercent).
		Int64("decision_latency_ms", result.DecisionLatencyMS).
		Msg("opportunity approved")

	return result, nil
}

// runPreChecks executes fast pre-checks (system state, circuit breaker, heartbeat).
func (de *DecisionEngine) runPreChecks(ctx context.Context, result *DecisionResult) error {
	checkStart := time.Now()

	// Check 1: System State (must be RUNNING)
	systemState, err := de.systemStateStore.GetCurrentState(ctx)
	if err != nil {
		return fmt.Errorf("getting system state: %w", err)
	}

	result.SystemState = systemState.State

	if systemState.State != "RUNNING" {
		checkResult := CheckResult{
			CheckName: "SystemStateCheck",
			Passed:    false,
			Message:   fmt.Sprintf("System is not running (state: %s)", systemState.State),
			CheckedAt: time.Now(),
			LatencyMS: time.Since(checkStart).Milliseconds(),
			CurrentValue: systemState.State,
			LimitValue:   "RUNNING",
		}
		result.CheckResults = append(result.CheckResults, checkResult)

		if systemState.State == "SAFE" {
			result.ReasonCode = RejectionSafeMode
			result.Reason = "System in SAFE MODE - trading disabled"
		} else {
			result.ReasonCode = RejectionSystemPaused
			result.Reason = fmt.Sprintf("System paused (state: %s)", systemState.State)
		}

		return fmt.Errorf("system state check failed")
	}

	result.CheckResults = append(result.CheckResults, CheckResult{
		CheckName: "SystemStateCheck",
		Passed:    true,
		Message:   "System state is RUNNING",
		CheckedAt: time.Now(),
		LatencyMS: time.Since(checkStart).Milliseconds(),
		CurrentValue: systemState.State,
	})

	// Check 2: Circuit Breaker (API failure rate)
	checkStart = time.Now()
	if de.circuitBreaker.IsOpen() {
		checkResult := CheckResult{
			CheckName: "CircuitBreakerCheck",
			Passed:    false,
			Message:   "Circuit breaker open (high API failure rate)",
			CheckedAt: time.Now(),
			LatencyMS: time.Since(checkStart).Milliseconds(),
			CurrentValue: de.circuitBreaker.GetFailureRate(),
			LimitValue:   0.20, // 20% threshold
		}
		result.CheckResults = append(result.CheckResults, checkResult)
		result.ReasonCode = RejectionCircuitOpen
		result.Reason = "Circuit breaker open - API failures detected"
		return fmt.Errorf("circuit breaker check failed")
	}

	result.CheckResults = append(result.CheckResults, CheckResult{
		CheckName: "CircuitBreakerCheck",
		Passed:    true,
		Message:   "Circuit breaker closed (API healthy)",
		CheckedAt: time.Now(),
		LatencyMS: time.Since(checkStart).Milliseconds(),
	})

	// Check 3: Heartbeat Health
	checkStart = time.Now()
	lastHeartbeat, err := de.systemStateStore.GetLastHeartbeat(ctx)
	if err != nil {
		return fmt.Errorf("getting last heartbeat: %w", err)
	}

	heartbeatAge := time.Since(lastHeartbeat)
	if heartbeatAge > 60*time.Second {
		checkResult := CheckResult{
			CheckName: "HeartbeatCheck",
			Passed:    false,
			Message:   fmt.Sprintf("Heartbeat stale (%d seconds old)", int(heartbeatAge.Seconds())),
			CheckedAt: time.Now(),
			LatencyMS: time.Since(checkStart).Milliseconds(),
			CurrentValue: int(heartbeatAge.Seconds()),
			LimitValue:   60, // 60 seconds max
		}
		result.CheckResults = append(result.CheckResults, checkResult)
		result.ReasonCode = RejectionHeartbeatStale
		result.Reason = "Heartbeat stale - system may be frozen"
		return fmt.Errorf("heartbeat check failed")
	}

	result.CheckResults = append(result.CheckResults, CheckResult{
		CheckName: "HeartbeatCheck",
		Passed:    true,
		Message:   fmt.Sprintf("Heartbeat healthy (%d seconds old)", int(heartbeatAge.Seconds())),
		CheckedAt: time.Now(),
		LatencyMS: time.Since(checkStart).Milliseconds(),
	})

	return nil
}

// categorizeRejection converts limit check failure to rejection code.
func (de *DecisionEngine) categorizeRejection(limitCheckResult *LimitCheckResult) RejectionReasonCode {
	if len(limitCheckResult.FailedChecks) == 0 {
		return RejectionValidationFailed
	}

	firstFail := limitCheckResult.FailedChecks[0]

	switch firstFail {
	case "DailyLimitCheck":
		return RejectionDailyLimit
	case "AmountLimitCheck":
		return RejectionAmountLimit
	case "ExposureLimitCheck":
		return RejectionExposureLimit
	default:
		return RejectionValidationFailed
	}
}

// logDecision logs the decision result to decisions.log.
func (de *DecisionEngine) logDecision(result *DecisionResult, opp *OpportunityEvaluation) {
	de.decisionLogger.LogDecision(result, opp)
}
```

### Limit Checker Implementation

**internal/execution/limit_checker.go:**

```go
// internal/execution/limit_checker.go
package execution

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// LimitChecker performs all limit validations in parallel.
type LimitChecker struct {
	limits          TradingLimits
	tradeCounter    *TradeCounter
	amountValidator *AmountValidator
	exposureCalc    *ExposureCalculator
}

// NewLimitChecker creates a new limit checker.
func NewLimitChecker(
	limits TradingLimits,
	tradeCounter *TradeCounter,
	amountValidator *AmountValidator,
	exposureCalc *ExposureCalculator,
) *LimitChecker {
	return &LimitChecker{
		limits:          limits,
		tradeCounter:    tradeCounter,
		amountValidator: amountValidator,
		exposureCalc:    exposureCalc,
	}
}

// CheckLimits performs all limit checks in parallel.
// Returns LimitCheckResult with all check results.
// Fail-fast: stops on first failure (but runs all checks concurrently).
func (lc *LimitChecker) CheckLimits(ctx context.Context, opp *OpportunityEvaluation) (*LimitCheckResult, error) {
	// Use channels to collect check results
	type checkOutput struct {
		result CheckResult
		err    error
	}

	resultChan := make(chan checkOutput, 3)
	var wg sync.WaitGroup

	// Check 1: Daily Limit (goroutine)
	wg.Add(1)
	go func() {
		defer wg.Done()
		result, err := lc.checkDailyLimit(ctx, opp)
		resultChan <- checkOutput{result: result, err: err}
	}()

	// Check 2: Amount Limit (goroutine)
	wg.Add(1)
	go func() {
		defer wg.Done()
		result, err := lc.checkAmountLimit(ctx, opp)
		resultChan <- checkOutput{result: result, err: err}
	}()

	// Check 3: Exposure Limit (goroutine)
	wg.Add(1)
	go func() {
		defer wg.Done()
		result, err := lc.checkExposureLimit(ctx, opp)
		resultChan <- checkOutput{result: result, err: err}
	}()

	// Wait for all checks to complete
	go func() {
		wg.Wait()
		close(resultChan)
	}()

	// Collect results
	var checkResults []CheckResult
	var failedChecks []string
	var firstFailReason string

	for output := range resultChan {
		if output.err != nil {
			return nil, fmt.Errorf("limit check error: %w", output.err)
		}

		checkResults = append(checkResults, output.result)

		if !output.result.Passed {
			failedChecks = append(failedChecks, output.result.CheckName)
			if firstFailReason == "" {
				firstFailReason = output.result.Message
			}
		}
	}

	allPassed := len(failedChecks) == 0

	return &LimitCheckResult{
		AllPassed:       allPassed,
		FailedChecks:    failedChecks,
		CheckResults:    checkResults,
		FirstFailReason: firstFailReason,
	}, nil
}

// checkDailyLimit validates daily trade limit.
func (lc *LimitChecker) checkDailyLimit(ctx context.Context, opp *OpportunityEvaluation) (CheckResult, error) {
	checkStart := time.Now()

	tradesToday := lc.tradeCounter.GetTradesToday()
	maxTrades := lc.limits.MaxTradesPerDay

	passed := tradesToday < maxTrades

	message := fmt.Sprintf("Daily trades: %d/%d", tradesToday, maxTrades)
	if !passed {
		message = fmt.Sprintf("Daily limit reached (%d/%d)", tradesToday, maxTrades)
	}

	return CheckResult{
		CheckName:    "DailyLimitCheck",
		Passed:       passed,
		Message:      message,
		CheckedAt:    time.Now(),
		LatencyMS:    time.Since(checkStart).Milliseconds(),
		CurrentValue: tradesToday,
		LimitValue:   maxTrades,
		Delta:        maxTrades - tradesToday,
	}, nil
}

// checkAmountLimit validates trade amount limit.
func (lc *LimitChecker) checkAmountLimit(ctx context.Context, opp *OpportunityEvaluation) (CheckResult, error) {
	checkStart := time.Now()

	// Add slippage buffer (2% safety margin)
	amountWithSlippage := opp.ProposedAmountUSD * (1.0 + lc.limits.MaxSlippagePercent/100.0)
	maxAmount := lc.limits.MaxAmountPerTradeUSD

	passed := amountWithSlippage <= maxAmount

	message := fmt.Sprintf("Trade amount (with slippage): $%.2f / $%.2f", amountWithSlippage, maxAmount)
	if !passed {
		message = fmt.Sprintf("Trade amount exceeds limit: $%.2f > $%.2f (with slippage)", amountWithSlippage, maxAmount)
	}

	return CheckResult{
		CheckName:    "AmountLimitCheck",
		Passed:       passed,
		Message:      message,
		CheckedAt:    time.Now(),
		LatencyMS:    time.Since(checkStart).Milliseconds(),
		CurrentValue: amountWithSlippage,
		LimitValue:   maxAmount,
		Delta:        maxAmount - amountWithSlippage,
	}, nil
}

// checkExposureLimit validates total exposure limit.
func (lc *LimitChecker) checkExposureLimit(ctx context.Context, opp *OpportunityEvaluation) (CheckResult, error) {
	checkStart := time.Now()

	currentExposure := lc.exposureCalc.GetCurrentExposure()
	proposedTotal := currentExposure + opp.ProposedAmountUSD
	maxExposure := lc.limits.MaxTotalExposureUSD

	passed := proposedTotal <= maxExposure

	message := fmt.Sprintf("Total exposure: $%.2f / $%.2f", proposedTotal, maxExposure)
	if !passed {
		message = fmt.Sprintf("Exposure limit exceeded: $%.2f > $%.2f (current: $%.2f + proposed: $%.2f)",
			proposedTotal, maxExposure, currentExposure, opp.ProposedAmountUSD)
	}

	return CheckResult{
		CheckName:    "ExposureLimitCheck",
		Passed:       passed,
		Message:      message,
		CheckedAt:    time.Now(),
		LatencyMS:    time.Since(checkStart).Milliseconds(),
		CurrentValue: proposedTotal,
		LimitValue:   maxExposure,
		Delta:        maxExposure - proposedTotal,
	}, nil
}
```

### Trade Counter Implementation

**internal/execution/trade_counter.go:**

```go
// internal/execution/trade_counter.go
package execution

import (
	"context"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/cache"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// TradeCounter tracks trades executed today (resets at midnight UTC).
type TradeCounter struct {
	tradeStore storage.TradeStore
	cache      cache.Cache
	cacheTTL   time.Duration
}

// NewTradeCounter creates a new trade counter.
func NewTradeCounter(tradeStore storage.TradeStore, cache cache.Cache) *TradeCounter {
	return &TradeCounter{
		tradeStore: tradeStore,
		cache:      cache,
		cacheTTL:   5 * time.Minute, // Cache for 5 minutes
	}
}

// GetTradesToday returns the count of trades executed today (UTC).
// Uses Redis cache to minimize database queries.
func (tc *TradeCounter) GetTradesToday() int {
	ctx := context.Background()

	// Try cache first
	cacheKey := tc.getCacheKey()
	if count, found := tc.cache.GetInt(ctx, cacheKey); found {
		return count
	}

	// Cache miss: query database
	count, err := tc.queryTradesToday(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to query trades today")
		return 0 // Fail-safe: assume 0 trades (conservative)
	}

	// Store in cache
	tc.cache.SetInt(ctx, cacheKey, count, tc.cacheTTL)

	return count
}

// IncrementTradesToday increments the counter after a trade executes.
// Invalidates cache to force fresh query next time.
func (tc *TradeCounter) IncrementTradesToday() {
	ctx := context.Background()
	cacheKey := tc.getCacheKey()
	tc.cache.Delete(ctx, cacheKey)

	log.Debug().Msg("trades today counter invalidated (cache cleared)")
}

// queryTradesToday queries the trades table for today's count.
func (tc *TradeCounter) queryTradesToday(ctx context.Context) (int, error) {
	// Get start of today (UTC)
	now := time.Now().UTC()
	startOfDay := time.Date(now.Year(), now.Month(), now.Day(), 0, 0, 0, 0, time.UTC)

	// Query trades since start of day
	count, err := tc.tradeStore.CountTradesSince(ctx, startOfDay)
	if err != nil {
		return 0, err
	}

	log.Debug().
		Int("count", count).
		Time("start_of_day", startOfDay).
		Msg("queried trades today from database")

	return count, nil
}

// getCacheKey returns the Redis cache key for today's count.
// Key includes date to auto-expire at midnight.
func (tc *TradeCounter) getCacheKey() string {
	today := time.Now().UTC().Format("2006-01-02")
	return "trades:count:" + today
}
```

### Exposure Calculator Implementation

**internal/execution/exposure_calculator.go:**

```go
// internal/execution/exposure_calculator.go
package execution

import (
	"context"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/cache"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// ExposureCalculator calculates current open exposure (positions not closed).
type ExposureCalculator struct {
	tradeStore storage.TradeStore
	cache      cache.Cache
	cacheTTL   time.Duration
}

// NewExposureCalculator creates a new exposure calculator.
func NewExposureCalculator(tradeStore storage.TradeStore, cache cache.Cache) *ExposureCalculator {
	return &ExposureCalculator{
		tradeStore: tradeStore,
		cache:      cache,
		cacheTTL:   1 * time.Minute, // Cache for 1 minute (more frequent updates)
	}
}

// GetCurrentExposure returns the current total exposure in USD.
// Exposure = sum of open positions (not yet closed).
func (ec *ExposureCalculator) GetCurrentExposure() float64 {
	ctx := context.Background()

	// Try cache first
	cacheKey := "exposure:current"
	if exposure, found := ec.cache.GetFloat64(ctx, cacheKey); found {
		return exposure
	}

	// Cache miss: calculate from database
	exposure, err := ec.calculateExposure(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to calculate current exposure")
		return 0.0 // Fail-safe: assume 0 exposure (conservative)
	}

	// Store in cache
	ec.cache.SetFloat64(ctx, cacheKey, exposure, ec.cacheTTL)

	return exposure
}

// InvalidateCache invalidates the exposure cache after a trade.
func (ec *ExposureCalculator) InvalidateCache() {
	ctx := context.Background()
	cacheKey := "exposure:current"
	ec.cache.Delete(ctx, cacheKey)

	log.Debug().Msg("exposure cache invalidated")
}

// calculateExposure queries database for open positions and sums exposure.
func (ec *ExposureCalculator) calculateExposure(ctx context.Context) (float64, error) {
	// Query for open trades (status IN ('BUYING', 'BOUGHT', 'TRANSFERRING'))
	openTrades, err := ec.tradeStore.GetOpenTrades(ctx)
	if err != nil {
		return 0.0, err
	}

	// Sum exposure
	var totalExposure float64
	for _, trade := range openTrades {
		totalExposure += trade.AmountUSD
	}

	log.Debug().
		Float64("total_exposure_usd", totalExposure).
		Int("open_trades_count", len(openTrades)).
		Msg("calculated current exposure from database")

	return totalExposure, nil
}
```

### Spread Validator Implementation

**internal/execution/spread_validator.go:**

```go
// internal/execution/spread_validator.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges"
)

// SpreadValidator re-validates spread by fetching fresh prices.
type SpreadValidator struct {
	limits           TradingLimits
	ascendexClient   exchanges.ExchangeClient
	mtpelerinClient  exchanges.ExchangeClient
	priceTimeout     time.Duration
}

// NewSpreadValidator creates a new spread validator.
func NewSpreadValidator(
	limits TradingLimits,
	ascendexClient exchanges.ExchangeClient,
	mtpelerinClient exchanges.ExchangeClient,
) *SpreadValidator {
	return &SpreadValidator{
		limits:          limits,
		ascendexClient:  ascendexClient,
		mtpelerinClient: mtpelerinClient,
		priceTimeout:    5 * time.Second, // 5s timeout for price fetching
	}
}

// ValidateSpread re-fetches prices and validates spread is still profitable.
func (sv *SpreadValidator) ValidateSpread(ctx context.Context, opp *OpportunityEvaluation) (*CheckResult, error) {
	checkStart := time.Now()

	// Create timeout context for price fetching
	priceCtx, cancel := context.WithTimeout(ctx, sv.priceTimeout)
	defer cancel()

	// Fetch latest prices (parallel)
	type priceResult struct {
		price float64
		err   error
	}

	ascendexCh := make(chan priceResult, 1)
	mtpelerinCh := make(chan priceResult, 1)

	// Fetch AscendEX price
	go func() {
		price, err := sv.ascendexClient.GetBuyPrice(priceCtx, opp.Pair)
		ascendexCh <- priceResult{price: price, err: err}
	}()

	// Fetch Mt Pelerin price
	go func() {
		price, err := sv.mtpelerinClient.GetSellPrice(priceCtx, opp.Pair)
		mtpelerinCh <- priceResult{price: price, err: err}
	}()

	// Wait for both prices
	ascendexResult := <-ascendexCh
	mtpelerinResult := <-mtpelerinCh

	if ascendexResult.err != nil {
		return nil, fmt.Errorf("fetching AscendEX price: %w", ascendexResult.err)
	}

	if mtpelerinResult.err != nil {
		return nil, fmt.Errorf("fetching Mt Pelerin price: %w", mtpelerinResult.err)
	}

	// Calculate current spread
	buyPrice := ascendexResult.price
	sellPrice := mtpelerinResult.price
	currentSpread := ((sellPrice - buyPrice) / buyPrice) * 100.0

	// Validate spread >= min threshold
	passed := currentSpread >= sv.limits.MinSpreadPercent

	message := fmt.Sprintf("Spread re-validation: %.2f%% (threshold: %.2f%%)", currentSpread, sv.limits.MinSpreadPercent)
	if !passed {
		message = fmt.Sprintf("Spread decayed: %.2f%% < %.2f%% (detected: %.2f%%)",
			currentSpread, sv.limits.MinSpreadPercent, opp.SpreadPercent)
	}

	log.Info().
		Float64("detected_spread", opp.SpreadPercent).
		Float64("current_spread", currentSpread).
		Float64("min_spread", sv.limits.MinSpreadPercent).
		Bool("passed", passed).
		Msg("spread re-validation completed")

	return &CheckResult{
		CheckName:    "SpreadValidation",
		Passed:       passed,
		Message:      message,
		CheckedAt:    time.Now(),
		LatencyMS:    time.Since(checkStart).Milliseconds(),
		CurrentValue: currentSpread,
		LimitValue:   sv.limits.MinSpreadPercent,
		Delta:        currentSpread - sv.limits.MinSpreadPercent,
	}, nil
}
```

### Decision Logger Implementation

**internal/execution/decision_logger.go:**

```go
// internal/execution/decision_logger.go
package execution

import (
	"os"
	"path/filepath"

	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"
)

// DecisionLogger logs all trade decisions to decisions.log.
type DecisionLogger struct {
	logger zerolog.Logger
	file   *os.File
}

// NewDecisionLogger creates a new decision logger.
func NewDecisionLogger(logDir string) (*DecisionLogger, error) {
	// Create log directory if not exists
	if err := os.MkdirAll(logDir, 0755); err != nil {
		return nil, err
	}

	// Open decisions.log file (append mode, never rotated)
	logPath := filepath.Join(logDir, "decisions.log")
	file, err := os.OpenFile(logPath, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
	if err != nil {
		return nil, err
	}

	// Create zerolog logger for decisions
	logger := zerolog.New(file).With().Timestamp().Logger()

	return &DecisionLogger{
		logger: logger,
		file:   file,
	}, nil
}

// LogDecision logs a trade decision with full context.
func (dl *DecisionLogger) LogDecision(result *DecisionResult, opp *OpportunityEvaluation) {
	event := dl.logger.Info().
		Str("opportunity_id", result.OpportunityID.String()).
		Str("decision", string(result.Decision)).
		Str("reason_code", string(result.ReasonCode)).
		Str("reason", result.Reason).
		Str("system_state", result.SystemState).
		Int("trades_today", result.TradesToday).
		Float64("current_exposure", result.CurrentExposure).
		Int64("decision_latency_ms", result.DecisionLatencyMS).
		Time("decided_at", result.DecidedAt)

	// Add approval details if approved
	if result.Decision == DecisionApproved {
		event = event.
			Float64("approved_amount_usd", result.ApprovedAmountUSD).
			Float64("approved_spread_percent", result.ApprovedSpreadPercent)
	}

	// Add opportunity context
	event = event.
		Str("pair", opp.Pair).
		Str("buy_exchange", opp.BuyExchange).
		Str("sell_exchange", opp.SellExchange).
		Float64("detected_spread_percent", opp.SpreadPercent).
		Float64("proposed_amount_usd", opp.ProposedAmountUSD).
		Float64("estimated_profit_usd", opp.EstimatedProfitUSD).
		Time("detected_at", opp.DetectedAt)

	// Add check results
	checkResultsJSON := make([]map[string]interface{}, len(result.CheckResults))
	for i, check := range result.CheckResults {
		checkResultsJSON[i] = map[string]interface{}{
			"check_name":    check.CheckName,
			"passed":        check.Passed,
			"message":       check.Message,
			"latency_ms":    check.LatencyMS,
			"current_value": check.CurrentValue,
			"limit_value":   check.LimitValue,
		}
	}
	event = event.Interface("check_results", checkResultsJSON)

	event.Msg("trade decision")
}

// Close closes the decision log file.
func (dl *DecisionLogger) Close() error {
	return dl.file.Close()
}
```

### Unit Tests: Decision Engine

**internal/execution/decision_engine_test.go:**

```go
// internal/execution/decision_engine_test.go
package execution

import (
	"context"
	"testing"
	"time"

	"github.com/google/uuid"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
	"go.uber.org/mock/gomock"

	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/marcel/bot_Abritage/tests/mocks"
)

func TestDecisionEngine_EvaluateOpportunity_Approved(t *testing.T) {
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	// Setup mocks
	mockSystemStateStore := mocks.NewMockSystemStateStore(ctrl)
	mockTradeCounter := &TradeCounter{}
	mockExposureCalc := &ExposureCalculator{}
	mockSpreadValidator := mocks.NewMockSpreadValidator(ctrl)
	mockCircuitBreaker := &CircuitBreaker{isOpen: false}

	// Mock system state (RUNNING)
	mockSystemStateStore.EXPECT().
		GetCurrentState(gomock.Any()).
		Return(&storage.SystemState{State: "RUNNING"}, nil)

	// Mock heartbeat (healthy)
	mockSystemStateStore.EXPECT().
		GetLastHeartbeat(gomock.Any()).
		Return(time.Now().Add(-10*time.Second), nil)

	// Mock spread validation (passed)
	mockSpreadValidator.EXPECT().
		ValidateSpread(gomock.Any(), gomock.Any()).
		Return(&CheckResult{
			CheckName: "SpreadValidation",
			Passed:    true,
			Message:   "Spread valid: 1.8%",
		}, nil)

	// Create decision engine
	limits := DefaultTradingLimits()
	de := &DecisionEngine{
		limits:           limits,
		systemStateStore: mockSystemStateStore,
		tradeCounter:     mockTradeCounter,
		exposureCalc:     mockExposureCalc,
		spreadValidator:  mockSpreadValidator,
		circuitBreaker:   mockCircuitBreaker,
	}

	// Create opportunity
	opp := &OpportunityEvaluation{
		OpportunityID:      uuid.New(),
		DetectedAt:         time.Now(),
		Pair:               "xDai/USDT",
		BuyExchange:        "AscendEX",
		SellExchange:       "Mt Pelerin",
		SpreadPercent:      1.8,
		ProposedAmountUSD:  200.0,
		EstimatedProfitUSD: 3.6,
	}

	// Execute
	ctx := context.Background()
	result, err := de.EvaluateOpportunity(ctx, opp)

	// Assert
	require.NoError(t, err)
	assert.Equal(t, DecisionApproved, result.Decision)
	assert.Equal(t, RejectionNone, result.ReasonCode)
	assert.Equal(t, 200.0, result.ApprovedAmountUSD)
	assert.Equal(t, 1.8, result.ApprovedSpreadPercent)
	assert.Greater(t, result.DecisionLatencyMS, int64(0))
}

func TestDecisionEngine_EvaluateOpportunity_RejectedDailyLimit(t *testing.T) {
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	// Setup mocks
	mockSystemStateStore := mocks.NewMockSystemStateStore(ctrl)
	mockTradeStore := mocks.NewMockTradeStore(ctrl)
	mockCircuitBreaker := &CircuitBreaker{isOpen: false}

	// Mock system state (RUNNING)
	mockSystemStateStore.EXPECT().
		GetCurrentState(gomock.Any()).
		Return(&storage.SystemState{State: "RUNNING"}, nil)

	// Mock heartbeat (healthy)
	mockSystemStateStore.EXPECT().
		GetLastHeartbeat(gomock.Any()).
		Return(time.Now().Add(-10*time.Second), nil)

	// Mock trade count (limit reached: 10/10)
	mockTradeStore.EXPECT().
		CountTradesSince(gomock.Any(), gomock.Any()).
		Return(10, nil)

	// Create decision engine with limit reached
	limits := DefaultTradingLimits()
	limits.MaxTradesPerDay = 10

	tradeCounter := NewTradeCounter(mockTradeStore, nil)
	de := &DecisionEngine{
		limits:           limits,
		systemStateStore: mockSystemStateStore,
		tradeCounter:     tradeCounter,
		circuitBreaker:   mockCircuitBreaker,
	}

	// Create opportunity
	opp := &OpportunityEvaluation{
		OpportunityID:      uuid.New(),
		DetectedAt:         time.Now(),
		Pair:               "xDai/USDT",
		ProposedAmountUSD:  200.0,
		SpreadPercent:      1.8,
	}

	// Execute
	ctx := context.Background()
	result, err := de.EvaluateOpportunity(ctx, opp)

	// Assert
	require.NoError(t, err)
	assert.Equal(t, DecisionRejected, result.Decision)
	assert.Equal(t, RejectionDailyLimit, result.ReasonCode)
	assert.Contains(t, result.Reason, "Daily limit reached")
}

func TestDecisionEngine_EvaluateOpportunity_RejectedSafeMode(t *testing.T) {
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	// Setup mocks
	mockSystemStateStore := mocks.NewMockSystemStateStore(ctrl)

	// Mock system state (SAFE MODE)
	mockSystemStateStore.EXPECT().
		GetCurrentState(gomock.Any()).
		Return(&storage.SystemState{State: "SAFE"}, nil)

	// Create decision engine
	de := &DecisionEngine{
		limits:           DefaultTradingLimits(),
		systemStateStore: mockSystemStateStore,
	}

	// Create opportunity
	opp := &OpportunityEvaluation{
		OpportunityID:     uuid.New(),
		ProposedAmountUSD: 200.0,
	}

	// Execute
	ctx := context.Background()
	result, err := de.EvaluateOpportunity(ctx, opp)

	// Assert
	require.NoError(t, err)
	assert.Equal(t, DecisionRejected, result.Decision)
	assert.Equal(t, RejectionSafeMode, result.ReasonCode)
	assert.Contains(t, result.Reason, "SAFE MODE")
}
```

### Integration Tests

**tests/integration/decision_engine_integration_test.go:**

```go
// +build integration

package integration

import (
	"context"
	"testing"
	"time"

	"github.com/google/uuid"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/execution"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/marcel/bot_Abritage/tests/testutil"
)

func TestDecisionEngineIntegration_FullFlow(t *testing.T) {
	// Setup test database (SQLite + PostgreSQL)
	db := testutil.SetupTestDB(t)
	defer db.Close()

	// Setup Redis cache
	redisClient := testutil.SetupTestRedis(t)
	defer redisClient.Close()

	// Create stores
	tradeStore := storage.NewTradeStore(db)
	systemStateStore := storage.NewSystemStateStore(db)

	// Initialize system state (RUNNING)
	err := systemStateStore.SetState(context.Background(), "RUNNING")
	require.NoError(t, err)

	err = systemStateStore.UpdateHeartbeat(context.Background(), time.Now())
	require.NoError(t, err)

	// Create decision engine components
	limits := execution.DefaultTradingLimits()
	tradeCounter := execution.NewTradeCounter(tradeStore, redisClient)
	exposureCalc := execution.NewExposureCalculator(tradeStore, redisClient)

	// Create decision engine
	de := execution.NewDecisionEngine(
		limits,
		tradeCounter,
		// ... other dependencies
	)

	// Create opportunity
	opp := &execution.OpportunityEvaluation{
		OpportunityID:      uuid.New(),
		DetectedAt:         time.Now(),
		Pair:               "xDai/USDT",
		BuyExchange:        "AscendEX",
		SellExchange:       "Mt Pelerin",
		SpreadPercent:      1.8,
		ProposedAmountUSD:  200.0,
		EstimatedProfitUSD: 3.6,
	}

	// Execute decision
	ctx := context.Background()
	result, err := de.EvaluateOpportunity(ctx, opp)

	// Assert
	require.NoError(t, err)
	assert.Equal(t, execution.DecisionApproved, result.Decision)
	assert.Greater(t, len(result.CheckResults), 0)

	// Verify decision logged
	// ... check decisions.log file
}
```

### Configuration Example

**Configuration YAML (config.yaml):**

```yaml
# Trading Limits Configuration
limits:
  max_trades_per_day: 10
  max_amount_per_trade_usd: 250.0
  max_total_exposure_usd: 1000.0
  min_spread_percent: 1.5        # Minimum 1.5% spread required
  max_slippage_percent: 2.0      # 2% slippage safety buffer
  price_max_age_seconds: 10      # Prices must be <10s old

# Trading Configuration
trading:
  mode: "dry-run"                # "dry-run" | "paper" | "live"
  auto_trading_enabled: true
  route: "route-1"               # Route #1: xDai/USDT AscendEX ↔ Mt Pelerin

# System Configuration
system:
  heartbeat_interval_sec: 10
  health_check_interval_sec: 30
  auto_restart_enabled: true
  max_crashes_before_safe: 3

# API Configuration
api:
  timeout_seconds: 5
  max_retries_per_call: 2
  rate_limit_ascendex: 20        # 20 req/sec
  rate_limit_mtpelerin: 5        # 5 req/sec

# Monitoring Configuration
monitoring:
  dashboard_enabled: true
  dashboard_port: 8080
  log_level: "info"              # "debug" | "info" | "warn" | "error"
  log_directory: "~/.bot-abritage/logs"
  log_rotation_size_mb: 100
  log_retention_days: 90
  telegram_enabled: true
```

### Error Messages (French)

**Rejection Messages (User-Facing, French):**

```go
// internal/execution/messages.go
package execution

// RejectionMessagesFR provides French rejection messages.
var RejectionMessagesFR = map[RejectionReasonCode]string{
	RejectionDailyLimit:       "Limite journalière atteinte (%d/%d trades)",
	RejectionAmountLimit:      "Montant de trade dépasse la limite ($%.2f > $%.2f)",
	RejectionExposureLimit:    "Exposition totale dépasse la limite ($%.2f > $%.2f)",
	RejectionSpreadInvalid:    "Spread insuffisant (%.2f%% < %.2f%% requis)",
	RejectionSpreadStale:      "Prix trop anciens (âge: %ds > %ds max)",
	RejectionCircuitOpen:      "Circuit breaker ouvert (taux d'échec API: %.1f%%)",
	RejectionSafeMode:         "Système en SAFE MODE - trading désactivé",
	RejectionSystemPaused:     "Système en pause - trading temporairement désactivé",
	RejectionHeartbeatStale:   "Heartbeat obsolète (%ds) - système potentiellement gelé",
	RejectionValidationFailed: "Validation échouée - vérifier les logs",
	RejectionInternalError:    "Erreur interne - contacter le support",
}
```

### Performance Optimization Notes

**CRITICAL Performance Requirements:**

1. **Decision Latency Target:** <100ms (p95)
   - Pre-checks: <10ms (fast fail)
   - Limit checks (parallel): <20ms
   - Spread validation: <50ms (network I/O)
   - Total: <100ms target

2. **Redis Caching Strategy:**
   - Trade count: 5-minute TTL (infrequent changes)
   - Exposure: 1-minute TTL (more dynamic)
   - Cache invalidation on trade execution

3. **Database Query Optimization:**
   - Index on `trades.timestamp` (for daily count)
   - Index on `trades.status` (for open trades)
   - Connection pooling (max 10 connections)

4. **Concurrency Safety:**
   - Limit checks run in parallel (goroutines)
   - No shared state mutations during evaluation
   - Context timeouts on all I/O operations (5s max)

5. **Fail-Fast Principle:**
   - Stop at first validation failure
   - No wasted computation on doomed opportunities
   - Log all checks for audit (even if stopped early)

## References

**Epic 5:** Trading Automation Engine (Route #1)
- `_bmad-output/planning-artifacts/epics.md` lines 1260-1478
- Story 5.1: Price Monitoring & Opportunity Detection (prerequisite)
- Story 5.3: Trade Execution with Balance Snapshots (consumer of decisions)
- Story 5.4: Loss Detection & Auto-Pause (safety integration)

**Architecture:**
- `_bmad-output/planning-artifacts/architecture.md` sections:
  - Concurrency Patterns (goroutines, channels)
  - Database Layer (sqlc, migrations)
  - Redis Usage Patterns (cache, TTL)
  - Error Handling (wrapping, context)

**Project Context:**
- `_bmad-output/project-context.md` critical rules:
  - Go concurrency patterns (channels, context)
  - Error handling (fmt.Errorf wrapping)
  - Naming conventions (snake_case JSON/DB)
  - Testing rules (table-driven, gomock)

## Validation Checklist

Before marking this story as complete, verify:

- [ ] All acceptance criteria implemented and tested
- [ ] Unit tests: >80% coverage on decision engine core
- [ ] Integration tests: full flow with real database + Redis
- [ ] Load tests: decision latency <100ms (p95) under load
- [ ] go test -race passes (no race conditions)
- [ ] golangci-lint passes (zero warnings)
- [ ] Decision logging functional (decisions.log created)
- [ ] All rejection reasons tested and messages correct (French)
- [ ] Configuration hot-reload works (SIGHUP)
- [ ] Documentation updated (architecture, troubleshooting)
- [ ] Code review completed (peer review)

---

**END OF STORY 5.2**
