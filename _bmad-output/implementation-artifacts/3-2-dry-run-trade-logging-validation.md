# Story 3.2: Dry-Run Trade Logging & Validation

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want dry-run trades logged identically to real trades,
So that I can validate the system will work correctly in LIVE mode.

## Acceptance Criteria

**Given** the bot executes a dry-run trade
**When** the trade is logged
**Then** the log format is identical to LIVE trades with flag: dry_run: true

**Given** I review dry-run trade logs
**When** I compare them to expected outcomes
**Then** all calculations match manual verification (spread, fees, net profit)

**Given** multiple dry-run trades have executed
**When** I analyze the logs
**Then** I can verify decision logic, timing, and opportunity detection

**And** Trade logs include: timestamp, pair, spread_detected, would_buy_amount, would_sell_amount, simulated_profit, dry_run: true

## Tasks / Subtasks

- [ ] Design dry-run trade logging schema (AC: #1, #4)
  - [ ] Define JSON schema for dry-run trades
  - [ ] Ensure schema matches LIVE trade schema exactly
  - [ ] Add dry_run boolean field to distinguish modes
  - [ ] Document all required fields (timestamp, pair, spread, amounts, profit)
  - [ ] Create validation rules for all fields

- [ ] Create dry-run trade logger (AC: #1)
  - [ ] Create `internal/trading/dry_run_logger.go`
  - [ ] Implement `LogDryRunTrade(ctx, trade DryRunTrade) error`
  - [ ] Log to trades.log with dry_run: true flag
  - [ ] Use structured logging (zerolog)
  - [ ] Ensure thread-safe logging
  - [ ] Handle logging errors gracefully (never block trading)

- [ ] Implement dry-run trade calculation (AC: #2)
  - [ ] Create `internal/trading/dry_run_calculator.go`
  - [ ] Calculate spread: (sell_price - buy_price) / buy_price
  - [ ] Calculate buy amount with exchange fees
  - [ ] Calculate sell amount with exchange fees
  - [ ] Calculate simulated net profit (including all fees)
  - [ ] Validate all calculations against manual verification
  - [ ] Handle edge cases (zero spread, negative profit)

- [ ] Create dry-run trade struct (AC: #4)
  - [ ] Define `DryRunTrade` struct in `internal/trading/types.go`
  - [ ] Fields: trade_id, timestamp, pair, mode (dry_run)
  - [ ] Fields: buy_exchange, sell_exchange, spread_detected
  - [ ] Fields: would_buy_amount, would_sell_amount, would_buy_price, would_sell_price
  - [ ] Fields: estimated_fees_buy, estimated_fees_sell, simulated_profit_net
  - [ ] Fields: decision_reason, opportunity_id
  - [ ] Add JSON tags (snake_case) and validation tags

- [ ] Implement dry-run trade validation (AC: #2)
  - [ ] Validate spread calculation correctness
  - [ ] Validate fee calculations (AscendEX and Mt Pelerin fee rates)
  - [ ] Validate net profit = gross profit - all fees
  - [ ] Compare calculated values with expected values
  - [ ] Create validation report for audit trail
  - [ ] Log validation warnings if discrepancies detected

- [ ] Create dry-run trade persistence (AC: #1, #3)
  - [ ] Add dry-run trades to SQLite trades table
  - [ ] Use same trades table as LIVE (with dry_run flag)
  - [ ] Ensure INSERT-only (immutable audit trail)
  - [ ] Create dry-run trade queries in queries.sql
  - [ ] Generate type-safe code with sqlc
  - [ ] Test database persistence

- [ ] Implement dry-run decision logging (AC: #3)
  - [ ] Log opportunity detection with all context
  - [ ] Log decision rationale (why approved/rejected)
  - [ ] Log limit checks (trades_per_day, amount, exposure)
  - [ ] Log timing information (detection → decision → execution)
  - [ ] Create correlation IDs to link opportunity → decision → trade
  - [ ] Enable forensic analysis of decision logic

- [ ] Create dry-run trade analysis tools (AC: #2, #3)
  - [ ] Create CLI command `botctl analyze-dry-run`
  - [ ] Display summary statistics (total trades, avg profit, success rate)
  - [ ] Compare calculated profits with actual market outcomes
  - [ ] Highlight discrepancies (spread calculation errors, fee mistakes)
  - [ ] Export analysis to CSV for manual review
  - [ ] Generate validation report

- [ ] Implement dry-run vs LIVE comparison (AC: #2)
  - [ ] Create comparison utility
  - [ ] Compare dry-run trade fields with LIVE trade fields
  - [ ] Verify identical calculation logic
  - [ ] Ensure no behavioral differences except execution
  - [ ] Document any necessary differences
  - [ ] Create regression tests

- [ ] Create comprehensive unit tests
  - [ ] Test dry-run trade logger (all fields, JSON format)
  - [ ] Test spread calculation (various scenarios)
  - [ ] Test fee calculation (AscendEX and Mt Pelerin)
  - [ ] Test net profit calculation
  - [ ] Test validation logic
  - [ ] Test trade struct serialization
  - [ ] Test database persistence (INSERT-only)

- [ ] Create integration tests
  - [ ] Test full dry-run trade flow (opportunity → decision → log)
  - [ ] Test multiple sequential dry-run trades
  - [ ] Test dry-run trade queries from database
  - [ ] Test dry-run trade analysis CLI
  - [ ] Test validation against manual calculations
  - [ ] Test logging format matches LIVE format

- [ ] Create validation test suite (AC: #2)
  - [ ] Create manual verification test cases
  - [ ] Test case 1: Simple arbitrage (known spread, fees, profit)
  - [ ] Test case 2: Complex fees (maker/taker, withdrawal fees)
  - [ ] Test case 3: Negative profit (spread < fees)
  - [ ] Test case 4: Edge cases (zero spread, max amounts)
  - [ ] Compare automated calculations with manual results
  - [ ] Document validation methodology

- [ ] Update documentation
  - [ ] Document dry-run trade logging format
  - [ ] Document calculation methodology (spread, fees, profit)
  - [ ] Document validation procedures
  - [ ] Create dry-run analysis guide
  - [ ] Add troubleshooting section
  - [ ] Document migration from dry-run to LIVE

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements dry-run trade logging:
- **FR15:** Logging trades dry-run identique LIVE (flag dry_run: true)
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR37:** Persistence immutable tous trades (SQLite local)
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-3:** Masquage données sensibles logs

See: `_bmad-output/planning-artifacts/epics.md` lines 980-1007 for Epic 3 Story 3.2 details.

### Dry-Run Trade Schema

**Trade Structure (Identical to LIVE except dry_run flag):**

```go
// internal/trading/types.go
package trading

import (
	"time"

	"github.com/google/uuid"
)

// DryRunTrade represents a simulated trade executed in dry-run mode.
// CRITICAL: Schema MUST be identical to LiveTrade except for dry_run flag.
type DryRunTrade struct {
	// Identity
	TradeID       uuid.UUID `json:"trade_id" db:"trade_id"`
	Timestamp     time.Time `json:"timestamp" db:"timestamp"`
	Mode          string    `json:"mode" db:"mode"` // "dry_run"
	DryRun        bool      `json:"dry_run" db:"dry_run"` // Always true

	// Opportunity Context
	OpportunityID string    `json:"opportunity_id" db:"opportunity_id"`
	Pair          string    `json:"pair" db:"pair"` // "xDai/USDT"
	Route         string    `json:"route" db:"route"` // "route_1"

	// Exchanges
	BuyExchange   string    `json:"buy_exchange" db:"buy_exchange"` // "AscendEX"
	SellExchange  string    `json:"sell_exchange" db:"sell_exchange"` // "Mt Pelerin"

	// Prices (at time of decision)
	WouldBuyPrice  float64  `json:"would_buy_price" db:"would_buy_price"`
	WouldSellPrice float64  `json:"would_sell_price" db:"would_sell_price"`
	SpreadDetected float64  `json:"spread_detected" db:"spread_detected"` // Percentage

	// Amounts
	WouldBuyAmount  float64  `json:"would_buy_amount" db:"would_buy_amount"` // USD
	WouldSellAmount float64  `json:"would_sell_amount" db:"would_sell_amount"` // xDai

	// Fees (estimated, not actual)
	EstimatedFeesBuy  float64  `json:"estimated_fees_buy" db:"estimated_fees_buy"` // USD
	EstimatedFeesSell float64  `json:"estimated_fees_sell" db:"estimated_fees_sell"` // USD
	EstimatedFeesTotal float64 `json:"estimated_fees_total" db:"estimated_fees_total"` // USD

	// Profit Calculation (simulated)
	SimulatedGrossProfit float64  `json:"simulated_gross_profit" db:"simulated_gross_profit"` // USD
	SimulatedNetProfit   float64  `json:"simulated_net_profit" db:"simulated_net_profit"` // USD (after fees)

	// Decision Context
	DecisionReason    string  `json:"decision_reason" db:"decision_reason"`
	LimitsChecked     bool    `json:"limits_checked" db:"limits_checked"`
	TradesCountToday  int     `json:"trades_count_today" db:"trades_count_today"`

	// Timing
	OpportunityDetectedAt time.Time `json:"opportunity_detected_at" db:"opportunity_detected_at"`
	DecisionMadeAt        time.Time `json:"decision_made_at" db:"decision_made_at"`
	WouldExecuteAt        time.Time `json:"would_execute_at" db:"would_execute_at"`

	// Validation
	ValidationStatus  string  `json:"validation_status" db:"validation_status"` // "validated" | "discrepancy"
	ValidationNotes   string  `json:"validation_notes,omitempty" db:"validation_notes"`
}

// LiveTrade represents an actual trade executed in LIVE mode.
// CRITICAL: Schema MUST match DryRunTrade (except dry_run=false and actual execution data).
type LiveTrade struct {
	// [Same structure as DryRunTrade but with actual execution data]
	// DryRun field is false
	// Additional fields: actual_buy_price, actual_sell_price, actual_fees, etc.
}
```

### Database Schema (SQLite trades table)

**Migration: migrations/005_trades.up.sql**

```sql
-- migrations/005_trades.up.sql
-- CRITICAL: This table stores BOTH dry-run and LIVE trades (distinguished by dry_run flag)
-- IMMUTABLE: INSERT-only, no UPDATE/DELETE operations allowed

CREATE TABLE IF NOT EXISTS trades (
    -- Identity
    trade_id TEXT PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL,
    mode TEXT NOT NULL, -- "dry_run" | "paper" | "live"
    dry_run BOOLEAN NOT NULL DEFAULT true,

    -- Opportunity Context
    opportunity_id TEXT NOT NULL,
    pair TEXT NOT NULL,
    route TEXT NOT NULL,

    -- Exchanges
    buy_exchange TEXT NOT NULL,
    sell_exchange TEXT NOT NULL,

    -- Prices
    would_buy_price REAL,
    would_sell_price REAL,
    actual_buy_price REAL,
    actual_sell_price REAL,
    spread_detected REAL NOT NULL,

    -- Amounts
    would_buy_amount REAL,
    would_sell_amount REAL,
    actual_buy_amount REAL,
    actual_sell_amount REAL,

    -- Fees
    estimated_fees_buy REAL,
    estimated_fees_sell REAL,
    estimated_fees_total REAL,
    actual_fees_buy REAL,
    actual_fees_sell REAL,
    actual_fees_total REAL,

    -- Profit
    simulated_gross_profit REAL,
    simulated_net_profit REAL,
    actual_gross_profit REAL,
    actual_net_profit REAL,

    -- Decision Context
    decision_reason TEXT,
    limits_checked BOOLEAN DEFAULT false,
    trades_count_today INTEGER DEFAULT 0,

    -- Timing
    opportunity_detected_at TIMESTAMP NOT NULL,
    decision_made_at TIMESTAMP NOT NULL,
    would_execute_at TIMESTAMP,
    actual_execution_started_at TIMESTAMP,
    actual_execution_completed_at TIMESTAMP,

    -- Validation
    validation_status TEXT, -- "validated" | "discrepancy" | "pending"
    validation_notes TEXT,

    -- Status (for LIVE trades)
    status TEXT, -- "simulated" | "pending" | "completed" | "failed" | "partial"

    -- Audit
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_trades_timestamp ON trades(timestamp DESC);
CREATE INDEX idx_trades_mode ON trades(mode);
CREATE INDEX idx_trades_dry_run ON trades(dry_run);
CREATE INDEX idx_trades_pair ON trades(pair);
CREATE INDEX idx_trades_opportunity_id ON trades(opportunity_id);
CREATE INDEX idx_trades_created_at ON trades(created_at DESC);

-- CRITICAL: No UPDATE/DELETE triggers allowed (immutable audit trail)
```

**Migration: migrations/005_trades.down.sql**

```sql
-- migrations/005_trades.down.sql
DROP INDEX IF EXISTS idx_trades_created_at;
DROP INDEX IF EXISTS idx_trades_opportunity_id;
DROP INDEX IF EXISTS idx_trades_pair;
DROP INDEX IF EXISTS idx_trades_dry_run;
DROP INDEX IF EXISTS idx_trades_mode;
DROP INDEX IF EXISTS idx_trades_timestamp;
DROP TABLE IF EXISTS trades;
```

### sqlc Queries

**queries/trades.sql:**

```sql
-- name: CreateDryRunTrade :exec
INSERT INTO trades (
    trade_id,
    timestamp,
    mode,
    dry_run,
    opportunity_id,
    pair,
    route,
    buy_exchange,
    sell_exchange,
    would_buy_price,
    would_sell_price,
    spread_detected,
    would_buy_amount,
    would_sell_amount,
    estimated_fees_buy,
    estimated_fees_sell,
    estimated_fees_total,
    simulated_gross_profit,
    simulated_net_profit,
    decision_reason,
    limits_checked,
    trades_count_today,
    opportunity_detected_at,
    decision_made_at,
    would_execute_at,
    validation_status,
    validation_notes,
    status
) VALUES (
    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
);

-- name: GetDryRunTrade :one
SELECT * FROM trades
WHERE trade_id = ? AND dry_run = true;

-- name: ListDryRunTrades :many
SELECT * FROM trades
WHERE dry_run = true
ORDER BY timestamp DESC
LIMIT ?;

-- name: ListDryRunTradesForPair :many
SELECT * FROM trades
WHERE dry_run = true AND pair = ?
ORDER BY timestamp DESC
LIMIT ?;

-- name: GetDryRunTradeStats :one
SELECT
    COUNT(*) as total_trades,
    AVG(simulated_net_profit) as avg_net_profit,
    SUM(simulated_net_profit) as total_net_profit,
    MIN(simulated_net_profit) as min_profit,
    MAX(simulated_net_profit) as max_profit,
    AVG(spread_detected) as avg_spread
FROM trades
WHERE dry_run = true;

-- name: GetDryRunTradesWithDiscrepancies :many
SELECT * FROM trades
WHERE dry_run = true AND validation_status = 'discrepancy'
ORDER BY timestamp DESC;
```

### Dry-Run Trade Logger Implementation

**internal/trading/dry_run_logger.go:**

```go
package trading

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/storage"
)

// DryRunLogger logs simulated trades executed in dry-run mode.
type DryRunLogger struct {
	db storage.Querier
}

// NewDryRunLogger creates a new dry-run trade logger.
func NewDryRunLogger(db storage.Querier) *DryRunLogger {
	return &DryRunLogger{
		db: db,
	}
}

// LogDryRunTrade logs a simulated trade to database and structured logs.
// CRITICAL: Logging is non-blocking (NFR-PERF-3) - errors are logged but never panic.
func (drl *DryRunLogger) LogDryRunTrade(ctx context.Context, trade *DryRunTrade) error {
	// Validate trade
	if err := drl.validateTrade(trade); err != nil {
		log.Error().Err(err).Msg("dry-run trade validation failed")
		return fmt.Errorf("validating dry-run trade: %w", err)
	}

	// Log to structured logs (zerolog)
	log.Info().
		Str("trade_id", trade.TradeID.String()).
		Time("timestamp", trade.Timestamp).
		Str("mode", trade.Mode).
		Bool("dry_run", trade.DryRun).
		Str("opportunity_id", trade.OpportunityID).
		Str("pair", trade.Pair).
		Str("route", trade.Route).
		Str("buy_exchange", trade.BuyExchange).
		Str("sell_exchange", trade.SellExchange).
		Float64("would_buy_price", trade.WouldBuyPrice).
		Float64("would_sell_price", trade.WouldSellPrice).
		Float64("spread_detected", trade.SpreadDetected).
		Float64("would_buy_amount", trade.WouldBuyAmount).
		Float64("would_sell_amount", trade.WouldSellAmount).
		Float64("estimated_fees_total", trade.EstimatedFeesTotal).
		Float64("simulated_gross_profit", trade.SimulatedGrossProfit).
		Float64("simulated_net_profit", trade.SimulatedNetProfit).
		Str("decision_reason", trade.DecisionReason).
		Bool("limits_checked", trade.LimitsChecked).
		Int("trades_count_today", trade.TradesCountToday).
		Str("validation_status", trade.ValidationStatus).
		Msg("DRY-RUN TRADE LOGGED")

	// Persist to database (SQLite trades table)
	if err := drl.persistTrade(ctx, trade); err != nil {
		log.Error().Err(err).Str("trade_id", trade.TradeID.String()).Msg("failed to persist dry-run trade to database")
		return fmt.Errorf("persisting dry-run trade: %w", err)
	}

	log.Debug().Str("trade_id", trade.TradeID.String()).Msg("dry-run trade persisted successfully")

	return nil
}

// validateTrade validates dry-run trade data before logging.
func (drl *DryRunLogger) validateTrade(trade *DryRunTrade) error {
	if trade.TradeID == uuid.Nil {
		return fmt.Errorf("trade_id is required")
	}
	if trade.Timestamp.IsZero() {
		return fmt.Errorf("timestamp is required")
	}
	if trade.Mode != "dry_run" {
		return fmt.Errorf("mode must be 'dry_run' (got: %s)", trade.Mode)
	}
	if !trade.DryRun {
		return fmt.Errorf("dry_run flag must be true")
	}
	if trade.OpportunityID == "" {
		return fmt.Errorf("opportunity_id is required")
	}
	if trade.Pair == "" {
		return fmt.Errorf("pair is required")
	}
	if trade.BuyExchange == "" {
		return fmt.Errorf("buy_exchange is required")
	}
	if trade.SellExchange == "" {
		return fmt.Errorf("sell_exchange is required")
	}
	if trade.SpreadDetected < 0 {
		return fmt.Errorf("spread_detected must be non-negative (got: %.6f)", trade.SpreadDetected)
	}
	if trade.WouldBuyAmount <= 0 {
		return fmt.Errorf("would_buy_amount must be positive (got: %.2f)", trade.WouldBuyAmount)
	}
	return nil
}

// persistTrade persists dry-run trade to SQLite database.
func (drl *DryRunLogger) persistTrade(ctx context.Context, trade *DryRunTrade) error {
	return drl.db.CreateDryRunTrade(ctx, storage.CreateDryRunTradeParams{
		TradeID:                    trade.TradeID.String(),
		Timestamp:                  trade.Timestamp,
		Mode:                       trade.Mode,
		DryRun:                     trade.DryRun,
		OpportunityID:              trade.OpportunityID,
		Pair:                       trade.Pair,
		Route:                      trade.Route,
		BuyExchange:                trade.BuyExchange,
		SellExchange:               trade.SellExchange,
		WouldBuyPrice:              sql.NullFloat64{Float64: trade.WouldBuyPrice, Valid: true},
		WouldSellPrice:             sql.NullFloat64{Float64: trade.WouldSellPrice, Valid: true},
		SpreadDetected:             trade.SpreadDetected,
		WouldBuyAmount:             sql.NullFloat64{Float64: trade.WouldBuyAmount, Valid: true},
		WouldSellAmount:            sql.NullFloat64{Float64: trade.WouldSellAmount, Valid: true},
		EstimatedFeesBuy:           sql.NullFloat64{Float64: trade.EstimatedFeesBuy, Valid: true},
		EstimatedFeesSell:          sql.NullFloat64{Float64: trade.EstimatedFeesSell, Valid: true},
		EstimatedFeesTotal:         sql.NullFloat64{Float64: trade.EstimatedFeesTotal, Valid: true},
		SimulatedGrossProfit:       sql.NullFloat64{Float64: trade.SimulatedGrossProfit, Valid: true},
		SimulatedNetProfit:         sql.NullFloat64{Float64: trade.SimulatedNetProfit, Valid: true},
		DecisionReason:             sql.NullString{String: trade.DecisionReason, Valid: trade.DecisionReason != ""},
		LimitsChecked:              sql.NullBool{Bool: trade.LimitsChecked, Valid: true},
		TradesCountToday:           sql.NullInt64{Int64: int64(trade.TradesCountToday), Valid: true},
		OpportunityDetectedAt:      trade.OpportunityDetectedAt,
		DecisionMadeAt:             trade.DecisionMadeAt,
		WouldExecuteAt:             sql.NullTime{Time: trade.WouldExecuteAt, Valid: !trade.WouldExecuteAt.IsZero()},
		ValidationStatus:           sql.NullString{String: trade.ValidationStatus, Valid: trade.ValidationStatus != ""},
		ValidationNotes:            sql.NullString{String: trade.ValidationNotes, Valid: trade.ValidationNotes != ""},
		Status:                     sql.NullString{String: "simulated", Valid: true},
	})
}

// GetDryRunTrade retrieves a dry-run trade by ID.
func (drl *DryRunLogger) GetDryRunTrade(ctx context.Context, tradeID uuid.UUID) (*DryRunTrade, error) {
	trade, err := drl.db.GetDryRunTrade(ctx, tradeID.String())
	if err != nil {
		return nil, fmt.Errorf("getting dry-run trade: %w", err)
	}

	return drl.convertFromDB(&trade), nil
}

// ListDryRunTrades retrieves recent dry-run trades.
func (drl *DryRunLogger) ListDryRunTrades(ctx context.Context, limit int) ([]DryRunTrade, error) {
	dbTrades, err := drl.db.ListDryRunTrades(ctx, int64(limit))
	if err != nil {
		return nil, fmt.Errorf("listing dry-run trades: %w", err)
	}

	trades := make([]DryRunTrade, len(dbTrades))
	for i, dbTrade := range dbTrades {
		trades[i] = *drl.convertFromDB(&dbTrade)
	}

	return trades, nil
}

// GetDryRunTradeStats retrieves statistics for dry-run trades.
func (drl *DryRunLogger) GetDryRunTradeStats(ctx context.Context) (*DryRunTradeStats, error) {
	stats, err := drl.db.GetDryRunTradeStats(ctx)
	if err != nil {
		return nil, fmt.Errorf("getting dry-run trade stats: %w", err)
	}

	return &DryRunTradeStats{
		TotalTrades:    int(stats.TotalTrades),
		AvgNetProfit:   stats.AvgNetProfit.Float64,
		TotalNetProfit: stats.TotalNetProfit.Float64,
		MinProfit:      stats.MinProfit.Float64,
		MaxProfit:      stats.MaxProfit.Float64,
		AvgSpread:      stats.AvgSpread.Float64,
	}, nil
}

// convertFromDB converts database trade to DryRunTrade struct.
func (drl *DryRunLogger) convertFromDB(dbTrade *storage.Trade) *DryRunTrade {
	tradeID, _ := uuid.Parse(dbTrade.TradeID)

	return &DryRunTrade{
		TradeID:               tradeID,
		Timestamp:             dbTrade.Timestamp,
		Mode:                  dbTrade.Mode,
		DryRun:                dbTrade.DryRun,
		OpportunityID:         dbTrade.OpportunityID,
		Pair:                  dbTrade.Pair,
		Route:                 dbTrade.Route,
		BuyExchange:           dbTrade.BuyExchange,
		SellExchange:          dbTrade.SellExchange,
		WouldBuyPrice:         dbTrade.WouldBuyPrice.Float64,
		WouldSellPrice:        dbTrade.WouldSellPrice.Float64,
		SpreadDetected:        dbTrade.SpreadDetected,
		WouldBuyAmount:        dbTrade.WouldBuyAmount.Float64,
		WouldSellAmount:       dbTrade.WouldSellAmount.Float64,
		EstimatedFeesBuy:      dbTrade.EstimatedFeesBuy.Float64,
		EstimatedFeesSell:     dbTrade.EstimatedFeesSell.Float64,
		EstimatedFeesTotal:    dbTrade.EstimatedFeesTotal.Float64,
		SimulatedGrossProfit:  dbTrade.SimulatedGrossProfit.Float64,
		SimulatedNetProfit:    dbTrade.SimulatedNetProfit.Float64,
		DecisionReason:        dbTrade.DecisionReason.String,
		LimitsChecked:         dbTrade.LimitsChecked.Bool,
		TradesCountToday:      int(dbTrade.TradesCountToday.Int64),
		OpportunityDetectedAt: dbTrade.OpportunityDetectedAt,
		DecisionMadeAt:        dbTrade.DecisionMadeAt,
		WouldExecuteAt:        dbTrade.WouldExecuteAt.Time,
		ValidationStatus:      dbTrade.ValidationStatus.String,
		ValidationNotes:       dbTrade.ValidationNotes.String,
	}
}

// DryRunTradeStats represents aggregated statistics for dry-run trades.
type DryRunTradeStats struct {
	TotalTrades    int     `json:"total_trades"`
	AvgNetProfit   float64 `json:"avg_net_profit"`
	TotalNetProfit float64 `json:"total_net_profit"`
	MinProfit      float64 `json:"min_profit"`
	MaxProfit      float64 `json:"max_profit"`
	AvgSpread      float64 `json:"avg_spread"`
}
```

### Dry-Run Trade Calculator

**internal/trading/dry_run_calculator.go:**

```go
package trading

import (
	"fmt"
	"math"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"
)

// DryRunCalculator calculates simulated trade outcomes for dry-run mode.
type DryRunCalculator struct {
	// Fee rates (percentages)
	ascendexFeeRate   float64 // 0.0015 (0.15%)
	mtpelerinFeeRate  float64 // 0.0025 (0.25%)
	withdrawalFeeFlat float64 // Fixed withdrawal fee
}

// NewDryRunCalculator creates a new dry-run trade calculator.
func NewDryRunCalculator() *DryRunCalculator {
	return &DryRunCalculator{
		ascendexFeeRate:   0.0015, // 0.15% trading fee
		mtpelerinFeeRate:  0.0025, // 0.25% trading fee
		withdrawalFeeFlat: 0.50,   // $0.50 flat withdrawal fee
	}
}

// CalculateDryRunTrade calculates a complete dry-run trade from opportunity.
func (drc *DryRunCalculator) CalculateDryRunTrade(opp *Opportunity, decision *TradeDecision) (*DryRunTrade, error) {
	// Validate inputs
	if opp == nil {
		return nil, fmt.Errorf("opportunity is nil")
	}
	if decision == nil {
		return nil, fmt.Errorf("decision is nil")
	}

	// Calculate spread
	spread := drc.calculateSpread(opp.BuyPrice, opp.SellPrice)

	// Calculate amounts
	buyAmount := decision.ApprovedAmount // USD
	sellAmount := buyAmount / opp.BuyPrice // Convert to xDai

	// Calculate fees
	feesBuy := drc.calculateAscendEXFee(buyAmount)
	feesSell := drc.calculateMtPelerinFee(sellAmount * opp.SellPrice) // Convert to USD for fee calc
	feesWithdrawal := drc.withdrawalFeeFlat
	feesTotal := feesBuy + feesSell + feesWithdrawal

	// Calculate profit
	grossProfit := drc.calculateGrossProfit(buyAmount, opp.BuyPrice, opp.SellPrice)
	netProfit := grossProfit - feesTotal

	// Create dry-run trade
	now := time.Now()
	trade := &DryRunTrade{
		// Identity
		TradeID:   uuid.New(),
		Timestamp: now,
		Mode:      "dry_run",
		DryRun:    true,

		// Opportunity Context
		OpportunityID: opp.ID,
		Pair:          opp.Pair,
		Route:         "route_1", // Route #1: xDai/USDT

		// Exchanges
		BuyExchange:  "AscendEX",
		SellExchange: "Mt Pelerin",

		// Prices
		WouldBuyPrice:  opp.BuyPrice,
		WouldSellPrice: opp.SellPrice,
		SpreadDetected: spread,

		// Amounts
		WouldBuyAmount:  buyAmount,
		WouldSellAmount: sellAmount,

		// Fees
		EstimatedFeesBuy:   feesBuy,
		EstimatedFeesSell:  feesSell,
		EstimatedFeesTotal: feesTotal,

		// Profit
		SimulatedGrossProfit: grossProfit,
		SimulatedNetProfit:   netProfit,

		// Decision Context
		DecisionReason:   decision.Reason,
		LimitsChecked:    true,
		TradesCountToday: decision.TradesCountToday,

		// Timing
		OpportunityDetectedAt: opp.DetectedAt,
		DecisionMadeAt:        decision.DecisionTimestamp,
		WouldExecuteAt:        now,

		// Validation
		ValidationStatus: "pending",
		ValidationNotes:  "",
	}

	// Validate calculations
	if err := drc.validateCalculations(trade); err != nil {
		log.Warn().Err(err).Msg("dry-run trade calculation validation failed")
		trade.ValidationStatus = "discrepancy"
		trade.ValidationNotes = err.Error()
	} else {
		trade.ValidationStatus = "validated"
	}

	return trade, nil
}

// calculateSpread calculates the percentage spread between buy and sell prices.
// Spread = (SellPrice - BuyPrice) / BuyPrice * 100
func (drc *DryRunCalculator) calculateSpread(buyPrice, sellPrice float64) float64 {
	if buyPrice == 0 {
		return 0
	}
	return ((sellPrice - buyPrice) / buyPrice) * 100
}

// calculateAscendEXFee calculates trading fee for AscendEX exchange.
func (drc *DryRunCalculator) calculateAscendEXFee(amountUSD float64) float64 {
	return amountUSD * drc.ascendexFeeRate
}

// calculateMtPelerinFee calculates trading fee for Mt Pelerin exchange.
func (drc *DryRunCalculator) calculateMtPelerinFee(amountUSD float64) float64 {
	return amountUSD * drc.mtpelerinFeeRate
}

// calculateGrossProfit calculates gross profit before fees.
func (drc *DryRunCalculator) calculateGrossProfit(buyAmountUSD, buyPrice, sellPrice float64) float64 {
	// Amount of xDai purchased
	xDaiAmount := buyAmountUSD / buyPrice

	// Value when sold on Mt Pelerin
	sellValueUSD := xDaiAmount * sellPrice

	// Gross profit = sell value - buy cost
	return sellValueUSD - buyAmountUSD
}

// validateCalculations validates all calculations are mathematically correct.
func (drc *DryRunCalculator) validateCalculations(trade *DryRunTrade) error {
	// Tolerance for floating-point comparison (0.01 USD = 1 cent)
	const tolerance = 0.01

	// Validate spread calculation
	expectedSpread := drc.calculateSpread(trade.WouldBuyPrice, trade.WouldSellPrice)
	if math.Abs(trade.SpreadDetected-expectedSpread) > 0.001 { // 0.001% tolerance
		return fmt.Errorf("spread mismatch: expected %.6f%%, got %.6f%%", expectedSpread, trade.SpreadDetected)
	}

	// Validate sell amount calculation
	expectedSellAmount := trade.WouldBuyAmount / trade.WouldBuyPrice
	if math.Abs(trade.WouldSellAmount-expectedSellAmount) > tolerance {
		return fmt.Errorf("sell amount mismatch: expected %.6f xDai, got %.6f xDai", expectedSellAmount, trade.WouldSellAmount)
	}

	// Validate fee calculations
	expectedFeesBuy := drc.calculateAscendEXFee(trade.WouldBuyAmount)
	if math.Abs(trade.EstimatedFeesBuy-expectedFeesBuy) > tolerance {
		return fmt.Errorf("buy fees mismatch: expected $%.2f, got $%.2f", expectedFeesBuy, trade.EstimatedFeesBuy)
	}

	expectedFeesSell := drc.calculateMtPelerinFee(trade.WouldSellAmount * trade.WouldSellPrice)
	if math.Abs(trade.EstimatedFeesSell-expectedFeesSell) > tolerance {
		return fmt.Errorf("sell fees mismatch: expected $%.2f, got $%.2f", expectedFeesSell, trade.EstimatedFeesSell)
	}

	expectedFeesTotal := expectedFeesBuy + expectedFeesSell + drc.withdrawalFeeFlat
	if math.Abs(trade.EstimatedFeesTotal-expectedFeesTotal) > tolerance {
		return fmt.Errorf("total fees mismatch: expected $%.2f, got $%.2f", expectedFeesTotal, trade.EstimatedFeesTotal)
	}

	// Validate gross profit calculation
	expectedGrossProfit := drc.calculateGrossProfit(trade.WouldBuyAmount, trade.WouldBuyPrice, trade.WouldSellPrice)
	if math.Abs(trade.SimulatedGrossProfit-expectedGrossProfit) > tolerance {
		return fmt.Errorf("gross profit mismatch: expected $%.2f, got $%.2f", expectedGrossProfit, trade.SimulatedGrossProfit)
	}

	// Validate net profit calculation
	expectedNetProfit := expectedGrossProfit - expectedFeesTotal
	if math.Abs(trade.SimulatedNetProfit-expectedNetProfit) > tolerance {
		return fmt.Errorf("net profit mismatch: expected $%.2f, got $%.2f", expectedNetProfit, trade.SimulatedNetProfit)
	}

	return nil
}

// Opportunity represents a detected arbitrage opportunity.
type Opportunity struct {
	ID         string
	Pair       string
	BuyPrice   float64
	SellPrice  float64
	DetectedAt time.Time
}

// TradeDecision represents a decision to execute a trade.
type TradeDecision struct {
	ApprovedAmount    float64
	Reason            string
	TradesCountToday  int
	DecisionTimestamp time.Time
}
```

### CLI Analysis Command

**cmd/botctl/commands/analyze_dry_run.go:**

```go
package commands

import (
	"context"
	"fmt"
	"os"
	"text/tabwriter"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/trading"
)

var (
	analyzeDryRunLimit int
	analyzeDryRunPair  string
)

var AnalyzeDryRunCmd = &cobra.Command{
	Use:   "analyze-dry-run",
	Short: "Analyze dry-run trade performance",
	Long: `Analyze dry-run trade performance and validate calculations.

Displays:
- Summary statistics (total trades, avg profit, success rate)
- Individual trade details
- Calculation validation results
- Discrepancy warnings

Examples:
  botctl analyze-dry-run                # Analyze all dry-run trades
  botctl analyze-dry-run --limit 10     # Analyze last 10 trades
  botctl analyze-dry-run --pair xDai/USDT  # Filter by trading pair`,
	RunE: runAnalyzeDryRun,
}

func init() {
	AnalyzeDryRunCmd.Flags().IntVar(&analyzeDryRunLimit, "limit", 50, "Maximum number of trades to analyze")
	AnalyzeDryRunCmd.Flags().StringVar(&analyzeDryRunPair, "pair", "", "Filter by trading pair (e.g., xDai/USDT)")
}

func runAnalyzeDryRun(cmd *cobra.Command, args []string) error {
	// Create authenticated HTTP client
	client, err := api.NewClientFromFile("http://127.0.0.1:8080")
	if err != nil {
		return fmt.Errorf("creating authenticated client: %w", err)
	}

	// Fetch dry-run trades
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	resp, err := client.Get(ctx, fmt.Sprintf("/api/dry-run-trades?limit=%d", analyzeDryRunLimit))
	if err != nil {
		return fmt.Errorf("fetching dry-run trades: %w", err)
	}
	defer resp.Body.Close()

	var trades []trading.DryRunTrade
	if err := api.DecodeJSON(resp, &trades); err != nil {
		return fmt.Errorf("decoding trades: %w", err)
	}

	// Fetch statistics
	statsResp, err := client.Get(ctx, "/api/dry-run-trades/stats")
	if err != nil {
		return fmt.Errorf("fetching stats: %w", err)
	}
	defer statsResp.Body.Close()

	var stats trading.DryRunTradeStats
	if err := api.DecodeJSON(statsResp, &stats); err != nil {
		return fmt.Errorf("decoding stats: %w", err)
	}

	// Display results
	displaySummaryStats(stats)
	displayTrades(trades)
	displayDiscrepancies(trades)

	return nil
}

func displaySummaryStats(stats trading.DryRunTradeStats) {
	fmt.Println("\n=== DRY-RUN TRADE SUMMARY ===")
	fmt.Printf("Total Trades: %d\n", stats.TotalTrades)
	fmt.Printf("Avg Net Profit: $%.2f\n", stats.AvgNetProfit)
	fmt.Printf("Total Net Profit: $%.2f\n", stats.TotalNetProfit)
	fmt.Printf("Min Profit: $%.2f\n", stats.MinProfit)
	fmt.Printf("Max Profit: $%.2f\n", stats.MaxProfit)
	fmt.Printf("Avg Spread: %.3f%%\n\n", stats.AvgSpread)
}

func displayTrades(trades []trading.DryRunTrade) {
	fmt.Println("=== RECENT DRY-RUN TRADES ===")

	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "Timestamp\tPair\tSpread\tAmount\tNet Profit\tStatus")
	fmt.Fprintln(w, "---------\t----\t------\t------\t----------\t------")

	for _, trade := range trades {
		fmt.Fprintf(w, "%s\t%s\t%.3f%%\t$%.2f\t$%.2f\t%s\n",
			trade.Timestamp.Format("2006-01-02 15:04:05"),
			trade.Pair,
			trade.SpreadDetected,
			trade.WouldBuyAmount,
			trade.SimulatedNetProfit,
			trade.ValidationStatus,
		)
	}

	w.Flush()
	fmt.Println()
}

func displayDiscrepancies(trades []trading.DryRunTrade) {
	discrepancies := []trading.DryRunTrade{}
	for _, trade := range trades {
		if trade.ValidationStatus == "discrepancy" {
			discrepancies = append(discrepancies, trade)
		}
	}

	if len(discrepancies) == 0 {
		fmt.Println("✅ No calculation discrepancies detected\n")
		return
	}

	fmt.Printf("⚠️  WARNING: %d trades with calculation discrepancies:\n\n", len(discrepancies))

	for _, trade := range discrepancies {
		fmt.Printf("Trade ID: %s\n", trade.TradeID)
		fmt.Printf("  Timestamp: %s\n", trade.Timestamp.Format("2006-01-02 15:04:05"))
		fmt.Printf("  Pair: %s\n", trade.Pair)
		fmt.Printf("  Validation Notes: %s\n\n", trade.ValidationNotes)
	}
}
```

### Unit Tests

**internal/trading/dry_run_calculator_test.go:**

```go
package trading

import (
	"math"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestCalculateSpread(t *testing.T) {
	calc := NewDryRunCalculator()

	tests := []struct {
		name      string
		buyPrice  float64
		sellPrice float64
		want      float64
	}{
		{
			name:      "2% spread",
			buyPrice:  1.00,
			sellPrice: 1.02,
			want:      2.0,
		},
		{
			name:      "1.5% spread",
			buyPrice:  1.00,
			sellPrice: 1.015,
			want:      1.5,
		},
		{
			name:      "negative spread",
			buyPrice:  1.00,
			sellPrice: 0.98,
			want:      -2.0,
		},
		{
			name:      "zero spread",
			buyPrice:  1.00,
			sellPrice: 1.00,
			want:      0.0,
		},
		{
			name:      "zero buy price",
			buyPrice:  0.00,
			sellPrice: 1.00,
			want:      0.0,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := calc.calculateSpread(tt.buyPrice, tt.sellPrice)
			assert.InDelta(t, tt.want, got, 0.0001)
		})
	}
}

func TestCalculateFees(t *testing.T) {
	calc := NewDryRunCalculator()

	tests := []struct {
		name       string
		amountUSD  float64
		wantAscend float64
		wantMtPel  float64
	}{
		{
			name:       "$100 trade",
			amountUSD:  100.00,
			wantAscend: 0.15,  // 0.15% of $100
			wantMtPel:  0.25,  // 0.25% of $100
		},
		{
			name:       "$250 trade",
			amountUSD:  250.00,
			wantAscend: 0.375, // 0.15% of $250
			wantMtPel:  0.625, // 0.25% of $250
		},
		{
			name:       "$1000 trade",
			amountUSD:  1000.00,
			wantAscend: 1.50,  // 0.15% of $1000
			wantMtPel:  2.50,  // 0.25% of $1000
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			gotAscend := calc.calculateAscendEXFee(tt.amountUSD)
			gotMtPel := calc.calculateMtPelerinFee(tt.amountUSD)

			assert.InDelta(t, tt.wantAscend, gotAscend, 0.01)
			assert.InDelta(t, tt.wantMtPel, gotMtPel, 0.01)
		})
	}
}

func TestCalculateGrossProfit(t *testing.T) {
	calc := NewDryRunCalculator()

	tests := []struct {
		name         string
		buyAmountUSD float64
		buyPrice     float64
		sellPrice    float64
		wantProfit   float64
	}{
		{
			name:         "2% spread on $100",
			buyAmountUSD: 100.00,
			buyPrice:     1.00,
			sellPrice:    1.02,
			wantProfit:   2.00, // $100 buy → 100 xDai → sell at $1.02 = $102 → $2 profit
		},
		{
			name:         "1.5% spread on $250",
			buyAmountUSD: 250.00,
			buyPrice:     1.00,
			sellPrice:    1.015,
			wantProfit:   3.75, // $250 buy → 250 xDai → sell at $1.015 = $253.75 → $3.75 profit
		},
		{
			name:         "negative spread (loss)",
			buyAmountUSD: 100.00,
			buyPrice:     1.00,
			sellPrice:    0.98,
			wantProfit:   -2.00, // $100 buy → 100 xDai → sell at $0.98 = $98 → -$2 loss
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := calc.calculateGrossProfit(tt.buyAmountUSD, tt.buyPrice, tt.sellPrice)
			assert.InDelta(t, tt.wantProfit, got, 0.01)
		})
	}
}

func TestCalculateDryRunTrade(t *testing.T) {
	calc := NewDryRunCalculator()

	opp := &Opportunity{
		ID:         "opp-123",
		Pair:       "xDai/USDT",
		BuyPrice:   1.00,
		SellPrice:  1.02, // 2% spread
		DetectedAt: time.Now(),
	}

	decision := &TradeDecision{
		ApprovedAmount:    250.00,
		Reason:            "spread_above_threshold",
		TradesCountToday:  5,
		DecisionTimestamp: time.Now(),
	}

	trade, err := calc.CalculateDryRunTrade(opp, decision)
	require.NoError(t, err)
	require.NotNil(t, trade)

	// Verify basic fields
	assert.Equal(t, "dry_run", trade.Mode)
	assert.True(t, trade.DryRun)
	assert.Equal(t, "opp-123", trade.OpportunityID)
	assert.Equal(t, "xDai/USDT", trade.Pair)
	assert.Equal(t, "AscendEX", trade.BuyExchange)
	assert.Equal(t, "Mt Pelerin", trade.SellExchange)

	// Verify calculations
	assert.InDelta(t, 2.0, trade.SpreadDetected, 0.001) // 2% spread
	assert.InDelta(t, 250.00, trade.WouldBuyAmount, 0.01)
	assert.InDelta(t, 250.00, trade.WouldSellAmount, 0.01) // 250 USD / 1.00 = 250 xDai

	// Verify fees
	expectedFeesBuy := 250.00 * 0.0015   // $0.375
	expectedFeesSell := 255.00 * 0.0025  // $0.6375 (250 xDai * $1.02 * 0.25%)
	expectedFeesTotal := expectedFeesBuy + expectedFeesSell + 0.50

	assert.InDelta(t, expectedFeesBuy, trade.EstimatedFeesBuy, 0.01)
	assert.InDelta(t, expectedFeesSell, trade.EstimatedFeesSell, 0.01)
	assert.InDelta(t, expectedFeesTotal, trade.EstimatedFeesTotal, 0.01)

	// Verify profit
	expectedGrossProfit := 5.00 // 250 xDai * ($1.02 - $1.00)
	expectedNetProfit := expectedGrossProfit - expectedFeesTotal

	assert.InDelta(t, expectedGrossProfit, trade.SimulatedGrossProfit, 0.01)
	assert.InDelta(t, expectedNetProfit, trade.SimulatedNetProfit, 0.01)

	// Verify validation
	assert.Equal(t, "validated", trade.ValidationStatus)
	assert.Empty(t, trade.ValidationNotes)
}

func TestValidateCalculations(t *testing.T) {
	calc := NewDryRunCalculator()

	validTrade := &DryRunTrade{
		WouldBuyPrice:        1.00,
		WouldSellPrice:       1.02,
		SpreadDetected:       2.0,
		WouldBuyAmount:       100.00,
		WouldSellAmount:      100.00,
		EstimatedFeesBuy:     0.15,
		EstimatedFeesSell:    0.255,
		EstimatedFeesTotal:   0.905,
		SimulatedGrossProfit: 2.00,
		SimulatedNetProfit:   1.095,
	}

	err := calc.validateCalculations(validTrade)
	assert.NoError(t, err)

	// Test with invalid spread
	invalidSpread := *validTrade
	invalidSpread.SpreadDetected = 5.0 // Wrong spread
	err = calc.validateCalculations(&invalidSpread)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "spread mismatch")

	// Test with invalid fees
	invalidFees := *validTrade
	invalidFees.EstimatedFeesBuy = 10.00 // Wrong fee
	err = calc.validateCalculations(&invalidFees)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "buy fees mismatch")
}
```

### Integration Tests

**tests/integration/dry_run_logging_test.go:**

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

	"github.com/marcel/bot_Abritage/internal/trading"
)

func TestDryRunTradeLogging(t *testing.T) {
	// Setup test system
	system := setupTestSystem(t)
	defer system.Shutdown()

	calc := trading.NewDryRunCalculator()
	logger := system.GetDryRunLogger()

	// Create test opportunity
	opp := &trading.Opportunity{
		ID:         "test-opp-1",
		Pair:       "xDai/USDT",
		BuyPrice:   1.00,
		SellPrice:  1.02,
		DetectedAt: time.Now(),
	}

	decision := &trading.TradeDecision{
		ApprovedAmount:    250.00,
		Reason:            "spread_above_threshold",
		TradesCountToday:  0,
		DecisionTimestamp: time.Now(),
	}

	// Calculate dry-run trade
	trade, err := calc.CalculateDryRunTrade(opp, decision)
	require.NoError(t, err)

	// Log dry-run trade
	ctx := context.Background()
	err = logger.LogDryRunTrade(ctx, trade)
	require.NoError(t, err)

	// Verify trade persisted
	retrievedTrade, err := logger.GetDryRunTrade(ctx, trade.TradeID)
	require.NoError(t, err)
	assert.Equal(t, trade.TradeID, retrievedTrade.TradeID)
	assert.Equal(t, trade.Pair, retrievedTrade.Pair)
	assert.InDelta(t, trade.SimulatedNetProfit, retrievedTrade.SimulatedNetProfit, 0.01)
}

func TestDryRunTradeStats(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	logger := system.GetDryRunLogger()

	// Log 10 dry-run trades
	for i := 0; i < 10; i++ {
		trade := system.CreateTestDryRunTrade()
		err := logger.LogDryRunTrade(context.Background(), trade)
		require.NoError(t, err)
	}

	// Retrieve stats
	ctx := context.Background()
	stats, err := logger.GetDryRunTradeStats(ctx)
	require.NoError(t, err)

	assert.Equal(t, 10, stats.TotalTrades)
	assert.Greater(t, stats.AvgNetProfit, 0.0)
	assert.Greater(t, stats.TotalNetProfit, 0.0)
}

func TestDryRunTradeValidation(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	calc := trading.NewDryRunCalculator()

	// Create trade with known values for manual verification
	opp := &trading.Opportunity{
		ID:         "validation-test",
		Pair:       "xDai/USDT",
		BuyPrice:   1.00,
		SellPrice:  1.02, // Exactly 2% spread
		DetectedAt: time.Now(),
	}

	decision := &trading.TradeDecision{
		ApprovedAmount:    100.00,
		Reason:            "test",
		TradesCountToday:  0,
		DecisionTimestamp: time.Now(),
	}

	trade, err := calc.CalculateDryRunTrade(opp, decision)
	require.NoError(t, err)

	// Manual verification of calculations
	// Buy: $100 at $1.00 = 100 xDai
	// Sell: 100 xDai at $1.02 = $102
	// Gross profit: $2.00
	// Fees: $0.15 (buy) + $0.255 (sell) + $0.50 (withdrawal) = $0.905
	// Net profit: $2.00 - $0.905 = $1.095

	assert.InDelta(t, 2.0, trade.SpreadDetected, 0.001)
	assert.InDelta(t, 100.00, trade.WouldBuyAmount, 0.01)
	assert.InDelta(t, 100.00, trade.WouldSellAmount, 0.01)
	assert.InDelta(t, 0.15, trade.EstimatedFeesBuy, 0.01)
	assert.InDelta(t, 0.255, trade.EstimatedFeesSell, 0.01)
	assert.InDelta(t, 0.905, trade.EstimatedFeesTotal, 0.01)
	assert.InDelta(t, 2.00, trade.SimulatedGrossProfit, 0.01)
	assert.InDelta(t, 1.095, trade.SimulatedNetProfit, 0.01)
	assert.Equal(t, "validated", trade.ValidationStatus)
}
```

### Critical Go Patterns

**🚨 DRY-RUN LOGGING GOLDEN RULES:**

1. **ALWAYS identical schema to LIVE** → Only difference is dry_run flag
2. **NEVER block trading for logging** → Non-blocking, async logging (NFR-PERF-3)
3. **ALWAYS validate calculations** → Automated validation with tolerance checks
4. **ALWAYS immutable persistence** → INSERT-only SQLite trades table
5. **ALWAYS mask sensitive data** → No API keys or balances in logs (NFR-SEC-3)
6. **ALWAYS log structured JSON** → Use zerolog for all dry-run trade logs
7. **ALWAYS include timing** → Opportunity detection → decision → execution timestamps
8. **ALWAYS enable forensics** → Correlation IDs to link opportunity → decision → trade

**Error Handling:**

```go
// ✅ CORRECT - Non-blocking logging
func (drl *DryRunLogger) LogDryRunTrade(ctx context.Context, trade *DryRunTrade) error {
	if err := drl.persistTrade(ctx, trade); err != nil {
		log.Error().Err(err).Msg("failed to persist dry-run trade")
		return err // Return error but don't panic
	}
	return nil
}

// ❌ WRONG - Blocking logging (panic on error)
func (drl *DryRunLogger) LogDryRunTrade(ctx context.Context, trade *DryRunTrade) error {
	if err := drl.persistTrade(ctx, trade); err != nil {
		panic(err) // NEVER panic in logging!
	}
}
```

**Validation:**

```go
// ✅ CORRECT - Tolerance-based comparison
const tolerance = 0.01 // 1 cent tolerance for USD
if math.Abs(actual - expected) > tolerance {
	return fmt.Errorf("mismatch")
}

// ❌ WRONG - Exact equality (floating-point precision issues)
if actual != expected {
	return fmt.Errorf("mismatch")
}
```

### References

**Story Source:**
- Epic 3, Story 3.2: `_bmad-output/planning-artifacts/epics.md` lines 980-1007

**Functional Requirements:**
- **FR15:** Logging trades dry-run identique LIVE (flag dry_run: true)
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR37:** Persistence immutable tous trades (SQLite local)
- **FR40:** Logging JSON structuré événements significatifs

**Non-Functional Requirements:**
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-3:** Masquage données sensibles logs
- **NFR-REL-3:** Zéro perte données trades
- **NFR-MAINT-1:** Complexité code ≤50 lignes/fonction

**Architecture Requirements:**
- **ARCH-5:** Database SQLite (trades immutables)
- **ARCH-6:** sqlc type-safe code generation
- **ARCH-7:** golang-migrate versioned migrations
- **ARCH-15:** zerolog structured JSON logging

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Logging rules (zerolog structured, snake_case fields)
- Database rules (INSERT-only, immutable audit)

**Dependencies:**
- Story 3.1: Dry-Run Mode Implementation (mode detection)
- Story 2.4: Database tables setup (system_state, heartbeats)
- Epic 5: Trade execution flow (will use same schema for LIVE)

**External Documentation:**
- [zerolog Documentation](https://github.com/rs/zerolog)
- [sqlc Documentation](https://docs.sqlc.dev/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/trading/types.go (DryRunTrade struct)
- internal/trading/dry_run_logger.go (logging implementation)
- internal/trading/dry_run_logger_test.go (unit tests)
- internal/trading/dry_run_calculator.go (calculation logic)
- internal/trading/dry_run_calculator_test.go (calculation tests)
- migrations/005_trades.up.sql (trades table schema)
- migrations/005_trades.down.sql (rollback migration)
- queries/trades.sql (sqlc queries)
- cmd/botctl/commands/analyze_dry_run.go (analysis CLI)
- tests/integration/dry_run_logging_test.go (integration tests)
