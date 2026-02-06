# Story 2.2: CLI Control Commands (Start/Stop/Pause/Resume)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want CLI commands to control the bot lifecycle,
So that I can start, stop, pause, and resume trading easily.

## Acceptance Criteria

**Given** the daemon is not running
**When** I run `botctl start`
**Then** the daemon starts and displays success message with PID

**Given** the daemon is running
**When** I run `botctl stop`
**Then** the daemon shuts down gracefully within 5 seconds
**And** all in-flight operations complete before shutdown
**And** the PID file is removed

**Given** the bot is trading
**When** I run `botctl pause`
**Then** trading stops immediately but monitoring continues
**And** the bot state changes to PAUSED

**Given** the bot is paused
**When** I run `botctl resume`
**Then** trading resumes and state changes to RUNNING

**And** All commands provide immediate feedback (<1s response time)
**And** Commands communicate via HTTP API on localhost:8080
**And** Commands validate daemon is running via PID file check
**And** Appropriate error messages are shown for invalid states (e.g., start when already running)

## Tasks / Subtasks

- [ ] Create HTTP API client for daemon communication (AC: #6)
  - [ ] Create `internal/client/daemon.go` with HTTP client
  - [ ] Implement connection to localhost:8080
  - [ ] Add authentication token header (BOT_AUTH_TOKEN)
  - [ ] Add timeout configuration (5s default)
  - [ ] Implement error handling for connection failures

- [ ] Implement PID file utilities (AC: #6)
  - [ ] Create `pkg/daemon/pid.go` with PID management
  - [ ] Implement ReadPID() - read PID from ~/.bot-abritage/bot.pid
  - [ ] Implement ValidatePID() - check if process exists
  - [ ] Implement RemovePID() - cleanup PID file
  - [ ] Handle missing/stale PID file scenarios

- [ ] Implement start command (AC: #1)
  - [ ] Update `cmd/botctl/commands/start.go` with full implementation
  - [ ] Check if daemon already running (PID file exists + process alive)
  - [ ] Send POST /api/v1/control/start to daemon
  - [ ] Handle response and display PID
  - [ ] Validate immediate feedback (<1s)
  - [ ] Add CLI flags: --dry-run, --max-trades, --max-amount
  - [ ] Error handling: daemon not responding, already started

- [ ] Implement stop command (AC: #2)
  - [ ] Update `cmd/botctl/commands/stop.go` with full implementation
  - [ ] Check daemon is running (PID validation)
  - [ ] Send POST /api/v1/control/stop to daemon
  - [ ] Wait for graceful shutdown confirmation (max 5s)
  - [ ] Verify PID file removed
  - [ ] Display shutdown confirmation
  - [ ] Error handling: daemon not running, shutdown timeout

- [ ] Implement pause command (AC: #3)
  - [ ] Update `cmd/botctl/commands/pause.go` with full implementation
  - [ ] Validate daemon is running
  - [ ] Send POST /api/v1/control/pause to daemon
  - [ ] Confirm state transition to PAUSED
  - [ ] Display pause confirmation
  - [ ] Error handling: daemon not running, already paused

- [ ] Implement resume command (AC: #4)
  - [ ] Update `cmd/botctl/commands/resume.go` with full implementation
  - [ ] Validate daemon is running
  - [ ] Send POST /api/v1/control/resume to daemon
  - [ ] Confirm state transition to RUNNING
  - [ ] Display resume confirmation
  - [ ] Error handling: daemon not running, not paused

- [ ] Create daemon HTTP API endpoints (AC: #6)
  - [ ] Create `internal/api/control.go` with control endpoints
  - [ ] Implement POST /api/v1/control/start handler
  - [ ] Implement POST /api/v1/control/stop handler
  - [ ] Implement POST /api/v1/control/pause handler
  - [ ] Implement POST /api/v1/control/resume handler
  - [ ] Add token authentication middleware
  - [ ] Return JSON responses with state information

- [ ] Implement state management in daemon (AC: #3, #4)
  - [ ] Create `internal/state/manager.go` with state machine
  - [ ] Define states: STOPPED, STARTING, RUNNING, PAUSED, STOPPING
  - [ ] Implement GetState() method
  - [ ] Implement SetState() with transition validation
  - [ ] Add state change event channels
  - [ ] Persist state to PostgreSQL

- [ ] Implement graceful shutdown (AC: #2)
  - [ ] Create `internal/shutdown/manager.go`
  - [ ] Implement shutdown coordinator
  - [ ] Wait for in-flight trades to complete (max 5s)
  - [ ] Stop price monitoring
  - [ ] Close database connections
  - [ ] Remove PID file
  - [ ] Log shutdown completion

- [ ] Add comprehensive error handling (AC: #7)
  - [ ] Daemon not running errors
  - [ ] Connection timeout errors
  - [ ] Invalid state transition errors
  - [ ] Authentication failures
  - [ ] Network errors with retry logic

- [ ] Create integration tests
  - [ ] Test start command (daemon not running → running)
  - [ ] Test stop command (graceful shutdown)
  - [ ] Test pause/resume workflow
  - [ ] Test error scenarios (already running, not running, etc.)
  - [ ] Test PID file management
  - [ ] Test HTTP API communication

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements control commands architecture:
- **ARCH-9:** Authentication CLI-Backend (Token Statique, HTTP Header validation)
- **ARCH-16:** Daemon Management (systemd integration prepared)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context for cancellation)
- **FR28:** Start service via `botctl start`
- **FR30:** Pause trading via `botctl pause`
- **FR31:** Resume trading via `botctl resume`

See: `_bmad-output/planning-artifacts/architecture.md` and `epics.md` lines 763-794.

### File Structure

```
cmd/botctl/commands/
├── start.go              # Start daemon command
├── stop.go               # Stop daemon command
├── pause.go              # Pause trading command
└── resume.go             # Resume trading command

internal/client/
└── daemon.go             # HTTP client for daemon API

internal/api/
├── control.go            # Control endpoints (start/stop/pause/resume)
├── middleware.go         # Auth middleware
└── types.go              # API request/response types

internal/state/
├── manager.go            # State machine manager
├── types.go              # State definitions
└── persistence.go        # State persistence to DB

internal/shutdown/
└── manager.go            # Graceful shutdown coordinator

pkg/daemon/
├── pid.go                # PID file management
└── process.go            # Process validation utilities
```

### PID File Management

**Location:**
```
~/.bot-abritage/bot.pid
```

**Implementation: pkg/daemon/pid.go**

```go
package daemon

import (
	"fmt"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"
)

const (
	PIDFileName = "bot.pid"
	ConfigDir   = ".bot-abritage"
)

// GetPIDFilePath returns the full path to PID file
func GetPIDFilePath() (string, error) {
	homeDir, err := os.UserHomeDir()
	if err != nil {
		return "", fmt.Errorf("getting home directory: %w", err)
	}
	return filepath.Join(homeDir, ConfigDir, PIDFileName), nil
}

// WritePID writes the process ID to PID file
func WritePID(pid int) error {
	pidPath, err := GetPIDFilePath()
	if err != nil {
		return err
	}

	// Create config directory if not exists
	configDir := filepath.Dir(pidPath)
	if err := os.MkdirAll(configDir, 0755); err != nil {
		return fmt.Errorf("creating config directory: %w", err)
	}

	// Write PID to file
	if err := os.WriteFile(pidPath, []byte(fmt.Sprintf("%d", pid)), 0644); err != nil {
		return fmt.Errorf("writing PID file: %w", err)
	}

	return nil
}

// ReadPID reads the process ID from PID file
func ReadPID() (int, error) {
	pidPath, err := GetPIDFilePath()
	if err != nil {
		return 0, err
	}

	data, err := os.ReadFile(pidPath)
	if err != nil {
		if os.IsNotExist(err) {
			return 0, fmt.Errorf("daemon not running (PID file not found)")
		}
		return 0, fmt.Errorf("reading PID file: %w", err)
	}

	pid, err := strconv.Atoi(strings.TrimSpace(string(data)))
	if err != nil {
		return 0, fmt.Errorf("invalid PID file format: %w", err)
	}

	return pid, nil
}

// RemovePID removes the PID file
func RemovePID() error {
	pidPath, err := GetPIDFilePath()
	if err != nil {
		return err
	}

	if err := os.Remove(pidPath); err != nil && !os.IsNotExist(err) {
		return fmt.Errorf("removing PID file: %w", err)
	}

	return nil
}

// IsProcessRunning checks if a process with given PID is running
func IsProcessRunning(pid int) bool {
	// Send signal 0 to check if process exists
	// This doesn't actually send a signal, just checks permission
	process, err := os.FindProcess(pid)
	if err != nil {
		return false
	}

	// On Unix, FindProcess always succeeds, so we need to send signal 0
	err = process.Signal(syscall.Signal(0))
	return err == nil
}

// IsDaemonRunning checks if daemon is currently running
func IsDaemonRunning() (bool, int, error) {
	pid, err := ReadPID()
	if err != nil {
		return false, 0, err
	}

	if !IsProcessRunning(pid) {
		// Stale PID file
		_ = RemovePID()
		return false, 0, fmt.Errorf("daemon not running (stale PID file)")
	}

	return true, pid, nil
}
```

### HTTP API Client

**Implementation: internal/client/daemon.go**

```go
package client

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"time"
)

const (
	DefaultBaseURL = "http://127.0.0.1:8080"
	DefaultTimeout = 5 * time.Second
	AuthHeader     = "X-Bot-Auth-Token"
)

// DaemonClient is HTTP client for daemon API
type DaemonClient struct {
	baseURL    string
	httpClient *http.Client
	authToken  string
}

// NewDaemonClient creates a new daemon API client
func NewDaemonClient() *DaemonClient {
	return &DaemonClient{
		baseURL: DefaultBaseURL,
		httpClient: &http.Client{
			Timeout: DefaultTimeout,
		},
		authToken: os.Getenv("BOT_AUTH_TOKEN"),
	}
}

// ControlRequest represents a control command request
type ControlRequest struct {
	Command string `json:"command"`
}

// ControlResponse represents a control command response
type ControlResponse struct {
	Success bool   `json:"success"`
	Message string `json:"message"`
	State   string `json:"state,omitempty"`
	PID     int    `json:"pid,omitempty"`
}

// ErrorResponse represents an API error response
type ErrorResponse struct {
	Error   string `json:"error"`
	Code    string `json:"code,omitempty"`
	Details string `json:"details,omitempty"`
}

// doRequest performs HTTP request with authentication
func (c *DaemonClient) doRequest(ctx context.Context, method, path string, body interface{}) (*http.Response, error) {
	var reqBody io.Reader
	if body != nil {
		jsonData, err := json.Marshal(body)
		if err != nil {
			return nil, fmt.Errorf("marshaling request body: %w", err)
		}
		reqBody = bytes.NewBuffer(jsonData)
	}

	req, err := http.NewRequestWithContext(ctx, method, c.baseURL+path, reqBody)
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Add authentication header
	if c.authToken != "" {
		req.Header.Set(AuthHeader, c.authToken)
	}
	req.Header.Set("Content-Type", "application/json")

	resp, err := c.httpClient.Do(req)
	if err != nil {
		return nil, fmt.Errorf("daemon not responding (is it running?): %w", err)
	}

	return resp, nil
}

// parseResponse parses HTTP response into struct
func parseResponse(resp *http.Response, v interface{}) error {
	defer resp.Body.Close()

	if resp.StatusCode >= 400 {
		var errResp ErrorResponse
		if err := json.NewDecoder(resp.Body).Decode(&errResp); err != nil {
			return fmt.Errorf("HTTP %d: failed to decode error response", resp.StatusCode)
		}
		return fmt.Errorf("daemon error: %s", errResp.Error)
	}

	if err := json.NewDecoder(resp.Body).Decode(v); err != nil {
		return fmt.Errorf("decoding response: %w", err)
	}

	return nil
}

// Start sends start command to daemon
func (c *DaemonClient) Start(ctx context.Context) (*ControlResponse, error) {
	resp, err := c.doRequest(ctx, http.MethodPost, "/api/v1/control/start", nil)
	if err != nil {
		return nil, err
	}

	var result ControlResponse
	if err := parseResponse(resp, &result); err != nil {
		return nil, err
	}

	return &result, nil
}

// Stop sends stop command to daemon
func (c *DaemonClient) Stop(ctx context.Context) (*ControlResponse, error) {
	resp, err := c.doRequest(ctx, http.MethodPost, "/api/v1/control/stop", nil)
	if err != nil {
		return nil, err
	}

	var result ControlResponse
	if err := parseResponse(resp, &result); err != nil {
		return nil, err
	}

	return &result, nil
}

// Pause sends pause command to daemon
func (c *DaemonClient) Pause(ctx context.Context) (*ControlResponse, error) {
	resp, err := c.doRequest(ctx, http.MethodPost, "/api/v1/control/pause", nil)
	if err != nil {
		return nil, err
	}

	var result ControlResponse
	if err := parseResponse(resp, &result); err != nil {
		return nil, err
	}

	return &result, nil
}

// Resume sends resume command to daemon
func (c *DaemonClient) Resume(ctx context.Context) (*ControlResponse, error) {
	resp, err := c.doRequest(ctx, http.MethodPost, "/api/v1/control/resume", nil)
	if err != nil {
		return nil, err
	}

	var result ControlResponse
	if err := parseResponse(resp, &result); err != nil {
		return nil, err
	}

	return &result, nil
}

// GetStatus queries current daemon status
func (c *DaemonClient) GetStatus(ctx context.Context) (*ControlResponse, error) {
	resp, err := c.doRequest(ctx, http.MethodGet, "/api/v1/status", nil)
	if err != nil {
		return nil, err
	}

	var result ControlResponse
	if err := parseResponse(resp, &result); err != nil {
		return nil, err
	}

	return &result, nil
}
```

### State Management

**Implementation: internal/state/manager.go**

```go
package state

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// BotState represents the current state of the bot
type BotState string

const (
	StateStopped  BotState = "STOPPED"
	StateStarting BotState = "STARTING"
	StateRunning  BotState = "RUNNING"
	StatePaused   BotState = "PAUSED"
	StateStopping BotState = "STOPPING"
)

// StateChange represents a state transition event
type StateChange struct {
	From      BotState
	To        BotState
	Timestamp time.Time
	Reason    string
}

// Manager manages bot state transitions
type Manager struct {
	mu            sync.RWMutex
	currentState  BotState
	stateChangeCh chan StateChange
	persistence   *Persistence // DB persistence
}

// NewManager creates a new state manager
func NewManager(persistence *Persistence) *Manager {
	return &Manager{
		currentState:  StateStopped,
		stateChangeCh: make(chan StateChange, 10),
		persistence:   persistence,
	}
}

// GetState returns the current state
func (m *Manager) GetState() BotState {
	m.mu.RLock()
	defer m.mu.RUnlock()
	return m.currentState
}

// SetState transitions to a new state
func (m *Manager) SetState(ctx context.Context, newState BotState, reason string) error {
	m.mu.Lock()
	defer m.mu.Unlock()

	oldState := m.currentState

	// Validate state transition
	if err := m.validateTransition(oldState, newState); err != nil {
		return err
	}

	// Update state
	m.currentState = newState

	// Create state change event
	change := StateChange{
		From:      oldState,
		To:        newState,
		Timestamp: time.Now(),
		Reason:    reason,
	}

	// Log state change
	log.Info().
		Str("from", string(oldState)).
		Str("to", string(newState)).
		Str("reason", reason).
		Msg("state transition")

	// Persist to database
	if m.persistence != nil {
		if err := m.persistence.SaveState(ctx, newState); err != nil {
			log.Error().Err(err).Msg("failed to persist state")
			// Don't fail state transition on persistence error
		}
	}

	// Notify listeners (non-blocking)
	select {
	case m.stateChangeCh <- change:
	default:
		log.Warn().Msg("state change channel full, dropping event")
	}

	return nil
}

// validateTransition validates if state transition is allowed
func (m *Manager) validateTransition(from, to BotState) error {
	// Define valid transitions
	validTransitions := map[BotState][]BotState{
		StateStopped:  {StateStarting},
		StateStarting: {StateRunning, StateStopped},
		StateRunning:  {StatePaused, StateStopping},
		StatePaused:   {StateRunning, StateStopping},
		StateStopping: {StateStopped},
	}

	allowed, ok := validTransitions[from]
	if !ok {
		return fmt.Errorf("invalid state: %s", from)
	}

	for _, valid := range allowed {
		if valid == to {
			return nil
		}
	}

	return fmt.Errorf("invalid state transition: %s -> %s", from, to)
}

// StateChanges returns channel for state change events
func (m *Manager) StateChanges() <-chan StateChange {
	return m.stateChangeCh
}

// Close closes the state manager
func (m *Manager) Close() {
	close(m.stateChangeCh)
}
```

**Implementation: internal/state/persistence.go**

```go
package state

import (
	"context"
	"database/sql"
	"fmt"
	"time"
)

// Persistence handles state persistence to database
type Persistence struct {
	db *sql.DB
}

// NewPersistence creates a new persistence layer
func NewPersistence(db *sql.DB) *Persistence {
	return &Persistence{db: db}
}

// SaveState persists current state to database
func (p *Persistence) SaveState(ctx context.Context, state BotState) error {
	query := `
		INSERT INTO bot_state (state, updated_at)
		VALUES ($1, $2)
		ON CONFLICT (id) DO UPDATE
		SET state = EXCLUDED.state, updated_at = EXCLUDED.updated_at
	`

	_, err := p.db.ExecContext(ctx, query, state, time.Now())
	if err != nil {
		return fmt.Errorf("saving state: %w", err)
	}

	return nil
}

// LoadState loads persisted state from database
func (p *Persistence) LoadState(ctx context.Context) (BotState, error) {
	query := `SELECT state FROM bot_state ORDER BY updated_at DESC LIMIT 1`

	var state string
	err := p.db.QueryRowContext(ctx, query).Scan(&state)
	if err != nil {
		if err == sql.ErrNoRows {
			return StateStopped, nil // Default to stopped
		}
		return "", fmt.Errorf("loading state: %w", err)
	}

	return BotState(state), nil
}
```

### CLI Command Implementations

**Implementation: cmd/botctl/commands/start.go**

```go
package commands

import (
	"context"
	"fmt"
	"os"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/client"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

var StartCmd = &cobra.Command{
	Use:   "start",
	Short: "Start the bot daemon",
	Long: `Start the bot_Abritage daemon service in the background.

The daemon will:
  - Load configuration from config.yaml
  - Validate API credentials
  - Begin monitoring price spreads
  - Execute trades according to configured limits

The daemon runs on localhost:8080 and writes its PID to ~/.bot-abritage/bot.pid`,
	RunE: runStart,
}

var (
	startDryRun    bool
	startMaxTrades int
	startMaxAmount int
)

func init() {
	StartCmd.Flags().BoolVar(&startDryRun, "dry-run", false, "force dry-run mode (no real trades)")
	StartCmd.Flags().IntVar(&startMaxTrades, "max-trades", 0, "override max_trades_per_day")
	StartCmd.Flags().IntVar(&startMaxAmount, "max-amount", 0, "override max_amount_per_trade_usd")
}

func runStart(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	// Check if daemon is already running
	running, pid, err := daemon.IsDaemonRunning()
	if err == nil && running {
		return fmt.Errorf("daemon already running (PID: %d)", pid)
	}

	// Create daemon client
	apiClient := client.NewDaemonClient()

	// Send start command
	resp, err := apiClient.Start(ctx)
	if err != nil {
		return fmt.Errorf("failed to start daemon: %w", err)
	}

	if !resp.Success {
		return fmt.Errorf("daemon start failed: %s", resp.Message)
	}

	// Display success message
	fmt.Printf("✓ Daemon started successfully\n")
	fmt.Printf("  PID: %d\n", resp.PID)
	fmt.Printf("  State: %s\n", resp.State)
	fmt.Printf("\nUse 'botctl status' to monitor the bot.\n")
	fmt.Printf("Use 'botctl stop' to stop the daemon.\n")

	return nil
}
```

**Implementation: cmd/botctl/commands/stop.go**

```go
package commands

import (
	"context"
	"fmt"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/client"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

var StopCmd = &cobra.Command{
	Use:   "stop",
	Short: "Stop the bot daemon",
	Long: `Stop the bot_Abritage daemon gracefully.

The daemon will:
  - Complete any in-flight operations
  - Close database connections
  - Remove PID file
  - Shutdown within 5 seconds

If the daemon doesn't respond, use 'botctl emergency-stop' instead.`,
	RunE: runStop,
}

func runStop(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Check if daemon is running
	running, pid, err := daemon.IsDaemonRunning()
	if err != nil || !running {
		return fmt.Errorf("daemon not running")
	}

	fmt.Printf("Stopping daemon (PID: %d)...\n", pid)

	// Create daemon client
	apiClient := client.NewDaemonClient()

	// Send stop command
	resp, err := apiClient.Stop(ctx)
	if err != nil {
		return fmt.Errorf("failed to stop daemon: %w", err)
	}

	if !resp.Success {
		return fmt.Errorf("daemon stop failed: %s", resp.Message)
	}

	// Wait for daemon to stop (check PID file removed)
	deadline := time.Now().Add(5 * time.Second)
	for time.Now().Before(deadline) {
		if _, err := daemon.ReadPID(); err != nil {
			// PID file removed, daemon stopped
			fmt.Printf("✓ Daemon stopped successfully\n")
			return nil
		}
		time.Sleep(100 * time.Millisecond)
	}

	// Timeout
	fmt.Printf("⚠ Daemon did not stop within 5 seconds\n")
	fmt.Printf("  PID file may still exist. Use 'botctl emergency-stop' if needed.\n")

	return nil
}
```

**Implementation: cmd/botctl/commands/pause.go**

```go
package commands

import (
	"context"
	"fmt"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/client"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

var PauseCmd = &cobra.Command{
	Use:   "pause",
	Short: "Pause trading (monitoring continues)",
	Long: `Pause the bot's trading activities immediately.

When paused:
  - All trading stops immediately
  - Price monitoring continues
  - Dashboard remains accessible
  - Daemon keeps running

Use 'botctl resume' to resume trading.`,
	RunE: runPause,
}

func runPause(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	// Check if daemon is running
	running, _, err := daemon.IsDaemonRunning()
	if err != nil || !running {
		return fmt.Errorf("daemon not running (use 'botctl start' first)")
	}

	// Create daemon client
	apiClient := client.NewDaemonClient()

	// Send pause command
	resp, err := apiClient.Pause(ctx)
	if err != nil {
		return fmt.Errorf("failed to pause trading: %w", err)
	}

	if !resp.Success {
		return fmt.Errorf("pause failed: %s", resp.Message)
	}

	// Display success message
	fmt.Printf("✓ Trading paused\n")
	fmt.Printf("  State: %s\n", resp.State)
	fmt.Printf("\nMonitoring continues. Use 'botctl resume' to resume trading.\n")

	return nil
}
```

**Implementation: cmd/botctl/commands/resume.go**

```go
package commands

import (
	"context"
	"fmt"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/client"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

var ResumeCmd = &cobra.Command{
	Use:   "resume",
	Short: "Resume trading after pause",
	Long: `Resume trading activities after being paused.

The bot will:
  - Resume monitoring for arbitrage opportunities
  - Begin executing trades according to configured limits
  - Transition from PAUSED to RUNNING state

Use 'botctl pause' to pause trading again.`,
	RunE: runResume,
}

func runResume(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	// Check if daemon is running
	running, _, err := daemon.IsDaemonRunning()
	if err != nil || !running {
		return fmt.Errorf("daemon not running (use 'botctl start' first)")
	}

	// Create daemon client
	apiClient := client.NewDaemonClient()

	// Send resume command
	resp, err := apiClient.Resume(ctx)
	if err != nil {
		return fmt.Errorf("failed to resume trading: %w", err)
	}

	if !resp.Success {
		return fmt.Errorf("resume failed: %s", resp.Message)
	}

	// Display success message
	fmt.Printf("✓ Trading resumed\n")
	fmt.Printf("  State: %s\n", resp.State)
	fmt.Printf("\nBot is now actively trading. Use 'botctl pause' to pause.\n")

	return nil
}
```

### Daemon HTTP API Endpoints

**Implementation: internal/api/control.go**

```go
package api

import (
	"encoding/json"
	"net/http"
	"os"

	"github.com/go-chi/chi/v5"
	"github.com/rs/zerolog/log"
	"github.com/marcel/bot_Abritage/internal/state"
)

// ControlHandler handles lifecycle control commands
type ControlHandler struct {
	stateManager *state.Manager
}

// NewControlHandler creates a new control handler
func NewControlHandler(stateManager *state.Manager) *ControlHandler {
	return &ControlHandler{
		stateManager: stateManager,
	}
}

// RegisterRoutes registers control endpoints
func (h *ControlHandler) RegisterRoutes(r chi.Router) {
	r.Post("/api/v1/control/start", h.handleStart)
	r.Post("/api/v1/control/stop", h.handleStop)
	r.Post("/api/v1/control/pause", h.handlePause)
	r.Post("/api/v1/control/resume", h.handleResume)
	r.Get("/api/v1/status", h.handleStatus)
}

// ControlResponse represents a control command response
type ControlResponse struct {
	Success bool   `json:"success"`
	Message string `json:"message"`
	State   string `json:"state,omitempty"`
	PID     int    `json:"pid,omitempty"`
}

// ErrorResponse represents an error response
type ErrorResponse struct {
	Error   string `json:"error"`
	Code    string `json:"code,omitempty"`
	Details string `json:"details,omitempty"`
}

// respondJSON sends JSON response
func respondJSON(w http.ResponseWriter, statusCode int, data interface{}) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(statusCode)
	if err := json.NewEncoder(w).Encode(data); err != nil {
		log.Error().Err(err).Msg("failed to encode JSON response")
	}
}

// respondError sends error response
func respondError(w http.ResponseWriter, statusCode int, message string) {
	respondJSON(w, statusCode, ErrorResponse{Error: message})
}

// handleStart handles POST /api/v1/control/start
func (h *ControlHandler) handleStart(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	currentState := h.stateManager.GetState()
	if currentState != state.StateStopped {
		respondError(w, http.StatusConflict, "daemon already running")
		return
	}

	// Transition to STARTING, then RUNNING
	if err := h.stateManager.SetState(ctx, state.StateStarting, "start command received"); err != nil {
		respondError(w, http.StatusInternalServerError, err.Error())
		return
	}

	// TODO: Story 2.4 - Actually start trading engine, price monitor, etc.

	if err := h.stateManager.SetState(ctx, state.StateRunning, "daemon started"); err != nil {
		respondError(w, http.StatusInternalServerError, err.Error())
		return
	}

	respondJSON(w, http.StatusOK, ControlResponse{
		Success: true,
		Message: "daemon started",
		State:   string(state.StateRunning),
		PID:     os.Getpid(),
	})
}

// handleStop handles POST /api/v1/control/stop
func (h *ControlHandler) handleStop(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	currentState := h.stateManager.GetState()
	if currentState == state.StateStopped {
		respondError(w, http.StatusConflict, "daemon not running")
		return
	}

	// Transition to STOPPING
	if err := h.stateManager.SetState(ctx, state.StateStopping, "stop command received"); err != nil {
		respondError(w, http.StatusInternalServerError, err.Error())
		return
	}

	// TODO: Story 2.4 - Trigger graceful shutdown
	// For now, just transition to STOPPED
	if err := h.stateManager.SetState(ctx, state.StateStopped, "daemon stopped"); err != nil {
		respondError(w, http.StatusInternalServerError, err.Error())
		return
	}

	respondJSON(w, http.StatusOK, ControlResponse{
		Success: true,
		Message: "daemon stopping",
		State:   string(state.StateStopped),
	})
}

// handlePause handles POST /api/v1/control/pause
func (h *ControlHandler) handlePause(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	currentState := h.stateManager.GetState()
	if currentState != state.StateRunning {
		respondError(w, http.StatusConflict, "can only pause when running")
		return
	}

	if err := h.stateManager.SetState(ctx, state.StatePaused, "pause command received"); err != nil {
		respondError(w, http.StatusInternalServerError, err.Error())
		return
	}

	// TODO: Story 2.4 - Signal trading engine to pause

	respondJSON(w, http.StatusOK, ControlResponse{
		Success: true,
		Message: "trading paused",
		State:   string(state.StatePaused),
	})
}

// handleResume handles POST /api/v1/control/resume
func (h *ControlHandler) handleResume(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	currentState := h.stateManager.GetState()
	if currentState != state.StatePaused {
		respondError(w, http.StatusConflict, "can only resume when paused")
		return
	}

	if err := h.stateManager.SetState(ctx, state.StateRunning, "resume command received"); err != nil {
		respondError(w, http.StatusInternalServerError, err.Error())
		return
	}

	// TODO: Story 2.4 - Signal trading engine to resume

	respondJSON(w, http.StatusOK, ControlResponse{
		Success: true,
		Message: "trading resumed",
		State:   string(state.StateRunning),
	})
}

// handleStatus handles GET /api/v1/status
func (h *ControlHandler) handleStatus(w http.ResponseWriter, r *http.Request) {
	currentState := h.stateManager.GetState()

	respondJSON(w, http.StatusOK, ControlResponse{
		Success: true,
		Message: "status ok",
		State:   string(currentState),
		PID:     os.Getpid(),
	})
}
```

**Implementation: internal/api/middleware.go**

```go
package api

import (
	"net/http"
	"os"

	"github.com/rs/zerolog/log"
)

const AuthHeader = "X-Bot-Auth-Token"

// AuthMiddleware validates authentication token
func AuthMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token := r.Header.Get(AuthHeader)
		expectedToken := os.Getenv("BOT_AUTH_TOKEN")

		// Skip auth for health checks
		if r.URL.Path == "/health" {
			next.ServeHTTP(w, r)
			return
		}

		if expectedToken == "" {
			log.Warn().Msg("BOT_AUTH_TOKEN not set, authentication disabled")
			next.ServeHTTP(w, r)
			return
		}

		if token == "" {
			respondError(w, http.StatusUnauthorized, "missing authentication token")
			return
		}

		if token != expectedToken {
			log.Warn().
				Str("remote_addr", r.RemoteAddr).
				Str("path", r.URL.Path).
				Msg("authentication failed")
			respondError(w, http.StatusUnauthorized, "invalid authentication token")
			return
		}

		next.ServeHTTP(w, r)
	})
}
```

### Graceful Shutdown

**Implementation: internal/shutdown/manager.go**

```go
package shutdown

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

// Manager coordinates graceful shutdown
type Manager struct {
	shutdownCh chan struct{}
	doneCh     chan struct{}
	once       sync.Once
	timeout    time.Duration
}

// NewManager creates a new shutdown manager
func NewManager(timeout time.Duration) *Manager {
	return &Manager{
		shutdownCh: make(chan struct{}),
		doneCh:     make(chan struct{}),
		timeout:    timeout,
	}
}

// Shutdown initiates graceful shutdown
func (m *Manager) Shutdown() {
	m.once.Do(func() {
		close(m.shutdownCh)
	})
}

// ShutdownChan returns channel that closes on shutdown
func (m *Manager) ShutdownChan() <-chan struct{} {
	return m.shutdownCh
}

// Wait waits for shutdown to complete or timeout
func (m *Manager) Wait() error {
	select {
	case <-m.doneCh:
		return nil
	case <-time.After(m.timeout):
		return fmt.Errorf("shutdown timeout after %s", m.timeout)
	}
}

// Done signals that shutdown is complete
func (m *Manager) Done() {
	close(m.doneCh)
}

// Coordinator coordinates shutdown of all services
type Coordinator struct {
	manager     *Manager
	cleanupFns  []func(context.Context) error
	cleanupMu   sync.Mutex
}

// NewCoordinator creates a new shutdown coordinator
func NewCoordinator(timeout time.Duration) *Coordinator {
	return &Coordinator{
		manager:    NewManager(timeout),
		cleanupFns: make([]func(context.Context) error, 0),
	}
}

// Register registers a cleanup function
func (c *Coordinator) Register(fn func(context.Context) error) {
	c.cleanupMu.Lock()
	defer c.cleanupMu.Unlock()
	c.cleanupFns = append(c.cleanupFns, fn)
}

// Shutdown executes all cleanup functions
func (c *Coordinator) Shutdown(ctx context.Context) error {
	log.Info().Msg("initiating graceful shutdown")

	c.manager.Shutdown()

	// Execute cleanup functions in reverse order
	c.cleanupMu.Lock()
	fns := make([]func(context.Context) error, len(c.cleanupFns))
	copy(fns, c.cleanupFns)
	c.cleanupMu.Unlock()

	var wg sync.WaitGroup
	errCh := make(chan error, len(fns))

	for i := len(fns) - 1; i >= 0; i-- {
		wg.Add(1)
		go func(fn func(context.Context) error) {
			defer wg.Done()
			if err := fn(ctx); err != nil {
				errCh <- err
			}
		}(fns[i])
	}

	wg.Wait()
	close(errCh)

	// Collect errors
	var errors []error
	for err := range errCh {
		errors = append(errors, err)
	}

	// Remove PID file
	if err := daemon.RemovePID(); err != nil {
		log.Error().Err(err).Msg("failed to remove PID file")
		errors = append(errors, err)
	}

	c.manager.Done()

	if len(errors) > 0 {
		log.Error().Int("count", len(errors)).Msg("shutdown completed with errors")
		return fmt.Errorf("shutdown errors: %v", errors)
	}

	log.Info().Msg("graceful shutdown completed")
	return nil
}

// Wait waits for shutdown to complete
func (c *Coordinator) Wait() error {
	return c.manager.Wait()
}
```

### Database Migration for State Table

**Migration: migrations/003_bot_state.up.sql**

```sql
-- Bot state table for persisting current state
CREATE TABLE IF NOT EXISTS bot_state (
    id INTEGER PRIMARY KEY DEFAULT 1,
    state TEXT NOT NULL,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT state_singleton CHECK (id = 1)
);

-- Index on updated_at for latest state queries
CREATE INDEX idx_bot_state_updated_at ON bot_state(updated_at DESC);

-- Initial state
INSERT INTO bot_state (id, state, updated_at)
VALUES (1, 'STOPPED', CURRENT_TIMESTAMP)
ON CONFLICT (id) DO NOTHING;
```

**Migration: migrations/003_bot_state.down.sql**

```sql
DROP INDEX IF EXISTS idx_bot_state_updated_at;
DROP TABLE IF EXISTS bot_state;
```

### Integration Tests

**Test: tests/integration/control_commands_test.go**

```go
package integration_test

import (
	"context"
	"os"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
	"github.com/marcel/bot_Abritage/internal/client"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

func TestControlCommands(t *testing.T) {
	// Setup: Start test daemon
	// This assumes you have a test daemon running on localhost:8080
	// In real implementation, you'd start the daemon programmatically

	t.Run("Start Command", func(t *testing.T) {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		apiClient := client.NewDaemonClient()

		// Clean up PID file if exists
		_ = daemon.RemovePID()

		// Start daemon
		resp, err := apiClient.Start(ctx)
		require.NoError(t, err)
		assert.True(t, resp.Success)
		assert.Equal(t, "RUNNING", resp.State)
		assert.NotZero(t, resp.PID)

		// Verify PID file created
		pid, err := daemon.ReadPID()
		require.NoError(t, err)
		assert.Equal(t, resp.PID, pid)
	})

	t.Run("Pause Command", func(t *testing.T) {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		apiClient := client.NewDaemonClient()

		// Pause trading
		resp, err := apiClient.Pause(ctx)
		require.NoError(t, err)
		assert.True(t, resp.Success)
		assert.Equal(t, "PAUSED", resp.State)
	})

	t.Run("Resume Command", func(t *testing.T) {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		apiClient := client.NewDaemonClient()

		// Resume trading
		resp, err := apiClient.Resume(ctx)
		require.NoError(t, err)
		assert.True(t, resp.Success)
		assert.Equal(t, "RUNNING", resp.State)
	})

	t.Run("Stop Command", func(t *testing.T) {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()

		apiClient := client.NewDaemonClient()

		// Stop daemon
		resp, err := apiClient.Stop(ctx)
		require.NoError(t, err)
		assert.True(t, resp.Success)

		// Wait for PID file removal
		time.Sleep(1 * time.Second)

		// Verify PID file removed
		_, err = daemon.ReadPID()
		assert.Error(t, err)
	})

	t.Run("Error: Start When Already Running", func(t *testing.T) {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		apiClient := client.NewDaemonClient()

		// Start first time
		_, err := apiClient.Start(ctx)
		require.NoError(t, err)

		// Try to start again
		_, err = apiClient.Start(ctx)
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "already running")
	})

	t.Run("Error: Pause When Not Running", func(t *testing.T) {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		apiClient := client.NewDaemonClient()

		// Stop daemon first
		_, _ = apiClient.Stop(ctx)
		time.Sleep(1 * time.Second)

		// Try to pause
		_, err := apiClient.Pause(ctx)
		assert.Error(t, err)
	})
}

func TestPIDFileManagement(t *testing.T) {
	t.Run("Write and Read PID", func(t *testing.T) {
		testPID := 12345

		err := daemon.WritePID(testPID)
		require.NoError(t, err)

		pid, err := daemon.ReadPID()
		require.NoError(t, err)
		assert.Equal(t, testPID, pid)

		// Cleanup
		_ = daemon.RemovePID()
	})

	t.Run("Remove PID File", func(t *testing.T) {
		testPID := 12345
		_ = daemon.WritePID(testPID)

		err := daemon.RemovePID()
		require.NoError(t, err)

		_, err = daemon.ReadPID()
		assert.Error(t, err)
	})

	t.Run("Stale PID Detection", func(t *testing.T) {
		// Write a PID that doesn't exist
		testPID := 99999
		_ = daemon.WritePID(testPID)

		running := daemon.IsProcessRunning(testPID)
		assert.False(t, running)

		// Cleanup
		_ = daemon.RemovePID()
	})
}
```

### Testing Instructions

**Manual Testing Workflow:**

```bash
# 1. Build the CLI and daemon
make build

# 2. Generate auth token
export BOT_AUTH_TOKEN=$(openssl rand -hex 16)
echo "BOT_AUTH_TOKEN=$BOT_AUTH_TOKEN" > .env

# 3. Start the daemon (in background)
./bot &

# 4. Test start command
./botctl start
# Expected: ✓ Daemon started successfully, PID: XXXX, State: RUNNING

# 5. Verify PID file created
cat ~/.bot-abritage/bot.pid
# Expected: PID number

# 6. Test pause command
./botctl pause
# Expected: ✓ Trading paused, State: PAUSED

# 7. Test status (Story 4.5 dependency)
./botctl status
# Expected: State: PAUSED

# 8. Test resume command
./botctl resume
# Expected: ✓ Trading resumed, State: RUNNING

# 9. Test stop command
./botctl stop
# Expected: ✓ Daemon stopped successfully

# 10. Verify PID file removed
cat ~/.bot-abritage/bot.pid
# Expected: File not found error

# 11. Test error: start when already running
./botctl start
./botctl start  # Should fail
# Expected: Error: daemon already running

# 12. Test error: pause when not running
./botctl stop
./botctl pause
# Expected: Error: daemon not running
```

**Unit Tests:**

```bash
# Run all tests
go test ./...

# Run with coverage
go test -v -race -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# Run integration tests
go test -v ./tests/integration/...

# Run specific test
go test -v -run TestControlCommands ./tests/integration/
```

**Performance Testing:**

```bash
# Test immediate feedback (<1s requirement)
time ./botctl start
# Expected: real time < 1.0s

time ./botctl pause
# Expected: real time < 1.0s

time ./botctl resume
# Expected: real time < 1.0s

time ./botctl stop
# Expected: real time < 6.0s (5s graceful + 1s network)
```

### Error Handling Matrix

| Scenario | Command | Expected Error | HTTP Status |
|----------|---------|----------------|-------------|
| Daemon not running | `botctl stop` | "daemon not running" | N/A (CLI error) |
| Daemon not running | `botctl pause` | "daemon not running" | N/A (CLI error) |
| Daemon not running | `botctl resume` | "daemon not running" | N/A (CLI error) |
| Already running | `botctl start` | "daemon already running" | 409 Conflict |
| Not paused | `botctl resume` | "can only resume when paused" | 409 Conflict |
| Not running | `botctl pause` | "can only pause when running" | 409 Conflict |
| Invalid auth token | Any command | "invalid authentication token" | 401 Unauthorized |
| Missing auth token | Any command | "missing authentication token" | 401 Unauthorized |
| Daemon timeout | Any command | "daemon not responding" | N/A (network error) |
| Shutdown timeout | `botctl stop` | "shutdown timeout after 5s" | N/A (CLI warning) |

### State Transition Diagram

```
         ┌─────────────┐
         │   STOPPED   │
         └──────┬──────┘
                │
          [start command]
                │
                v
         ┌─────────────┐
         │  STARTING   │
         └──────┬──────┘
                │
         [initialization complete]
                │
                v
         ┌─────────────┐
    ┌───►│   RUNNING   │◄───┐
    │    └──────┬──────┘    │
    │           │            │
    │    [pause command]     │
    │           │            │
    │           v       [resume command]
    │    ┌─────────────┐    │
    │    │   PAUSED    │────┘
    │    └──────┬──────┘
    │           │
    │    [stop command]
    │           │
    │           v
    │    ┌─────────────┐
    │    │  STOPPING   │
    │    └──────┬──────┘
    │           │
    │    [cleanup complete]
    │           │
    └───────────┘

Valid transitions:
- STOPPED → STARTING (start)
- STARTING → RUNNING (init complete)
- RUNNING → PAUSED (pause)
- PAUSED → RUNNING (resume)
- RUNNING → STOPPING (stop)
- PAUSED → STOPPING (stop)
- STOPPING → STOPPED (cleanup done)
```

### Security Considerations

**Authentication Token (ARCH-9):**
- Token must be ≥32 characters random
- Stored in .env file (never in code/config.yaml)
- Sent via HTTP header `X-Bot-Auth-Token`
- Validated on every API request (except /health)

**Generate Token:**
```bash
# Generate secure random token
openssl rand -hex 16  # 32 characters

# Or use Go
go run -c 'import "crypto/rand"; import "encoding/hex"; b := make([]byte, 16); rand.Read(b); fmt.Println(hex.EncodeToString(b))'
```

**Localhost Binding (NFR-SEC-4):**
- API MUST bind to 127.0.0.1 ONLY
- NEVER bind to 0.0.0.0 or public interface
- Prevents external network access

```go
// ✅ CORRECT
http.ListenAndServe("127.0.0.1:8080", router)

// ❌ WRONG - Security breach!
http.ListenAndServe("0.0.0.0:8080", router)
http.ListenAndServe(":8080", router)  // Binds to all interfaces
```

### Critical Go Patterns (MUST FOLLOW)

**Context Propagation:**
```go
// ✅ CORRECT - Context with timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

resp, err := apiClient.Start(ctx)
```

**Error Wrapping:**
```go
// ✅ CORRECT - Wrapped error with context
if err != nil {
    return fmt.Errorf("starting daemon: %w", err)
}

// ❌ WRONG - No context
if err != nil {
    return err
}
```

**JSON Naming (snake_case):**
```go
// ✅ CORRECT
type ControlResponse struct {
    Success bool   `json:"success"`
    State   string `json:"state"`
    PID     int    `json:"pid"`
}

// ❌ WRONG - camelCase breaks conventions
type ControlResponse struct {
    Success bool   `json:"Success"`
    State   string `json:"State"`
}
```

**Structured Logging:**
```go
// ✅ CORRECT - Structured logging
log.Info().
    Str("command", "start").
    Int("pid", pid).
    Msg("daemon started")

// ❌ WRONG - Unstructured
log.Printf("Daemon started with PID %d", pid)
```

### Dependencies

**Required from Story 1.1:**
- ✅ Go module initialized
- ✅ Project structure created
- ✅ Cobra CLI framework installed
- ✅ Chi router installed
- ✅ zerolog installed

**New Dependencies (none - all already installed)**

### Performance Requirements

**From NFR-PERF:**
- All commands must respond <1s (NFR: immediate feedback)
- Graceful shutdown must complete ≤5s (AC: #2)
- API timeout: 5s default
- PID file operations: <100ms

**Benchmarks:**
```bash
# Command response time
time ./botctl start   # Target: <1.0s
time ./botctl pause   # Target: <1.0s
time ./botctl resume  # Target: <1.0s
time ./botctl stop    # Target: <6.0s (5s grace + overhead)

# API endpoint latency
curl -X POST http://127.0.0.1:8080/api/v1/control/pause  # Target: <100ms
```

### References

**Story Source:**
- Epic 2, Story 2.2: `_bmad-output/planning-artifacts/epics.md` lines 763-794

**Architecture Requirements:**
- **ARCH-9:** Authentication CLI-Backend (Token Statique, HTTP Header)
- **ARCH-16:** Daemon Management (systemd Type=notify)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)
- **ARCH-11:** API Error Handling (HTTP Status Codes + JSON)

**Functional Requirements:**
- **FR28:** Start service via `botctl start`
- **FR30:** Pause trading via `botctl pause`
- **FR31:** Resume trading via `botctl resume`
- **FR50:** Daemon local long-running
- **FR52:** PID file persistence

**Non-Functional Requirements:**
- **NFR-SEC-4:** Bind 127.0.0.1 only (never external)
- **NFR-PERF-2:** Dashboard/API response <1s
- **NFR-REL-2:** Graceful shutdown ≤5s

**Project Context:**
- Critical rules: `_bmad-output/project-context.md`
- Go patterns, error handling, security anti-patterns

**External Documentation:**
- [Chi Router Middleware](https://github.com/go-chi/chi#middlewares)
- [Go Context Package](https://pkg.go.dev/context)
- [Graceful Shutdown Pattern](https://medium.com/honestbee-tw-engineer/gracefully-shutdown-in-go-http-server-5f5e6b83da5a)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_

**CLI Commands:**
- cmd/botctl/commands/start.go
- cmd/botctl/commands/stop.go
- cmd/botctl/commands/pause.go
- cmd/botctl/commands/resume.go

**Client Library:**
- internal/client/daemon.go

**API Handlers:**
- internal/api/control.go
- internal/api/middleware.go
- internal/api/types.go

**State Management:**
- internal/state/manager.go
- internal/state/types.go
- internal/state/persistence.go

**Shutdown Coordinator:**
- internal/shutdown/manager.go

**Daemon Utilities:**
- pkg/daemon/pid.go
- pkg/daemon/process.go

**Database Migrations:**
- migrations/003_bot_state.up.sql
- migrations/003_bot_state.down.sql

**Tests:**
- tests/integration/control_commands_test.go
- pkg/daemon/pid_test.go
- internal/client/daemon_test.go
- internal/state/manager_test.go

**Total: ~18 files**
