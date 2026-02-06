# Story 4.5: CLI Status Command & JSON Output

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to check bot status via CLI,
So that I can quickly verify the system state.

## Acceptance Criteria

**Given** the bot is running
**When** I run `botctl status`
**Then** the CLI displays human-readable status:
```
Bot Status: RUNNING
Mode: dry-run
Uptime: 2h 35m
Trades Today: 8
Last Heartbeat: 3 seconds ago
```

**Given** I want machine-readable output
**When** I run `botctl status --json`
**Then** the CLI outputs JSON format suitable for scripting

**Given** the bot is in SAFE MODE
**When** I run `botctl status`
**Then** the status prominently displays: "⚠️ SAFE MODE ACTIVE - Trading disabled"

**And** Status command queries the daemon via /status API endpoint
**And** Displays error if daemon is not running

## Tasks / Subtasks

- [ ] Create CLI status command structure (AC: #1, #2, #4)
  - [ ] Create `cmd/botctl/commands/status.go`
  - [ ] Implement `StatusCmd` using Cobra
  - [ ] Add `--json` flag for machine-readable output
  - [ ] Add `--verbose` flag for detailed information
  - [ ] Add command help text and usage examples
  - [ ] Register command in root command

- [ ] Implement status API client (AC: #4)
  - [ ] Create `internal/api/client.go` (if not exists)
  - [ ] Implement `GetStatus(ctx) (*StatusResponse, error)`
  - [ ] Use authenticated HTTP client with bot token
  - [ ] Handle connection errors gracefully
  - [ ] Return structured error if daemon not running
  - [ ] Support 5-second timeout for API calls

- [ ] Define status response types (AC: #1, #2)
  - [ ] Create `internal/api/types.go`
  - [ ] Define `StatusResponse` struct with all fields
  - [ ] Include: state, mode, uptime, trades_today, last_heartbeat
  - [ ] Include: capital_status, alerts_count, safe_mode_reason
  - [ ] Add JSON tags (snake_case) for all fields
  - [ ] Support optional fields (handle nil gracefully)

- [ ] Implement human-readable status formatter (AC: #1, #3)
  - [ ] Create `internal/cli/formatters.go`
  - [ ] Implement `FormatStatusHuman(status StatusResponse) string`
  - [ ] Display state with color coding (ANSI colors)
  - [ ] Format uptime in human-readable format (2h 35m)
  - [ ] Format last heartbeat as relative time (3 seconds ago)
  - [ ] Highlight SAFE MODE prominently with warning emoji
  - [ ] Display trading limits and current exposure
  - [ ] Show configuration summary

- [ ] Implement JSON status formatter (AC: #2)
  - [ ] Implement `FormatStatusJSON(status StatusResponse) (string, error)`
  - [ ] Marshal status to pretty-printed JSON
  - [ ] Include all fields from StatusResponse
  - [ ] Ensure valid JSON output (parseable by jq)
  - [ ] Handle marshaling errors gracefully
  - [ ] Support single-line compact mode (optional)

- [ ] Implement SAFE MODE detection and display (AC: #3)
  - [ ] Check if state == "SAFE" in StatusResponse
  - [ ] Display prominent warning banner for SAFE MODE
  - [ ] Include SAFE MODE reason (crash_threshold, api_failures, etc.)
  - [ ] Include timestamp when SAFE MODE activated
  - [ ] Provide recovery instructions (botctl resume --confirm-safe)
  - [ ] Color code warning in red (ANSI color)

- [ ] Implement daemon running detection (AC: #4)
  - [ ] Check if bot daemon is running before API call
  - [ ] Read PID file (~/.bot-abritage/bot.pid)
  - [ ] Verify process exists with PID
  - [ ] Display clear error if daemon not running
  - [ ] Suggest starting daemon (botctl start)
  - [ ] Exit with appropriate error code

- [ ] Implement uptime formatting
  - [ ] Parse uptime_seconds from StatusResponse
  - [ ] Format as human-readable: "2h 35m 14s"
  - [ ] Handle edge cases: < 1 minute, > 1 day
  - [ ] Display full format or compact (2h 35m)
  - [ ] Support different locales (optional)

- [ ] Implement heartbeat formatting
  - [ ] Parse last_heartbeat timestamp from StatusResponse
  - [ ] Calculate time since last heartbeat
  - [ ] Format as relative time: "3 seconds ago"
  - [ ] Warn if heartbeat > 60 seconds old
  - [ ] Display "STALE HEARTBEAT" warning prominently
  - [ ] Use color coding for heartbeat status

- [ ] Implement color coding for status display
  - [ ] Use ANSI color codes for terminal output
  - [ ] Green for RUNNING state
  - [ ] Orange for PAUSED state
  - [ ] Red for SAFE state
  - [ ] Grey for STOPPED state
  - [ ] Support --no-color flag to disable colors
  - [ ] Detect TTY and disable colors for pipes

- [ ] Add verbose mode implementation
  - [ ] Include full configuration in verbose output
  - [ ] Display system information (version, build time, Go version)
  - [ ] Show API endpoint and authentication status
  - [ ] Display recent errors or warnings
  - [ ] Include database statistics (trades count, incidents)
  - [ ] Show resource usage (memory, goroutines)

- [ ] Implement error handling and recovery
  - [ ] Handle API timeout (daemon slow to respond)
  - [ ] Handle connection refused (daemon not running)
  - [ ] Handle authentication failure (invalid token)
  - [ ] Handle malformed API response
  - [ ] Display user-friendly error messages
  - [ ] Suggest recovery actions for each error type

- [ ] Create comprehensive unit tests
  - [ ] Test status command execution
  - [ ] Test JSON output format
  - [ ] Test human-readable format
  - [ ] Test SAFE MODE detection
  - [ ] Test daemon running check
  - [ ] Test uptime formatting (various durations)
  - [ ] Test heartbeat formatting (various ages)
  - [ ] Test color coding logic
  - [ ] Test error handling (all error types)

- [ ] Create integration tests
  - [ ] Test full status command flow (daemon running)
  - [ ] Test status with SAFE MODE active
  - [ ] Test status when daemon not running
  - [ ] Test JSON output parsing (validate with jq)
  - [ ] Test verbose mode output
  - [ ] Test status refresh (multiple calls)
  - [ ] Test API timeout handling

- [ ] Create manual testing scripts
  - [ ] Script to test all status variations
  - [ ] Test status in different bot states (RUNNING, PAUSED, SAFE)
  - [ ] Test status with daemon stopped
  - [ ] Test JSON output piped to jq
  - [ ] Test color output in terminal vs pipe
  - [ ] Document expected output for each scenario

- [ ] Update documentation
  - [ ] Document `botctl status` command usage
  - [ ] Document `--json` flag for scripting
  - [ ] Document `--verbose` flag for detailed info
  - [ ] Provide examples of parsing JSON output
  - [ ] Add troubleshooting guide for common errors
  - [ ] Create scripting examples (bash, Python)

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements CLI status command:
- **FR26:** Statut complet via `bot status`
- **FR27:** Statut JSON pour scripting via `bot status --json`
- **FR25:** Vérifier santé service via endpoint HTTP `/health`
- **FR17:** Visualiser status global système via dashboard web
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s
- **NFR-SEC-2:** Token auth ≥32 chars pour CLI-Backend

See: `_bmad-output/planning-artifacts/epics.md` lines 1195-1231 for Epic 4 Story 4.5 details.

### Status Response Schema

**API Status Response (from backend /api/status endpoint):**

```go
// internal/api/types.go
package api

import (
	"time"
)

// StatusResponse represents the bot daemon status.
type StatusResponse struct {
	// System State
	State            string    `json:"state"`              // "RUNNING" | "PAUSED" | "SAFE" | "STOPPED"
	Mode             string    `json:"mode"`               // "dry-run" | "paper" | "live"
	Version          string    `json:"version"`            // "1.0.0"
	BuildTime        string    `json:"build_time"`         // ISO 8601

	// Uptime & Heartbeat
	UptimeSeconds    int64     `json:"uptime_seconds"`     // Seconds since start
	LastHeartbeat    time.Time `json:"last_heartbeat"`     // ISO 8601 timestamp
	HeartbeatHealthy bool      `json:"heartbeat_healthy"`  // true if < 60s old

	// Trading Activity
	TradesToday      int       `json:"trades_today"`       // Count of trades today
	TradesTotal      int       `json:"trades_total"`       // Total trades all-time
	LastTradeAt      *time.Time `json:"last_trade_at,omitempty"` // ISO 8601, null if no trades

	// Capital Status
	CapitalStatus    CapitalStatus `json:"capital_status"`

	// Alerts & Incidents
	AlertsCount      int       `json:"alerts_count"`       // Unresolved alerts
	ActiveIncidents  int       `json:"active_incidents"`   // Unresolved incidents

	// SAFE MODE Information
	SafeMode         bool      `json:"safe_mode"`          // true if in SAFE MODE
	SafeModeReason   string    `json:"safe_mode_reason,omitempty"` // Reason for SAFE MODE
	SafeModeActivatedAt *time.Time `json:"safe_mode_activated_at,omitempty"` // When SAFE MODE started

	// Configuration Summary
	Config           ConfigSummary `json:"config"`

	// API Endpoint
	APIEndpoint      string    `json:"api_endpoint"`       // "http://127.0.0.1:8080"
}

// CapitalStatus represents current capital exposure.
type CapitalStatus struct {
	CurrentExposureUSD float64 `json:"current_exposure_usd"` // Current open position value
	MaxExposureUSD     float64 `json:"max_exposure_usd"`     // Configured limit
	AvailableUSD       float64 `json:"available_usd"`        // Remaining exposure available
	ExposurePercent    float64 `json:"exposure_percent"`     // Percentage of max used
}

// ConfigSummary represents key configuration values.
type ConfigSummary struct {
	MaxTradesPerDay      int     `json:"max_trades_per_day"`
	MaxAmountPerTradeUSD float64 `json:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD  float64 `json:"max_total_exposure_usd"`
	APITimeoutSeconds    int     `json:"api_timeout_seconds"`
}
```

### Status Command Implementation

**cmd/botctl/commands/status.go:**

```go
// cmd/botctl/commands/status.go
package commands

import (
	"context"
	"fmt"
	"os"
	"time"

	"github.com/spf13/cobra"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/cli"
)

var (
	statusJSON    bool
	statusVerbose bool
	statusNoColor bool
)

var StatusCmd = &cobra.Command{
	Use:   "status",
	Short: "Check bot daemon status",
	Long: `Check the current status of the bot_Abritage daemon.

Displays:
- Bot state (RUNNING, PAUSED, SAFE, STOPPED)
- Trading mode (dry-run, paper, live)
- Uptime and last heartbeat
- Trades executed today
- Capital exposure status
- Active alerts and incidents

Flags:
  --json      Output in JSON format for scripting
  --verbose   Show detailed system information
  --no-color  Disable ANSI color output

Examples:
  botctl status                    # Human-readable status
  botctl status --json             # JSON output for scripting
  botctl status --verbose          # Detailed information
  botctl status --json | jq        # Parse with jq
  botctl status --json | jq '.state'  # Extract specific field`,
	RunE: runStatus,
}

func init() {
	StatusCmd.Flags().BoolVar(&statusJSON, "json", false, "Output in JSON format")
	StatusCmd.Flags().BoolVar(&statusVerbose, "verbose", false, "Show detailed information")
	StatusCmd.Flags().BoolVar(&statusNoColor, "no-color", false, "Disable color output")
}

func runStatus(cmd *cobra.Command, args []string) error {
	// Step 1: Check if daemon is running
	if !isDaemonRunning() {
		return fmt.Errorf("daemon is not running\nStart the daemon with: botctl start")
	}

	// Step 2: Create authenticated API client
	client, err := api.NewClientFromFile("http://127.0.0.1:8080")
	if err != nil {
		return fmt.Errorf("creating API client: %w", err)
	}

	// Step 3: Fetch status from daemon
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	status, err := client.GetStatus(ctx)
	if err != nil {
		return handleStatusError(err)
	}

	// Step 4: Format and display output
	if statusJSON {
		// JSON output
		output, err := cli.FormatStatusJSON(status)
		if err != nil {
			return fmt.Errorf("formatting JSON output: %w", err)
		}
		fmt.Println(output)
	} else {
		// Human-readable output
		useColor := !statusNoColor && cli.IsTTY(os.Stdout)
		output := cli.FormatStatusHuman(status, statusVerbose, useColor)
		fmt.Println(output)
	}

	return nil
}

// isDaemonRunning checks if the bot daemon is currently running.
func isDaemonRunning() bool {
	pidFile := cli.GetPIDFilePath()

	// Check if PID file exists
	if _, err := os.Stat(pidFile); os.IsNotExist(err) {
		return false
	}

	// Read PID
	pid, err := cli.ReadPIDFile(pidFile)
	if err != nil {
		log.Warn().Err(err).Msg("failed to read PID file")
		return false
	}

	// Check if process exists
	return cli.ProcessExists(pid)
}

// handleStatusError provides user-friendly error messages for status errors.
func handleStatusError(err error) error {
	switch {
	case cli.IsConnectionRefused(err):
		return fmt.Errorf("cannot connect to daemon (connection refused)\nIs the daemon running? Try: botctl start")

	case cli.IsTimeout(err):
		return fmt.Errorf("daemon not responding (timeout)\nThe daemon may be frozen. Try: botctl emergency-stop")

	case cli.IsAuthError(err):
		return fmt.Errorf("authentication failed\nCheck your authentication token in ~/.bot-abritage/token")

	default:
		return fmt.Errorf("failed to get status: %w", err)
	}
}
```

### Human-Readable Status Formatter

**internal/cli/formatters.go:**

```go
// internal/cli/formatters.go
package cli

import (
	"fmt"
	"strings"
	"time"

	"github.com/marcel/bot_Abritage/internal/api"
)

// ANSI color codes
const (
	ColorReset  = "\033[0m"
	ColorRed    = "\033[31m"
	ColorGreen  = "\033[32m"
	ColorYellow = "\033[33m"
	ColorGrey   = "\033[90m"
	ColorBold   = "\033[1m"
)

// FormatStatusHuman formats status as human-readable text.
func FormatStatusHuman(status *api.StatusResponse, verbose bool, useColor bool) string {
	var sb strings.Builder

	// Helper for color output
	color := func(c string, text string) string {
		if useColor {
			return c + text + ColorReset
		}
		return text
	}

	// Header
	sb.WriteString(color(ColorBold, "=== bot_Abritage Status ===\n\n"))

	// SAFE MODE warning (prominent)
	if status.SafeMode {
		sb.WriteString(color(ColorRed+ColorBold, "⚠️  SAFE MODE ACTIVE - Trading Disabled\n"))
		if status.SafeModeReason != "" {
			sb.WriteString(color(ColorRed, fmt.Sprintf("Reason: %s\n", status.SafeModeReason)))
		}
		if status.SafeModeActivatedAt != nil {
			sb.WriteString(color(ColorRed, fmt.Sprintf("Activated: %s\n", formatRelativeTime(*status.SafeModeActivatedAt))))
		}
		sb.WriteString(color(ColorYellow, "To resume: botctl resume --confirm-safe\n\n"))
	}

	// State
	stateColor := getStateColor(status.State)
	sb.WriteString(fmt.Sprintf("Bot State:       %s\n", color(stateColor, status.State)))

	// Mode
	modeColor := getModeColor(status.Mode)
	sb.WriteString(fmt.Sprintf("Trading Mode:    %s\n", color(modeColor, status.Mode)))

	// Uptime
	sb.WriteString(fmt.Sprintf("Uptime:          %s\n", formatUptime(status.UptimeSeconds)))

	// Heartbeat
	heartbeatAge := time.Since(status.LastHeartbeat)
	heartbeatText := formatRelativeTime(status.LastHeartbeat)
	if !status.HeartbeatHealthy {
		heartbeatText = color(ColorRed, heartbeatText+" (STALE)")
	}
	sb.WriteString(fmt.Sprintf("Last Heartbeat:  %s\n", heartbeatText))

	// Trading Activity
	sb.WriteString(fmt.Sprintf("\nTrades Today:    %d\n", status.TradesToday))
	sb.WriteString(fmt.Sprintf("Trades Total:    %d\n", status.TradesTotal))
	if status.LastTradeAt != nil {
		sb.WriteString(fmt.Sprintf("Last Trade:      %s\n", formatRelativeTime(*status.LastTradeAt)))
	} else {
		sb.WriteString(fmt.Sprintf("Last Trade:      %s\n", color(ColorGrey, "None")))
	}

	// Capital Status
	sb.WriteString(fmt.Sprintf("\nCapital Exposure: $%.2f / $%.2f (%.1f%%)\n",
		status.CapitalStatus.CurrentExposureUSD,
		status.CapitalStatus.MaxExposureUSD,
		status.CapitalStatus.ExposurePercent))
	sb.WriteString(fmt.Sprintf("Available:        $%.2f\n",
		status.CapitalStatus.AvailableUSD))

	// Alerts & Incidents
	if status.AlertsCount > 0 || status.ActiveIncidents > 0 {
		sb.WriteString(fmt.Sprintf("\n%s\n", color(ColorYellow, "⚠️  Alerts & Incidents:")))
		if status.AlertsCount > 0 {
			sb.WriteString(fmt.Sprintf("Active Alerts:   %s\n",
				color(ColorYellow, fmt.Sprintf("%d", status.AlertsCount))))
		}
		if status.ActiveIncidents > 0 {
			sb.WriteString(fmt.Sprintf("Open Incidents:  %s\n",
				color(ColorRed, fmt.Sprintf("%d", status.ActiveIncidents))))
		}
	}

	// Verbose mode - additional information
	if verbose {
		sb.WriteString(fmt.Sprintf("\n%s\n", color(ColorBold, "=== Configuration ===")))
		sb.WriteString(fmt.Sprintf("Max Trades/Day:  %d\n", status.Config.MaxTradesPerDay))
		sb.WriteString(fmt.Sprintf("Max Amount/Trade: $%.2f\n", status.Config.MaxAmountPerTradeUSD))
		sb.WriteString(fmt.Sprintf("Max Exposure:    $%.2f\n", status.Config.MaxTotalExposureUSD))
		sb.WriteString(fmt.Sprintf("API Timeout:     %ds\n", status.Config.APITimeoutSeconds))

		sb.WriteString(fmt.Sprintf("\n%s\n", color(ColorBold, "=== System Information ===")))
		sb.WriteString(fmt.Sprintf("Version:         %s\n", status.Version))
		sb.WriteString(fmt.Sprintf("Build Time:      %s\n", status.BuildTime))
		sb.WriteString(fmt.Sprintf("API Endpoint:    %s\n", status.APIEndpoint))
	}

	// Footer
	sb.WriteString(fmt.Sprintf("\n%s\n", color(ColorGrey, "Dashboard: http://127.0.0.1:8080")))

	return sb.String()
}

// formatUptime formats uptime in seconds as human-readable duration.
func formatUptime(seconds int64) string {
	if seconds < 60 {
		return fmt.Sprintf("%ds", seconds)
	}

	minutes := seconds / 60
	if minutes < 60 {
		return fmt.Sprintf("%dm %ds", minutes, seconds%60)
	}

	hours := minutes / 60
	if hours < 24 {
		return fmt.Sprintf("%dh %dm", hours, minutes%60)
	}

	days := hours / 24
	return fmt.Sprintf("%dd %dh %dm", days, hours%24, minutes%60)
}

// formatRelativeTime formats timestamp as relative time ("3 seconds ago").
func formatRelativeTime(t time.Time) string {
	duration := time.Since(t)

	if duration < time.Minute {
		return fmt.Sprintf("%d seconds ago", int(duration.Seconds()))
	}

	if duration < time.Hour {
		minutes := int(duration.Minutes())
		return fmt.Sprintf("%d minutes ago", minutes)
	}

	if duration < 24*time.Hour {
		hours := int(duration.Hours())
		return fmt.Sprintf("%d hours ago", hours)
	}

	days := int(duration.Hours() / 24)
	return fmt.Sprintf("%d days ago", days)
}

// getStateColor returns ANSI color code for bot state.
func getStateColor(state string) string {
	switch state {
	case "RUNNING":
		return ColorGreen
	case "PAUSED":
		return ColorYellow
	case "SAFE":
		return ColorRed
	case "STOPPED":
		return ColorGrey
	default:
		return ColorReset
	}
}

// getModeColor returns ANSI color code for trading mode.
func getModeColor(mode string) string {
	switch mode {
	case "live":
		return ColorRed + ColorBold
	case "paper":
		return ColorYellow
	case "dry-run":
		return ColorGrey
	default:
		return ColorReset
	}
}
```

### JSON Status Formatter

**internal/cli/formatters_json.go:**

```go
// internal/cli/formatters_json.go
package cli

import (
	"encoding/json"
	"fmt"

	"github.com/marcel/bot_Abritage/internal/api"
)

// FormatStatusJSON formats status as pretty-printed JSON.
func FormatStatusJSON(status *api.StatusResponse) (string, error) {
	// Marshal with indentation for readability
	jsonBytes, err := json.MarshalIndent(status, "", "  ")
	if err != nil {
		return "", fmt.Errorf("marshaling status to JSON: %w", err)
	}

	return string(jsonBytes), nil
}

// FormatStatusJSONCompact formats status as single-line JSON (for logs).
func FormatStatusJSONCompact(status *api.StatusResponse) (string, error) {
	jsonBytes, err := json.Marshal(status)
	if err != nil {
		return "", fmt.Errorf("marshaling status to JSON: %w", err)
	}

	return string(jsonBytes), nil
}
```

### API Client Implementation

**internal/api/client.go:**

```go
// internal/api/client.go
package api

import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"path/filepath"
	"time"

	"github.com/rs/zerolog/log"
)

// Client is an authenticated HTTP client for bot daemon API.
type Client struct {
	baseURL    string
	httpClient *http.Client
	authToken  string
}

// NewClient creates a new API client with authentication token.
func NewClient(baseURL string, authToken string) *Client {
	return &Client{
		baseURL:    baseURL,
		authToken:  authToken,
		httpClient: &http.Client{
			Timeout: 5 * time.Second,
		},
	}
}

// NewClientFromFile creates a new API client with token from file.
func NewClientFromFile(baseURL string) (*Client, error) {
	tokenPath := getTokenFilePath()

	tokenBytes, err := os.ReadFile(tokenPath)
	if err != nil {
		return nil, fmt.Errorf("reading auth token from %s: %w", tokenPath, err)
	}

	authToken := string(tokenBytes)
	if len(authToken) < 32 {
		return nil, fmt.Errorf("auth token too short (expected ≥32 chars, got %d)", len(authToken))
	}

	return NewClient(baseURL, authToken), nil
}

// GetStatus retrieves current bot status from daemon.
func (c *Client) GetStatus(ctx context.Context) (*StatusResponse, error) {
	// Create request
	req, err := http.NewRequestWithContext(ctx, "GET", c.baseURL+"/api/status", nil)
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Add authentication header
	req.Header.Set("X-Bot-Auth-Token", c.authToken)

	// Execute request
	resp, err := c.httpClient.Do(req)
	if err != nil {
		return nil, fmt.Errorf("executing request: %w", err)
	}
	defer resp.Body.Close()

	// Check status code
	if resp.StatusCode == http.StatusUnauthorized {
		return nil, fmt.Errorf("authentication failed: invalid token")
	}

	if resp.StatusCode != http.StatusOK {
		body, _ := io.ReadAll(resp.Body)
		return nil, fmt.Errorf("API returned status %d: %s", resp.StatusCode, string(body))
	}

	// Decode response
	var status StatusResponse
	if err := json.NewDecoder(resp.Body).Decode(&status); err != nil {
		return nil, fmt.Errorf("decoding response: %w", err)
	}

	log.Debug().
		Str("state", status.State).
		Str("mode", status.Mode).
		Int64("uptime_seconds", status.UptimeSeconds).
		Msg("status retrieved from daemon")

	return &status, nil
}

// getTokenFilePath returns the path to the authentication token file.
func getTokenFilePath() string {
	homeDir, _ := os.UserHomeDir()
	return filepath.Join(homeDir, ".bot-abritage", "token")
}
```

### CLI Utility Functions

**internal/cli/utils.go:**

```go
// internal/cli/utils.go
package cli

import (
	"errors"
	"fmt"
	"io"
	"net"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"

	"github.com/rs/zerolog/log"
)

// GetPIDFilePath returns the path to the PID file.
func GetPIDFilePath() string {
	homeDir, _ := os.UserHomeDir()
	return filepath.Join(homeDir, ".bot-abritage", "bot.pid")
}

// ReadPIDFile reads the PID from the PID file.
func ReadPIDFile(path string) (int, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return 0, fmt.Errorf("reading PID file: %w", err)
	}

	pidStr := strings.TrimSpace(string(data))
	pid, err := strconv.Atoi(pidStr)
	if err != nil {
		return 0, fmt.Errorf("parsing PID %q: %w", pidStr, err)
	}

	return pid, nil
}

// ProcessExists checks if a process with the given PID exists.
func ProcessExists(pid int) bool {
	// Send signal 0 to check if process exists (no actual signal sent)
	process, err := os.FindProcess(pid)
	if err != nil {
		return false
	}

	// On Unix, FindProcess always succeeds, so we need to send a signal
	err = process.Signal(syscall.Signal(0))
	return err == nil
}

// IsTTY checks if the writer is a terminal (supports ANSI colors).
func IsTTY(w io.Writer) bool {
	if f, ok := w.(*os.File); ok {
		fi, err := f.Stat()
		if err != nil {
			return false
		}
		// Check if it's a character device (terminal)
		return (fi.Mode() & os.ModeCharDevice) != 0
	}
	return false
}

// IsConnectionRefused checks if error is connection refused.
func IsConnectionRefused(err error) bool {
	var netErr *net.OpError
	if errors.As(err, &netErr) {
		return netErr.Op == "dial"
	}
	return strings.Contains(err.Error(), "connection refused")
}

// IsTimeout checks if error is timeout.
func IsTimeout(err error) bool {
	var netErr *net.Error
	if errors.As(err, &netErr) {
		return (*netErr).Timeout()
	}
	return strings.Contains(err.Error(), "timeout")
}

// IsAuthError checks if error is authentication failure.
func IsAuthError(err error) bool {
	return strings.Contains(err.Error(), "authentication failed") ||
		strings.Contains(err.Error(), "invalid token")
}
```

### Unit Tests

**cmd/botctl/commands/status_test.go:**

```go
package commands

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/cli"
)

func TestFormatUptime(t *testing.T) {
	tests := []struct {
		name    string
		seconds int64
		want    string
	}{
		{
			name:    "less than 1 minute",
			seconds: 45,
			want:    "45s",
		},
		{
			name:    "1 minute",
			seconds: 60,
			want:    "1m 0s",
		},
		{
			name:    "2 hours 35 minutes",
			seconds: 9300, // 2*3600 + 35*60
			want:    "2h 35m",
		},
		{
			name:    "1 day 3 hours",
			seconds: 97200, // 24*3600 + 3*3600
			want:    "1d 3h 0m",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := cli.FormatUptime(tt.seconds)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestFormatRelativeTime(t *testing.T) {
	now := time.Now()

	tests := []struct {
		name string
		time time.Time
		want string
	}{
		{
			name: "3 seconds ago",
			time: now.Add(-3 * time.Second),
			want: "3 seconds ago",
		},
		{
			name: "5 minutes ago",
			time: now.Add(-5 * time.Minute),
			want: "5 minutes ago",
		},
		{
			name: "2 hours ago",
			time: now.Add(-2 * time.Hour),
			want: "2 hours ago",
		},
		{
			name: "3 days ago",
			time: now.Add(-72 * time.Hour),
			want: "3 days ago",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := cli.FormatRelativeTime(tt.time)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestFormatStatusHuman(t *testing.T) {
	now := time.Now()

	status := &api.StatusResponse{
		State:            "RUNNING",
		Mode:             "dry-run",
		Version:          "1.0.0",
		BuildTime:        "2026-02-06T10:00:00Z",
		UptimeSeconds:    9300, // 2h 35m
		LastHeartbeat:    now.Add(-3 * time.Second),
		HeartbeatHealthy: true,
		TradesToday:      8,
		TradesTotal:      42,
		LastTradeAt:      &now,
		CapitalStatus: api.CapitalStatus{
			CurrentExposureUSD: 500.00,
			MaxExposureUSD:     1000.00,
			AvailableUSD:       500.00,
			ExposurePercent:    50.0,
		},
		AlertsCount:      0,
		ActiveIncidents:  0,
		SafeMode:         false,
		Config: api.ConfigSummary{
			MaxTradesPerDay:      10,
			MaxAmountPerTradeUSD: 250.00,
			MaxTotalExposureUSD:  1000.00,
			APITimeoutSeconds:    5,
		},
		APIEndpoint: "http://127.0.0.1:8080",
	}

	// Test without color
	output := cli.FormatStatusHuman(status, false, false)

	assert.Contains(t, output, "RUNNING")
	assert.Contains(t, output, "dry-run")
	assert.Contains(t, output, "2h 35m")
	assert.Contains(t, output, "3 seconds ago")
	assert.Contains(t, output, "Trades Today:    8")
	assert.Contains(t, output, "$500.00 / $1000.00")
}

func TestFormatStatusHuman_SafeMode(t *testing.T) {
	now := time.Now()
	activatedAt := now.Add(-1 * time.Hour)

	status := &api.StatusResponse{
		State:               "SAFE",
		Mode:                "live",
		UptimeSeconds:       3600,
		LastHeartbeat:       now,
		HeartbeatHealthy:    true,
		TradesToday:         0,
		TradesTotal:         10,
		SafeMode:            true,
		SafeModeReason:      "crash_threshold_exceeded",
		SafeModeActivatedAt: &activatedAt,
		CapitalStatus: api.CapitalStatus{
			CurrentExposureUSD: 0,
			MaxExposureUSD:     1000.00,
			AvailableUSD:       1000.00,
			ExposurePercent:    0,
		},
		Config: api.ConfigSummary{
			MaxTradesPerDay:      10,
			MaxAmountPerTradeUSD: 250.00,
			MaxTotalExposureUSD:  1000.00,
			APITimeoutSeconds:    5,
		},
		APIEndpoint: "http://127.0.0.1:8080",
	}

	output := cli.FormatStatusHuman(status, false, false)

	assert.Contains(t, output, "SAFE MODE ACTIVE")
	assert.Contains(t, output, "crash_threshold_exceeded")
	assert.Contains(t, output, "botctl resume --confirm-safe")
}

func TestFormatStatusJSON(t *testing.T) {
	now := time.Now()

	status := &api.StatusResponse{
		State:            "RUNNING",
		Mode:             "dry-run",
		Version:          "1.0.0",
		UptimeSeconds:    9300,
		LastHeartbeat:    now,
		HeartbeatHealthy: true,
		TradesToday:      8,
		TradesTotal:      42,
		CapitalStatus: api.CapitalStatus{
			CurrentExposureUSD: 500.00,
			MaxExposureUSD:     1000.00,
			AvailableUSD:       500.00,
			ExposurePercent:    50.0,
		},
		Config: api.ConfigSummary{
			MaxTradesPerDay:      10,
			MaxAmountPerTradeUSD: 250.00,
			MaxTotalExposureUSD:  1000.00,
			APITimeoutSeconds:    5,
		},
		APIEndpoint: "http://127.0.0.1:8080",
	}

	output, err := cli.FormatStatusJSON(status)
	assert.NoError(t, err)

	assert.Contains(t, output, `"state": "RUNNING"`)
	assert.Contains(t, output, `"mode": "dry-run"`)
	assert.Contains(t, output, `"trades_today": 8`)
	assert.Contains(t, output, `"uptime_seconds": 9300`)
}
```

### Integration Tests

**tests/integration/status_command_test.go:**

```go
//go:build integration
// +build integration

package integration

import (
	"encoding/json"
	"os/exec"
	"strings"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/api"
)

func TestStatusCommand_DaemonRunning(t *testing.T) {
	// Setup test system with running daemon
	system := setupTestSystem(t)
	defer system.Shutdown()

	// Start daemon
	require.NoError(t, system.StartDaemon())

	// Execute status command
	cmd := exec.Command("botctl", "status")
	output, err := cmd.CombinedOutput()
	require.NoError(t, err)

	outputStr := string(output)

	// Verify output contains expected fields
	assert.Contains(t, outputStr, "Bot State:")
	assert.Contains(t, outputStr, "Trading Mode:")
	assert.Contains(t, outputStr, "Uptime:")
	assert.Contains(t, outputStr, "Last Heartbeat:")
	assert.Contains(t, outputStr, "Trades Today:")
}

func TestStatusCommand_JSON(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	require.NoError(t, system.StartDaemon())

	// Execute status --json
	cmd := exec.Command("botctl", "status", "--json")
	output, err := cmd.CombinedOutput()
	require.NoError(t, err)

	// Parse JSON
	var status api.StatusResponse
	err = json.Unmarshal(output, &status)
	require.NoError(t, err)

	// Verify fields
	assert.NotEmpty(t, status.State)
	assert.NotEmpty(t, status.Mode)
	assert.Greater(t, status.UptimeSeconds, int64(0))
}

func TestStatusCommand_DaemonNotRunning(t *testing.T) {
	// Ensure daemon is NOT running
	system := setupTestSystem(t)
	defer system.Shutdown()

	// Execute status command (daemon not running)
	cmd := exec.Command("botctl", "status")
	output, err := cmd.CombinedOutput()

	// Should fail
	assert.Error(t, err)

	outputStr := string(output)
	assert.Contains(t, outputStr, "daemon is not running")
	assert.Contains(t, outputStr, "botctl start")
}

func TestStatusCommand_SafeMode(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	require.NoError(t, system.StartDaemon())

	// Trigger SAFE MODE
	require.NoError(t, system.ActivateSafeMode("test_reason"))

	// Execute status command
	cmd := exec.Command("botctl", "status")
	output, err := cmd.CombinedOutput()
	require.NoError(t, err)

	outputStr := string(output)

	assert.Contains(t, outputStr, "SAFE MODE ACTIVE")
	assert.Contains(t, outputStr, "test_reason")
	assert.Contains(t, outputStr, "botctl resume --confirm-safe")
}

func TestStatusCommand_Verbose(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	require.NoError(t, system.StartDaemon())

	// Execute status --verbose
	cmd := exec.Command("botctl", "status", "--verbose")
	output, err := cmd.CombinedOutput()
	require.NoError(t, err)

	outputStr := string(output)

	// Verify additional verbose info present
	assert.Contains(t, outputStr, "Configuration")
	assert.Contains(t, outputStr, "Max Trades/Day:")
	assert.Contains(t, outputStr, "System Information")
	assert.Contains(t, outputStr, "Version:")
}

func TestStatusCommand_JSONParsing(t *testing.T) {
	system := setupTestSystem(t)
	defer system.Shutdown()

	require.NoError(t, system.StartDaemon())

	// Execute status --json | jq .state
	cmd := exec.Command("sh", "-c", "botctl status --json | jq -r .state")
	output, err := cmd.CombinedOutput()
	require.NoError(t, err)

	stateStr := strings.TrimSpace(string(output))
	assert.Contains(t, []string{"RUNNING", "PAUSED", "SAFE"}, stateStr)
}
```

### Manual Testing Script

**scripts/test_status.sh:**

```bash
#!/bin/bash
# Manual testing script for botctl status command

set -e

echo "=== Testing botctl status command ==="
echo

# Test 1: Daemon not running
echo "Test 1: Status when daemon not running"
botctl stop 2>/dev/null || true
sleep 1
botctl status || echo "✓ Correctly shows daemon not running"
echo

# Test 2: Start daemon and check status
echo "Test 2: Status with daemon running"
botctl start
sleep 2
botctl status
echo

# Test 3: JSON output
echo "Test 3: JSON output"
botctl status --json
echo

# Test 4: JSON with jq parsing
echo "Test 4: Parse JSON with jq"
echo "State: $(botctl status --json | jq -r .state)"
echo "Mode: $(botctl status --json | jq -r .mode)"
echo "Uptime: $(botctl status --json | jq -r .uptime_seconds) seconds"
echo

# Test 5: Verbose mode
echo "Test 5: Verbose output"
botctl status --verbose
echo

# Test 6: No color output
echo "Test 6: Status without colors (for piping)"
botctl status --no-color
echo

# Test 7: Multiple rapid calls
echo "Test 7: Multiple rapid status calls"
for i in {1..5}; do
  botctl status --json | jq -r .state
  sleep 0.5
done
echo

# Cleanup
echo "Cleanup: Stopping daemon"
botctl stop

echo "=== All tests completed ==="
```

### Documentation

**Usage Examples:**

```bash
# Basic status check
botctl status

# JSON output for scripting
botctl status --json

# Parse specific field with jq
botctl status --json | jq '.state'

# Detailed verbose information
botctl status --verbose

# Monitor status in loop
watch -n 2 botctl status

# Status without colors (for logs)
botctl status --no-color

# Extract trades count
TRADES=$(botctl status --json | jq -r '.trades_today')
echo "Trades today: $TRADES"

# Check if bot is RUNNING
STATE=$(botctl status --json | jq -r '.state')
if [ "$STATE" = "RUNNING" ]; then
  echo "Bot is running"
else
  echo "Bot is not running"
fi

# Monitor heartbeat
botctl status --json | jq -r '.last_heartbeat'

# Check SAFE MODE
SAFE=$(botctl status --json | jq -r '.safe_mode')
if [ "$SAFE" = "true" ]; then
  echo "WARNING: Bot is in SAFE MODE"
  botctl status --json | jq -r '.safe_mode_reason'
fi
```

**Python Scripting Example:**

```python
#!/usr/bin/env python3
# Example: Monitor bot status from Python script

import subprocess
import json
import time

def get_bot_status():
    """Retrieve bot status as JSON."""
    result = subprocess.run(
        ['botctl', 'status', '--json'],
        capture_output=True,
        text=True
    )

    if result.returncode != 0:
        raise Exception(f"Failed to get status: {result.stderr}")

    return json.loads(result.stdout)

def monitor_bot():
    """Monitor bot and alert on issues."""
    while True:
        try:
            status = get_bot_status()

            # Check SAFE MODE
            if status['safe_mode']:
                print(f"⚠️  SAFE MODE: {status['safe_mode_reason']}")

            # Check heartbeat
            if not status['heartbeat_healthy']:
                print("⚠️  Heartbeat is stale!")

            # Check alerts
            if status['alerts_count'] > 0:
                print(f"⚠️  {status['alerts_count']} active alerts")

            # Normal status
            print(f"Bot: {status['state']} | Mode: {status['mode']} | "
                  f"Trades: {status['trades_today']}")

        except Exception as e:
            print(f"Error: {e}")

        time.sleep(10)

if __name__ == '__main__':
    monitor_bot()
```

### Critical Go Patterns

**🚨 STATUS COMMAND GOLDEN RULES:**

1. **ALWAYS timeout API calls** → 5-second max (context.WithTimeout)
2. **ALWAYS check daemon running** → Verify PID file and process exists before API call
3. **ALWAYS handle connection errors** → User-friendly messages, not stack traces
4. **ALWAYS support JSON output** → Machine-readable for scripting
5. **ALWAYS detect TTY** → Disable colors when piped (use IsTTY check)
6. **ALWAYS show SAFE MODE prominently** → Red warning banner at top
7. **ALWAYS authenticate API calls** → X-Bot-Auth-Token header required
8. **NEVER hardcode paths** → Use os.UserHomeDir() for ~/.bot-abritage

**Error Handling Patterns:**

```go
// ✅ CORRECT - User-friendly error messages
func handleStatusError(err error) error {
	switch {
	case IsConnectionRefused(err):
		return fmt.Errorf("daemon not running\nStart with: botctl start")
	case IsTimeout(err):
		return fmt.Errorf("daemon not responding\nTry: botctl emergency-stop")
	default:
		return fmt.Errorf("failed to get status: %w", err)
	}
}

// ❌ WRONG - Raw error exposure
func handleStatusError(err error) error {
	return err  // User sees "dial tcp: connection refused" - not helpful
}
```

**Color Output Patterns:**

```go
// ✅ CORRECT - Detect TTY and allow --no-color
useColor := !noColorFlag && IsTTY(os.Stdout)
output := FormatStatusHuman(status, verbose, useColor)

// ❌ WRONG - Always output colors (breaks pipes)
output := FormatStatusHuman(status, true)
```

### References

**Story Source:**
- Epic 4, Story 4.5: `_bmad-output/planning-artifacts/epics.md` lines 1195-1231

**Functional Requirements:**
- **FR26:** Statut complet via `bot status`
- **FR27:** Statut JSON pour scripting via `bot status --json`
- **FR25:** Vérifier santé service via endpoint HTTP `/health`
- **FR17:** Visualiser status global système via dashboard web

**Non-Functional Requirements:**
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s
- **NFR-SEC-2:** Token auth ≥32 chars pour CLI-Backend
- **NFR-MAINT-2:** Documentation minimum (README, docstrings critiques)

**Architecture Requirements:**
- **ARCH-3:** CLI Framework Cobra+Viper
- **ARCH-4:** API Framework Chi v5.1+
- **ARCH-9:** Authentication CLI-Backend (Token Statique)
- **ARCH-15:** Structured Logging zerolog

**Dependencies:**
- Story 2.1: Daemon service architecture (PID file, process management)
- Story 2.4: Heartbeat & health monitoring (last_heartbeat field)
- Story 2.7: CLI-Backend communication & authentication
- Story 4.1: Dashboard API endpoints (/api/status endpoint)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- CLI command structure (Cobra)
- Error handling (context wrapping)
- JSON marshaling (snake_case tags)

**External Documentation:**
- [Cobra CLI Framework](https://github.com/spf13/cobra)
- [ANSI Color Codes](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors)
- [jq Manual](https://stedolan.github.io/jq/manual/)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- cmd/botctl/commands/status.go (status command implementation)
- cmd/botctl/commands/status_test.go (unit tests)
- internal/api/types.go (StatusResponse struct)
- internal/api/client.go (API client with GetStatus method)
- internal/cli/formatters.go (human-readable formatter)
- internal/cli/formatters_json.go (JSON formatter)
- internal/cli/utils.go (utility functions: PID, TTY, error checks)
- tests/integration/status_command_test.go (integration tests)
- scripts/test_status.sh (manual testing script)
