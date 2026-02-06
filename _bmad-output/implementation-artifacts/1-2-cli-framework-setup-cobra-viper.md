# Story 1.2: CLI Framework Setup (Cobra + Viper)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want a functional CLI interface with basic commands,
So that I can interact with bot_Abritage via terminal commands.

## Acceptance Criteria

**Given** the project structure from Story 1.1 exists
**When** I run `botctl --version`
**Then** the CLI displays the version number and build information

**Given** the CLI framework is set up
**When** I run `botctl --help`
**Then** I see a list of all available commands with descriptions

**Given** I want to initialize configuration
**When** I run `botctl init`
**Then** a configuration wizard starts and prompts for required parameters

**And** Cobra command structure is in place for future commands (`start`, `stop`, `status`, `pause`, `resume`)
**And** Viper is integrated for configuration management (YAML + env vars)
**And** All commands have `--help` flags that display usage information

## Tasks / Subtasks

- [ ] Setup Cobra CLI framework in cmd/botctl/main.go (AC: #2, #4)
  - [ ] Initialize Cobra root command
  - [ ] Configure version information
  - [ ] Setup help command auto-generation
  - [ ] Add persistent flags for global options

- [ ] Implement version command (AC: #1)
  - [ ] Create version flag `--version` / `-v`
  - [ ] Display version number from build info
  - [ ] Include Go version and build timestamp

- [ ] Implement help command (AC: #2)
  - [ ] Auto-generate help from Cobra
  - [ ] Add command descriptions
  - [ ] Document all available flags
  - [ ] Test `botctl --help` output

- [ ] Create init command stub (AC: #3)
  - [ ] Create `cmd/botctl/commands/init.go`
  - [ ] Add init command to root
  - [ ] Implement basic wizard prompt structure
  - [ ] Note: Full implementation in Story 1.3

- [ ] Setup command structure for future commands (AC: #4)
  - [ ] Create command stubs: start, stop, status, pause, resume, emergency-stop
  - [ ] Organize commands in `cmd/botctl/commands/` directory
  - [ ] Add placeholder implementations
  - [ ] Register all commands with root

- [ ] Integrate Viper for configuration (AC: #5)
  - [ ] Initialize Viper in main.go
  - [ ] Configure config file search paths
  - [ ] Setup automatic env var binding (BOT_ prefix)
  - [ ] Add godotenv for .env loading
  - [ ] Test YAML config loading
  - [ ] Test env var overrides

- [ ] Add help flags to all commands (AC: #6)
  - [ ] Verify `--help` flag works for root command
  - [ ] Test `botctl [command] --help` for all commands
  - [ ] Ensure help text is clear and descriptive

- [ ] Create internal config package
  - [ ] Create `internal/config/config.go` (Viper integration)
  - [ ] Create `internal/config/types.go` (Config struct)
  - [ ] Add config validation foundation (expanded in Story 1.3)

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements CLI framework architecture:
- **ARCH-3:** CLI Framework (Cobra v1.8+ with Viper)
- **FR2:** User #0 can initialize configuration via `bot init` command

See: `_bmad-output/planning-artifacts/architecture.md` lines 324-334 for complete Cobra/Viper setup.

### Cobra v1.8+ Setup

**Installation (from Story 1.1):**
```bash
# Already installed in Story 1.1, but verify:
go get -u github.com/spf13/cobra@latest
go get -u github.com/spf13/viper@latest
go get -u github.com/joho/godotenv@latest
```

**File Structure:**
```
cmd/botctl/
├── main.go                    # CLI entry point + root command
└── commands/
    ├── init.go               # Configuration wizard (Story 1.3)
    ├── start.go              # Start daemon (Story 2.2)
    ├── stop.go               # Stop daemon (Story 2.2)
    ├── status.go             # Show status (Story 4.5)
    ├── pause.go              # Pause trading (Story 2.2)
    ├── resume.go             # Resume trading (Story 2.2)
    └── emergency_stop.go     # Emergency stop (Story 2.3)

internal/config/
├── config.go                 # Viper integration
├── types.go                  # Config struct definitions
└── validator.go              # Config validation (Story 1.3)
```

### Implementation: cmd/botctl/main.go

**Complete Cobra Root Command Setup:**

```go
package main

import (
	"fmt"
	"os"
	"runtime"

	"github.com/spf13/cobra"
	"github.com/spf13/viper"
	"github.com/joho/godotenv"
	"github.com/marcel/bot_Abritage/cmd/botctl/commands"
	"github.com/marcel/bot_Abritage/internal/config"
)

var (
	// Version information (set via ldflags during build)
	Version   = "dev"
	BuildDate = "unknown"
	GoVersion = runtime.Version()
)

var rootCmd = &cobra.Command{
	Use:   "botctl",
	Short: "bot_Abritage - Automated arbitrage trading bot CLI",
	Long: `bot_Abritage CLI Tool

Control and monitor your automated cryptocurrency arbitrage bot.

DISCLAIMER: This software is for educational purposes only.
Not financial advice. Use at your own risk.`,
	Version: fmt.Sprintf("%s (built: %s, go: %s)", Version, BuildDate, GoVersion),
	PersistentPreRun: func(cmd *cobra.Command, args []string) {
		// Load configuration (runs before every command)
		if err := initConfig(); err != nil {
			fmt.Fprintf(os.Stderr, "Error loading configuration: %v\n", err)
			os.Exit(1)
		}
	},
}

func init() {
	// Persistent flags (available to all commands)
	rootCmd.PersistentFlags().StringVar(&config.ConfigFile, "config", "", "config file (default: ~/.bot-abritage/config.yaml)")
	rootCmd.PersistentFlags().BoolVarP(&config.Debug, "debug", "d", false, "enable debug logging")

	// Add subcommands (stubs for now, full implementation in later stories)
	rootCmd.AddCommand(commands.InitCmd)       // Story 1.3
	rootCmd.AddCommand(commands.StartCmd)      // Story 2.2
	rootCmd.AddCommand(commands.StopCmd)       // Story 2.2
	rootCmd.AddCommand(commands.StatusCmd)     // Story 4.5
	rootCmd.AddCommand(commands.PauseCmd)      // Story 2.2
	rootCmd.AddCommand(commands.ResumeCmd)     // Story 2.2
	rootCmd.AddCommand(commands.EmergencyStopCmd) // Story 2.3
}

func initConfig() error {
	// Load .env file for secrets (ignore error if not found)
	_ = godotenv.Load()

	// Setup Viper
	viper.SetConfigName("config")
	viper.SetConfigType("yaml")

	// Config file search paths
	viper.AddConfigPath("$HOME/.bot-abritage")
	viper.AddConfigPath(".")

	// Allow config file override via flag
	if config.ConfigFile != "" {
		viper.SetConfigFile(config.ConfigFile)
	}

	// Read config file (ignore error if not exists)
	if err := viper.ReadInConfig(); err != nil {
		if _, ok := err.(viper.ConfigFileNotFoundError); !ok {
			return fmt.Errorf("reading config: %w", err)
		}
		// Config file not found is OK (will be created by init command)
	}

	// Environment variables override
	viper.SetEnvPrefix("BOT")
	viper.AutomaticEnv()

	// Unmarshal into config struct
	if err := viper.Unmarshal(&config.Current); err != nil {
		return fmt.Errorf("unmarshaling config: %w", err)
	}

	return nil
}

func main() {
	if err := rootCmd.Execute(); err != nil {
		fmt.Fprintf(os.Stderr, "Error: %v\n", err)
		os.Exit(1)
	}
}
```

**Build with Version Info:**
```bash
# Makefile target for building with version
build:
	go build -ldflags="-X main.Version=$(VERSION) -X main.BuildDate=$(shell date -u +%Y-%m-%dT%H:%M:%SZ)" -o botctl ./cmd/botctl
```

### Implementation: Command Stubs

**Example: cmd/botctl/commands/init.go**

```go
package commands

import (
	"fmt"

	"github.com/spf13/cobra"
)

var InitCmd = &cobra.Command{
	Use:   "init",
	Short: "Initialize bot_Abritage configuration",
	Long: `Interactive configuration wizard for bot_Abritage.

This command will guide you through setting up:
  - Trading limits (max trades, amounts, exposure)
  - Operating mode (dry-run, paper, live)
  - API timeouts and connection settings

Configuration will be saved to: ~/.bot-abritage/config.yaml`,
	Run: func(cmd *cobra.Command, args []string) {
		fmt.Println("Configuration wizard - Coming in Story 1.3")
		fmt.Println("This will create ~/.bot-abritage/config.yaml")
		// TODO: Story 1.3 - Implement full wizard
	},
}
```

**Example: cmd/botctl/commands/start.go**

```go
package commands

import (
	"fmt"

	"github.com/spf13/cobra"
)

var StartCmd = &cobra.Command{
	Use:   "start",
	Short: "Start the bot daemon",
	Long: `Start the bot_Abritage daemon service in the background.

The daemon will:
  - Load configuration from config.yaml
  - Validate API credentials
  - Begin monitoring price spreads
  - Execute trades according to configured limits`,
	Run: func(cmd *cobra.Command, args []string) {
		fmt.Println("Starting bot daemon - Coming in Story 2.2")
		// TODO: Story 2.2 - Implement daemon start
	},
}

func init() {
	// Add flags specific to start command
	StartCmd.Flags().Int("max-trades", 0, "override max_trades_per_day")
	StartCmd.Flags().Int("max-amount", 0, "override max_amount_per_trade_usd")
	StartCmd.Flags().Bool("dry-run", false, "force dry-run mode")
}
```

**Example: cmd/botctl/commands/status.go**

```go
package commands

import (
	"fmt"

	"github.com/spf13/cobra"
)

var StatusCmd = &cobra.Command{
	Use:   "status",
	Short: "Show bot status",
	Long: `Display the current status of the bot daemon.

Shows:
  - Bot state (RUNNING, PAUSED, SAFE MODE, ERROR)
  - Operating mode (dry-run, paper, live)
  - Uptime and last heartbeat
  - Trades executed today
  - Recent incidents`,
	Run: func(cmd *cobra.Command, args []string) {
		fmt.Println("Bot Status - Coming in Story 4.5")
		// TODO: Story 4.5 - Implement status display
	},
}

func init() {
	StatusCmd.Flags().Bool("json", false, "output status as JSON")
}
```

**Similar stubs for:** `stop.go`, `pause.go`, `resume.go`, `emergency_stop.go`

### Implementation: Internal Config Package

**internal/config/types.go**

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
	// Trading Limits
	MaxTradesPerDay        int `mapstructure:"max_trades_per_day"`
	MaxAmountPerTradeUSD   int `mapstructure:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD    int `mapstructure:"max_total_exposure_usd"`

	// Operating Mode
	Mode string `mapstructure:"mode"` // "dry-run", "paper", "live"

	// API Settings
	APITimeoutSeconds int `mapstructure:"api_timeout_seconds"`

	// Dashboard
	DashboardPort int `mapstructure:"dashboard_port"`

	// Advanced (optional)
	LogLevel string `mapstructure:"log_level"`
}

// Default returns a Config with sensible defaults
func Default() Config {
	return Config{
		MaxTradesPerDay:      10,
		MaxAmountPerTradeUSD: 250,
		MaxTotalExposureUSD:  1000,
		Mode:                 "dry-run",
		APITimeoutSeconds:    5,
		DashboardPort:        8080,
		LogLevel:             "info",
	}
}
```

**internal/config/config.go**

```go
package config

import (
	"fmt"
	"os"
	"path/filepath"

	"github.com/spf13/viper"
)

// ConfigDir returns the configuration directory path
func ConfigDir() (string, error) {
	home, err := os.UserHomeDir()
	if err != nil {
		return "", fmt.Errorf("getting home directory: %w", err)
	}
	return filepath.Join(home, ".bot-abritage"), nil
}

// ConfigPath returns the full path to config.yaml
func ConfigPath() (string, error) {
	dir, err := ConfigDir()
	if err != nil {
		return "", err
	}
	return filepath.Join(dir, "config.yaml"), nil
}

// Save writes the current configuration to disk
func Save(cfg Config) error {
	configPath, err := ConfigPath()
	if err != nil {
		return fmt.Errorf("getting config path: %w", err)
	}

	// Ensure config directory exists
	if err := os.MkdirAll(filepath.Dir(configPath), 0755); err != nil {
		return fmt.Errorf("creating config directory: %w", err)
	}

	// Marshal config to viper
	viper.Set("max_trades_per_day", cfg.MaxTradesPerDay)
	viper.Set("max_amount_per_trade_usd", cfg.MaxAmountPerTradeUSD)
	viper.Set("max_total_exposure_usd", cfg.MaxTotalExposureUSD)
	viper.Set("mode", cfg.Mode)
	viper.Set("api_timeout_seconds", cfg.APITimeoutSeconds)
	viper.Set("dashboard_port", cfg.DashboardPort)
	viper.Set("log_level", cfg.LogLevel)

	// Write config file
	if err := viper.WriteConfigAs(configPath); err != nil {
		return fmt.Errorf("writing config: %w", err)
	}

	return nil
}

// Load reads configuration from file and environment
func Load() (Config, error) {
	cfg := Default()

	// Viper loading happens in main.go initConfig()
	// Here we just return the current config
	cfg = Current

	return cfg, nil
}
```

### Viper Configuration Patterns

**Pattern 1: YAML Config File**
```yaml
# ~/.bot-abritage/config.yaml
max_trades_per_day: 10
max_amount_per_trade_usd: 250
max_total_exposure_usd: 1000
mode: "dry-run"
api_timeout_seconds: 5
dashboard_port: 8080
log_level: "info"
```

**Pattern 2: Environment Variable Override**
```bash
# Environment variables override YAML (BOT_ prefix)
export BOT_MODE="live"
export BOT_MAX_TRADES_PER_DAY=20
export BOT_API_TIMEOUT_SECONDS=10

# Viper automatically maps: BOT_MODE → mode
```

**Pattern 3: Secrets in .env**
```bash
# ~/.bot-abritage/.env (NEVER commit to Git)
ASCENDEX_API_KEY=abc123
ASCENDEX_API_SECRET=xyz789
MTPELERIN_API_KEY=def456
MTPELERIN_API_SECRET=uvw012
TELEGRAM_BOT_TOKEN=bot_token_here
BOT_AUTH_TOKEN=random_32_char_token
```

**Pattern 4: CLI Flag Override**
```bash
# Flags have highest priority
botctl start --max-trades 5 --dry-run
```

**Configuration Priority (highest to lowest):**
1. CLI flags (`--max-trades 5`)
2. Environment variables (`BOT_MODE=live`)
3. Config file (`~/.bot-abritage/config.yaml`)
4. Default values (in code)

### Testing the CLI

**Test 1: Version Command**
```bash
$ ./botctl --version
botctl version 1.0.0 (built: 2026-02-06T10:30:00Z, go: go1.23.1)
```

**Test 2: Help Command**
```bash
$ ./botctl --help
bot_Abritage CLI Tool

Control and monitor your automated cryptocurrency arbitrage bot.

DISCLAIMER: This software is for educational purposes only.
Not financial advice. Use at your own risk.

Usage:
  botctl [command]

Available Commands:
  init              Initialize bot_Abritage configuration
  start             Start the bot daemon
  stop              Stop the bot daemon
  status            Show bot status
  pause             Pause trading
  resume            Resume trading
  emergency-stop    Immediately halt trading with confirmation
  help              Help about any command

Flags:
      --config string   config file (default: ~/.bot-abritage/config.yaml)
  -d, --debug          enable debug logging
  -h, --help           help for botctl
  -v, --version        version for botctl

Use "botctl [command] --help" for more information about a command.
```

**Test 3: Command-Specific Help**
```bash
$ ./botctl init --help
Interactive configuration wizard for bot_Abritage.

This command will guide you through setting up:
  - Trading limits (max trades, amounts, exposure)
  - Operating mode (dry-run, paper, live)
  - API timeouts and connection settings

Configuration will be saved to: ~/.bot-abritage/config.yaml

Usage:
  botctl init [flags]

Flags:
  -h, --help   help for init

Global Flags:
      --config string   config file (default: ~/.bot-abritage/config.yaml)
  -d, --debug          enable debug logging
```

**Test 4: Config Loading**
```bash
# Create test config
mkdir -p ~/.bot-abritage
cat > ~/.bot-abritage/config.yaml <<EOF
max_trades_per_day: 15
mode: "paper"
EOF

# Test loading
$ ./botctl status --debug
Debug: Config loaded from: /home/user/.bot-abritage/config.yaml
Debug: max_trades_per_day = 15
Debug: mode = paper
Bot Status - Coming in Story 4.5
```

### Critical Cobra Rules (from project-context.md)

**✅ DO:**
- Place commands in `cmd/botctl/main.go` and `cmd/botctl/commands/`
- Use persistent flags for global configuration
- Validate arguments before `Run`: `Args: cobra.ExactArgs(1)`
- Keep command handlers thin (orchestrate, don't implement logic)

**❌ DON'T:**
- Put business logic in command handlers
- Mix daemon code with CLI code
- Forget to add `--help` to commands
- Use inconsistent command naming

**Error Handling in Commands:**
```go
// ✅ CORRECT - Return errors, let Cobra handle
Run: func(cmd *cobra.Command, args []string) error {
	if err := doSomething(); err != nil {
		return fmt.Errorf("starting daemon: %w", err)
	}
	return nil
},

// ❌ WRONG - Exit directly
Run: func(cmd *cobra.Command, args []string) {
	if err := doSomething(); err != nil {
		fmt.Println("Error:", err)
		os.Exit(1)  // Don't do this!
	}
},
```

### Integration with Other Stories

**Story 1.3 (Configuration File Generation):**
- `botctl init` wizard implemented
- Creates `~/.bot-abritage/config.yaml`
- Validates all fields

**Story 1.4 (Secrets Management):**
- godotenv integration loads `.env`
- Secrets never in config.yaml
- Viper reads from environment

**Story 1.5 (CLI Overrides):**
- Add flags to start command: `--max-trades`, `--max-amount`, `--dry-run`
- Flag values override config file
- Log which parameters were overridden

**Story 2.2 (Control Commands):**
- Implement full `start`, `stop`, `pause`, `resume` commands
- HTTP API client to communicate with daemon
- PID file management

**Story 4.5 (Status Command):**
- Implement full `status` command with JSON output
- Query daemon via HTTP API
- Display formatted status information

### References

**Story Source:**
- Epic 1, Story 1.2: `_bmad-output/planning-artifacts/epics.md` lines 515-540

**Architecture Requirements:**
- **ARCH-3:** CLI Framework (Cobra v1.8+ with Viper for configuration)

**Functional Requirements:**
- **FR2:** User #0 can initialize configuration via `bot init` command

**Project Context:**
- Cobra CLI rules: `_bmad-output/project-context.md` lines 124-128
- Error handling patterns: lines 72-75

**External Documentation:**
- [Cobra User Guide](https://github.com/spf13/cobra/blob/main/user_guide.md)
- [Viper Documentation](https://github.com/spf13/viper)
- [godotenv Documentation](https://github.com/joho/godotenv)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- cmd/botctl/main.go (Cobra root command setup)
- cmd/botctl/commands/init.go (stub)
- cmd/botctl/commands/start.go (stub)
- cmd/botctl/commands/stop.go (stub)
- cmd/botctl/commands/status.go (stub)
- cmd/botctl/commands/pause.go (stub)
- cmd/botctl/commands/resume.go (stub)
- cmd/botctl/commands/emergency_stop.go (stub)
- internal/config/config.go (Viper integration)
- internal/config/types.go (Config struct)
