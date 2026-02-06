# Story 6.6: Complete Audit Trail with Reconciliation

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want every trade traceable from balance before to balance after,
So that I can prove accounting correctness.

## Acceptance Criteria

**Given** a trade executes
**When** I review the audit trail
**Then** I can trace: balance_before → trade_executed → balance_after → reconciliation_result

**Given** I select any trade
**When** I query the full details
**Then** balance snapshots show exact amounts on each exchange before and after

**Given** reconciliation runs
**When** comparing expected vs actual
**Then** discrepancies >0.1% are flagged and investigated

## Tasks / Subtasks

- [ ] Design audit trail data structures (AC: #1)
  - [ ] Create `internal/audit/trail.go`
  - [ ] Define AuditTrail struct (complete trade lifecycle)
  - [ ] Define BalanceSnapshot struct (exchange balances)
  - [ ] Define ReconciliationResult struct (expected vs actual)
  - [ ] Define TradeLifecycle enum (DETECTED → VALIDATED → EXECUTED → RECONCILED)
  - [ ] Add JSON serialization tags (snake_case)
  - [ ] Add database mapping tags (snake_case)
  - [ ] Document audit trail structure

- [ ] Implement balance snapshot capture (AC: #2)
  - [ ] Create `internal/audit/balance_snapshot.go`
  - [ ] Implement CaptureBalanceSnapshot(ctx, exchanges) function
  - [ ] Fetch balances from all exchanges (AscendEX, Mt Pelerin)
  - [ ] Include timestamp for each snapshot
  - [ ] Include exchange name, asset, amount for each balance
  - [ ] Handle API failures gracefully (retry with backoff)
  - [ ] Validate balance responses before storing
  - [ ] Log snapshot capture with full details
  - [ ] Return structured BalanceSnapshot

- [ ] Implement pre-trade balance capture (AC: #1, #2)
  - [ ] Integrate balance snapshot BEFORE trade execution
  - [ ] Capture snapshot immediately before buy order
  - [ ] Store snapshot with trade_id reference
  - [ ] Log pre-trade snapshot with INFO level
  - [ ] Persist snapshot to database (trade record)
  - [ ] Handle capture failures (abort trade if critical)
  - [ ] Include retry logic for transient failures
  - [ ] Validate snapshot completeness

- [ ] Implement post-trade balance capture (AC: #1, #2)
  - [ ] Integrate balance snapshot AFTER trade completion
  - [ ] Capture snapshot after sell order confirmed
  - [ ] Store snapshot with trade_id reference
  - [ ] Log post-trade snapshot with INFO level
  - [ ] Persist snapshot to database (trade record)
  - [ ] Handle capture failures (log ERROR but continue)
  - [ ] Include retry logic for transient failures
  - [ ] Validate snapshot completeness

- [ ] Design reconciliation engine (AC: #3)
  - [ ] Create `internal/audit/reconciliation.go`
  - [ ] Define ReconciliationEngine struct
  - [ ] Implement Reconcile(trade, balancesBefore, balancesAfter) method
  - [ ] Calculate expected profit from trade parameters
  - [ ] Calculate actual profit from balance deltas
  - [ ] Compare expected vs actual with tolerance (0.1%)
  - [ ] Generate detailed reconciliation report
  - [ ] Log reconciliation results

- [ ] Implement expected profit calculation (AC: #3)
  - [ ] Calculate expected buy cost (amount + fees)
  - [ ] Calculate expected sell revenue (amount - fees)
  - [ ] Calculate expected net profit (revenue - cost)
  - [ ] Include slippage estimation
  - [ ] Include exchange-specific fee structures
  - [ ] Handle different fee types (maker/taker)
  - [ ] Return structured ExpectedProfit result
  - [ ] Log calculation details for transparency

- [ ] Implement actual profit calculation (AC: #3)
  - [ ] Calculate balance delta for each asset
  - [ ] Sum total USDT balance change across exchanges
  - [ ] Sum total xDai balance change across exchanges
  - [ ] Convert asset deltas to USD equivalent
  - [ ] Calculate net profit from balance deltas
  - [ ] Handle rounding errors gracefully
  - [ ] Return structured ActualProfit result
  - [ ] Log calculation details for transparency

- [ ] Implement discrepancy detection (AC: #3)
  - [ ] Compare expected vs actual profit
  - [ ] Calculate percentage difference
  - [ ] Apply tolerance threshold (0.1%)
  - [ ] Flag discrepancies exceeding threshold
  - [ ] Classify discrepancy severity (WARNING/CRITICAL)
  - [ ] Generate detailed discrepancy report
  - [ ] Log discrepancies with ERROR level
  - [ ] Trigger incident creation for critical discrepancies

- [ ] Implement reconciliation reporting (AC: #3)
  - [ ] Create ReconciliationReport struct
  - [ ] Include expected profit breakdown
  - [ ] Include actual profit breakdown
  - [ ] Include balance deltas for each asset/exchange
  - [ ] Include discrepancy details if any
  - [ ] Include reconciliation status (PASS/FAIL)
  - [ ] Include timestamp and trade_id
  - [ ] Generate human-readable summary
  - [ ] Persist report to database

- [ ] Integrate reconciliation with trade execution (AC: #1)
  - [ ] Run reconciliation after every trade completion
  - [ ] Pass balancesBefore, balancesAfter to reconciliation engine
  - [ ] Store reconciliation result with trade record
  - [ ] Log reconciliation status (PASS/FAIL)
  - [ ] Trigger alerts on reconciliation FAIL
  - [ ] Create incident record on FAIL
  - [ ] Pause trading on critical discrepancies
  - [ ] Update trade status based on reconciliation

- [ ] Implement audit trail persistence (AC: #1)
  - [ ] Extend trades table schema with audit fields
  - [ ] Add balances_before_json JSONB column
  - [ ] Add balances_after_json JSONB column
  - [ ] Add reconciliation_json JSONB column
  - [ ] Add reconciliation_status enum column
  - [ ] Add reconciliation_timestamp column
  - [ ] Create database migration (006_audit_trail.up.sql)
  - [ ] Ensure immutability (INSERT-only, no UPDATE)

- [ ] Create audit trail query functions (AC: #1, #2)
  - [ ] Create `internal/storage/queries/audit_queries.sql`
  - [ ] Query: GetTradeAuditTrail (full audit trail for trade_id)
  - [ ] Query: ListTradesWithReconciliationIssues
  - [ ] Query: GetBalanceSnapshotHistory
  - [ ] Query: GetReconciliationReport
  - [ ] Generate type-safe code with sqlc
  - [ ] Add appropriate indexes for performance
  - [ ] Document query usage patterns

- [ ] Implement audit trail retrieval API (AC: #2)
  - [ ] Create `internal/api/handlers/audit.go`
  - [ ] Endpoint: GET /audit/trade/{trade_id}
  - [ ] Return complete audit trail for trade
  - [ ] Include balances before/after
  - [ ] Include reconciliation report
  - [ ] Include trade execution timeline
  - [ ] Format response as structured JSON
  - [ ] Add authentication check
  - [ ] Log audit trail access

- [ ] Implement reconciliation dashboard view (AC: #2)
  - [ ] Update dashboard API endpoint /trades
  - [ ] Include reconciliation_status in trade list
  - [ ] Add filter for trades with issues
  - [ ] Endpoint: GET /reconciliation/issues
  - [ ] Return list of trades with discrepancies
  - [ ] Include discrepancy details
  - [ ] Sort by severity (CRITICAL first)
  - [ ] Add pagination support

- [ ] Create forensics query tools (AC: #2)
  - [ ] Create `cmd/botctl/forensics.go`
  - [ ] Command: botctl audit trade <trade_id>
  - [ ] Display complete audit trail in CLI
  - [ ] Command: botctl audit issues
  - [ ] List trades with reconciliation issues
  - [ ] Command: botctl audit reconcile <trade_id>
  - [ ] Re-run reconciliation for specific trade
  - [ ] Format output for human readability

- [ ] Implement tolerance configuration (AC: #3)
  - [ ] Add reconciliation_tolerance_percent to config
  - [ ] Default tolerance: 0.1%
  - [ ] Allow override via config file
  - [ ] Allow override via CLI flag
  - [ ] Validate tolerance range (0.01% to 5%)
  - [ ] Log configured tolerance at startup
  - [ ] Document tolerance rationale
  - [ ] Support different tolerances per exchange

- [ ] Implement incident creation on discrepancy (AC: #3)
  - [ ] Trigger incident creation on reconciliation FAIL
  - [ ] Include full reconciliation report in incident
  - [ ] Include balance snapshots in incident context
  - [ ] Set incident severity based on discrepancy size
  - [ ] Send Telegram notification on critical discrepancies
  - [ ] Log incident creation
  - [ ] Link incident to trade record
  - [ ] Support manual investigation workflow

- [ ] Implement auto-pause on reconciliation failure (AC: #3)
  - [ ] Detect critical reconciliation failures
  - [ ] Trigger immediate trading pause
  - [ ] Log pause reason with full context
  - [ ] Send Telegram alert
  - [ ] Create incident record
  - [ ] Require manual review before resume
  - [ ] Document pause conditions clearly
  - [ ] Support configurable pause threshold

- [ ] Create audit trail export functionality
  - [ ] Command: botctl audit export --output audit.csv
  - [ ] Export all trades with audit details
  - [ ] Include balances before/after
  - [ ] Include reconciliation status
  - [ ] Include discrepancies if any
  - [ ] Format: CSV with headers
  - [ ] Support date range filtering
  - [ ] Document export format

- [ ] Implement balance delta tracking
  - [ ] Calculate balance delta for each asset
  - [ ] Calculate balance delta for each exchange
  - [ ] Track cumulative balance changes
  - [ ] Validate total balance consistency
  - [ ] Detect unexplained balance changes
  - [ ] Log balance delta calculations
  - [ ] Persist delta history
  - [ ] Support delta visualization

- [ ] Create reconciliation metrics
  - [ ] Track reconciliation success rate
  - [ ] Track average discrepancy percentage
  - [ ] Track discrepancy distribution (histogram)
  - [ ] Track reconciliation failures by cause
  - [ ] Expose metrics via dashboard
  - [ ] Create monitoring alerts
  - [ ] Log metric updates
  - [ ] Support metric export

- [ ] Implement balance integrity checks
  - [ ] Verify balance snapshots are complete
  - [ ] Verify no missing assets in snapshots
  - [ ] Verify no negative balances
  - [ ] Verify balance sum consistency
  - [ ] Detect duplicate snapshots
  - [ ] Validate snapshot timestamps
  - [ ] Log integrity check results
  - [ ] Abort trade on integrity failure

- [ ] Create comprehensive unit tests for audit trail
  - [ ] Test AuditTrail struct creation
  - [ ] Test BalanceSnapshot capture
  - [ ] Test pre-trade snapshot integration
  - [ ] Test post-trade snapshot integration
  - [ ] Test snapshot validation
  - [ ] Test snapshot persistence
  - [ ] Test snapshot retrieval
  - [ ] Test edge cases (API failures, incomplete data)

- [ ] Create comprehensive unit tests for reconciliation
  - [ ] Test ReconciliationEngine initialization
  - [ ] Test expected profit calculation
  - [ ] Test actual profit calculation
  - [ ] Test discrepancy detection (within tolerance)
  - [ ] Test discrepancy detection (exceeding tolerance)
  - [ ] Test reconciliation report generation
  - [ ] Test tolerance configuration
  - [ ] Test edge cases (zero profit, negative profit)

- [ ] Create integration tests for audit trail
  - [ ] Test full trade execution with audit trail
  - [ ] Test balance snapshot capture before/after trade
  - [ ] Test reconciliation after trade
  - [ ] Test audit trail persistence
  - [ ] Test audit trail retrieval
  - [ ] Test forensics queries
  - [ ] Test incident creation on discrepancy
  - [ ] Test auto-pause on reconciliation failure

- [ ] Create integration tests for reconciliation scenarios
  - [ ] Test successful reconciliation (no discrepancy)
  - [ ] Test minor discrepancy (within tolerance)
  - [ ] Test major discrepancy (exceeding tolerance)
  - [ ] Test missing balance snapshot handling
  - [ ] Test API failure during snapshot capture
  - [ ] Test concurrent reconciliations
  - [ ] Test reconciliation retry logic
  - [ ] Test reconciliation with different fee structures

- [ ] Create manual testing scenarios
  - [ ] Execute trade and verify audit trail completeness
  - [ ] Simulate balance discrepancy and verify detection
  - [ ] Test forensics CLI commands
  - [ ] Test audit export functionality
  - [ ] Test reconciliation dashboard view
  - [ ] Test auto-pause on discrepancy
  - [ ] Test Telegram notifications on issues
  - [ ] Document testing results

- [ ] Update documentation
  - [ ] Document audit trail architecture
  - [ ] Document reconciliation algorithm
  - [ ] Document balance snapshot process
  - [ ] Document tolerance configuration
  - [ ] Document forensics workflow
  - [ ] Provide audit trail query examples
  - [ ] Create troubleshooting guide
  - [ ] Document incident investigation process

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements complete audit trail with reconciliation:
- **FR45:** Traçabilité complète chaque euro (audit trail : balance avant → trade → balance après → reconciliation)
- **FR37:** Persistence immutable trades SQLite
- **FR38:** Persistence état, snapshots, checkpoints, incidents
- **FR12:** Snapshots balances avant/après trades
- **FR13:** Détection pertes inexpliquées + pause auto
- **NFR-REL-3:** Tolérance ZÉRO perte données trades
- **NFR-COMP-2:** Rétention logs ≥90j, export CSV fiscal

See: `_bmad-output/planning-artifacts/epics.md` lines 1625-1646 for Epic 6 Story 6.6 details.

### Audit Trail Data Structures

**Complete Audit Trail Model:**

```go
// internal/audit/trail.go
package audit

import (
	"encoding/json"
	"time"
)

// AuditTrail represents the complete audit trail for a trade.
type AuditTrail struct {
	TradeID             string                 `json:"trade_id" db:"trade_id"`
	Lifecycle           TradeLifecycle         `json:"lifecycle" db:"lifecycle"`

	// Balance snapshots
	BalancesBefore      BalanceSnapshot        `json:"balances_before"`
	BalancesAfter       BalanceSnapshot        `json:"balances_after"`

	// Trade execution details
	ExecutionTimeline   []ExecutionEvent       `json:"execution_timeline"`

	// Reconciliation
	Reconciliation      ReconciliationResult   `json:"reconciliation"`
	ReconciliationStatus ReconciliationStatus  `json:"reconciliation_status" db:"reconciliation_status"`

	// Metadata
	CreatedAt           time.Time              `json:"created_at" db:"created_at"`
	UpdatedAt           time.Time              `json:"updated_at" db:"updated_at"`
}

// TradeLifecycle represents the lifecycle stage of a trade.
type TradeLifecycle string

const (
	LifecycleDetected    TradeLifecycle = "DETECTED"
	LifecycleValidated   TradeLifecycle = "VALIDATED"
	LifecycleBuying      TradeLifecycle = "BUYING"
	LifecycleBought      TradeLifecycle = "BOUGHT"
	LifecycleTransferring TradeLifecycle = "TRANSFERRING"
	LifecycleSelling     TradeLifecycle = "SELLING"
	LifecycleSold        TradeLifecycle = "SOLD"
	LifecycleReconciled  TradeLifecycle = "RECONCILED"
	LifecycleFailed      TradeLifecycle = "FAILED"
)

// String returns the string representation of the lifecycle.
func (l TradeLifecycle) String() string {
	return string(l)
}

// BalanceSnapshot represents account balances at a specific point in time.
type BalanceSnapshot struct {
	Timestamp      time.Time                    `json:"timestamp"`
	Exchanges      map[string]ExchangeBalances  `json:"exchanges"`
	TotalUSD       float64                      `json:"total_usd"`        // Total balance in USD
	SnapshotID     string                       `json:"snapshot_id"`      // Unique snapshot ID
}

// ExchangeBalances represents balances on a single exchange.
type ExchangeBalances struct {
	ExchangeName string             `json:"exchange_name"`
	Assets       map[string]float64 `json:"assets"` // asset → amount (e.g., "USDT" → 1000.0)
	Timestamp    time.Time          `json:"timestamp"`
	Available    map[string]float64 `json:"available"` // Available balances
	Locked       map[string]float64 `json:"locked"`    // Locked balances
}

// ExecutionEvent represents a single event in the trade execution timeline.
type ExecutionEvent struct {
	Timestamp   time.Time          `json:"timestamp"`
	Stage       TradeLifecycle     `json:"stage"`
	Event       string             `json:"event"`        // e.g., "buy_order_placed"
	Details     map[string]interface{} `json:"details"` // Additional context
	Success     bool               `json:"success"`
	Error       string             `json:"error,omitempty"`
}

// ReconciliationStatus represents the reconciliation result status.
type ReconciliationStatus string

const (
	ReconciliationPending ReconciliationStatus = "PENDING"
	ReconciliationPass    ReconciliationStatus = "PASS"
	ReconciliationWarning ReconciliationStatus = "WARNING"    // Minor discrepancy within tolerance
	ReconciliationFail    ReconciliationStatus = "FAIL"       // Discrepancy exceeds tolerance
	ReconciliationError   ReconciliationStatus = "ERROR"      // Reconciliation failed to run
)

// String returns the string representation of the status.
func (r ReconciliationStatus) String() string {
	return string(r)
}

// ReconciliationResult represents the outcome of reconciliation.
type ReconciliationResult struct {
	Status              ReconciliationStatus `json:"status"`
	Timestamp           time.Time            `json:"timestamp"`

	// Expected values (from trade parameters)
	ExpectedProfit      ExpectedProfit       `json:"expected_profit"`

	// Actual values (from balance deltas)
	ActualProfit        ActualProfit         `json:"actual_profit"`

	// Discrepancy analysis
	Discrepancy         Discrepancy          `json:"discrepancy"`

	// Balance deltas
	BalanceDeltas       []BalanceDelta       `json:"balance_deltas"`

	// Additional metadata
	TolerancePercent    float64              `json:"tolerance_percent"`
	ReconcilerVersion   string               `json:"reconciler_version"`
}

// ExpectedProfit represents the expected profit from trade parameters.
type ExpectedProfit struct {
	BuyCost           float64 `json:"buy_cost"`           // Amount + fees on buy side
	BuyFees           float64 `json:"buy_fees"`
	SellRevenue       float64 `json:"sell_revenue"`       // Amount - fees on sell side
	SellFees          float64 `json:"sell_fees"`
	NetProfit         float64 `json:"net_profit"`         // Revenue - Cost
	ProfitPercent     float64 `json:"profit_percent"`     // (NetProfit / BuyCost) * 100
	EstimatedSlippage float64 `json:"estimated_slippage"` // Estimated slippage %
}

// ActualProfit represents the actual profit from balance deltas.
type ActualProfit struct {
	TotalBalanceChange float64 `json:"total_balance_change"` // Net USD balance change
	NetProfit          float64 `json:"net_profit"`           // Calculated profit
	ProfitPercent      float64 `json:"profit_percent"`
	ActualSlippage     float64 `json:"actual_slippage"`      // Actual slippage %
}

// Discrepancy represents the difference between expected and actual profit.
type Discrepancy struct {
	HasDiscrepancy      bool    `json:"has_discrepancy"`
	AbsoluteDifference  float64 `json:"absolute_difference"`  // Expected - Actual (USD)
	PercentageDifference float64 `json:"percentage_difference"` // (Difference / Expected) * 100
	ExceedsTolerance    bool    `json:"exceeds_tolerance"`
	Severity            string  `json:"severity"`             // "NONE", "WARNING", "CRITICAL"
	PossibleCauses      []string `json:"possible_causes"`     // List of potential reasons
}

// BalanceDelta represents the balance change for a specific asset on an exchange.
type BalanceDelta struct {
	Exchange      string  `json:"exchange"`
	Asset         string  `json:"asset"`
	BalanceBefore float64 `json:"balance_before"`
	BalanceAfter  float64 `json:"balance_after"`
	Delta         float64 `json:"delta"` // After - Before
	DeltaUSD      float64 `json:"delta_usd"` // Delta converted to USD
}

// MarshalJSON implements custom JSON marshaling for database storage.
func (b BalanceSnapshot) MarshalJSON() ([]byte, error) {
	type Alias BalanceSnapshot
	return json.Marshal(&struct {
		*Alias
	}{
		Alias: (*Alias)(&b),
	})
}

// UnmarshalJSON implements custom JSON unmarshaling from database.
func (b *BalanceSnapshot) UnmarshalJSON(data []byte) error {
	type Alias BalanceSnapshot
	aux := &struct {
		*Alias
	}{
		Alias: (*Alias)(b),
	}
	return json.Unmarshal(data, aux)
}
```

### Balance Snapshot Capture

**Capture balances from all exchanges:**

```go
// internal/audit/balance_snapshot.go
package audit

import (
	"context"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges"
)

// BalanceSnapshotCapturer captures balance snapshots from exchanges.
type BalanceSnapshotCapturer struct {
	ascendex  exchanges.Client
	mtpelerin exchanges.Client
}

// NewBalanceSnapshotCapturer creates a new balance snapshot capturer.
func NewBalanceSnapshotCapturer(ascendex, mtpelerin exchanges.Client) *BalanceSnapshotCapturer {
	return &BalanceSnapshotCapturer{
		ascendex:  ascendex,
		mtpelerin: mtpelerin,
	}
}

// CaptureSnapshot captures current balances from all exchanges.
func (c *BalanceSnapshotCapturer) CaptureSnapshot(ctx context.Context) (*BalanceSnapshot, error) {
	snapshotID := uuid.New().String()
	timestamp := time.Now()

	log.Info().
		Str("snapshot_id", snapshotID).
		Time("timestamp", timestamp).
		Msg("capturing balance snapshot")

	snapshot := &BalanceSnapshot{
		Timestamp:  timestamp,
		Exchanges:  make(map[string]ExchangeBalances),
		SnapshotID: snapshotID,
	}

	// Capture AscendEX balances
	ascendexBalances, err := c.captureExchangeBalances(ctx, "AscendEX", c.ascendex)
	if err != nil {
		return nil, fmt.Errorf("capturing AscendEX balances: %w", err)
	}
	snapshot.Exchanges["AscendEX"] = ascendexBalances

	// Capture Mt Pelerin balances
	mtpelerinBalances, err := c.captureExchangeBalances(ctx, "MtPelerin", c.mtpelerin)
	if err != nil {
		return nil, fmt.Errorf("capturing Mt Pelerin balances: %w", err)
	}
	snapshot.Exchanges["MtPelerin"] = mtpelerinBalances

	// Calculate total USD value
	snapshot.TotalUSD = c.calculateTotalUSD(snapshot)

	log.Info().
		Str("snapshot_id", snapshotID).
		Float64("total_usd", snapshot.TotalUSD).
		Int("exchanges", len(snapshot.Exchanges)).
		Msg("balance snapshot captured successfully")

	return snapshot, nil
}

// captureExchangeBalances captures balances from a single exchange.
func (c *BalanceSnapshotCapturer) captureExchangeBalances(
	ctx context.Context,
	exchangeName string,
	client exchanges.Client,
) (ExchangeBalances, error) {
	// Fetch balances from exchange API
	balances, err := client.GetBalances(ctx)
	if err != nil {
		return ExchangeBalances{}, fmt.Errorf("fetching balances from %s: %w", exchangeName, err)
	}

	// Validate balances response
	if err := c.validateBalances(balances); err != nil {
		return ExchangeBalances{}, fmt.Errorf("validating balances from %s: %w", exchangeName, err)
	}

	exchangeBalances := ExchangeBalances{
		ExchangeName: exchangeName,
		Assets:       make(map[string]float64),
		Available:    make(map[string]float64),
		Locked:       make(map[string]float64),
		Timestamp:    time.Now(),
	}

	// Map balances to structured format
	for asset, amount := range balances {
		exchangeBalances.Assets[asset] = amount

		// For MVP, assume all balances are available (no locked funds)
		// This should be extended to fetch actual available/locked split
		exchangeBalances.Available[asset] = amount
		exchangeBalances.Locked[asset] = 0.0
	}

	log.Debug().
		Str("exchange", exchangeName).
		Interface("balances", exchangeBalances.Assets).
		Msg("exchange balances captured")

	return exchangeBalances, nil
}

// validateBalances validates the balances response.
func (c *BalanceSnapshotCapturer) validateBalances(balances map[string]float64) error {
	if balances == nil {
		return fmt.Errorf("balances map is nil")
	}

	// Validate each balance is non-negative
	for asset, amount := range balances {
		if amount < 0 {
			return fmt.Errorf("negative balance for asset %s: %.6f", asset, amount)
		}
	}

	return nil
}

// calculateTotalUSD calculates total balance in USD.
// For MVP, assumes USDT = 1 USD and uses current xDai price.
func (c *BalanceSnapshotCapturer) calculateTotalUSD(snapshot *BalanceSnapshot) float64 {
	totalUSD := 0.0

	for _, exchangeBalances := range snapshot.Exchanges {
		for asset, amount := range exchangeBalances.Assets {
			switch asset {
			case "USDT":
				totalUSD += amount // USDT = 1:1 with USD
			case "xDai":
				// For MVP, assume xDai ≈ 1 USD (should use current price in production)
				totalUSD += amount
			default:
				log.Warn().
					Str("asset", asset).
					Msg("unknown asset in balance snapshot, assuming 0 USD value")
			}
		}
	}

	return totalUSD
}

// CalculateBalanceDelta calculates the balance change between two snapshots.
func CalculateBalanceDelta(before, after *BalanceSnapshot) []BalanceDelta {
	deltas := make([]BalanceDelta, 0)

	// Collect all unique exchange+asset pairs
	pairs := make(map[string]bool)
	for exchange, balances := range before.Exchanges {
		for asset := range balances.Assets {
			pairs[exchange+":"+asset] = true
		}
	}
	for exchange, balances := range after.Exchanges {
		for asset := range balances.Assets {
			pairs[exchange+":"+asset] = true
		}
	}

	// Calculate delta for each pair
	for pair := range pairs {
		// Parse exchange:asset
		var exchange, asset string
		fmt.Sscanf(pair, "%s:%s", &exchange, &asset)

		balanceBefore := 0.0
		if beforeEx, ok := before.Exchanges[exchange]; ok {
			if amount, ok := beforeEx.Assets[asset]; ok {
				balanceBefore = amount
			}
		}

		balanceAfter := 0.0
		if afterEx, ok := after.Exchanges[exchange]; ok {
			if amount, ok := afterEx.Assets[asset]; ok {
				balanceAfter = amount
			}
		}

		delta := balanceAfter - balanceBefore

		// Convert to USD (simplified for MVP)
		deltaUSD := delta
		if asset == "USDT" {
			deltaUSD = delta
		} else if asset == "xDai" {
			deltaUSD = delta // Assume xDai ≈ 1 USD
		}

		deltas = append(deltas, BalanceDelta{
			Exchange:      exchange,
			Asset:         asset,
			BalanceBefore: balanceBefore,
			BalanceAfter:  balanceAfter,
			Delta:         delta,
			DeltaUSD:      deltaUSD,
		})
	}

	return deltas
}
```

### Reconciliation Engine

**Reconcile expected vs actual profit:**

```go
// internal/audit/reconciliation.go
package audit

import (
	"context"
	"fmt"
	"math"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/trading/execution"
)

// ReconciliationEngine reconciles trade execution with balance changes.
type ReconciliationEngine struct {
	tolerancePercent float64 // Tolerance for discrepancy (default 0.1%)
	version          string  // Reconciler version for auditing
}

// NewReconciliationEngine creates a new reconciliation engine.
func NewReconciliationEngine(tolerancePercent float64) *ReconciliationEngine {
	return &ReconciliationEngine{
		tolerancePercent: tolerancePercent,
		version:          "1.0.0",
	}
}

// Reconcile reconciles a trade execution with balance snapshots.
func (e *ReconciliationEngine) Reconcile(
	ctx context.Context,
	trade *execution.TradeResult,
	balancesBefore *BalanceSnapshot,
	balancesAfter *BalanceSnapshot,
) (*ReconciliationResult, error) {

	log.Info().
		Str("trade_id", trade.TradeID).
		Float64("tolerance_percent", e.tolerancePercent).
		Msg("starting trade reconciliation")

	// Calculate expected profit from trade parameters
	expectedProfit := e.calculateExpectedProfit(trade)

	// Calculate actual profit from balance deltas
	actualProfit := e.calculateActualProfit(balancesBefore, balancesAfter)

	// Calculate balance deltas
	balanceDeltas := CalculateBalanceDelta(balancesBefore, balancesAfter)

	// Analyze discrepancy
	discrepancy := e.analyzeDiscrepancy(expectedProfit, actualProfit)

	// Determine reconciliation status
	status := e.determineStatus(discrepancy)

	result := &ReconciliationResult{
		Status:            status,
		Timestamp:         time.Now(),
		ExpectedProfit:    expectedProfit,
		ActualProfit:      actualProfit,
		Discrepancy:       discrepancy,
		BalanceDeltas:     balanceDeltas,
		TolerancePercent:  e.tolerancePercent,
		ReconcilerVersion: e.version,
	}

	// Log reconciliation result
	e.logReconciliationResult(trade.TradeID, result)

	return result, nil
}

// calculateExpectedProfit calculates expected profit from trade parameters.
func (e *ReconciliationEngine) calculateExpectedProfit(trade *execution.TradeResult) ExpectedProfit {
	// Expected buy cost (amount + fees)
	buyCost := trade.ActualAmount
	buyFees := trade.TotalFees / 2.0 // Assume fees split equally (simplification)

	// Expected sell revenue (amount - fees)
	sellRevenue := trade.ActualAmount + trade.NetProfit + trade.TotalFees
	sellFees := trade.TotalFees / 2.0

	// Net profit
	netProfit := trade.NetProfit

	// Profit percentage
	profitPercent := trade.ProfitPercent

	// Estimated slippage
	estimatedSlippage := trade.Slippage

	return ExpectedProfit{
		BuyCost:           buyCost,
		BuyFees:           buyFees,
		SellRevenue:       sellRevenue,
		SellFees:          sellFees,
		NetProfit:         netProfit,
		ProfitPercent:     profitPercent,
		EstimatedSlippage: estimatedSlippage,
	}
}

// calculateActualProfit calculates actual profit from balance deltas.
func (e *ReconciliationEngine) calculateActualProfit(before, after *BalanceSnapshot) ActualProfit {
	// Calculate total balance change in USD
	totalBalanceChange := after.TotalUSD - before.TotalUSD

	// Net profit is the total balance change
	// (assumes no external deposits/withdrawals during trade)
	netProfit := totalBalanceChange

	// Profit percentage (relative to initial balance)
	profitPercent := 0.0
	if before.TotalUSD > 0 {
		profitPercent = (netProfit / before.TotalUSD) * 100.0
	}

	// Actual slippage (calculated from balance deltas if possible)
	// For MVP, use 0.0 as we don't have enough data to calculate it accurately
	actualSlippage := 0.0

	return ActualProfit{
		TotalBalanceChange: totalBalanceChange,
		NetProfit:          netProfit,
		ProfitPercent:      profitPercent,
		ActualSlippage:     actualSlippage,
	}
}

// analyzeDiscrepancy analyzes the discrepancy between expected and actual profit.
func (e *ReconciliationEngine) analyzeDiscrepancy(expected ExpectedProfit, actual ActualProfit) Discrepancy {
	// Calculate absolute difference
	absoluteDifference := expected.NetProfit - actual.NetProfit

	// Calculate percentage difference
	percentageDifference := 0.0
	if expected.NetProfit != 0 {
		percentageDifference = (absoluteDifference / math.Abs(expected.NetProfit)) * 100.0
	}

	// Check if exceeds tolerance
	exceedsTolerance := math.Abs(percentageDifference) > e.tolerancePercent

	// Determine severity
	severity := "NONE"
	hasDiscrepancy := false

	if exceedsTolerance {
		hasDiscrepancy = true
		if math.Abs(percentageDifference) > e.tolerancePercent*2 {
			severity = "CRITICAL"
		} else {
			severity = "WARNING"
		}
	}

	// Possible causes (heuristic analysis)
	possibleCauses := e.determinePossibleCauses(expected, actual, absoluteDifference)

	return Discrepancy{
		HasDiscrepancy:      hasDiscrepancy,
		AbsoluteDifference:  absoluteDifference,
		PercentageDifference: percentageDifference,
		ExceedsTolerance:    exceedsTolerance,
		Severity:            severity,
		PossibleCauses:      possibleCauses,
	}
}

// determinePossibleCauses determines possible causes of discrepancy.
func (e *ReconciliationEngine) determinePossibleCauses(
	expected ExpectedProfit,
	actual ActualProfit,
	difference float64,
) []string {
	causes := make([]string, 0)

	// Heuristic analysis based on difference magnitude and characteristics
	if math.Abs(difference) < 0.01 {
		causes = append(causes, "Rounding error (negligible)")
	}

	if difference > 0 {
		// Expected > Actual (loss)
		causes = append(causes, "Higher slippage than estimated")
		causes = append(causes, "Additional fees not accounted for")
		causes = append(causes, "Price movement during execution")
	} else {
		// Actual > Expected (gain)
		causes = append(causes, "Lower slippage than estimated")
		causes = append(causes, "Favorable price movement")
	}

	// Check for large discrepancies
	if math.Abs(difference) > expected.NetProfit*0.5 {
		causes = append(causes, "CRITICAL: Major accounting error - investigate immediately")
		causes = append(causes, "Possible incomplete trade execution")
		causes = append(causes, "Possible balance snapshot timing issue")
	}

	return causes
}

// determineStatus determines reconciliation status based on discrepancy.
func (e *ReconciliationEngine) determineStatus(discrepancy Discrepancy) ReconciliationStatus {
	if !discrepancy.HasDiscrepancy {
		return ReconciliationPass
	}

	if discrepancy.ExceedsTolerance {
		if discrepancy.Severity == "CRITICAL" {
			return ReconciliationFail
		}
		return ReconciliationWarning
	}

	return ReconciliationPass
}

// logReconciliationResult logs the reconciliation result.
func (e *ReconciliationEngine) logReconciliationResult(tradeID string, result *ReconciliationResult) {
	logger := log.Info()
	if result.Status == ReconciliationFail {
		logger = log.Error()
	} else if result.Status == ReconciliationWarning {
		logger = log.Warn()
	}

	logger.
		Str("trade_id", tradeID).
		Str("status", result.Status.String()).
		Float64("expected_profit", result.ExpectedProfit.NetProfit).
		Float64("actual_profit", result.ActualProfit.NetProfit).
		Float64("absolute_difference", result.Discrepancy.AbsoluteDifference).
		Float64("percentage_difference", result.Discrepancy.PercentageDifference).
		Float64("tolerance_percent", e.tolerancePercent).
		Bool("exceeds_tolerance", result.Discrepancy.ExceedsTolerance).
		Str("severity", result.Discrepancy.Severity).
		Msg("trade reconciliation completed")

	// Log discrepancy details if any
	if result.Discrepancy.HasDiscrepancy {
		log.Warn().
			Str("trade_id", tradeID).
			Strs("possible_causes", result.Discrepancy.PossibleCauses).
			Msg("reconciliation discrepancy detected")
	}
}

// GenerateReconciliationReport generates a human-readable reconciliation report.
func (e *ReconciliationEngine) GenerateReconciliationReport(result *ReconciliationResult) string {
	report := fmt.Sprintf("Reconciliation Report\n")
	report += fmt.Sprintf("====================\n\n")
	report += fmt.Sprintf("Status: %s\n", result.Status)
	report += fmt.Sprintf("Timestamp: %s\n\n", result.Timestamp.Format(time.RFC3339))

	report += fmt.Sprintf("Expected Profit:\n")
	report += fmt.Sprintf("  Buy Cost: $%.2f (Fees: $%.2f)\n", result.ExpectedProfit.BuyCost, result.ExpectedProfit.BuyFees)
	report += fmt.Sprintf("  Sell Revenue: $%.2f (Fees: $%.2f)\n", result.ExpectedProfit.SellRevenue, result.ExpectedProfit.SellFees)
	report += fmt.Sprintf("  Net Profit: $%.2f (%.2f%%)\n\n", result.ExpectedProfit.NetProfit, result.ExpectedProfit.ProfitPercent)

	report += fmt.Sprintf("Actual Profit:\n")
	report += fmt.Sprintf("  Total Balance Change: $%.2f\n", result.ActualProfit.TotalBalanceChange)
	report += fmt.Sprintf("  Net Profit: $%.2f (%.2f%%)\n\n", result.ActualProfit.NetProfit, result.ActualProfit.ProfitPercent)

	if result.Discrepancy.HasDiscrepancy {
		report += fmt.Sprintf("Discrepancy:\n")
		report += fmt.Sprintf("  Absolute Difference: $%.2f\n", result.Discrepancy.AbsoluteDifference)
		report += fmt.Sprintf("  Percentage Difference: %.2f%%\n", result.Discrepancy.PercentageDifference)
		report += fmt.Sprintf("  Exceeds Tolerance (%.2f%%): %v\n", result.TolerancePercent, result.Discrepancy.ExceedsTolerance)
		report += fmt.Sprintf("  Severity: %s\n\n", result.Discrepancy.Severity)

		report += fmt.Sprintf("Possible Causes:\n")
		for _, cause := range result.Discrepancy.PossibleCauses {
			report += fmt.Sprintf("  - %s\n", cause)
		}
		report += "\n"
	}

	report += fmt.Sprintf("Balance Deltas:\n")
	for _, delta := range result.BalanceDeltas {
		report += fmt.Sprintf("  %s %s: %.6f → %.6f (Δ %.6f, $%.2f)\n",
			delta.Exchange, delta.Asset, delta.BalanceBefore, delta.BalanceAfter, delta.Delta, delta.DeltaUSD)
	}

	return report
}
```

### Database Schema for Audit Trail

**Extend trades table with audit trail fields:**

```sql
-- migrations/006_audit_trail.up.sql

-- Add audit trail columns to trades table
ALTER TABLE trades ADD COLUMN IF NOT EXISTS balances_before_json JSONB;
ALTER TABLE trades ADD COLUMN IF NOT EXISTS balances_after_json JSONB;
ALTER TABLE trades ADD COLUMN IF NOT EXISTS reconciliation_json JSONB;
ALTER TABLE trades ADD COLUMN IF NOT EXISTS reconciliation_status VARCHAR(20);
ALTER TABLE trades ADD COLUMN IF NOT EXISTS reconciliation_timestamp TIMESTAMP;

-- Add index for reconciliation status queries
CREATE INDEX IF NOT EXISTS idx_trades_reconciliation_status
ON trades(reconciliation_status)
WHERE reconciliation_status IN ('WARNING', 'FAIL');

-- Add index for reconciliation timestamp
CREATE INDEX IF NOT EXISTS idx_trades_reconciliation_timestamp
ON trades(reconciliation_timestamp DESC);

-- Create audit_snapshots table for detailed snapshot history
CREATE TABLE IF NOT EXISTS audit_snapshots (
    snapshot_id VARCHAR(36) PRIMARY KEY,
    trade_id VARCHAR(36) NOT NULL,
    snapshot_type VARCHAR(20) NOT NULL, -- 'BEFORE' or 'AFTER'
    timestamp TIMESTAMP NOT NULL,
    balances_json JSONB NOT NULL,
    total_usd DECIMAL(20, 6) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),

    CONSTRAINT fk_audit_snapshots_trade FOREIGN KEY (trade_id) REFERENCES trades(trade_id)
);

-- Create index for audit_snapshots queries
CREATE INDEX IF NOT EXISTS idx_audit_snapshots_trade_id ON audit_snapshots(trade_id);
CREATE INDEX IF NOT EXISTS idx_audit_snapshots_timestamp ON audit_snapshots(timestamp DESC);

-- Create reconciliation_reports table for detailed reconciliation history
CREATE TABLE IF NOT EXISTS reconciliation_reports (
    report_id SERIAL PRIMARY KEY,
    trade_id VARCHAR(36) NOT NULL,
    status VARCHAR(20) NOT NULL,
    expected_profit_usd DECIMAL(20, 6) NOT NULL,
    actual_profit_usd DECIMAL(20, 6) NOT NULL,
    absolute_difference_usd DECIMAL(20, 6) NOT NULL,
    percentage_difference DECIMAL(10, 4) NOT NULL,
    exceeds_tolerance BOOLEAN NOT NULL,
    severity VARCHAR(20),
    report_json JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),

    CONSTRAINT fk_reconciliation_reports_trade FOREIGN KEY (trade_id) REFERENCES trades(trade_id)
);

-- Create index for reconciliation_reports queries
CREATE INDEX IF NOT EXISTS idx_reconciliation_reports_trade_id ON reconciliation_reports(trade_id);
CREATE INDEX IF NOT EXISTS idx_reconciliation_reports_status ON reconciliation_reports(status);
CREATE INDEX IF NOT EXISTS idx_reconciliation_reports_severity ON reconciliation_reports(severity);

COMMENT ON TABLE audit_snapshots IS 'Detailed balance snapshots for audit trail';
COMMENT ON TABLE reconciliation_reports IS 'Detailed reconciliation reports for forensic analysis';
COMMENT ON COLUMN trades.balances_before_json IS 'Balance snapshot before trade execution (JSONB)';
COMMENT ON COLUMN trades.balances_after_json IS 'Balance snapshot after trade execution (JSONB)';
COMMENT ON COLUMN trades.reconciliation_json IS 'Full reconciliation result (JSONB)';
COMMENT ON COLUMN trades.reconciliation_status IS 'Reconciliation status: PENDING, PASS, WARNING, FAIL, ERROR';
COMMENT ON COLUMN trades.reconciliation_timestamp IS 'When reconciliation was performed';
```

```sql
-- migrations/006_audit_trail.down.sql

-- Drop tables
DROP TABLE IF EXISTS reconciliation_reports;
DROP TABLE IF EXISTS audit_snapshots;

-- Drop indexes
DROP INDEX IF EXISTS idx_trades_reconciliation_timestamp;
DROP INDEX IF EXISTS idx_trades_reconciliation_status;

-- Drop columns from trades table
ALTER TABLE trades DROP COLUMN IF EXISTS reconciliation_timestamp;
ALTER TABLE trades DROP COLUMN IF EXISTS reconciliation_status;
ALTER TABLE trades DROP COLUMN IF EXISTS reconciliation_json;
ALTER TABLE trades DROP COLUMN IF EXISTS balances_after_json;
ALTER TABLE trades DROP COLUMN IF EXISTS balances_before_json;
```

### Audit Trail Queries (sqlc)

**Type-safe audit trail queries:**

```sql
-- internal/storage/queries/audit_queries.sql

-- name: GetTradeAuditTrail :one
SELECT
    t.trade_id,
    t.timestamp,
    t.pair,
    t.amount_usd,
    t.profit_net,
    t.status,
    t.balances_before_json,
    t.balances_after_json,
    t.reconciliation_json,
    t.reconciliation_status,
    t.reconciliation_timestamp
FROM trades t
WHERE t.trade_id = $1;

-- name: ListTradesWithReconciliationIssues :many
SELECT
    t.trade_id,
    t.timestamp,
    t.pair,
    t.amount_usd,
    t.profit_net,
    t.reconciliation_status,
    t.reconciliation_json->>'severity' AS severity,
    t.reconciliation_json->>'absolute_difference' AS absolute_difference,
    t.reconciliation_json->>'percentage_difference' AS percentage_difference
FROM trades t
WHERE t.reconciliation_status IN ('WARNING', 'FAIL')
ORDER BY
    CASE
        WHEN t.reconciliation_status = 'FAIL' THEN 1
        WHEN t.reconciliation_status = 'WARNING' THEN 2
    END,
    t.timestamp DESC
LIMIT $1;

-- name: GetBalanceSnapshotHistory :many
SELECT
    snapshot_id,
    trade_id,
    snapshot_type,
    timestamp,
    balances_json,
    total_usd
FROM audit_snapshots
WHERE trade_id = $1
ORDER BY timestamp ASC;

-- name: GetReconciliationReport :one
SELECT
    report_id,
    trade_id,
    status,
    expected_profit_usd,
    actual_profit_usd,
    absolute_difference_usd,
    percentage_difference,
    exceeds_tolerance,
    severity,
    report_json,
    created_at
FROM reconciliation_reports
WHERE trade_id = $1
ORDER BY created_at DESC
LIMIT 1;

-- name: InsertBalanceSnapshot :exec
INSERT INTO audit_snapshots (
    snapshot_id,
    trade_id,
    snapshot_type,
    timestamp,
    balances_json,
    total_usd
) VALUES ($1, $2, $3, $4, $5, $6);

-- name: InsertReconciliationReport :exec
INSERT INTO reconciliation_reports (
    trade_id,
    status,
    expected_profit_usd,
    actual_profit_usd,
    absolute_difference_usd,
    percentage_difference,
    exceeds_tolerance,
    severity,
    report_json
) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9);

-- name: UpdateTradeReconciliation :exec
UPDATE trades
SET
    balances_before_json = $2,
    balances_after_json = $3,
    reconciliation_json = $4,
    reconciliation_status = $5,
    reconciliation_timestamp = $6
WHERE trade_id = $1;

-- name: GetReconciliationStats :one
SELECT
    COUNT(*) AS total_trades,
    COUNT(*) FILTER (WHERE reconciliation_status = 'PASS') AS pass_count,
    COUNT(*) FILTER (WHERE reconciliation_status = 'WARNING') AS warning_count,
    COUNT(*) FILTER (WHERE reconciliation_status = 'FAIL') AS fail_count,
    AVG((reconciliation_json->>'percentage_difference')::DECIMAL) AS avg_discrepancy_percent
FROM trades
WHERE reconciliation_status IS NOT NULL
    AND timestamp >= $1;
```

### Integration with Trade Execution

**Integrate audit trail with trade execution flow:**

```go
// internal/trading/execution/executor_with_audit.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/audit"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// ExecutorWithAudit wraps an executor with audit trail functionality.
type ExecutorWithAudit struct {
	executor           Executor
	snapshotCapturer   *audit.BalanceSnapshotCapturer
	reconciler         *audit.ReconciliationEngine
	store              storage.Store
	autoPauseOnFailure bool
}

// NewExecutorWithAudit creates a new executor with audit trail.
func NewExecutorWithAudit(
	executor Executor,
	snapshotCapturer *audit.BalanceSnapshotCapturer,
	reconciler *audit.ReconciliationEngine,
	store storage.Store,
	autoPauseOnFailure bool,
) *ExecutorWithAudit {
	return &ExecutorWithAudit{
		executor:           executor,
		snapshotCapturer:   snapshotCapturer,
		reconciler:         reconciler,
		store:              store,
		autoPauseOnFailure: autoPauseOnFailure,
	}
}

// Execute executes a trade with complete audit trail.
func (e *ExecutorWithAudit) Execute(ctx context.Context, req *TradeRequest) (*TradeResult, error) {
	log.Info().
		Str("trade_id", req.OpportunityID).
		Msg("executing trade with audit trail")

	// Step 1: Capture balance snapshot BEFORE trade
	balancesBefore, err := e.snapshotCapturer.CaptureSnapshot(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to capture balance snapshot before trade")
		return nil, fmt.Errorf("capturing balance snapshot before trade: %w", err)
	}

	log.Info().
		Str("snapshot_id", balancesBefore.SnapshotID).
		Float64("total_usd_before", balancesBefore.TotalUSD).
		Msg("balance snapshot captured before trade")

	// Step 2: Execute trade
	result, err := e.executor.Execute(ctx, req)
	if err != nil {
		log.Error().Err(err).Msg("trade execution failed")
		return nil, fmt.Errorf("executing trade: %w", err)
	}

	// Step 3: Capture balance snapshot AFTER trade
	balancesAfter, err := e.snapshotCapturer.CaptureSnapshot(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to capture balance snapshot after trade")
		// Continue anyway - we have the trade result
		// But mark reconciliation as ERROR
	}

	if balancesAfter != nil {
		log.Info().
			Str("snapshot_id", balancesAfter.SnapshotID).
			Float64("total_usd_after", balancesAfter.TotalUSD).
			Msg("balance snapshot captured after trade")
	}

	// Step 4: Run reconciliation
	var reconciliation *audit.ReconciliationResult
	if balancesBefore != nil && balancesAfter != nil {
		reconciliation, err = e.reconciler.Reconcile(ctx, result, balancesBefore, balancesAfter)
		if err != nil {
			log.Error().Err(err).Msg("reconciliation failed")
			reconciliation = &audit.ReconciliationResult{
				Status:    audit.ReconciliationError,
				Timestamp: time.Now(),
			}
		}
	} else {
		log.Warn().Msg("skipping reconciliation due to missing balance snapshots")
		reconciliation = &audit.ReconciliationResult{
			Status:    audit.ReconciliationError,
			Timestamp: time.Now(),
		}
	}

	// Step 5: Persist audit trail
	if err := e.persistAuditTrail(ctx, result, balancesBefore, balancesAfter, reconciliation); err != nil {
		log.Error().Err(err).Msg("failed to persist audit trail")
		// Don't fail the trade, but log the error
	}

	// Step 6: Handle reconciliation failures
	if reconciliation.Status == audit.ReconciliationFail {
		log.Error().
			Str("trade_id", result.TradeID).
			Float64("discrepancy_percent", reconciliation.Discrepancy.PercentageDifference).
			Str("severity", reconciliation.Discrepancy.Severity).
			Msg("CRITICAL: Reconciliation failed - discrepancy exceeds tolerance")

		// Create incident
		if err := e.createReconciliationIncident(ctx, result, reconciliation); err != nil {
			log.Error().Err(err).Msg("failed to create reconciliation incident")
		}

		// Auto-pause trading if enabled
		if e.autoPauseOnFailure {
			log.Warn().Msg("auto-pausing trading due to reconciliation failure")
			// Trigger pause via system state manager
			// (implementation depends on system architecture)
		}
	}

	// Attach audit trail to result
	result.BalancesBefore = balancesBefore.Exchanges
	result.BalancesAfter = balancesAfter.Exchanges

	return result, nil
}

// persistAuditTrail persists the complete audit trail to database.
func (e *ExecutorWithAudit) persistAuditTrail(
	ctx context.Context,
	result *TradeResult,
	balancesBefore *audit.BalanceSnapshot,
	balancesAfter *audit.BalanceSnapshot,
	reconciliation *audit.ReconciliationResult,
) error {

	// Update trade record with audit trail data
	err := e.store.UpdateTradeReconciliation(ctx, storage.UpdateTradeReconciliationParams{
		TradeID:                 result.TradeID,
		BalancesBeforeJSON:      balancesBefore,
		BalancesAfterJSON:       balancesAfter,
		ReconciliationJSON:      reconciliation,
		ReconciliationStatus:    reconciliation.Status.String(),
		ReconciliationTimestamp: reconciliation.Timestamp,
	})

	if err != nil {
		return fmt.Errorf("updating trade reconciliation: %w", err)
	}

	// Persist balance snapshots to audit_snapshots table
	if err := e.store.InsertBalanceSnapshot(ctx, storage.InsertBalanceSnapshotParams{
		SnapshotID:   balancesBefore.SnapshotID,
		TradeID:      result.TradeID,
		SnapshotType: "BEFORE",
		Timestamp:    balancesBefore.Timestamp,
		BalancesJSON: balancesBefore,
		TotalUSD:     balancesBefore.TotalUSD,
	}); err != nil {
		log.Error().Err(err).Msg("failed to insert BEFORE balance snapshot")
	}

	if err := e.store.InsertBalanceSnapshot(ctx, storage.InsertBalanceSnapshotParams{
		SnapshotID:   balancesAfter.SnapshotID,
		TradeID:      result.TradeID,
		SnapshotType: "AFTER",
		Timestamp:    balancesAfter.Timestamp,
		BalancesJSON: balancesAfter,
		TotalUSD:     balancesAfter.TotalUSD,
	}); err != nil {
		log.Error().Err(err).Msg("failed to insert AFTER balance snapshot")
	}

	// Persist reconciliation report to reconciliation_reports table
	if err := e.store.InsertReconciliationReport(ctx, storage.InsertReconciliationReportParams{
		TradeID:                result.TradeID,
		Status:                 reconciliation.Status.String(),
		ExpectedProfitUSD:      reconciliation.ExpectedProfit.NetProfit,
		ActualProfitUSD:        reconciliation.ActualProfit.NetProfit,
		AbsoluteDifferenceUSD:  reconciliation.Discrepancy.AbsoluteDifference,
		PercentageDifference:   reconciliation.Discrepancy.PercentageDifference,
		ExceedsTolerance:       reconciliation.Discrepancy.ExceedsTolerance,
		Severity:               reconciliation.Discrepancy.Severity,
		ReportJSON:             reconciliation,
	}); err != nil {
		log.Error().Err(err).Msg("failed to insert reconciliation report")
	}

	log.Info().
		Str("trade_id", result.TradeID).
		Str("reconciliation_status", reconciliation.Status.String()).
		Msg("audit trail persisted successfully")

	return nil
}

// createReconciliationIncident creates an incident for reconciliation failure.
func (e *ExecutorWithAudit) createReconciliationIncident(
	ctx context.Context,
	result *TradeResult,
	reconciliation *audit.ReconciliationResult,
) error {

	// Generate reconciliation report
	report := e.reconciler.GenerateReconciliationReport(reconciliation)

	// Create incident (implementation depends on incident system)
	log.Error().
		Str("trade_id", result.TradeID).
		Str("report", report).
		Msg("reconciliation incident created")

	// TODO: Create actual incident record in incidents table
	// This would integrate with the incident management system from Epic 6 Story 6.4

	return nil
}

// Mode returns the trading mode of the underlying executor.
func (e *ExecutorWithAudit) Mode() TradingMode {
	return e.executor.Mode()
}

// Close closes the executor and releases resources.
func (e *ExecutorWithAudit) Close() error {
	return e.executor.Close()
}
```

### Forensics CLI Commands

**CLI commands for audit trail investigation:**

```go
// cmd/botctl/forensics.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"os"
	"text/tabwriter"
	"time"

	"github.com/spf13/cobra"

	"github.com/marcel/bot_Abritage/internal/audit"
	"github.com/marcel/bot_Abritage/internal/storage"
)

var auditCmd = &cobra.Command{
	Use:   "audit",
	Short: "Audit trail and forensics commands",
	Long:  "Commands for investigating trades, reconciliation, and balance snapshots",
}

var auditTradeCmd = &cobra.Command{
	Use:   "trade <trade_id>",
	Short: "Display complete audit trail for a trade",
	Args:  cobra.ExactArgs(1),
	RunE:  runAuditTrade,
}

var auditIssuesCmd = &cobra.Command{
	Use:   "issues",
	Short: "List trades with reconciliation issues",
	RunE:  runAuditIssues,
}

var auditReconcileCmd = &cobra.Command{
	Use:   "reconcile <trade_id>",
	Short: "Re-run reconciliation for a specific trade",
	Args:  cobra.ExactArgs(1),
	RunE:  runAuditReconcile,
}

func init() {
	auditCmd.AddCommand(auditTradeCmd)
	auditCmd.AddCommand(auditIssuesCmd)
	auditCmd.AddCommand(auditReconcileCmd)

	rootCmd.AddCommand(auditCmd)
}

func runAuditTrade(cmd *cobra.Command, args []string) error {
	tradeID := args[0]

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Initialize storage
	store, err := storage.NewStore(config.DatabaseURL)
	if err != nil {
		return fmt.Errorf("initializing storage: %w", err)
	}
	defer store.Close()

	// Get complete audit trail
	auditTrail, err := store.GetTradeAuditTrail(ctx, tradeID)
	if err != nil {
		return fmt.Errorf("fetching audit trail: %w", err)
	}

	// Display audit trail
	fmt.Printf("Audit Trail for Trade: %s\n", tradeID)
	fmt.Printf("=====================================\n\n")

	fmt.Printf("Trade Details:\n")
	fmt.Printf("  Trade ID: %s\n", auditTrail.TradeID)
	fmt.Printf("  Timestamp: %s\n", auditTrail.Timestamp.Format(time.RFC3339))
	fmt.Printf("  Pair: %s\n", auditTrail.Pair)
	fmt.Printf("  Amount: $%.2f\n", auditTrail.AmountUSD)
	fmt.Printf("  Net Profit: $%.2f\n", auditTrail.ProfitNet)
	fmt.Printf("  Status: %s\n\n", auditTrail.Status)

	// Display balance snapshots
	if auditTrail.BalancesBeforeJSON != nil {
		fmt.Printf("Balances BEFORE Trade:\n")
		displayBalanceSnapshot(auditTrail.BalancesBeforeJSON)
		fmt.Println()
	}

	if auditTrail.BalancesAfterJSON != nil {
		fmt.Printf("Balances AFTER Trade:\n")
		displayBalanceSnapshot(auditTrail.BalancesAfterJSON)
		fmt.Println()
	}

	// Display reconciliation
	if auditTrail.ReconciliationJSON != nil {
		fmt.Printf("Reconciliation:\n")
		fmt.Printf("  Status: %s\n", auditTrail.ReconciliationStatus)
		fmt.Printf("  Timestamp: %s\n", auditTrail.ReconciliationTimestamp.Format(time.RFC3339))

		var reconciliation audit.ReconciliationResult
		if err := json.Unmarshal(auditTrail.ReconciliationJSON, &reconciliation); err == nil {
			displayReconciliationResult(&reconciliation)
		}
	}

	return nil
}

func runAuditIssues(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Initialize storage
	store, err := storage.NewStore(config.DatabaseURL)
	if err != nil {
		return fmt.Errorf("initializing storage: %w", err)
	}
	defer store.Close()

	// Get trades with reconciliation issues
	issues, err := store.ListTradesWithReconciliationIssues(ctx, 50)
	if err != nil {
		return fmt.Errorf("fetching reconciliation issues: %w", err)
	}

	if len(issues) == 0 {
		fmt.Println("No reconciliation issues found.")
		return nil
	}

	fmt.Printf("Trades with Reconciliation Issues (%d found)\n", len(issues))
	fmt.Printf("===============================================\n\n")

	// Create tabwriter for aligned output
	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "Trade ID\tTimestamp\tPair\tAmount\tProfit\tStatus\tSeverity\tDifference")
	fmt.Fprintln(w, "--------\t---------\t----\t------\t------\t------\t--------\t----------")

	for _, issue := range issues {
		fmt.Fprintf(w, "%s\t%s\t%s\t$%.2f\t$%.2f\t%s\t%s\t$%s\n",
			issue.TradeID[:8]+"...",
			issue.Timestamp.Format("2006-01-02 15:04"),
			issue.Pair,
			issue.AmountUSD,
			issue.ProfitNet,
			issue.ReconciliationStatus,
			issue.Severity,
			issue.AbsoluteDifference,
		)
	}

	w.Flush()

	return nil
}

func runAuditReconcile(cmd *cobra.Command, args []string) error {
	tradeID := args[0]

	fmt.Printf("Re-running reconciliation for trade: %s\n", tradeID)
	fmt.Println("(Not implemented in MVP - manual investigation required)")

	return nil
}

func displayBalanceSnapshot(snapshotJSON []byte) {
	var snapshot audit.BalanceSnapshot
	if err := json.Unmarshal(snapshotJSON, &snapshot); err != nil {
		fmt.Printf("  Error parsing snapshot: %v\n", err)
		return
	}

	fmt.Printf("  Timestamp: %s\n", snapshot.Timestamp.Format(time.RFC3339))
	fmt.Printf("  Total USD: $%.2f\n", snapshot.TotalUSD)
	fmt.Printf("  Exchanges:\n")

	for exchangeName, balances := range snapshot.Exchanges {
		fmt.Printf("    %s:\n", exchangeName)
		for asset, amount := range balances.Assets {
			fmt.Printf("      %s: %.6f\n", asset, amount)
		}
	}
}

func displayReconciliationResult(reconciliation *audit.ReconciliationResult) {
	fmt.Printf("\n  Expected Profit:\n")
	fmt.Printf("    Buy Cost: $%.2f (Fees: $%.2f)\n", reconciliation.ExpectedProfit.BuyCost, reconciliation.ExpectedProfit.BuyFees)
	fmt.Printf("    Sell Revenue: $%.2f (Fees: $%.2f)\n", reconciliation.ExpectedProfit.SellRevenue, reconciliation.ExpectedProfit.SellFees)
	fmt.Printf("    Net Profit: $%.2f (%.2f%%)\n", reconciliation.ExpectedProfit.NetProfit, reconciliation.ExpectedProfit.ProfitPercent)

	fmt.Printf("\n  Actual Profit:\n")
	fmt.Printf("    Total Balance Change: $%.2f\n", reconciliation.ActualProfit.TotalBalanceChange)
	fmt.Printf("    Net Profit: $%.2f (%.2f%%)\n", reconciliation.ActualProfit.NetProfit, reconciliation.ActualProfit.ProfitPercent)

	if reconciliation.Discrepancy.HasDiscrepancy {
		fmt.Printf("\n  Discrepancy:\n")
		fmt.Printf("    Absolute Difference: $%.2f\n", reconciliation.Discrepancy.AbsoluteDifference)
		fmt.Printf("    Percentage Difference: %.2f%%\n", reconciliation.Discrepancy.PercentageDifference)
		fmt.Printf("    Exceeds Tolerance: %v\n", reconciliation.Discrepancy.ExceedsTolerance)
		fmt.Printf("    Severity: %s\n", reconciliation.Discrepancy.Severity)

		fmt.Printf("\n  Possible Causes:\n")
		for _, cause := range reconciliation.Discrepancy.PossibleCauses {
			fmt.Printf("    - %s\n", cause)
		}
	}
}
```

### Unit Tests

**Audit Trail Tests:**

```go
// internal/audit/trail_test.go
package audit

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestBalanceSnapshot_MarshalJSON(t *testing.T) {
	snapshot := BalanceSnapshot{
		Timestamp:  time.Now(),
		SnapshotID: "test-123",
		Exchanges: map[string]ExchangeBalances{
			"AscendEX": {
				ExchangeName: "AscendEX",
				Assets: map[string]float64{
					"USDT": 1000.0,
					"xDai": 100.0,
				},
			},
		},
		TotalUSD: 1100.0,
	}

	// Marshal to JSON
	data, err := snapshot.MarshalJSON()
	assert.NoError(t, err)
	assert.NotEmpty(t, data)

	// Unmarshal from JSON
	var parsed BalanceSnapshot
	err = parsed.UnmarshalJSON(data)
	assert.NoError(t, err)
	assert.Equal(t, snapshot.SnapshotID, parsed.SnapshotID)
	assert.Equal(t, snapshot.TotalUSD, parsed.TotalUSD)
}

func TestCalculateBalanceDelta(t *testing.T) {
	before := &BalanceSnapshot{
		Exchanges: map[string]ExchangeBalances{
			"AscendEX": {
				Assets: map[string]float64{
					"USDT": 1000.0,
					"xDai": 0.0,
				},
			},
		},
	}

	after := &BalanceSnapshot{
		Exchanges: map[string]ExchangeBalances{
			"AscendEX": {
				Assets: map[string]float64{
					"USDT": 900.0,
					"xDai": 100.0,
				},
			},
		},
	}

	deltas := CalculateBalanceDelta(before, after)

	assert.Len(t, deltas, 2)

	// Find USDT delta
	usdtDelta := findDelta(deltas, "AscendEX", "USDT")
	assert.NotNil(t, usdtDelta)
	assert.Equal(t, 1000.0, usdtDelta.BalanceBefore)
	assert.Equal(t, 900.0, usdtDelta.BalanceAfter)
	assert.Equal(t, -100.0, usdtDelta.Delta)

	// Find xDai delta
	xdaiDelta := findDelta(deltas, "AscendEX", "xDai")
	assert.NotNil(t, xdaiDelta)
	assert.Equal(t, 0.0, xdaiDelta.BalanceBefore)
	assert.Equal(t, 100.0, xdaiDelta.BalanceAfter)
	assert.Equal(t, 100.0, xdaiDelta.Delta)
}

func findDelta(deltas []BalanceDelta, exchange, asset string) *BalanceDelta {
	for _, delta := range deltas {
		if delta.Exchange == exchange && delta.Asset == asset {
			return &delta
		}
	}
	return nil
}
```

**Reconciliation Tests:**

```go
// internal/audit/reconciliation_test.go
package audit

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/trading/execution"
)

func TestReconciliationEngine_SuccessfulReconciliation(t *testing.T) {
	engine := NewReconciliationEngine(0.1) // 0.1% tolerance

	trade := &execution.TradeResult{
		TradeID:         "trade-123",
		Success:         true,
		ActualAmount:    100.0,
		NetProfit:       2.0,
		TotalFees:       0.2,
		ProfitPercent:   2.0,
		Slippage:        0.1,
	}

	before := &BalanceSnapshot{
		TotalUSD: 1000.0,
	}

	after := &BalanceSnapshot{
		TotalUSD: 1002.0, // Profit matches expected
	}

	ctx := context.Background()
	result, err := engine.Reconcile(ctx, trade, before, after)

	require.NoError(t, err)
	assert.Equal(t, ReconciliationPass, result.Status)
	assert.False(t, result.Discrepancy.HasDiscrepancy)
	assert.False(t, result.Discrepancy.ExceedsTolerance)
}

func TestReconciliationEngine_MinorDiscrepancy(t *testing.T) {
	engine := NewReconciliationEngine(0.1) // 0.1% tolerance

	trade := &execution.TradeResult{
		ActualAmount:  100.0,
		NetProfit:     2.0,
		TotalFees:     0.2,
		ProfitPercent: 2.0,
	}

	before := &BalanceSnapshot{
		TotalUSD: 1000.0,
	}

	after := &BalanceSnapshot{
		TotalUSD: 1001.95, // Slight discrepancy (0.05 USD, 0.05%)
	}

	ctx := context.Background()
	result, err := engine.Reconcile(ctx, trade, before, after)

	require.NoError(t, err)
	assert.Equal(t, ReconciliationPass, result.Status)
	assert.True(t, result.Discrepancy.HasDiscrepancy)
	assert.False(t, result.Discrepancy.ExceedsTolerance) // Within 0.1% tolerance
}

func TestReconciliationEngine_MajorDiscrepancy(t *testing.T) {
	engine := NewReconciliationEngine(0.1) // 0.1% tolerance

	trade := &execution.TradeResult{
		ActualAmount:  100.0,
		NetProfit:     2.0,
		TotalFees:     0.2,
		ProfitPercent: 2.0,
	}

	before := &BalanceSnapshot{
		TotalUSD: 1000.0,
	}

	after := &BalanceSnapshot{
		TotalUSD: 1001.0, // Major discrepancy (1 USD loss, -50%)
	}

	ctx := context.Background()
	result, err := engine.Reconcile(ctx, trade, before, after)

	require.NoError(t, err)
	assert.Equal(t, ReconciliationFail, result.Status)
	assert.True(t, result.Discrepancy.HasDiscrepancy)
	assert.True(t, result.Discrepancy.ExceedsTolerance)
	assert.Equal(t, "CRITICAL", result.Discrepancy.Severity)
}

func TestReconciliationEngine_GenerateReport(t *testing.T) {
	engine := NewReconciliationEngine(0.1)

	result := &ReconciliationResult{
		Status:    ReconciliationPass,
		Timestamp: time.Now(),
		ExpectedProfit: ExpectedProfit{
			BuyCost:     100.0,
			BuyFees:     0.1,
			SellRevenue: 102.0,
			SellFees:    0.1,
			NetProfit:   2.0,
		},
		ActualProfit: ActualProfit{
			TotalBalanceChange: 2.0,
			NetProfit:          2.0,
		},
		Discrepancy: Discrepancy{
			HasDiscrepancy: false,
		},
		TolerancePercent: 0.1,
	}

	report := engine.GenerateReconciliationReport(result)

	assert.Contains(t, report, "Reconciliation Report")
	assert.Contains(t, report, "Status: PASS")
	assert.Contains(t, report, "Expected Profit:")
	assert.Contains(t, report, "Actual Profit:")
}
```

### Critical Go Patterns

**🚨 AUDIT TRAIL GOLDEN RULES:**

1. **ALWAYS capture balances before trade** → Capture BEFORE any order placement
2. **ALWAYS capture balances after trade** → Capture AFTER all orders complete
3. **ALWAYS run reconciliation** → Compare expected vs actual for every trade
4. **ALWAYS persist immutably** → INSERT-only, never UPDATE/DELETE audit data
5. **ALWAYS flag discrepancies** → Any difference >0.1% requires investigation
6. **ALWAYS create incidents on failure** → Critical discrepancies trigger incidents
7. **ALWAYS auto-pause on critical issues** → Protect capital on reconciliation failure
8. **NEVER trust balances without validation** → Validate all balance responses

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Execute trade without balance snapshots
result := executor.Execute(ctx, req)
// Missing balance snapshots!

// ❌ WRONG - Skip reconciliation
result := executor.Execute(ctx, req)
persistTrade(result)
// No reconciliation performed!

// ❌ WRONG - Ignore discrepancies
if reconciliation.Status == ReconciliationFail {
	log.Warn().Msg("discrepancy detected")
	// Continue anyway - DANGEROUS!
}

// ❌ WRONG - Update audit trail data
UPDATE trades SET balances_before_json = ? WHERE trade_id = ?
// Violates immutability!
```

**Correct Patterns:**

```go
// ✅ CORRECT - Complete audit trail flow
balancesBefore := snapshotCapturer.CaptureSnapshot(ctx)
result := executor.Execute(ctx, req)
balancesAfter := snapshotCapturer.CaptureSnapshot(ctx)
reconciliation := reconciler.Reconcile(ctx, result, balancesBefore, balancesAfter)

if reconciliation.Status == ReconciliationFail {
	createIncident(ctx, result, reconciliation)
	pauseTrading(ctx)
	return fmt.Errorf("reconciliation failed")
}

persistAuditTrail(ctx, result, balancesBefore, balancesAfter, reconciliation)

// ✅ CORRECT - Immutable persistence
INSERT INTO trades (...) VALUES (...) // INSERT only, never UPDATE

// ✅ CORRECT - Tolerance-based flagging
if math.Abs(discrepancy.PercentageDifference) > tolerancePercent {
	flagForInvestigation(trade)
}
```

### References

**Story Source:**
- Epic 6, Story 6.6: `_bmad-output/planning-artifacts/epics.md` lines 1625-1646

**Functional Requirements:**
- **FR12:** Snapshots balances avant/après trades
- **FR13:** Détection pertes inexpliquées + pause auto
- **FR37:** Persistence immutable trades SQLite
- **FR38:** Persistence état, snapshots, checkpoints, incidents
- **FR39:** Consultation directe SQLite forensics
- **FR45:** Traçabilité complète chaque euro (audit trail complet)

**Non-Functional Requirements:**
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-3:** Masquage secrets logs
- **NFR-REL-3:** CRITIQUE - Tolérance ZÉRO perte données trades
- **NFR-MAINT-1:** Complexité code ≤50 lignes/fonction, cyclomatic ≤10
- **NFR-COMP-2:** CRITIQUE - Rétention logs ≥90j, export CSV fiscal

**Architecture Requirements:**
- **ARCH-5:** Database Layer (sqlc type-safe code generation)
- **ARCH-6:** Databases (SQLite trades immutables, PostgreSQL état système)
- **ARCH-7:** Database Migrations (golang-migrate versionnées rigoureuses)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)
- **ARCH-19:** Code Organization (Dependency Injection, Interface-based, Error wrapping)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring (system_state table)
- Story 5.3: Trade execution with balance snapshots (trade execution flow)
- Story 5.4: Loss detection & auto-pause (pause mechanism)
- Story 6.1: Database schema & migrations (audit tables foundation)
- Story 6.4: Incident logging & forensics (incident creation)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (context wrapping, sentinel errors)
- Database patterns (sqlc, migrations, immutability)
- Logging (zerolog structured logs)
- Concurrency (goroutines, channels, context)

**External Documentation:**
- [Go encoding/json package](https://pkg.go.dev/encoding/json)
- [sqlc Documentation](https://docs.sqlc.dev/)
- [PostgreSQL JSONB](https://www.postgresql.org/docs/current/datatype-json.html)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/audit/trail.go (audit trail data structures)
- internal/audit/balance_snapshot.go (balance snapshot capture)
- internal/audit/reconciliation.go (reconciliation engine)
- internal/audit/trail_test.go (audit trail tests)
- internal/audit/balance_snapshot_test.go (snapshot tests)
- internal/audit/reconciliation_test.go (reconciliation tests)
- internal/trading/execution/executor_with_audit.go (executor with audit trail)
- internal/storage/queries/audit_queries.sql (audit trail queries)
- migrations/006_audit_trail.up.sql (database migration up)
- migrations/006_audit_trail.down.sql (database migration down)
- cmd/botctl/forensics.go (forensics CLI commands)
- tests/integration/audit_trail_test.go (integration tests)
