# Story 1.5: CLI Configuration Overrides

**Epic:** 1 - Project Initialization & Configuration
**Story ID:** 1.5
**Source:** epics.md lines 615-642

---

## 1. User Story Statement

**As a** User #0,
**I want to** override configuration parameters via CLI arguments,
**So that** I can test different settings without editing the config file.

---

## 2. Acceptance Criteria (ALL Must Pass)

### AC1: Single Parameter Override
**Given** my config file has `max_trades_per_day: 10`
**When** I run `botctl start --max-trades 5`
**Then** the bot runs with `max_trades_per_day` set to 5 (overriding the config file)

### AC2: Dry-Run Mode Override
**Given** I want to force dry-run mode
**When** I run `botctl start --dry-run`
**Then** the bot starts in dry-run mode regardless of config file setting

### AC3: Multiple Parameter Overrides
**Given** I use multiple overrides
**When** I run `botctl start --max-trades 20 --max-amount 500`
**Then** both parameters are overridden correctly

### AC4: Priority System
**And** CLI arguments have higher priority than config file values

### AC5: Override Validation
**And** Override values are validated with the same rules as config file values

### AC6: Override Logging
**And** The bot logs which parameters were overridden at startup

### AC7: Available Override Flags
**And** Available override flags include: `--max-trades`, `--max-amount`, `--max-exposure`, `--dry-run`, `--api-timeout`

---

## 3. Technical Requirements

### From FR Requirements
- **FR7:** User #0 peut override ponctuellement des paramètres config via arguments CLI

### From Architecture Requirements
- **ARCH-3:** CLI Framework: Cobra v1.8+ avec Viper pour configuration (YAML + env vars)
- **Configuration Manager:** Validation config YAML, secrets env vars, overrides CLI

### From NFR Requirements
- **NFR-MAINT-1:** Code complexity ≤50 lines/function, cyclomatic ≤10
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)

---

## 4. Configuration Priority System

### Priority Hierarchy (Highest to Lowest)

The configuration system MUST follow this strict priority order:

```
1. CLI Flags (--max-trades, --dry-run, etc.)    [HIGHEST PRIORITY]
2. Environment Variables (ENV vars)
3. YAML Configuration File (config.yaml)
4. Default Values (hardcoded fallbacks)         [LOWEST PRIORITY]
```

**Example Scenario:**

```yaml
# config.yaml
max_trades_per_day: 10
mode: "paper"
max_amount_per_trade_usd: 250
```

```bash
# Environment variables
export MAX_TRADES_PER_DAY=15
export MODE="live"
```

```bash
# CLI execution
botctl start --max-trades 5 --dry-run
```

**Resulting Configuration:**
- `max_trades_per_day: 5` (from CLI flag - highest priority)
- `mode: "dry-run"` (from CLI flag - overrides env var "live" and config "paper")
- `max_amount_per_trade_usd: 250` (from config.yaml - no override)

### Implementation Strategy

Use Viper's built-in priority system:

```go
// Viper automatically handles priority:
// 1. Explicit calls to Set (CLI flags)
// 2. Flags
// 3. Environment variables
// 4. Config file
// 5. Defaults

viper.SetDefault("max_trades_per_day", 10)      // Priority 5 (lowest)
viper.SetConfigFile("config.yaml")              // Priority 4
viper.AutomaticEnv()                            // Priority 3
cmd.Flags().IntP("max-trades", "m", 0, "...")   // Priority 2
viper.BindPFlag("max_trades_per_day", cmd.Flags().Lookup("max-trades"))
// Explicit Set calls have Priority 1 (highest)
```

---

## 5. Available Override Flags Specification

### Flag 1: --max-trades (Max Trades Per Day)

**Purpose:** Override daily trade limit

**Cobra Flag Definition:**
```go
startCmd.Flags().IntP("max-trades", "m", 0, "Maximum trades per day (overrides config)")
```

**Viper Binding:**
```go
viper.BindPFlag("max_trades_per_day", startCmd.Flags().Lookup("max-trades"))
```

**Validation Rules:**
- Type: Integer
- Range: 1-100
- Required: No (uses config value if not provided)

**Usage Examples:**
```bash
botctl start --max-trades 5
botctl start -m 20
botctl start --max-trades=15
```

### Flag 2: --max-amount (Max Amount Per Trade USD)

**Purpose:** Override maximum trade amount in USD

**Cobra Flag Definition:**
```go
startCmd.Flags().IntP("max-amount", "a", 0, "Maximum amount per trade in USD (overrides config)")
```

**Viper Binding:**
```go
viper.BindPFlag("max_amount_per_trade_usd", startCmd.Flags().Lookup("max-amount"))
```

**Validation Rules:**
- Type: Integer
- Range: 50-1000
- Required: No

**Usage Examples:**
```bash
botctl start --max-amount 500
botctl start -a 250
botctl start --max-amount=750
```

### Flag 3: --max-exposure (Max Total Exposure USD)

**Purpose:** Override maximum total exposure in USD

**Cobra Flag Definition:**
```go
startCmd.Flags().IntP("max-exposure", "e", 0, "Maximum total exposure in USD (overrides config)")
```

**Viper Binding:**
```go
viper.BindPFlag("max_total_exposure_usd", startCmd.Flags().Lookup("max-exposure"))
```

**Validation Rules:**
- Type: Integer
- Range: 100-10000
- Required: No

**Usage Examples:**
```bash
botctl start --max-exposure 2000
botctl start -e 5000
botctl start --max-exposure=1500
```

### Flag 4: --dry-run (Force Dry-Run Mode)

**Purpose:** Force bot to run in dry-run mode (simulation)

**Cobra Flag Definition:**
```go
startCmd.Flags().BoolP("dry-run", "d", false, "Force dry-run mode (overrides config)")
```

**Viper Binding:**
```go
// Special handling: if --dry-run is true, override mode to "dry-run"
if viper.GetBool("dry_run_flag") {
    viper.Set("mode", "dry-run")
}
```

**Validation Rules:**
- Type: Boolean
- Values: true/false
- Required: No (defaults to false)

**Usage Examples:**
```bash
botctl start --dry-run
botctl start -d
botctl start --dry-run=true
```

### Flag 5: --api-timeout (API Timeout Seconds)

**Purpose:** Override API timeout duration

**Cobra Flag Definition:**
```go
startCmd.Flags().IntP("api-timeout", "t", 0, "API timeout in seconds (overrides config)")
```

**Viper Binding:**
```go
viper.BindPFlag("api_timeout_seconds", startCmd.Flags().Lookup("api-timeout"))
```

**Validation Rules:**
- Type: Integer
- Range: 1-30
- Required: No

**Usage Examples:**
```bash
botctl start --api-timeout 10
botctl start -t 5
botctl start --api-timeout=15
```

---

## 6. Complete Cobra Implementation

### File: `cmd/botctl/start.go`

```go
package main

import (
    "fmt"
    "os"

    "github.com/marcel/bot_Abritage/internal/config"
    "github.com/rs/zerolog/log"
    "github.com/spf13/cobra"
    "github.com/spf13/viper"
)

// startCmd represents the start command
var startCmd = &cobra.Command{
    Use:   "start",
    Short: "Start the bot_Abritage trading daemon",
    Long: `Start the bot_Abritage daemon with the configured settings.

The bot will load configuration from:
1. CLI flags (highest priority)
2. Environment variables
3. config.yaml file
4. Default values (lowest priority)

Examples:
  # Start with default configuration
  botctl start

  # Override max trades for this session
  botctl start --max-trades 5

  # Force dry-run mode for testing
  botctl start --dry-run

  # Multiple overrides
  botctl start --max-trades 20 --max-amount 500 --dry-run

  # Override API timeout
  botctl start --api-timeout 10`,
    RunE: startDaemon,
}

func init() {
    rootCmd.AddCommand(startCmd)

    // Define all override flags
    startCmd.Flags().IntP("max-trades", "m", 0,
        "Maximum trades per day (overrides config, range: 1-100)")
    startCmd.Flags().IntP("max-amount", "a", 0,
        "Maximum amount per trade in USD (overrides config, range: 50-1000)")
    startCmd.Flags().IntP("max-exposure", "e", 0,
        "Maximum total exposure in USD (overrides config, range: 100-10000)")
    startCmd.Flags().BoolP("dry-run", "d", false,
        "Force dry-run mode - no real trades (overrides config)")
    startCmd.Flags().IntP("api-timeout", "t", 0,
        "API timeout in seconds (overrides config, range: 1-30)")

    // Bind flags to Viper configuration keys
    viper.BindPFlag("max_trades_per_day", startCmd.Flags().Lookup("max-trades"))
    viper.BindPFlag("max_amount_per_trade_usd", startCmd.Flags().Lookup("max-amount"))
    viper.BindPFlag("max_total_exposure_usd", startCmd.Flags().Lookup("max-exposure"))
    viper.BindPFlag("dry_run_flag", startCmd.Flags().Lookup("dry-run"))
    viper.BindPFlag("api_timeout_seconds", startCmd.Flags().Lookup("api-timeout"))
}

func startDaemon(cmd *cobra.Command, args []string) error {
    log.Info().Msg("Starting bot_Abritage daemon...")

    // Load base configuration from file
    cfg, err := config.Load()
    if err != nil {
        log.Error().Err(err).Msg("Failed to load configuration")
        return fmt.Errorf("loading configuration: %w", err)
    }

    // Apply CLI overrides (Viper has already merged them)
    cfg = applyOverrides(cfg, cmd)

    // Log which parameters were overridden
    logOverrides(cmd)

    // Validate the final configuration (including overrides)
    if err := config.Validate(cfg); err != nil {
        log.Error().Err(err).Msg("Configuration validation failed")
        return fmt.Errorf("invalid configuration: %w", err)
    }

    log.Info().
        Int("max_trades_per_day", cfg.MaxTradesPerDay).
        Int("max_amount_per_trade_usd", cfg.MaxAmountPerTradeUSD).
        Int("max_total_exposure_usd", cfg.MaxTotalExposureUSD).
        Str("mode", cfg.Mode).
        Int("api_timeout_seconds", cfg.APITimeoutSeconds).
        Msg("Final configuration loaded")

    // TODO: Start the actual daemon service
    // daemon.Start(cfg)

    return nil
}

// applyOverrides applies CLI flag overrides to the configuration
func applyOverrides(cfg config.Config, cmd *cobra.Command) config.Config {
    // Handle --dry-run flag specially (overrides mode)
    if viper.GetBool("dry_run_flag") {
        cfg.Mode = "dry-run"
    }

    // Viper automatically merges flag values with priority
    // We just need to reload from Viper
    cfg.MaxTradesPerDay = viper.GetInt("max_trades_per_day")
    cfg.MaxAmountPerTradeUSD = viper.GetInt("max_amount_per_trade_usd")
    cfg.MaxTotalExposureUSD = viper.GetInt("max_total_exposure_usd")
    cfg.APITimeoutSeconds = viper.GetInt("api_timeout_seconds")

    return cfg
}

// logOverrides logs which parameters were overridden via CLI flags
func logOverrides(cmd *cobra.Command) {
    var overrides []string

    // Check each flag to see if it was explicitly set
    if cmd.Flags().Changed("max-trades") {
        value, _ := cmd.Flags().GetInt("max-trades")
        overrides = append(overrides, fmt.Sprintf("max_trades_per_day=%d", value))
    }

    if cmd.Flags().Changed("max-amount") {
        value, _ := cmd.Flags().GetInt("max-amount")
        overrides = append(overrides, fmt.Sprintf("max_amount_per_trade_usd=%d", value))
    }

    if cmd.Flags().Changed("max-exposure") {
        value, _ := cmd.Flags().GetInt("max-exposure")
        overrides = append(overrides, fmt.Sprintf("max_total_exposure_usd=%d", value))
    }

    if cmd.Flags().Changed("dry-run") {
        overrides = append(overrides, "mode=dry-run (forced)")
    }

    if cmd.Flags().Changed("api-timeout") {
        value, _ := cmd.Flags().GetInt("api-timeout")
        overrides = append(overrides, fmt.Sprintf("api_timeout_seconds=%d", value))
    }

    if len(overrides) > 0 {
        log.Info().
            Strs("overrides", overrides).
            Msg("Configuration overridden by CLI flags")
    } else {
        log.Info().Msg("No CLI overrides provided, using config file values")
    }
}
```

---

## 7. Override Validation Implementation

### File: `internal/config/validator.go` (Extension)

Add validation for CLI overrides using the same rules as config file validation:

```go
package config

import (
    "fmt"
    "strings"
)

// ValidateOverride validates a single configuration override
// This ensures CLI flags follow the same rules as config file values
func ValidateOverride(key string, value interface{}) error {
    switch key {
    case "max_trades_per_day":
        v, ok := value.(int)
        if !ok {
            return fmt.Errorf("max_trades_per_day must be an integer")
        }
        if v < 1 || v > 100 {
            return fmt.Errorf("max_trades_per_day must be between 1 and 100, got %d", v)
        }

    case "max_amount_per_trade_usd":
        v, ok := value.(int)
        if !ok {
            return fmt.Errorf("max_amount_per_trade_usd must be an integer")
        }
        if v < 50 || v > 1000 {
            return fmt.Errorf("max_amount_per_trade_usd must be between 50 and 1000, got %d", v)
        }

    case "max_total_exposure_usd":
        v, ok := value.(int)
        if !ok {
            return fmt.Errorf("max_total_exposure_usd must be an integer")
        }
        if v < 100 || v > 10000 {
            return fmt.Errorf("max_total_exposure_usd must be between 100 and 10000, got %d", v)
        }

    case "mode":
        v, ok := value.(string)
        if !ok {
            return fmt.Errorf("mode must be a string")
        }
        validModes := []string{"dry-run", "paper", "live"}
        if !contains(validModes, v) {
            return fmt.Errorf("mode must be one of: %s, got %s",
                strings.Join(validModes, ", "), v)
        }

    case "api_timeout_seconds":
        v, ok := value.(int)
        if !ok {
            return fmt.Errorf("api_timeout_seconds must be an integer")
        }
        if v < 1 || v > 30 {
            return fmt.Errorf("api_timeout_seconds must be between 1 and 30, got %d", v)
        }

    default:
        return fmt.Errorf("unknown configuration key: %s", key)
    }

    return nil
}

// ValidateAllOverrides validates all CLI overrides before applying them
func ValidateAllOverrides(overrides map[string]interface{}) error {
    for key, value := range overrides {
        if err := ValidateOverride(key, value); err != nil {
            return fmt.Errorf("validation failed for override --%s: %w", key, err)
        }
    }
    return nil
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if s == item {
            return true
        }
    }
    return false
}
```

---

## 8. Override Logging Examples

### Example 1: Single Override

```bash
$ botctl start --max-trades 5
```

**Log Output:**
```json
{
  "level": "info",
  "time": "2026-02-06T10:30:00Z",
  "message": "Starting bot_Abritage daemon..."
}
{
  "level": "info",
  "overrides": ["max_trades_per_day=5"],
  "time": "2026-02-06T10:30:00Z",
  "message": "Configuration overridden by CLI flags"
}
{
  "level": "info",
  "max_trades_per_day": 5,
  "max_amount_per_trade_usd": 250,
  "max_total_exposure_usd": 1000,
  "mode": "dry-run",
  "api_timeout_seconds": 5,
  "time": "2026-02-06T10:30:00Z",
  "message": "Final configuration loaded"
}
```

### Example 2: Multiple Overrides

```bash
$ botctl start --max-trades 20 --max-amount 500 --dry-run
```

**Log Output:**
```json
{
  "level": "info",
  "time": "2026-02-06T10:30:00Z",
  "message": "Starting bot_Abritage daemon..."
}
{
  "level": "info",
  "overrides": [
    "max_trades_per_day=20",
    "max_amount_per_trade_usd=500",
    "mode=dry-run (forced)"
  ],
  "time": "2026-02-06T10:30:00Z",
  "message": "Configuration overridden by CLI flags"
}
{
  "level": "info",
  "max_trades_per_day": 20,
  "max_amount_per_trade_usd": 500,
  "max_total_exposure_usd": 1000,
  "mode": "dry-run",
  "api_timeout_seconds": 5,
  "time": "2026-02-06T10:30:00Z",
  "message": "Final configuration loaded"
}
```

### Example 3: No Overrides

```bash
$ botctl start
```

**Log Output:**
```json
{
  "level": "info",
  "time": "2026-02-06T10:30:00Z",
  "message": "Starting bot_Abritage daemon..."
}
{
  "level": "info",
  "time": "2026-02-06T10:30:00Z",
  "message": "No CLI overrides provided, using config file values"
}
{
  "level": "info",
  "max_trades_per_day": 10,
  "max_amount_per_trade_usd": 250,
  "max_total_exposure_usd": 1000,
  "mode": "dry-run",
  "api_timeout_seconds": 5,
  "time": "2026-02-06T10:30:00Z",
  "message": "Final configuration loaded"
}
```

### Example 4: Invalid Override (Validation Failure)

```bash
$ botctl start --max-trades 150
```

**Log Output:**
```json
{
  "level": "info",
  "time": "2026-02-06T10:30:00Z",
  "message": "Starting bot_Abritage daemon..."
}
{
  "level": "error",
  "error": "config validation failed [max_trades_per_day]: must be between 1 and 100 (value: 150)",
  "time": "2026-02-06T10:30:00Z",
  "message": "Configuration validation failed"
}
```

**Exit Code:** 1

---

## 9. Testing Instructions

### Test Case 1: Single Parameter Override

**Setup:**
```yaml
# config.yaml
max_trades_per_day: 10
```

**Command:**
```bash
botctl start --max-trades 5
```

**Expected Result:**
- Bot starts with `max_trades_per_day = 5`
- Log shows: `"overrides": ["max_trades_per_day=5"]`

**Validation:**
```bash
# Check logs
grep "max_trades_per_day" ~/.bot-abritage/logs/bot.log
# Should show: "max_trades_per_day": 5
```

### Test Case 2: Dry-Run Mode Override

**Setup:**
```yaml
# config.yaml
mode: "live"
```

**Command:**
```bash
botctl start --dry-run
```

**Expected Result:**
- Bot starts in dry-run mode (not live)
- Log shows: `"overrides": ["mode=dry-run (forced)"]`
- Log shows: `"mode": "dry-run"`

**Validation:**
```bash
# Verify no real trades are executed
grep "dry_run.*true" ~/.bot-abritage/logs/trades.log
```

### Test Case 3: Multiple Overrides

**Setup:**
```yaml
# config.yaml
max_trades_per_day: 10
max_amount_per_trade_usd: 250
```

**Command:**
```bash
botctl start --max-trades 20 --max-amount 500
```

**Expected Result:**
- Bot starts with both overrides applied
- Log shows: `"overrides": ["max_trades_per_day=20", "max_amount_per_trade_usd=500"]`

**Validation:**
```bash
# Check final configuration
grep "Final configuration loaded" ~/.bot-abritage/logs/bot.log | jq
# Should show: max_trades_per_day: 20, max_amount_per_trade_usd: 500
```

### Test Case 4: Invalid Override (Out of Range)

**Command:**
```bash
botctl start --max-trades 150
```

**Expected Result:**
- Bot exits with error code 1
- Error message: "max_trades_per_day must be between 1 and 100, got 150"

**Validation:**
```bash
botctl start --max-trades 150
echo $?  # Should output: 1
```

### Test Case 5: Priority System (Flags > Config)

**Setup:**
```yaml
# config.yaml
max_trades_per_day: 10
```

```bash
# Environment variable
export MAX_TRADES_PER_DAY=15
```

**Command:**
```bash
botctl start --max-trades 5
```

**Expected Result:**
- CLI flag wins: `max_trades_per_day = 5`
- Env var (15) and config (10) are both overridden

**Validation:**
```bash
grep "max_trades_per_day" ~/.bot-abritage/logs/bot.log
# Should show: "max_trades_per_day": 5 (not 15 or 10)
```

### Test Case 6: No Overrides (Default Behavior)

**Setup:**
```yaml
# config.yaml
max_trades_per_day: 10
```

**Command:**
```bash
botctl start
```

**Expected Result:**
- Bot starts with config file values
- Log shows: "No CLI overrides provided, using config file values"

**Validation:**
```bash
grep "No CLI overrides" ~/.bot-abritage/logs/bot.log
# Should find the message
```

---

## 10. Implementation Tasks & Subtasks

### Task 1: Cobra Flag Definitions
**Estimated Time:** 30 minutes

**Subtasks:**
1. Create `cmd/botctl/start.go` if not exists
2. Define all 5 override flags with proper types and descriptions
3. Add short flags (-m, -a, -e, -d, -t) for convenience
4. Bind each flag to corresponding Viper configuration key
5. Test flag parsing: `botctl start --help`

**Acceptance Criteria:**
- All flags appear in `botctl start --help`
- Flags accept valid inputs without errors
- Short and long flag names both work

### Task 2: Viper Integration
**Estimated Time:** 45 minutes

**Subtasks:**
1. Configure Viper to load config.yaml
2. Enable automatic environment variable loading
3. Bind CLI flags to Viper keys
4. Implement priority merging (flags > env > config > defaults)
5. Test priority system with mixed inputs

**Acceptance Criteria:**
- Viper correctly merges all configuration sources
- CLI flags override config file values
- Priority system works as documented

### Task 3: Override Application Logic
**Estimated Time:** 1 hour

**Subtasks:**
1. Implement `applyOverrides()` function
2. Handle special case for `--dry-run` flag (mode override)
3. Reload all config values from Viper after flag binding
4. Ensure override values are type-safe
5. Test with all combinations of overrides

**Acceptance Criteria:**
- All override flags correctly modify final configuration
- `--dry-run` properly forces mode to "dry-run"
- Multiple overrides work together correctly

### Task 4: Override Logging
**Estimated Time:** 45 minutes

**Subtasks:**
1. Implement `logOverrides()` function
2. Check `cmd.Flags().Changed()` for each flag
3. Build list of overridden parameters with values
4. Log structured JSON with zerolog
5. Log "No overrides" message when no flags used

**Acceptance Criteria:**
- Log clearly shows which parameters were overridden
- Log includes the override values
- Log uses structured JSON format (zerolog)

### Task 5: Override Validation
**Estimated Time:** 1 hour

**Subtasks:**
1. Extend `internal/config/validator.go` with override validation
2. Implement `ValidateOverride()` for single parameter
3. Implement `ValidateAllOverrides()` for batch validation
4. Validate overrides using same rules as config file
5. Return clear error messages for invalid values

**Acceptance Criteria:**
- Invalid override values are rejected before daemon starts
- Error messages are clear and actionable
- Validation rules match config file validation

### Task 6: Integration Testing
**Estimated Time:** 1.5 hours

**Subtasks:**
1. Test each individual override flag
2. Test multiple overrides together
3. Test priority system (flags > env > config)
4. Test validation (valid and invalid values)
5. Test override logging output
6. Document test results

**Acceptance Criteria:**
- All test cases pass (see Testing Instructions section)
- Override behavior matches specification
- Log output is correct and helpful

---

## 11. Configuration Structure

### File: `internal/config/config.go`

```go
package config

import (
    "fmt"
    "os"
    "path/filepath"

    "github.com/joho/godotenv"
    "github.com/spf13/viper"
)

// Config represents the complete bot configuration
type Config struct {
    MaxTradesPerDay       int    `mapstructure:"max_trades_per_day"`
    MaxAmountPerTradeUSD  int    `mapstructure:"max_amount_per_trade_usd"`
    MaxTotalExposureUSD   int    `mapstructure:"max_total_exposure_usd"`
    Mode                  string `mapstructure:"mode"`
    APITimeoutSeconds     int    `mapstructure:"api_timeout_seconds"`
    DashboardPort         int    `mapstructure:"dashboard_port"`
    LogLevel              string `mapstructure:"log_level"`
}

// Load loads configuration from file, env vars, and CLI flags (via Viper)
func Load() (Config, error) {
    var cfg Config

    // Load .env file for secrets (ignore error if not exists)
    godotenv.Load()

    // Set config file path
    configDir := filepath.Join(os.Getenv("HOME"), ".bot-abritage")
    configPath := filepath.Join(configDir, "config.yaml")

    // Configure Viper
    viper.SetConfigFile(configPath)
    viper.SetConfigType("yaml")

    // Set defaults (lowest priority)
    viper.SetDefault("max_trades_per_day", 10)
    viper.SetDefault("max_amount_per_trade_usd", 250)
    viper.SetDefault("max_total_exposure_usd", 1000)
    viper.SetDefault("mode", "dry-run")
    viper.SetDefault("api_timeout_seconds", 5)
    viper.SetDefault("dashboard_port", 8080)
    viper.SetDefault("log_level", "info")

    // Enable automatic env var loading
    viper.AutomaticEnv()

    // Read config file (if exists)
    if err := viper.ReadInConfig(); err != nil {
        if _, ok := err.(viper.ConfigFileNotFoundError); !ok {
            return cfg, fmt.Errorf("reading config file: %w", err)
        }
        // Config file not found is OK - use defaults and env vars
    }

    // Unmarshal into struct
    if err := viper.Unmarshal(&cfg); err != nil {
        return cfg, fmt.Errorf("unmarshaling config: %w", err)
    }

    return cfg, nil
}
```

---

## 12. Error Handling

### Override Validation Errors

**Scenario:** User provides invalid flag value

```bash
$ botctl start --max-trades -5
```

**Error Output:**
```
Error: invalid configuration: validation failed for override --max-trades: max_trades_per_day must be between 1 and 100, got -5

Usage:
  botctl start [flags]

Flags:
  -d, --dry-run             Force dry-run mode - no real trades (overrides config)
  -m, --max-trades int      Maximum trades per day (overrides config, range: 1-100)
  -a, --max-amount int      Maximum amount per trade in USD (overrides config, range: 50-1000)
  -e, --max-exposure int    Maximum total exposure in USD (overrides config, range: 100-10000)
  -t, --api-timeout int     API timeout in seconds (overrides config, range: 1-30)

Run 'botctl start --help' for more information.
```

### Type Mismatch Errors

**Scenario:** User provides wrong type for flag

```bash
$ botctl start --max-trades abc
```

**Error Output:**
```
Error: invalid argument "abc" for "--max-trades" flag: strconv.ParseInt: parsing "abc": invalid syntax

Usage:
  botctl start [flags]
```

### Missing Config File (OK - Use Defaults)

**Scenario:** Config file doesn't exist, but user provides CLI flags

```bash
$ botctl start --max-trades 5 --dry-run
```

**Log Output:**
```json
{
  "level": "info",
  "message": "Config file not found, using defaults and CLI overrides"
}
{
  "level": "info",
  "overrides": ["max_trades_per_day=5", "mode=dry-run (forced)"],
  "message": "Configuration overridden by CLI flags"
}
{
  "level": "info",
  "max_trades_per_day": 5,
  "mode": "dry-run",
  "message": "Final configuration loaded"
}
```

---

## 13. Command-Line Help Documentation

### Full Help Output

```bash
$ botctl start --help
```

**Output:**
```
Start the bot_Abritage trading daemon

The bot will load configuration from:
1. CLI flags (highest priority)
2. Environment variables
3. config.yaml file
4. Default values (lowest priority)

Usage:
  botctl start [flags]

Examples:
  # Start with default configuration
  botctl start

  # Override max trades for this session
  botctl start --max-trades 5

  # Force dry-run mode for testing
  botctl start --dry-run

  # Multiple overrides
  botctl start --max-trades 20 --max-amount 500 --dry-run

  # Override API timeout
  botctl start --api-timeout 10

Flags:
  -m, --max-trades int      Maximum trades per day (overrides config, range: 1-100)
  -a, --max-amount int      Maximum amount per trade in USD (overrides config, range: 50-1000)
  -e, --max-exposure int    Maximum total exposure in USD (overrides config, range: 100-10000)
  -d, --dry-run             Force dry-run mode - no real trades (overrides config)
  -t, --api-timeout int     API timeout in seconds (overrides config, range: 1-30)
  -h, --help                help for start

Global Flags:
      --config string   config file (default is $HOME/.bot-abritage/config.yaml)
```

---

## 14. Validation Checklist

Before marking Story 1.5 as COMPLETE, verify ALL of the following:

### Flag Definition Validation
- [ ] All 5 override flags defined in `cmd/botctl/start.go`
- [ ] Short flags work: `-m`, `-a`, `-e`, `-d`, `-t`
- [ ] Long flags work: `--max-trades`, `--max-amount`, `--max-exposure`, `--dry-run`, `--api-timeout`
- [ ] Each flag has clear description in help text
- [ ] Flags appear in `botctl start --help` output

### Viper Integration Validation
- [ ] Viper loads config.yaml successfully
- [ ] Viper binds all flags to correct config keys
- [ ] Viper automatically loads environment variables
- [ ] Priority system works: flags > env > config > defaults
- [ ] `viper.Unmarshal()` correctly populates Config struct

### Override Logic Validation
- [ ] Single flag override works correctly
- [ ] Multiple flag overrides work together
- [ ] `--dry-run` correctly forces mode to "dry-run"
- [ ] Overrides don't affect config file on disk
- [ ] Config file values used when no override provided

### Logging Validation
- [ ] Override logging shows all changed parameters
- [ ] Override values included in log output
- [ ] "No overrides" message when no flags used
- [ ] Final configuration logged with all resolved values
- [ ] Logs use structured JSON format (zerolog)

### Validation Validation
- [ ] Invalid flag values rejected with clear errors
- [ ] Validation rules match config file validation
- [ ] Out-of-range values rejected
- [ ] Type mismatches handled gracefully
- [ ] Error messages are actionable

### Testing Validation
- [ ] All 6 test cases pass (see Testing Instructions)
- [ ] Priority system tested with multiple sources
- [ ] Edge cases tested (min/max values, invalid inputs)
- [ ] Help documentation tested and accurate

### Documentation Validation
- [ ] Help text complete and accurate
- [ ] Examples in help text all work correctly
- [ ] Flag descriptions include valid ranges
- [ ] Priority system documented in help text

---

## 15. Common Pitfalls & Solutions

### Pitfall 1: Flag Not Overriding Config

**Problem:** User sets `--max-trades 5` but config file value (10) is used

**Cause:** Flag not bound to Viper correctly

**Solution:**
```go
// WRONG - flag not bound
startCmd.Flags().Int("max-trades", 0, "...")

// CORRECT - bind flag to Viper
startCmd.Flags().Int("max-trades", 0, "...")
viper.BindPFlag("max_trades_per_day", startCmd.Flags().Lookup("max-trades"))
```

### Pitfall 2: --dry-run Not Forcing Mode

**Problem:** `--dry-run` flag doesn't override mode in config

**Cause:** Special handling for boolean flag not implemented

**Solution:**
```go
// Special handling required for --dry-run
if viper.GetBool("dry_run_flag") {
    viper.Set("mode", "dry-run")  // Explicit override
}
```

### Pitfall 3: Override Not Logged

**Problem:** Flag set but not shown in logs

**Cause:** Not checking `cmd.Flags().Changed()`

**Solution:**
```go
// Check if flag was explicitly set by user
if cmd.Flags().Changed("max-trades") {
    value, _ := cmd.Flags().GetInt("max-trades")
    log.Info().Int("max_trades", value).Msg("Override applied")
}
```

### Pitfall 4: Validation Bypassed

**Problem:** Invalid flag value accepted and causes runtime error

**Cause:** Validation only checks config file, not CLI overrides

**Solution:**
```go
// Validate AFTER applying overrides
cfg = applyOverrides(cfg, cmd)
if err := config.Validate(cfg); err != nil {  // Validate final config
    return fmt.Errorf("invalid configuration: %w", err)
}
```

### Pitfall 5: Environment Variable Priority Confusion

**Problem:** Env var overrides CLI flag (wrong priority)

**Cause:** Viper binding order incorrect

**Solution:**
```go
// Correct order of operations:
viper.SetDefault("key", defaultValue)      // 1. Defaults (lowest)
viper.ReadInConfig()                       // 2. Config file
viper.AutomaticEnv()                       // 3. Env vars
viper.BindPFlag("key", flag)               // 4. Flags (highest)
```

---

## 16. Performance Considerations

### Override Processing Performance

**Impact:** Negligible - overrides processed once at startup

**Optimization:** Not required for MVP

**Future Optimization (Post-MVP):**
- Cache validated override values
- Skip validation if no overrides provided

### Logging Performance

**Current Implementation:** Synchronous logging at startup

**Impact:** <1ms additional startup time

**NFR Compliance:** ✅ NFR-PERF-3 (logging non-blocking) - startup logging is acceptable

---

## 17. Security Considerations

### Override Security Rules

**DO:**
- ✅ Validate all override values before use
- ✅ Log overrides for audit trail
- ✅ Use same validation rules as config file
- ✅ Reject out-of-range values

**DON'T:**
- ❌ Allow overriding API keys via CLI (use env vars only)
- ❌ Allow overriding security-critical settings
- ❌ Skip validation for CLI flags
- ❌ Log sensitive values (API keys, tokens)

### Sensitive Parameters NOT Overrideable

The following parameters CANNOT be overridden via CLI flags for security reasons:

- API keys (ASCENDEX_API_KEY, MTPELERIN_API_KEY)
- API secrets (ASCENDEX_API_SECRET, MTPELERIN_API_SECRET)
- Bot authentication token (BOT_AUTH_TOKEN)
- Telegram bot token (TELEGRAM_BOT_TOKEN)

**Rationale:** Secrets should ONLY come from environment variables, never command-line arguments (visible in process list, shell history)

---

## 18. Success Criteria Summary

**Story 1.5 is COMPLETE when:**

1. ✅ All 5 override flags defined and working
2. ✅ Viper correctly merges flags > env > config > defaults
3. ✅ Override values validated with same rules as config file
4. ✅ Override logging shows which parameters changed
5. ✅ All test cases pass (6 test scenarios)
6. ✅ Help documentation complete and accurate
7. ✅ Priority system works correctly in all scenarios
8. ✅ Invalid overrides rejected with clear errors
9. ✅ Multiple overrides work together correctly
10. ✅ `--dry-run` correctly forces dry-run mode

**Developer has full CLI override capability to test different settings without editing config file.**

---

## 19. Next Steps

After completing Story 1.5, proceed to:

**Story 1.6: Pre-flight Checks & Connectivity Validation**
- Implement comprehensive startup validation
- Test API connectivity and authentication
- Validate balances on exchanges
- Handle validation failures gracefully

---

## 20. References

**Epic & Story Source:**
- epics.md lines 615-642 (Story 1.5 definition)

**Architecture References:**
- ARCH-3: CLI Framework (Cobra + Viper)
- Configuration Manager: Validation config YAML, secrets env vars, overrides CLI

**Functional Requirements:**
- FR7: Override parameters via CLI arguments

**Non-Functional Requirements:**
- NFR-MAINT-1: Code complexity ≤50 lines/function, cyclomatic ≤10
- NFR-PERF-3: Logging non-bloquant
- NFR-SEC-1: API keys in env vars ONLY

**External Documentation:**
- [Cobra CLI Framework](https://github.com/spf13/cobra)
- [Viper Configuration](https://github.com/spf13/viper)
- [Cobra User Guide](https://cobra.dev/)
- [Viper Priority](https://github.com/spf13/viper#why-viper)

---

**END OF STORY 1.5 DEVELOPER GUIDE**
