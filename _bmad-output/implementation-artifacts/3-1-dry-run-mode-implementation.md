# Story 3.1: Dry-Run Mode Implementation

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to run the bot in dry-run simulation mode,
So that I can validate its behavior without executing real trades.

## Acceptance Criteria

**Given** I configure mode: "dry-run" in config.yaml
**When** I start the bot with `botctl start`
**Then** the bot operates in simulation mode without executing real trades

**Given** the bot detects an arbitrage opportunity in dry-run
**When** the decision is made
**Then** the bot logs what it WOULD do but does not execute
**And** the log includes: "DRY-RUN: Would execute trade..."

**Given** the bot is in dry-run mode
**When** I check the dashboard
**Then** a prominent banner displays: "DRY-RUN MODE - No real trades"

**And** All trading logic executes identically to LIVE mode
**And** Balances are simulated and tracked
**And** API calls to exchanges are read-only (no order placement)

## Tasks / Subtasks

- [ ] Design mode configuration (AC: #1)
  - [ ] Define mode enum: dry-run, paper, live
  - [ ] Add mode field to config.yaml with validation
  - [ ] Create ModeConfig struct in internal/config/mode.go
  - [ ] Implement mode validation (reject invalid values)
  - [ ] Add mode override via CLI flag --dry-run
  - [ ] Document mode transitions and restrictions

- [ ] Implement mode state management (AC: #1, #3)
  - [ ] Create internal/control/mode_manager.go
  - [ ] Implement GetCurrentMode() TradingMode
  - [ ] Implement IsDryRun() bool
  - [ ] Implement IsPaper() bool
  - [ ] Implement IsLive() bool
  - [ ] Store mode in system_state table (PostgreSQL)
  - [ ] Log mode on startup

- [ ] Create dry-run trade simulator (AC: #2, #4)
  - [ ] Create internal/execution/simulator.go
  - [ ] Implement SimulateTrade(ctx, trade) (*SimulatedResult, error)
  - [ ] Simulate buy order execution (read-only API)
  - [ ] Simulate sell order execution (read-only API)
  - [ ] Calculate simulated profit (spread - fees)
  - [ ] Track simulated balances in-memory
  - [ ] Generate simulated trade confirmations

- [ ] Implement simulated balance tracking (AC: #4)
  - [ ] Create internal/execution/balance_simulator.go
  - [ ] Track virtual balances per exchange
  - [ ] Initialize from real balances at startup
  - [ ] Update virtual balances after simulated trades
  - [ ] Implement GetSimulatedBalance(exchange, asset) (Decimal, error)
  - [ ] Implement ResetSimulatedBalances()
  - [ ] Persist simulated balance snapshots in trades table

- [ ] Integrate dry-run in decision engine (AC: #2, #4)
  - [ ] Update internal/decision/engine.go
  - [ ] Check mode before approving trade
  - [ ] Skip approval if insufficient simulated balance
  - [ ] Apply same limits validation (max_trades_per_day, etc.)
  - [ ] Log decision rationale with mode context
  - [ ] Pass mode flag to execution service

- [ ] Integrate dry-run in execution service (AC: #2, #6)
  - [ ] Update internal/execution/service.go
  - [ ] Check mode at execution entry point
  - [ ] If dry-run: call SimulateTrade() instead of ExecuteTrade()
  - [ ] If live: call ExecuteTrade() (real API calls)
  - [ ] Log "DRY-RUN: Would execute trade..." with full details
  - [ ] Log "LIVE: Executing trade..." for live mode
  - [ ] Return simulated or real results based on mode

- [ ] Implement read-only API calls in dry-run (AC: #6)
  - [ ] Update internal/exchanges/ascendex/client.go
  - [ ] Add isDryRun parameter to PlaceOrder()
  - [ ] If dry-run: skip order placement API call
  - [ ] If dry-run: return simulated order confirmation
  - [ ] Update internal/exchanges/mtpelerin/client.go (same pattern)
  - [ ] Log all API calls with dry-run flag
  - [ ] Prevent accidental real trades in dry-run mode

- [ ] Create dry-run trade logging (AC: #2)
  - [ ] Update internal/audit/trade_logger.go
  - [ ] Add dry_run boolean field to trade log
  - [ ] Log identical format for dry-run and live trades
  - [ ] Include simulated profit, fees, amounts
  - [ ] Include "DRY-RUN" prefix in message
  - [ ] Store dry-run trades in trades table (SQLite)
  - [ ] Mark trades with dry_run: true flag

- [ ] Implement dashboard dry-run banner (AC: #3)
  - [ ] Update web/static/index.html
  - [ ] Add dry-run banner at top of dashboard
  - [ ] Display: "DRY-RUN MODE - No real trades"
  - [ ] Style with orange background (#f39c12)
  - [ ] Add icon indicator (simulation symbol)
  - [ ] Update status API to include mode field
  - [ ] Auto-hide banner when in live mode

- [ ] Add mode transition safeguards (AC: #1)
  - [ ] Prevent mode change without restart
  - [ ] Display warning when transitioning to live mode
  - [ ] Require 5-second countdown before live mode start
  - [ ] Send Telegram notification on live mode activation
  - [ ] Log mode transitions in incidents table
  - [ ] Require explicit --confirm-live flag for live mode

- [ ] Create dry-run validation tests
  - [ ] Test mode configuration loading
  - [ ] Test mode validation (reject invalid modes)
  - [ ] Test dry-run flag override
  - [ ] Test simulated trade execution
  - [ ] Test simulated balance updates
  - [ ] Test read-only API calls (no order placement)
  - [ ] Test dry-run trade logging
  - [ ] Test dashboard banner display

- [ ] Create integration tests
  - [ ] Test full dry-run workflow (opportunity detection → simulation → logging)
  - [ ] Test mode transitions (dry-run → restart → live)
  - [ ] Test limits validation in dry-run (same as live)
  - [ ] Test simulated balance consistency
  - [ ] Test API call interception (verify no real orders)
  - [ ] Test trade log format (dry_run: true)
  - [ ] Test dashboard mode display

- [ ] Update documentation
  - [ ] Document dry-run mode configuration
  - [ ] Document mode transition procedure
  - [ ] Add dry-run usage examples
  - [ ] Document simulated balance tracking
  - [ ] Create dry-run best practices guide
  - [ ] Add troubleshooting section for mode issues

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements dry-run simulation mode:
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Logging trades dry-run identique LIVE (flag `dry_run: true`)
- **FR16:** Désactivation explicite dry-run pour passer en LIVE
- **Epic 3 Goal:** User peut tester bot sans risquer capital réel

See: `_bmad-output/planning-artifacts/epics.md` lines 946-1033 for Epic 3 complete requirements.

### Mode Configuration Design

**Mode Enum:**

```yaml
# config.yaml
mode: dry-run  # Options: dry-run | paper | live

# Trading limits (same validation for all modes)
max_trades_per_day: 10
max_amount_per_trade_usd: 250
max_total_exposure_usd: 1000
```

**Mode Types:**

```go
// internal/config/mode.go
package config

type TradingMode string

const (
	// ModeDryRun simulates trades without API calls (read-only)
	ModeDryRun TradingMode = "dry-run"

	// ModePaper simulates trades with realistic delays/slippage
	ModePaper TradingMode = "paper"

	// ModeLive executes real trades on exchanges
	ModeLive TradingMode = "live"
)

// ValidModes lists all valid trading modes
var ValidModes = []TradingMode{ModeDryRun, ModePaper, ModeLive}

// ValidateMode checks if mode is valid
func ValidateMode(mode string) error {
	tm := TradingMode(mode)
	for _, valid := range ValidModes {
		if tm == valid {
			return nil
		}
	}
	return fmt.Errorf("invalid mode: %s (must be: dry-run, paper, or live)", mode)
}

// IsDryRun returns true if mode is dry-run
func (m TradingMode) IsDryRun() bool {
	return m == ModeDryRun
}

// IsPaper returns true if mode is paper
func (m TradingMode) IsPaper() bool {
	return m == ModePaper
}

// IsLive returns true if mode is live
func (m TradingMode) IsLive() bool {
	return m == ModeLive
}

// String returns string representation
func (m TradingMode) String() string {
	return string(m)
}
```

**Configuration Struct:**

```go
// internal/config/config.go
package config

import (
	"fmt"
	"os"
	"path/filepath"

	"github.com/spf13/viper"
	"github.com/rs/zerolog/log"
)

type Config struct {
	Mode                  TradingMode `mapstructure:"mode"`
	MaxTradesPerDay       int         `mapstructure:"max_trades_per_day"`
	MaxAmountPerTradeUSD  float64     `mapstructure:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD   float64     `mapstructure:"max_total_exposure_usd"`
	APITimeoutSeconds     int         `mapstructure:"api_timeout_seconds"`
	// ... autres champs
}

// Load loads configuration from YAML file
func Load() (*Config, error) {
	// Set config file path
	configPath, err := GetDefaultConfigPath()
	if err != nil {
		return nil, fmt.Errorf("getting config path: %w", err)
	}

	viper.SetConfigFile(configPath)
	viper.SetConfigType("yaml")

	// Read config file
	if err := viper.ReadInConfig(); err != nil {
		return nil, fmt.Errorf("reading config file: %w", err)
	}

	// Unmarshal into struct
	var cfg Config
	if err := viper.Unmarshal(&cfg); err != nil {
		return nil, fmt.Errorf("unmarshaling config: %w", err)
	}

	// Validate configuration
	if err := cfg.Validate(); err != nil {
		return nil, fmt.Errorf("validating config: %w", err)
	}

	return &cfg, nil
}

// Validate validates configuration values
func (c *Config) Validate() error {
	// Validate mode
	if err := ValidateMode(string(c.Mode)); err != nil {
		return err
	}

	// Validate limits (positive values)
	if c.MaxTradesPerDay <= 0 {
		return fmt.Errorf("max_trades_per_day must be positive: %d", c.MaxTradesPerDay)
	}
	if c.MaxAmountPerTradeUSD <= 0 {
		return fmt.Errorf("max_amount_per_trade_usd must be positive: %.2f", c.MaxAmountPerTradeUSD)
	}
	if c.MaxTotalExposureUSD <= 0 {
		return fmt.Errorf("max_total_exposure_usd must be positive: %.2f", c.MaxTotalExposureUSD)
	}

	// Validate timeout (1-30 seconds)
	if c.APITimeoutSeconds < 1 || c.APITimeoutSeconds > 30 {
		return fmt.Errorf("api_timeout_seconds must be 1-30: %d", c.APITimeoutSeconds)
	}

	return nil
}

// GetDefaultConfigPath returns default config file path
func GetDefaultConfigPath() (string, error) {
	homeDir, err := os.UserHomeDir()
	if err != nil {
		return "", fmt.Errorf("getting home directory: %w", err)
	}

	return filepath.Join(homeDir, ".bot-abritage", "config.yaml"), nil
}

// CreateDefaultConfig creates default configuration file
func CreateDefaultConfig(path string) error {
	defaultConfig := `# bot_Abritage Configuration

# Trading mode: dry-run | paper | live
# dry-run: Simulation complète sans exécution réelle
# paper: Simulation avec délais/slippage réalistes
# live: Exécution réelle des trades
mode: dry-run

# Trading limits
max_trades_per_day: 10
max_amount_per_trade_usd: 250.00
max_total_exposure_usd: 1000.00

# API configuration
api_timeout_seconds: 5

# Route configuration
route: route-1  # xDai/USDT between AscendEX and Mt Pelerin
`

	// Create directory if not exists
	dir := filepath.Dir(path)
	if err := os.MkdirAll(dir, 0700); err != nil {
		return fmt.Errorf("creating config directory: %w", err)
	}

	// Write default config
	if err := os.WriteFile(path, []byte(defaultConfig), 0600); err != nil {
		return fmt.Errorf("writing config file: %w", err)
	}

	return nil
}
```

### Mode Manager Implementation

**Mode State Management:**

```go
// internal/control/mode_manager.go
package control

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

type ModeManager struct {
	mu            sync.RWMutex
	currentMode   config.TradingMode
	stateRepo     storage.Querier
	modeChangedAt time.Time
}

func NewModeManager(mode config.TradingMode, stateRepo storage.Querier) *ModeManager {
	return &ModeManager{
		currentMode:   mode,
		stateRepo:     stateRepo,
		modeChangedAt: time.Now(),
	}
}

// GetCurrentMode returns the current trading mode
func (mm *ModeManager) GetCurrentMode() config.TradingMode {
	mm.mu.RLock()
	defer mm.mu.RUnlock()
	return mm.currentMode
}

// IsDryRun returns true if in dry-run mode
func (mm *ModeManager) IsDryRun() bool {
	return mm.GetCurrentMode().IsDryRun()
}

// IsPaper returns true if in paper mode
func (mm *ModeManager) IsPaper() bool {
	return mm.GetCurrentMode().IsPaper()
}

// IsLive returns true if in live mode
func (mm *ModeManager) IsLive() bool {
	return mm.GetCurrentMode().IsLive()
}

// IsSimulationMode returns true if in dry-run or paper mode
func (mm *ModeManager) IsSimulationMode() bool {
	return mm.IsDryRun() || mm.IsPaper()
}

// GetModeChangedAt returns when mode was last changed
func (mm *ModeManager) GetModeChangedAt() time.Time {
	mm.mu.RLock()
	defer mm.mu.RUnlock()
	return mm.modeChangedAt
}

// UpdateMode updates the current mode (CRITICAL: requires restart in production)
// This method should only be called during initialization, not runtime
func (mm *ModeManager) UpdateMode(ctx context.Context, newMode config.TradingMode) error {
	mm.mu.Lock()
	defer mm.mu.Unlock()

	oldMode := mm.currentMode

	log.Warn().
		Str("old_mode", string(oldMode)).
		Str("new_mode", string(newMode)).
		Msg("CRITICAL: mode change detected (requires restart)")

	// Update in-memory state
	mm.currentMode = newMode
	mm.modeChangedAt = time.Now()

	// Update database
	if err := mm.stateRepo.UpdateSystemState(ctx, storage.UpdateSystemStateParams{
		Mode:          string(newMode),
		LastHeartbeat: time.Now(),
	}); err != nil {
		return fmt.Errorf("updating system state mode: %w", err)
	}

	log.Info().
		Str("mode", string(newMode)).
		Msg("mode updated successfully")

	return nil
}

// LogModeStatus logs current mode to console and logs
func (mm *ModeManager) LogModeStatus() {
	mode := mm.GetCurrentMode()

	log.Info().
		Str("mode", string(mode)).
		Time("mode_changed_at", mm.GetModeChangedAt()).
		Msg("trading mode status")

	// Console output with color/emoji
	switch mode {
	case config.ModeDryRun:
		fmt.Println("🔵 MODE: DRY-RUN (Simulation - No real trades)")
	case config.ModePaper:
		fmt.Println("🟡 MODE: PAPER (Simulation with realistic delays)")
	case config.ModeLive:
		fmt.Println("🔴 MODE: LIVE (Real trading active)")
	}
}
```

### Dry-Run Trade Simulator

**Trade Simulation Implementation:**

```go
// internal/execution/simulator.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/marcel/bot_Abritage/internal/decision"
	"github.com/shopspring/decimal"
	"github.com/rs/zerolog/log"
)

type TradeSimulator struct {
	balanceSimulator *BalanceSimulator
}

type SimulatedResult struct {
	TradeID           string
	BuyOrderID        string
	SellOrderID       string
	BuyAmount         decimal.Decimal
	SellAmount        decimal.Decimal
	BuyPrice          decimal.Decimal
	SellPrice         decimal.Decimal
	Fees              decimal.Decimal
	NetProfit         decimal.Decimal
	SimulatedAt       time.Time
	BalancesBefore    map[string]decimal.Decimal
	BalancesAfter     map[string]decimal.Decimal
}

func NewTradeSimulator(balanceSimulator *BalanceSimulator) *TradeSimulator {
	return &TradeSimulator{
		balanceSimulator: balanceSimulator,
	}
}

// SimulateTrade simulates trade execution without API calls
func (ts *TradeSimulator) SimulateTrade(
	ctx context.Context,
	trade *decision.ApprovedTrade,
) (*SimulatedResult, error) {
	log.Info().
		Str("trade_id", trade.ID).
		Str("pair", trade.Pair).
		Str("amount_usd", trade.AmountUSD.String()).
		Msg("DRY-RUN: Simulating trade execution")

	// Step 1: Snapshot balances before
	balancesBefore, err := ts.balanceSimulator.GetAllBalances()
	if err != nil {
		return nil, fmt.Errorf("getting balances before: %w", err)
	}

	// Step 2: Simulate buy order on AscendEX
	buyOrderID := fmt.Sprintf("sim-buy-%s-%d", trade.ID, time.Now().Unix())
	buyPrice := trade.BuyPrice
	buyAmount := trade.AmountUSD.Div(buyPrice)

	log.Debug().
		Str("order_id", buyOrderID).
		Str("exchange", "AscendEX").
		Str("side", "buy").
		Str("amount", buyAmount.String()).
		Str("price", buyPrice.String()).
		Msg("DRY-RUN: Simulated buy order")

	// Step 3: Simulate sell order on Mt Pelerin
	sellOrderID := fmt.Sprintf("sim-sell-%s-%d", trade.ID, time.Now().Unix())
	sellPrice := trade.SellPrice
	sellAmount := buyAmount // Same amount (minus fees would be more realistic)

	log.Debug().
		Str("order_id", sellOrderID).
		Str("exchange", "MtPelerin").
		Str("side", "sell").
		Str("amount", sellAmount.String()).
		Str("price", sellPrice.String()).
		Msg("DRY-RUN: Simulated sell order")

	// Step 4: Calculate fees (simplified - use exchange fee structures)
	buyFee := buyAmount.Mul(decimal.NewFromFloat(0.001)) // 0.1% AscendEX fee
	sellFee := sellAmount.Mul(decimal.NewFromFloat(0.002)) // 0.2% Mt Pelerin fee
	totalFees := buyFee.Add(sellFee).Mul(buyPrice) // Convert to USD

	// Step 5: Calculate net profit
	grossProfit := sellAmount.Mul(sellPrice).Sub(buyAmount.Mul(buyPrice))
	netProfit := grossProfit.Sub(totalFees)

	log.Info().
		Str("gross_profit", grossProfit.String()).
		Str("fees", totalFees.String()).
		Str("net_profit", netProfit.String()).
		Msg("DRY-RUN: Simulated trade profit calculation")

	// Step 6: Update simulated balances
	if err := ts.balanceSimulator.UpdateAfterTrade(
		"AscendEX",
		"USDT",
		buyAmount.Mul(buyPrice).Neg(), // Spent USDT
	); err != nil {
		return nil, fmt.Errorf("updating AscendEX balance: %w", err)
	}

	if err := ts.balanceSimulator.UpdateAfterTrade(
		"AscendEX",
		"xDai",
		buyAmount.Sub(buyFee), // Received xDai (minus fee)
	); err != nil {
		return nil, fmt.Errorf("updating AscendEX balance: %w", err)
	}

	// Transfer to Mt Pelerin (simulate blockchain transfer)
	if err := ts.balanceSimulator.UpdateAfterTrade(
		"AscendEX",
		"xDai",
		sellAmount.Neg(), // Withdraw from AscendEX
	); err != nil {
		return nil, fmt.Errorf("withdrawing from AscendEX: %w", err)
	}

	if err := ts.balanceSimulator.UpdateAfterTrade(
		"MtPelerin",
		"xDai",
		sellAmount, // Deposit to Mt Pelerin
	); err != nil {
		return nil, fmt.Errorf("depositing to MtPelerin: %w", err)
	}

	// Sell on Mt Pelerin
	if err := ts.balanceSimulator.UpdateAfterTrade(
		"MtPelerin",
		"xDai",
		sellAmount.Neg(), // Sell xDai
	); err != nil {
		return nil, fmt.Errorf("selling on MtPelerin: %w", err)
	}

	if err := ts.balanceSimulator.UpdateAfterTrade(
		"MtPelerin",
		"USDT",
		sellAmount.Mul(sellPrice).Sub(sellFee), // Receive USDT (minus fee)
	); err != nil {
		return nil, fmt.Errorf("updating MtPelerin balance: %w", err)
	}

	// Step 7: Snapshot balances after
	balancesAfter, err := ts.balanceSimulator.GetAllBalances()
	if err != nil {
		return nil, fmt.Errorf("getting balances after: %w", err)
	}

	// Step 8: Create simulated result
	result := &SimulatedResult{
		TradeID:        trade.ID,
		BuyOrderID:     buyOrderID,
		SellOrderID:    sellOrderID,
		BuyAmount:      buyAmount,
		SellAmount:     sellAmount,
		BuyPrice:       buyPrice,
		SellPrice:      sellPrice,
		Fees:           totalFees,
		NetProfit:      netProfit,
		SimulatedAt:    time.Now(),
		BalancesBefore: balancesBefore,
		BalancesAfter:  balancesAfter,
	}

	log.Info().
		Str("trade_id", trade.ID).
		Str("net_profit", netProfit.String()).
		Msg("DRY-RUN: Trade simulation completed successfully")

	return result, nil
}
```

### Simulated Balance Tracking

**Balance Simulator:**

```go
// internal/execution/balance_simulator.go
package execution

import (
	"fmt"
	"sync"

	"github.com/shopspring/decimal"
	"github.com/rs/zerolog/log"
)

type BalanceSimulator struct {
	mu       sync.RWMutex
	balances map[string]map[string]decimal.Decimal // exchange -> asset -> balance
}

func NewBalanceSimulator() *BalanceSimulator {
	return &BalanceSimulator{
		balances: make(map[string]map[string]decimal.Decimal),
	}
}

// InitializeFromReal initializes simulated balances from real exchange balances
func (bs *BalanceSimulator) InitializeFromReal(
	exchange string,
	realBalances map[string]decimal.Decimal,
) error {
	bs.mu.Lock()
	defer bs.mu.Unlock()

	if bs.balances[exchange] == nil {
		bs.balances[exchange] = make(map[string]decimal.Decimal)
	}

	for asset, balance := range realBalances {
		bs.balances[exchange][asset] = balance
	}

	log.Info().
		Str("exchange", exchange).
		Interface("balances", realBalances).
		Msg("initialized simulated balances from real balances")

	return nil
}

// GetBalance returns simulated balance for exchange and asset
func (bs *BalanceSimulator) GetBalance(exchange, asset string) (decimal.Decimal, error) {
	bs.mu.RLock()
	defer bs.mu.RUnlock()

	if bs.balances[exchange] == nil {
		return decimal.Zero, fmt.Errorf("no balances for exchange: %s", exchange)
	}

	balance, exists := bs.balances[exchange][asset]
	if !exists {
		return decimal.Zero, nil // Return zero if asset not found
	}

	return balance, nil
}

// GetAllBalances returns all simulated balances
func (bs *BalanceSimulator) GetAllBalances() (map[string]decimal.Decimal, error) {
	bs.mu.RLock()
	defer bs.mu.RUnlock()

	allBalances := make(map[string]decimal.Decimal)

	for exchange, assets := range bs.balances {
		for asset, balance := range assets {
			key := fmt.Sprintf("%s:%s", exchange, asset)
			allBalances[key] = balance
		}
	}

	return allBalances, nil
}

// UpdateAfterTrade updates simulated balance after trade
func (bs *BalanceSimulator) UpdateAfterTrade(
	exchange, asset string,
	delta decimal.Decimal,
) error {
	bs.mu.Lock()
	defer bs.mu.Unlock()

	if bs.balances[exchange] == nil {
		bs.balances[exchange] = make(map[string]decimal.Decimal)
	}

	currentBalance := bs.balances[exchange][asset]
	newBalance := currentBalance.Add(delta)

	// Check for negative balance (simulation constraint)
	if newBalance.LessThan(decimal.Zero) {
		return fmt.Errorf("insufficient simulated balance: %s %s (have: %s, need: %s)",
			exchange, asset, currentBalance.String(), delta.Abs().String())
	}

	bs.balances[exchange][asset] = newBalance

	log.Debug().
		Str("exchange", exchange).
		Str("asset", asset).
		Str("delta", delta.String()).
		Str("new_balance", newBalance.String()).
		Msg("updated simulated balance")

	return nil
}

// Reset resets all simulated balances
func (bs *BalanceSimulator) Reset() {
	bs.mu.Lock()
	defer bs.mu.Unlock()

	bs.balances = make(map[string]map[string]decimal.Decimal)

	log.Info().Msg("simulated balances reset")
}

// GetSnapshot returns snapshot of all balances for persistence
func (bs *BalanceSimulator) GetSnapshot() map[string]map[string]decimal.Decimal {
	bs.mu.RLock()
	defer bs.mu.RUnlock()

	// Deep copy to prevent race conditions
	snapshot := make(map[string]map[string]decimal.Decimal)
	for exchange, assets := range bs.balances {
		snapshot[exchange] = make(map[string]decimal.Decimal)
		for asset, balance := range assets {
			snapshot[exchange][asset] = balance
		}
	}

	return snapshot
}
```

### Execution Service Integration

**Dry-Run Mode Integration:**

```go
// internal/execution/service.go (updated)
package execution

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/marcel/bot_Abritage/internal/control"
	"github.com/marcel/bot_Abritage/internal/decision"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

type ExecutionService struct {
	modeManager      *control.ModeManager
	tradeSimulator   *TradeSimulator
	tradeRepo        storage.Querier
	// ... autres champs (exchange clients, etc.)
}

func NewExecutionService(
	modeManager *control.ModeManager,
	tradeSimulator *TradeSimulator,
	tradeRepo storage.Querier,
) *ExecutionService {
	return &ExecutionService{
		modeManager:    modeManager,
		tradeSimulator: tradeSimulator,
		tradeRepo:      tradeRepo,
	}
}

// ExecuteTrade executes approved trade (real or simulated based on mode)
func (es *ExecutionService) ExecuteTrade(
	ctx context.Context,
	trade *decision.ApprovedTrade,
) error {
	// CRITICAL: Check current mode
	mode := es.modeManager.GetCurrentMode()

	log.Info().
		Str("trade_id", trade.ID).
		Str("mode", string(mode)).
		Str("pair", trade.Pair).
		Msg("executing trade")

	// Route based on mode
	switch mode {
	case config.ModeDryRun:
		return es.executeDryRunTrade(ctx, trade)
	case config.ModePaper:
		return es.executePaperTrade(ctx, trade)
	case config.ModeLive:
		return es.executeLiveTrade(ctx, trade)
	default:
		return fmt.Errorf("unknown trading mode: %s", mode)
	}
}

// executeDryRunTrade executes simulated trade (no real API calls)
func (es *ExecutionService) executeDryRunTrade(
	ctx context.Context,
	trade *decision.ApprovedTrade,
) error {
	log.Info().
		Str("trade_id", trade.ID).
		Str("pair", trade.Pair).
		Str("amount_usd", trade.AmountUSD.String()).
		Msg("DRY-RUN: Would execute trade (simulation mode)")

	// Simulate trade execution
	result, err := es.tradeSimulator.SimulateTrade(ctx, trade)
	if err != nil {
		log.Error().
			Err(err).
			Str("trade_id", trade.ID).
			Msg("DRY-RUN: simulation failed")
		return fmt.Errorf("simulating trade: %w", err)
	}

	// Log detailed simulation results
	log.Info().
		Str("trade_id", trade.ID).
		Str("buy_order_id", result.BuyOrderID).
		Str("sell_order_id", result.SellOrderID).
		Str("net_profit", result.NetProfit.String()).
		Msg("DRY-RUN: Would execute trade with simulated profit")

	// Persist simulated trade to database (with dry_run: true)
	if err := es.persistSimulatedTrade(ctx, trade, result); err != nil {
		log.Error().
			Err(err).
			Str("trade_id", trade.ID).
			Msg("failed to persist simulated trade")
		return fmt.Errorf("persisting simulated trade: %w", err)
	}

	log.Info().
		Str("trade_id", trade.ID).
		Str("net_profit", result.NetProfit.String()).
		Msg("DRY-RUN: Trade simulation completed and logged")

	return nil
}

// executePaperTrade executes paper trade (simulation with realistic delays)
func (es *ExecutionService) executePaperTrade(
	ctx context.Context,
	trade *decision.ApprovedTrade,
) error {
	log.Info().
		Str("trade_id", trade.ID).
		Msg("PAPER: Simulating trade with realistic delays")

	// Simulate with delays (5-10 seconds per order)
	time.Sleep(7 * time.Second)

	// Call dry-run simulator for now (can add slippage later)
	return es.executeDryRunTrade(ctx, trade)
}

// executeLiveTrade executes real trade on exchanges
func (es *ExecutionService) executeLiveTrade(
	ctx context.Context,
	trade *decision.ApprovedTrade,
) error {
	log.Info().
		Str("trade_id", trade.ID).
		Msg("LIVE: Executing REAL trade on exchanges")

	// CRITICAL: This is where real trades happen
	// Implementation in later stories (Epic 5)

	return fmt.Errorf("LIVE mode not implemented yet (Epic 5)")
}

// persistSimulatedTrade persists simulated trade to database
func (es *ExecutionService) persistSimulatedTrade(
	ctx context.Context,
	trade *decision.ApprovedTrade,
	result *SimulatedResult,
) error {
	// Serialize balance snapshots to JSON
	snapshotsBefore, err := json.Marshal(result.BalancesBefore)
	if err != nil {
		return fmt.Errorf("marshaling balances before: %w", err)
	}

	snapshotsAfter, err := json.Marshal(result.BalancesAfter)
	if err != nil {
		return fmt.Errorf("marshaling balances after: %w", err)
	}

	// Create trade record
	tradeID := uuid.New()
	params := storage.CreateTradeParams{
		ID:                tradeID,
		Pair:              trade.Pair,
		AmountUSD:         trade.AmountUSD,
		BuyExchange:       "AscendEX",
		SellExchange:      "MtPelerin",
		BuyPrice:          result.BuyPrice,
		SellPrice:         result.SellPrice,
		Fees:              result.Fees,
		NetProfit:         result.NetProfit,
		Status:            "completed",
		DryRun:            true, // CRITICAL: Mark as dry-run
		BalancesBefore:    snapshotsBefore,
		BalancesAfter:     snapshotsAfter,
		CreatedAt:         time.Now(),
	}

	if err := es.tradeRepo.CreateTrade(ctx, params); err != nil {
		return fmt.Errorf("creating trade record: %w", err)
	}

	log.Info().
		Str("trade_id", tradeID.String()).
		Bool("dry_run", true).
		Msg("simulated trade persisted to database")

	return nil
}
```

### Dashboard Dry-Run Banner

**Dashboard HTML Update:**

```html
<!-- web/static/index.html (updated) -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bot_Abritage Dashboard</title>
    <link rel="stylesheet" href="/static/css/pico.min.css">
    <style>
        /* Dry-Run Mode Banner */
        .dry-run-banner {
            background-color: #f39c12;
            color: #fff;
            padding: 15px 20px;
            text-align: center;
            font-weight: bold;
            font-size: 16px;
            border-bottom: 3px solid #e67e22;
            display: none; /* Hidden by default */
        }

        .dry-run-banner.active {
            display: block;
        }

        .dry-run-banner .icon {
            font-size: 20px;
            margin-right: 10px;
        }

        /* Live Mode Banner (optional) */
        .live-mode-banner {
            background-color: #e74c3c;
            color: #fff;
            padding: 15px 20px;
            text-align: center;
            font-weight: bold;
            font-size: 16px;
            border-bottom: 3px solid #c0392b;
            display: none;
        }

        .live-mode-banner.active {
            display: block;
        }

        /* Paper Mode Banner */
        .paper-mode-banner {
            background-color: #3498db;
            color: #fff;
            padding: 15px 20px;
            text-align: center;
            font-weight: bold;
            font-size: 16px;
            border-bottom: 3px solid #2980b9;
            display: none;
        }

        .paper-mode-banner.active {
            display: block;
        }

        /* Status Badge Colors */
        .status-badge.dry-run {
            background-color: #f39c12;
            color: #fff;
        }

        .status-badge.paper {
            background-color: #3498db;
            color: #fff;
        }

        .status-badge.live {
            background-color: #e74c3c;
            color: #fff;
        }
    </style>
</head>
<body>
    <!-- Mode Banners -->
    <div id="dryRunBanner" class="dry-run-banner">
        <span class="icon">🔵</span>
        DRY-RUN MODE - No real trades (Simulation active)
    </div>

    <div id="paperModeBanner" class="paper-mode-banner">
        <span class="icon">🟡</span>
        PAPER MODE - Simulation with realistic delays
    </div>

    <div id="liveModeBanner" class="live-mode-banner">
        <span class="icon">🔴</span>
        LIVE MODE - Real trading active
    </div>

    <div class="container">
        <h1>bot_Abritage Dashboard</h1>

        <!-- Status Section -->
        <section>
            <h2>Status</h2>
            <p>
                <strong>Mode:</strong>
                <span id="modeDisplay" class="status-badge">Loading...</span>
            </p>
            <p>
                <strong>State:</strong>
                <span id="stateDisplay">Loading...</span>
            </p>
            <p>
                <strong>Uptime:</strong>
                <span id="uptimeDisplay">Loading...</span>
            </p>
        </section>

        <!-- Recent Trades Section -->
        <section>
            <h2>Recent Trades</h2>
            <table id="tradesTable">
                <thead>
                    <tr>
                        <th>Time</th>
                        <th>Pair</th>
                        <th>Amount</th>
                        <th>Profit</th>
                        <th>Mode</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td colspan="5">No trades yet</td>
                    </tr>
                </tbody>
            </table>
        </section>
    </div>

    <script>
        async function updateDashboard() {
            try {
                const response = await fetch('/api/status');
                const data = await response.json();

                // Update mode banners
                const dryRunBanner = document.getElementById('dryRunBanner');
                const paperModeBanner = document.getElementById('paperModeBanner');
                const liveModeBanner = document.getElementById('liveModeBanner');
                const modeDisplay = document.getElementById('modeDisplay');

                // Hide all banners
                dryRunBanner.classList.remove('active');
                paperModeBanner.classList.remove('active');
                liveModeBanner.classList.remove('active');

                // Show appropriate banner
                if (data.mode === 'dry-run') {
                    dryRunBanner.classList.add('active');
                    modeDisplay.textContent = 'DRY-RUN';
                    modeDisplay.className = 'status-badge dry-run';
                } else if (data.mode === 'paper') {
                    paperModeBanner.classList.add('active');
                    modeDisplay.textContent = 'PAPER';
                    modeDisplay.className = 'status-badge paper';
                } else if (data.mode === 'live') {
                    liveModeBanner.classList.add('active');
                    modeDisplay.textContent = 'LIVE';
                    modeDisplay.className = 'status-badge live';
                }

                // Update state and uptime
                document.getElementById('stateDisplay').textContent = data.state;
                document.getElementById('uptimeDisplay').textContent =
                    formatUptime(data.uptime_seconds);

                // Update trades table (if trades exist)
                if (data.recent_trades && data.recent_trades.length > 0) {
                    updateTradesTable(data.recent_trades);
                }
            } catch (error) {
                console.error('Failed to update dashboard:', error);
            }
        }

        function formatUptime(seconds) {
            const hours = Math.floor(seconds / 3600);
            const minutes = Math.floor((seconds % 3600) / 60);
            return `${hours}h ${minutes}m`;
        }

        function updateTradesTable(trades) {
            const tbody = document.querySelector('#tradesTable tbody');
            tbody.innerHTML = '';

            trades.forEach(trade => {
                const row = tbody.insertRow();
                row.insertCell(0).textContent = new Date(trade.timestamp).toLocaleString();
                row.insertCell(1).textContent = trade.pair;
                row.insertCell(2).textContent = `$${trade.amount_usd}`;
                row.insertCell(3).textContent = `$${trade.net_profit}`;

                const modeCell = row.insertCell(4);
                if (trade.dry_run) {
                    modeCell.innerHTML = '<span class="status-badge dry-run">DRY-RUN</span>';
                } else {
                    modeCell.innerHTML = '<span class="status-badge live">LIVE</span>';
                }
            });
        }

        // Update dashboard every 2 seconds
        setInterval(updateDashboard, 2000);
        updateDashboard(); // Initial load
    </script>
</body>
</html>
```

### API Status Response Update

**Add Mode Field:**

```go
// internal/api/handlers.go (updated)
package api

import (
	"encoding/json"
	"net/http"
	"time"

	"github.com/marcel/bot_Abritage/internal/control"
)

type Handlers struct {
	modeManager *control.ModeManager
	// ... autres dépendances
}

type StatusResponse struct {
	State         string    `json:"state"`
	Mode          string    `json:"mode"` // NEW: trading mode
	UptimeSeconds int64     `json:"uptime_seconds"`
	LastHeartbeat time.Time `json:"last_heartbeat"`
	Version       string    `json:"version"`
	TradesCount   int       `json:"trades_count"`
	// ... autres champs
}

func (h *Handlers) handleStatus(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// Get system state
	state, err := h.stateRepo.GetSystemState(ctx)
	if err != nil {
		http.Error(w, "failed to get system state", http.StatusInternalServerError)
		return
	}

	// Get current mode
	mode := h.modeManager.GetCurrentMode()

	resp := StatusResponse{
		State:         state.State,
		Mode:          string(mode), // Include current mode
		UptimeSeconds: state.UptimeSeconds,
		LastHeartbeat: state.LastHeartbeat,
		Version:       state.Version,
		// ... autres champs
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(resp)
}
```

### Mode Transition Safeguards

**Startup Mode Validation:**

```go
// cmd/bot/main.go (updated with mode validation)
package main

import (
	"bufio"
	"context"
	"fmt"
	"os"
	"strings"
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/control"
	"github.com/rs/zerolog/log"
)

func main() {
	// ... (load config, secrets, etc.)

	// Load configuration
	cfg, err := config.Load()
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load configuration")
		os.Exit(1)
	}

	// CRITICAL: Validate and confirm mode
	if err := validateAndConfirmMode(cfg.Mode); err != nil {
		log.Fatal().Err(err).Msg("mode validation failed")
		os.Exit(1)
	}

	// Create mode manager
	modeManager := control.NewModeManager(cfg.Mode, stateRepo)
	modeManager.LogModeStatus()

	// ... (start daemon)
}

// validateAndConfirmMode validates mode and requires confirmation for LIVE mode
func validateAndConfirmMode(mode config.TradingMode) error {
	log.Info().
		Str("mode", string(mode)).
		Msg("validating trading mode")

	// Validate mode is valid
	if err := config.ValidateMode(string(mode)); err != nil {
		return err
	}

	// CRITICAL: Require explicit confirmation for LIVE mode
	if mode.IsLive() {
		fmt.Println()
		fmt.Println("⚠️  WARNING: You are about to start bot in LIVE mode")
		fmt.Println("⚠️  Real trades will be executed on exchanges")
		fmt.Println()
		fmt.Println("Starting in 5 seconds...")
		fmt.Println("Press Ctrl+C to cancel")
		fmt.Println()

		// 5-second countdown
		for i := 5; i > 0; i-- {
			fmt.Printf("%d...\n", i)
			time.Sleep(1 * time.Second)
		}

		fmt.Println()
		fmt.Print("Type 'CONFIRM LIVE' to proceed: ")

		reader := bufio.NewReader(os.Stdin)
		input, err := reader.ReadString('\n')
		if err != nil {
			return fmt.Errorf("reading confirmation: %w", err)
		}

		input = strings.TrimSpace(input)
		if input != "CONFIRM LIVE" {
			return fmt.Errorf("LIVE mode not confirmed (got: %s, expected: CONFIRM LIVE)", input)
		}

		log.Warn().Msg("LIVE mode confirmed by user")
		fmt.Println()
		fmt.Println("✅ LIVE mode confirmed - starting daemon")
		fmt.Println()
	}

	return nil
}
```

### Testing Instructions

**Unit Tests:**

```go
// internal/config/mode_test.go
package config

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestValidateMode(t *testing.T) {
	tests := []struct {
		name    string
		mode    string
		wantErr bool
	}{
		{"valid dry-run", "dry-run", false},
		{"valid paper", "paper", false},
		{"valid live", "live", false},
		{"invalid mode", "invalid", true},
		{"empty mode", "", true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := ValidateMode(tt.mode)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestTradingMode_Methods(t *testing.T) {
	dryRun := ModeDryRun
	assert.True(t, dryRun.IsDryRun())
	assert.False(t, dryRun.IsPaper())
	assert.False(t, dryRun.IsLive())

	paper := ModePaper
	assert.False(t, paper.IsDryRun())
	assert.True(t, paper.IsPaper())
	assert.False(t, paper.IsLive())

	live := ModeLive
	assert.False(t, live.IsDryRun())
	assert.False(t, live.IsPaper())
	assert.True(t, live.IsLive())
}
```

```go
// internal/execution/simulator_test.go
package execution

import (
	"context"
	"testing"

	"github.com/marcel/bot_Abritage/internal/decision"
	"github.com/shopspring/decimal"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestTradeSimulator_SimulateTrade(t *testing.T) {
	// Setup
	balanceSim := NewBalanceSimulator()

	// Initialize balances
	balanceSim.InitializeFromReal("AscendEX", map[string]decimal.Decimal{
		"USDT": decimal.NewFromInt(1000),
		"xDai": decimal.NewFromInt(0),
	})
	balanceSim.InitializeFromReal("MtPelerin", map[string]decimal.Decimal{
		"USDT": decimal.NewFromInt(0),
		"xDai": decimal.NewFromInt(0),
	})

	simulator := NewTradeSimulator(balanceSim)

	// Create test trade
	trade := &decision.ApprovedTrade{
		ID:        "test-trade-1",
		Pair:      "xDai/USDT",
		AmountUSD: decimal.NewFromInt(100),
		BuyPrice:  decimal.NewFromFloat(1.00),
		SellPrice: decimal.NewFromFloat(1.02),
	}

	// Execute simulation
	ctx := context.Background()
	result, err := simulator.SimulateTrade(ctx, trade)

	// Assertions
	require.NoError(t, err)
	assert.NotNil(t, result)
	assert.Equal(t, "test-trade-1", result.TradeID)
	assert.True(t, result.NetProfit.GreaterThan(decimal.Zero))
	assert.NotEmpty(t, result.BuyOrderID)
	assert.NotEmpty(t, result.SellOrderID)
}

func TestBalanceSimulator_UpdateAfterTrade(t *testing.T) {
	sim := NewBalanceSimulator()

	// Initialize
	sim.InitializeFromReal("AscendEX", map[string]decimal.Decimal{
		"USDT": decimal.NewFromInt(1000),
	})

	// Update balance
	err := sim.UpdateAfterTrade("AscendEX", "USDT", decimal.NewFromInt(-100))
	require.NoError(t, err)

	// Verify balance
	balance, err := sim.GetBalance("AscendEX", "USDT")
	require.NoError(t, err)
	assert.Equal(t, "900", balance.String())
}

func TestBalanceSimulator_InsufficientBalance(t *testing.T) {
	sim := NewBalanceSimulator()

	sim.InitializeFromReal("AscendEX", map[string]decimal.Decimal{
		"USDT": decimal.NewFromInt(100),
	})

	// Try to withdraw more than available
	err := sim.UpdateAfterTrade("AscendEX", "USDT", decimal.NewFromInt(-200))
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "insufficient simulated balance")
}
```

**Integration Tests:**

```go
// tests/integration/dry_run_test.go
//go:build integration
// +build integration

package integration

import (
	"context"
	"testing"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/control"
	"github.com/marcel/bot_Abritage/internal/execution"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestDryRunMode_FullWorkflow(t *testing.T) {
	// Setup test system in dry-run mode
	system := setupTestSystem(t, config.ModeDryRun)
	defer system.Shutdown()

	// Verify mode is dry-run
	assert.True(t, system.ModeManager.IsDryRun())

	// Simulate opportunity detection
	opportunity := system.CreateTestOpportunity()

	// Execute trade (should be simulated)
	err := system.ExecuteTrade(opportunity)
	require.NoError(t, err)

	// Verify trade was simulated (not real)
	trades := system.GetTrades()
	require.Len(t, trades, 1)
	assert.True(t, trades[0].DryRun)
	assert.Equal(t, "completed", trades[0].Status)

	// Verify no real API calls were made
	assert.Zero(t, system.ExchangeClient.GetOrderPlacementCount())
}

func TestDryRunMode_BalanceTracking(t *testing.T) {
	system := setupTestSystem(t, config.ModeDryRun)
	defer system.Shutdown()

	// Get initial balances
	initialBalance, err := system.BalanceSimulator.GetBalance("AscendEX", "USDT")
	require.NoError(t, err)

	// Execute trade
	opportunity := system.CreateTestOpportunity()
	err = system.ExecuteTrade(opportunity)
	require.NoError(t, err)

	// Verify balance changed
	finalBalance, err := system.BalanceSimulator.GetBalance("AscendEX", "USDT")
	require.NoError(t, err)
	assert.NotEqual(t, initialBalance, finalBalance)
}

func TestDryRunMode_DashboardBanner(t *testing.T) {
	system := setupTestSystem(t, config.ModeDryRun)
	defer system.Shutdown()

	// Fetch dashboard
	resp := system.HTTPGet("/")
	require.Equal(t, 200, resp.StatusCode)

	body := resp.BodyString()
	assert.Contains(t, body, "DRY-RUN MODE")
	assert.Contains(t, body, "No real trades")

	// Fetch status API
	statusResp := system.HTTPGet("/api/status")
	require.Equal(t, 200, statusResp.StatusCode)

	var status map[string]interface{}
	json.Unmarshal(statusResp.Body, &status)

	assert.Equal(t, "dry-run", status["mode"])
}
```

### Critical Go Patterns (Dry-Run Safety)

**🚨 DRY-RUN GOLDEN RULES:**

1. **NEVER mix real and simulated data** → Separate paths for dry-run vs live
2. **ALWAYS check mode before API calls** → Prevent accidental real trades
3. **ALWAYS log mode context** → Every trade log includes dry_run flag
4. **ALWAYS track simulated balances** → Maintain consistency in simulation
5. **ALWAYS persist dry-run trades** → Audit trail même en simulation
6. **ALWAYS validate limits** → Same constraints pour dry-run et live
7. **NEVER skip logging** → Dry-run logs identiques à LIVE logs
8. **ALWAYS require confirmation** → LIVE mode needs explicit user confirmation

**Error Handling:**

```go
// ✅ CORRECT - Mode check before trade
func (es *ExecutionService) ExecuteTrade(trade *ApprovedTrade) error {
    mode := es.modeManager.GetCurrentMode()

    if mode.IsDryRun() {
        return es.executeDryRunTrade(trade) // Simulation
    } else if mode.IsLive() {
        return es.executeLiveTrade(trade) // Real trade
    }
}

// ❌ WRONG - No mode check
func (es *ExecutionService) ExecuteTrade(trade *ApprovedTrade) error {
    return es.executeLiveTrade(trade) // RISK: Always real!
}
```

**Balance Tracking:**

```go
// ✅ CORRECT - Separate simulated balances
func (es *ExecutionService) GetBalance(exchange, asset string) (Decimal, error) {
    if es.modeManager.IsDryRun() {
        return es.balanceSimulator.GetBalance(exchange, asset)
    } else {
        return es.exchangeClient.GetRealBalance(exchange, asset)
    }
}

// ❌ WRONG - Mix real and simulated
func (es *ExecutionService) GetBalance(exchange, asset string) (Decimal, error) {
    return es.exchangeClient.GetRealBalance(exchange, asset) // Wrong in dry-run!
}
```

**Trade Logging:**

```go
// ✅ CORRECT - Include dry_run flag
log.Info().
    Str("trade_id", tradeID).
    Bool("dry_run", true).
    Str("net_profit", profit.String()).
    Msg("DRY-RUN: Trade simulated")

// ❌ WRONG - No dry_run flag
log.Info().
    Str("trade_id", tradeID).
    Str("net_profit", profit.String()).
    Msg("Trade executed") // Ambiguous!
```

### References

**Story Source:**
- Epic 3, Story 3.1: `_bmad-output/planning-artifacts/epics.md` lines 952-978

**Functional Requirements:**
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Logging trades dry-run identique LIVE (flag `dry_run: true`)
- **FR16:** Désactivation explicite dry-run pour passer en LIVE

**Epic Goal:**
- **Epic 3:** User peut tester bot sans risquer capital réel

**Project Context:**
- Financial trading gotchas: `_bmad-output/project-context.md` lines 361-367
- Mode configuration patterns
- Simulation vs real execution

**Dependencies:**
- Story 1.3: Configuration file generation (config.yaml)
- Story 2.4: System state persistence (system_state table)
- Epic 5: Real trade execution implementation (for comparison)

**Database Tables Required:**
- `system_state` (mode field)
- `trades` (dry_run boolean field)

**External Documentation:**
- [Decimal Package](https://github.com/shopspring/decimal)
- [Viper Configuration](https://github.com/spf13/viper)
- [Testing Best Practices](https://go.dev/doc/tutorial/add-a-test)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/config/mode.go (mode types and validation)
- internal/config/mode_test.go (mode unit tests)
- internal/control/mode_manager.go (mode state management)
- internal/control/mode_manager_test.go (mode manager tests)
- internal/execution/simulator.go (trade simulation)
- internal/execution/simulator_test.go (simulator tests)
- internal/execution/balance_simulator.go (balance tracking)
- internal/execution/balance_simulator_test.go (balance tests)
- internal/execution/service.go (updated with dry-run integration)
- internal/api/handlers.go (updated with mode field)
- web/static/index.html (updated with dry-run banner)
- cmd/bot/main.go (updated with mode validation)
- tests/integration/dry_run_test.go (integration tests)
- config.yaml (updated with mode field)
