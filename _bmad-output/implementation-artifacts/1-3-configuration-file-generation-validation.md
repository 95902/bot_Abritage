# Story 1.3: Configuration File Generation & Validation

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to generate and validate a configuration file,
So that I can define trading limits and bot behavior.

## Acceptance Criteria

**Given** I run `botctl init`
**When** the configuration wizard completes
**Then** a YAML file is created at `~/.bot-abritage/config.yaml`

**Given** the config file exists
**When** I open `~/.bot-abritage/config.yaml`
**Then** I see all required fields with default values:
- `max_trades_per_day` (default: 10)
- `max_amount_per_trade_usd` (default: 250)
- `max_total_exposure_usd` (default: 1000)
- `mode` (default: "dry-run")
- `api_timeout_seconds` (default: 5)

**Given** I manually edit the config file with invalid values (e.g., negative numbers)
**When** I start the bot with `botctl start`
**Then** the bot refuses to start and displays clear validation error messages

**Given** I edit the config with valid values
**When** I start the bot
**Then** the bot starts successfully using the configured values

**And** Config validation checks include: positive numbers for limits, valid mode enum (dry-run/paper/live), timeout within range (1-30s)

## Tasks / Subtasks

- [ ] Implement configuration wizard in botctl init (AC: #1, #2)
  - [ ] Create interactive prompts for all config fields
  - [ ] Display default values with [brackets]
  - [ ] Allow user to accept defaults by pressing Enter
  - [ ] Validate inputs during wizard
  - [ ] Save configuration to ~/.bot-abritage/config.yaml

- [ ] Create Config struct with all fields (AC: #2)
  - [ ] Define complete Config struct in internal/config/types.go
  - [ ] Add mapstructure tags for Viper integration
  - [ ] Add json tags for potential API usage
  - [ ] Include all required fields from FR2-FR6

- [ ] Implement configuration validation (AC: #3, #4, #5)
  - [ ] Create internal/config/validator.go
  - [ ] Validate max_trades_per_day > 0
  - [ ] Validate max_amount_per_trade_usd > 0
  - [ ] Validate max_total_exposure_usd >= max_amount_per_trade_usd
  - [ ] Validate mode enum: "dry-run", "paper", or "live"
  - [ ] Validate api_timeout_seconds: 1-30 seconds
  - [ ] Validate dashboard_port: 1024-65535 (unprivileged ports)
  - [ ] Return clear, actionable error messages

- [ ] Create default configuration file (AC: #2)
  - [ ] Generate YAML with sensible defaults
  - [ ] Include comments explaining each field
  - [ ] Add warning about editing values
  - [ ] Ensure proper YAML formatting

- [ ] Integrate validation with botctl start (AC: #3, #4)
  - [ ] Load config before daemon starts
  - [ ] Run validation checks
  - [ ] Exit with error code 1 if invalid
  - [ ] Display helpful error messages
  - [ ] Log validation failures

- [ ] Add validation unit tests
  - [ ] Test valid configurations pass
  - [ ] Test invalid values are rejected
  - [ ] Test boundary conditions (min/max values)
  - [ ] Test mode enum validation
  - [ ] Test error message clarity

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements configuration management architecture:
- **ARCH-3:** CLI Framework (Cobra + Viper)
- **FR2:** User #0 can initialize configuration via `bot init` command
- **FR3:** User #0 defines max trades per day (10 default)
- **FR4:** User #0 defines max amount per trade ($250 default)
- **FR6:** Bot respects limits (validated before execution)

See: `_bmad-output/planning-artifacts/architecture.md` and `epics.md` lines 543-575.

### Complete Config Struct

**internal/config/types.go (UPDATED)**

```go
package config

import "time"

// Current holds the loaded configuration
var Current Config

// ConfigFile path (set via CLI flag)
var ConfigFile string

// Debug enables debug logging
var Debug bool

// Config represents the complete bot configuration
type Config struct {
	// Trading Limits (FR3, FR4, FR6)
	MaxTradesPerDay      int `mapstructure:"max_trades_per_day" json:"max_trades_per_day"`
	MaxAmountPerTradeUSD int `mapstructure:"max_amount_per_trade_usd" json:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD  int `mapstructure:"max_total_exposure_usd" json:"max_total_exposure_usd"`

	// Operating Mode (FR2)
	Mode string `mapstructure:"mode" json:"mode"` // "dry-run", "paper", "live"

	// API Settings (FR6)
	APITimeoutSeconds int `mapstructure:"api_timeout_seconds" json:"api_timeout_seconds"`

	// Dashboard (FR8)
	DashboardPort int  `mapstructure:"dashboard_port" json:"dashboard_port"`
	DashboardHost string `mapstructure:"dashboard_host" json:"dashboard_host"`

	// Logging
	LogLevel  string `mapstructure:"log_level" json:"log_level"`
	LogFormat string `mapstructure:"log_format" json:"log_format"` // "json" or "text"

	// Price Monitoring (FR5)
	PriceCheckIntervalSeconds int     `mapstructure:"price_check_interval_seconds" json:"price_check_interval_seconds"`
	MinSpreadPercent          float64 `mapstructure:"min_spread_percent" json:"min_spread_percent"`

	// Circuit Breaker (NFR-REL-2)
	CircuitBreakerThreshold int `mapstructure:"circuit_breaker_threshold" json:"circuit_breaker_threshold"`
	SafeModeEnabled         bool `mapstructure:"safe_mode_enabled" json:"safe_mode_enabled"`

	// Notifications (optional)
	TelegramEnabled bool `mapstructure:"telegram_enabled" json:"telegram_enabled"`
}

// Default returns a Config with sensible defaults
func Default() Config {
	return Config{
		// Trading Limits
		MaxTradesPerDay:      10,
		MaxAmountPerTradeUSD: 250,
		MaxTotalExposureUSD:  1000,

		// Operating Mode
		Mode: "dry-run",

		// API Settings
		APITimeoutSeconds: 5,

		// Dashboard
		DashboardPort: 8080,
		DashboardHost: "127.0.0.1",

		// Logging
		LogLevel:  "info",
		LogFormat: "json",

		// Price Monitoring
		PriceCheckIntervalSeconds: 5,
		MinSpreadPercent:          0.5,

		// Circuit Breaker
		CircuitBreakerThreshold: 3,
		SafeModeEnabled:         true,

		// Notifications
		TelegramEnabled: false,
	}
}

// ValidModes returns the list of valid operating modes
func ValidModes() []string {
	return []string{"dry-run", "paper", "live"}
}

// ValidLogLevels returns the list of valid log levels
func ValidLogLevels() []string {
	return []string{"debug", "info", "warn", "error"}
}

// ValidLogFormats returns the list of valid log formats
func ValidLogFormats() []string {
	return []string{"json", "text"}
}
```

### Configuration Validator

**internal/config/validator.go (NEW)**

```go
package config

import (
	"fmt"
	"strings"
)

// ValidationError represents a configuration validation error
type ValidationError struct {
	Field   string
	Value   interface{}
	Message string
}

func (e ValidationError) Error() string {
	return fmt.Sprintf("config validation failed [%s]: %s (got: %v)", e.Field, e.Message, e.Value)
}

// Validate checks if the configuration is valid
func (c Config) Validate() error {
	var errors []ValidationError

	// Validate trading limits
	if c.MaxTradesPerDay <= 0 {
		errors = append(errors, ValidationError{
			Field:   "max_trades_per_day",
			Value:   c.MaxTradesPerDay,
			Message: "must be greater than 0",
		})
	}

	if c.MaxAmountPerTradeUSD <= 0 {
		errors = append(errors, ValidationError{
			Field:   "max_amount_per_trade_usd",
			Value:   c.MaxAmountPerTradeUSD,
			Message: "must be greater than 0",
		})
	}

	if c.MaxTotalExposureUSD <= 0 {
		errors = append(errors, ValidationError{
			Field:   "max_total_exposure_usd",
			Value:   c.MaxTotalExposureUSD,
			Message: "must be greater than 0",
		})
	}

	// Validate exposure >= trade amount
	if c.MaxTotalExposureUSD < c.MaxAmountPerTradeUSD {
		errors = append(errors, ValidationError{
			Field:   "max_total_exposure_usd",
			Value:   c.MaxTotalExposureUSD,
			Message: fmt.Sprintf("must be >= max_amount_per_trade_usd (%d)", c.MaxAmountPerTradeUSD),
		})
	}

	// Validate mode enum
	if !isValidMode(c.Mode) {
		errors = append(errors, ValidationError{
			Field:   "mode",
			Value:   c.Mode,
			Message: fmt.Sprintf("must be one of: %s", strings.Join(ValidModes(), ", ")),
		})
	}

	// Validate API timeout range
	if c.APITimeoutSeconds < 1 || c.APITimeoutSeconds > 30 {
		errors = append(errors, ValidationError{
			Field:   "api_timeout_seconds",
			Value:   c.APITimeoutSeconds,
			Message: "must be between 1 and 30 seconds",
		})
	}

	// Validate dashboard port (unprivileged ports)
	if c.DashboardPort < 1024 || c.DashboardPort > 65535 {
		errors = append(errors, ValidationError{
			Field:   "dashboard_port",
			Value:   c.DashboardPort,
			Message: "must be between 1024 and 65535 (unprivileged ports)",
		})
	}

	// Validate dashboard host (security: localhost only)
	if c.DashboardHost != "127.0.0.1" && c.DashboardHost != "localhost" {
		errors = append(errors, ValidationError{
			Field:   "dashboard_host",
			Value:   c.DashboardHost,
			Message: "must be 127.0.0.1 or localhost (security: local access only)",
		})
	}

	// Validate log level
	if !isValidLogLevel(c.LogLevel) {
		errors = append(errors, ValidationError{
			Field:   "log_level",
			Value:   c.LogLevel,
			Message: fmt.Sprintf("must be one of: %s", strings.Join(ValidLogLevels(), ", ")),
		})
	}

	// Validate log format
	if !isValidLogFormat(c.LogFormat) {
		errors = append(errors, ValidationError{
			Field:   "log_format",
			Value:   c.LogFormat,
			Message: fmt.Sprintf("must be one of: %s", strings.Join(ValidLogFormats(), ", ")),
		})
	}

	// Validate price check interval
	if c.PriceCheckIntervalSeconds < 1 || c.PriceCheckIntervalSeconds > 60 {
		errors = append(errors, ValidationError{
			Field:   "price_check_interval_seconds",
			Value:   c.PriceCheckIntervalSeconds,
			Message: "must be between 1 and 60 seconds",
		})
	}

	// Validate min spread percent
	if c.MinSpreadPercent < 0 || c.MinSpreadPercent > 100 {
		errors = append(errors, ValidationError{
			Field:   "min_spread_percent",
			Value:   c.MinSpreadPercent,
			Message: "must be between 0 and 100",
		})
	}

	// Validate circuit breaker threshold
	if c.CircuitBreakerThreshold < 1 || c.CircuitBreakerThreshold > 10 {
		errors = append(errors, ValidationError{
			Field:   "circuit_breaker_threshold",
			Value:   c.CircuitBreakerThreshold,
			Message: "must be between 1 and 10",
		})
	}

	// Return combined errors
	if len(errors) > 0 {
		return NewMultiValidationError(errors)
	}

	return nil
}

// MultiValidationError represents multiple validation errors
type MultiValidationError struct {
	Errors []ValidationError
}

func NewMultiValidationError(errors []ValidationError) *MultiValidationError {
	return &MultiValidationError{Errors: errors}
}

func (e *MultiValidationError) Error() string {
	var sb strings.Builder
	sb.WriteString(fmt.Sprintf("configuration validation failed with %d error(s):\n", len(e.Errors)))
	for i, err := range e.Errors {
		sb.WriteString(fmt.Sprintf("  %d. %s\n", i+1, err.Error()))
	}
	return sb.String()
}

// Helper functions
func isValidMode(mode string) bool {
	for _, valid := range ValidModes() {
		if mode == valid {
			return true
		}
	}
	return false
}

func isValidLogLevel(level string) bool {
	for _, valid := range ValidLogLevels() {
		if level == valid {
			return true
		}
	}
	return false
}

func isValidLogFormat(format string) bool {
	for _, valid := range ValidLogFormats() {
		if format == valid {
			return true
		}
	}
	return false
}
```

### Configuration Wizard Implementation

**cmd/botctl/commands/init.go (UPDATED)**

```go
package commands

import (
	"bufio"
	"fmt"
	"os"
	"strconv"
	"strings"

	"github.com/spf13/cobra"
	"github.com/spf13/viper"
	"github.com/marcel/bot_Abritage/internal/config"
)

var InitCmd = &cobra.Command{
	Use:   "init",
	Short: "Initialize bot_Abritage configuration",
	Long: `Interactive configuration wizard for bot_Abritage.

This command will guide you through setting up:
  - Trading limits (max trades, amounts, exposure)
  - Operating mode (dry-run, paper, live)
  - API timeouts and connection settings

Configuration will be saved to: ~/.bot-abritage/config.yaml

⚠️  IMPORTANT: This wizard creates the config file with trading limits.
    API credentials must be set separately in ~/.bot-abritage/.env`,
	RunE: runInitWizard,
}

func runInitWizard(cmd *cobra.Command, args []string) error {
	reader := bufio.NewReader(os.Stdin)

	fmt.Println("╔═══════════════════════════════════════════════════╗")
	fmt.Println("║   bot_Abritage Configuration Wizard              ║")
	fmt.Println("╚═══════════════════════════════════════════════════╝")
	fmt.Println()
	fmt.Println("This wizard will help you set up your trading bot.")
	fmt.Println("Press Enter to accept default values shown in [brackets].")
	fmt.Println()

	// Start with defaults
	cfg := config.Default()

	// Trading Limits Section
	fmt.Println("━━━ Trading Limits ━━━")
	fmt.Println()

	// Max trades per day
	maxTrades, err := promptInt(reader, "Max trades per day", cfg.MaxTradesPerDay, 1, 100)
	if err != nil {
		return fmt.Errorf("prompting max trades: %w", err)
	}
	cfg.MaxTradesPerDay = maxTrades

	// Max amount per trade
	maxAmount, err := promptInt(reader, "Max amount per trade (USD)", cfg.MaxAmountPerTradeUSD, 1, 10000)
	if err != nil {
		return fmt.Errorf("prompting max amount: %w", err)
	}
	cfg.MaxAmountPerTradeUSD = maxAmount

	// Max total exposure
	maxExposure, err := promptInt(reader, "Max total exposure (USD)", cfg.MaxTotalExposureUSD, maxAmount, 100000)
	if err != nil {
		return fmt.Errorf("prompting max exposure: %w", err)
	}
	cfg.MaxTotalExposureUSD = maxExposure

	fmt.Println()
	fmt.Println("━━━ Operating Mode ━━━")
	fmt.Println()
	fmt.Println("Available modes:")
	fmt.Println("  dry-run: Simulate trades without executing (recommended for testing)")
	fmt.Println("  paper:   Execute trades with fake money (practice trading)")
	fmt.Println("  live:    Execute real trades with real money (⚠️  USE WITH CAUTION)")
	fmt.Println()

	mode, err := promptEnum(reader, "Operating mode", cfg.Mode, config.ValidModes())
	if err != nil {
		return fmt.Errorf("prompting mode: %w", err)
	}
	cfg.Mode = mode

	// Warning for live mode
	if mode == "live" {
		fmt.Println()
		fmt.Println("⚠️  WARNING: You selected LIVE mode!")
		fmt.Println("   This will execute REAL trades with REAL money.")
		fmt.Println("   Please ensure you understand the risks.")
		fmt.Println()
		confirm, err := promptConfirm(reader, "Are you sure you want to use LIVE mode?", false)
		if err != nil {
			return fmt.Errorf("confirming live mode: %w", err)
		}
		if !confirm {
			fmt.Println("Switching to dry-run mode for safety.")
			cfg.Mode = "dry-run"
		}
	}

	fmt.Println()
	fmt.Println("━━━ API Settings ━━━")
	fmt.Println()

	apiTimeout, err := promptInt(reader, "API timeout (seconds)", cfg.APITimeoutSeconds, 1, 30)
	if err != nil {
		return fmt.Errorf("prompting API timeout: %w", err)
	}
	cfg.APITimeoutSeconds = apiTimeout

	fmt.Println()
	fmt.Println("━━━ Dashboard Settings ━━━")
	fmt.Println()

	dashboardPort, err := promptInt(reader, "Dashboard port", cfg.DashboardPort, 1024, 65535)
	if err != nil {
		return fmt.Errorf("prompting dashboard port: %w", err)
	}
	cfg.DashboardPort = dashboardPort

	fmt.Println()
	fmt.Println("━━━ Advanced Settings ━━━")
	fmt.Println()

	// Price check interval
	priceInterval, err := promptInt(reader, "Price check interval (seconds)", cfg.PriceCheckIntervalSeconds, 1, 60)
	if err != nil {
		return fmt.Errorf("prompting price interval: %w", err)
	}
	cfg.PriceCheckIntervalSeconds = priceInterval

	// Min spread percent
	minSpread, err := promptFloat(reader, "Minimum spread percent", cfg.MinSpreadPercent, 0, 100)
	if err != nil {
		return fmt.Errorf("prompting min spread: %w", err)
	}
	cfg.MinSpreadPercent = minSpread

	// Log level
	logLevel, err := promptEnum(reader, "Log level", cfg.LogLevel, config.ValidLogLevels())
	if err != nil {
		return fmt.Errorf("prompting log level: %w", err)
	}
	cfg.LogLevel = logLevel

	// Validate configuration
	fmt.Println()
	fmt.Println("━━━ Validation ━━━")
	fmt.Println()
	fmt.Println("Validating configuration...")

	if err := cfg.Validate(); err != nil {
		fmt.Println("❌ Configuration validation failed:")
		fmt.Println(err.Error())
		return fmt.Errorf("invalid configuration")
	}

	fmt.Println("✅ Configuration is valid!")

	// Display summary
	fmt.Println()
	fmt.Println("━━━ Configuration Summary ━━━")
	fmt.Println()
	fmt.Printf("Trading Limits:\n")
	fmt.Printf("  Max trades per day:      %d\n", cfg.MaxTradesPerDay)
	fmt.Printf("  Max amount per trade:    $%d\n", cfg.MaxAmountPerTradeUSD)
	fmt.Printf("  Max total exposure:      $%d\n", cfg.MaxTotalExposureUSD)
	fmt.Printf("\n")
	fmt.Printf("Operating Mode:            %s\n", cfg.Mode)
	fmt.Printf("\n")
	fmt.Printf("API Settings:\n")
	fmt.Printf("  API timeout:             %ds\n", cfg.APITimeoutSeconds)
	fmt.Printf("\n")
	fmt.Printf("Dashboard:\n")
	fmt.Printf("  Port:                    %d\n", cfg.DashboardPort)
	fmt.Printf("  Host:                    %s\n", cfg.DashboardHost)
	fmt.Printf("\n")
	fmt.Printf("Advanced:\n")
	fmt.Printf("  Price check interval:    %ds\n", cfg.PriceCheckIntervalSeconds)
	fmt.Printf("  Min spread percent:      %.2f%%\n", cfg.MinSpreadPercent)
	fmt.Printf("  Log level:               %s\n", cfg.LogLevel)
	fmt.Println()

	// Confirm save
	save, err := promptConfirm(reader, "Save configuration?", true)
	if err != nil {
		return fmt.Errorf("confirming save: %w", err)
	}

	if !save {
		fmt.Println("Configuration not saved. Exiting.")
		return nil
	}

	// Save configuration
	if err := config.Save(cfg); err != nil {
		return fmt.Errorf("saving configuration: %w", err)
	}

	configPath, _ := config.ConfigPath()
	fmt.Println()
	fmt.Println("✅ Configuration saved successfully!")
	fmt.Printf("   Location: %s\n", configPath)
	fmt.Println()
	fmt.Println("━━━ Next Steps ━━━")
	fmt.Println()
	fmt.Println("1. Set up API credentials:")
	fmt.Printf("   Copy .env.example to %s/.env\n", mustGetConfigDir())
	fmt.Println("   Edit .env and add your API keys")
	fmt.Println()
	fmt.Println("2. Start the bot:")
	fmt.Println("   botctl start")
	fmt.Println()
	fmt.Println("3. Check status:")
	fmt.Println("   botctl status")
	fmt.Println()

	return nil
}

// promptInt prompts for an integer value with default and range validation
func promptInt(reader *bufio.Reader, prompt string, defaultVal, min, max int) (int, error) {
	for {
		fmt.Printf("%s [%d]: ", prompt, defaultVal)
		input, err := reader.ReadString('\n')
		if err != nil {
			return 0, fmt.Errorf("reading input: %w", err)
		}

		input = strings.TrimSpace(input)
		if input == "" {
			return defaultVal, nil
		}

		value, err := strconv.Atoi(input)
		if err != nil {
			fmt.Printf("❌ Invalid number. Please enter an integer.\n")
			continue
		}

		if value < min || value > max {
			fmt.Printf("❌ Value must be between %d and %d.\n", min, max)
			continue
		}

		return value, nil
	}
}

// promptFloat prompts for a float value with default and range validation
func promptFloat(reader *bufio.Reader, prompt string, defaultVal, min, max float64) (float64, error) {
	for {
		fmt.Printf("%s [%.2f]: ", prompt, defaultVal)
		input, err := reader.ReadString('\n')
		if err != nil {
			return 0, fmt.Errorf("reading input: %w", err)
		}

		input = strings.TrimSpace(input)
		if input == "" {
			return defaultVal, nil
		}

		value, err := strconv.ParseFloat(input, 64)
		if err != nil {
			fmt.Printf("❌ Invalid number. Please enter a decimal number.\n")
			continue
		}

		if value < min || value > max {
			fmt.Printf("❌ Value must be between %.2f and %.2f.\n", min, max)
			continue
		}

		return value, nil
	}
}

// promptEnum prompts for an enum value with validation
func promptEnum(reader *bufio.Reader, prompt, defaultVal string, validValues []string) (string, error) {
	for {
		fmt.Printf("%s [%s]: ", prompt, defaultVal)
		input, err := reader.ReadString('\n')
		if err != nil {
			return "", fmt.Errorf("reading input: %w", err)
		}

		input = strings.TrimSpace(input)
		if input == "" {
			return defaultVal, nil
		}

		// Check if value is valid
		for _, valid := range validValues {
			if input == valid {
				return input, nil
			}
		}

		fmt.Printf("❌ Invalid value. Must be one of: %s\n", strings.Join(validValues, ", "))
	}
}

// promptConfirm prompts for yes/no confirmation
func promptConfirm(reader *bufio.Reader, prompt string, defaultVal bool) (bool, error) {
	defaultStr := "y/N"
	if defaultVal {
		defaultStr = "Y/n"
	}

	for {
		fmt.Printf("%s [%s]: ", prompt, defaultStr)
		input, err := reader.ReadString('\n')
		if err != nil {
			return false, fmt.Errorf("reading input: %w", err)
		}

		input = strings.ToLower(strings.TrimSpace(input))
		if input == "" {
			return defaultVal, nil
		}

		if input == "y" || input == "yes" {
			return true, nil
		}
		if input == "n" || input == "no" {
			return false, nil
		}

		fmt.Printf("❌ Please enter 'y' or 'n'.\n")
	}
}

func mustGetConfigDir() string {
	dir, err := config.ConfigDir()
	if err != nil {
		return "~/.bot-abritage"
	}
	return dir
}
```

### Configuration File Template

**Generated ~/.bot-abritage/config.yaml**

```yaml
# bot_Abritage Configuration File
# Generated by: botctl init
#
# ⚠️  WARNING: This file contains trading limits and bot behavior settings.
#    Incorrect values can lead to unexpected trading behavior or financial loss.
#    Always validate changes before starting the bot.
#
# 💡 TIP: Use environment variables (BOT_* prefix) to override values.
#    Example: export BOT_MODE="paper"

# ━━━ Trading Limits ━━━
# These limits protect you from excessive trading and losses.

# Maximum number of trades executed per day (rolling 24h window)
max_trades_per_day: 10

# Maximum USD amount per single trade
max_amount_per_trade_usd: 250

# Maximum total USD exposure across all open positions
# Must be >= max_amount_per_trade_usd
max_total_exposure_usd: 1000

# ━━━ Operating Mode ━━━
# Determines how trades are executed:
#   dry-run: Simulate trades without execution (safe for testing)
#   paper:   Execute trades with fake money (practice mode)
#   live:    Execute REAL trades with REAL money (⚠️  USE WITH CAUTION)
mode: "dry-run"

# ━━━ API Settings ━━━
# Timeout for exchange API requests (seconds)
# Range: 1-30 seconds
api_timeout_seconds: 5

# ━━━ Dashboard Settings ━━━
# Local web dashboard configuration

# Port for dashboard web server
# Range: 1024-65535 (unprivileged ports)
dashboard_port: 8080

# Host binding (SECURITY: localhost only)
# DO NOT change this unless you understand the security implications
dashboard_host: "127.0.0.1"

# ━━━ Logging ━━━
# Log level: debug, info, warn, error
log_level: "info"

# Log format: json (structured) or text (human-readable)
log_format: "json"

# ━━━ Price Monitoring ━━━
# How often to check prices (seconds)
# Range: 1-60 seconds
price_check_interval_seconds: 5

# Minimum spread percentage to consider for arbitrage
# Range: 0-100 (e.g., 0.5 = 0.5% minimum spread)
min_spread_percent: 0.5

# ━━━ Circuit Breaker ━━━
# Number of consecutive errors before triggering Safe Mode
# Range: 1-10
circuit_breaker_threshold: 3

# Enable Safe Mode (auto-pause after circuit breaker trips)
safe_mode_enabled: true

# ━━━ Notifications ━━━
# Enable Telegram notifications (requires TELEGRAM_* env vars in .env)
telegram_enabled: false
```

### Integration with botctl start

**cmd/botctl/commands/start.go (UPDATED)**

```go
package commands

import (
	"fmt"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/config"
)

var StartCmd = &cobra.Command{
	Use:   "start",
	Short: "Start the bot daemon",
	Long: `Start the bot_Abritage daemon service in the background.

The daemon will:
  - Load configuration from config.yaml
  - Validate all settings
  - Verify API credentials
  - Begin monitoring price spreads
  - Execute trades according to configured limits`,
	RunE: runStart,
}

func init() {
	// Add flags specific to start command (override config)
	StartCmd.Flags().Int("max-trades", 0, "override max_trades_per_day")
	StartCmd.Flags().Int("max-amount", 0, "override max_amount_per_trade_usd")
	StartCmd.Flags().Bool("dry-run", false, "force dry-run mode")
}

func runStart(cmd *cobra.Command, args []string) error {
	// Load configuration (already loaded in PersistentPreRun)
	cfg := config.Current

	// Apply CLI flag overrides
	if maxTrades, _ := cmd.Flags().GetInt("max-trades"); maxTrades > 0 {
		cfg.MaxTradesPerDay = maxTrades
		fmt.Printf("Overriding max_trades_per_day: %d\n", maxTrades)
	}

	if maxAmount, _ := cmd.Flags().GetInt("max-amount"); maxAmount > 0 {
		cfg.MaxAmountPerTradeUSD = maxAmount
		fmt.Printf("Overriding max_amount_per_trade_usd: $%d\n", maxAmount)
	}

	if dryRun, _ := cmd.Flags().GetBool("dry-run"); dryRun {
		cfg.Mode = "dry-run"
		fmt.Println("Forcing dry-run mode")
	}

	// ⚠️ CRITICAL: Validate configuration before starting
	fmt.Println("Validating configuration...")
	if err := cfg.Validate(); err != nil {
		fmt.Println()
		fmt.Println("❌ Configuration validation failed:")
		fmt.Println(err.Error())
		fmt.Println()
		fmt.Println("Please fix the configuration errors and try again.")
		fmt.Println("Run 'botctl init' to regenerate configuration.")
		return fmt.Errorf("invalid configuration")
	}

	fmt.Println("✅ Configuration is valid")
	fmt.Println()

	// TODO: Story 2.2 - Start daemon
	fmt.Println("Starting bot daemon - Full implementation in Story 2.2")
	fmt.Printf("Mode: %s\n", cfg.Mode)
	fmt.Printf("Max trades per day: %d\n", cfg.MaxTradesPerDay)
	fmt.Printf("Max amount per trade: $%d\n", cfg.MaxAmountPerTradeUSD)

	return nil
}
```

### Validation Unit Tests

**internal/config/validator_test.go (NEW)**

```go
package config

import (
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestConfigValidate_Valid(t *testing.T) {
	// Test valid default configuration
	cfg := Default()
	err := cfg.Validate()
	assert.NoError(t, err, "default config should be valid")
}

func TestConfigValidate_MaxTradesPerDay(t *testing.T) {
	tests := []struct {
		name    string
		value   int
		wantErr bool
	}{
		{"valid positive", 10, false},
		{"valid minimum", 1, false},
		{"invalid zero", 0, true},
		{"invalid negative", -5, true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.MaxTradesPerDay = tt.value

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "max_trades_per_day")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_MaxAmountPerTradeUSD(t *testing.T) {
	tests := []struct {
		name    string
		value   int
		wantErr bool
	}{
		{"valid amount", 250, false},
		{"valid minimum", 1, false},
		{"invalid zero", 0, true},
		{"invalid negative", -100, true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.MaxAmountPerTradeUSD = tt.value

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "max_amount_per_trade_usd")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_MaxTotalExposureUSD(t *testing.T) {
	tests := []struct {
		name          string
		exposure      int
		tradeAmount   int
		wantErr       bool
		errorContains string
	}{
		{"valid exposure > amount", 1000, 250, false, ""},
		{"valid exposure = amount", 250, 250, false, ""},
		{"invalid exposure < amount", 200, 250, true, "max_total_exposure_usd"},
		{"invalid zero", 0, 250, true, "must be greater than 0"},
		{"invalid negative", -500, 250, true, "must be greater than 0"},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.MaxTotalExposureUSD = tt.exposure
			cfg.MaxAmountPerTradeUSD = tt.tradeAmount

			err := cfg.Validate()
			if tt.wantErr {
				require.Error(t, err)
				assert.Contains(t, err.Error(), tt.errorContains)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_Mode(t *testing.T) {
	tests := []struct {
		name    string
		mode    string
		wantErr bool
	}{
		{"valid dry-run", "dry-run", false},
		{"valid paper", "paper", false},
		{"valid live", "live", false},
		{"invalid empty", "", true},
		{"invalid unknown", "unknown", true},
		{"invalid case", "DRY-RUN", true}, // Case-sensitive
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.Mode = tt.mode

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "mode")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_APITimeout(t *testing.T) {
	tests := []struct {
		name    string
		timeout int
		wantErr bool
	}{
		{"valid minimum", 1, false},
		{"valid default", 5, false},
		{"valid maximum", 30, false},
		{"invalid zero", 0, true},
		{"invalid negative", -5, true},
		{"invalid too high", 31, true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.APITimeoutSeconds = tt.timeout

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "api_timeout_seconds")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_DashboardPort(t *testing.T) {
	tests := []struct {
		name    string
		port    int
		wantErr bool
	}{
		{"valid unprivileged", 8080, false},
		{"valid minimum", 1024, false},
		{"valid maximum", 65535, false},
		{"invalid privileged", 80, true},
		{"invalid zero", 0, true},
		{"invalid negative", -1, true},
		{"invalid too high", 65536, true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.DashboardPort = tt.port

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "dashboard_port")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_DashboardHost(t *testing.T) {
	tests := []struct {
		name    string
		host    string
		wantErr bool
	}{
		{"valid 127.0.0.1", "127.0.0.1", false},
		{"valid localhost", "localhost", false},
		{"invalid 0.0.0.0", "0.0.0.0", true},
		{"invalid external", "192.168.1.100", true},
		{"invalid empty", "", true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.DashboardHost = tt.host

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "dashboard_host")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_MinSpreadPercent(t *testing.T) {
	tests := []struct {
		name    string
		spread  float64
		wantErr bool
	}{
		{"valid minimum", 0.0, false},
		{"valid default", 0.5, false},
		{"valid maximum", 100.0, false},
		{"invalid negative", -0.5, true},
		{"invalid too high", 100.1, true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := Default()
			cfg.MinSpreadPercent = tt.spread

			err := cfg.Validate()
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), "min_spread_percent")
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestConfigValidate_MultipleErrors(t *testing.T) {
	// Test that multiple validation errors are all reported
	cfg := Config{
		MaxTradesPerDay:      -5,  // Invalid
		MaxAmountPerTradeUSD: 0,   // Invalid
		Mode:                 "invalid", // Invalid
		APITimeoutSeconds:    100, // Invalid
		DashboardPort:        80,  // Invalid (privileged)
		DashboardHost:        "127.0.0.1",
		LogLevel:             "info",
		LogFormat:            "json",
		PriceCheckIntervalSeconds: 5,
		MinSpreadPercent:     0.5,
		CircuitBreakerThreshold: 3,
	}

	err := cfg.Validate()
	require.Error(t, err)

	// Should contain all error fields
	errMsg := err.Error()
	assert.Contains(t, errMsg, "max_trades_per_day")
	assert.Contains(t, errMsg, "max_amount_per_trade_usd")
	assert.Contains(t, errMsg, "mode")
	assert.Contains(t, errMsg, "api_timeout_seconds")
	assert.Contains(t, errMsg, "dashboard_port")

	// Should be a MultiValidationError
	multiErr, ok := err.(*MultiValidationError)
	require.True(t, ok, "error should be MultiValidationError")
	assert.Len(t, multiErr.Errors, 5, "should have 5 validation errors")
}

func TestValidModes(t *testing.T) {
	modes := ValidModes()
	assert.Equal(t, []string{"dry-run", "paper", "live"}, modes)
}

func TestValidLogLevels(t *testing.T) {
	levels := ValidLogLevels()
	assert.Equal(t, []string{"debug", "info", "warn", "error"}, levels)
}

func TestValidLogFormats(t *testing.T) {
	formats := ValidLogFormats()
	assert.Equal(t, []string{"json", "text"}, formats)
}
```

### Testing Instructions

**Manual Testing Checklist:**

```bash
# Test 1: Run init wizard with defaults
$ ./botctl init
# Press Enter for all prompts (accept defaults)
# Verify config.yaml created in ~/.bot-abritage/

# Test 2: Verify config file contents
$ cat ~/.bot-abritage/config.yaml
# Should see all fields with default values

# Test 3: Run init wizard with custom values
$ ./botctl init
# Enter custom values for each prompt
# Verify values saved correctly

# Test 4: Test validation - invalid mode
$ echo "mode: invalid" >> ~/.bot-abritage/config.yaml
$ ./botctl start
# Should fail with clear error: "mode must be one of: dry-run, paper, live"

# Test 5: Test validation - negative trade amount
$ sed -i 's/max_trades_per_day: 10/max_trades_per_day: -5/' ~/.bot-abritage/config.yaml
$ ./botctl start
# Should fail with error: "max_trades_per_day must be greater than 0"

# Test 6: Test validation - exposure < trade amount
$ cat > ~/.bot-abritage/config.yaml <<EOF
max_trades_per_day: 10
max_amount_per_trade_usd: 500
max_total_exposure_usd: 250
mode: "dry-run"
EOF
$ ./botctl start
# Should fail with error: "max_total_exposure_usd must be >= max_amount_per_trade_usd"

# Test 7: Test valid configuration
$ ./botctl init
# Use all defaults
$ ./botctl start
# Should start successfully (or show "Coming in Story 2.2" placeholder)

# Test 8: Test environment variable override
$ export BOT_MODE="paper"
$ ./botctl start
# Should use paper mode (override YAML)

# Test 9: Test CLI flag override
$ ./botctl start --max-trades 5 --dry-run
# Should override config values with flags
```

**Unit Test Commands:**

```bash
# Run all config tests
go test -v ./internal/config/...

# Run with coverage
go test -v -coverprofile=coverage.out ./internal/config/...
go tool cover -html=coverage.out

# Run specific test
go test -v -run TestConfigValidate_Mode ./internal/config/

# Test table-driven tests
go test -v -run TestConfigValidate ./internal/config/
```

### Configuration Validation Rules Summary

**Field: `max_trades_per_day`**
- Type: `int`
- Validation: `> 0`
- Default: `10`
- Error: "must be greater than 0"

**Field: `max_amount_per_trade_usd`**
- Type: `int`
- Validation: `> 0`
- Default: `250`
- Error: "must be greater than 0"

**Field: `max_total_exposure_usd`**
- Type: `int`
- Validation: `> 0 AND >= max_amount_per_trade_usd`
- Default: `1000`
- Error: "must be greater than 0" OR "must be >= max_amount_per_trade_usd"

**Field: `mode`**
- Type: `string`
- Validation: Enum: `"dry-run"`, `"paper"`, `"live"`
- Default: `"dry-run"`
- Error: "must be one of: dry-run, paper, live"

**Field: `api_timeout_seconds`**
- Type: `int`
- Validation: `1 <= value <= 30`
- Default: `5`
- Error: "must be between 1 and 30 seconds"

**Field: `dashboard_port`**
- Type: `int`
- Validation: `1024 <= value <= 65535`
- Default: `8080`
- Error: "must be between 1024 and 65535 (unprivileged ports)"

**Field: `dashboard_host`**
- Type: `string`
- Validation: Must be `"127.0.0.1"` or `"localhost"`
- Default: `"127.0.0.1"`
- Error: "must be 127.0.0.1 or localhost (security: local access only)"

**Field: `price_check_interval_seconds`**
- Type: `int`
- Validation: `1 <= value <= 60`
- Default: `5`
- Error: "must be between 1 and 60 seconds"

**Field: `min_spread_percent`**
- Type: `float64`
- Validation: `0 <= value <= 100`
- Default: `0.5`
- Error: "must be between 0 and 100"

**Field: `log_level`**
- Type: `string`
- Validation: Enum: `"debug"`, `"info"`, `"warn"`, `"error"`
- Default: `"info"`
- Error: "must be one of: debug, info, warn, error"

**Field: `log_format`**
- Type: `string`
- Validation: Enum: `"json"`, `"text"`
- Default: `"json"`
- Error: "must be one of: json, text"

**Field: `circuit_breaker_threshold`**
- Type: `int`
- Validation: `1 <= value <= 10`
- Default: `3`
- Error: "must be between 1 and 10"

### Critical Configuration Patterns

**✅ DO:**
- Always validate configuration before starting bot
- Use Viper for YAML + environment variable integration
- Display clear, actionable error messages
- Use structured validation with specific error types
- Save configuration with comments explaining each field
- Use sensible defaults (conservative, safe values)
- Validate relationships between fields (e.g., exposure >= trade amount)
- Restrict dashboard to localhost for security

**❌ DON'T:**
- Start bot without validating configuration
- Store API keys in config.yaml (use .env)
- Accept invalid enum values silently
- Allow negative or zero values for limits
- Allow privileged ports (< 1024)
- Allow external dashboard access (security risk)
- Skip boundary condition validation
- Use generic "invalid config" errors

**Example - Good Error Message:**
```
❌ Configuration validation failed with 3 error(s):
  1. config validation failed [max_trades_per_day]: must be greater than 0 (got: -5)
  2. config validation failed [mode]: must be one of: dry-run, paper, live (got: invalid)
  3. config validation failed [api_timeout_seconds]: must be between 1 and 30 seconds (got: 100)
```

**Example - Bad Error Message:**
```
Error: invalid config
```

### Security Considerations

**🔒 CRITICAL SECURITY RULES:**

1. **Never store secrets in config.yaml:**
   ```yaml
   # ❌ WRONG - Secrets in config file
   ascendex_api_key: "abc123"

   # ✅ CORRECT - Secrets in .env (gitignored)
   # Config only references that secrets are needed
   ```

2. **Dashboard must bind to localhost only:**
   ```go
   // ✅ CORRECT - Localhost only
   cfg.DashboardHost = "127.0.0.1"

   // ❌ WRONG - Exposed to network
   cfg.DashboardHost = "0.0.0.0"  // SECURITY BREACH!
   ```

3. **Validate all user inputs:**
   ```go
   // ✅ CORRECT - Validate before use
   if err := cfg.Validate(); err != nil {
       return fmt.Errorf("invalid config: %w", err)
   }

   // ❌ WRONG - Trust user input
   maxTrades := cfg.MaxTradesPerDay  // Could be negative!
   ```

4. **Use unprivileged ports only:**
   ```yaml
   # ✅ CORRECT - Port >= 1024
   dashboard_port: 8080

   # ❌ WRONG - Privileged port (requires root)
   dashboard_port: 80
   ```

### Integration with Viper

**Configuration Loading Priority (Highest to Lowest):**

1. **CLI Flags**
   ```bash
   botctl start --max-trades 5
   ```

2. **Environment Variables**
   ```bash
   export BOT_MAX_TRADES_PER_DAY=15
   ```

3. **Config File**
   ```yaml
   max_trades_per_day: 10
   ```

4. **Default Values**
   ```go
   cfg := config.Default()
   ```

**Example - Full Override Chain:**
```go
// Default
cfg.MaxTradesPerDay = 10

// Override from config.yaml
viper.ReadInConfig()  // Sets to 20

// Override from env var
export BOT_MAX_TRADES_PER_DAY=30  // Sets to 30

// Override from CLI flag
--max-trades 5  // Final value: 5
```

### Financial Trading Considerations

**⚠️ CRITICAL TRADING RULES:**

1. **Conservative defaults:**
   - Max 10 trades/day (prevent over-trading)
   - Max $250/trade (limit single-trade exposure)
   - Max $1000 total exposure (limit portfolio risk)
   - Default to "dry-run" mode (safe testing)

2. **Validation prevents losses:**
   - Reject negative limits (would allow infinite trades)
   - Reject exposure < trade amount (impossible to trade)
   - Reject invalid modes (could execute unintended trades)
   - Reject excessive timeouts (could miss arbitrage windows)

3. **Audit trail:**
   - Log all configuration changes
   - Log validation failures
   - Log which parameters were overridden
   - Save configuration with timestamps

**Example - Dangerous Configuration Rejected:**
```yaml
max_trades_per_day: 1000     # Too many trades!
max_amount_per_trade_usd: 50000  # Too much risk!
mode: "live"                 # Real money at risk!
```

Validation will catch these and prevent bot startup until fixed.

### References

**Story Source:**
- Epic 1, Story 1.3: `_bmad-output/planning-artifacts/epics.md` lines 543-575

**Architecture Requirements:**
- **ARCH-3:** CLI Framework (Cobra + Viper for configuration)

**Functional Requirements:**
- **FR2:** User #0 can initialize configuration via `bot init` command
- **FR3:** User #0 defines max trades per day (10 default)
- **FR4:** User #0 defines max amount per trade ($250 default)
- **FR6:** Bot respects trading limits (validated before execution)

**Non-Functional Requirements:**
- **NFR-SEC-1:** API keys in environment variables ONLY
- **NFR-SEC-4:** Dashboard binds to 127.0.0.1 only
- **NFR-REL-2:** Circuit breaker after 3 failures

**Project Context:**
- Configuration patterns: `_bmad-output/project-context.md`
- Cobra CLI integration: Story 1.2
- Error handling: Story 1.1

**External Documentation:**
- [Viper Documentation](https://github.com/spf13/viper)
- [Cobra Documentation](https://github.com/spf13/cobra)
- [YAML Specification](https://yaml.org/spec/)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/config/types.go (updated with complete Config struct)
- internal/config/validator.go (new - validation logic)
- internal/config/validator_test.go (new - validation tests)
- cmd/botctl/commands/init.go (updated with full wizard)
- cmd/botctl/commands/start.go (updated with validation integration)
- ~/.bot-abritage/config.yaml (generated by wizard)
