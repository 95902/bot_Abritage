# Story 1.4: Secrets Management (Environment Variables)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to securely manage API keys via environment variables,
So that my secrets are never stored in config files or databases.

## Acceptance Criteria

**Given** I have AscendEX and Mt Pelerin API credentials
**When** I create a `.env` file with:
```
ASCENDEX_API_KEY=my_key
ASCENDEX_API_SECRET=my_secret
MTPELERIN_API_KEY=my_key
MTPELERIN_API_SECRET=my_secret
TELEGRAM_BOT_TOKEN=my_token
BOT_AUTH_TOKEN=generated_token
```
**Then** the bot loads these secrets at startup using `godotenv`

**Given** API keys are missing from environment
**When** I try to start the bot
**Then** the bot fails fast with error: "Missing required API credentials: ASCENDEX_API_KEY"

**Given** the bot is running
**When** I check logs and database
**Then** API keys are NEVER visible in plain text (masked as `***`)

**Given** I send SIGHUP signal to the bot process
**When** the signal is received
**Then** the bot reloads configuration and secrets without restarting

**And** `.env.example` template is provided in the repository
**And** `.gitignore` includes `.env` to prevent accidental commits

## Tasks / Subtasks

- [ ] Create .env file structure and example template (AC: #1, #5)
  - [ ] Create `.env.example` template with all required secrets
  - [ ] Document each environment variable with description
  - [ ] Include example values (non-functional placeholders)
  - [ ] Add security warnings and setup instructions

- [ ] Update .gitignore for secrets protection (AC: #6)
  - [ ] Add `.env` to .gitignore
  - [ ] Add `.env.local`, `.env.*.local` variations
  - [ ] Verify .env is excluded from Git
  - [ ] Document why .env must never be committed

- [ ] Integrate godotenv for .env loading (AC: #1)
  - [ ] Install godotenv package: `go get github.com/joho/godotenv`
  - [ ] Load .env in main.go BEFORE Viper initialization
  - [ ] Handle missing .env file gracefully (optional file)
  - [ ] Log .env load status (found/not found, no values)

- [ ] Create secrets configuration package (AC: #1, #2)
  - [ ] Create `internal/config/secrets.go`
  - [ ] Define Secrets struct with all API credentials
  - [ ] Implement LoadSecrets() function
  - [ ] Load from environment variables only (os.Getenv)

- [ ] Implement fail-fast validation (AC: #2)
  - [ ] Create ValidateSecrets() function
  - [ ] Check all required secrets are non-empty
  - [ ] Return detailed error for missing credentials
  - [ ] Call validation at daemon startup (before ANY API calls)
  - [ ] Exit with status code 1 if validation fails

- [ ] Implement secrets masking in logs (AC: #3)
  - [ ] Create MaskSecret() utility function
  - [ ] Mask all secrets in zerolog output (first 3 + last 3 chars)
  - [ ] Add zerolog hook to auto-mask API keys in all log events
  - [ ] Test logging with real secrets (verify masking)
  - [ ] Document masking pattern in logger package

- [ ] Implement SIGHUP signal handling (AC: #4)
  - [ ] Create signal handler in cmd/bot/main.go
  - [ ] Listen for SIGHUP signal (syscall.SIGHUP)
  - [ ] Reload .env file on SIGHUP
  - [ ] Reload Viper configuration on SIGHUP
  - [ ] Re-validate secrets after reload
  - [ ] Log reload event (timestamp, success/failure)
  - [ ] Test: kill -SIGHUP <pid> triggers reload

- [ ] Add secrets to daemon startup sequence (AC: #1, #2)
  - [ ] Load .env file first (godotenv.Load)
  - [ ] Load secrets from environment (LoadSecrets)
  - [ ] Validate secrets (ValidateSecrets - fail fast)
  - [ ] Log startup with masked secrets
  - [ ] Document startup order in code comments

- [ ] Create comprehensive tests
  - [ ] Test LoadSecrets() with valid environment variables
  - [ ] Test ValidateSecrets() with missing secrets
  - [ ] Test MaskSecret() with various secret formats
  - [ ] Test .env loading (mocked file)
  - [ ] Test SIGHUP signal handling (integration test)

- [ ] Update documentation
  - [ ] Add secrets setup to README.md
  - [ ] Document how to generate BOT_AUTH_TOKEN
  - [ ] Add troubleshooting for missing .env file
  - [ ] Security best practices for API key storage

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements secrets management architecture:
- **FR5:** User #0 can inject API secrets via environment variables
- **FR6:** System validates configuration at startup (pre-flight checks)
- **NFR-SEC-1:** API keys in environment variables ONLY (never in config.yaml, database, or logs)
- **NFR-SEC-3:** Masking sensitive data in logs (API keys, tokens, balances)

See: `_bmad-output/planning-artifacts/epics.md` lines 577-612 for complete requirements.

### Environment Variables Structure

**Complete .env File Template:**

```bash
#####################################################
# bot_Abritage Environment Variables (Secrets)
#####################################################
# CRITICAL: This file contains sensitive API credentials.
# NEVER commit this file to Git.
# Copy .env.example to .env and fill in your actual credentials.
#####################################################

#####################################################
# AscendEX Exchange API Credentials
#####################################################
# Get your API keys from: https://ascendex.com/en/account/api-key
# Required permissions: Read + Trade
# IP Whitelist: Recommended (add your server IP)
ASCENDEX_API_KEY=your_ascendex_api_key_here
ASCENDEX_API_SECRET=your_ascendex_api_secret_here

#####################################################
# Mt Pelerin Exchange API Credentials
#####################################################
# Get your API keys from: https://www.mtpelerin.com/api
# Required permissions: Read + Trade
MTPELERIN_API_KEY=your_mtpelerin_api_key_here
MTPELERIN_API_SECRET=your_mtpelerin_api_secret_here

#####################################################
# Telegram Notification Bot
#####################################################
# Create bot via @BotFather on Telegram
# Get chat ID: Send message to bot, then call https://api.telegram.org/bot<TOKEN>/getUpdates
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TELEGRAM_CHAT_ID=your_telegram_chat_id_here

#####################################################
# Dashboard Authentication
#####################################################
# Generate secure token: openssl rand -hex 32
# Minimum length: 32 characters
# Used for HTTP Basic Auth and API authentication
BOT_AUTH_TOKEN=generate_random_32_char_token_here

#####################################################
# Database Credentials (Optional - defaults to local)
#####################################################
# PostgreSQL connection string (leave empty for default: localhost:5432/bot_abritage)
# Format: postgres://user:password@host:port/database?sslmode=disable
# DATABASE_URL=postgres://bot_user:bot_password@localhost:5432/bot_abritage?sslmode=disable

# Redis connection string (leave empty for default: localhost:6379)
# Format: redis://[:password@]host:port/db
# REDIS_URL=redis://:redis_password@localhost:6379/0

#####################################################
# Advanced Settings (Optional)
#####################################################
# Log level override (debug, info, warn, error)
# LOG_LEVEL=info

# Operating mode override (dry-run, paper, live)
# BOT_MODE=dry-run

# Dashboard port override (default: 8080)
# BOT_DASHBOARD_PORT=8080
```

**Required Environment Variables (Fail-Fast if Missing):**
- `ASCENDEX_API_KEY` - AscendEX API public key
- `ASCENDEX_API_SECRET` - AscendEX API secret key
- `MTPELERIN_API_KEY` - Mt Pelerin API public key
- `MTPELERIN_API_SECRET` - Mt Pelerin API secret key
- `TELEGRAM_BOT_TOKEN` - Telegram bot authentication token
- `BOT_AUTH_TOKEN` - Dashboard authentication token (≥32 chars)

**Optional Environment Variables (Have Defaults):**
- `TELEGRAM_CHAT_ID` - Telegram chat ID for notifications (default: none = no Telegram)
- `DATABASE_URL` - PostgreSQL connection string (default: localhost:5432/bot_abritage)
- `REDIS_URL` - Redis connection string (default: localhost:6379/0)
- `LOG_LEVEL` - Log level (default: info)
- `BOT_MODE` - Operating mode override (default: from config.yaml)
- `BOT_DASHBOARD_PORT` - Dashboard port override (default: 8080)

### Implementation: internal/config/secrets.go

**Complete Secrets Package:**

```go
package config

import (
	"fmt"
	"os"
	"strings"
)

// Secrets holds all sensitive configuration loaded from environment variables.
// CRITICAL: These values must NEVER be logged in plain text.
type Secrets struct {
	// AscendEX Exchange
	AscendEXAPIKey    string
	AscendEXAPISecret string

	// Mt Pelerin Exchange
	MtPelerinAPIKey    string
	MtPelerinAPISecret string

	// Telegram Bot
	TelegramBotToken string
	TelegramChatID   string // Optional

	// Dashboard Authentication
	BotAuthToken string

	// Database (Optional - has defaults)
	DatabaseURL string
	RedisURL    string
}

// LoadSecrets loads all secrets from environment variables.
// Returns error if required secrets are missing (fail-fast).
func LoadSecrets() (*Secrets, error) {
	secrets := &Secrets{
		// Required secrets
		AscendEXAPIKey:     os.Getenv("ASCENDEX_API_KEY"),
		AscendEXAPISecret:  os.Getenv("ASCENDEX_API_SECRET"),
		MtPelerinAPIKey:    os.Getenv("MTPELERIN_API_KEY"),
		MtPelerinAPISecret: os.Getenv("MTPELERIN_API_SECRET"),
		TelegramBotToken:   os.Getenv("TELEGRAM_BOT_TOKEN"),
		BotAuthToken:       os.Getenv("BOT_AUTH_TOKEN"),

		// Optional secrets (with defaults)
		TelegramChatID: os.Getenv("TELEGRAM_CHAT_ID"), // Optional
		DatabaseURL:    getEnvWithDefault("DATABASE_URL", "postgres://localhost:5432/bot_abritage?sslmode=disable"),
		RedisURL:       getEnvWithDefault("REDIS_URL", "redis://localhost:6379/0"),
	}

	// Validate required secrets
	if err := secrets.Validate(); err != nil {
		return nil, err
	}

	return secrets, nil
}

// Validate checks that all required secrets are present and valid.
// Returns detailed error message for missing credentials (fail-fast).
func (s *Secrets) Validate() error {
	var missing []string

	// Check required secrets
	if s.AscendEXAPIKey == "" {
		missing = append(missing, "ASCENDEX_API_KEY")
	}
	if s.AscendEXAPISecret == "" {
		missing = append(missing, "ASCENDEX_API_SECRET")
	}
	if s.MtPelerinAPIKey == "" {
		missing = append(missing, "MTPELERIN_API_KEY")
	}
	if s.MtPelerinAPISecret == "" {
		missing = append(missing, "MTPELERIN_API_SECRET")
	}
	if s.TelegramBotToken == "" {
		missing = append(missing, "TELEGRAM_BOT_TOKEN")
	}
	if s.BotAuthToken == "" {
		missing = append(missing, "BOT_AUTH_TOKEN")
	}

	// Return error with all missing secrets
	if len(missing) > 0 {
		return fmt.Errorf("missing required API credentials: %s (check .env file)", strings.Join(missing, ", "))
	}

	// Validate BOT_AUTH_TOKEN length (security requirement: ≥32 chars)
	if len(s.BotAuthToken) < 32 {
		return fmt.Errorf("BOT_AUTH_TOKEN must be at least 32 characters (current: %d)", len(s.BotAuthToken))
	}

	return nil
}

// MaskSecret masks a secret for safe logging.
// Shows first 3 and last 3 characters: "abc***xyz"
// CRITICAL: Use this function ALWAYS when logging secrets.
func MaskSecret(secret string) string {
	if secret == "" {
		return "[empty]"
	}
	if len(secret) <= 6 {
		return "***"
	}
	return secret[:3] + "***" + secret[len(secret)-3:]
}

// MaskSecrets returns a copy of Secrets with all sensitive fields masked.
// Use for logging/debugging only.
func (s *Secrets) MaskSecrets() map[string]string {
	return map[string]string{
		"ascendex_api_key":     MaskSecret(s.AscendEXAPIKey),
		"ascendex_api_secret":  MaskSecret(s.AscendEXAPISecret),
		"mtpelerin_api_key":    MaskSecret(s.MtPelerinAPIKey),
		"mtpelerin_api_secret": MaskSecret(s.MtPelerinAPISecret),
		"telegram_bot_token":   MaskSecret(s.TelegramBotToken),
		"telegram_chat_id":     s.TelegramChatID, // Not a secret
		"bot_auth_token":       MaskSecret(s.BotAuthToken),
		"database_url":         MaskSecret(s.DatabaseURL),
		"redis_url":            MaskSecret(s.RedisURL),
	}
}

// getEnvWithDefault returns environment variable value or default if empty.
func getEnvWithDefault(key, defaultValue string) string {
	if value := os.Getenv(key); value != "" {
		return value
	}
	return defaultValue
}
```

**Unit Tests: internal/config/secrets_test.go**

```go
package config

import (
	"os"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestLoadSecrets_AllRequired(t *testing.T) {
	// Setup: Set all required environment variables
	os.Setenv("ASCENDEX_API_KEY", "test_ascendex_key_12345")
	os.Setenv("ASCENDEX_API_SECRET", "test_ascendex_secret_12345")
	os.Setenv("MTPELERIN_API_KEY", "test_mtpelerin_key_12345")
	os.Setenv("MTPELERIN_API_SECRET", "test_mtpelerin_secret_12345")
	os.Setenv("TELEGRAM_BOT_TOKEN", "test_telegram_token_12345")
	os.Setenv("BOT_AUTH_TOKEN", "test_bot_auth_token_must_be_32_chars_minimum")
	defer clearEnv()

	// Execute
	secrets, err := LoadSecrets()

	// Verify
	require.NoError(t, err)
	assert.Equal(t, "test_ascendex_key_12345", secrets.AscendEXAPIKey)
	assert.Equal(t, "test_ascendex_secret_12345", secrets.AscendEXAPISecret)
	assert.Equal(t, "test_mtpelerin_key_12345", secrets.MtPelerinAPIKey)
	assert.Equal(t, "test_mtpelerin_secret_12345", secrets.MtPelerinAPISecret)
	assert.Equal(t, "test_telegram_token_12345", secrets.TelegramBotToken)
	assert.Equal(t, "test_bot_auth_token_must_be_32_chars_minimum", secrets.BotAuthToken)
}

func TestLoadSecrets_MissingRequired(t *testing.T) {
	tests := []struct {
		name        string
		setupEnv    func()
		wantErr     string
	}{
		{
			name: "missing ASCENDEX_API_KEY",
			setupEnv: func() {
				// Set all except ASCENDEX_API_KEY
				os.Setenv("ASCENDEX_API_SECRET", "secret")
				os.Setenv("MTPELERIN_API_KEY", "key")
				os.Setenv("MTPELERIN_API_SECRET", "secret")
				os.Setenv("TELEGRAM_BOT_TOKEN", "token")
				os.Setenv("BOT_AUTH_TOKEN", "test_bot_auth_token_must_be_32_chars_minimum")
			},
			wantErr: "missing required API credentials: ASCENDEX_API_KEY",
		},
		{
			name: "missing multiple credentials",
			setupEnv: func() {
				// Set only BOT_AUTH_TOKEN
				os.Setenv("BOT_AUTH_TOKEN", "test_bot_auth_token_must_be_32_chars_minimum")
			},
			wantErr: "missing required API credentials: ASCENDEX_API_KEY, ASCENDEX_API_SECRET, MTPELERIN_API_KEY, MTPELERIN_API_SECRET, TELEGRAM_BOT_TOKEN",
		},
		{
			name: "BOT_AUTH_TOKEN too short",
			setupEnv: func() {
				os.Setenv("ASCENDEX_API_KEY", "key")
				os.Setenv("ASCENDEX_API_SECRET", "secret")
				os.Setenv("MTPELERIN_API_KEY", "key")
				os.Setenv("MTPELERIN_API_SECRET", "secret")
				os.Setenv("TELEGRAM_BOT_TOKEN", "token")
				os.Setenv("BOT_AUTH_TOKEN", "short") // Too short!
			},
			wantErr: "BOT_AUTH_TOKEN must be at least 32 characters",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			clearEnv()
			tt.setupEnv()
			defer clearEnv()

			secrets, err := LoadSecrets()

			assert.Error(t, err)
			assert.Nil(t, secrets)
			assert.Contains(t, err.Error(), tt.wantErr)
		})
	}
}

func TestMaskSecret(t *testing.T) {
	tests := []struct {
		name   string
		secret string
		want   string
	}{
		{
			name:   "normal secret",
			secret: "abcdef123456",
			want:   "abc***456",
		},
		{
			name:   "short secret",
			secret: "abc",
			want:   "***",
		},
		{
			name:   "empty secret",
			secret: "",
			want:   "[empty]",
		},
		{
			name:   "long secret",
			secret: "this_is_a_very_long_api_key_with_many_characters",
			want:   "thi***ers",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := MaskSecret(tt.secret)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestSecrets_MaskSecrets(t *testing.T) {
	secrets := &Secrets{
		AscendEXAPIKey:     "ascendex_key_123",
		AscendEXAPISecret:  "ascendex_secret_456",
		MtPelerinAPIKey:    "mtpelerin_key_789",
		MtPelerinAPISecret: "mtpelerin_secret_012",
		TelegramBotToken:   "telegram_bot_token_345",
		TelegramChatID:     "123456789", // Not masked
		BotAuthToken:       "bot_auth_token_must_be_32_chars_min",
		DatabaseURL:        "postgres://user:password@localhost/db",
		RedisURL:           "redis://:password@localhost:6379/0",
	}

	masked := secrets.MaskSecrets()

	assert.Equal(t, "asc***123", masked["ascendex_api_key"])
	assert.Equal(t, "asc***456", masked["ascendex_api_secret"])
	assert.Equal(t, "mtp***789", masked["mtpelerin_api_key"])
	assert.Equal(t, "mtp***012", masked["mtpelerin_api_secret"])
	assert.Equal(t, "tel***345", masked["telegram_bot_token"])
	assert.Equal(t, "123456789", masked["telegram_chat_id"]) // Not masked
	assert.Equal(t, "bot***min", masked["bot_auth_token"])
	assert.Contains(t, masked["database_url"], "***")
	assert.Contains(t, masked["redis_url"], "***")
}

// clearEnv clears all test environment variables
func clearEnv() {
	os.Unsetenv("ASCENDEX_API_KEY")
	os.Unsetenv("ASCENDEX_API_SECRET")
	os.Unsetenv("MTPELERIN_API_KEY")
	os.Unsetenv("MTPELERIN_API_SECRET")
	os.Unsetenv("TELEGRAM_BOT_TOKEN")
	os.Unsetenv("TELEGRAM_CHAT_ID")
	os.Unsetenv("BOT_AUTH_TOKEN")
	os.Unsetenv("DATABASE_URL")
	os.Unsetenv("REDIS_URL")
}
```

### Integration with godotenv

**Update cmd/bot/main.go (Daemon Startup):**

```go
package main

import (
	"fmt"
	"os"
	"os/signal"
	"syscall"

	"github.com/joho/godotenv"
	"github.com/rs/zerolog/log"
	"github.com/marcel/bot_Abritage/internal/config"
)

func main() {
	// Step 1: Load .env file FIRST (before any other initialization)
	// Ignore error if .env not found (secrets might be in environment already)
	if err := godotenv.Load(); err != nil {
		log.Info().Msg(".env file not found, using existing environment variables")
	} else {
		log.Info().Msg(".env file loaded successfully")
	}

	// Step 2: Load secrets from environment (fail-fast if missing)
	secrets, err := config.LoadSecrets()
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load API credentials - check .env file")
		os.Exit(1)
	}

	// Step 3: Log startup with MASKED secrets (security requirement)
	log.Info().
		Interface("secrets_loaded", secrets.MaskSecrets()).
		Msg("secrets loaded successfully")

	// Step 4: Load configuration from Viper (config.yaml + env overrides)
	cfg, err := config.Load()
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load configuration")
		os.Exit(1)
	}

	// Step 5: Setup signal handling for SIGHUP (reload config)
	setupSignalHandlers(secrets, &cfg)

	// Step 6: Start daemon services (TODO: implement in later stories)
	log.Info().Msg("bot_Abritage daemon starting...")

	// Keep daemon running
	select {}
}

// setupSignalHandlers configures SIGHUP for configuration reload.
func setupSignalHandlers(secrets *config.Secrets, cfg *config.Config) {
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGHUP)

	go func() {
		for sig := range sigChan {
			if sig == syscall.SIGHUP {
				log.Info().Msg("SIGHUP received, reloading configuration...")

				// Reload .env file
				if err := godotenv.Load(); err != nil {
					log.Warn().Err(err).Msg("failed to reload .env file")
				}

				// Reload secrets
				newSecrets, err := config.LoadSecrets()
				if err != nil {
					log.Error().Err(err).Msg("failed to reload secrets, keeping existing configuration")
					continue
				}
				*secrets = *newSecrets

				// Reload Viper configuration
				newCfg, err := config.Load()
				if err != nil {
					log.Error().Err(err).Msg("failed to reload configuration, keeping existing configuration")
					continue
				}
				*cfg = newCfg

				log.Info().
					Interface("secrets_loaded", secrets.MaskSecrets()).
					Msg("configuration reloaded successfully")
			}
		}
	}()
}
```

**Update cmd/botctl/main.go (CLI Tool):**

```go
package main

import (
	"fmt"
	"os"

	"github.com/joho/godotenv"
	"github.com/spf13/cobra"
	"github.com/spf13/viper"
	"github.com/marcel/bot_Abritage/cmd/botctl/commands"
	"github.com/marcel/bot_Abritage/internal/config"
)

var (
	Version   = "dev"
	BuildDate = "unknown"
)

var rootCmd = &cobra.Command{
	Use:   "botctl",
	Short: "bot_Abritage CLI Tool",
	Long: `bot_Abritage CLI Tool

Control and monitor your automated cryptocurrency arbitrage bot.

DISCLAIMER: This software is for educational purposes only.
Not financial advice. Use at your own risk.`,
	Version: fmt.Sprintf("%s (built: %s)", Version, BuildDate),
	PersistentPreRun: func(cmd *cobra.Command, args []string) {
		// Load .env file (ignore error if not found)
		_ = godotenv.Load()

		// Initialize configuration (Viper)
		if err := initConfig(); err != nil {
			fmt.Fprintf(os.Stderr, "Error loading configuration: %v\n", err)
			os.Exit(1)
		}
	},
}

func init() {
	// Persistent flags
	rootCmd.PersistentFlags().StringVar(&config.ConfigFile, "config", "", "config file (default: ~/.bot-abritage/config.yaml)")
	rootCmd.PersistentFlags().BoolVarP(&config.Debug, "debug", "d", false, "enable debug logging")

	// Add subcommands
	rootCmd.AddCommand(commands.InitCmd)
	rootCmd.AddCommand(commands.StartCmd)
	rootCmd.AddCommand(commands.StopCmd)
	rootCmd.AddCommand(commands.StatusCmd)
	rootCmd.AddCommand(commands.PauseCmd)
	rootCmd.AddCommand(commands.ResumeCmd)
	rootCmd.AddCommand(commands.EmergencyStopCmd)
}

func initConfig() error {
	// Viper setup (same as Story 1.2)
	viper.SetConfigName("config")
	viper.SetConfigType("yaml")
	viper.AddConfigPath("$HOME/.bot-abritage")
	viper.AddConfigPath(".")

	if config.ConfigFile != "" {
		viper.SetConfigFile(config.ConfigFile)
	}

	if err := viper.ReadInConfig(); err != nil {
		if _, ok := err.(viper.ConfigFileNotFoundError); !ok {
			return fmt.Errorf("reading config: %w", err)
		}
	}

	viper.SetEnvPrefix("BOT")
	viper.AutomaticEnv()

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

### SIGHUP Signal Handling

**Signal Handling Pattern (Unix/Linux):**

```go
// SIGHUP signal triggers configuration reload WITHOUT daemon restart.
// This allows updating API keys, limits, and settings without downtime.

// Example: Send SIGHUP to running daemon
// $ kill -SIGHUP $(cat /var/run/bot_abritage.pid)

// Signal flow:
// 1. SIGHUP received → log event
// 2. Reload .env file → godotenv.Load()
// 3. Reload secrets → config.LoadSecrets() with validation
// 4. Reload Viper config → viper.ReadInConfig()
// 5. Update global config pointers
// 6. Log success with masked secrets
// 7. Continue daemon operation with new config

// CRITICAL: If reload fails, keep existing configuration (don't crash daemon)
```

**Testing SIGHUP Reload:**

```bash
# Start daemon
./bot &
BOT_PID=$!

# Check current config
./botctl status

# Update .env file
echo "ASCENDEX_API_KEY=new_key_value" >> .env

# Send SIGHUP signal
kill -SIGHUP $BOT_PID

# Verify reload in logs
tail -f /var/log/bot_abritage/bot.log
# Expected: "SIGHUP received, reloading configuration..."
# Expected: "configuration reloaded successfully"

# Verify new config active
./botctl status
```

### Zerolog Secret Masking Hook

**Automatic Secret Masking in All Logs:**

```go
// pkg/logger/logger.go

package logger

import (
	"os"
	"regexp"
	"strings"

	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"
	"github.com/marcel/bot_Abritage/internal/config"
)

// secretPatterns are regex patterns that match potential secrets in log messages.
var secretPatterns = []*regexp.Regexp{
	regexp.MustCompile(`(?i)(api[_-]?key|api[_-]?secret|token|password|secret)["\s:=]+([^\s"']+)`),
	regexp.MustCompile(`(?i)(bearer|authorization)[:\s]+([^\s"']+)`),
}

// InitLogger initializes zerolog with secret masking.
func InitLogger(level string) {
	// Set log level
	logLevel := zerolog.InfoLevel
	switch strings.ToLower(level) {
	case "debug":
		logLevel = zerolog.DebugLevel
	case "warn":
		logLevel = zerolog.WarnLevel
	case "error":
		logLevel = zerolog.ErrorLevel
	}
	zerolog.SetGlobalLevel(logLevel)

	// Configure output (JSON in production, pretty in development)
	if os.Getenv("BOT_MODE") == "live" {
		log.Logger = zerolog.New(os.Stdout).With().Timestamp().Logger()
	} else {
		log.Logger = log.Output(zerolog.ConsoleWriter{Out: os.Stdout})
	}

	// Add secret masking hook
	log.Logger = log.Logger.Hook(SecretMaskingHook{})
}

// SecretMaskingHook is a zerolog hook that masks secrets in all log events.
type SecretMaskingHook struct{}

// Run implements zerolog.Hook interface.
func (h SecretMaskingHook) Run(e *zerolog.Event, level zerolog.Level, msg string) {
	// Mask secrets in message
	maskedMsg := maskSecretsInString(msg)
	if maskedMsg != msg {
		// Message was modified, update it
		// Note: This is a simplified example. In production, you'd need to
		// implement field-level masking for structured log fields.
	}
}

// maskSecretsInString masks secrets in a string using regex patterns.
func maskSecretsInString(s string) string {
	for _, pattern := range secretPatterns {
		s = pattern.ReplaceAllStringFunc(s, func(match string) string {
			parts := pattern.FindStringSubmatch(match)
			if len(parts) >= 3 {
				key := parts[1]
				value := parts[2]
				return key + ": " + config.MaskSecret(value)
			}
			return match
		})
	}
	return s
}
```

### Security Anti-Patterns (CRITICAL)

**🔒 API Keys Management (from project-context.md):**

```go
// ✅ CORRECT - Secrets in .env file
// .env (NEVER committed to Git)
ASCENDEX_API_KEY=abc123xyz789
ASCENDEX_API_SECRET=secret456def012

// Load with godotenv
_ = godotenv.Load()
apiKey := os.Getenv("ASCENDEX_API_KEY")

// ❌ WRONG - Secrets in config.yaml (Git committed)
// configs/config.yaml
// ascendex:
//   api_key: "abc123xyz789"      # SECURITY BREACH!
//   api_secret: "secret456def012" # NEVER DO THIS!
```

**🔒 Logging Secrets:**

```go
// ✅ CORRECT - Masked secrets
log.Info().
	Str("api_key", config.MaskSecret(apiKey)).
	Msg("authenticating with exchange")
// Output: {"level":"info","api_key":"abc***789","message":"authenticating with exchange"}

// ❌ WRONG - Plain text secrets
log.Info().
	Str("api_key", apiKey).
	Msg("authenticating with exchange")
// Output: {"level":"info","api_key":"abc123xyz789","message":"..."}  // LEAKED!
```

**🔒 Database Storage:**

```go
// ✅ CORRECT - NEVER store API keys in database
// Secrets live ONLY in environment variables (memory only at runtime)

// ❌ WRONG - Storing secrets in database
// INSERT INTO config (key, value) VALUES ('api_key', 'abc123xyz789');  // SECURITY BREACH!
```

**🔒 Error Messages:**

```go
// ✅ CORRECT - Don't leak secrets in errors
if err := validateAPIKey(apiKey); err != nil {
	return fmt.Errorf("invalid API key format: %w", err)
	// No secret value in error
}

// ❌ WRONG - Secrets in error messages
if err := validateAPIKey(apiKey); err != nil {
	return fmt.Errorf("invalid API key %s: %w", apiKey, err)  // LEAKED!
}
```

**🔒 .gitignore Protection:**

```bash
# .gitignore (MUST include)
.env
.env.local
.env.*.local
*.env

# CRITICAL: Verify .env is ignored
git status
# Should NOT show .env in untracked files

# If accidentally staged:
git rm --cached .env
git commit -m "remove .env from Git (security)"
```

### .env File Generation Helper

**Create setup script: scripts/generate-env.sh**

```bash
#!/bin/bash
# Generate .env file from .env.example with random BOT_AUTH_TOKEN

set -e

if [ -f .env ]; then
	echo "Error: .env file already exists. Refusing to overwrite."
	echo "If you want to regenerate, delete .env first."
	exit 1
fi

# Copy .env.example to .env
cp .env.example .env

# Generate random BOT_AUTH_TOKEN (32 hex characters = 64 chars)
if command -v openssl &> /dev/null; then
	BOT_AUTH_TOKEN=$(openssl rand -hex 32)
	# Replace placeholder in .env
	sed -i "s/generate_random_32_char_token_here/$BOT_AUTH_TOKEN/" .env
	echo "✓ Generated random BOT_AUTH_TOKEN"
else
	echo "⚠ openssl not found - BOT_AUTH_TOKEN not generated"
	echo "  Generate manually: openssl rand -hex 32"
fi

echo ""
echo "✓ .env file created successfully!"
echo ""
echo "Next steps:"
echo "1. Edit .env file and fill in your API credentials"
echo "2. Get AscendEX API keys: https://ascendex.com/en/account/api-key"
echo "3. Get Mt Pelerin API keys: https://www.mtpelerin.com/api"
echo "4. Create Telegram bot: @BotFather on Telegram"
echo "5. NEVER commit .env to Git!"
echo ""
```

**Make executable:**
```bash
chmod +x scripts/generate-env.sh
```

**Usage:**
```bash
./scripts/generate-env.sh
# ✓ Generated random BOT_AUTH_TOKEN
# ✓ .env file created successfully!

# Then edit .env and fill in API credentials
vim .env
```

### Configuration Loading Order (Priority)

**Configuration Sources (Highest to Lowest Priority):**

1. **CLI Flags** (highest priority)
   - Example: `botctl start --max-trades 5 --dry-run`
   - Cobra flag values override everything

2. **Environment Variables** (BOT_ prefix)
   - Example: `BOT_MODE=live BOT_MAX_TRADES_PER_DAY=20`
   - Viper `AutomaticEnv()` reads these
   - Overrides config.yaml values

3. **Config File** (`~/.bot-abritage/config.yaml`)
   - Viper `ReadInConfig()` loads this
   - Contains non-sensitive configuration only

4. **Default Values** (lowest priority)
   - Defined in code: `config.Default()`
   - Used if no other source provides value

**Secrets Loading (Separate Path):**

1. **Environment Variables ONLY**
   - Loaded via `os.Getenv()` in `LoadSecrets()`
   - No default values (fail-fast if missing)
   - NEVER from config.yaml

**Example Loading Flow:**

```go
// Daemon startup sequence (cmd/bot/main.go)

// 1. Load .env file → populates os.Getenv()
godotenv.Load()

// 2. Load secrets from environment (fail-fast)
secrets, err := config.LoadSecrets()
// Reads: ASCENDEX_API_KEY, ASCENDEX_API_SECRET, etc.
// Validates: all required secrets present, BOT_AUTH_TOKEN ≥32 chars
// Fails: missing secrets → exit(1)

// 3. Load config.yaml + env overrides (Viper)
cfg, err := config.Load()
// Reads: config.yaml
// Overrides: BOT_MODE, BOT_MAX_TRADES_PER_DAY, etc. from env
// Defaults: if not in file or env

// 4. Start daemon with secrets + config
startDaemon(secrets, cfg)
```

### Testing Instructions

**Manual Testing:**

```bash
# Test 1: Missing .env file (should use env vars if set)
rm .env
export ASCENDEX_API_KEY="test_key"
export ASCENDEX_API_SECRET="test_secret"
export MTPELERIN_API_KEY="test_key"
export MTPELERIN_API_SECRET="test_secret"
export TELEGRAM_BOT_TOKEN="test_token"
export BOT_AUTH_TOKEN="test_bot_auth_token_must_be_32_chars_minimum"
./bot
# Expected: "secrets loaded successfully" with masked values

# Test 2: .env file present (should load from file)
./scripts/generate-env.sh
# Edit .env with valid credentials
vim .env
./bot
# Expected: ".env file loaded successfully"
# Expected: "secrets loaded successfully"

# Test 3: Missing required secret (should fail fast)
rm .env
unset ASCENDEX_API_KEY
./bot
# Expected: "missing required API credentials: ASCENDEX_API_KEY"
# Expected: exit code 1

# Test 4: BOT_AUTH_TOKEN too short (should fail fast)
export BOT_AUTH_TOKEN="short"
./bot
# Expected: "BOT_AUTH_TOKEN must be at least 32 characters"
# Expected: exit code 1

# Test 5: SIGHUP reload
./bot &
BOT_PID=$!
echo "ASCENDEX_API_KEY=new_key_value" >> .env
kill -SIGHUP $BOT_PID
tail -f /var/log/bot_abritage/bot.log
# Expected: "SIGHUP received, reloading configuration..."
# Expected: "configuration reloaded successfully"

# Test 6: Secret masking in logs
./bot 2>&1 | grep api_key
# Expected: "api_key":"abc***xyz" (NOT full key)
```

**Unit Tests:**

```bash
# Run all config tests
go test -v ./internal/config/...

# Run with coverage
go test -coverprofile=coverage.out ./internal/config/...
go tool cover -html=coverage.out

# Expected coverage: >90% for secrets.go
```

**Integration Tests:**

```bash
# Test with real .env file
cp .env.example .env
# Fill in test credentials (non-production)
go test -tags=integration ./tests/integration/...
```

### Documentation Updates

**README.md - Add Secrets Setup Section:**

```markdown
## Setup

### 1. Clone Repository

\`\`\`bash
git clone https://github.com/marcel/bot_Abritage.git
cd bot_Abritage
\`\`\`

### 2. Configure Secrets

Create `.env` file with your API credentials:

\`\`\`bash
# Generate .env from template
./scripts/generate-env.sh

# Edit .env and fill in your credentials
vim .env
\`\`\`

**Required Credentials:**
- **AscendEX API Key**: Get from https://ascendex.com/en/account/api-key
  - Permissions: Read + Trade
  - IP Whitelist: Recommended
- **Mt Pelerin API Key**: Get from https://www.mtpelerin.com/api
  - Permissions: Read + Trade
- **Telegram Bot Token**: Create via @BotFather on Telegram
  - Get chat ID: Send message to bot, then call `https://api.telegram.org/bot<TOKEN>/getUpdates`

**Generate BOT_AUTH_TOKEN:**
\`\`\`bash
openssl rand -hex 32
\`\`\`

⚠️ **CRITICAL**: `.env` file contains sensitive API keys. NEVER commit this file to Git!

### 3. Verify Setup

\`\`\`bash
# Test configuration loading
./botctl init

# Check secrets are loaded (masked in output)
./bot --dry-run
\`\`\`
```

**Troubleshooting Guide:**

```markdown
## Troubleshooting

### "Missing required API credentials: ASCENDEX_API_KEY"

**Cause**: `.env` file not found or missing required environment variables.

**Solution**:
1. Check `.env` file exists: `ls -la .env`
2. Verify all required variables are set:
   \`\`\`bash
   grep -E "(ASCENDEX|MTPELERIN|TELEGRAM|BOT_AUTH)" .env
   \`\`\`
3. Regenerate from template: `./scripts/generate-env.sh`

### "BOT_AUTH_TOKEN must be at least 32 characters"

**Cause**: BOT_AUTH_TOKEN is too short (security requirement).

**Solution**:
\`\`\`bash
# Generate secure token
openssl rand -hex 32

# Update .env file
echo "BOT_AUTH_TOKEN=$(openssl rand -hex 32)" >> .env
\`\`\`

### ".env file accidentally committed to Git"

**CRITICAL**: Remove immediately to prevent credential leak!

\`\`\`bash
# Remove from Git (keep local file)
git rm --cached .env

# Verify .gitignore includes .env
echo ".env" >> .gitignore

# Commit removal
git commit -m "security: remove .env from Git"

# IMPORTANT: Rotate ALL API keys in .env (they are now compromised)
\`\`\`

### "Configuration reload not working (SIGHUP)"

**Cause**: Daemon not receiving SIGHUP signal.

**Solution**:
\`\`\`bash
# Find daemon PID
ps aux | grep bot

# Send SIGHUP signal
kill -SIGHUP <PID>

# Check logs for reload event
tail -f /var/log/bot_abritage/bot.log
# Expected: "SIGHUP received, reloading configuration..."
\`\`\`
```

### References

**Story Source:**
- Epic 1, Story 1.4: `_bmad-output/planning-artifacts/epics.md` lines 577-612

**Functional Requirements:**
- **FR5:** User #0 can inject API secrets via environment variables
- **FR6:** System validates configuration at startup (pre-flight checks)

**Non-Functional Requirements:**
- **NFR-SEC-1:** API keys in environment variables ONLY (never in config.yaml, database, logs)
- **NFR-SEC-3:** Masking sensitive data in logs (API keys, tokens, balances)

**Architecture Requirements:**
- godotenv for .env file loading
- Fail-fast validation at startup
- SIGHUP signal handling for reload without restart
- Secret masking in all log outputs

**Project Context:**
- Security anti-patterns: `_bmad-output/project-context.md` lines 351-367
- Viper configuration rules: lines 156-160
- Logging rules (zerolog): lines 149-154

**External Documentation:**
- [godotenv Documentation](https://github.com/joho/godotenv)
- [The Twelve-Factor App: Config](https://12factor.net/config)
- [OWASP Secret Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- .env.example (secrets template)
- .gitignore (updated with .env exclusion)
- internal/config/secrets.go (LoadSecrets, ValidateSecrets, MaskSecret)
- internal/config/secrets_test.go (comprehensive unit tests)
- cmd/bot/main.go (updated with godotenv + SIGHUP handling)
- cmd/botctl/main.go (updated with godotenv)
- pkg/logger/logger.go (zerolog secret masking hook)
- scripts/generate-env.sh (helper script)
- README.md (updated with secrets setup instructions)
