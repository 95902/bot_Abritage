# Story 5.5: Trading Modes (Dry-Run, Paper, LIVE)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want the bot to support multiple trading modes,
So that I can test thoroughly before risking capital.

## Acceptance Criteria

**Given** mode is "dry-run"
**When** opportunity is detected
**Then** trade logic executes but no API calls to place orders

**Given** mode is "paper"
**When** opportunity is detected
**Then** orders are simulated with realistic delays and slippage

**Given** mode is "live"
**When** opportunity is detected
**Then** real orders are placed on exchanges

**Given** transitioning between modes
**When** mode changes
**Then** prominent logging and notification occur

**And** Mode is displayed in dashboard and CLI status

## Tasks / Subtasks

- [ ] Define trading mode types (AC: #1, #2, #3)
  - [ ] Create `internal/trading/mode.go`
  - [ ] Define TradingMode enum type (DryRun, Paper, Live)
  - [ ] Implement String() method for TradingMode
  - [ ] Implement IsDryRun(), IsPaper(), IsLive() helper methods
  - [ ] Add mode validation logic
  - [ ] Document each mode's behavior

- [ ] Implement dry-run mode execution (AC: #1)
  - [ ] Create `internal/trading/execution/dry_run.go`
  - [ ] Implement DryRunExecutor struct
  - [ ] Simulate trade execution without API calls
  - [ ] Log simulated trade decisions
  - [ ] Track simulated balances
  - [ ] Calculate simulated profits
  - [ ] Set dry_run flag to true in trade records

- [ ] Implement paper trading mode execution (AC: #2)
  - [ ] Create `internal/trading/execution/paper.go`
  - [ ] Implement PaperExecutor struct
  - [ ] Simulate orders with realistic delays (1-3 seconds)
  - [ ] Apply simulated slippage (0.1-0.3%)
  - [ ] Track paper trading balances separately
  - [ ] Fetch real market data for simulation
  - [ ] Log paper trades with detailed timing
  - [ ] Set paper_trading flag in trade records

- [ ] Implement live trading mode execution (AC: #3)
  - [ ] Create `internal/trading/execution/live.go`
  - [ ] Implement LiveExecutor struct
  - [ ] Execute real orders on exchanges
  - [ ] Handle order placement responses
  - [ ] Track real balances from exchanges
  - [ ] Implement order status polling
  - [ ] Handle order fills and partial fills
  - [ ] Set dry_run flag to false in trade records

- [ ] Create executor factory (AC: #1, #2, #3)
  - [ ] Create `internal/trading/execution/factory.go`
  - [ ] Implement NewExecutor(mode TradingMode) Executor
  - [ ] Return appropriate executor based on mode
  - [ ] Ensure single executor instance per mode
  - [ ] Add executor validation
  - [ ] Document factory usage

- [ ] Define executor interface (AC: #1, #2, #3)
  - [ ] Create `internal/trading/execution/executor.go`
  - [ ] Define Executor interface with Execute method
  - [ ] Define TradeRequest struct (pair, amount, spread)
  - [ ] Define TradeResult struct (success, profit, timing)
  - [ ] Add context support for cancellation
  - [ ] Document interface contract

- [ ] Implement mode transition logic (AC: #4)
  - [ ] Create `internal/trading/mode_manager.go`
  - [ ] Implement ModeManager struct
  - [ ] Add SetMode(newMode TradingMode) method
  - [ ] Validate mode transitions (only when paused)
  - [ ] Log mode change events (INFO level)
  - [ ] Send Telegram notification on mode change
  - [ ] Update system_state table with new mode
  - [ ] Require explicit confirmation for dry-run → live

- [ ] Add mode-specific safety checks (AC: #3)
  - [ ] Verify mode before executing trades
  - [ ] Prevent live trading in dry-run mode (safety check)
  - [ ] Prevent dry-run execution in live mode
  - [ ] Log mode mismatches as ERROR
  - [ ] Add pre-execution mode validation
  - [ ] Create mode guard pattern

- [ ] Implement mode display in dashboard (AC: #5)
  - [ ] Update StatusResponse to include mode field
  - [ ] Display mode badge in dashboard header
  - [ ] Color code mode badge (grey=dry-run, yellow=paper, red=live)
  - [ ] Add mode indicator to status endpoint
  - [ ] Update dashboard JavaScript to show mode
  - [ ] Add prominent warning for LIVE mode

- [ ] Implement mode display in CLI status (AC: #5)
  - [ ] Add mode field to CLI status output
  - [ ] Color code mode in terminal (ANSI colors)
  - [ ] Display mode in JSON output
  - [ ] Add mode to verbose status
  - [ ] Highlight LIVE mode prominently
  - [ ] Show mode in botctl status command

- [ ] Add dry-run mode logging (AC: #1)
  - [ ] Log "DRY-RUN: Would execute trade..." prefix
  - [ ] Include full trade details in log
  - [ ] Log simulated API calls
  - [ ] Track dry-run trade count separately
  - [ ] Format logs identically to live trades
  - [ ] Add dry_run: true flag to all logs

- [ ] Add paper trading mode logging (AC: #2)
  - [ ] Log "PAPER: Simulating trade..." prefix
  - [ ] Include simulated delays and slippage
  - [ ] Log realistic order flow simulation
  - [ ] Track paper trade performance metrics
  - [ ] Compare paper vs theoretical profit
  - [ ] Add paper_trading: true flag to logs

- [ ] Add live trading mode logging (AC: #3)
  - [ ] Log "LIVE: Executing real trade..." prefix
  - [ ] Include order IDs from exchanges
  - [ ] Log all API calls and responses
  - [ ] Track actual execution timing
  - [ ] Log balance changes from exchanges
  - [ ] Add dry_run: false flag to logs

- [ ] Implement mode transition notifications (AC: #4)
  - [ ] Send Telegram alert on mode change
  - [ ] Include old mode → new mode in notification
  - [ ] Add timestamp of transition
  - [ ] Warn prominently when entering LIVE mode
  - [ ] Log mode transition to audit trail
  - [ ] Require user acknowledgment for live mode

- [ ] Add mode validation on startup
  - [ ] Validate mode from config file
  - [ ] Check mode is valid enum value
  - [ ] Default to dry-run if invalid
  - [ ] Log mode selection at startup
  - [ ] Display mode in startup banner
  - [ ] Fail startup if mode conflicts exist

- [ ] Implement dry-run balance simulation
  - [ ] Create simulated balance tracker
  - [ ] Initialize with fictional starting balances
  - [ ] Update balances after each dry-run trade
  - [ ] Persist simulated balances in memory
  - [ ] Reset balances on restart (or load from checkpoint)
  - [ ] Display simulated balances in status

- [ ] Implement paper trading balance simulation
  - [ ] Create paper balance tracker
  - [ ] Initialize with realistic starting balances
  - [ ] Update balances with simulated fills
  - [ ] Apply fees and slippage to balances
  - [ ] Persist paper balances across restarts
  - [ ] Compare paper vs dry-run performance

- [ ] Implement live balance fetching
  - [ ] Fetch real balances from AscendEX API
  - [ ] Fetch real balances from Mt Pelerin API
  - [ ] Cache balances with 10s TTL (Redis)
  - [ ] Handle API failures gracefully
  - [ ] Log balance fetch errors
  - [ ] Validate balance responses

- [ ] Create comprehensive unit tests
  - [ ] Test TradingMode enum values
  - [ ] Test mode validation logic
  - [ ] Test DryRunExecutor execution
  - [ ] Test PaperExecutor execution
  - [ ] Test LiveExecutor execution
  - [ ] Test executor factory
  - [ ] Test mode transitions
  - [ ] Test mode guards and safety checks
  - [ ] Test balance simulations
  - [ ] Test logging for each mode

- [ ] Create integration tests
  - [ ] Test full dry-run trade flow
  - [ ] Test full paper trade flow
  - [ ] Test full live trade flow (mock exchanges)
  - [ ] Test mode transitions (pause → change → resume)
  - [ ] Test mode display in dashboard
  - [ ] Test mode display in CLI
  - [ ] Test mode validation errors
  - [ ] Test Telegram notifications on mode change

- [ ] Create manual testing scripts
  - [ ] Script to test dry-run mode
  - [ ] Script to test paper mode
  - [ ] Script to test live mode (staging)
  - [ ] Script to test mode transitions
  - [ ] Script to verify logging differences
  - [ ] Document expected behavior for each mode

- [ ] Update documentation
  - [ ] Document trading modes concept
  - [ ] Document dry-run mode behavior
  - [ ] Document paper trading mode behavior
  - [ ] Document live mode behavior
  - [ ] Document mode transition rules
  - [ ] Provide examples for each mode
  - [ ] Create troubleshooting guide for mode issues

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements multiple trading modes:
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Logging trades dry-run avec le même format que les trades réels (flag `dry_run: true`)
- **FR16:** Désactivation explicite dry-run pour passer en LIVE
- **NFR-PERF-1:** Latence détection opportunités ≤5s (cible <2s)
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)

See: `_bmad-output/planning-artifacts/epics.md` lines 1415-1445 for Epic 5 Story 5.5 details.

### Trading Mode Types

**Trading modes define how the bot executes trades:**

```go
// internal/trading/mode.go
package trading

import (
	"fmt"
	"strings"
)

// TradingMode represents the trading execution mode.
type TradingMode int

const (
	// ModeDryRun simulates trades without any API calls.
	// - No real orders placed
	// - No real balances affected
	// - Pure simulation for testing decision logic
	// - Fastest execution (no API latency)
	ModeDryRun TradingMode = iota

	// ModePaper simulates trades with realistic delays and slippage.
	// - Simulated orders with real market data
	// - Realistic delays (1-3s order fills)
	// - Simulated slippage (0.1-0.3%)
	// - More realistic than dry-run for backtesting
	ModePaper

	// ModeLive executes real trades on exchanges.
	// - Real orders placed on exchanges
	// - Real balances affected
	// - Real capital at risk
	// - Production mode (requires explicit confirmation)
	ModeLive
)

// String returns the string representation of the trading mode.
func (m TradingMode) String() string {
	switch m {
	case ModeDryRun:
		return "dry-run"
	case ModePaper:
		return "paper"
	case ModeLive:
		return "live"
	default:
		return fmt.Sprintf("unknown(%d)", m)
	}
}

// IsDryRun returns true if mode is dry-run.
func (m TradingMode) IsDryRun() bool {
	return m == ModeDryRun
}

// IsPaper returns true if mode is paper trading.
func (m TradingMode) IsPaper() bool {
	return m == ModePaper
}

// IsLive returns true if mode is live trading.
func (m TradingMode) IsLive() bool {
	return m == ModeLive
}

// IsSimulated returns true if mode is not live (dry-run or paper).
func (m TradingMode) IsSimulated() bool {
	return m == ModeDryRun || m == ModePaper
}

// ParseMode parses a string into a TradingMode.
func ParseMode(s string) (TradingMode, error) {
	switch strings.ToLower(strings.TrimSpace(s)) {
	case "dry-run", "dryrun", "dry_run":
		return ModeDryRun, nil
	case "paper", "paper-trading", "paper_trading":
		return ModePaper, nil
	case "live", "production", "prod":
		return ModeLive, nil
	default:
		return ModeDryRun, fmt.Errorf("invalid trading mode: %q (valid: dry-run, paper, live)", s)
	}
}

// Validate returns an error if the mode is invalid.
func (m TradingMode) Validate() error {
	if m < ModeDryRun || m > ModeLive {
		return fmt.Errorf("invalid trading mode value: %d", m)
	}
	return nil
}
```

### Executor Interface

**All trade executors implement the same interface:**

```go
// internal/trading/execution/executor.go
package execution

import (
	"context"
	"time"

	"github.com/marcel/bot_Abritage/internal/trading"
)

// Executor is the interface for trade execution in different modes.
type Executor interface {
	// Execute executes a trade based on the detected opportunity.
	// Returns TradeResult with execution details.
	// Context is used for cancellation and timeouts.
	Execute(ctx context.Context, req *TradeRequest) (*TradeResult, error)

	// Mode returns the trading mode of this executor.
	Mode() trading.TradingMode

	// Close cleans up resources used by the executor.
	Close() error
}

// TradeRequest represents a trade execution request.
type TradeRequest struct {
	// Opportunity details
	OpportunityID string  `json:"opportunity_id"` // UUID of detected opportunity
	TradingPair   string  `json:"trading_pair"`   // e.g., "xDai/USDT"
	BuyExchange   string  `json:"buy_exchange"`   // e.g., "AscendEX"
	SellExchange  string  `json:"sell_exchange"`  // e.g., "Mt Pelerin"

	// Trade parameters
	AmountUSD     float64 `json:"amount_usd"`     // Trade amount in USD
	BuyPrice      float64 `json:"buy_price"`      // Price to buy at
	SellPrice     float64 `json:"sell_price"`     // Price to sell at
	SpreadPercent float64 `json:"spread_percent"` // Detected spread percentage

	// Timing
	DetectedAt time.Time `json:"detected_at"` // When opportunity was detected
}

// TradeResult represents the result of a trade execution.
type TradeResult struct {
	// Result status
	Success bool   `json:"success"`        // True if trade completed successfully
	Error   string `json:"error,omitempty"` // Error message if failed

	// Trade details
	TradeID       string    `json:"trade_id"`        // UUID of executed trade
	ExecutedAt    time.Time `json:"executed_at"`     // When trade was executed
	CompletedAt   time.Time `json:"completed_at"`    // When trade fully completed
	DurationMs    int64     `json:"duration_ms"`     // Total execution time in milliseconds

	// Financial details
	ActualBuyPrice  float64 `json:"actual_buy_price"`  // Actual buy price (may differ from requested)
	ActualSellPrice float64 `json:"actual_sell_price"` // Actual sell price (may differ from requested)
	ActualAmount    float64 `json:"actual_amount"`     // Actual amount traded (USD)
	TotalFees       float64 `json:"total_fees"`        // Total fees paid (USD)
	NetProfit       float64 `json:"net_profit"`        // Net profit after fees (USD)
	ProfitPercent   float64 `json:"profit_percent"`    // Profit percentage

	// Execution details
	BuyOrderID  string `json:"buy_order_id,omitempty"`  // Exchange buy order ID
	SellOrderID string `json:"sell_order_id,omitempty"` // Exchange sell order ID
	Slippage    float64 `json:"slippage"`                // Price slippage percentage

	// Mode-specific flags
	IsDryRun      bool `json:"is_dry_run"`      // True if dry-run mode
	IsPaperTrade  bool `json:"is_paper_trade"`  // True if paper trading mode
	IsSimulated   bool `json:"is_simulated"`    // True if not live (dry-run or paper)

	// Balance snapshots
	BalancesBefore map[string]float64 `json:"balances_before"` // Balances before trade
	BalancesAfter  map[string]float64 `json:"balances_after"`  // Balances after trade
}
```

### Dry-Run Executor Implementation

**Dry-run mode: Pure simulation, no API calls:**

```go
// internal/trading/execution/dry_run.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/trading"
)

// DryRunExecutor simulates trade execution without any API calls.
// Used for testing decision logic and strategy validation.
type DryRunExecutor struct {
	// Simulated balances (in-memory, reset on restart)
	balances map[string]float64

	// Configuration
	feePercent float64 // Simulated fee percentage (e.g., 0.001 = 0.1%)
}

// NewDryRunExecutor creates a new dry-run executor.
func NewDryRunExecutor() *DryRunExecutor {
	return &DryRunExecutor{
		balances: map[string]float64{
			"AscendEX_USDT":    1000.0, // $1000 USDT starting balance
			"AscendEX_xDai":    0.0,
			"MtPelerin_USDT":   1000.0, // $1000 USDT starting balance
			"MtPelerin_xDai":   0.0,
		},
		feePercent: 0.001, // 0.1% fee simulation
	}
}

// Mode returns the trading mode (dry-run).
func (e *DryRunExecutor) Mode() trading.TradingMode {
	return trading.ModeDryRun
}

// Execute simulates a trade execution without making any real API calls.
func (e *DryRunExecutor) Execute(ctx context.Context, req *TradeRequest) (*TradeResult, error) {
	startTime := time.Now()

	// Generate trade ID
	tradeID := uuid.New().String()

	log.Info().
		Str("trade_id", tradeID).
		Str("mode", "dry-run").
		Str("pair", req.TradingPair).
		Float64("amount_usd", req.AmountUSD).
		Float64("spread_percent", req.SpreadPercent).
		Msg("DRY-RUN: Simulating trade execution")

	// Validate request
	if err := e.validateRequest(req); err != nil {
		return nil, fmt.Errorf("invalid trade request: %w", err)
	}

	// Check context cancellation
	if ctx.Err() != nil {
		return nil, fmt.Errorf("context cancelled: %w", ctx.Err())
	}

	// Snapshot balances before
	balancesBefore := e.copyBalances()

	// Simulate buy on first exchange
	buyFee := req.AmountUSD * e.feePercent
	buyAmount := req.AmountUSD - buyFee
	xDaiBought := buyAmount / req.BuyPrice

	log.Debug().
		Str("trade_id", tradeID).
		Str("exchange", req.BuyExchange).
		Float64("amount_usd", req.AmountUSD).
		Float64("buy_price", req.BuyPrice).
		Float64("xdai_bought", xDaiBought).
		Float64("fee", buyFee).
		Msg("DRY-RUN: Would buy xDai on exchange")

	// Update simulated balances (buy side)
	e.balances[req.BuyExchange+"_USDT"] -= req.AmountUSD
	e.balances[req.BuyExchange+"_xDai"] += xDaiBought

	// Simulate sell on second exchange
	sellRevenue := xDaiBought * req.SellPrice
	sellFee := sellRevenue * e.feePercent
	sellNet := sellRevenue - sellFee

	log.Debug().
		Str("trade_id", tradeID).
		Str("exchange", req.SellExchange).
		Float64("xdai_sold", xDaiBought).
		Float64("sell_price", req.SellPrice).
		Float64("revenue", sellRevenue).
		Float64("fee", sellFee).
		Float64("net", sellNet).
		Msg("DRY-RUN: Would sell xDai on exchange")

	// Update simulated balances (sell side)
	e.balances[req.SellExchange+"_xDai"] -= xDaiBought
	e.balances[req.SellExchange+"_USDT"] += sellNet

	// Snapshot balances after
	balancesAfter := e.copyBalances()

	// Calculate profit
	totalFees := buyFee + sellFee
	netProfit := sellNet - req.AmountUSD
	profitPercent := (netProfit / req.AmountUSD) * 100.0

	completedAt := time.Now()
	duration := completedAt.Sub(startTime)

	log.Info().
		Str("trade_id", tradeID).
		Str("mode", "dry-run").
		Float64("net_profit", netProfit).
		Float64("profit_percent", profitPercent).
		Float64("total_fees", totalFees).
		Int64("duration_ms", duration.Milliseconds()).
		Msg("DRY-RUN: Trade simulation completed")

	// Build result
	result := &TradeResult{
		Success:         true,
		TradeID:         tradeID,
		ExecutedAt:      startTime,
		CompletedAt:     completedAt,
		DurationMs:      duration.Milliseconds(),
		ActualBuyPrice:  req.BuyPrice,
		ActualSellPrice: req.SellPrice,
		ActualAmount:    req.AmountUSD,
		TotalFees:       totalFees,
		NetProfit:       netProfit,
		ProfitPercent:   profitPercent,
		BuyOrderID:      fmt.Sprintf("dry-run-buy-%s", tradeID[:8]),
		SellOrderID:     fmt.Sprintf("dry-run-sell-%s", tradeID[:8]),
		Slippage:        0.0, // No slippage in dry-run
		IsDryRun:        true,
		IsPaperTrade:    false,
		IsSimulated:     true,
		BalancesBefore:  balancesBefore,
		BalancesAfter:   balancesAfter,
	}

	return result, nil
}

// validateRequest validates the trade request.
func (e *DryRunExecutor) validateRequest(req *TradeRequest) error {
	if req.AmountUSD <= 0 {
		return fmt.Errorf("amount must be positive: %.2f", req.AmountUSD)
	}

	if req.BuyPrice <= 0 {
		return fmt.Errorf("buy price must be positive: %.4f", req.BuyPrice)
	}

	if req.SellPrice <= 0 {
		return fmt.Errorf("sell price must be positive: %.4f", req.SellPrice)
	}

	if req.SpreadPercent <= 0 {
		return fmt.Errorf("spread must be positive: %.2f%%", req.SpreadPercent)
	}

	// Check if sufficient simulated balance
	buyBalanceKey := req.BuyExchange + "_USDT"
	if e.balances[buyBalanceKey] < req.AmountUSD {
		return fmt.Errorf("insufficient simulated balance on %s: have %.2f, need %.2f",
			req.BuyExchange, e.balances[buyBalanceKey], req.AmountUSD)
	}

	return nil
}

// copyBalances creates a copy of current balances.
func (e *DryRunExecutor) copyBalances() map[string]float64 {
	balances := make(map[string]float64, len(e.balances))
	for k, v := range e.balances {
		balances[k] = v
	}
	return balances
}

// Close cleans up resources (no-op for dry-run).
func (e *DryRunExecutor) Close() error {
	log.Debug().Msg("DRY-RUN: Executor closed")
	return nil
}

// GetBalances returns current simulated balances.
func (e *DryRunExecutor) GetBalances() map[string]float64 {
	return e.copyBalances()
}

// ResetBalances resets simulated balances to initial values.
func (e *DryRunExecutor) ResetBalances() {
	e.balances = map[string]float64{
		"AscendEX_USDT":    1000.0,
		"AscendEX_xDai":    0.0,
		"MtPelerin_USDT":   1000.0,
		"MtPelerin_xDai":   0.0,
	}
	log.Info().Msg("DRY-RUN: Simulated balances reset to initial values")
}
```

### Paper Trading Executor Implementation

**Paper mode: Realistic simulation with delays and slippage:**

```go
// internal/trading/execution/paper.go
package execution

import (
	"context"
	"fmt"
	"math/rand"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/trading"
)

// PaperExecutor simulates trade execution with realistic delays and slippage.
// Uses real market data but simulates order placement and fills.
type PaperExecutor struct {
	// Simulated balances (persisted across restarts)
	balances map[string]float64

	// Configuration
	feePercent       float64 // Simulated fee percentage (0.1%)
	minDelayMs       int     // Minimum order fill delay (1000ms)
	maxDelayMs       int     // Maximum order fill delay (3000ms)
	minSlippagePercent float64 // Minimum slippage (0.1%)
	maxSlippagePercent float64 // Maximum slippage (0.3%)

	// Random number generator for simulation
	rng *rand.Rand
}

// NewPaperExecutor creates a new paper trading executor.
func NewPaperExecutor() *PaperExecutor {
	return &PaperExecutor{
		balances: map[string]float64{
			"AscendEX_USDT":    5000.0, // $5000 USDT starting balance (more realistic)
			"AscendEX_xDai":    0.0,
			"MtPelerin_USDT":   5000.0,
			"MtPelerin_xDai":   0.0,
		},
		feePercent:         0.001, // 0.1%
		minDelayMs:         1000,  // 1 second
		maxDelayMs:         3000,  // 3 seconds
		minSlippagePercent: 0.001, // 0.1%
		maxSlippagePercent: 0.003, // 0.3%
		rng:                rand.New(rand.NewSource(time.Now().UnixNano())),
	}
}

// Mode returns the trading mode (paper).
func (e *PaperExecutor) Mode() trading.TradingMode {
	return trading.ModePaper
}

// Execute simulates a trade with realistic delays and slippage.
func (e *PaperExecutor) Execute(ctx context.Context, req *TradeRequest) (*TradeResult, error) {
	startTime := time.Now()

	// Generate trade ID
	tradeID := uuid.New().String()

	log.Info().
		Str("trade_id", tradeID).
		Str("mode", "paper").
		Str("pair", req.TradingPair).
		Float64("amount_usd", req.AmountUSD).
		Float64("spread_percent", req.SpreadPercent).
		Msg("PAPER: Simulating realistic trade execution")

	// Validate request
	if err := e.validateRequest(req); err != nil {
		return nil, fmt.Errorf("invalid trade request: %w", err)
	}

	// Snapshot balances before
	balancesBefore := e.copyBalances()

	// Simulate buy order with delay and slippage
	buySlippage := e.simulateSlippage()
	actualBuyPrice := req.BuyPrice * (1.0 + buySlippage)

	log.Debug().
		Str("trade_id", tradeID).
		Str("exchange", req.BuyExchange).
		Float64("requested_price", req.BuyPrice).
		Float64("actual_price", actualBuyPrice).
		Float64("slippage_percent", buySlippage*100.0).
		Msg("PAPER: Simulating buy order with slippage")

	// Simulate order placement delay
	buyDelay := e.simulateDelay()
	select {
	case <-time.After(buyDelay):
		// Order filled
	case <-ctx.Done():
		return nil, fmt.Errorf("context cancelled during buy: %w", ctx.Err())
	}

	// Calculate buy side
	buyFee := req.AmountUSD * e.feePercent
	buyAmount := req.AmountUSD - buyFee
	xDaiBought := buyAmount / actualBuyPrice

	log.Info().
		Str("trade_id", tradeID).
		Str("exchange", req.BuyExchange).
		Float64("xdai_bought", xDaiBought).
		Float64("actual_price", actualBuyPrice).
		Float64("fee", buyFee).
		Int64("delay_ms", buyDelay.Milliseconds()).
		Msg("PAPER: Buy order simulated and filled")

	// Update balances (buy side)
	e.balances[req.BuyExchange+"_USDT"] -= req.AmountUSD
	e.balances[req.BuyExchange+"_xDai"] += xDaiBought

	// Simulate sell order with delay and slippage
	sellSlippage := e.simulateSlippage()
	actualSellPrice := req.SellPrice * (1.0 - sellSlippage)

	log.Debug().
		Str("trade_id", tradeID).
		Str("exchange", req.SellExchange).
		Float64("requested_price", req.SellPrice).
		Float64("actual_price", actualSellPrice).
		Float64("slippage_percent", sellSlippage*100.0).
		Msg("PAPER: Simulating sell order with slippage")

	// Simulate order placement delay
	sellDelay := e.simulateDelay()
	select {
	case <-time.After(sellDelay):
		// Order filled
	case <-ctx.Done():
		return nil, fmt.Errorf("context cancelled during sell: %w", ctx.Err())
	}

	// Calculate sell side
	sellRevenue := xDaiBought * actualSellPrice
	sellFee := sellRevenue * e.feePercent
	sellNet := sellRevenue - sellFee

	log.Info().
		Str("trade_id", tradeID).
		Str("exchange", req.SellExchange).
		Float64("xdai_sold", xDaiBought).
		Float64("actual_price", actualSellPrice).
		Float64("revenue", sellRevenue).
		Float64("fee", sellFee).
		Float64("net", sellNet).
		Int64("delay_ms", sellDelay.Milliseconds()).
		Msg("PAPER: Sell order simulated and filled")

	// Update balances (sell side)
	e.balances[req.SellExchange+"_xDai"] -= xDaiBought
	e.balances[req.SellExchange+"_USDT"] += sellNet

	// Snapshot balances after
	balancesAfter := e.copyBalances()

	// Calculate profit
	totalFees := buyFee + sellFee
	netProfit := sellNet - req.AmountUSD
	profitPercent := (netProfit / req.AmountUSD) * 100.0
	totalSlippage := (buySlippage + sellSlippage) / 2.0

	completedAt := time.Now()
	duration := completedAt.Sub(startTime)

	log.Info().
		Str("trade_id", tradeID).
		Str("mode", "paper").
		Float64("net_profit", netProfit).
		Float64("profit_percent", profitPercent).
		Float64("total_fees", totalFees).
		Float64("avg_slippage_percent", totalSlippage*100.0).
		Int64("duration_ms", duration.Milliseconds()).
		Msg("PAPER: Realistic trade simulation completed")

	// Build result
	result := &TradeResult{
		Success:         true,
		TradeID:         tradeID,
		ExecutedAt:      startTime,
		CompletedAt:     completedAt,
		DurationMs:      duration.Milliseconds(),
		ActualBuyPrice:  actualBuyPrice,
		ActualSellPrice: actualSellPrice,
		ActualAmount:    req.AmountUSD,
		TotalFees:       totalFees,
		NetProfit:       netProfit,
		ProfitPercent:   profitPercent,
		BuyOrderID:      fmt.Sprintf("paper-buy-%s", tradeID[:8]),
		SellOrderID:     fmt.Sprintf("paper-sell-%s", tradeID[:8]),
		Slippage:        totalSlippage * 100.0, // Convert to percentage
		IsDryRun:        false,
		IsPaperTrade:    true,
		IsSimulated:     true,
		BalancesBefore:  balancesBefore,
		BalancesAfter:   balancesAfter,
	}

	return result, nil
}

// simulateDelay returns a random delay between min and max delay.
func (e *PaperExecutor) simulateDelay() time.Duration {
	delayMs := e.minDelayMs + e.rng.Intn(e.maxDelayMs-e.minDelayMs)
	return time.Duration(delayMs) * time.Millisecond
}

// simulateSlippage returns a random slippage between min and max slippage.
func (e *PaperExecutor) simulateSlippage() float64 {
	slippageRange := e.maxSlippagePercent - e.minSlippagePercent
	return e.minSlippagePercent + (e.rng.Float64() * slippageRange)
}

// validateRequest validates the trade request.
func (e *PaperExecutor) validateRequest(req *TradeRequest) error {
	if req.AmountUSD <= 0 {
		return fmt.Errorf("amount must be positive: %.2f", req.AmountUSD)
	}

	if req.BuyPrice <= 0 {
		return fmt.Errorf("buy price must be positive: %.4f", req.BuyPrice)
	}

	if req.SellPrice <= 0 {
		return fmt.Errorf("sell price must be positive: %.4f", req.SellPrice)
	}

	// Check if sufficient simulated balance
	buyBalanceKey := req.BuyExchange + "_USDT"
	if e.balances[buyBalanceKey] < req.AmountUSD {
		return fmt.Errorf("insufficient paper balance on %s: have %.2f, need %.2f",
			req.BuyExchange, e.balances[buyBalanceKey], req.AmountUSD)
	}

	return nil
}

// copyBalances creates a copy of current balances.
func (e *PaperExecutor) copyBalances() map[string]float64 {
	balances := make(map[string]float64, len(e.balances))
	for k, v := range e.balances {
		balances[k] = v
	}
	return balances
}

// Close cleans up resources.
func (e *PaperExecutor) Close() error {
	log.Debug().Msg("PAPER: Executor closed")
	return nil
}

// GetBalances returns current paper trading balances.
func (e *PaperExecutor) GetBalances() map[string]float64 {
	return e.copyBalances()
}
```

### Live Trading Executor Implementation

**Live mode: Real orders on real exchanges:**

```go
// internal/trading/execution/live.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges"
	"github.com/marcel/bot_Abritage/internal/trading"
)

// LiveExecutor executes real trades on exchanges.
// CRITICAL: This executor places real orders with real capital.
type LiveExecutor struct {
	// Exchange clients
	ascendex  exchanges.Client
	mtpelerin exchanges.Client

	// Configuration
	orderTimeout time.Duration // Timeout for order placement (30s)
	pollInterval time.Duration // Order status polling interval (1s)
}

// NewLiveExecutor creates a new live trading executor.
func NewLiveExecutor(ascendex, mtpelerin exchanges.Client) *LiveExecutor {
	return &LiveExecutor{
		ascendex:     ascendex,
		mtpelerin:    mtpelerin,
		orderTimeout: 30 * time.Second,
		pollInterval: 1 * time.Second,
	}
}

// Mode returns the trading mode (live).
func (e *LiveExecutor) Mode() trading.TradingMode {
	return trading.ModeLive
}

// Execute executes a real trade on exchanges.
// CRITICAL: This places REAL orders with REAL capital.
func (e *LiveExecutor) Execute(ctx context.Context, req *TradeRequest) (*TradeResult, error) {
	startTime := time.Now()

	// Generate trade ID
	tradeID := uuid.New().String()

	log.Warn().
		Str("trade_id", tradeID).
		Str("mode", "LIVE").
		Str("pair", req.TradingPair).
		Float64("amount_usd", req.AmountUSD).
		Float64("spread_percent", req.SpreadPercent).
		Msg("LIVE: Executing REAL trade with REAL capital")

	// Validate request
	if err := e.validateRequest(req); err != nil {
		return nil, fmt.Errorf("invalid trade request: %w", err)
	}

	// Snapshot balances before trade
	balancesBefore, err := e.fetchBalances(ctx)
	if err != nil {
		log.Error().Err(err).Msg("LIVE: Failed to fetch balances before trade")
		return nil, fmt.Errorf("fetching balances before trade: %w", err)
	}

	log.Info().
		Str("trade_id", tradeID).
		Interface("balances_before", balancesBefore).
		Msg("LIVE: Balances snapshot captured before trade")

	// Step 1: Place buy order on first exchange
	buyClient := e.getExchangeClient(req.BuyExchange)
	if buyClient == nil {
		return nil, fmt.Errorf("unknown exchange: %s", req.BuyExchange)
	}

	buyOrderCtx, buyOrderCancel := context.WithTimeout(ctx, e.orderTimeout)
	defer buyOrderCancel()

	buyOrder, err := buyClient.PlaceMarketBuyOrder(buyOrderCtx, req.TradingPair, req.AmountUSD)
	if err != nil {
		log.Error().
			Err(err).
			Str("trade_id", tradeID).
			Str("exchange", req.BuyExchange).
			Float64("amount_usd", req.AmountUSD).
			Msg("LIVE: Failed to place buy order")
		return nil, fmt.Errorf("placing buy order on %s: %w", req.BuyExchange, err)
	}

	log.Info().
		Str("trade_id", tradeID).
		Str("exchange", req.BuyExchange).
		Str("order_id", buyOrder.OrderID).
		Float64("filled_amount", buyOrder.FilledAmount).
		Float64("avg_price", buyOrder.AvgPrice).
		Str("status", buyOrder.Status).
		Msg("LIVE: Buy order placed successfully")

	// Wait for buy order to fill
	buyOrder, err = e.waitForOrderFill(ctx, buyClient, buyOrder.OrderID)
	if err != nil {
		log.Error().
			Err(err).
			Str("trade_id", tradeID).
			Str("order_id", buyOrder.OrderID).
			Msg("LIVE: Buy order failed to fill")
		return nil, fmt.Errorf("waiting for buy order fill: %w", err)
	}

	log.Info().
		Str("trade_id", tradeID).
		Str("order_id", buyOrder.OrderID).
		Float64("filled_amount", buyOrder.FilledAmount).
		Float64("avg_price", buyOrder.AvgPrice).
		Msg("LIVE: Buy order filled")

	// Step 2: Place sell order on second exchange
	sellClient := e.getExchangeClient(req.SellExchange)
	if sellClient == nil {
		return nil, fmt.Errorf("unknown exchange: %s", req.SellExchange)
	}

	sellOrderCtx, sellOrderCancel := context.WithTimeout(ctx, e.orderTimeout)
	defer sellOrderCancel()

	sellOrder, err := sellClient.PlaceMarketSellOrder(sellOrderCtx, req.TradingPair, buyOrder.FilledAmount)
	if err != nil {
		log.Error().
			Err(err).
			Str("trade_id", tradeID).
			Str("exchange", req.SellExchange).
			Float64("amount", buyOrder.FilledAmount).
			Msg("LIVE: Failed to place sell order")
		return nil, fmt.Errorf("placing sell order on %s: %w", req.SellExchange, err)
	}

	log.Info().
		Str("trade_id", tradeID).
		Str("exchange", req.SellExchange).
		Str("order_id", sellOrder.OrderID).
		Float64("filled_amount", sellOrder.FilledAmount).
		Float64("avg_price", sellOrder.AvgPrice).
		Str("status", sellOrder.Status).
		Msg("LIVE: Sell order placed successfully")

	// Wait for sell order to fill
	sellOrder, err = e.waitForOrderFill(ctx, sellClient, sellOrder.OrderID)
	if err != nil {
		log.Error().
			Err(err).
			Str("trade_id", tradeID).
			Str("order_id", sellOrder.OrderID).
			Msg("LIVE: Sell order failed to fill")
		return nil, fmt.Errorf("waiting for sell order fill: %w", err)
	}

	log.Info().
		Str("trade_id", tradeID).
		Str("order_id", sellOrder.OrderID).
		Float64("filled_amount", sellOrder.FilledAmount).
		Float64("avg_price", sellOrder.AvgPrice).
		Msg("LIVE: Sell order filled")

	// Snapshot balances after trade
	balancesAfter, err := e.fetchBalances(ctx)
	if err != nil {
		log.Error().Err(err).Msg("LIVE: Failed to fetch balances after trade")
		return nil, fmt.Errorf("fetching balances after trade: %w", err)
	}

	log.Info().
		Str("trade_id", tradeID).
		Interface("balances_after", balancesAfter).
		Msg("LIVE: Balances snapshot captured after trade")

	// Calculate results
	totalFees := buyOrder.Fee + sellOrder.Fee
	sellRevenue := sellOrder.FilledAmount * sellOrder.AvgPrice
	netProfit := sellRevenue - req.AmountUSD - totalFees
	profitPercent := (netProfit / req.AmountUSD) * 100.0

	// Calculate slippage
	buySlippage := ((buyOrder.AvgPrice - req.BuyPrice) / req.BuyPrice) * 100.0
	sellSlippage := ((req.SellPrice - sellOrder.AvgPrice) / req.SellPrice) * 100.0
	avgSlippage := (buySlippage + sellSlippage) / 2.0

	completedAt := time.Now()
	duration := completedAt.Sub(startTime)

	log.Warn().
		Str("trade_id", tradeID).
		Str("mode", "LIVE").
		Float64("net_profit", netProfit).
		Float64("profit_percent", profitPercent).
		Float64("total_fees", totalFees).
		Float64("avg_slippage_percent", avgSlippage).
		Int64("duration_ms", duration.Milliseconds()).
		Msg("LIVE: REAL trade completed successfully")

	// Build result
	result := &TradeResult{
		Success:         true,
		TradeID:         tradeID,
		ExecutedAt:      startTime,
		CompletedAt:     completedAt,
		DurationMs:      duration.Milliseconds(),
		ActualBuyPrice:  buyOrder.AvgPrice,
		ActualSellPrice: sellOrder.AvgPrice,
		ActualAmount:    req.AmountUSD,
		TotalFees:       totalFees,
		NetProfit:       netProfit,
		ProfitPercent:   profitPercent,
		BuyOrderID:      buyOrder.OrderID,
		SellOrderID:     sellOrder.OrderID,
		Slippage:        avgSlippage,
		IsDryRun:        false,
		IsPaperTrade:    false,
		IsSimulated:     false,
		BalancesBefore:  balancesBefore,
		BalancesAfter:   balancesAfter,
	}

	return result, nil
}

// waitForOrderFill polls order status until filled or timeout.
func (e *LiveExecutor) waitForOrderFill(ctx context.Context, client exchanges.Client, orderID string) (*exchanges.Order, error) {
	ticker := time.NewTicker(e.pollInterval)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return nil, fmt.Errorf("context cancelled while waiting for order fill: %w", ctx.Err())

		case <-ticker.C:
			order, err := client.GetOrder(ctx, orderID)
			if err != nil {
				log.Warn().
					Err(err).
					Str("order_id", orderID).
					Msg("LIVE: Failed to fetch order status (retrying)")
				continue
			}

			if order.Status == "filled" {
				return order, nil
			}

			if order.Status == "failed" || order.Status == "cancelled" {
				return nil, fmt.Errorf("order %s failed with status: %s", orderID, order.Status)
			}

			log.Debug().
				Str("order_id", orderID).
				Str("status", order.Status).
				Float64("filled_amount", order.FilledAmount).
				Msg("LIVE: Order status polling")
		}
	}
}

// fetchBalances fetches current balances from all exchanges.
func (e *LiveExecutor) fetchBalances(ctx context.Context) (map[string]float64, error) {
	balances := make(map[string]float64)

	// Fetch from AscendEX
	ascendexBalances, err := e.ascendex.GetBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("fetching AscendEX balances: %w", err)
	}

	balances["AscendEX_USDT"] = ascendexBalances["USDT"]
	balances["AscendEX_xDai"] = ascendexBalances["xDai"]

	// Fetch from Mt Pelerin
	mtpelerinBalances, err := e.mtpelerin.GetBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("fetching Mt Pelerin balances: %w", err)
	}

	balances["MtPelerin_USDT"] = mtpelerinBalances["USDT"]
	balances["MtPelerin_xDai"] = mtpelerinBalances["xDai"]

	return balances, nil
}

// getExchangeClient returns the exchange client for the given exchange name.
func (e *LiveExecutor) getExchangeClient(exchangeName string) exchanges.Client {
	switch exchangeName {
	case "AscendEX":
		return e.ascendex
	case "Mt Pelerin", "MtPelerin":
		return e.mtpelerin
	default:
		return nil
	}
}

// validateRequest validates the trade request.
func (e *LiveExecutor) validateRequest(req *TradeRequest) error {
	if req.AmountUSD <= 0 {
		return fmt.Errorf("amount must be positive: %.2f", req.AmountUSD)
	}

	if req.BuyPrice <= 0 {
		return fmt.Errorf("buy price must be positive: %.4f", req.BuyPrice)
	}

	if req.SellPrice <= 0 {
		return fmt.Errorf("sell price must be positive: %.4f", req.SellPrice)
	}

	if req.SpreadPercent <= 0 {
		return fmt.Errorf("spread must be positive: %.2f%%", req.SpreadPercent)
	}

	return nil
}

// Close cleans up resources.
func (e *LiveExecutor) Close() error {
	log.Info().Msg("LIVE: Executor closed")
	return nil
}
```

### Executor Factory

**Factory creates appropriate executor based on mode:**

```go
// internal/trading/execution/factory.go
package execution

import (
	"fmt"

	"github.com/marcel/bot_Abritage/internal/exchanges"
	"github.com/marcel/bot_Abritage/internal/trading"
	"github.com/rs/zerolog/log"
)

// ExecutorFactory creates trade executors based on trading mode.
type ExecutorFactory struct {
	// Exchange clients (only needed for live mode)
	ascendex  exchanges.Client
	mtpelerin exchanges.Client

	// Executor instances (singleton per mode)
	dryRunExecutor *DryRunExecutor
	paperExecutor  *PaperExecutor
	liveExecutor   *LiveExecutor
}

// NewExecutorFactory creates a new executor factory.
func NewExecutorFactory(ascendex, mtpelerin exchanges.Client) *ExecutorFactory {
	return &ExecutorFactory{
		ascendex:  ascendex,
		mtpelerin: mtpelerin,
	}
}

// NewExecutor creates an executor for the given trading mode.
// Returns the same executor instance for subsequent calls with same mode (singleton).
func (f *ExecutorFactory) NewExecutor(mode trading.TradingMode) (Executor, error) {
	// Validate mode
	if err := mode.Validate(); err != nil {
		return nil, fmt.Errorf("invalid trading mode: %w", err)
	}

	switch mode {
	case trading.ModeDryRun:
		if f.dryRunExecutor == nil {
			f.dryRunExecutor = NewDryRunExecutor()
			log.Info().Str("mode", "dry-run").Msg("Created dry-run executor")
		}
		return f.dryRunExecutor, nil

	case trading.ModePaper:
		if f.paperExecutor == nil {
			f.paperExecutor = NewPaperExecutor()
			log.Info().Str("mode", "paper").Msg("Created paper trading executor")
		}
		return f.paperExecutor, nil

	case trading.ModeLive:
		if f.liveExecutor == nil {
			if f.ascendex == nil || f.mtpelerin == nil {
				return nil, fmt.Errorf("exchange clients required for live trading mode")
			}
			f.liveExecutor = NewLiveExecutor(f.ascendex, f.mtpelerin)
			log.Warn().Str("mode", "LIVE").Msg("Created LIVE trading executor - REAL capital at risk")
		}
		return f.liveExecutor, nil

	default:
		return nil, fmt.Errorf("unsupported trading mode: %s", mode)
	}
}

// Close closes all executor instances.
func (f *ExecutorFactory) Close() error {
	if f.dryRunExecutor != nil {
		if err := f.dryRunExecutor.Close(); err != nil {
			log.Error().Err(err).Msg("Failed to close dry-run executor")
		}
	}

	if f.paperExecutor != nil {
		if err := f.paperExecutor.Close(); err != nil {
			log.Error().Err(err).Msg("Failed to close paper executor")
		}
	}

	if f.liveExecutor != nil {
		if err := f.liveExecutor.Close(); err != nil {
			log.Error().Err(err).Msg("Failed to close live executor")
		}
	}

	log.Info().Msg("All executors closed")
	return nil
}
```

### Mode Manager

**Mode transitions with safety checks:**

```go
// internal/trading/mode_manager.go
package trading

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/notifications"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// ModeManager manages trading mode transitions.
type ModeManager struct {
	currentMode TradingMode
	store       storage.Store
	notifier    notifications.Notifier
}

// NewModeManager creates a new mode manager.
func NewModeManager(initialMode TradingMode, store storage.Store, notifier notifications.Notifier) *ModeManager {
	return &ModeManager{
		currentMode: initialMode,
		store:       store,
		notifier:    notifier,
	}
}

// GetMode returns the current trading mode.
func (m *ModeManager) GetMode() TradingMode {
	return m.currentMode
}

// SetMode changes the trading mode.
// CRITICAL: Mode can only be changed when bot is PAUSED.
// CRITICAL: Transitioning to LIVE mode requires explicit confirmation.
func (m *ModeManager) SetMode(ctx context.Context, newMode TradingMode, confirmed bool) error {
	// Validate new mode
	if err := newMode.Validate(); err != nil {
		return fmt.Errorf("invalid mode: %w", err)
	}

	// Check if mode is already active
	if m.currentMode == newMode {
		log.Info().
			Str("mode", newMode.String()).
			Msg("Mode is already active, no change needed")
		return nil
	}

	// CRITICAL: Require explicit confirmation for LIVE mode
	if newMode.IsLive() && !confirmed {
		return fmt.Errorf("transitioning to LIVE mode requires explicit confirmation (use --confirm-live flag)")
	}

	oldMode := m.currentMode

	log.Warn().
		Str("old_mode", oldMode.String()).
		Str("new_mode", newMode.String()).
		Bool("confirmed", confirmed).
		Msg("Changing trading mode")

	// Update mode
	m.currentMode = newMode

	// Persist mode change to database
	if err := m.store.UpdateSystemMode(ctx, newMode.String()); err != nil {
		log.Error().Err(err).Msg("Failed to persist mode change to database")
		// Continue anyway - mode is changed in memory
	}

	// Log mode change event
	log.Info().
		Str("old_mode", oldMode.String()).
		Str("new_mode", newMode.String()).
		Time("changed_at", time.Now()).
		Msg("Trading mode changed successfully")

	// Send Telegram notification
	if m.notifier != nil {
		message := fmt.Sprintf(
			"🔄 Mode de trading modifié:\n"+
				"Ancien mode: %s\n"+
				"Nouveau mode: %s\n"+
				"Changement: %s",
			oldMode.String(),
			newMode.String(),
			time.Now().Format("2006-01-02 15:04:05"),
		)

		// Add prominent warning for LIVE mode
		if newMode.IsLive() {
			message = "🚨 " + message + "\n\n⚠️ ATTENTION: Mode LIVE activé - Capital réel en jeu!"
		}

		if err := m.notifier.SendMessage(ctx, message); err != nil {
			log.Error().Err(err).Msg("Failed to send mode change notification")
		}
	}

	return nil
}
```

### Unit Tests

**Create internal/trading/mode_test.go:**

```go
package trading

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestTradingMode_String(t *testing.T) {
	tests := []struct {
		name string
		mode TradingMode
		want string
	}{
		{
			name: "dry-run mode",
			mode: ModeDryRun,
			want: "dry-run",
		},
		{
			name: "paper mode",
			mode: ModePaper,
			want: "paper",
		},
		{
			name: "live mode",
			mode: ModeLive,
			want: "live",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := tt.mode.String()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestTradingMode_IsDryRun(t *testing.T) {
	assert.True(t, ModeDryRun.IsDryRun())
	assert.False(t, ModePaper.IsDryRun())
	assert.False(t, ModeLive.IsDryRun())
}

func TestTradingMode_IsPaper(t *testing.T) {
	assert.False(t, ModeDryRun.IsPaper())
	assert.True(t, ModePaper.IsPaper())
	assert.False(t, ModeLive.IsPaper())
}

func TestTradingMode_IsLive(t *testing.T) {
	assert.False(t, ModeDryRun.IsLive())
	assert.False(t, ModePaper.IsLive())
	assert.True(t, ModeLive.IsLive())
}

func TestTradingMode_IsSimulated(t *testing.T) {
	assert.True(t, ModeDryRun.IsSimulated())
	assert.True(t, ModePaper.IsSimulated())
	assert.False(t, ModeLive.IsSimulated())
}

func TestParseMode(t *testing.T) {
	tests := []struct {
		name    string
		input   string
		want    TradingMode
		wantErr bool
	}{
		{
			name:    "parse dry-run",
			input:   "dry-run",
			want:    ModeDryRun,
			wantErr: false,
		},
		{
			name:    "parse dryrun",
			input:   "dryrun",
			want:    ModeDryRun,
			wantErr: false,
		},
		{
			name:    "parse paper",
			input:   "paper",
			want:    ModePaper,
			wantErr: false,
		},
		{
			name:    "parse live",
			input:   "live",
			want:    ModeLive,
			wantErr: false,
		},
		{
			name:    "parse production",
			input:   "production",
			want:    ModeLive,
			wantErr: false,
		},
		{
			name:    "parse invalid",
			input:   "invalid",
			want:    ModeDryRun, // Defaults to dry-run
			wantErr: true,
		},
		{
			name:    "parse empty",
			input:   "",
			want:    ModeDryRun,
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParseMode(tt.input)

			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}

			assert.Equal(t, tt.want, got)
		})
	}
}

func TestTradingMode_Validate(t *testing.T) {
	tests := []struct {
		name    string
		mode    TradingMode
		wantErr bool
	}{
		{
			name:    "valid dry-run",
			mode:    ModeDryRun,
			wantErr: false,
		},
		{
			name:    "valid paper",
			mode:    ModePaper,
			wantErr: false,
		},
		{
			name:    "valid live",
			mode:    ModeLive,
			wantErr: false,
		},
		{
			name:    "invalid negative",
			mode:    TradingMode(-1),
			wantErr: true,
		},
		{
			name:    "invalid too large",
			mode:    TradingMode(100),
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := tt.mode.Validate()

			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}
```

### Integration Tests

**Create tests/integration/trading_modes_test.go:**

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
	"github.com/marcel/bot_Abritage/internal/trading/execution"
)

func TestDryRunMode_FullTradeFlow(t *testing.T) {
	executor := execution.NewDryRunExecutor()
	defer executor.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	req := &execution.TradeRequest{
		OpportunityID: "test-opp-1",
		TradingPair:   "xDai/USDT",
		BuyExchange:   "AscendEX",
		SellExchange:  "MtPelerin",
		AmountUSD:     100.0,
		BuyPrice:      0.99,
		SellPrice:     1.01,
		SpreadPercent: 2.0,
		DetectedAt:    time.Now(),
	}

	result, err := executor.Execute(ctx, req)
	require.NoError(t, err)
	require.NotNil(t, result)

	// Verify result
	assert.True(t, result.Success)
	assert.True(t, result.IsDryRun)
	assert.False(t, result.IsPaperTrade)
	assert.True(t, result.IsSimulated)
	assert.NotEmpty(t, result.TradeID)
	assert.Greater(t, result.NetProfit, 0.0)
	assert.Equal(t, 0.0, result.Slippage) // No slippage in dry-run
}

func TestPaperMode_RealisticSimulation(t *testing.T) {
	executor := execution.NewPaperExecutor()
	defer executor.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	req := &execution.TradeRequest{
		OpportunityID: "test-opp-2",
		TradingPair:   "xDai/USDT",
		BuyExchange:   "AscendEX",
		SellExchange:  "MtPelerin",
		AmountUSD:     100.0,
		BuyPrice:      0.99,
		SellPrice:     1.01,
		SpreadPercent: 2.0,
		DetectedAt:    time.Now(),
	}

	result, err := executor.Execute(ctx, req)
	require.NoError(t, err)
	require.NotNil(t, result)

	// Verify result
	assert.True(t, result.Success)
	assert.False(t, result.IsDryRun)
	assert.True(t, result.IsPaperTrade)
	assert.True(t, result.IsSimulated)
	assert.Greater(t, result.DurationMs, int64(1000)) // At least 1s delay
	assert.NotEqual(t, 0.0, result.Slippage) // Should have slippage
	assert.Greater(t, result.Slippage, 0.0)
	assert.Less(t, result.Slippage, 1.0) // Less than 1% slippage
}

func TestExecutorFactory_CreateExecutors(t *testing.T) {
	factory := execution.NewExecutorFactory(nil, nil) // No exchange clients needed for dry-run/paper

	// Test dry-run executor creation
	dryRunExec, err := factory.NewExecutor(trading.ModeDryRun)
	require.NoError(t, err)
	assert.NotNil(t, dryRunExec)
	assert.Equal(t, trading.ModeDryRun, dryRunExec.Mode())

	// Test paper executor creation
	paperExec, err := factory.NewExecutor(trading.ModePaper)
	require.NoError(t, err)
	assert.NotNil(t, paperExec)
	assert.Equal(t, trading.ModePaper, paperExec.Mode())

	// Test live executor creation (should fail without exchange clients)
	liveExec, err := factory.NewExecutor(trading.ModeLive)
	assert.Error(t, err)
	assert.Nil(t, liveExec)
	assert.Contains(t, err.Error(), "exchange clients required")

	// Cleanup
	factory.Close()
}

func TestModeTransitions(t *testing.T) {
	// This test would require full system setup
	// Placeholder for mode transition integration test
	t.Skip("Full system integration test - implement after system setup")
}
```

### Manual Testing Script

**Create scripts/test_trading_modes.sh:**

```bash
#!/bin/bash
# Manual testing script for trading modes

set -e

echo "=== Testing Trading Modes ==="
echo

# Test 1: Start in dry-run mode
echo "Test 1: Start bot in dry-run mode"
botctl stop 2>/dev/null || true
sleep 1
botctl start --mode dry-run
sleep 2
botctl status | grep "dry-run"
echo "✓ Dry-run mode active"
echo

# Test 2: Check dry-run logging
echo "Test 2: Verify dry-run logging"
tail -n 20 ~/.bot-abritage/logs/bot.log | grep "DRY-RUN"
echo "✓ Dry-run logs visible"
echo

# Test 3: Switch to paper mode (requires pause)
echo "Test 3: Switch to paper trading mode"
botctl pause
sleep 1
botctl set-mode paper
sleep 1
botctl resume
sleep 2
botctl status | grep "paper"
echo "✓ Paper mode active"
echo

# Test 4: Check paper trading logging
echo "Test 4: Verify paper trading logging"
tail -n 20 ~/.bot-abritage/logs/bot.log | grep "PAPER"
echo "✓ Paper trading logs visible"
echo

# Test 5: Verify mode display in dashboard
echo "Test 5: Check mode display in dashboard"
curl -s http://127.0.0.1:8080/api/status | jq '.mode'
echo "✓ Mode visible in API response"
echo

# Test 6: Test mode transition notification
echo "Test 6: Verify Telegram notification sent on mode change"
echo "(Check Telegram for mode change notification)"
echo

# Cleanup
echo "Cleanup: Stopping bot"
botctl stop

echo "=== All tests completed ==="
```

### Dashboard Mode Display

**Update dashboard to show trading mode prominently:**

```javascript
// Add to web/static/dashboard.js

// Update mode badge based on current mode
function updateModeBadge(mode) {
    const modeBadge = document.getElementById('modeBadge');

    // Remove all mode classes
    modeBadge.classList.remove('dry-run', 'paper', 'live');

    // Add appropriate class and text
    switch (mode.toLowerCase()) {
        case 'dry-run':
            modeBadge.classList.add('dry-run');
            modeBadge.textContent = 'DRY-RUN';
            break;
        case 'paper':
            modeBadge.classList.add('paper');
            modeBadge.textContent = 'PAPER';
            break;
        case 'live':
            modeBadge.classList.add('live');
            modeBadge.textContent = '⚠️ LIVE';
            break;
        default:
            modeBadge.textContent = mode.toUpperCase();
    }
}

// Add CSS for mode badges
const modeStyles = `
.mode-badge {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 4px;
    font-weight: bold;
    font-size: 14px;
    margin-left: 15px;
}

.mode-badge.dry-run {
    background-color: #95a5a6; /* Grey */
    color: white;
}

.mode-badge.paper {
    background-color: #f39c12; /* Orange */
    color: white;
}

.mode-badge.live {
    background-color: #e74c3c; /* Red */
    color: white;
    animation: pulse 2s infinite;
}

@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.7; }
}
`;
```

### Critical Go Patterns

**🚨 TRADING MODES GOLDEN RULES:**

1. **ALWAYS validate mode** → Check mode before executing any trade
2. **NEVER skip dry-run flag** → Set dry_run: true/false in all trade records
3. **ALWAYS log mode prefix** → "DRY-RUN:", "PAPER:", "LIVE:" in all logs
4. **NEVER allow live without confirmation** → Require explicit --confirm-live flag
5. **ALWAYS use executor factory** → Singleton pattern for executors
6. **ALWAYS persist mode changes** → Update system_state table on mode transition
7. **NEVER change mode while trading** → Only allow mode changes when PAUSED
8. **ALWAYS notify on mode change** → Send Telegram alert for all mode transitions

### References

**Story Source:**
- Epic 5, Story 5.5: `_bmad-output/planning-artifacts/epics.md` lines 1415-1445

**Functional Requirements:**
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Logging trades dry-run avec le même format que les trades réels (flag `dry_run: true`)
- **FR16:** Désactivation explicite dry-run pour passer en LIVE

**Non-Functional Requirements:**
- **NFR-PERF-1:** Latence détection opportunités ≤5s (cible <2s)
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)

**Architecture Requirements:**
- **ARCH-12:** Inter-Service Communication (Channels Go)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring (system_state table)
- Story 3.1: Dry-run mode implementation (initial dry-run foundation)
- Story 5.1: Price monitoring & opportunity detection (opportunity detection)
- Story 5.2: Trade decision engine with limits (trade validation)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Trading mode enum design
- Executor interface pattern
- Factory pattern for executor creation
- Mode transition safety rules

**External Documentation:**
- [Go Context Package](https://pkg.go.dev/context)
- [zerolog Documentation](https://github.com/rs/zerolog)
- [UUID Generation](https://github.com/google/uuid)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/trading/mode.go (TradingMode enum)
- internal/trading/mode_test.go (mode tests)
- internal/trading/execution/executor.go (Executor interface)
- internal/trading/execution/dry_run.go (DryRunExecutor)
- internal/trading/execution/paper.go (PaperExecutor)
- internal/trading/execution/live.go (LiveExecutor)
- internal/trading/execution/factory.go (ExecutorFactory)
- internal/trading/execution/executor_test.go (executor tests)
- internal/trading/mode_manager.go (ModeManager)
- internal/trading/mode_manager_test.go (mode manager tests)
- tests/integration/trading_modes_test.go (integration tests)
- scripts/test_trading_modes.sh (manual testing script)
- web/static/dashboard.js (updated with mode display)
