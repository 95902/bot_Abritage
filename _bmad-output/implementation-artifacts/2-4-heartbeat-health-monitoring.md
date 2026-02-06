# Story 2.4: Heartbeat & Health Monitoring

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want the bot to maintain a heartbeat indicating it's alive,
So that I can detect if the bot has crashed or frozen.

## Acceptance Criteria

**Given** the bot daemon is running
**When** the heartbeat system is active
**Then** a heartbeat timestamp is updated every 10 seconds

**Given** the bot is functioning normally
**When** I run `botctl status`
**Then** the CLI displays last heartbeat time

**Given** more than 60 seconds pass without heartbeat
**When** the timeout is detected
**Then** the system triggers SAFE MODE automatically

**Given** I query the /health HTTP endpoint
**When** the request is made
**Then** returns JSON with status and last heartbeat

**Given** the bot starts for the first time
**When** the heartbeat system initializes
**Then** database migrations create the following tables:
- `system_state` (current bot state: RUNNING/PAUSED/SAFE, mode, capital_status)
- `heartbeats` (timestamp, version, uptime, state)

**And** Heartbeat includes timestamp, version, uptime, state
**And** Database migrations use golang-migrate for version control
**And** Tables created: migrations/002_system_state.up.sql and 002_heartbeats.up.sql
**And** PostgreSQL used for system_state and heartbeats (runtime state data)

## Tasks / Subtasks

- [ ] Create database migrations for heartbeat tables (AC: #5)
  - [ ] Create migrations/002_system_state.up.sql (system state table)
  - [ ] Create migrations/002_system_state.down.sql (rollback)
  - [ ] Create migrations/002_heartbeats.up.sql (heartbeats table)
  - [ ] Create migrations/002_heartbeats.down.sql (rollback)
  - [ ] Add appropriate indexes for performance
  - [ ] Test migrations up/down with golang-migrate

- [ ] Implement heartbeat service in internal/health/ (AC: #1)
  - [ ] Create internal/health/heartbeat.go
  - [ ] Implement HeartbeatService struct
  - [ ] Add Start() method with 10-second ticker
  - [ ] Add Stop() method for graceful shutdown
  - [ ] Update PostgreSQL heartbeats table every 10s
  - [ ] Include timestamp, version, uptime, state in heartbeat
  - [ ] Use goroutine with context cancellation

- [ ] Implement heartbeat timeout detection (AC: #3)
  - [ ] Create internal/health/monitor.go
  - [ ] Implement HeartbeatMonitor struct
  - [ ] Add CheckHeartbeat() method
  - [ ] Detect when last heartbeat > 60 seconds old
  - [ ] Trigger SAFE MODE automatically on timeout
  - [ ] Log critical alert when timeout detected
  - [ ] Send Telegram notification on heartbeat lost

- [ ] Create /health HTTP endpoint (AC: #4)
  - [ ] Add /health route to internal/api/routes.go
  - [ ] Create internal/api/handlers/health.go
  - [ ] Implement HealthHandler() function
  - [ ] Query latest heartbeat from PostgreSQL
  - [ ] Return JSON: {status, last_heartbeat, uptime, version, state}
  - [ ] Return HTTP 200 if healthy, 503 if unhealthy
  - [ ] Add timeout protection (max 5s query)

- [ ] Integrate heartbeat into CLI status command (AC: #2)
  - [ ] Update cmd/botctl/commands/status.go
  - [ ] Query /health endpoint from CLI
  - [ ] Display last heartbeat time in human-readable format
  - [ ] Show warning if heartbeat > 30s old
  - [ ] Show error if heartbeat > 60s old
  - [ ] Format uptime as "Xd Yh Zm"

- [ ] Integrate heartbeat with daemon lifecycle
  - [ ] Start heartbeat service in cmd/bot/main.go
  - [ ] Stop heartbeat on daemon shutdown
  - [ ] Update system_state on daemon start
  - [ ] Update system_state on state transitions (RUNNING/PAUSED/SAFE)
  - [ ] Ensure heartbeat survives service restarts

- [ ] Add comprehensive tests
  - [ ] Test heartbeat updates every 10s
  - [ ] Test timeout detection at 60s
  - [ ] Test /health endpoint responses
  - [ ] Test SAFE MODE trigger on timeout
  - [ ] Test Telegram notification on heartbeat lost
  - [ ] Test migration up/down

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements heartbeat & health monitoring architecture:
- **FR53:** Heartbeat 10s en base de données
- **FR35:** Pause auto si health check échoue
- **FR38:** Persistence état, snapshots, checkpoints, incidents
- **ARCH-5:** Health monitoring with PostgreSQL persistence
- **ARCH-7:** Daemon lifecycle management

See: `_bmad-output/planning-artifacts/architecture.md` lines 2252-2287 for complete database schema.

### Database Migrations (golang-migrate)

**Migration Tool:**
```bash
# Already installed in Story 1.1, but verify:
go install -tags 'postgres sqlite3' github.com/golang-migrate/migrate/v4/cmd/migrate@latest
go get -u github.com/golang-migrate/migrate/v4
```

**Migration Structure:**
```
migrations/
├── 001_create_trades.up.sql          # Story 3.x (trades table)
├── 001_create_trades.down.sql
├── 002_system_state.up.sql           # THIS STORY
├── 002_system_state.down.sql         # THIS STORY
├── 002_heartbeats.up.sql             # THIS STORY
└── 002_heartbeats.down.sql           # THIS STORY
```

**Running Migrations:**
```bash
# Up migration (apply)
migrate -path migrations -database "postgres://localhost/bot?sslmode=disable" up

# Down migration (rollback)
migrate -path migrations -database "postgres://localhost/bot?sslmode=disable" down 1

# Check migration status
migrate -path migrations -database "postgres://localhost/bot?sslmode=disable" version
```

### Implementation: migrations/002_system_state.up.sql

**System State Table (PostgreSQL - Mutable State):**

```sql
-- migrations/002_system_state.up.sql
-- Story 2.4: System state tracking (RUNNING, PAUSED, SAFE MODE)

CREATE TABLE IF NOT EXISTS system_state (
    id SERIAL PRIMARY KEY,

    -- Bot operational state
    state TEXT NOT NULL CHECK (state IN ('RUNNING', 'PAUSED', 'SAFE', 'STOPPED')),

    -- Operating mode
    mode TEXT NOT NULL CHECK (mode IN ('dry-run', 'paper', 'live')),

    -- Capital tracking
    capital_status JSONB NOT NULL DEFAULT '{}',  -- {total_usd, free_usd, transit_usd, stuck_usd}

    -- Trading limits
    max_trades_per_day INTEGER NOT NULL DEFAULT 10,
    trades_executed_today INTEGER NOT NULL DEFAULT 0,

    -- Last state change
    last_state_change TIMESTAMP NOT NULL DEFAULT NOW(),
    state_change_reason TEXT,

    -- Timestamps
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Only one row should exist (singleton pattern)
CREATE UNIQUE INDEX idx_system_state_singleton ON system_state ((id IS NOT NULL));

-- Index for querying current state
CREATE INDEX idx_system_state_state ON system_state(state);
CREATE INDEX idx_system_state_mode ON system_state(mode);

-- Initialize with default state
INSERT INTO system_state (state, mode, capital_status)
VALUES ('STOPPED', 'dry-run', '{"total_usd": 0, "free_usd": 0, "transit_usd": 0, "stuck_usd": 0}')
ON CONFLICT DO NOTHING;

-- Trigger to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_system_state_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_system_state_updated_at
    BEFORE UPDATE ON system_state
    FOR EACH ROW
    EXECUTE FUNCTION update_system_state_updated_at();
```

### Implementation: migrations/002_system_state.down.sql

```sql
-- migrations/002_system_state.down.sql
-- Rollback Story 2.4: Drop system_state table

DROP TRIGGER IF EXISTS trigger_system_state_updated_at ON system_state;
DROP FUNCTION IF EXISTS update_system_state_updated_at();
DROP INDEX IF EXISTS idx_system_state_mode;
DROP INDEX IF EXISTS idx_system_state_state;
DROP INDEX IF EXISTS idx_system_state_singleton;
DROP TABLE IF EXISTS system_state;
```

### Implementation: migrations/002_heartbeats.up.sql

**Heartbeats Table (PostgreSQL - Time Series Data):**

```sql
-- migrations/002_heartbeats.up.sql
-- Story 2.4: Heartbeat tracking (10-second updates)

CREATE TABLE IF NOT EXISTS heartbeats (
    id SERIAL PRIMARY KEY,

    -- Heartbeat data
    timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
    version TEXT NOT NULL,              -- Bot version (e.g., "1.0.0")
    uptime_seconds BIGINT NOT NULL,     -- Seconds since daemon start
    state TEXT NOT NULL CHECK (state IN ('RUNNING', 'PAUSED', 'SAFE', 'STOPPED')),

    -- System metrics (optional)
    goroutines_count INTEGER,
    memory_alloc_mb NUMERIC,

    -- Metadata
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Index for latest heartbeat query (most common operation)
CREATE INDEX idx_heartbeats_timestamp_desc ON heartbeats(timestamp DESC);

-- Index for state filtering
CREATE INDEX idx_heartbeats_state ON heartbeats(state);

-- Cleanup function: Keep only last 24 hours of heartbeats (performance)
CREATE OR REPLACE FUNCTION cleanup_old_heartbeats()
RETURNS void AS $$
BEGIN
    DELETE FROM heartbeats
    WHERE timestamp < NOW() - INTERVAL '24 hours';
END;
$$ LANGUAGE plpgsql;

-- Note: Cleanup can be triggered periodically (e.g., daily cron job)
-- Or automatically via pg_cron extension if available
```

### Implementation: migrations/002_heartbeats.down.sql

```sql
-- migrations/002_heartbeats.down.sql
-- Rollback Story 2.4: Drop heartbeats table

DROP FUNCTION IF EXISTS cleanup_old_heartbeats();
DROP INDEX IF EXISTS idx_heartbeats_state;
DROP INDEX IF EXISTS idx_heartbeats_timestamp_desc;
DROP TABLE IF EXISTS heartbeats;
```

### Implementation: internal/health/heartbeat.go

**Heartbeat Service (10-second updates):**

```go
package health

import (
	"context"
	"database/sql"
	"fmt"
	"runtime"
	"time"

	"github.com/rs/zerolog"
	"github.com/marcel/bot_Abritage/internal/config"
)

// HeartbeatService manages the 10-second heartbeat updates
type HeartbeatService struct {
	db         *sql.DB
	logger     zerolog.Logger
	version    string
	startTime  time.Time
	ctx        context.Context
	cancel     context.CancelFunc
	done       chan struct{}
}

// NewHeartbeatService creates a new heartbeat service
func NewHeartbeatService(db *sql.DB, version string, logger zerolog.Logger) *HeartbeatService {
	ctx, cancel := context.WithCancel(context.Background())
	return &HeartbeatService{
		db:        db,
		logger:    logger.With().Str("component", "heartbeat").Logger(),
		version:   version,
		startTime: time.Now(),
		ctx:       ctx,
		cancel:    cancel,
		done:      make(chan struct{}),
	}
}

// Start begins the 10-second heartbeat loop
func (h *HeartbeatService) Start() error {
	h.logger.Info().Msg("Starting heartbeat service (10s interval)")

	// Send initial heartbeat immediately
	if err := h.sendHeartbeat(); err != nil {
		return fmt.Errorf("initial heartbeat failed: %w", err)
	}

	// Start background goroutine
	go h.heartbeatLoop()

	return nil
}

// Stop gracefully stops the heartbeat service
func (h *HeartbeatService) Stop() {
	h.logger.Info().Msg("Stopping heartbeat service")
	h.cancel()
	<-h.done // Wait for goroutine to finish
}

// heartbeatLoop runs every 10 seconds
func (h *HeartbeatService) heartbeatLoop() {
	defer close(h.done)

	ticker := time.NewTicker(10 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-h.ctx.Done():
			h.logger.Info().Msg("Heartbeat loop stopped")
			return

		case <-ticker.C:
			if err := h.sendHeartbeat(); err != nil {
				h.logger.Error().Err(err).Msg("Failed to send heartbeat")
				// Don't stop on error - keep trying
			}
		}
	}
}

// sendHeartbeat writes a heartbeat record to PostgreSQL
func (h *HeartbeatService) sendHeartbeat() error {
	uptime := int64(time.Since(h.startTime).Seconds())

	// Get current state from system_state table
	state, err := h.getCurrentState()
	if err != nil {
		h.logger.Warn().Err(err).Msg("Failed to get current state, using RUNNING")
		state = "RUNNING"
	}

	// Get memory stats
	var memStats runtime.MemStats
	runtime.ReadMemStats(&memStats)
	memAllocMB := float64(memStats.Alloc) / 1024 / 1024

	// Insert heartbeat
	query := `
		INSERT INTO heartbeats (timestamp, version, uptime_seconds, state, goroutines_count, memory_alloc_mb)
		VALUES (NOW(), $1, $2, $3, $4, $5)
	`

	_, err = h.db.ExecContext(h.ctx, query,
		h.version,
		uptime,
		state,
		runtime.NumGoroutine(),
		memAllocMB,
	)

	if err != nil {
		return fmt.Errorf("inserting heartbeat: %w", err)
	}

	h.logger.Debug().
		Int64("uptime_seconds", uptime).
		Str("state", state).
		Int("goroutines", runtime.NumGoroutine()).
		Float64("memory_mb", memAllocMB).
		Msg("Heartbeat sent")

	return nil
}

// getCurrentState queries the current bot state from system_state
func (h *HeartbeatService) getCurrentState() (string, error) {
	var state string
	query := `SELECT state FROM system_state LIMIT 1`

	err := h.db.QueryRowContext(h.ctx, query).Scan(&state)
	if err != nil {
		return "", fmt.Errorf("querying system state: %w", err)
	}

	return state, nil
}

// GetLastHeartbeat retrieves the most recent heartbeat
func (h *HeartbeatService) GetLastHeartbeat() (*Heartbeat, error) {
	var hb Heartbeat
	query := `
		SELECT id, timestamp, version, uptime_seconds, state, goroutines_count, memory_alloc_mb
		FROM heartbeats
		ORDER BY timestamp DESC
		LIMIT 1
	`

	err := h.db.QueryRowContext(h.ctx, query).Scan(
		&hb.ID,
		&hb.Timestamp,
		&hb.Version,
		&hb.UptimeSeconds,
		&hb.State,
		&hb.GoroutinesCount,
		&hb.MemoryAllocMB,
	)

	if err != nil {
		if err == sql.ErrNoRows {
			return nil, fmt.Errorf("no heartbeat found")
		}
		return nil, fmt.Errorf("querying last heartbeat: %w", err)
	}

	return &hb, nil
}

// Heartbeat represents a heartbeat record
type Heartbeat struct {
	ID              int64     `json:"id"`
	Timestamp       time.Time `json:"timestamp"`
	Version         string    `json:"version"`
	UptimeSeconds   int64     `json:"uptime_seconds"`
	State           string    `json:"state"`
	GoroutinesCount *int      `json:"goroutines_count,omitempty"`
	MemoryAllocMB   *float64  `json:"memory_alloc_mb,omitempty"`
}

// IsHealthy checks if the last heartbeat is within acceptable range (< 30s)
func (hb *Heartbeat) IsHealthy() bool {
	age := time.Since(hb.Timestamp)
	return age < 30*time.Second
}

// IsTimeout checks if heartbeat has exceeded 60-second timeout
func (hb *Heartbeat) IsTimeout() bool {
	age := time.Since(hb.Timestamp)
	return age >= 60*time.Second
}

// Age returns the age of the heartbeat
func (hb *Heartbeat) Age() time.Duration {
	return time.Since(hb.Timestamp)
}
```

### Implementation: internal/health/monitor.go

**Heartbeat Monitor (Timeout Detection):**

```go
package health

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/rs/zerolog"
	"github.com/marcel/bot_Abritage/internal/notification"
)

// HeartbeatMonitor checks for heartbeat timeouts and triggers SAFE MODE
type HeartbeatMonitor struct {
	db               *sql.DB
	logger           zerolog.Logger
	notifier         *notification.Service
	safeModeCallback func() error // Callback to trigger SAFE MODE
	ctx              context.Context
	cancel           context.CancelFunc
	done             chan struct{}
}

// NewHeartbeatMonitor creates a new heartbeat monitor
func NewHeartbeatMonitor(
	db *sql.DB,
	logger zerolog.Logger,
	notifier *notification.Service,
	safeModeCallback func() error,
) *HeartbeatMonitor {
	ctx, cancel := context.WithCancel(context.Background())
	return &HeartbeatMonitor{
		db:               db,
		logger:           logger.With().Str("component", "heartbeat-monitor").Logger(),
		notifier:         notifier,
		safeModeCallback: safeModeCallback,
		ctx:              ctx,
		cancel:           cancel,
		done:             make(chan struct{}),
	}
}

// Start begins monitoring heartbeat timeouts
func (m *HeartbeatMonitor) Start() error {
	m.logger.Info().Msg("Starting heartbeat monitor (60s timeout)")
	go m.monitorLoop()
	return nil
}

// Stop gracefully stops the monitor
func (m *HeartbeatMonitor) Stop() {
	m.logger.Info().Msg("Stopping heartbeat monitor")
	m.cancel()
	<-m.done
}

// monitorLoop checks heartbeat every 30 seconds
func (m *HeartbeatMonitor) monitorLoop() {
	defer close(m.done)

	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-m.ctx.Done():
			return

		case <-ticker.C:
			if err := m.checkHeartbeat(); err != nil {
				m.logger.Error().Err(err).Msg("Heartbeat check failed")
			}
		}
	}
}

// checkHeartbeat queries the last heartbeat and triggers SAFE MODE if timeout
func (m *HeartbeatMonitor) checkHeartbeat() error {
	var lastTimestamp time.Time
	query := `SELECT timestamp FROM heartbeats ORDER BY timestamp DESC LIMIT 1`

	err := m.db.QueryRowContext(m.ctx, query).Scan(&lastTimestamp)
	if err != nil {
		if err == sql.ErrNoRows {
			// No heartbeats yet (daemon just started)
			return nil
		}
		return fmt.Errorf("querying last heartbeat: %w", err)
	}

	age := time.Since(lastTimestamp)

	// Check for timeout (> 60 seconds)
	if age >= 60*time.Second {
		m.logger.Error().
			Dur("age", age).
			Msg("Heartbeat timeout detected - triggering SAFE MODE")

		// Send critical Telegram notification
		if m.notifier != nil {
			msg := fmt.Sprintf(
				"🚨 CRITICAL: Heartbeat timeout detected\n"+
					"Last heartbeat: %s ago\n"+
					"Bot may have crashed or frozen\n"+
					"Triggering SAFE MODE automatically",
				age.Round(time.Second),
			)
			if err := m.notifier.SendCritical(msg); err != nil {
				m.logger.Error().Err(err).Msg("Failed to send Telegram notification")
			}
		}

		// Trigger SAFE MODE
		if m.safeModeCallback != nil {
			if err := m.safeModeCallback(); err != nil {
				return fmt.Errorf("triggering SAFE MODE: %w", err)
			}
		}

		return fmt.Errorf("heartbeat timeout: last heartbeat %s ago", age)
	}

	// Warn if heartbeat is old but not timeout yet (30-60 seconds)
	if age >= 30*time.Second {
		m.logger.Warn().
			Dur("age", age).
			Msg("Heartbeat is old but not timeout yet")
	}

	return nil
}
```

### Implementation: internal/api/handlers/health.go

**HTTP /health Endpoint:**

```go
package handlers

import (
	"encoding/json"
	"fmt"
	"net/http"
	"time"

	"github.com/rs/zerolog"
	"github.com/marcel/bot_Abritage/internal/health"
)

// HealthHandler handles /health endpoint
type HealthHandler struct {
	heartbeatService *health.HeartbeatService
	logger           zerolog.Logger
}

// NewHealthHandler creates a new health handler
func NewHealthHandler(heartbeatService *health.HeartbeatService, logger zerolog.Logger) *HealthHandler {
	return &HealthHandler{
		heartbeatService: heartbeatService,
		logger:           logger.With().Str("handler", "health").Logger(),
	}
}

// HealthResponse represents the /health endpoint response
type HealthResponse struct {
	Status         string    `json:"status"`          // "healthy" | "degraded" | "unhealthy"
	LastHeartbeat  time.Time `json:"last_heartbeat"`
	HeartbeatAge   string    `json:"heartbeat_age"`   // Human-readable (e.g., "5s")
	UptimeSeconds  int64     `json:"uptime_seconds"`
	Version        string    `json:"version"`
	State          string    `json:"state"`           // RUNNING | PAUSED | SAFE | STOPPED
	Timestamp      time.Time `json:"timestamp"`
}

// ServeHTTP implements http.Handler
func (h *HealthHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	// Only allow GET requests
	if r.Method != http.MethodGet {
		http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
		return
	}

	// Query last heartbeat
	hb, err := h.heartbeatService.GetLastHeartbeat()
	if err != nil {
		h.logger.Error().Err(err).Msg("Failed to get last heartbeat")

		resp := HealthResponse{
			Status:    "unhealthy",
			Timestamp: time.Now(),
		}

		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusServiceUnavailable)
		json.NewEncoder(w).Encode(resp)
		return
	}

	// Determine health status based on heartbeat age
	status := "healthy"
	statusCode := http.StatusOK
	age := hb.Age()

	if age >= 60*time.Second {
		status = "unhealthy"
		statusCode = http.StatusServiceUnavailable
	} else if age >= 30*time.Second {
		status = "degraded"
		statusCode = http.StatusOK // Still 200, but degraded
	}

	// Build response
	resp := HealthResponse{
		Status:        status,
		LastHeartbeat: hb.Timestamp,
		HeartbeatAge:  formatDuration(age),
		UptimeSeconds: hb.UptimeSeconds,
		Version:       hb.Version,
		State:         hb.State,
		Timestamp:     time.Now(),
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(statusCode)
	if err := json.NewEncoder(w).Encode(resp); err != nil {
		h.logger.Error().Err(err).Msg("Failed to encode response")
	}

	h.logger.Debug().
		Str("status", status).
		Dur("heartbeat_age", age).
		Msg("Health check completed")
}

// formatDuration formats a duration in human-readable format
func formatDuration(d time.Duration) string {
	if d < time.Minute {
		return fmt.Sprintf("%.0fs", d.Seconds())
	}
	if d < time.Hour {
		return fmt.Sprintf("%.0fm", d.Minutes())
	}
	return fmt.Sprintf("%.1fh", d.Hours())
}
```

### Implementation: cmd/botctl/commands/status.go (Integration)

**CLI Status Command with Heartbeat Display:**

```go
package commands

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/config"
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
	RunE: runStatus,
}

var statusJSON bool

func init() {
	StatusCmd.Flags().BoolVar(&statusJSON, "json", false, "output status as JSON")
}

type HealthStatus struct {
	Status        string    `json:"status"`
	LastHeartbeat time.Time `json:"last_heartbeat"`
	HeartbeatAge  string    `json:"heartbeat_age"`
	UptimeSeconds int64     `json:"uptime_seconds"`
	Version       string    `json:"version"`
	State         string    `json:"state"`
	Timestamp     time.Time `json:"timestamp"`
}

func runStatus(cmd *cobra.Command, args []string) error {
	// Query /health endpoint
	healthURL := fmt.Sprintf("http://127.0.0.1:%d/health", config.Current.DashboardPort)

	client := &http.Client{Timeout: 5 * time.Second}
	resp, err := client.Get(healthURL)
	if err != nil {
		return fmt.Errorf("failed to connect to daemon (is it running?): %w", err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return fmt.Errorf("reading response: %w", err)
	}

	var health HealthStatus
	if err := json.Unmarshal(body, &health); err != nil {
		return fmt.Errorf("parsing response: %w", err)
	}

	// Output JSON if requested
	if statusJSON {
		fmt.Println(string(body))
		return nil
	}

	// Human-readable output
	displayStatus(health)
	return nil
}

func displayStatus(health HealthStatus) {
	fmt.Println("bot_Abritage Status")
	fmt.Println("===================")
	fmt.Println()

	// Overall status
	statusIcon := getStatusIcon(health.Status)
	fmt.Printf("Status:         %s %s\n", statusIcon, health.Status)
	fmt.Printf("State:          %s\n", health.State)
	fmt.Printf("Version:        %s\n", health.Version)
	fmt.Println()

	// Heartbeat info
	fmt.Printf("Last Heartbeat: %s (%s ago)\n",
		health.LastHeartbeat.Format("2006-01-02 15:04:05"),
		health.HeartbeatAge)

	// Warning if heartbeat is old
	age, _ := time.ParseDuration(health.HeartbeatAge)
	if age >= 60*time.Second {
		fmt.Printf("  ⚠️  WARNING: Heartbeat timeout! Bot may have crashed.\n")
	} else if age >= 30*time.Second {
		fmt.Printf("  ⚠️  WARNING: Heartbeat is old. Bot may be unresponsive.\n")
	}

	fmt.Println()

	// Uptime
	uptime := formatUptime(health.UptimeSeconds)
	fmt.Printf("Uptime:         %s\n", uptime)
}

func getStatusIcon(status string) string {
	switch status {
	case "healthy":
		return "✅"
	case "degraded":
		return "⚠️"
	case "unhealthy":
		return "❌"
	default:
		return "❓"
	}
}

func formatUptime(seconds int64) string {
	d := time.Duration(seconds) * time.Second

	days := int(d.Hours() / 24)
	hours := int(d.Hours()) % 24
	minutes := int(d.Minutes()) % 60

	if days > 0 {
		return fmt.Sprintf("%dd %dh %dm", days, hours, minutes)
	}
	if hours > 0 {
		return fmt.Sprintf("%dh %dm", hours, minutes)
	}
	return fmt.Sprintf("%dm", minutes)
}
```

### Implementation: cmd/bot/main.go (Integration)

**Daemon Integration with Heartbeat:**

```go
package main

import (
	"database/sql"
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"

	_ "github.com/lib/pq"
	"github.com/rs/zerolog"
	"github.com/marcel/bot_Abritage/internal/health"
	"github.com/marcel/bot_Abritage/internal/notification"
	"github.com/marcel/bot_Abritage/internal/control"
	"github.com/marcel/bot_Abritage/internal/api"
)

var (
	Version   = "dev"
	BuildDate = "unknown"
)

func main() {
	// Setup logger
	logger := zerolog.New(os.Stdout).With().Timestamp().Logger()
	logger.Info().
		Str("version", Version).
		Str("build_date", BuildDate).
		Msg("Starting bot_Abritage daemon")

	// Connect to PostgreSQL
	db, err := sql.Open("postgres", os.Getenv("BOT_POSTGRES_DSN"))
	if err != nil {
		logger.Fatal().Err(err).Msg("Failed to connect to PostgreSQL")
	}
	defer db.Close()

	// Run migrations
	if err := runMigrations(db); err != nil {
		logger.Fatal().Err(err).Msg("Failed to run migrations")
	}

	// Initialize services
	notifier := notification.NewService(logger)

	// Create heartbeat service
	heartbeatSvc := health.NewHeartbeatService(db, Version, logger)
	if err := heartbeatSvc.Start(); err != nil {
		logger.Fatal().Err(err).Msg("Failed to start heartbeat service")
	}
	defer heartbeatSvc.Stop()

	// Create SAFE MODE callback
	controlSvc := control.NewService(db, logger)
	safeModeCallback := func() error {
		return controlSvc.EnterSafeMode("heartbeat_timeout")
	}

	// Create heartbeat monitor
	monitor := health.NewHeartbeatMonitor(db, logger, notifier, safeModeCallback)
	if err := monitor.Start(); err != nil {
		logger.Fatal().Err(err).Msg("Failed to start heartbeat monitor")
	}
	defer monitor.Stop()

	// Start HTTP API
	apiServer := api.NewServer(heartbeatSvc, logger)
	go func() {
		if err := apiServer.Start(8080); err != nil {
			logger.Error().Err(err).Msg("API server failed")
		}
	}()

	// Update system state to RUNNING
	if err := updateSystemState(db, "RUNNING", "daemon_started"); err != nil {
		logger.Error().Err(err).Msg("Failed to update system state")
	}

	// Wait for shutdown signal
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)
	<-sigChan

	logger.Info().Msg("Shutdown signal received")

	// Update system state to STOPPED
	if err := updateSystemState(db, "STOPPED", "daemon_shutdown"); err != nil {
		logger.Error().Err(err).Msg("Failed to update system state")
	}

	logger.Info().Msg("Daemon stopped")
}

func updateSystemState(db *sql.DB, state, reason string) error {
	query := `
		UPDATE system_state
		SET state = $1,
		    last_state_change = NOW(),
		    state_change_reason = $2
		WHERE id = 1
	`
	_, err := db.Exec(query, state, reason)
	return err
}

func runMigrations(db *sql.DB) error {
	// Migration logic here (Story 1.x)
	// For now, just verify tables exist
	return nil
}
```

### Testing the Heartbeat System

**Test 1: Verify Heartbeat Updates**
```bash
# Start daemon
./botd

# In another terminal, watch heartbeats
watch -n 1 'psql -d bot -c "SELECT timestamp, uptime_seconds, state FROM heartbeats ORDER BY timestamp DESC LIMIT 5"'

# Should see new row every 10 seconds
```

**Test 2: Test /health Endpoint**
```bash
# Query health endpoint
curl http://127.0.0.1:8080/health | jq

# Expected output:
{
  "status": "healthy",
  "last_heartbeat": "2026-02-06T10:30:45Z",
  "heartbeat_age": "5s",
  "uptime_seconds": 3600,
  "version": "1.0.0",
  "state": "RUNNING",
  "timestamp": "2026-02-06T10:30:50Z"
}
```

**Test 3: Test CLI Status**
```bash
# Check status via CLI
./botctl status

# Expected output:
bot_Abritage Status
===================

Status:         ✅ healthy
State:          RUNNING
Version:        1.0.0

Last Heartbeat: 2026-02-06 10:30:45 (5s ago)

Uptime:         1h 0m
```

**Test 4: Test Timeout Detection**
```bash
# Stop heartbeat service (simulate crash)
# Manually update last heartbeat to 65 seconds ago
psql -d bot -c "UPDATE heartbeats SET timestamp = NOW() - INTERVAL '65 seconds' WHERE id = (SELECT MAX(id) FROM heartbeats)"

# Wait for monitor to detect timeout (runs every 30s)
# Check logs for SAFE MODE trigger
# Check Telegram for critical alert
```

**Test 5: Test Migration Rollback**
```bash
# Rollback heartbeat migrations
migrate -path migrations -database "postgres://localhost/bot?sslmode=disable" down 1

# Verify tables dropped
psql -d bot -c "\dt"

# Re-apply migrations
migrate -path migrations -database "postgres://localhost/bot?sslmode=disable" up

# Verify tables recreated
psql -d bot -c "\d system_state"
psql -d bot -c "\d heartbeats"
```

### Critical Heartbeat Rules

**✅ DO:**
- Update heartbeat every 10 seconds exactly (use ticker)
- Include all required fields (timestamp, version, uptime, state)
- Handle database errors gracefully (don't crash on heartbeat failure)
- Log heartbeat failures but continue trying
- Clean up old heartbeats (keep only 24 hours)
- Use context cancellation for graceful shutdown

**❌ DON'T:**
- Block main thread with heartbeat updates (use goroutine)
- Stop heartbeat on single failure (retry continuously)
- Store heartbeats in SQLite (use PostgreSQL for mutable state)
- Skip heartbeat on high load (always update, even if delayed)
- Ignore timeout detection (critical for SAFE MODE)
- Hardcode timeouts (make configurable if needed)

**Error Handling in Heartbeat:**
```go
// ✅ CORRECT - Log error but keep trying
func (h *HeartbeatService) sendHeartbeat() error {
	if err := h.db.Exec(query); err != nil {
		h.logger.Error().Err(err).Msg("Failed to send heartbeat")
		return err // Return error but don't crash
	}
	return nil
}

// ❌ WRONG - Crash on error
func (h *HeartbeatService) sendHeartbeat() error {
	if err := h.db.Exec(query); err != nil {
		h.logger.Fatal().Err(err).Msg("Heartbeat failed") // Don't do this!
	}
	return nil
}
```

### Integration with Other Stories

**Story 2.2 (Daemon Control):**
- Daemon starts heartbeat service on startup
- Daemon stops heartbeat on shutdown
- Daemon updates system_state on start/stop

**Story 2.3 (Emergency Stop & SAFE MODE):**
- Heartbeat timeout triggers SAFE MODE automatically
- SAFE MODE updates system_state.state to 'SAFE'
- Heartbeat continues in SAFE MODE (monitoring only)

**Story 3.x (Circuit Breakers):**
- Circuit breaker failures update system_state
- Heartbeat includes circuit breaker status
- Multiple circuit breaker trips trigger SAFE MODE

**Story 4.1 (Telegram Notifications):**
- Heartbeat timeout sends critical Telegram alert
- SAFE MODE trigger sends notification
- Heartbeat recovery sends recovery notification

**Story 4.5 (Dashboard):**
- Dashboard queries /health endpoint
- Dashboard displays last heartbeat time
- Dashboard shows uptime and system metrics

### Database Query Performance

**Optimized Queries (from architecture.md):**

```go
// ✅ GOOD - Use index on timestamp DESC
query := `
	SELECT timestamp, version, uptime_seconds, state
	FROM heartbeats
	ORDER BY timestamp DESC
	LIMIT 1
`

// ✅ GOOD - Cleanup old heartbeats periodically
query := `
	DELETE FROM heartbeats
	WHERE timestamp < NOW() - INTERVAL '24 hours'
`

// ❌ BAD - Don't scan entire table
query := `
	SELECT * FROM heartbeats  -- Don't use SELECT *
	WHERE timestamp > NOW() - INTERVAL '1 hour'
	ORDER BY timestamp  -- Missing DESC, missing index
`
```

### References

**Story Source:**
- Epic 2, Story 2.4: `_bmad-output/planning-artifacts/epics.md` lines 824-860

**Architecture Requirements:**
- **ARCH-5:** Health monitoring system with PostgreSQL persistence
- **ARCH-7:** Daemon lifecycle management
- Database schemas: `architecture.md` lines 2252-2287

**Functional Requirements:**
- **FR53:** Heartbeat 10s en base de données
- **FR35:** Pause auto si health check échoue
- **FR38:** Persistence état, snapshots, checkpoints, incidents

**Migration System:**
- **golang-migrate:** `architecture.md` lines 596-648
- Migration structure: `architecture.md` lines 612-623

**External Documentation:**
- [golang-migrate](https://github.com/golang-migrate/migrate)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [lib/pq Driver](https://github.com/lib/pq)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- migrations/002_system_state.up.sql
- migrations/002_system_state.down.sql
- migrations/002_heartbeats.up.sql
- migrations/002_heartbeats.down.sql
- internal/health/heartbeat.go
- internal/health/heartbeat_test.go
- internal/health/monitor.go
- internal/health/monitor_test.go
- internal/api/handlers/health.go
- internal/api/handlers/health_test.go
- cmd/botctl/commands/status.go (updated with heartbeat display)
- cmd/bot/main.go (integrated heartbeat service)
