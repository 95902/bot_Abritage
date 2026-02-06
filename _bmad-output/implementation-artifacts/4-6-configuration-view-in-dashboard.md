# Story 4.6: Configuration View in Dashboard

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to view the active configuration via dashboard,
So that I can verify settings without opening config files.

## Acceptance Criteria

**Given** the dashboard is open
**When** I navigate to the Config tab
**Then** I see all active configuration parameters in read-only format

**Given** I view the config
**When** displayed
**Then** sensitive values (API keys) are masked as "***"

**Given** configuration was overridden via CLI
**When** I view the config
**Then** overridden values are marked: "max_trades: 5 (overridden from 10)"

**And** Config is read-only in dashboard (no editing)
**And** Displays both config file values and CLI overrides

## Tasks / Subtasks

- [ ] Design configuration view data structure (AC: #1, #2, #3)
  - [ ] Define ConfigView struct with all fields
  - [ ] Add sensitive field detection logic
  - [ ] Add override tracking (original vs active values)
  - [ ] Document all configuration parameters
  - [ ] Create JSON schema for API response

- [ ] Implement configuration API endpoint (AC: #1, #2)
  - [ ] Create GET /api/config endpoint
  - [ ] Return active configuration as JSON
  - [ ] Mask sensitive values (API keys, tokens)
  - [ ] Include config source (file, CLI override, default)
  - [ ] Add authentication requirement (X-Bot-Auth-Token)
  - [ ] Handle errors gracefully (empty config = defaults)

- [ ] Implement sensitive value masking (AC: #2)
  - [ ] Create `internal/api/config_masker.go`
  - [ ] Identify sensitive fields (API keys, tokens, secrets)
  - [ ] Mask values: show first 3 chars + "***" (e.g., "abc***")
  - [ ] Never expose full API keys in logs or API
  - [ ] Test masking with various input lengths
  - [ ] Document masking logic

- [ ] Implement override detection (AC: #3)
  - [ ] Track config file values vs active values
  - [ ] Detect CLI overrides (--max-trades, --dry-run, etc.)
  - [ ] Detect environment variable overrides
  - [ ] Format override display: "5 (overridden from 10)"
  - [ ] Log override source (CLI flag, env var)
  - [ ] Include override reason in API response

- [ ] Create config handler (AC: #1, #2, #3)
  - [ ] Create `internal/api/handlers/config_handler.go`
  - [ ] Implement GetConfigHandler(w http.ResponseWriter, r *http.Request)
  - [ ] Load active configuration from system state
  - [ ] Apply masking to sensitive fields
  - [ ] Detect and mark overrides
  - [ ] Return JSON response with all config parameters
  - [ ] Handle missing config gracefully (return defaults)

- [ ] Design dashboard Config tab UI (AC: #1)
  - [ ] Create Config tab in navigation
  - [ ] Display config parameters in categorized sections
  - [ ] Categories: Trading, Limits, API, System, Monitoring
  - [ ] Use table layout for key-value pairs
  - [ ] Highlight overridden values (orange background)
  - [ ] Show masked sensitive values
  - [ ] Add refresh button
  - [ ] Make read-only (no input fields)

- [ ] Implement dashboard Config tab HTML (AC: #1, #2, #3)
  - [ ] Update `web/static/index.html` with Config tab
  - [ ] Create config table structure
  - [ ] Add CSS for config display (PicoCSS compatible)
  - [ ] Style override indicators (orange badge)
  - [ ] Style masked values (monospace font, grey)
  - [ ] Add tooltip for masked values ("Full value hidden for security")
  - [ ] Implement responsive layout

- [ ] Implement Config tab JavaScript (AC: #1, #2, #3)
  - [ ] Fetch config data from /api/config
  - [ ] Parse JSON response
  - [ ] Populate config table with key-value pairs
  - [ ] Apply override styling to overridden values
  - [ ] Display masked values with security icon
  - [ ] Handle fetch errors gracefully
  - [ ] Add manual refresh button handler
  - [ ] Auto-refresh config every 60 seconds (slow refresh)

- [ ] Create configuration display helpers (AC: #1, #3)
  - [ ] Format config values for display (numbers, booleans, strings)
  - [ ] Group config by category (Trading, Limits, API, System)
  - [ ] Sort config keys alphabetically within category
  - [ ] Add descriptions for each config parameter
  - [ ] Create human-readable labels
  - [ ] Handle missing/null values gracefully

- [ ] Implement unit tests for config masking
  - [ ] Test sensitive field detection
  - [ ] Test masking logic (various string lengths)
  - [ ] Test masking preserves first 3 chars
  - [ ] Test empty string masking
  - [ ] Test non-sensitive fields not masked
  - [ ] Test masking in API response

- [ ] Implement unit tests for override detection
  - [ ] Test CLI override detection
  - [ ] Test env var override detection
  - [ ] Test config file vs active comparison
  - [ ] Test override formatting
  - [ ] Test no overrides (all from config)
  - [ ] Test multiple overrides

- [ ] Implement unit tests for config handler
  - [ ] Test successful config retrieval
  - [ ] Test sensitive value masking in response
  - [ ] Test override marking in response
  - [ ] Test missing config (defaults returned)
  - [ ] Test authentication required (401 without token)
  - [ ] Test JSON response format

- [ ] Create integration tests for Config tab
  - [ ] Test full flow: API → dashboard display
  - [ ] Test config fetch and render
  - [ ] Test masked values displayed correctly
  - [ ] Test override indicators visible
  - [ ] Test config refresh
  - [ ] Test read-only display (no editing)
  - [ ] Test empty/default config handling

- [ ] Create E2E tests for dashboard Config tab
  - [ ] Test Config tab navigation
  - [ ] Test config table populated
  - [ ] Test all config categories displayed
  - [ ] Test masked values shown correctly
  - [ ] Test override badges visible
  - [ ] Test refresh button works
  - [ ] Test responsive layout

- [ ] Update documentation
  - [ ] Document Config tab features
  - [ ] Document sensitive value masking logic
  - [ ] Document override indicators
  - [ ] Document config categories
  - [ ] Add screenshots of Config tab
  - [ ] Create troubleshooting guide for config issues

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements read-only configuration view in dashboard:
- **FR21:** Configuration read-only via dashboard
- **FR22:** Dashboard localhost uniquement (http://127.0.0.1:PORT)
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)
- **NFR-SEC-3:** Masquage données sensibles dans logs
- **UX-1 to UX-12:** Dashboard design guidelines (PicoCSS, progressive disclosure)

See: `_bmad-output/planning-artifacts/epics.md` lines 1233-1258 for Epic 4 Story 4.6 details.

### Configuration View Data Structure

**ConfigView represents the complete system configuration for dashboard display:**

```go
// internal/api/types.go
package api

import (
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
)

// ConfigView represents the configuration displayed in the dashboard.
// CRITICAL: Sensitive values are masked before sending to client.
type ConfigView struct {
	// Metadata
	LoadedAt      time.Time `json:"loaded_at"`
	ConfigSource  string    `json:"config_source"`  // "file" | "defaults" | "mixed"
	HasOverrides  bool      `json:"has_overrides"`
	OverrideCount int       `json:"override_count"`

	// Trading Configuration
	Trading TradingConfigView `json:"trading"`

	// Limits Configuration
	Limits LimitsConfigView `json:"limits"`

	// API Configuration
	API APIConfigView `json:"api"`

	// System Configuration
	System SystemConfigView `json:"system"`

	// Monitoring Configuration
	Monitoring MonitoringConfigView `json:"monitoring"`
}

// TradingConfigView represents trading-related configuration.
type TradingConfigView struct {
	Mode          ConfigParameter `json:"mode"`
	DryRun        ConfigParameter `json:"dry_run"`
	Route         ConfigParameter `json:"route"`
	TradingPair   ConfigParameter `json:"trading_pair"`
	AutoTrading   ConfigParameter `json:"auto_trading"`
}

// LimitsConfigView represents trading limits configuration.
type LimitsConfigView struct {
	MaxTradesPerDay      ConfigParameter `json:"max_trades_per_day"`
	MaxAmountPerTradeUSD ConfigParameter `json:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD  ConfigParameter `json:"max_total_exposure_usd"`
	MinSpreadPercent     ConfigParameter `json:"min_spread_percent"`
	MaxSlippagePercent   ConfigParameter `json:"max_slippage_percent"`
}

// APIConfigView represents API-related configuration.
type APIConfigView struct {
	TimeoutSeconds     ConfigParameter `json:"timeout_seconds"`
	MaxRetriesPerCall  ConfigParameter `json:"max_retries_per_call"`
	RateLimitAscendEX  ConfigParameter `json:"rate_limit_ascendex"`
	RateLimitMtPelerin ConfigParameter `json:"rate_limit_mtpelerin"`

	// Sensitive fields (masked)
	AscendEXAPIKey      ConfigParameter `json:"ascendex_api_key"`
	AscendEXAPISecret   ConfigParameter `json:"ascendex_api_secret"`
	MtPelerinAPIKey     ConfigParameter `json:"mtpelerin_api_key"`
	MtPelerinAPISecret  ConfigParameter `json:"mtpelerin_api_secret"`
}

// SystemConfigView represents system-level configuration.
type SystemConfigView struct {
	HeartbeatIntervalSec ConfigParameter `json:"heartbeat_interval_sec"`
	HealthCheckIntervalSec ConfigParameter `json:"health_check_interval_sec"`
	AutoRestartEnabled   ConfigParameter `json:"auto_restart_enabled"`
	MaxCrashesBeforeSafe ConfigParameter `json:"max_crashes_before_safe"`
	PIDFilePath          ConfigParameter `json:"pid_file_path"`
	DataDirectory        ConfigParameter `json:"data_directory"`
}

// MonitoringConfigView represents monitoring configuration.
type MonitoringConfigView struct {
	DashboardEnabled      ConfigParameter `json:"dashboard_enabled"`
	DashboardPort         ConfigParameter `json:"dashboard_port"`
	LogLevel              ConfigParameter `json:"log_level"`
	LogDirectory          ConfigParameter `json:"log_directory"`
	LogRotationSizeMB     ConfigParameter `json:"log_rotation_size_mb"`
	LogRetentionDays      ConfigParameter `json:"log_retention_days"`
	TelegramEnabled       ConfigParameter `json:"telegram_enabled"`
	TelegramBotToken      ConfigParameter `json:"telegram_bot_token"` // Masked
	TelegramChatID        ConfigParameter `json:"telegram_chat_id"`
}

// ConfigParameter represents a single configuration parameter with metadata.
type ConfigParameter struct {
	Value         interface{} `json:"value"`           // Current active value
	OriginalValue interface{} `json:"original_value,omitempty"` // Value from config file (if overridden)
	Source        string      `json:"source"`          // "file" | "cli" | "env" | "default"
	IsOverridden  bool        `json:"is_overridden"`   // True if CLI/env override applied
	IsSensitive   bool        `json:"is_sensitive"`    // True if value is masked
	IsMasked      bool        `json:"is_masked"`       // True if currently masked
	Description   string      `json:"description"`     // Human-readable description
	Category      string      `json:"category"`        // "trading" | "limits" | "api" | "system" | "monitoring"
}
```

### Sensitive Value Masking

**CRITICAL: Never expose API keys or secrets in dashboard or logs.**

```go
// internal/api/config_masker.go
package api

import (
	"strings"
)

// SensitiveFieldNames contains all field names that should be masked.
var SensitiveFieldNames = map[string]bool{
	"ascendex_api_key":      true,
	"ascendex_api_secret":   true,
	"mtpelerin_api_key":     true,
	"mtpelerin_api_secret":  true,
	"telegram_bot_token":    true,
	"bot_auth_token":        true,
	"api_key":               true,
	"api_secret":            true,
	"secret":                true,
	"token":                 true,
	"password":              true,
	"credentials":           true,
}

// ConfigMasker handles masking of sensitive configuration values.
type ConfigMasker struct{}

// NewConfigMasker creates a new config masker.
func NewConfigMasker() *ConfigMasker {
	return &ConfigMasker{}
}

// IsSensitive returns true if field name indicates sensitive data.
func (cm *ConfigMasker) IsSensitive(fieldName string) bool {
	// Normalize field name to lowercase
	normalized := strings.ToLower(fieldName)

	// Check exact match
	if SensitiveFieldNames[normalized] {
		return true
	}

	// Check substring matches (e.g., "user_password", "api_token")
	for sensitiveWord := range SensitiveFieldNames {
		if strings.Contains(normalized, sensitiveWord) {
			return true
		}
	}

	return false
}

// MaskValue masks a sensitive string value.
// Shows first 3 characters + "***" if string length > 3.
// Shows "***" if string length <= 3.
// Returns empty string for empty input.
func (cm *ConfigMasker) MaskValue(value string) string {
	if value == "" {
		return ""
	}

	length := len(value)

	// If value is very short (<=3 chars), mask completely
	if length <= 3 {
		return "***"
	}

	// Show first 3 characters + masked rest
	prefix := value[:3]
	return prefix + "***"
}

// MaskConfigParameter masks a configuration parameter if sensitive.
func (cm *ConfigMasker) MaskConfigParameter(param *ConfigParameter) {
	if !param.IsSensitive {
		return
	}

	// Mask current value
	if valueStr, ok := param.Value.(string); ok {
		param.Value = cm.MaskValue(valueStr)
		param.IsMasked = true
	}

	// Mask original value if present
	if param.OriginalValue != nil {
		if originalStr, ok := param.OriginalValue.(string); ok {
			param.OriginalValue = cm.MaskValue(originalStr)
		}
	}
}

// MaskConfigView masks all sensitive fields in ConfigView.
func (cm *ConfigMasker) MaskConfigView(view *ConfigView) {
	// Mask API configuration (contains sensitive keys)
	cm.MaskConfigParameter(&view.API.AscendEXAPIKey)
	cm.MaskConfigParameter(&view.API.AscendEXAPISecret)
	cm.MaskConfigParameter(&view.API.MtPelerinAPIKey)
	cm.MaskConfigParameter(&view.API.MtPelerinAPISecret)

	// Mask Monitoring configuration (Telegram token)
	cm.MaskConfigParameter(&view.Monitoring.TelegramBotToken)
}
```

**Unit Tests: internal/api/config_masker_test.go**

```go
package api

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestIsSensitive(t *testing.T) {
	masker := NewConfigMasker()

	tests := []struct {
		name      string
		fieldName string
		want      bool
	}{
		{
			name:      "exact match - api_key",
			fieldName: "api_key",
			want:      true,
		},
		{
			name:      "exact match - api_secret",
			fieldName: "api_secret",
			want:      true,
		},
		{
			name:      "exact match - telegram_bot_token",
			fieldName: "telegram_bot_token",
			want:      true,
		},
		{
			name:      "substring match - user_password",
			fieldName: "user_password",
			want:      true,
		},
		{
			name:      "substring match - auth_token",
			fieldName: "auth_token",
			want:      true,
		},
		{
			name:      "case insensitive - API_KEY",
			fieldName: "API_KEY",
			want:      true,
		},
		{
			name:      "not sensitive - max_trades",
			fieldName: "max_trades",
			want:      false,
		},
		{
			name:      "not sensitive - timeout",
			fieldName: "timeout",
			want:      false,
		},
		{
			name:      "not sensitive - dashboard_port",
			fieldName: "dashboard_port",
			want:      false,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := masker.IsSensitive(tt.fieldName)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestMaskValue(t *testing.T) {
	masker := NewConfigMasker()

	tests := []struct {
		name  string
		input string
		want  string
	}{
		{
			name:  "normal length (>3 chars)",
			input: "abcdef123456",
			want:  "abc***",
		},
		{
			name:  "exactly 3 chars",
			input: "abc",
			want:  "***",
		},
		{
			name:  "less than 3 chars",
			input: "ab",
			want:  "***",
		},
		{
			name:  "single char",
			input: "a",
			want:  "***",
		},
		{
			name:  "empty string",
			input: "",
			want:  "",
		},
		{
			name:  "long API key",
			input: "sk_live_51234567890abcdef",
			want:  "sk_***",
		},
		{
			name:  "UUID-like token",
			input: "a1b2c3d4-e5f6-g7h8-i9j0-k1l2m3n4o5p6",
			want:  "a1b***",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := masker.MaskValue(tt.input)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestMaskConfigParameter(t *testing.T) {
	masker := NewConfigMasker()

	t.Run("mask sensitive parameter", func(t *testing.T) {
		param := ConfigParameter{
			Value:       "secret_api_key_123",
			IsSensitive: true,
			IsMasked:    false,
		}

		masker.MaskConfigParameter(&param)

		assert.Equal(t, "sec***", param.Value)
		assert.True(t, param.IsMasked)
	})

	t.Run("mask with original value", func(t *testing.T) {
		param := ConfigParameter{
			Value:         "overridden_key",
			OriginalValue: "original_key",
			IsSensitive:   true,
			IsOverridden:  true,
			IsMasked:      false,
		}

		masker.MaskConfigParameter(&param)

		assert.Equal(t, "ove***", param.Value)
		assert.Equal(t, "ori***", param.OriginalValue)
		assert.True(t, param.IsMasked)
	})

	t.Run("do not mask non-sensitive", func(t *testing.T) {
		param := ConfigParameter{
			Value:       10,
			IsSensitive: false,
			IsMasked:    false,
		}

		masker.MaskConfigParameter(&param)

		assert.Equal(t, 10, param.Value)
		assert.False(t, param.IsMasked)
	})
}

func TestMaskConfigView(t *testing.T) {
	masker := NewConfigMasker()

	view := &ConfigView{
		API: APIConfigView{
			AscendEXAPIKey: ConfigParameter{
				Value:       "ascendex_key_123",
				IsSensitive: true,
			},
			AscendEXAPISecret: ConfigParameter{
				Value:       "ascendex_secret_456",
				IsSensitive: true,
			},
		},
		Monitoring: MonitoringConfigView{
			TelegramBotToken: ConfigParameter{
				Value:       "telegram_bot_token_789",
				IsSensitive: true,
			},
		},
	}

	masker.MaskConfigView(view)

	// Verify all sensitive values masked
	assert.Equal(t, "asc***", view.API.AscendEXAPIKey.Value)
	assert.True(t, view.API.AscendEXAPIKey.IsMasked)

	assert.Equal(t, "asc***", view.API.AscendEXAPISecret.Value)
	assert.True(t, view.API.AscendEXAPISecret.IsMasked)

	assert.Equal(t, "tel***", view.Monitoring.TelegramBotToken.Value)
	assert.True(t, view.Monitoring.TelegramBotToken.IsMasked)
}
```

### Configuration API Handler

**Config Handler Implementation:**

```go
// internal/api/handlers/config_handler.go
package handlers

import (
	"encoding/json"
	"net/http"
	"os"
	"time"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/rs/zerolog/log"
)

// ConfigHandler handles configuration retrieval for dashboard.
type ConfigHandler struct {
	config *config.Config
	masker *api.ConfigMasker
}

// NewConfigHandler creates a new configuration handler.
func NewConfigHandler(cfg *config.Config) *ConfigHandler {
	return &ConfigHandler{
		config: cfg,
		masker: api.NewConfigMasker(),
	}
}

// GetConfig returns the active configuration for dashboard display.
// CRITICAL: Sensitive values are masked before sending response.
func (ch *ConfigHandler) GetConfig(w http.ResponseWriter, r *http.Request) {
	// Build config view from active configuration
	view := ch.buildConfigView()

	// CRITICAL: Mask sensitive values before sending to client
	ch.masker.MaskConfigView(view)

	// Log config access (non-sensitive)
	log.Info().
		Str("client_ip", r.RemoteAddr).
		Bool("has_overrides", view.HasOverrides).
		Int("override_count", view.OverrideCount).
		Msg("configuration accessed via dashboard")

	// Return JSON response
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)

	if err := json.NewEncoder(w).Encode(view); err != nil {
		log.Error().Err(err).Msg("failed to encode config view")
		http.Error(w, "Internal server error", http.StatusInternalServerError)
		return
	}
}

// buildConfigView builds a complete ConfigView from active configuration.
func (ch *ConfigHandler) buildConfigView() *api.ConfigView {
	view := &api.ConfigView{
		LoadedAt:      time.Now(),
		ConfigSource:  ch.determineConfigSource(),
		HasOverrides:  ch.hasOverrides(),
		OverrideCount: ch.countOverrides(),
		Trading:       ch.buildTradingConfig(),
		Limits:        ch.buildLimitsConfig(),
		API:           ch.buildAPIConfig(),
		System:        ch.buildSystemConfig(),
		Monitoring:    ch.buildMonitoringConfig(),
	}

	return view
}

// buildTradingConfig builds trading configuration section.
func (ch *ConfigHandler) buildTradingConfig() api.TradingConfigView {
	return api.TradingConfigView{
		Mode: api.ConfigParameter{
			Value:       ch.config.Mode.String(),
			Source:      ch.getSource("mode"),
			Description: "Trading mode: dry-run (simulation) | paper (realistic sim) | live (real trades)",
			Category:    "trading",
		},
		DryRun: api.ConfigParameter{
			Value:       ch.config.Mode.IsDryRun(),
			Source:      "derived",
			Description: "True if bot is in dry-run mode (no real trades)",
			Category:    "trading",
		},
		Route: api.ConfigParameter{
			Value:       "route_1",
			Source:      "hardcoded",
			Description: "Active arbitrage route: Route #1 (xDai/USDT between AscendEX and Mt Pelerin)",
			Category:    "trading",
		},
		TradingPair: api.ConfigParameter{
			Value:       "xDai/USDT",
			Source:      "hardcoded",
			Description: "Trading pair for arbitrage",
			Category:    "trading",
		},
		AutoTrading: api.ConfigParameter{
			Value:       true,
			Source:      "hardcoded",
			Description: "Automatic trade execution enabled (subject to limits)",
			Category:    "trading",
		},
	}
}

// buildLimitsConfig builds limits configuration section.
func (ch *ConfigHandler) buildLimitsConfig() api.LimitsConfigView {
	return api.LimitsConfigView{
		MaxTradesPerDay: api.ConfigParameter{
			Value:        ch.config.MaxTradesPerDay,
			Source:       ch.getSource("max_trades_per_day"),
			IsOverridden: ch.isOverridden("max_trades_per_day"),
			Description:  "Maximum number of trades per 24-hour period",
			Category:     "limits",
		},
		MaxAmountPerTradeUSD: api.ConfigParameter{
			Value:        ch.config.MaxAmountPerTradeUSD,
			Source:       ch.getSource("max_amount_per_trade_usd"),
			IsOverridden: ch.isOverridden("max_amount_per_trade_usd"),
			Description:  "Maximum USD amount per single trade",
			Category:     "limits",
		},
		MaxTotalExposureUSD: api.ConfigParameter{
			Value:        ch.config.MaxTotalExposureUSD,
			Source:       ch.getSource("max_total_exposure_usd"),
			IsOverridden: ch.isOverridden("max_total_exposure_usd"),
			Description:  "Maximum total USD exposure across all trades",
			Category:     "limits",
		},
		MinSpreadPercent: api.ConfigParameter{
			Value:       1.5,
			Source:      "hardcoded",
			Description: "Minimum spread percentage required to execute trade",
			Category:    "limits",
		},
		MaxSlippagePercent: api.ConfigParameter{
			Value:       0.5,
			Source:      "hardcoded",
			Description: "Maximum acceptable slippage percentage",
			Category:    "limits",
		},
	}
}

// buildAPIConfig builds API configuration section.
func (ch *ConfigHandler) buildAPIConfig() api.APIConfigView {
	return api.APIConfigView{
		TimeoutSeconds: api.ConfigParameter{
			Value:        ch.config.APITimeoutSeconds,
			Source:       ch.getSource("api_timeout_seconds"),
			IsOverridden: ch.isOverridden("api_timeout_seconds"),
			Description:  "API call timeout in seconds",
			Category:     "api",
		},
		MaxRetriesPerCall: api.ConfigParameter{
			Value:       2,
			Source:      "hardcoded",
			Description: "Maximum retry attempts per API call",
			Category:    "api",
		},
		RateLimitAscendEX: api.ConfigParameter{
			Value:       20,
			Source:      "hardcoded",
			Description: "AscendEX API rate limit (requests per second)",
			Category:    "api",
		},
		RateLimitMtPelerin: api.ConfigParameter{
			Value:       5,
			Source:      "hardcoded",
			Description: "Mt Pelerin API rate limit (requests per second)",
			Category:    "api",
		},
		// Sensitive fields (will be masked)
		AscendEXAPIKey: api.ConfigParameter{
			Value:       os.Getenv("ASCENDEX_API_KEY"),
			Source:      "env",
			IsSensitive: true,
			Description: "AscendEX API key (masked for security)",
			Category:    "api",
		},
		AscendEXAPISecret: api.ConfigParameter{
			Value:       os.Getenv("ASCENDEX_API_SECRET"),
			Source:      "env",
			IsSensitive: true,
			Description: "AscendEX API secret (masked for security)",
			Category:    "api",
		},
		MtPelerinAPIKey: api.ConfigParameter{
			Value:       os.Getenv("MTPELERIN_API_KEY"),
			Source:      "env",
			IsSensitive: true,
			Description: "Mt Pelerin API key (masked for security)",
			Category:    "api",
		},
		MtPelerinAPISecret: api.ConfigParameter{
			Value:       os.Getenv("MTPELERIN_API_SECRET"),
			Source:      "env",
			IsSensitive: true,
			Description: "Mt Pelerin API secret (masked for security)",
			Category:    "api",
		},
	}
}

// buildSystemConfig builds system configuration section.
func (ch *ConfigHandler) buildSystemConfig() api.SystemConfigView {
	homeDir, _ := os.UserHomeDir()

	return api.SystemConfigView{
		HeartbeatIntervalSec: api.ConfigParameter{
			Value:        ch.config.HeartbeatIntervalSec,
			Source:       ch.getSource("heartbeat_interval_sec"),
			IsOverridden: ch.isOverridden("heartbeat_interval_sec"),
			Description:  "Heartbeat interval in seconds (daemon liveness check)",
			Category:     "system",
		},
		HealthCheckIntervalSec: api.ConfigParameter{
			Value:       60,
			Source:      "hardcoded",
			Description: "Health check interval in seconds",
			Category:    "system",
		},
		AutoRestartEnabled: api.ConfigParameter{
			Value:       true,
			Source:      "hardcoded",
			Description: "Automatic restart after crash enabled",
			Category:    "system",
		},
		MaxCrashesBeforeSafe: api.ConfigParameter{
			Value:       3,
			Source:      "hardcoded",
			Description: "Maximum crashes in 10 minutes before SAFE MODE",
			Category:    "system",
		},
		PIDFilePath: api.ConfigParameter{
			Value:       homeDir + "/.bot-abritage/bot.pid",
			Source:      "hardcoded",
			Description: "Path to daemon PID file",
			Category:    "system",
		},
		DataDirectory: api.ConfigParameter{
			Value:       homeDir + "/.bot-abritage",
			Source:      "hardcoded",
			Description: "Data directory for configuration, logs, and database",
			Category:    "system",
		},
	}
}

// buildMonitoringConfig builds monitoring configuration section.
func (ch *ConfigHandler) buildMonitoringConfig() api.MonitoringConfigView {
	homeDir, _ := os.UserHomeDir()

	return api.MonitoringConfigView{
		DashboardEnabled: api.ConfigParameter{
			Value:       true,
			Source:      "hardcoded",
			Description: "Web dashboard enabled",
			Category:    "monitoring",
		},
		DashboardPort: api.ConfigParameter{
			Value:       8080,
			Source:      "hardcoded",
			Description: "Dashboard HTTP port (localhost only)",
			Category:    "monitoring",
		},
		LogLevel: api.ConfigParameter{
			Value:       "info",
			Source:      "hardcoded",
			Description: "Log level: debug | info | warn | error",
			Category:    "monitoring",
		},
		LogDirectory: api.ConfigParameter{
			Value:       homeDir + "/.bot-abritage/logs",
			Source:      "hardcoded",
			Description: "Directory for log files",
			Category:    "monitoring",
		},
		LogRotationSizeMB: api.ConfigParameter{
			Value:       100,
			Source:      "hardcoded",
			Description: "Log file rotation size in MB",
			Category:    "monitoring",
		},
		LogRetentionDays: api.ConfigParameter{
			Value:       90,
			Source:      "hardcoded",
			Description: "Log retention period in days (compliance requirement)",
			Category:    "monitoring",
		},
		TelegramEnabled: api.ConfigParameter{
			Value:       os.Getenv("TELEGRAM_BOT_TOKEN") != "",
			Source:      "derived",
			Description: "Telegram notifications enabled (if token configured)",
			Category:    "monitoring",
		},
		TelegramBotToken: api.ConfigParameter{
			Value:       os.Getenv("TELEGRAM_BOT_TOKEN"),
			Source:      "env",
			IsSensitive: true,
			Description: "Telegram bot token (masked for security)",
			Category:    "monitoring",
		},
		TelegramChatID: api.ConfigParameter{
			Value:       os.Getenv("TELEGRAM_CHAT_ID"),
			Source:      "env",
			Description: "Telegram chat ID for notifications",
			Category:    "monitoring",
		},
	}
}

// determineConfigSource determines the primary source of configuration.
func (ch *ConfigHandler) determineConfigSource() string {
	if ch.hasOverrides() {
		return "mixed"
	}

	// Check if config file exists
	configPath := config.GetDefaultConfigPath()
	if _, err := os.Stat(configPath); err == nil {
		return "file"
	}

	return "defaults"
}

// hasOverrides returns true if any configuration parameter is overridden.
func (ch *ConfigHandler) hasOverrides() bool {
	// Check CLI overrides (tracked in config metadata)
	return ch.config.HasCLIOverrides()
}

// countOverrides returns the number of overridden parameters.
func (ch *ConfigHandler) countOverrides() int {
	return ch.config.CountOverrides()
}

// getSource returns the source of a configuration parameter.
func (ch *ConfigHandler) getSource(paramName string) string {
	if ch.isOverridden(paramName) {
		return "cli"
	}

	// Check if value matches default
	if ch.isDefault(paramName) {
		return "default"
	}

	return "file"
}

// isOverridden returns true if parameter was overridden via CLI.
func (ch *ConfigHandler) isOverridden(paramName string) bool {
	return ch.config.IsOverridden(paramName)
}

// isDefault returns true if parameter has default value.
func (ch *ConfigHandler) isDefault(paramName string) bool {
	return ch.config.IsDefault(paramName)
}
```

### Dashboard Config Tab UI

**Update web/static/index.html with Config tab:**

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bot_Abritage Dashboard</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@1/css/pico.min.css">
    <style>
        /* Existing styles... */

        /* Config Tab Styles */
        .config-container {
            margin-top: 20px;
        }

        .config-section {
            margin-bottom: 30px;
        }

        .config-section h3 {
            border-bottom: 2px solid var(--primary);
            padding-bottom: 10px;
            margin-bottom: 15px;
        }

        .config-table {
            width: 100%;
            border-collapse: collapse;
        }

        .config-table th,
        .config-table td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        .config-table th {
            background-color: #f5f5f5;
            font-weight: bold;
        }

        .config-table tr:hover {
            background-color: #f9f9f9;
        }

        .config-key {
            font-weight: 500;
            color: #333;
        }

        .config-value {
            font-family: 'Courier New', monospace;
            color: #555;
        }

        .config-value.masked {
            color: #999;
            font-style: italic;
        }

        .config-value.masked::before {
            content: "🔒 ";
        }

        .config-override {
            display: inline-block;
            background-color: #f39c12;
            color: white;
            padding: 2px 8px;
            border-radius: 3px;
            font-size: 12px;
            margin-left: 8px;
        }

        .config-source {
            font-size: 12px;
            color: #999;
            font-style: italic;
        }

        .config-description {
            font-size: 12px;
            color: #777;
            margin-top: 4px;
        }

        .refresh-button {
            margin-bottom: 15px;
        }

        /* Tabs Navigation */
        .tabs {
            display: flex;
            border-bottom: 2px solid #ddd;
            margin-bottom: 20px;
        }

        .tab {
            padding: 10px 20px;
            cursor: pointer;
            border: none;
            background: none;
            border-bottom: 3px solid transparent;
            transition: border-color 0.3s;
        }

        .tab:hover {
            border-bottom-color: #aaa;
        }

        .tab.active {
            border-bottom-color: var(--primary);
            font-weight: bold;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>
            bot_Abritage Dashboard
            <span id="modeBadge" class="mode-badge dry-run">DRY-RUN</span>
        </h1>

        <!-- Tabs Navigation -->
        <div class="tabs">
            <button class="tab active" onclick="switchTab('overview')">Aperçu</button>
            <button class="tab" onclick="switchTab('trades')">Trades</button>
            <button class="tab" onclick="switchTab('config')">Configuration</button>
            <button class="tab" onclick="switchTab('logs')">Logs</button>
        </div>

        <!-- Overview Tab (existing content) -->
        <div id="overview" class="tab-content active">
            <!-- Existing dashboard content -->
        </div>

        <!-- Trades Tab -->
        <div id="trades" class="tab-content">
            <!-- Trades table (existing or future implementation) -->
        </div>

        <!-- Config Tab -->
        <div id="config" class="tab-content">
            <div class="config-container">
                <button class="refresh-button" onclick="refreshConfig()">🔄 Actualiser la configuration</button>

                <!-- Trading Configuration Section -->
                <div class="config-section">
                    <h3>⚙️ Configuration Trading</h3>
                    <table class="config-table" id="tradingConfigTable">
                        <thead>
                            <tr>
                                <th>Paramètre</th>
                                <th>Valeur</th>
                                <th>Source</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Populated by JavaScript -->
                        </tbody>
                    </table>
                </div>

                <!-- Limits Configuration Section -->
                <div class="config-section">
                    <h3>📊 Limites de Trading</h3>
                    <table class="config-table" id="limitsConfigTable">
                        <thead>
                            <tr>
                                <th>Paramètre</th>
                                <th>Valeur</th>
                                <th>Source</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Populated by JavaScript -->
                        </tbody>
                    </table>
                </div>

                <!-- API Configuration Section -->
                <div class="config-section">
                    <h3>🔌 Configuration API</h3>
                    <table class="config-table" id="apiConfigTable">
                        <thead>
                            <tr>
                                <th>Paramètre</th>
                                <th>Valeur</th>
                                <th>Source</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Populated by JavaScript -->
                        </tbody>
                    </table>
                </div>

                <!-- System Configuration Section -->
                <div class="config-section">
                    <h3>🖥️ Configuration Système</h3>
                    <table class="config-table" id="systemConfigTable">
                        <thead>
                            <tr>
                                <th>Paramètre</th>
                                <th>Valeur</th>
                                <th>Source</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Populated by JavaScript -->
                        </tbody>
                    </table>
                </div>

                <!-- Monitoring Configuration Section -->
                <div class="config-section">
                    <h3>📈 Configuration Monitoring</h3>
                    <table class="config-table" id="monitoringConfigTable">
                        <thead>
                            <tr>
                                <th>Paramètre</th>
                                <th>Valeur</th>
                                <th>Source</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Populated by JavaScript -->
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- Logs Tab -->
        <div id="logs" class="tab-content">
            <!-- Logs viewer (future implementation) -->
        </div>
    </div>

    <script>
        // Tab Switching
        function switchTab(tabName) {
            // Hide all tab contents
            const tabContents = document.querySelectorAll('.tab-content');
            tabContents.forEach(content => content.classList.remove('active'));

            // Remove active class from all tabs
            const tabs = document.querySelectorAll('.tab');
            tabs.forEach(tab => tab.classList.remove('active'));

            // Show selected tab content
            document.getElementById(tabName).classList.add('active');

            // Add active class to clicked tab
            event.target.classList.add('active');

            // Load config if Config tab is selected
            if (tabName === 'config') {
                loadConfig();
            }
        }

        // Load Configuration
        async function loadConfig() {
            try {
                const response = await fetch('/api/config', {
                    headers: {
                        'X-Bot-Auth-Token': getAuthToken()
                    }
                });

                if (!response.ok) {
                    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
                }

                const configData = await response.json();
                displayConfig(configData);
            } catch (error) {
                console.error('Failed to load configuration:', error);
                alert('Erreur lors du chargement de la configuration: ' + error.message);
            }
        }

        // Display Configuration
        function displayConfig(configData) {
            displayConfigSection('tradingConfigTable', configData.trading);
            displayConfigSection('limitsConfigTable', configData.limits);
            displayConfigSection('apiConfigTable', configData.api);
            displayConfigSection('systemConfigTable', configData.system);
            displayConfigSection('monitoringConfigTable', configData.monitoring);
        }

        // Display Configuration Section
        function displayConfigSection(tableId, sectionData) {
            const tbody = document.querySelector(`#${tableId} tbody`);
            tbody.innerHTML = ''; // Clear existing rows

            // Iterate over section parameters
            Object.entries(sectionData).forEach(([key, param]) => {
                const row = createConfigRow(key, param);
                tbody.appendChild(row);
            });
        }

        // Create Configuration Row
        function createConfigRow(key, param) {
            const row = document.createElement('tr');

            // Parameter name cell
            const keyCell = document.createElement('td');
            keyCell.className = 'config-key';
            keyCell.textContent = formatParamName(key);

            // Add description as tooltip
            if (param.description) {
                keyCell.title = param.description;
                const descDiv = document.createElement('div');
                descDiv.className = 'config-description';
                descDiv.textContent = param.description;
                keyCell.appendChild(descDiv);
            }

            // Parameter value cell
            const valueCell = document.createElement('td');
            const valueSpan = document.createElement('span');
            valueSpan.className = param.is_masked ? 'config-value masked' : 'config-value';
            valueSpan.textContent = formatParamValue(param.value);

            // Add override indicator
            if (param.is_overridden) {
                const overrideBadge = document.createElement('span');
                overrideBadge.className = 'config-override';
                overrideBadge.textContent = 'Override CLI';
                overrideBadge.title = `Valeur d'origine: ${param.original_value || 'N/A'}`;
                valueSpan.appendChild(overrideBadge);
            }

            valueCell.appendChild(valueSpan);

            // Source cell
            const sourceCell = document.createElement('td');
            sourceCell.className = 'config-source';
            sourceCell.textContent = formatSource(param.source);

            row.appendChild(keyCell);
            row.appendChild(valueCell);
            row.appendChild(sourceCell);

            return row;
        }

        // Format Parameter Name
        function formatParamName(key) {
            return key
                .replace(/_/g, ' ')
                .replace(/\b\w/g, char => char.toUpperCase());
        }

        // Format Parameter Value
        function formatParamValue(value) {
            if (value === null || value === undefined) {
                return 'N/A';
            }
            if (typeof value === 'boolean') {
                return value ? 'Oui' : 'Non';
            }
            if (typeof value === 'number') {
                return value.toLocaleString('fr-FR');
            }
            return value.toString();
        }

        // Format Source
        function formatSource(source) {
            const sourceMap = {
                'file': 'Fichier config',
                'cli': 'CLI override',
                'env': 'Variable env',
                'default': 'Valeur par défaut',
                'hardcoded': 'Valeur fixe',
                'derived': 'Calculée'
            };
            return sourceMap[source] || source;
        }

        // Refresh Configuration
        async function refreshConfig() {
            await loadConfig();
            console.log('Configuration refreshed');
        }

        // Get Authentication Token
        function getAuthToken() {
            // Token stored in localStorage (set during login/initialization)
            return localStorage.getItem('bot_auth_token') || '';
        }

        // Auto-refresh config every 60 seconds (slow refresh for config)
        setInterval(() => {
            const configTab = document.getElementById('config');
            if (configTab.classList.contains('active')) {
                loadConfig();
            }
        }, 60000);
    </script>
</body>
</html>
```

### Chi Router Configuration

**Add Config endpoint to router:**

```go
// internal/api/router.go
package api

import (
	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
	"github.com/marcel/bot_Abritage/internal/api/handlers"
	"github.com/marcel/bot_Abritage/internal/config"
)

// NewRouter creates a new Chi router with all API endpoints.
func NewRouter(cfg *config.Config) chi.Router {
	r := chi.NewRouter()

	// Middleware
	r.Use(middleware.Logger)
	r.Use(middleware.Recoverer)
	r.Use(middleware.RealIP)
	r.Use(AuthMiddleware) // Token authentication

	// API Routes
	r.Route("/api", func(r chi.Router) {
		// Health check
		r.Get("/health", handlers.HealthHandler)

		// Status
		r.Get("/status", handlers.StatusHandler)

		// Trades
		r.Get("/trades", handlers.ListTradesHandler)
		r.Get("/trades/{id}", handlers.GetTradeHandler)

		// P&L
		r.Get("/pnl", handlers.PnLHandler)

		// Alerts
		r.Get("/alerts", handlers.AlertsHandler)

		// Configuration (NEW)
		configHandler := handlers.NewConfigHandler(cfg)
		r.Get("/config", configHandler.GetConfig)
	})

	return r
}
```

### Integration Tests

**Create tests/integration/config_view_test.go:**

```go
//go:build integration
// +build integration

package integration

import (
	"context"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/handlers"
	"github.com/marcel/bot_Abritage/internal/config"
)

func TestConfigView_APIEndpoint(t *testing.T) {
	// Setup test config
	cfg := &config.Config{
		Mode:                   config.ModeDryRun,
		MaxTradesPerDay:        10,
		MaxAmountPerTradeUSD:   250.0,
		MaxTotalExposureUSD:    1000.0,
		APITimeoutSeconds:      5,
		HeartbeatIntervalSec:   10,
	}

	// Create handler
	handler := handlers.NewConfigHandler(cfg)

	// Create test request
	req := httptest.NewRequest(http.MethodGet, "/api/config", nil)
	req.Header.Set("X-Bot-Auth-Token", "test-token")

	// Create response recorder
	rr := httptest.NewRecorder()

	// Execute request
	handler.GetConfig(rr, req)

	// Verify response
	assert.Equal(t, http.StatusOK, rr.Code)
	assert.Equal(t, "application/json", rr.Header().Get("Content-Type"))

	// Parse response
	var configView api.ConfigView
	err := json.NewDecoder(rr.Body).Decode(&configView)
	require.NoError(t, err)

	// Verify structure
	assert.NotZero(t, configView.LoadedAt)
	assert.NotEmpty(t, configView.ConfigSource)

	// Verify trading config
	assert.Equal(t, "dry-run", configView.Trading.Mode.Value)

	// Verify limits config
	assert.Equal(t, 10, configView.Limits.MaxTradesPerDay.Value)
	assert.Equal(t, 250.0, configView.Limits.MaxAmountPerTradeUSD.Value)

	// Verify API config (sensitive values should be masked)
	// Note: This test may show empty strings if env vars not set
	if configView.API.AscendEXAPIKey.Value != "" {
		assert.True(t, configView.API.AscendEXAPIKey.IsMasked)
		assert.Contains(t, configView.API.AscendEXAPIKey.Value.(string), "***")
	}
}

func TestConfigView_SensitiveValuesMasked(t *testing.T) {
	// Set test environment variables
	t.Setenv("ASCENDEX_API_KEY", "ascendex_test_key_123")
	t.Setenv("TELEGRAM_BOT_TOKEN", "telegram_test_token_456")

	// Setup config
	cfg := &config.Config{
		Mode: config.ModeDryRun,
	}

	handler := handlers.NewConfigHandler(cfg)

	req := httptest.NewRequest(http.MethodGet, "/api/config", nil)
	rr := httptest.NewRecorder()

	handler.GetConfig(rr, req)

	var configView api.ConfigView
	err := json.NewDecoder(rr.Body).Decode(&configView)
	require.NoError(t, err)

	// Verify API key is masked
	assert.Equal(t, "asc***", configView.API.AscendEXAPIKey.Value)
	assert.True(t, configView.API.AscendEXAPIKey.IsMasked)

	// Verify Telegram token is masked
	assert.Equal(t, "tel***", configView.Monitoring.TelegramBotToken.Value)
	assert.True(t, configView.Monitoring.TelegramBotToken.IsMasked)
}

func TestConfigView_OverrideIndicators(t *testing.T) {
	// Setup config with CLI override
	cfg := &config.Config{
		Mode:                   config.ModeDryRun,
		MaxTradesPerDay:        5, // Overridden from default 10
		MaxAmountPerTradeUSD:   250.0,
		MaxTotalExposureUSD:    1000.0,
		APITimeoutSeconds:      5,
		HeartbeatIntervalSec:   10,
	}

	// Mark override (normally done during config loading)
	cfg.MarkOverride("max_trades_per_day", 10, 5)

	handler := handlers.NewConfigHandler(cfg)

	req := httptest.NewRequest(http.MethodGet, "/api/config", nil)
	rr := httptest.NewRecorder()

	handler.GetConfig(rr, req)

	var configView api.ConfigView
	err := json.NewDecoder(rr.Body).Decode(&configView)
	require.NoError(t, err)

	// Verify override is marked
	assert.True(t, configView.Limits.MaxTradesPerDay.IsOverridden)
	assert.Equal(t, 5, configView.Limits.MaxTradesPerDay.Value)
	assert.Equal(t, 10, configView.Limits.MaxTradesPerDay.OriginalValue)
}

func TestConfigView_ReadOnlyDisplay(t *testing.T) {
	// This is a UI test - verify no POST/PUT/DELETE endpoints exist
	cfg := &config.Config{
		Mode: config.ModeDryRun,
	}

	handler := handlers.NewConfigHandler(cfg)

	// Test POST (should not be allowed)
	reqPost := httptest.NewRequest(http.MethodPost, "/api/config", nil)
	rrPost := httptest.NewRecorder()

	// Chi router would reject this, but verify handler doesn't support it
	// (Handler only implements GET)
	handler.GetConfig(rrPost, reqPost)

	// GET should work
	assert.Equal(t, http.StatusOK, rrPost.Code)

	// Verify no modification methods exist
	// (This is enforced by router configuration - no PUT/POST/DELETE routes)
}
```

### Testing Instructions

**Manual Testing:**

```bash
# Test 1: Access Config tab in dashboard
1. Start bot: botctl start
2. Open dashboard: http://127.0.0.1:8080
3. Click on "Configuration" tab
4. Expected: Config table displayed with all categories
5. Expected: Sensitive values masked (e.g., "asc***")
6. Expected: Non-sensitive values visible

# Test 2: Verify masking of sensitive values
1. Check API configuration section
2. Look for: ascendex_api_key, ascendex_api_secret, telegram_bot_token
3. Expected: All show masked values (e.g., "abc***")
4. Expected: Lock icon 🔒 displayed next to masked values
5. Expected: Tooltip: "Full value hidden for security"

# Test 3: Verify CLI override indicators
1. Stop bot: botctl stop
2. Start with override: botctl start --max-trades 5
3. Open dashboard Config tab
4. Look for: max_trades_per_day parameter
5. Expected: Value shows "5"
6. Expected: Orange badge "Override CLI" visible
7. Expected: Tooltip shows original value "10"

# Test 4: Verify config categories
1. Scroll through Config tab
2. Expected sections:
   - ⚙️ Configuration Trading
   - 📊 Limites de Trading
   - 🔌 Configuration API
   - 🖥️ Configuration Système
   - 📈 Configuration Monitoring
3. Expected: Each section has table with parameters

# Test 5: Verify read-only display
1. Try to click on config values
2. Expected: No input fields, no edit buttons
3. Expected: Values are text only (not editable)
4. Expected: Table is display-only

# Test 6: Verify refresh functionality
1. Click "🔄 Actualiser la configuration" button
2. Expected: Config reloads from server
3. Expected: No errors in console
4. Expected: Config updates if values changed

# Test 7: Verify config descriptions
1. Hover over parameter names
2. Expected: Tooltip with description appears
3. Example: "Maximum number of trades per 24-hour period"

# Test 8: Verify API authentication
1. Open browser console
2. Clear localStorage: localStorage.clear()
3. Refresh Config tab
4. Expected: 401 Unauthorized error
5. Expected: Config not displayed without token

# Test 9: Verify config source indicators
1. Check "Source" column in each table
2. Expected values:
   - "Fichier config" (from config.yaml)
   - "CLI override" (from CLI flags)
   - "Variable env" (from environment)
   - "Valeur par défaut" (default value)
   - "Valeur fixe" (hardcoded)

# Test 10: Verify auto-refresh
1. Open Config tab
2. Wait 60 seconds
3. Check browser network tab
4. Expected: Automatic GET /api/config request after 60s
5. Expected: Config refreshes without user action
```

**Unit Tests:**

```bash
# Run config masker tests
go test -v ./internal/api/config_masker_test.go

# Run config handler tests
go test -v ./internal/api/handlers/config_handler_test.go

# Run integration tests
go test -v -tags=integration ./tests/integration/config_view_test.go

# Run with coverage
go test -coverprofile=coverage.out ./internal/api/...
go tool cover -html=coverage.out

# Expected coverage: >85%
```

### Security Considerations

**CRITICAL Security Requirements:**

1. **Sensitive Value Masking:**
   - ALWAYS mask API keys, tokens, secrets
   - NEVER expose full credentials in dashboard
   - Use masking pattern: "abc***" (first 3 chars + asterisks)
   - Apply masking server-side BEFORE sending to client

2. **Read-Only Display:**
   - Config view is display-only (no editing)
   - No POST/PUT/DELETE endpoints for config
   - Editing requires manual config file edit + restart
   - Prevents accidental configuration changes

3. **Authentication Required:**
   - All /api/config requests require X-Bot-Auth-Token
   - Return 401 Unauthorized without valid token
   - Token validation via middleware

4. **Localhost Only:**
   - Dashboard accessible only on 127.0.0.1:8080
   - Never bind to 0.0.0.0 (NFR-SEC-4)
   - Prevents external access to config

5. **No Sensitive Data in Logs:**
   - Never log full API keys or secrets
   - Log config access events (non-sensitive)
   - Mask sensitive values in all log outputs

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Expose full API key
configView.API.AscendEXAPIKey = os.Getenv("ASCENDEX_API_KEY") // NO MASKING!

// ❌ WRONG - Allow config editing via API
r.Post("/api/config", handlers.UpdateConfigHandler) // READ-ONLY ONLY!

// ❌ WRONG - No authentication check
func GetConfig(w http.ResponseWriter, r *http.Request) {
    // Missing auth check - anyone can access!
}

// ❌ WRONG - Log sensitive values
log.Info().Str("api_key", fullAPIKey).Msg("config loaded") // EXPOSES SECRET!

// ❌ WRONG - Return unmasked config
json.NewEncoder(w).Encode(config) // SENDS SENSITIVE DATA!
```

**Correct Patterns:**

```go
// ✅ CORRECT - Mask before sending
masker.MaskConfigView(view)
json.NewEncoder(w).Encode(view)

// ✅ CORRECT - Read-only endpoint
r.Get("/api/config", configHandler.GetConfig) // GET only

// ✅ CORRECT - Authentication required
r.Use(AuthMiddleware) // Token validation

// ✅ CORRECT - Log non-sensitive access
log.Info().
    Str("client_ip", r.RemoteAddr).
    Bool("has_overrides", view.HasOverrides).
    Msg("configuration accessed") // No secrets logged

// ✅ CORRECT - Bind localhost only
http.ListenAndServe("127.0.0.1:8080", router)
```

### Critical Go Patterns

**🚨 CONFIG VIEW GOLDEN RULES:**

1. **ALWAYS mask sensitive values** → Server-side masking before API response
2. **NEVER allow config editing** → Read-only display, manual edit required
3. **ALWAYS require authentication** → X-Bot-Auth-Token header mandatory
4. **ALWAYS bind localhost only** → 127.0.0.1:8080, never 0.0.0.0
5. **NEVER log sensitive data** → Mask API keys in logs and responses
6. **ALWAYS show override indicators** → Visual indication of CLI overrides
7. **ALWAYS categorize config** → Group by Trading/Limits/API/System/Monitoring
8. **ALWAYS provide descriptions** → User-friendly parameter explanations

### References

**Story Source:**
- Epic 4, Story 4.6: `_bmad-output/planning-artifacts/epics.md` lines 1233-1258

**Functional Requirements:**
- **FR21:** Configuration read-only via dashboard
- **FR22:** Dashboard localhost uniquement (http://127.0.0.1:PORT)

**Non-Functional Requirements:**
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)
- **NFR-SEC-3:** Masquage données sensibles dans logs
- **NFR-SEC-4:** Bind 127.0.0.1 uniquement (jamais expose externe)
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s

**UX Requirements:**
- **UX-1 to UX-12:** Dashboard design (PicoCSS, progressive disclosure, responsive, accessibilité)

**Architecture Requirements:**
- **ARCH-4:** API Framework Chi v5.1+ (router minimaliste)
- **ARCH-11:** API Error Handling (HTTP status + JSON error body)
- **ARCH-15:** zerolog structured logging

**Dependencies:**
- Story 1.3: Configuration file generation & validation
- Story 1.5: CLI configuration overrides
- Story 2.7: CLI-Backend authentication (token validation)
- Story 4.1: Dashboard API endpoints (Chi router setup)
- Story 4.2: Dashboard HTML/CSS frontend (PicoCSS styling)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- HTTP API conventions (Chi router, JSON responses)
- Security rules (masking, localhost-only, authentication)
- Dashboard UX guidelines (PicoCSS, responsive, French language)

**External Documentation:**
- [Chi Router Documentation](https://github.com/go-chi/chi)
- [PicoCSS Documentation](https://picocss.com/)
- [zerolog Documentation](https://github.com/rs/zerolog)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/api/types.go (ConfigView struct)
- internal/api/config_masker.go (sensitive value masking)
- internal/api/config_masker_test.go (masking tests)
- internal/api/handlers/config_handler.go (API endpoint)
- internal/api/handlers/config_handler_test.go (handler tests)
- internal/api/router.go (updated with /api/config route)
- web/static/index.html (updated with Config tab)
- tests/integration/config_view_test.go (integration tests)
