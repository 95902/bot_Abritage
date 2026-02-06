# Story 5.3: Trade Execution with Balance Snapshots

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want trades executed automatically with balance verification,
So that I can track capital flow accurately.

## Acceptance Criteria

**Given** a trade is approved
**When** execution begins
**Then** balances are snapshot BEFORE execution:
- AscendEX: xDai balance, USDT balance
- Mt Pelerin: xDai balance, USDT balance

**Given** balances are captured
**When** trade executes
**Then** the following sequence occurs:
1. Buy xDai on AscendEX with USDT
2. Wait for order confirmation
3. Withdraw xDai from AscendEX to Mt Pelerin
4. Wait for blockchain confirmation (6-12 blocks)
5. Sell xDai on Mt Pelerin for USDT

**Given** trade completes
**When** execution ends
**Then** balances are snapshot AFTER execution

**Given** snapshots are captured
**When** reconciliation runs
**Then** balance changes match expected trade amounts (within 0.1% tolerance)

**Given** the first trade is about to be executed
**When** the trade persistence system initializes
**Then** database migration creates the `trades` table:
- trade_id (UUID, primary key)
- timestamp (ISO 8601)
- pair (e.g., "xDai/USDT")
- amount_usd (decimal)
- profit_net (decimal)
- status (COMPLETED/FAILED/PARTIAL)
- dry_run (boolean)
- snapshots_json (JSONB: before/after balances)

**And** Each step is logged with timestamp and status
**And** State machine tracks: DETECTED → VALIDATED → BUYING → BOUGHT → TRANSFERRING → SELLING → SOLD
**And** Database migration: migrations/005_trades.up.sql
**And** SQLite used for trades table (immutable audit log)
**And** Trade records are INSERT-only (no UPDATE/DELETE operations)

## Tasks / Subtasks

- [ ] Create database schema for trades table (AC: #4)
  - [ ] Create migrations/005_trades.up.sql migration
  - [ ] Create migrations/005_trades.down.sql migration
  - [ ] Define trades table schema (SQLite)
  - [ ] Add UUID primary key (trade_id)
  - [ ] Add timestamp, pair, amount_usd, profit_net columns
  - [ ] Add status enum (COMPLETED, FAILED, PARTIAL)
  - [ ] Add dry_run boolean flag
  - [ ] Add snapshots_json JSONB column
  - [ ] Add indexes for queries (timestamp, status, dry_run)
  - [ ] Add CHECK constraints for data validation
  - [ ] Test migration up and down

- [ ] Create sqlc queries for trades (AC: #4)
  - [ ] Create queries/trades.sql
  - [ ] Define InsertTrade query (INSERT-only)
  - [ ] Define GetTradeByID query
  - [ ] Define ListTrades query (with pagination)
  - [ ] Define ListTradesByStatus query
  - [ ] Define ListTradesByDate query
  - [ ] Define CountTradesToday query
  - [ ] Define SumProfitToday query
  - [ ] Generate Go code: sqlc generate
  - [ ] Verify type-safe generated code

- [ ] Implement balance snapshot data structures (AC: #1, #3)
  - [ ] Create internal/execution/types.go
  - [ ] Define BalanceSnapshot struct (exchange, currency, amount, timestamp)
  - [ ] Define TradeBalances struct (before, after snapshots)
  - [ ] Define ExchangeBalance struct (xDai, USDT balances)
  - [ ] Define BalanceReconciliation struct (expected, actual, difference)
  - [ ] Add JSON tags (snake_case) for JSONB storage
  - [ ] Add validation methods (positive amounts)
  - [ ] Document snapshot structure

- [ ] Implement balance snapshot capture (AC: #1, #3)
  - [ ] Create internal/execution/snapshot.go
  - [ ] Implement CaptureBalances(ctx, exchanges) method
  - [ ] Query AscendEX balances (xDai, USDT)
  - [ ] Query Mt Pelerin balances (xDai, USDT)
  - [ ] Create BalanceSnapshot with timestamp
  - [ ] Handle API errors gracefully (retry logic)
  - [ ] Log snapshot capture (structured logging)
  - [ ] Return complete TradeBalances struct
  - [ ] Add timeout handling (5-second max)

- [ ] Implement trade state machine (AC: #2, #5)
  - [ ] Create internal/execution/state_machine.go
  - [ ] Define TradeState enum (DETECTED, VALIDATED, BUYING, BOUGHT, TRANSFERRING, SELLING, SOLD, FAILED)
  - [ ] Implement state transitions with validation
  - [ ] Track current state and timestamp
  - [ ] Log state transitions (structured logging)
  - [ ] Validate allowed state transitions
  - [ ] Handle error states (abort on failure)
  - [ ] Persist state changes to database
  - [ ] Support rollback on error

- [ ] Implement trade execution orchestrator (AC: #2)
  - [ ] Create internal/execution/executor.go
  - [ ] Implement ExecuteTrade(ctx, opportunity) method
  - [ ] Step 1: Capture BEFORE balances
  - [ ] Step 2: Transition to BUYING state
  - [ ] Step 3: Execute buy order (AscendEX)
  - [ ] Step 4: Wait for order confirmation
  - [ ] Step 5: Transition to TRANSFERRING state
  - [ ] Step 6: Withdraw xDai to Mt Pelerin
  - [ ] Step 7: Wait for blockchain confirmation (6-12 blocks)
  - [ ] Step 8: Transition to SELLING state
  - [ ] Step 9: Execute sell order (Mt Pelerin)
  - [ ] Step 10: Wait for sell confirmation
  - [ ] Step 11: Capture AFTER balances
  - [ ] Step 12: Transition to SOLD state
  - [ ] Handle errors at each step (rollback, retry)
  - [ ] Return TradeResult with status

- [ ] Implement AscendEX buy order execution (AC: #2)
  - [ ] Create internal/exchanges/ascendex/order.go
  - [ ] Implement PlaceBuyOrder(ctx, pair, amount) method
  - [ ] Construct order request (market order)
  - [ ] Apply rate limiting (20 req/sec max)
  - [ ] Execute HTTP POST to AscendEX API
  - [ ] Validate API response schema
  - [ ] Extract order ID and status
  - [ ] Return OrderResult struct
  - [ ] Handle API errors (timeout, validation, rate limit)
  - [ ] Log order placement (non-sensitive data)

- [ ] Implement order confirmation polling (AC: #2)
  - [ ] Create internal/execution/confirmation.go
  - [ ] Implement WaitForOrderConfirmation(ctx, orderID) method
  - [ ] Poll order status every 2 seconds
  - [ ] Check order status (FILLED, PARTIAL, CANCELLED, FAILED)
  - [ ] Timeout after 60 seconds if not filled
  - [ ] Return confirmation status
  - [ ] Handle partial fills (mark as PARTIAL)
  - [ ] Log confirmation events
  - [ ] Support cancellation via context

- [ ] Implement xDai withdrawal (AC: #2)
  - [ ] Create internal/exchanges/ascendex/withdrawal.go
  - [ ] Implement WithdrawXDai(ctx, amount, destination) method
  - [ ] Construct withdrawal request
  - [ ] Validate destination address (Mt Pelerin deposit)
  - [ ] Execute HTTP POST to AscendEX API
  - [ ] Extract withdrawal ID and blockchain txHash
  - [ ] Return WithdrawalResult struct
  - [ ] Handle API errors (insufficient balance, invalid address)
  - [ ] Log withdrawal initiation

- [ ] Implement blockchain confirmation polling (AC: #2)
  - [ ] Create internal/blockchain/confirmation.go
  - [ ] Implement WaitForBlockchainConfirmation(ctx, txHash) method
  - [ ] Query blockchain explorer (xDai chain)
  - [ ] Check confirmation count (target: 6-12 blocks)
  - [ ] Poll every 5 seconds
  - [ ] Timeout after 10 minutes
  - [ ] Return confirmation status
  - [ ] Handle blockchain delays (congestion)
  - [ ] Log confirmation progress

- [ ] Implement Mt Pelerin sell order execution (AC: #2)
  - [ ] Create internal/exchanges/mtpelerin/order.go
  - [ ] Implement PlaceSellOrder(ctx, pair, amount) method
  - [ ] Construct sell order request (market order)
  - [ ] Apply rate limiting (5 req/sec max)
  - [ ] Execute HTTP POST to Mt Pelerin API
  - [ ] Validate API response schema
  - [ ] Extract order ID and status
  - [ ] Return OrderResult struct
  - [ ] Handle API errors (timeout, validation, rate limit)
  - [ ] Log order placement

- [ ] Implement balance reconciliation (AC: #3)
  - [ ] Create internal/execution/reconciliation.go
  - [ ] Implement ReconcileBalances(before, after, expected) method
  - [ ] Calculate expected balance changes (buy - withdraw + sell - fees)
  - [ ] Calculate actual balance changes (after - before)
  - [ ] Compute difference (actual - expected)
  - [ ] Check tolerance (±0.1% acceptable)
  - [ ] Flag discrepancies >0.1%
  - [ ] Create BalanceReconciliation struct
  - [ ] Log reconciliation results
  - [ ] Return reconciliation status (MATCHED, DISCREPANCY)

- [ ] Implement trade persistence (AC: #4, #6)
  - [ ] Create internal/execution/persistence.go
  - [ ] Implement SaveTrade(ctx, trade) method
  - [ ] Marshal balances to JSON (snapshots_json)
  - [ ] Insert trade record via sqlc (INSERT-only)
  - [ ] Verify insertion success
  - [ ] Handle database errors (retry logic)
  - [ ] Log trade persistence
  - [ ] Return trade_id (UUID)
  - [ ] NEVER update existing trades (immutable)

- [ ] Implement dry-run mode support (AC: #2)
  - [ ] Check if mode == dry-run before execution
  - [ ] Simulate buy order (no real API call)
  - [ ] Simulate withdrawal (no blockchain transaction)
  - [ ] Simulate sell order (no real API call)
  - [ ] Use realistic delays (order: 2s, blockchain: 60s, sell: 2s)
  - [ ] Log "DRY-RUN: Would execute..." messages
  - [ ] Set dry_run=true flag in trade record
  - [ ] Verify all logging identical to LIVE mode
  - [ ] Test dry-run end-to-end flow

- [ ] Implement error handling and rollback (AC: #2, #5)
  - [ ] Define error types (OrderError, WithdrawalError, ConfirmationError)
  - [ ] Implement rollback logic for partial failures
  - [ ] Cancel pending orders on error
  - [ ] Attempt reverse withdrawal if needed
  - [ ] Mark trade as FAILED in database
  - [ ] Log error details (structured logging)
  - [ ] Trigger SAFE MODE if critical error
  - [ ] Return detailed error to caller
  - [ ] Notify via Telegram on failure

- [ ] Implement timeout handling (AC: #2)
  - [ ] Set 5-second timeout for API calls
  - [ ] Set 60-second timeout for order confirmation
  - [ ] Set 10-minute timeout for blockchain confirmation
  - [ ] Use context.WithTimeout for all I/O
  - [ ] Cancel pending operations on timeout
  - [ ] Log timeout events
  - [ ] Mark trade as FAILED on timeout
  - [ ] Support manual retry after timeout

- [ ] Create comprehensive unit tests
  - [ ] Test balance snapshot capture
  - [ ] Test state machine transitions
  - [ ] Test buy order execution
  - [ ] Test order confirmation polling
  - [ ] Test withdrawal execution
  - [ ] Test blockchain confirmation
  - [ ] Test sell order execution
  - [ ] Test balance reconciliation (matched)
  - [ ] Test balance reconciliation (discrepancy)
  - [ ] Test trade persistence (INSERT-only)
  - [ ] Test dry-run mode
  - [ ] Test error handling (all error types)
  - [ ] Test timeout handling
  - [ ] Test rollback logic

- [ ] Create integration tests
  - [ ] Test full trade execution flow (dry-run)
  - [ ] Test balance snapshots before/after
  - [ ] Test state machine progression
  - [ ] Test database persistence (trades table)
  - [ ] Test reconciliation with tolerance
  - [ ] Test error scenarios (API failure, timeout)
  - [ ] Test rollback on failure
  - [ ] Test dry-run logging (identical to LIVE)
  - [ ] Test SAFE MODE trigger on critical error

- [ ] Create manual testing scripts
  - [ ] Script to execute dry-run trade
  - [ ] Script to verify database records
  - [ ] Script to check balance snapshots
  - [ ] Script to test reconciliation
  - [ ] Script to simulate API failures
  - [ ] Document expected output for each scenario

- [ ] Update documentation
  - [ ] Document trade execution flow (sequence diagram)
  - [ ] Document state machine transitions
  - [ ] Document balance snapshot format
  - [ ] Document reconciliation logic
  - [ ] Document dry-run vs LIVE differences
  - [ ] Document error handling strategies
  - [ ] Create troubleshooting guide for trade failures

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements the core trade execution engine:
- **FR12:** Snapshots balances avant/après trades
- **FR37:** Persistence immutable trades SQLite
- **NFR-REL-3:** Tolérance ZÉRO perte données trades
- **NFR-PERF-1:** Latence détection opportunités ≤5s (cible <2s)
- **NFR-INT-2:** Safe mode si échecs API >20%
- **NFR-INT-3:** Validation schemas API responses

See: `_bmad-output/planning-artifacts/epics.md` lines 1333-1384 for Epic 5 Story 5.3 details.

### Database Schema

**SQLite Trades Table (Immutable Audit Log):**

```sql
-- migrations/005_trades.up.sql
-- Migration to create trades table (immutable audit log)

CREATE TABLE IF NOT EXISTS trades (
    -- Primary key
    trade_id TEXT PRIMARY KEY,  -- UUID format

    -- Timestamps
    timestamp TEXT NOT NULL,  -- ISO 8601 format
    created_at TEXT NOT NULL DEFAULT (datetime('now')),

    -- Trade identifiers
    pair TEXT NOT NULL,  -- e.g., "xDai/USDT"
    route TEXT NOT NULL DEFAULT 'route_1',  -- Route #1 (AscendEX <-> Mt Pelerin)

    -- Execution mode
    mode TEXT NOT NULL CHECK(mode IN ('dry-run', 'paper', 'live')),
    dry_run BOOLEAN NOT NULL DEFAULT 0,

    -- Trade amounts (USD)
    amount_usd REAL NOT NULL CHECK(amount_usd > 0),
    profit_gross REAL,  -- Gross profit before fees
    profit_net REAL,  -- Net profit after fees
    fees_total REAL,  -- Total fees (AscendEX + Mt Pelerin + blockchain)

    -- Trade status
    status TEXT NOT NULL CHECK(status IN ('DETECTED', 'VALIDATED', 'BUYING', 'BOUGHT', 'TRANSFERRING', 'SELLING', 'SOLD', 'COMPLETED', 'FAILED', 'PARTIAL')),
    final_status TEXT CHECK(final_status IN ('COMPLETED', 'FAILED', 'PARTIAL')),  -- Final outcome

    -- State machine tracking
    state_history TEXT,  -- JSON array of state transitions

    -- Balance snapshots (JSONB)
    snapshots_json TEXT NOT NULL,  -- JSON: {before: {...}, after: {...}}

    -- Reconciliation
    reconciliation_status TEXT CHECK(reconciliation_status IN ('MATCHED', 'DISCREPANCY', 'PENDING')),
    reconciliation_difference REAL,  -- Difference in USD (actual - expected)
    reconciliation_percentage REAL,  -- Difference percentage

    -- Order details
    buy_order_id TEXT,  -- AscendEX order ID
    buy_price REAL,  -- xDai buy price on AscendEX
    buy_amount REAL,  -- xDai amount bought
    buy_exchange TEXT DEFAULT 'ascendex',

    sell_order_id TEXT,  -- Mt Pelerin order ID
    sell_price REAL,  -- xDai sell price on Mt Pelerin
    sell_amount REAL,  -- xDai amount sold
    sell_exchange TEXT DEFAULT 'mtpelerin',

    -- Blockchain transfer
    withdrawal_id TEXT,  -- AscendEX withdrawal ID
    withdrawal_tx_hash TEXT,  -- Blockchain transaction hash
    withdrawal_confirmations INTEGER,  -- Blockchain confirmations received

    -- Spread and profit
    spread_detected REAL,  -- Spread percentage when detected
    spread_actual REAL,  -- Actual spread at execution
    slippage REAL,  -- Slippage percentage

    -- Timing (durations in seconds)
    duration_total INTEGER,  -- Total execution time
    duration_buy INTEGER,  -- Time for buy order
    duration_transfer INTEGER,  -- Time for blockchain transfer
    duration_sell INTEGER,  -- Time for sell order

    -- Error information
    error_message TEXT,  -- Error message if status=FAILED
    error_type TEXT,  -- Error type (OrderError, WithdrawalError, etc.)
    error_timestamp TEXT,  -- When error occurred

    -- Metadata
    notes TEXT,  -- Additional notes
    tags TEXT  -- Comma-separated tags (e.g., "first_trade,nocturnal")
);

-- Indexes for efficient queries
CREATE INDEX idx_trades_timestamp ON trades(timestamp DESC);
CREATE INDEX idx_trades_status ON trades(status);
CREATE INDEX idx_trades_final_status ON trades(final_status);
CREATE INDEX idx_trades_dry_run ON trades(dry_run);
CREATE INDEX idx_trades_pair ON trades(pair);
CREATE INDEX idx_trades_reconciliation ON trades(reconciliation_status);
CREATE INDEX idx_trades_created_at ON trades(created_at DESC);

-- Composite index for common queries
CREATE INDEX idx_trades_date_status ON trades(timestamp DESC, status);
CREATE INDEX idx_trades_date_mode ON trades(timestamp DESC, mode);
```

**Down Migration:**

```sql
-- migrations/005_trades.down.sql
-- Migration to drop trades table

DROP INDEX IF EXISTS idx_trades_date_mode;
DROP INDEX IF EXISTS idx_trades_date_status;
DROP INDEX IF EXISTS idx_trades_created_at;
DROP INDEX IF EXISTS idx_trades_reconciliation;
DROP INDEX IF EXISTS idx_trades_pair;
DROP INDEX IF EXISTS idx_trades_dry_run;
DROP INDEX IF EXISTS idx_trades_final_status;
DROP INDEX IF EXISTS idx_trades_status;
DROP INDEX IF EXISTS idx_trades_timestamp;

DROP TABLE IF EXISTS trades;
```

### sqlc Queries

**queries/trades.sql:**

```sql
-- queries/trades.sql
-- Type-safe SQL queries for trades table

-- name: InsertTrade :one
-- Insert a new trade record (immutable, INSERT-only)
INSERT INTO trades (
    trade_id,
    timestamp,
    pair,
    route,
    mode,
    dry_run,
    amount_usd,
    profit_gross,
    profit_net,
    fees_total,
    status,
    final_status,
    state_history,
    snapshots_json,
    reconciliation_status,
    reconciliation_difference,
    reconciliation_percentage,
    buy_order_id,
    buy_price,
    buy_amount,
    buy_exchange,
    sell_order_id,
    sell_price,
    sell_amount,
    sell_exchange,
    withdrawal_id,
    withdrawal_tx_hash,
    withdrawal_confirmations,
    spread_detected,
    spread_actual,
    slippage,
    duration_total,
    duration_buy,
    duration_transfer,
    duration_sell,
    error_message,
    error_type,
    error_timestamp,
    notes,
    tags
) VALUES (
    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?,
    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?,
    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?,
    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
) RETURNING *;

-- name: GetTradeByID :one
-- Retrieve a single trade by ID
SELECT * FROM trades
WHERE trade_id = ?
LIMIT 1;

-- name: ListTrades :many
-- List trades with pagination
SELECT * FROM trades
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: ListTradesByStatus :many
-- List trades by status
SELECT * FROM trades
WHERE status = ?
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: ListTradesByFinalStatus :many
-- List trades by final status (COMPLETED, FAILED, PARTIAL)
SELECT * FROM trades
WHERE final_status = ?
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: ListTradesByDate :many
-- List trades for a specific date
SELECT * FROM trades
WHERE DATE(timestamp) = DATE(?)
ORDER BY timestamp DESC;

-- name: ListTradesByDateRange :many
-- List trades within date range
SELECT * FROM trades
WHERE timestamp BETWEEN ? AND ?
ORDER BY timestamp DESC;

-- name: CountTradesToday :one
-- Count trades executed today
SELECT COUNT(*) as count FROM trades
WHERE DATE(timestamp) = DATE('now')
AND final_status = 'COMPLETED';

-- name: CountTradesByMode :one
-- Count trades by mode (dry-run, paper, live)
SELECT COUNT(*) as count FROM trades
WHERE mode = ?;

-- name: SumProfitToday :one
-- Sum net profit for trades today
SELECT COALESCE(SUM(profit_net), 0.0) as total_profit FROM trades
WHERE DATE(timestamp) = DATE('now')
AND final_status = 'COMPLETED';

-- name: SumProfitLast7Days :one
-- Sum net profit for last 7 days
SELECT COALESCE(SUM(profit_net), 0.0) as total_profit FROM trades
WHERE timestamp >= datetime('now', '-7 days')
AND final_status = 'COMPLETED';

-- name: SumProfitLast30Days :one
-- Sum net profit for last 30 days
SELECT COALESCE(SUM(profit_net), 0.0) as total_profit FROM trades
WHERE timestamp >= datetime('now', '-30 days')
AND final_status = 'COMPLETED';

-- name: ListFailedTrades :many
-- List failed trades for analysis
SELECT * FROM trades
WHERE final_status = 'FAILED'
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: ListTradesWithDiscrepancy :many
-- List trades with balance reconciliation discrepancies
SELECT * FROM trades
WHERE reconciliation_status = 'DISCREPANCY'
ORDER BY timestamp DESC;

-- name: GetLastTrade :one
-- Get the most recent trade
SELECT * FROM trades
ORDER BY timestamp DESC
LIMIT 1;

-- name: GetTradeStats :one
-- Get aggregate trade statistics
SELECT
    COUNT(*) as total_trades,
    COUNT(CASE WHEN final_status = 'COMPLETED' THEN 1 END) as completed_trades,
    COUNT(CASE WHEN final_status = 'FAILED' THEN 1 END) as failed_trades,
    COUNT(CASE WHEN final_status = 'PARTIAL' THEN 1 END) as partial_trades,
    COALESCE(AVG(profit_net), 0.0) as avg_profit,
    COALESCE(SUM(profit_net), 0.0) as total_profit,
    COALESCE(MAX(profit_net), 0.0) as max_profit,
    COALESCE(MIN(profit_net), 0.0) as min_profit
FROM trades
WHERE final_status = 'COMPLETED';
```

### Balance Snapshot Data Structures

**internal/execution/types.go:**

```go
// internal/execution/types.go
package execution

import (
	"time"
)

// BalanceSnapshot represents a snapshot of balances at a specific point in time.
type BalanceSnapshot struct {
	Timestamp time.Time              `json:"timestamp"`
	Exchanges map[string]ExchangeBalance `json:"exchanges"`
}

// ExchangeBalance represents balances on a single exchange.
type ExchangeBalance struct {
	Exchange  string             `json:"exchange"`   // "ascendex" | "mtpelerin"
	Balances  map[string]float64 `json:"balances"`   // currency -> amount (e.g., {"xDai": 100.5, "USDT": 500.0})
	Timestamp time.Time          `json:"timestamp"`
}

// TradeBalances represents balance snapshots before and after a trade.
type TradeBalances struct {
	Before BalanceSnapshot `json:"before"`
	After  BalanceSnapshot `json:"after"`
}

// BalanceReconciliation represents the reconciliation of expected vs actual balance changes.
type BalanceReconciliation struct {
	Expected        BalanceChanges `json:"expected"`
	Actual          BalanceChanges `json:"actual"`
	Difference      BalanceChanges `json:"difference"`
	DifferenceUSD   float64        `json:"difference_usd"`
	PercentDiff     float64        `json:"percent_diff"`
	Status          string         `json:"status"`  // "MATCHED" | "DISCREPANCY"
	WithinTolerance bool           `json:"within_tolerance"`  // True if diff <= 0.1%
}

// BalanceChanges represents changes in balances across exchanges.
type BalanceChanges struct {
	AscendEXXDai   float64 `json:"ascendex_xdai"`
	AscendEXUSDT   float64 `json:"ascendex_usdt"`
	MtPelerinXDai  float64 `json:"mtpelerin_xdai"`
	MtPelerinUSDT  float64 `json:"mtpelerin_usdt"`
}

// TradeState represents the state of a trade in the state machine.
type TradeState string

const (
	TradeStateDetected     TradeState = "DETECTED"
	TradeStateValidated    TradeState = "VALIDATED"
	TradeStateBuying       TradeState = "BUYING"
	TradeStateBought       TradeState = "BOUGHT"
	TradeStateTransferring TradeState = "TRANSFERRING"
	TradeStateSelling      TradeState = "SELLING"
	TradeStateSold         TradeState = "SOLD"
	TradeStateCompleted    TradeState = "COMPLETED"
	TradeStateFailed       TradeState = "FAILED"
	TradeStatePartial      TradeState = "PARTIAL"
)

// TradeStateTransition represents a state transition with timestamp.
type TradeStateTransition struct {
	FromState TradeState `json:"from_state"`
	ToState   TradeState `json:"to_state"`
	Timestamp time.Time  `json:"timestamp"`
	Duration  int64      `json:"duration_ms"`  // Duration in current state (milliseconds)
}

// TradeExecution represents the complete execution context for a trade.
type TradeExecution struct {
	TradeID       string                   `json:"trade_id"`
	Pair          string                   `json:"pair"`
	AmountUSD     float64                  `json:"amount_usd"`
	Mode          string                   `json:"mode"`  // "dry-run" | "paper" | "live"
	DryRun        bool                     `json:"dry_run"`

	// State tracking
	State         TradeState               `json:"state"`
	StateHistory  []TradeStateTransition   `json:"state_history"`

	// Balances
	Balances      TradeBalances            `json:"balances"`

	// Orders
	BuyOrder      *OrderResult             `json:"buy_order,omitempty"`
	SellOrder     *OrderResult             `json:"sell_order,omitempty"`
	Withdrawal    *WithdrawalResult        `json:"withdrawal,omitempty"`

	// Reconciliation
	Reconciliation *BalanceReconciliation  `json:"reconciliation,omitempty"`

	// Timing
	StartedAt     time.Time                `json:"started_at"`
	CompletedAt   *time.Time               `json:"completed_at,omitempty"`
	DurationTotal int64                    `json:"duration_total_ms"`

	// Error tracking
	Error         *TradeError              `json:"error,omitempty"`
}

// OrderResult represents the result of an order (buy or sell).
type OrderResult struct {
	OrderID       string    `json:"order_id"`
	Exchange      string    `json:"exchange"`
	Type          string    `json:"type"`  // "BUY" | "SELL"
	Pair          string    `json:"pair"`
	Amount        float64   `json:"amount"`
	Price         float64   `json:"price"`
	Filled        float64   `json:"filled"`
	Status        string    `json:"status"`  // "PENDING" | "FILLED" | "PARTIAL" | "CANCELLED" | "FAILED"
	Fees          float64   `json:"fees"`
	Timestamp     time.Time `json:"timestamp"`
	ConfirmedAt   *time.Time `json:"confirmed_at,omitempty"`
	Duration      int64     `json:"duration_ms"`
}

// WithdrawalResult represents the result of a withdrawal.
type WithdrawalResult struct {
	WithdrawalID    string    `json:"withdrawal_id"`
	Exchange        string    `json:"exchange"`
	Currency        string    `json:"currency"`
	Amount          float64   `json:"amount"`
	Destination     string    `json:"destination"`  // Destination address
	TxHash          string    `json:"tx_hash"`
	Confirmations   int       `json:"confirmations"`
	Status          string    `json:"status"`  // "PENDING" | "CONFIRMED" | "FAILED"
	Timestamp       time.Time `json:"timestamp"`
	ConfirmedAt     *time.Time `json:"confirmed_at,omitempty"`
	Duration        int64     `json:"duration_ms"`
}

// TradeError represents an error during trade execution.
type TradeError struct {
	Type      string    `json:"type"`  // "OrderError" | "WithdrawalError" | "ConfirmationError" | "ReconciliationError"
	Message   string    `json:"message"`
	State     TradeState `json:"state"`  // State when error occurred
	Timestamp time.Time `json:"timestamp"`
	Recoverable bool    `json:"recoverable"`
}
```

### Balance Snapshot Implementation

**internal/execution/snapshot.go:**

```go
// internal/execution/snapshot.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges/ascendex"
	"github.com/marcel/bot_Abritage/internal/exchanges/mtpelerin"
)

// SnapshotService captures balance snapshots from exchanges.
type SnapshotService struct {
	ascendexClient   *ascendex.Client
	mtpelerinClient  *mtpelerin.Client
}

// NewSnapshotService creates a new snapshot service.
func NewSnapshotService(ascendexClient *ascendex.Client, mtpelerinClient *mtpelerin.Client) *SnapshotService {
	return &SnapshotService{
		ascendexClient:  ascendexClient,
		mtpelerinClient: mtpelerinClient,
	}
}

// CaptureBalances captures balances from all exchanges.
// CRITICAL: This is called BEFORE and AFTER each trade for reconciliation.
func (s *SnapshotService) CaptureBalances(ctx context.Context) (*BalanceSnapshot, error) {
	snapshot := &BalanceSnapshot{
		Timestamp: time.Now().UTC(),
		Exchanges: make(map[string]ExchangeBalance),
	}

	// Capture AscendEX balances
	ascendexBalance, err := s.captureAscendEXBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("capturing AscendEX balances: %w", err)
	}
	snapshot.Exchanges["ascendex"] = *ascendexBalance

	// Capture Mt Pelerin balances
	mtpelerinBalance, err := s.captureMtPelerinBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("capturing Mt Pelerin balances: %w", err)
	}
	snapshot.Exchanges["mtpelerin"] = *mtpelerinBalance

	log.Info().
		Str("timestamp", snapshot.Timestamp.Format(time.RFC3339)).
		Float64("ascendex_xdai", ascendexBalance.Balances["xDai"]).
		Float64("ascendex_usdt", ascendexBalance.Balances["USDT"]).
		Float64("mtpelerin_xdai", mtpelerinBalance.Balances["xDai"]).
		Float64("mtpelerin_usdt", mtpelerinBalance.Balances["USDT"]).
		Msg("balance snapshot captured")

	return snapshot, nil
}

// captureAscendEXBalances captures balances from AscendEX exchange.
func (s *SnapshotService) captureAscendEXBalances(ctx context.Context) (*ExchangeBalance, error) {
	// Set timeout for API call
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	// Query balances
	balancesResp, err := s.ascendexClient.GetBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("querying AscendEX balances: %w", err)
	}

	// Extract xDai and USDT balances
	balances := map[string]float64{
		"xDai": balancesResp.GetBalance("XDAI"),
		"USDT": balancesResp.GetBalance("USDT"),
	}

	return &ExchangeBalance{
		Exchange:  "ascendex",
		Balances:  balances,
		Timestamp: time.Now().UTC(),
	}, nil
}

// captureMtPelerinBalances captures balances from Mt Pelerin exchange.
func (s *SnapshotService) captureMtPelerinBalances(ctx context.Context) (*ExchangeBalance, error) {
	// Set timeout for API call
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	// Query balances
	balancesResp, err := s.mtpelerinClient.GetBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("querying Mt Pelerin balances: %w", err)
	}

	// Extract xDai and USDT balances
	balances := map[string]float64{
		"xDai": balancesResp.GetBalance("XDAI"),
		"USDT": balancesResp.GetBalance("USDT"),
	}

	return &ExchangeBalance{
		Exchange:  "mtpelerin",
		Balances:  balances,
		Timestamp: time.Now().UTC(),
	}, nil
}

// CalculateBalanceChanges calculates the difference between two snapshots.
func CalculateBalanceChanges(before, after *BalanceSnapshot) BalanceChanges {
	beforeAscendEX := before.Exchanges["ascendex"].Balances
	afterAscendEX := after.Exchanges["ascendex"].Balances
	beforeMtPelerin := before.Exchanges["mtpelerin"].Balances
	afterMtPelerin := after.Exchanges["mtpelerin"].Balances

	return BalanceChanges{
		AscendEXXDai:  afterAscendEX["xDai"] - beforeAscendEX["xDai"],
		AscendEXUSDT:  afterAscendEX["USDT"] - beforeAscendEX["USDT"],
		MtPelerinXDai: afterMtPelerin["xDai"] - beforeMtPelerin["xDai"],
		MtPelerinUSDT: afterMtPelerin["USDT"] - beforeMtPelerin["USDT"],
	}
}
```

### Trade State Machine

**internal/execution/state_machine.go:**

```go
// internal/execution/state_machine.go
package execution

import (
	"fmt"
	"time"

	"github.com/rs/zerolog/log"
)

// StateMachine manages trade state transitions.
type StateMachine struct {
	currentState TradeState
	stateHistory []TradeStateTransition
	startTime    time.Time
	lastTransitionTime time.Time
}

// NewStateMachine creates a new state machine starting in DETECTED state.
func NewStateMachine() *StateMachine {
	now := time.Now().UTC()
	return &StateMachine{
		currentState:       TradeStateDetected,
		stateHistory:       []TradeStateTransition{},
		startTime:          now,
		lastTransitionTime: now,
	}
}

// Transition transitions to a new state.
// Returns error if transition is not allowed.
func (sm *StateMachine) Transition(toState TradeState) error {
	// Validate transition is allowed
	if !sm.isValidTransition(sm.currentState, toState) {
		return fmt.Errorf("invalid state transition: %s -> %s", sm.currentState, toState)
	}

	now := time.Now().UTC()
	duration := now.Sub(sm.lastTransitionTime).Milliseconds()

	// Record transition
	transition := TradeStateTransition{
		FromState: sm.currentState,
		ToState:   toState,
		Timestamp: now,
		Duration:  duration,
	}
	sm.stateHistory = append(sm.stateHistory, transition)

	log.Info().
		Str("from_state", string(sm.currentState)).
		Str("to_state", string(toState)).
		Int64("duration_ms", duration).
		Msg("trade state transition")

	// Update state
	sm.currentState = toState
	sm.lastTransitionTime = now

	return nil
}

// CurrentState returns the current state.
func (sm *StateMachine) CurrentState() TradeState {
	return sm.currentState
}

// StateHistory returns the complete state history.
func (sm *StateMachine) StateHistory() []TradeStateTransition {
	return sm.stateHistory
}

// TotalDuration returns total duration since trade started.
func (sm *StateMachine) TotalDuration() time.Duration {
	return time.Since(sm.startTime)
}

// isValidTransition checks if a state transition is allowed.
func (sm *StateMachine) isValidTransition(from, to TradeState) bool {
	// Define allowed transitions
	allowedTransitions := map[TradeState][]TradeState{
		TradeStateDetected:     {TradeStateValidated, TradeStateFailed},
		TradeStateValidated:    {TradeStateBuying, TradeStateFailed},
		TradeStateBuying:       {TradeStateBought, TradeStateFailed},
		TradeStateBought:       {TradeStateTransferring, TradeStateFailed},
		TradeStateTransferring: {TradeStateSelling, TradeStateFailed},
		TradeStateSelling:      {TradeStateSold, TradeStateFailed, TradeStatePartial},
		TradeStateSold:         {TradeStateCompleted, TradeStateFailed},
		TradeStateCompleted:    {},  // Terminal state
		TradeStateFailed:       {},  // Terminal state
		TradeStatePartial:      {TradeStateFailed},  // Partial can fail
	}

	allowed, exists := allowedTransitions[from]
	if !exists {
		return false
	}

	for _, state := range allowed {
		if state == to {
			return true
		}
	}

	return false
}
```

### Trade Execution Orchestrator

**internal/execution/executor.go:**

```go
// internal/execution/executor.go
package execution

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/exchanges/ascendex"
	"github.com/marcel/bot_Abritage/internal/exchanges/mtpelerin"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// Executor orchestrates trade execution.
type Executor struct {
	config            *config.Config
	snapshotService   *SnapshotService
	ascendexClient    *ascendex.Client
	mtpelerinClient   *mtpelerin.Client
	confirmationService *ConfirmationService
	reconciliationService *ReconciliationService
	storage           *storage.Queries
}

// NewExecutor creates a new trade executor.
func NewExecutor(
	cfg *config.Config,
	snapshotService *SnapshotService,
	ascendexClient *ascendex.Client,
	mtpelerinClient *mtpelerin.Client,
	confirmationService *ConfirmationService,
	reconciliationService *ReconciliationService,
	storage *storage.Queries,
) *Executor {
	return &Executor{
		config:                  cfg,
		snapshotService:         snapshotService,
		ascendexClient:          ascendexClient,
		mtpelerinClient:         mtpelerinClient,
		confirmationService:     confirmationService,
		reconciliationService:   reconciliationService,
		storage:                 storage,
	}
}

// ExecuteTrade executes a trade based on an opportunity.
// This is the main entry point for trade execution.
func (e *Executor) ExecuteTrade(ctx context.Context, opportunity *Opportunity) (*TradeExecution, error) {
	// Initialize trade execution
	tradeID := uuid.New().String()
	stateMachine := NewStateMachine()

	execution := &TradeExecution{
		TradeID:   tradeID,
		Pair:      opportunity.Pair,
		AmountUSD: opportunity.AmountUSD,
		Mode:      e.config.Mode.String(),
		DryRun:    e.config.Mode.IsDryRun(),
		State:     stateMachine.CurrentState(),
		StartedAt: time.Now().UTC(),
	}

	log.Info().
		Str("trade_id", tradeID).
		Str("pair", opportunity.Pair).
		Float64("amount_usd", opportunity.AmountUSD).
		Str("mode", execution.Mode).
		Bool("dry_run", execution.DryRun).
		Msg("starting trade execution")

	// Step 1: Capture BEFORE balances
	if err := e.captureBeforeBalances(ctx, execution); err != nil {
		return e.handleError(ctx, execution, stateMachine, "CaptureBalancesError", err)
	}

	// Step 2: Transition to VALIDATED state
	if err := stateMachine.Transition(TradeStateValidated); err != nil {
		return e.handleError(ctx, execution, stateMachine, "StateTransitionError", err)
	}
	execution.State = stateMachine.CurrentState()

	// Step 3: Execute buy order
	if err := e.executeBuyOrder(ctx, execution, opportunity); err != nil {
		return e.handleError(ctx, execution, stateMachine, "BuyOrderError", err)
	}

	// Step 4: Execute withdrawal
	if err := e.executeWithdrawal(ctx, execution); err != nil {
		return e.handleError(ctx, execution, stateMachine, "WithdrawalError", err)
	}

	// Step 5: Execute sell order
	if err := e.executeSellOrder(ctx, execution, opportunity); err != nil {
		return e.handleError(ctx, execution, stateMachine, "SellOrderError", err)
	}

	// Step 6: Capture AFTER balances
	if err := e.captureAfterBalances(ctx, execution); err != nil {
		return e.handleError(ctx, execution, stateMachine, "CaptureBalancesError", err)
	}

	// Step 7: Reconcile balances
	if err := e.reconcileBalances(ctx, execution); err != nil {
		return e.handleError(ctx, execution, stateMachine, "ReconciliationError", err)
	}

	// Step 8: Transition to COMPLETED
	if err := stateMachine.Transition(TradeStateCompleted); err != nil {
		return e.handleError(ctx, execution, stateMachine, "StateTransitionError", err)
	}
	execution.State = stateMachine.CurrentState()

	// Mark completion time
	now := time.Now().UTC()
	execution.CompletedAt = &now
	execution.DurationTotal = stateMachine.TotalDuration().Milliseconds()
	execution.StateHistory = stateMachine.StateHistory()

	// Step 9: Persist trade to database
	if err := e.persistTrade(ctx, execution); err != nil {
		log.Error().Err(err).Str("trade_id", tradeID).Msg("failed to persist trade")
		// Don't fail trade if persistence fails (trade completed successfully)
	}

	log.Info().
		Str("trade_id", tradeID).
		Str("final_status", string(execution.State)).
		Int64("duration_ms", execution.DurationTotal).
		Float64("profit_net", execution.Reconciliation.DifferenceUSD).
		Msg("trade execution completed")

	return execution, nil
}

// captureBeforeBalances captures balances before trade execution.
func (e *Executor) captureBeforeBalances(ctx context.Context, execution *TradeExecution) error {
	snapshot, err := e.snapshotService.CaptureBalances(ctx)
	if err != nil {
		return fmt.Errorf("capturing before balances: %w", err)
	}

	execution.Balances.Before = *snapshot

	log.Debug().
		Str("trade_id", execution.TradeID).
		Str("timestamp", snapshot.Timestamp.Format(time.RFC3339)).
		Msg("before balances captured")

	return nil
}

// captureAfterBalances captures balances after trade execution.
func (e *Executor) captureAfterBalances(ctx context.Context, execution *TradeExecution) error {
	snapshot, err := e.snapshotService.CaptureBalances(ctx)
	if err != nil {
		return fmt.Errorf("capturing after balances: %w", err)
	}

	execution.Balances.After = *snapshot

	log.Debug().
		Str("trade_id", execution.TradeID).
		Str("timestamp", snapshot.Timestamp.Format(time.RFC3339)).
		Msg("after balances captured")

	return nil
}

// executeBuyOrder executes the buy order on AscendEX.
func (e *Executor) executeBuyOrder(ctx context.Context, execution *TradeExecution, opportunity *Opportunity) error {
	stateMachine := NewStateMachine()
	stateMachine.currentState = execution.State

	// Transition to BUYING
	if err := stateMachine.Transition(TradeStateBuying); err != nil {
		return err
	}
	execution.State = stateMachine.CurrentState()

	buyStart := time.Now()

	// Execute buy order (or simulate in dry-run)
	var buyOrder *OrderResult
	var err error

	if execution.DryRun {
		// Dry-run: Simulate buy order
		log.Info().
			Str("trade_id", execution.TradeID).
			Str("pair", opportunity.Pair).
			Float64("amount", opportunity.BuyAmount).
			Msg("DRY-RUN: Would execute buy order on AscendEX")

		// Simulate realistic delay
		time.Sleep(2 * time.Second)

		buyOrder = &OrderResult{
			OrderID:   "dry-run-buy-" + uuid.New().String(),
			Exchange:  "ascendex",
			Type:      "BUY",
			Pair:      opportunity.Pair,
			Amount:    opportunity.BuyAmount,
			Price:     opportunity.BuyPrice,
			Filled:    opportunity.BuyAmount,
			Status:    "FILLED",
			Fees:      opportunity.BuyAmount * 0.001,  // 0.1% fee
			Timestamp: time.Now().UTC(),
		}
		now := time.Now().UTC()
		buyOrder.ConfirmedAt = &now
	} else {
		// LIVE: Execute real buy order
		buyOrder, err = e.ascendexClient.PlaceBuyOrder(ctx, opportunity.Pair, opportunity.BuyAmount)
		if err != nil {
			return fmt.Errorf("placing buy order: %w", err)
		}

		// Wait for order confirmation
		confirmed, err := e.confirmationService.WaitForOrderConfirmation(ctx, buyOrder.OrderID, "ascendex")
		if err != nil {
			return fmt.Errorf("waiting for buy order confirmation: %w", err)
		}

		buyOrder.Status = confirmed.Status
		buyOrder.ConfirmedAt = &confirmed.ConfirmedAt
	}

	buyOrder.Duration = time.Since(buyStart).Milliseconds()
	execution.BuyOrder = buyOrder

	// Transition to BOUGHT
	if err := stateMachine.Transition(TradeStateBought); err != nil {
		return err
	}
	execution.State = stateMachine.CurrentState()

	log.Info().
		Str("trade_id", execution.TradeID).
		Str("order_id", buyOrder.OrderID).
		Str("status", buyOrder.Status).
		Float64("filled", buyOrder.Filled).
		Int64("duration_ms", buyOrder.Duration).
		Msg("buy order executed")

	return nil
}

// executeWithdrawal executes the withdrawal from AscendEX to Mt Pelerin.
func (e *Executor) executeWithdrawal(ctx context.Context, execution *TradeExecution) error {
	stateMachine := NewStateMachine()
	stateMachine.currentState = execution.State

	// Transition to TRANSFERRING
	if err := stateMachine.Transition(TradeStateTransferring); err != nil {
		return err
	}
	execution.State = stateMachine.CurrentState()

	withdrawalStart := time.Now()

	// Get Mt Pelerin deposit address
	depositAddress, err := e.mtpelerinClient.GetDepositAddress(ctx, "XDAI")
	if err != nil {
		return fmt.Errorf("getting Mt Pelerin deposit address: %w", err)
	}

	// Execute withdrawal (or simulate in dry-run)
	var withdrawal *WithdrawalResult

	if execution.DryRun {
		// Dry-run: Simulate withdrawal
		log.Info().
			Str("trade_id", execution.TradeID).
			Float64("amount", execution.BuyOrder.Filled).
			Str("destination", depositAddress).
			Msg("DRY-RUN: Would withdraw xDai from AscendEX to Mt Pelerin")

		// Simulate realistic blockchain delay
		time.Sleep(60 * time.Second)

		withdrawal = &WithdrawalResult{
			WithdrawalID:  "dry-run-withdrawal-" + uuid.New().String(),
			Exchange:      "ascendex",
			Currency:      "XDAI",
			Amount:        execution.BuyOrder.Filled,
			Destination:   depositAddress,
			TxHash:        "0xdryrun" + uuid.New().String(),
			Confirmations: 12,
			Status:        "CONFIRMED",
			Timestamp:     time.Now().UTC(),
		}
		now := time.Now().UTC()
		withdrawal.ConfirmedAt = &now
	} else {
		// LIVE: Execute real withdrawal
		withdrawal, err = e.ascendexClient.WithdrawXDai(ctx, execution.BuyOrder.Filled, depositAddress)
		if err != nil {
			return fmt.Errorf("withdrawing xDai: %w", err)
		}

		// Wait for blockchain confirmation
		confirmed, err := e.confirmationService.WaitForBlockchainConfirmation(ctx, withdrawal.TxHash, 6)
		if err != nil {
			return fmt.Errorf("waiting for blockchain confirmation: %w", err)
		}

		withdrawal.Status = confirmed.Status
		withdrawal.Confirmations = confirmed.Confirmations
		withdrawal.ConfirmedAt = &confirmed.ConfirmedAt
	}

	withdrawal.Duration = time.Since(withdrawalStart).Milliseconds()
	execution.Withdrawal = withdrawal

	log.Info().
		Str("trade_id", execution.TradeID).
		Str("withdrawal_id", withdrawal.WithdrawalID).
		Str("tx_hash", withdrawal.TxHash).
		Int("confirmations", withdrawal.Confirmations).
		Int64("duration_ms", withdrawal.Duration).
		Msg("withdrawal executed")

	return nil
}

// executeSellOrder executes the sell order on Mt Pelerin.
func (e *Executor) executeSellOrder(ctx context.Context, execution *TradeExecution, opportunity *Opportunity) error {
	stateMachine := NewStateMachine()
	stateMachine.currentState = execution.State

	// Transition to SELLING
	if err := stateMachine.Transition(TradeStateSelling); err != nil {
		return err
	}
	execution.State = stateMachine.CurrentState()

	sellStart := time.Now()

	// Execute sell order (or simulate in dry-run)
	var sellOrder *OrderResult
	var err error

	if execution.DryRun {
		// Dry-run: Simulate sell order
		log.Info().
			Str("trade_id", execution.TradeID).
			Str("pair", opportunity.Pair).
			Float64("amount", opportunity.SellAmount).
			Msg("DRY-RUN: Would execute sell order on Mt Pelerin")

		// Simulate realistic delay
		time.Sleep(2 * time.Second)

		sellOrder = &OrderResult{
			OrderID:   "dry-run-sell-" + uuid.New().String(),
			Exchange:  "mtpelerin",
			Type:      "SELL",
			Pair:      opportunity.Pair,
			Amount:    opportunity.SellAmount,
			Price:     opportunity.SellPrice,
			Filled:    opportunity.SellAmount,
			Status:    "FILLED",
			Fees:      opportunity.SellAmount * 0.001,  // 0.1% fee
			Timestamp: time.Now().UTC(),
		}
		now := time.Now().UTC()
		sellOrder.ConfirmedAt = &now
	} else {
		// LIVE: Execute real sell order
		sellOrder, err = e.mtpelerinClient.PlaceSellOrder(ctx, opportunity.Pair, opportunity.SellAmount)
		if err != nil {
			return fmt.Errorf("placing sell order: %w", err)
		}

		// Wait for order confirmation
		confirmed, err := e.confirmationService.WaitForOrderConfirmation(ctx, sellOrder.OrderID, "mtpelerin")
		if err != nil {
			return fmt.Errorf("waiting for sell order confirmation: %w", err)
		}

		sellOrder.Status = confirmed.Status
		sellOrder.ConfirmedAt = &confirmed.ConfirmedAt
	}

	sellOrder.Duration = time.Since(sellStart).Milliseconds()
	execution.SellOrder = sellOrder

	// Transition to SOLD
	if err := stateMachine.Transition(TradeStateSold); err != nil {
		return err
	}
	execution.State = stateMachine.CurrentState()

	log.Info().
		Str("trade_id", execution.TradeID).
		Str("order_id", sellOrder.OrderID).
		Str("status", sellOrder.Status).
		Float64("filled", sellOrder.Filled).
		Int64("duration_ms", sellOrder.Duration).
		Msg("sell order executed")

	return nil
}

// reconcileBalances reconciles expected vs actual balance changes.
func (e *Executor) reconcileBalances(ctx context.Context, execution *TradeExecution) error {
	reconciliation := e.reconciliationService.Reconcile(
		&execution.Balances.Before,
		&execution.Balances.After,
		execution.BuyOrder,
		execution.SellOrder,
		execution.Withdrawal,
	)

	execution.Reconciliation = reconciliation

	if !reconciliation.WithinTolerance {
		log.Warn().
			Str("trade_id", execution.TradeID).
			Float64("difference_usd", reconciliation.DifferenceUSD).
			Float64("percent_diff", reconciliation.PercentDiff).
			Str("status", reconciliation.Status).
			Msg("balance reconciliation discrepancy detected")
	}

	return nil
}

// persistTrade persists the trade to the database.
func (e *Executor) persistTrade(ctx context.Context, execution *TradeExecution) error {
	// Marshal snapshots to JSON
	snapshotsJSON, err := json.Marshal(execution.Balances)
	if err != nil {
		return fmt.Errorf("marshaling balance snapshots: %w", err)
	}

	// Marshal state history to JSON
	stateHistoryJSON, err := json.Marshal(execution.StateHistory)
	if err != nil {
		return fmt.Errorf("marshaling state history: %w", err)
	}

	// Calculate final status
	finalStatus := string(execution.State)
	if execution.State == TradeStateCompleted {
		finalStatus = "COMPLETED"
	} else if execution.State == TradeStateFailed {
		finalStatus = "FAILED"
	}

	// Calculate total fees
	totalFees := 0.0
	if execution.BuyOrder != nil {
		totalFees += execution.BuyOrder.Fees
	}
	if execution.SellOrder != nil {
		totalFees += execution.SellOrder.Fees
	}

	// Insert trade via sqlc
	_, err = e.storage.InsertTrade(ctx, storage.InsertTradeParams{
		TradeID:                  execution.TradeID,
		Timestamp:                execution.StartedAt.Format(time.RFC3339),
		Pair:                     execution.Pair,
		Route:                    "route_1",
		Mode:                     execution.Mode,
		DryRun:                   execution.DryRun,
		AmountUsd:                execution.AmountUSD,
		ProfitGross:              sql.NullFloat64{Valid: execution.Reconciliation != nil, Float64: execution.Reconciliation.DifferenceUSD},
		ProfitNet:                sql.NullFloat64{Valid: execution.Reconciliation != nil, Float64: execution.Reconciliation.DifferenceUSD - totalFees},
		FeesTotal:                sql.NullFloat64{Valid: true, Float64: totalFees},
		Status:                   string(execution.State),
		FinalStatus:              sql.NullString{Valid: true, String: finalStatus},
		StateHistory:             sql.NullString{Valid: true, String: string(stateHistoryJSON)},
		SnapshotsJson:            string(snapshotsJSON),
		ReconciliationStatus:     sql.NullString{Valid: execution.Reconciliation != nil, String: execution.Reconciliation.Status},
		ReconciliationDifference: sql.NullFloat64{Valid: execution.Reconciliation != nil, Float64: execution.Reconciliation.DifferenceUSD},
		ReconciliationPercentage: sql.NullFloat64{Valid: execution.Reconciliation != nil, Float64: execution.Reconciliation.PercentDiff},
		BuyOrderID:               sql.NullString{Valid: execution.BuyOrder != nil, String: execution.BuyOrder.OrderID},
		BuyPrice:                 sql.NullFloat64{Valid: execution.BuyOrder != nil, Float64: execution.BuyOrder.Price},
		BuyAmount:                sql.NullFloat64{Valid: execution.BuyOrder != nil, Float64: execution.BuyOrder.Amount},
		BuyExchange:              sql.NullString{Valid: true, String: "ascendex"},
		SellOrderID:              sql.NullString{Valid: execution.SellOrder != nil, String: execution.SellOrder.OrderID},
		SellPrice:                sql.NullFloat64{Valid: execution.SellOrder != nil, Float64: execution.SellOrder.Price},
		SellAmount:               sql.NullFloat64{Valid: execution.SellOrder != nil, Float64: execution.SellOrder.Amount},
		SellExchange:             sql.NullString{Valid: true, String: "mtpelerin"},
		WithdrawalID:             sql.NullString{Valid: execution.Withdrawal != nil, String: execution.Withdrawal.WithdrawalID},
		WithdrawalTxHash:         sql.NullString{Valid: execution.Withdrawal != nil, String: execution.Withdrawal.TxHash},
		WithdrawalConfirmations:  sql.NullInt64{Valid: execution.Withdrawal != nil, Int64: int64(execution.Withdrawal.Confirmations)},
		DurationTotal:            sql.NullInt64{Valid: true, Int64: execution.DurationTotal},
		DurationBuy:              sql.NullInt64{Valid: execution.BuyOrder != nil, Int64: execution.BuyOrder.Duration},
		DurationTransfer:         sql.NullInt64{Valid: execution.Withdrawal != nil, Int64: execution.Withdrawal.Duration},
		DurationSell:             sql.NullInt64{Valid: execution.SellOrder != nil, Int64: execution.SellOrder.Duration},
		ErrorMessage:             sql.NullString{Valid: execution.Error != nil, String: execution.Error.Message},
		ErrorType:                sql.NullString{Valid: execution.Error != nil, String: execution.Error.Type},
	})

	if err != nil {
		return fmt.Errorf("inserting trade record: %w", err)
	}

	log.Info().
		Str("trade_id", execution.TradeID).
		Str("status", string(execution.State)).
		Msg("trade persisted to database")

	return nil
}

// handleError handles errors during trade execution.
func (e *Executor) handleError(
	ctx context.Context,
	execution *TradeExecution,
	stateMachine *StateMachine,
	errorType string,
	err error,
) (*TradeExecution, error) {
	// Transition to FAILED state
	_ = stateMachine.Transition(TradeStateFailed)
	execution.State = stateMachine.CurrentState()

	// Record error
	execution.Error = &TradeError{
		Type:        errorType,
		Message:     err.Error(),
		State:       execution.State,
		Timestamp:   time.Now().UTC(),
		Recoverable: false,
	}

	// Mark completion time
	now := time.Now().UTC()
	execution.CompletedAt = &now
	execution.DurationTotal = stateMachine.TotalDuration().Milliseconds()
	execution.StateHistory = stateMachine.StateHistory()

	// Persist failed trade
	_ = e.persistTrade(ctx, execution)

	log.Error().
		Err(err).
		Str("trade_id", execution.TradeID).
		Str("error_type", errorType).
		Str("state", string(execution.State)).
		Msg("trade execution failed")

	return execution, err
}
```

### Balance Reconciliation

**internal/execution/reconciliation.go:**

```go
// internal/execution/reconciliation.go
package execution

import (
	"math"

	"github.com/rs/zerolog/log"
)

// ReconciliationService reconciles expected vs actual balance changes.
type ReconciliationService struct {
	tolerancePercent float64  // Acceptable difference percentage (default: 0.1%)
}

// NewReconciliationService creates a new reconciliation service.
func NewReconciliationService(tolerancePercent float64) *ReconciliationService {
	if tolerancePercent <= 0 {
		tolerancePercent = 0.1  // Default: 0.1%
	}

	return &ReconciliationService{
		tolerancePercent: tolerancePercent,
	}
}

// Reconcile reconciles expected vs actual balance changes.
func (r *ReconciliationService) Reconcile(
	before *BalanceSnapshot,
	after *BalanceSnapshot,
	buyOrder *OrderResult,
	sellOrder *OrderResult,
	withdrawal *WithdrawalResult,
) *BalanceReconciliation {
	// Calculate expected balance changes
	expected := r.calculateExpectedChanges(buyOrder, sellOrder, withdrawal)

	// Calculate actual balance changes
	actual := CalculateBalanceChanges(before, after)

	// Calculate difference
	difference := BalanceChanges{
		AscendEXXDai:  actual.AscendEXXDai - expected.AscendEXXDai,
		AscendEXUSDT:  actual.AscendEXUSDT - expected.AscendEXUSDT,
		MtPelerinXDai: actual.MtPelerinXDai - expected.MtPelerinXDai,
		MtPelerinUSDT: actual.MtPelerinUSDT - expected.MtPelerinUSDT,
	}

	// Calculate total difference in USD (approximate)
	differenceUSD := r.calculateTotalDifferenceUSD(difference, buyOrder, sellOrder)

	// Calculate percentage difference
	totalExpectedUSD := r.calculateTotalExpectedUSD(expected, buyOrder, sellOrder)
	percentDiff := 0.0
	if totalExpectedUSD != 0 {
		percentDiff = (differenceUSD / totalExpectedUSD) * 100.0
	}

	// Check if within tolerance
	withinTolerance := math.Abs(percentDiff) <= r.tolerancePercent

	// Determine status
	status := "MATCHED"
	if !withinTolerance {
		status = "DISCREPANCY"
	}

	reconciliation := &BalanceReconciliation{
		Expected:        expected,
		Actual:          actual,
		Difference:      difference,
		DifferenceUSD:   differenceUSD,
		PercentDiff:     percentDiff,
		Status:          status,
		WithinTolerance: withinTolerance,
	}

	log.Info().
		Float64("expected_usd", totalExpectedUSD).
		Float64("actual_diff_usd", differenceUSD).
		Float64("percent_diff", percentDiff).
		Str("status", status).
		Bool("within_tolerance", withinTolerance).
		Msg("balance reconciliation completed")

	return reconciliation
}

// calculateExpectedChanges calculates expected balance changes based on orders.
func (r *ReconciliationService) calculateExpectedChanges(
	buyOrder *OrderResult,
	sellOrder *OrderResult,
	withdrawal *WithdrawalResult,
) BalanceChanges {
	changes := BalanceChanges{}

	if buyOrder != nil {
		// AscendEX: Bought xDai, spent USDT
		changes.AscendEXXDai = buyOrder.Filled
		changes.AscendEXUSDT = -(buyOrder.Filled * buyOrder.Price) - buyOrder.Fees
	}

	if withdrawal != nil {
		// AscendEX: Withdrew xDai
		changes.AscendEXXDai -= withdrawal.Amount
		// Mt Pelerin: Received xDai
		changes.MtPelerinXDai = withdrawal.Amount
	}

	if sellOrder != nil {
		// Mt Pelerin: Sold xDai, received USDT
		changes.MtPelerinXDai -= sellOrder.Filled
		changes.MtPelerinUSDT = (sellOrder.Filled * sellOrder.Price) - sellOrder.Fees
	}

	return changes
}

// calculateTotalDifferenceUSD calculates total difference in USD.
func (r *ReconciliationService) calculateTotalDifferenceUSD(
	difference BalanceChanges,
	buyOrder *OrderResult,
	sellOrder *OrderResult,
) float64 {
	// Use average xDai price for conversion
	avgPrice := 0.0
	if buyOrder != nil && sellOrder != nil {
		avgPrice = (buyOrder.Price + sellOrder.Price) / 2.0
	} else if buyOrder != nil {
		avgPrice = buyOrder.Price
	} else if sellOrder != nil {
		avgPrice = sellOrder.Price
	}

	// Convert xDai differences to USD
	xDaiDiffUSD := (difference.AscendEXXDai + difference.MtPelerinXDai) * avgPrice

	// USDT differences are already in USD
	usdtDiffUSD := difference.AscendEXUSDT + difference.MtPelerinUSDT

	return xDaiDiffUSD + usdtDiffUSD
}

// calculateTotalExpectedUSD calculates total expected balance change in USD.
func (r *ReconciliationService) calculateTotalExpectedUSD(
	expected BalanceChanges,
	buyOrder *OrderResult,
	sellOrder *OrderResult,
) float64 {
	// Use average xDai price for conversion
	avgPrice := 0.0
	if buyOrder != nil && sellOrder != nil {
		avgPrice = (buyOrder.Price + sellOrder.Price) / 2.0
	} else if buyOrder != nil {
		avgPrice = buyOrder.Price
	} else if sellOrder != nil {
		avgPrice = sellOrder.Price
	}

	// Convert expected xDai changes to USD
	xDaiExpectedUSD := math.Abs((expected.AscendEXXDai + expected.MtPelerinXDai) * avgPrice)

	// USDT expected changes
	usdtExpectedUSD := math.Abs(expected.AscendEXUSDT + expected.MtPelerinUSDT)

	return xDaiExpectedUSD + usdtExpectedUSD
}
```

### Critical Go Patterns

**🚨 TRADE EXECUTION GOLDEN RULES:**

1. **ALWAYS capture balances before/after** → Reconciliation depends on accurate snapshots
2. **ALWAYS use state machine** → Track every state transition with timestamps
3. **ALWAYS persist trades (INSERT-only)** → Never UPDATE/DELETE trade records (immutable audit)
4. **ALWAYS check reconciliation tolerance** → Flag discrepancies >0.1%
5. **ALWAYS handle errors gracefully** → Rollback, mark FAILED, persist error details
6. **ALWAYS use timeouts** → 5s API calls, 60s order confirm, 10min blockchain confirm
7. **ALWAYS log state transitions** → Structured logging for audit trail
8. **ALWAYS support dry-run** → Identical logging, simulated delays, dry_run=true flag
9. **NEVER skip balance snapshots** → Critical for reconciliation and audit
10. **NEVER ignore reconciliation discrepancies** → Pause trading if >0.1% difference

**Error Handling Patterns:**

```go
// ✅ CORRECT - Graceful error handling with state transition
if err := executor.ExecuteBuyOrder(ctx, execution); err != nil {
	return executor.handleError(ctx, execution, stateMachine, "BuyOrderError", err)
}

// ❌ WRONG - No error handling, trade fails silently
executor.ExecuteBuyOrder(ctx, execution)
```

**State Machine Patterns:**

```go
// ✅ CORRECT - Validate transitions
if err := stateMachine.Transition(TradeStateBuying); err != nil {
	return fmt.Errorf("invalid state transition: %w", err)
}

// ❌ WRONG - Direct state assignment (bypasses validation)
execution.State = TradeStateBuying  // NO VALIDATION!
```

**Dry-Run Patterns:**

```go
// ✅ CORRECT - Identical logging for dry-run and LIVE
if execution.DryRun {
	log.Info().Str("trade_id", id).Msg("DRY-RUN: Would execute buy order")
	// Simulate delay
	time.Sleep(2 * time.Second)
} else {
	log.Info().Str("trade_id", id).Msg("Executing buy order")
	order, err := client.PlaceBuyOrder(ctx, pair, amount)
}

// ❌ WRONG - Different logging (not testable)
if execution.DryRun {
	fmt.Println("Dry run buy")  // Console output, not structured
} else {
	log.Info().Msg("Buy order")  // Structured logging only in LIVE
}
```

### References

**Story Source:**
- Epic 5, Story 5.3: `_bmad-output/planning-artifacts/epics.md` lines 1333-1384

**Functional Requirements:**
- **FR12:** Snapshots balances avant/après trades
- **FR37:** Persistence immutable trades SQLite
- **FR9:** Exécution auto trades avec limites

**Non-Functional Requirements:**
- **NFR-REL-3:** Tolérance ZÉRO perte données trades
- **NFR-PERF-1:** Latence détection opportunités ≤5s
- **NFR-INT-2:** Safe mode si échecs API >20%
- **NFR-INT-3:** Validation schemas API responses

**Architecture Requirements:**
- **ARCH-5:** Databases (SQLite trades immutables)
- **ARCH-6:** sqlc type-safe code generation
- **ARCH-7:** golang-migrate migrations
- **ARCH-12:** Channels Go communication
- **ARCH-17:** Concurrency (goroutines, channels, context)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring
- Story 3.1: Dry-run mode implementation
- Story 5.1: Price monitoring & opportunity detection
- Story 5.2: Trade decision engine with limits

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (context wrapping)
- State machines (transition validation)
- Database migrations (up/down paired)
- Immutable audit logs (INSERT-only)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- migrations/005_trades.up.sql (trades table schema)
- migrations/005_trades.down.sql (rollback migration)
- queries/trades.sql (sqlc queries)
- internal/execution/types.go (data structures)
- internal/execution/snapshot.go (balance snapshot capture)
- internal/execution/state_machine.go (state transitions)
- internal/execution/executor.go (trade orchestrator)
- internal/execution/reconciliation.go (balance reconciliation)
- internal/execution/confirmation.go (order/blockchain confirmation)
- internal/execution/persistence.go (trade database persistence)
- internal/exchanges/ascendex/order.go (buy order execution)
- internal/exchanges/ascendex/withdrawal.go (xDai withdrawal)
- internal/exchanges/mtpelerin/order.go (sell order execution)
- internal/blockchain/confirmation.go (blockchain confirmation polling)
- internal/execution/executor_test.go (unit tests)
- tests/integration/trade_execution_test.go (integration tests)
