# Story 3.3: Transition from Dry-Run to LIVE Mode

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to explicitly disable dry-run mode to go LIVE,
So that I have conscious control over when real trading starts.

## Acceptance Criteria

**Given** the bot is running in dry-run mode
**When** I edit config.yaml and set mode: "live"
**Then** the change does NOT take effect until bot restart

**Given** I restart the bot with mode: "live"
**When** the bot starts
**Then** it displays a WARNING: "LIVE MODE - Real trades will be executed"
**And** requires 5-second countdown before proceeding

**Given** I want to force dry-run from CLI
**When** I run `botctl start --dry-run`
**Then** the bot starts in dry-run mode regardless of config file

**And** Mode transitions are logged with timestamp and user action
**And** Telegram notification sent when transitioning to LIVE mode

## Tasks / Subtasks

- [ ] Create mode configuration constants (AC: #1, #2, #3)
  - [ ] Define mode enum: dry-run, paper, live
  - [ ] Create mode validation function
  - [ ] Implement mode priority: CLI flag > config file > default
  - [ ] Document mode precedence rules

- [ ] Implement mode loading and validation (AC: #1, #2)
  - [ ] Create `internal/config/mode.go`
  - [ ] Load mode from config.yaml
  - [ ] Validate mode value (must be dry-run/paper/live)
  - [ ] Return error if invalid mode
  - [ ] Default to dry-run if not specified
  - [ ] Store mode in system state database

- [ ] Implement CLI mode override flag (AC: #3)
  - [ ] Add `--dry-run` flag to `botctl start` command
  - [ ] Add `--paper` flag for paper trading mode
  - [ ] Add `--live` flag for explicit live mode
  - [ ] Validate mutually exclusive flags (only one mode allowed)
  - [ ] Override config file mode if flag provided
  - [ ] Log mode override with reason

- [ ] Implement LIVE mode startup warning (AC: #2)
  - [ ] Create `internal/control/mode_validator.go`
  - [ ] Detect LIVE mode activation at startup
  - [ ] Display warning banner in terminal
  - [ ] Implement 5-second countdown (with abort option)
  - [ ] Log LIVE mode activation with timestamp
  - [ ] Allow Ctrl+C during countdown to abort

- [ ] Create countdown implementation (AC: #2)
  - [ ] Display countdown timer: 5...4...3...2...1...
  - [ ] Print warning message every second
  - [ ] Show abort instructions: "Press Ctrl+C to cancel"
  - [ ] Handle graceful shutdown on Ctrl+C
  - [ ] Continue to LIVE mode after countdown completes
  - [ ] Log countdown completion

- [ ] Implement mode persistence in database (AC: #1)
  - [ ] Update system_state table schema (add mode column if missing)
  - [ ] Persist current mode to PostgreSQL system_state
  - [ ] Load mode from database on restart
  - [ ] Validate loaded mode against config
  - [ ] Handle mode mismatch (config vs database)
  - [ ] Prioritize config file mode on restart

- [ ] Implement mode transition logging (AC: #4)
  - [ ] Create `internal/audit/mode_logger.go`
  - [ ] Log mode changes to structured logs
  - [ ] Include timestamp, old_mode, new_mode, reason
  - [ ] Log user action (CLI flag, config edit, restart)
  - [ ] Persist mode transition to incidents table
  - [ ] Track mode history for forensics

- [ ] Implement Telegram notification for LIVE mode (AC: #5)
  - [ ] Create notification template for LIVE activation
  - [ ] Include mode details: dry-run → live
  - [ ] Include activation timestamp
  - [ ] Include configuration summary (limits, exchanges)
  - [ ] Send notification only on transition to LIVE
  - [ ] Do not spam on restart if already LIVE

- [ ] Implement dry-run to LIVE transition validation (AC: #1, #2)
  - [ ] Verify all pre-flight checks passed
  - [ ] Verify API credentials valid
  - [ ] Verify sufficient balances on exchanges
  - [ ] Verify trading limits configured
  - [ ] Block LIVE mode if validations fail
  - [ ] Provide clear error messages for failures

- [ ] Update dashboard mode indicator (AC: #1, #2)
  - [ ] Add mode badge to dashboard header
  - [ ] Color code: grey (dry-run), orange (paper), red (LIVE)
  - [ ] Display mode prominently at top of page
  - [ ] Update mode in real-time via API
  - [ ] Show mode in status endpoint response

- [ ] Create mode transition safety checks
  - [ ] Prevent LIVE mode without explicit acknowledgment
  - [ ] Require config file edit + restart (no runtime switch)
  - [ ] Prevent accidental LIVE activation
  - [ ] Verify user intent (countdown + warning)
  - [ ] Block LIVE if in SAFE_MODE

- [ ] Implement unit tests for mode validation
  - [ ] Test mode enum validation
  - [ ] Test mode priority (CLI > config > default)
  - [ ] Test invalid mode rejection
  - [ ] Test mode loading from config
  - [ ] Test mode persistence to database
  - [ ] Test mode transition logging

- [ ] Implement unit tests for LIVE mode warning
  - [ ] Test countdown display
  - [ ] Test Ctrl+C abort during countdown
  - [ ] Test countdown completion
  - [ ] Test warning message display
  - [ ] Test mode activation after countdown

- [ ] Create integration tests for mode transitions
  - [ ] Test dry-run to LIVE transition (full flow)
  - [ ] Test LIVE mode startup warning
  - [ ] Test CLI flag override (--dry-run)
  - [ ] Test config file mode precedence
  - [ ] Test Telegram notification sent
  - [ ] Test mode persistence across restarts
  - [ ] Test mode transition logging

- [ ] Update documentation
  - [ ] Document mode options (dry-run, paper, live)
  - [ ] Document LIVE mode activation procedure
  - [ ] Document safety countdown feature
  - [ ] Document CLI override flags
  - [ ] Add troubleshooting guide for mode issues
  - [ ] Create LIVE mode checklist for users

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements explicit LIVE mode activation:
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Logging trades dry-run identique LIVE avec flag dry_run: true
- **FR16:** Désactivation explicite dry-run pour passer en LIVE
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)
- **NFR-COMP-3:** Disclaimers MiCA (pas conseil financier, pas custody)

See: `_bmad-output/planning-artifacts/epics.md` lines 946-1032 for Epic 3 details.
See: `_bmad-output/planning-artifacts/prd.md` for FR14-FR16 requirements.

### Mode Enum and Constants

**Mode Definition:**

```go
// internal/config/mode.go
package config

import (
	"fmt"
	"strings"
)

// TradingMode represents the bot's trading mode.
type TradingMode string

const (
	// ModeDryRun simulates trading without executing real trades.
	// - Monitors prices and detects opportunities
	// - Calculates profit/loss
	// - Logs all decisions (with dry_run: true flag)
	// - Does NOT place orders on exchanges
	// - Does NOT move real funds
	ModeDryRun TradingMode = "dry-run"

	// ModePaper simulates trading with realistic delays and slippage.
	// - Similar to dry-run but more realistic
	// - Simulates order placement latency
	// - Simulates market slippage
	// - Logs all decisions (with dry_run: true flag)
	// - Does NOT place real orders
	ModePaper TradingMode = "paper"

	// ModeLive executes real trades on exchanges.
	// - CRITICAL: Real funds at risk
	// - Places real orders on exchanges
	// - Moves real funds between exchanges
	// - Requires explicit user confirmation
	// - Logs all decisions (with dry_run: false flag)
	ModeLive TradingMode = "live"

	// ModeDefault is the default mode if not specified.
	ModeDefault = ModeDryRun
)

// ValidModes is the list of all valid trading modes.
var ValidModes = []TradingMode{
	ModeDryRun,
	ModePaper,
	ModeLive,
}

// ValidateMode validates that a mode string is valid.
func ValidateMode(mode string) (TradingMode, error) {
	// Normalize to lowercase
	normalized := TradingMode(strings.ToLower(strings.TrimSpace(mode)))

	// Check if valid
	for _, valid := range ValidModes {
		if normalized == valid {
			return normalized, nil
		}
	}

	return "", fmt.Errorf("invalid mode %q: must be one of %v", mode, ValidModes)
}

// IsLive returns true if mode is LIVE.
func (m TradingMode) IsLive() bool {
	return m == ModeLive
}

// IsDryRun returns true if mode is dry-run.
func (m TradingMode) IsDryRun() bool {
	return m == ModeDryRun
}

// IsPaper returns true if mode is paper.
func (m TradingMode) IsPaper() bool {
	return m == ModePaper
}

// String returns the string representation of the mode.
func (m TradingMode) String() string {
	return string(m)
}
```

**Unit Tests: internal/config/mode_test.go**

```go
package config

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestValidateMode(t *testing.T) {
	tests := []struct {
		name    string
		input   string
		want    TradingMode
		wantErr bool
	}{
		{
			name:    "valid dry-run",
			input:   "dry-run",
			want:    ModeDryRun,
			wantErr: false,
		},
		{
			name:    "valid paper",
			input:   "paper",
			want:    ModePaper,
			wantErr: false,
		},
		{
			name:    "valid live",
			input:   "live",
			want:    ModeLive,
			wantErr: false,
		},
		{
			name:    "uppercase live",
			input:   "LIVE",
			want:    ModeLive,
			wantErr: false,
		},
		{
			name:    "mixed case",
			input:   "Dry-Run",
			want:    ModeDryRun,
			wantErr: false,
		},
		{
			name:    "with whitespace",
			input:   "  live  ",
			want:    ModeLive,
			wantErr: false,
		},
		{
			name:    "invalid mode",
			input:   "invalid",
			want:    "",
			wantErr: true,
		},
		{
			name:    "empty string",
			input:   "",
			want:    "",
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ValidateMode(tt.input)
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "invalid mode")
			} else {
				assert.NoError(t, err)
				assert.Equal(t, tt.want, got)
			}
		})
	}
}

func TestTradingMode_IsLive(t *testing.T) {
	tests := []struct {
		mode TradingMode
		want bool
	}{
		{ModeLive, true},
		{ModeDryRun, false},
		{ModePaper, false},
	}

	for _, tt := range tests {
		t.Run(string(tt.mode), func(t *testing.T) {
			got := tt.mode.IsLive()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestTradingMode_IsDryRun(t *testing.T) {
	tests := []struct {
		mode TradingMode
		want bool
	}{
		{ModeDryRun, true},
		{ModeLive, false},
		{ModePaper, false},
	}

	for _, tt := range tests {
		t.Run(string(tt.mode), func(t *testing.T) {
			got := tt.mode.IsDryRun()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestTradingMode_String(t *testing.T) {
	tests := []struct {
		mode TradingMode
		want string
	}{
		{ModeDryRun, "dry-run"},
		{ModePaper, "paper"},
		{ModeLive, "live"},
	}

	for _, tt := range tests {
		t.Run(string(tt.mode), func(t *testing.T) {
			got := tt.mode.String()
			assert.Equal(t, tt.want, got)
		})
	}
}
```

### Mode Loading and Priority

**Mode Priority Rules:**
1. CLI flag (highest priority) - `--dry-run`, `--paper`, `--live`
2. Config file (`~/.bot-abritage/config.yaml`)
3. Default (`dry-run` if nothing specified)

**Implementation:**

```go
// internal/config/config.go
package config

import (
	"fmt"
	"os"
	"path/filepath"

	"github.com/rs/zerolog/log"
	"github.com/spf13/viper"
)

// Config represents the bot configuration.
type Config struct {
	Mode                   TradingMode `mapstructure:"mode"`
	MaxTradesPerDay        int         `mapstructure:"max_trades_per_day"`
	MaxAmountPerTradeUSD   float64     `mapstructure:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD    float64     `mapstructure:"max_total_exposure_usd"`
	APITimeoutSeconds      int         `mapstructure:"api_timeout_seconds"`
	HeartbeatIntervalSec   int         `mapstructure:"heartbeat_interval_sec"`
}

// LoadConfig loads configuration with mode override support.
// Priority: cliModeOverride > config file > default
func LoadConfig(cliModeOverride string) (*Config, error) {
	// Set config file path
	homeDir, err := os.UserHomeDir()
	if err != nil {
		return nil, fmt.Errorf("getting home directory: %w", err)
	}

	configPath := filepath.Join(homeDir, ".bot-abritage", "config.yaml")
	viper.SetConfigFile(configPath)

	// Set defaults
	viper.SetDefault("mode", string(ModeDefault))
	viper.SetDefault("max_trades_per_day", 10)
	viper.SetDefault("max_amount_per_trade_usd", 250.0)
	viper.SetDefault("max_total_exposure_usd", 1000.0)
	viper.SetDefault("api_timeout_seconds", 5)
	viper.SetDefault("heartbeat_interval_sec", 10)

	// Read config file
	if err := viper.ReadInConfig(); err != nil {
		if _, ok := err.(viper.ConfigFileNotFoundError); ok {
			log.Warn().
				Str("config_path", configPath).
				Msg("config file not found, using defaults")
		} else {
			return nil, fmt.Errorf("reading config file: %w", err)
		}
	} else {
		log.Info().
			Str("config_path", configPath).
			Msg("config file loaded")
	}

	// Unmarshal config
	var cfg Config
	if err := viper.Unmarshal(&cfg); err != nil {
		return nil, fmt.Errorf("unmarshaling config: %w", err)
	}

	// Validate mode from config
	mode, err := ValidateMode(string(cfg.Mode))
	if err != nil {
		return nil, fmt.Errorf("invalid mode in config file: %w", err)
	}
	cfg.Mode = mode

	// Apply CLI override if provided (highest priority)
	if cliModeOverride != "" {
		overrideMode, err := ValidateMode(cliModeOverride)
		if err != nil {
			return nil, fmt.Errorf("invalid CLI mode override: %w", err)
		}

		log.Info().
			Str("config_mode", string(cfg.Mode)).
			Str("cli_override", string(overrideMode)).
			Msg("CLI mode override applied")

		cfg.Mode = overrideMode
	}

	// Validate configuration
	if err := cfg.Validate(); err != nil {
		return nil, fmt.Errorf("config validation failed: %w", err)
	}

	return &cfg, nil
}

// Validate validates the configuration.
func (c *Config) Validate() error {
	// Validate mode
	if _, err := ValidateMode(string(c.Mode)); err != nil {
		return err
	}

	// Validate trading limits
	if c.MaxTradesPerDay <= 0 {
		return fmt.Errorf("max_trades_per_day must be positive, got %d", c.MaxTradesPerDay)
	}

	if c.MaxAmountPerTradeUSD <= 0 {
		return fmt.Errorf("max_amount_per_trade_usd must be positive, got %.2f", c.MaxAmountPerTradeUSD)
	}

	if c.MaxTotalExposureUSD <= 0 {
		return fmt.Errorf("max_total_exposure_usd must be positive, got %.2f", c.MaxTotalExposureUSD)
	}

	// Validate timeout
	if c.APITimeoutSeconds < 1 || c.APITimeoutSeconds > 30 {
		return fmt.Errorf("api_timeout_seconds must be between 1 and 30, got %d", c.APITimeoutSeconds)
	}

	return nil
}

// GetDefaultConfigPath returns the default config file path.
func GetDefaultConfigPath() string {
	homeDir, _ := os.UserHomeDir()
	return filepath.Join(homeDir, ".bot-abritage", "config.yaml")
}
```

### CLI Mode Override Flags

**Update cmd/botctl/commands/start.go:**

```go
package commands

import (
	"fmt"
	"os"

	"github.com/rs/zerolog/log"
	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/config"
)

var (
	flagDryRun bool
	flagPaper  bool
	flagLive   bool
)

var StartCmd = &cobra.Command{
	Use:   "start",
	Short: "Start the bot_Abritage daemon",
	Long: `Start the bot_Abritage daemon in the background.

Mode selection (mutually exclusive):
  --dry-run    Force dry-run mode (simulation, no real trades)
  --paper      Force paper mode (realistic simulation)
  --live       Force LIVE mode (REAL TRADES - USE WITH CAUTION)

If no mode flag is provided, mode is loaded from config.yaml.
Default mode is dry-run if not configured.

Examples:
  botctl start               # Use mode from config.yaml
  botctl start --dry-run     # Force dry-run mode
  botctl start --live        # Force LIVE mode (requires confirmation)`,
	RunE: runStart,
}

func init() {
	StartCmd.Flags().BoolVar(&flagDryRun, "dry-run", false, "Force dry-run mode (override config)")
	StartCmd.Flags().BoolVar(&flagPaper, "paper", false, "Force paper trading mode (override config)")
	StartCmd.Flags().BoolVar(&flagLive, "live", false, "Force LIVE mode (override config)")
}

func runStart(cmd *cobra.Command, args []string) error {
	// Step 1: Validate mutually exclusive flags
	modeFlags := []bool{flagDryRun, flagPaper, flagLive}
	flagCount := 0
	for _, flag := range modeFlags {
		if flag {
			flagCount++
		}
	}

	if flagCount > 1 {
		return fmt.Errorf("only one mode flag can be specified: --dry-run, --paper, or --live")
	}

	// Step 2: Determine CLI mode override
	var cliModeOverride string
	if flagDryRun {
		cliModeOverride = string(config.ModeDryRun)
		log.Info().Msg("CLI override: forcing dry-run mode")
	} else if flagPaper {
		cliModeOverride = string(config.ModePaper)
		log.Info().Msg("CLI override: forcing paper mode")
	} else if flagLive {
		cliModeOverride = string(config.ModeLive)
		log.Info().Msg("CLI override: forcing LIVE mode")
	}

	// Step 3: Load configuration with CLI override
	cfg, err := config.LoadConfig(cliModeOverride)
	if err != nil {
		return fmt.Errorf("loading configuration: %w", err)
	}

	log.Info().
		Str("mode", cfg.Mode.String()).
		Int("max_trades_per_day", cfg.MaxTradesPerDay).
		Float64("max_amount_per_trade_usd", cfg.MaxAmountPerTradeUSD).
		Msg("configuration loaded")

	// Step 4: CRITICAL - LIVE mode warning and countdown
	if cfg.Mode.IsLive() {
		if err := showLiveModeWarning(); err != nil {
			return fmt.Errorf("LIVE mode activation cancelled: %w", err)
		}
	}

	// Step 5: Start daemon (implementation in later stories)
	fmt.Printf("Starting bot in %s mode...\n", cfg.Mode.String())

	return nil
}
```

### LIVE Mode Warning and Countdown

**Create internal/control/mode_validator.go:**

```go
// internal/control/mode_validator.go
package control

import (
	"bufio"
	"context"
	"fmt"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"github.com/rs/zerolog/log"
)

const (
	// LiveModeCountdownSeconds is the countdown duration before LIVE mode activates.
	LiveModeCountdownSeconds = 5
)

// ShowLiveModeWarning displays LIVE mode warning and countdown.
// Allows user to abort with Ctrl+C during countdown.
// Returns error if user aborts.
func ShowLiveModeWarning() error {
	// Print warning banner
	printLiveModeWarningBanner()

	// Print countdown with abort option
	if err := runCountdownWithAbort(LiveModeCountdownSeconds); err != nil {
		return err
	}

	// Countdown completed - LIVE mode confirmed
	log.Info().Msg("LIVE mode countdown completed - proceeding with LIVE trading")
	fmt.Println()
	fmt.Println("✅ LIVE MODE ACTIVATED - Real trades will be executed")
	fmt.Println()

	return nil
}

// printLiveModeWarningBanner prints LIVE mode warning banner.
func printLiveModeWarningBanner() {
	banner := `
╔═══════════════════════════════════════════════════════════════════╗
║                                                                   ║
║                    ⚠️  LIVE MODE WARNING ⚠️                        ║
║                                                                   ║
║              REAL TRADES WILL BE EXECUTED                         ║
║              REAL FUNDS ARE AT RISK                               ║
║                                                                   ║
║  This bot will:                                                   ║
║  - Place REAL orders on exchanges (AscendEX, Mt Pelerin)          ║
║  - Move REAL funds between exchanges                              ║
║  - Execute trades automatically based on detected opportunities   ║
║                                                                   ║
║  Safety features enabled:                                         ║
║  - Trading limits enforced                                        ║
║  - Balance snapshots before/after trades                          ║
║  - Automatic SAFE MODE on anomalies                               ║
║  - Comprehensive audit logging                                    ║
║                                                                   ║
║  DISCLAIMER (MiCA Compliance):                                    ║
║  - This is NOT financial advice                                   ║
║  - This bot does NOT custody your funds                           ║
║  - You retain full control of your exchange accounts              ║
║  - Trading involves risk - you may lose capital                   ║
║                                                                   ║
║  Press Ctrl+C NOW to cancel if you're not sure                    ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
`
	fmt.Println(banner)

	log.Warn().Msg("LIVE mode warning displayed to user")
}

// runCountdownWithAbort runs countdown with Ctrl+C abort option.
func runCountdownWithAbort(seconds int) error {
	// Setup signal handler for Ctrl+C
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM)
	defer signal.Stop(sigChan)

	// Setup countdown context
	ctx, cancel := context.WithTimeout(context.Background(), time.Duration(seconds)*time.Second)
	defer cancel()

	fmt.Printf("\nStarting LIVE mode in %d seconds...\n", seconds)
	fmt.Println("Press Ctrl+C to cancel")
	fmt.Println()

	// Countdown loop
	ticker := time.NewTicker(1 * time.Second)
	defer ticker.Stop()

	remaining := seconds

	for {
		select {
		case <-sigChan:
			// User pressed Ctrl+C - abort
			fmt.Println()
			fmt.Println("⛔ LIVE mode activation CANCELLED by user")
			log.Info().Msg("LIVE mode activation cancelled by user (Ctrl+C)")
			return fmt.Errorf("user cancelled LIVE mode activation")

		case <-ctx.Done():
			// Countdown completed
			return nil

		case <-ticker.C:
			// Print countdown
			if remaining > 0 {
				fmt.Printf("⏱  %d seconds remaining... (Ctrl+C to cancel)\n", remaining)
				remaining--
			}
		}
	}
}

// ValidateLiveModePrerequisites validates that all requirements for LIVE mode are met.
func ValidateLiveModePrerequisites() error {
	// Check 1: API credentials present
	requiredEnvVars := []string{
		"ASCENDEX_API_KEY",
		"ASCENDEX_API_SECRET",
		"MTPELERIN_API_KEY",
		"MTPELERIN_API_SECRET",
		"TELEGRAM_BOT_TOKEN",
	}

	for _, envVar := range requiredEnvVars {
		if os.Getenv(envVar) == "" {
			return fmt.Errorf("missing required environment variable: %s", envVar)
		}
	}

	log.Info().Msg("LIVE mode prerequisites: API credentials validated")

	// Additional checks will be added in later stories:
	// - Exchange connectivity test
	// - Balance verification
	// - Trading limits validation

	return nil
}
```

**Unit Tests: internal/control/mode_validator_test.go**

```go
package control

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestValidateLiveModePrerequisites(t *testing.T) {
	// Save original env vars
	originalEnv := make(map[string]string)
	requiredVars := []string{
		"ASCENDEX_API_KEY",
		"ASCENDEX_API_SECRET",
		"MTPELERIN_API_KEY",
		"MTPELERIN_API_SECRET",
		"TELEGRAM_BOT_TOKEN",
	}

	for _, envVar := range requiredVars {
		originalEnv[envVar] = os.Getenv(envVar)
	}

	// Cleanup
	defer func() {
		for envVar, value := range originalEnv {
			if value == "" {
				os.Unsetenv(envVar)
			} else {
				os.Setenv(envVar, value)
			}
		}
	}()

	t.Run("all credentials present", func(t *testing.T) {
		// Set all required env vars
		for _, envVar := range requiredVars {
			os.Setenv(envVar, "test-value")
		}

		err := ValidateLiveModePrerequisites()
		assert.NoError(t, err)
	})

	t.Run("missing ASCENDEX_API_KEY", func(t *testing.T) {
		// Set all except one
		for _, envVar := range requiredVars {
			os.Setenv(envVar, "test-value")
		}
		os.Unsetenv("ASCENDEX_API_KEY")

		err := ValidateLiveModePrerequisites()
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "ASCENDEX_API_KEY")
	})

	t.Run("all missing", func(t *testing.T) {
		// Unset all
		for _, envVar := range requiredVars {
			os.Unsetenv(envVar)
		}

		err := ValidateLiveModePrerequisites()
		assert.Error(t, err)
	})
}
```

### Mode Transition Logging

**Create internal/audit/mode_logger.go:**

```go
// internal/audit/mode_logger.go
package audit

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

// ModeTransition represents a mode change event.
type ModeTransition struct {
	OldMode   config.TradingMode
	NewMode   config.TradingMode
	Reason    string // "config_edit", "cli_override", "restart"
	Timestamp time.Time
	UserAction string // Description of user action
}

// ModeLogger logs mode transitions for audit trail.
type ModeLogger struct {
	repo storage.Querier
}

// NewModeLogger creates a new mode logger.
func NewModeLogger(repo storage.Querier) *ModeLogger {
	return &ModeLogger{
		repo: repo,
	}
}

// LogModeTransition logs a mode transition to database and structured logs.
func (ml *ModeLogger) LogModeTransition(
	ctx context.Context,
	transition ModeTransition,
) error {
	// Structured log
	log.Info().
		Str("old_mode", transition.OldMode.String()).
		Str("new_mode", transition.NewMode.String()).
		Str("reason", transition.Reason).
		Str("user_action", transition.UserAction).
		Time("timestamp", transition.Timestamp).
		Msg("mode transition")

	// CRITICAL: Log to incidents table for LIVE mode transitions
	if transition.NewMode.IsLive() {
		if err := ml.logLiveModeIncident(ctx, transition); err != nil {
			log.Error().Err(err).Msg("failed to log LIVE mode incident")
			// Continue anyway - structured log is already written
		}
	}

	return nil
}

// logLiveModeIncident logs LIVE mode activation as incident.
func (ml *ModeLogger) logLiveModeIncident(
	ctx context.Context,
	transition ModeTransition,
) error {
	// Prepare context JSON
	contextData := map[string]interface{}{
		"old_mode":    transition.OldMode.String(),
		"new_mode":    transition.NewMode.String(),
		"reason":      transition.Reason,
		"user_action": transition.UserAction,
		"timestamp":   transition.Timestamp,
	}

	contextJSON, err := json.Marshal(contextData)
	if err != nil {
		return fmt.Errorf("marshaling context: %w", err)
	}

	// Create incident
	incident := storage.CreateIncidentParams{
		ID:        uuid.New(),
		Level:     "warning", // LIVE mode is high-risk, log as warning
		Message:   fmt.Sprintf("LIVE mode activated: %s → %s", transition.OldMode, transition.NewMode),
		Source:    "mode_logger",
		Context:   contextJSON,
		Resolved:  true, // Not an error, just audit trail
		CreatedAt: time.Now(),
	}

	if err := ml.repo.CreateIncident(ctx, incident); err != nil {
		return fmt.Errorf("creating incident: %w", err)
	}

	log.Info().
		Str("incident_id", incident.ID.String()).
		Msg("LIVE mode activation logged to incidents table")

	return nil
}

// GetModeHistory retrieves recent mode transitions from database.
func (ml *ModeLogger) GetModeHistory(
	ctx context.Context,
	limit int,
) ([]storage.Incident, error) {
	incidents, err := ml.repo.GetIncidentsBySource(ctx, storage.GetIncidentsBySourceParams{
		Source: "mode_logger",
		Limit:  int32(limit),
	})
	if err != nil {
		return nil, fmt.Errorf("getting mode history: %w", err)
	}

	return incidents, nil
}
```

### Telegram Notification for LIVE Mode

**Update internal/notifications/telegram.go:**

```go
// internal/notifications/telegram.go
package notifications

import (
	"fmt"
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/rs/zerolog/log"
	tgbotapi "github.com/go-telegram-bot-api/telegram-bot-api/v5"
)

// SendLiveModeActivationNotification sends Telegram notification for LIVE mode.
func (tn *TelegramNotifier) SendLiveModeActivationNotification(
	oldMode config.TradingMode,
	newMode config.TradingMode,
	cfg *config.Config,
) error {
	// Build message
	message := fmt.Sprintf(`🚨 *LIVE MODE ACTIVATED*

*Mode Transition:*
%s → %s

*Configuration:*
• Max Trades/Day: %d
• Max Amount/Trade: $%.2f
• Max Total Exposure: $%.2f

*Timestamp:* %s

*WARNING:* Real trades will now be executed on exchanges.

Monitor dashboard: http://127.0.0.1:8080
`,
		oldMode.String(),
		newMode.String(),
		cfg.MaxTradesPerDay,
		cfg.MaxAmountPerTradeUSD,
		cfg.MaxTotalExposureUSD,
		time.Now().Format(time.RFC3339),
	)

	// Send message
	msg := tgbotapi.NewMessage(tn.chatID, message)
	msg.ParseMode = "Markdown"

	if _, err := tn.bot.Send(msg); err != nil {
		log.Error().Err(err).Msg("failed to send LIVE mode Telegram notification")
		return fmt.Errorf("sending Telegram notification: %w", err)
	}

	log.Info().
		Str("old_mode", oldMode.String()).
		Str("new_mode", newMode.String()).
		Msg("LIVE mode Telegram notification sent")

	return nil
}
```

### Dashboard Mode Indicator

**Update web/static/index.html:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bot_Abritage Dashboard</title>
    <style>
        /* Existing styles... */

        .mode-badge {
            display: inline-block;
            padding: 8px 16px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 14px;
            text-transform: uppercase;
            margin-left: 10px;
        }

        .mode-badge.dry-run {
            background-color: #95a5a6;
            color: white;
        }

        .mode-badge.paper {
            background-color: #f39c12;
            color: white;
        }

        .mode-badge.live {
            background-color: #e74c3c;
            color: white;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        .live-warning {
            background-color: #fdecea;
            border: 2px solid #e74c3c;
            padding: 15px;
            margin: 15px 0;
            border-radius: 4px;
            display: none;
        }

        .live-warning.active {
            display: block;
        }

        .live-warning h3 {
            color: #e74c3c;
            margin-top: 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>
            bot_Abritage Dashboard
            <span id="modeBadge" class="mode-badge dry-run">DRY-RUN</span>
        </h1>

        <!-- LIVE Mode Warning -->
        <div id="liveWarning" class="live-warning">
            <h3>⚠️ LIVE MODE Active - Real Trading Enabled</h3>
            <p><strong>Real funds are at risk.</strong> All trades are executed on exchanges.</p>
            <p>Monitor closely and use emergency stop if needed.</p>
        </div>

        <!-- Existing dashboard content... -->
    </div>

    <script>
        async function updateDashboard() {
            try {
                const response = await fetch('/api/status');
                const data = await response.json();

                // Update mode badge
                const modeBadge = document.getElementById('modeBadge');
                const liveWarning = document.getElementById('liveWarning');

                modeBadge.textContent = data.mode.toUpperCase();
                modeBadge.className = 'mode-badge ' + data.mode;

                // Show/hide LIVE warning
                if (data.mode === 'live') {
                    liveWarning.classList.add('active');
                } else {
                    liveWarning.classList.remove('active');
                }

                // Update other dashboard elements...
            } catch (error) {
                console.error('Failed to update dashboard:', error);
            }
        }

        // Update every 2 seconds
        setInterval(updateDashboard, 2000);
        updateDashboard(); // Initial load
    </script>
</body>
</html>
```

### Configuration File Mode Update

**Update ~/.bot-abritage/config.yaml:**

```yaml
# Trading mode: dry-run | paper | live
# - dry-run: Simulate trades without execution (DEFAULT)
# - paper: Realistic simulation with delays/slippage
# - live: REAL TRADES - Use with caution
mode: dry-run

# Trading limits
max_trades_per_day: 10
max_amount_per_trade_usd: 250.0
max_total_exposure_usd: 1000.0

# API settings
api_timeout_seconds: 5
heartbeat_interval_sec: 10

# CRITICAL: To activate LIVE mode:
# 1. Change mode to "live" above
# 2. Save this file
# 3. Restart daemon: botctl stop && botctl start
# 4. Confirm LIVE mode warning (5-second countdown)
# 5. Monitor dashboard closely
```

### Integration Tests

**Create tests/integration/mode_transition_test.go:**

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

	"github.com/marcel/bot_Abritage/internal/config"
)

func TestModeTransition_DryRunToLive(t *testing.T) {
	// Setup test system
	system := setupTestSystem(t)
	defer system.Shutdown()

	// Verify initial mode is dry-run
	status := system.GetStatus()
	assert.Equal(t, "dry-run", status.Mode)

	// Transition to LIVE mode
	err := system.SetMode(config.ModeLive)
	require.NoError(t, err)

	// Verify mode changed
	status = system.GetStatus()
	assert.Equal(t, "live", status.Mode)

	// Verify incident logged
	incidents := system.GetIncidents()
	require.NotEmpty(t, incidents)

	liveIncident := findIncidentBySource(incidents, "mode_logger")
	require.NotNil(t, liveIncident)
	assert.Equal(t, "warning", liveIncident.Level)
	assert.Contains(t, liveIncident.Message, "LIVE mode activated")
}

func TestCLIModeOverride_DryRun(t *testing.T) {
	// Setup with config mode = live
	system := setupTestSystemWithConfig(t, config.ModeLive)
	defer system.Shutdown()

	// Start with CLI override --dry-run
	err := system.StartWithCLIOverride("dry-run")
	require.NoError(t, err)

	// Verify mode is dry-run (CLI override wins)
	status := system.GetStatus()
	assert.Equal(t, "dry-run", status.Mode)
}

func TestLiveModeWarning_Countdown(t *testing.T) {
	// This test is difficult to automate (requires user interaction)
	// Manual testing required for countdown and Ctrl+C abort
	t.Skip("manual testing required for countdown")
}

func TestModeTransitionLogging(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	// Transition modes
	system.SetMode(config.ModePaper)
	time.Sleep(100 * time.Millisecond)
	system.SetMode(config.ModeLive)

	// Verify mode history
	history, err := system.GetModeHistory(10)
	require.NoError(t, err)
	require.Len(t, history, 2)

	// Verify transitions logged
	assert.Contains(t, history[0].Message, "paper")
	assert.Contains(t, history[1].Message, "live")
}
```

### Testing Instructions

**Manual Testing:**

```bash
# Test 1: Default mode (dry-run)
botctl start
# Expected: Bot starts in dry-run mode
# Expected: Dashboard shows grey "DRY-RUN" badge

# Test 2: Config file mode
vim ~/.bot-abritage/config.yaml
# Change: mode: live
botctl start
# Expected: LIVE mode warning banner displayed
# Expected: 5-second countdown with Ctrl+C instructions
# Expected: After countdown, bot starts in LIVE mode
# Expected: Dashboard shows red "LIVE" badge with pulse animation
# Expected: Telegram notification sent

# Test 3: Ctrl+C abort during countdown
botctl start
# Press Ctrl+C during countdown
# Expected: "LIVE mode activation CANCELLED by user"
# Expected: Bot does NOT start

# Test 4: CLI override (--dry-run)
# With config.yaml mode: live
botctl start --dry-run
# Expected: Bot starts in dry-run mode (CLI override)
# Expected: No countdown (not LIVE mode)
# Expected: Dashboard shows grey "DRY-RUN" badge

# Test 5: CLI override (--live)
# With config.yaml mode: dry-run
botctl start --live
# Expected: LIVE mode warning and countdown
# Expected: Bot starts in LIVE mode after countdown
# Expected: Telegram notification sent

# Test 6: Invalid mode in config
vim ~/.bot-abritage/config.yaml
# Change: mode: invalid
botctl start
# Expected: Error "invalid mode in config file"
# Expected: Bot does NOT start

# Test 7: Mutually exclusive flags
botctl start --dry-run --live
# Expected: Error "only one mode flag can be specified"

# Test 8: Mode persistence
botctl start --live
# Confirm countdown
# Wait for bot to start
botctl status
# Expected: Mode shows "live"
# Restart bot
botctl stop && botctl start
# Expected: Mode still "live" (but requires countdown again)

# Test 9: Mode transition logging
botctl start --paper
# Check logs
cat ~/.bot-abritage/logs/bot.log | grep "mode transition"
# Expected: Log entry with old_mode=dry-run, new_mode=paper

# Test 10: Dashboard mode indicator
# Start bot in different modes and check dashboard
botctl start --dry-run
# Open: http://127.0.0.1:8080
# Expected: Grey badge "DRY-RUN"
botctl stop && botctl start --live
# Expected: Red pulsing badge "LIVE"
# Expected: Warning banner visible
```

**Unit Tests:**

```bash
# Run mode validation tests
go test -v ./internal/config/...

# Run mode validator tests
go test -v ./internal/control/...

# Run with coverage
go test -coverprofile=coverage.out ./internal/config/... ./internal/control/...
go tool cover -html=coverage.out

# Expected coverage: >90%
```

### Security Considerations

**CRITICAL Security Requirements:**

1. **Explicit LIVE Mode Activation:**
   - NEVER auto-transition to LIVE mode
   - ALWAYS require config file edit + restart
   - ALWAYS show warning and countdown
   - ALWAYS allow Ctrl+C abort

2. **Mode Precedence (Security):**
   - CLI `--dry-run` ALWAYS wins (safety override)
   - Config file second priority
   - Default to dry-run if nothing specified

3. **LIVE Mode Safeguards:**
   - 5-second countdown (time to abort)
   - Warning banner (clear communication)
   - Telegram notification (remote awareness)
   - Incident logging (audit trail)
   - Prerequisites validation (API keys, etc.)

4. **MiCA Compliance Disclaimers:**
   - "This is NOT financial advice"
   - "This bot does NOT custody your funds"
   - "Trading involves risk"
   - Display in LIVE mode warning banner

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Auto-switch to LIVE
if someCondition {
    mode = ModeLive  // DANGEROUS!
}

// ❌ WRONG - No countdown
if mode.IsLive() {
    // Start trading immediately - NO WARNING!
}

// ❌ WRONG - Silent mode change
cfg.Mode = ModeLive  // No log, no notification

// ❌ WRONG - Allow LIVE without prerequisites
if mode.IsLive() {
    // Start without checking API keys - WILL FAIL!
}
```

**Correct Patterns:**

```go
// ✅ CORRECT - Explicit LIVE activation with countdown
if cfg.Mode.IsLive() {
    if err := ShowLiveModeWarning(); err != nil {
        return err  // User aborted
    }
}

// ✅ CORRECT - Mode transition logging
modeLogger.LogModeTransition(ctx, ModeTransition{
    OldMode: oldMode,
    NewMode: newMode,
    Reason: "config_edit",
})

// ✅ CORRECT - Validate prerequisites before LIVE
if cfg.Mode.IsLive() {
    if err := ValidateLiveModePrerequisites(); err != nil {
        return fmt.Errorf("LIVE mode prerequisites not met: %w", err)
    }
}

// ✅ CORRECT - CLI safety override
if flagDryRun {
    cfg.Mode = ModeDryRun  // Always respect --dry-run flag
}
```

### Critical Go Patterns (Financial Safety)

**🚨 MODE TRANSITION GOLDEN RULES:**

1. **NEVER auto-switch to LIVE** → Always require explicit user action
2. **NEVER skip countdown** → Always show 5-second warning with abort option
3. **ALWAYS log mode changes** → Audit trail for forensics
4. **ALWAYS notify Telegram** → Remote awareness of LIVE activation
5. **ALWAYS validate prerequisites** → API keys, balances, connectivity
6. **ALWAYS allow Ctrl+C abort** → User can cancel during countdown
7. **ALWAYS CLI override wins** → `--dry-run` flag takes priority
8. **ALWAYS default to dry-run** → Safe mode if nothing specified

### References

**Story Source:**
- Epic 3, Story 3.3: `_bmad-output/planning-artifacts/epics.md` lines 1007-1032

**Functional Requirements:**
- **FR14:** Mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Logging trades dry-run identique LIVE avec flag dry_run: true
- **FR16:** Désactivation explicite dry-run pour passer en LIVE

**Non-Functional Requirements:**
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)
- **NFR-COMP-3:** Disclaimers MiCA (pas conseil financier, pas custody)

**Architecture Requirements:**
- **ARCH-3:** CLI Framework Cobra+Viper (configuration management)
- **ARCH-15:** zerolog structured logging (mode transitions)

**Dependencies:**
- Story 1.3: Configuration file generation & validation
- Story 2.4: System state persistence (mode storage)
- Story 6.4: Incident logging (mode transition audit)
- Story 7.2: Telegram notifications (LIVE mode alert)

**Project Context:**
- Mode validation patterns: `_bmad-output/project-context.md`
- Go conventions and error handling
- Financial safety rules

**External Documentation:**
- [MiCA Regulation Overview](https://ec.europa.eu/info/law/better-regulation/have-your-say/initiatives/12089-Financial-services-EU-regulatory-framework-for-crypto-assets_en)
- [Go Context Package](https://pkg.go.dev/context)
- [Cobra CLI Framework](https://github.com/spf13/cobra)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/config/mode.go (mode enum, validation)
- internal/config/mode_test.go (mode validation tests)
- internal/config/config.go (mode loading with CLI override)
- internal/control/mode_validator.go (LIVE warning, countdown)
- internal/control/mode_validator_test.go (countdown tests)
- internal/audit/mode_logger.go (mode transition logging)
- internal/notifications/telegram.go (LIVE mode notification)
- cmd/botctl/commands/start.go (updated with mode flags)
- web/static/index.html (updated with mode badge)
- tests/integration/mode_transition_test.go (integration tests)
- ~/.bot-abritage/config.yaml (updated with mode documentation)
