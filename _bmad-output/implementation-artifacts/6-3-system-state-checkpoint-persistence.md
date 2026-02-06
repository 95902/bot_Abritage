# Story 6.3: System State & Checkpoint Persistence

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want current system state persisted,
So that the bot can recover correctly after restart.

## Acceptance Criteria

**Given** the bot is running
**When** state changes occur
**Then** system_state table is updated with: state (RUNNING/PAUSED/SAFE), mode (dry-run/live), trades_today, last_state_change

**Given** the bot crashes
**When** it restarts
**Then** state is loaded from database
**And** if state was RUNNING, bot resumes in PAUSED mode for safety

**Given** checkpoints are created
**When** critical operations complete
**Then** checkpoint records include: checkpoint_id, timestamp, state_snapshot_json

## Tasks / Subtasks

- [ ] Design system state persistence architecture (AC: #1)
  - [ ] Create `internal/state/system_state.go`
  - [ ] Define SystemState struct (state, mode, trades_today, capital_status)
  - [ ] Define state constants (RUNNING, PAUSED, SAFE, ERROR)
  - [ ] Define mode constants (dry-run, paper, live)
  - [ ] Document state transitions
  - [ ] Design state validation rules
  - [ ] Plan concurrency-safe access patterns

- [ ] Create system_state table structure (AC: #1)
  - [ ] Ensure migrations/002_system_state.up.sql exists
  - [ ] Verify table schema: id (PK), state, mode, trades_today, capital_status, last_heartbeat, updated_at
  - [ ] Add indexes for performance (state, updated_at)
  - [ ] Ensure down migration exists
  - [ ] Document table structure
  - [ ] Add PostgreSQL-specific optimizations

- [ ] Implement SystemState struct (AC: #1)
  - [ ] Create internal/state/types.go
  - [ ] Define SystemState with JSON/DB tags
  - [ ] Implement BotState enum (RUNNING, PAUSED, SAFE, ERROR)
  - [ ] Implement TradingMode enum (dry-run, paper, live)
  - [ ] Add validation methods (IsValid(), Validate())
  - [ ] Add state transition methods (CanTransitionTo())
  - [ ] Add helper methods (IsRunning(), IsPaused(), IsSafe())
  - [ ] Document all state values and transitions

- [ ] Create system state repository (AC: #1)
  - [ ] Create `internal/state/repository.go`
  - [ ] Implement StateRepository interface
  - [ ] Define methods: GetState(), UpdateState(), SaveCheckpoint()
  - [ ] Use sqlc for type-safe queries
  - [ ] Implement connection pooling
  - [ ] Handle PostgreSQL-specific features
  - [ ] Add transaction support
  - [ ] Document repository interface

- [ ] Implement state persistence operations (AC: #1)
  - [ ] Implement GetCurrentState() → SystemState
  - [ ] Implement UpdateState(state SystemState) error
  - [ ] Implement IncrementTradesCount() error
  - [ ] Implement UpdateMode(mode string) error
  - [ ] Implement UpdateCapitalStatus(status string) error
  - [ ] Use prepared statements for performance
  - [ ] Add retry logic for transient DB errors
  - [ ] Log all state changes

- [ ] Create sqlc queries for system_state (AC: #1)
  - [ ] Create queries/system_state.sql
  - [ ] Define GetSystemState query (-- name: GetSystemState :one)
  - [ ] Define UpsertSystemState query (-- name: UpsertSystemState :exec)
  - [ ] Define UpdateBotState query (-- name: UpdateBotState :exec)
  - [ ] Define IncrementTradesCount query (-- name: IncrementTradesCount :exec)
  - [ ] Define UpdateTradingMode query (-- name: UpdateTradingMode :exec)
  - [ ] Generate Go code with sqlc generate
  - [ ] Test generated code compiles

- [ ] Implement state change tracking (AC: #1)
  - [ ] Track state transitions (RUNNING → PAUSED, etc.)
  - [ ] Log state changes with timestamp
  - [ ] Record state change reason
  - [ ] Create state_changes audit table (optional)
  - [ ] Track who/what triggered change
  - [ ] Expose state change history via API
  - [ ] Add state change notifications

- [ ] Implement safe state recovery on restart (AC: #2)
  - [ ] Create `internal/state/recovery.go`
  - [ ] Implement LoadStateOnStartup() function
  - [ ] Check if previous state exists in DB
  - [ ] If state was RUNNING → transition to PAUSED
  - [ ] If state was PAUSED → remain PAUSED
  - [ ] If state was SAFE → remain SAFE
  - [ ] If state was ERROR → transition to SAFE
  - [ ] Log recovery decision with rationale
  - [ ] Create incident record for unexpected shutdown

- [ ] Implement startup state validation (AC: #2)
  - [ ] Validate loaded state is consistent
  - [ ] Check state timestamp is recent (<10 min)
  - [ ] Validate trades_today count is reasonable
  - [ ] Check capital_status is valid
  - [ ] Verify mode matches configuration
  - [ ] Reset stale state if validation fails
  - [ ] Log validation results
  - [ ] Create alert on validation failure

- [ ] Create checkpoint system architecture (AC: #3)
  - [ ] Create `internal/state/checkpoint.go`
  - [ ] Define Checkpoint struct
  - [ ] Define checkpoint types (PRE_TRADE, POST_TRADE, HOURLY, etc.)
  - [ ] Implement checkpoint creation logic
  - [ ] Design checkpoint storage (table vs files)
  - [ ] Plan checkpoint retention policy
  - [ ] Document checkpoint use cases

- [ ] Create checkpoints table structure (AC: #3)
  - [ ] Create migrations/006_checkpoints.up.sql
  - [ ] Define table: id (PK), checkpoint_id (UUID), type, timestamp, state_snapshot_json
  - [ ] Add additional_data_json for extensibility
  - [ ] Add indexes (timestamp, type)
  - [ ] Ensure JSONB type for PostgreSQL
  - [ ] Create down migration
  - [ ] Document checkpoint schema

- [ ] Implement checkpoint creation (AC: #3)
  - [ ] Implement CreateCheckpoint(type, snapshot) error
  - [ ] Capture complete system state snapshot
  - [ ] Include: bot_state, mode, trades_count, balances, active_limits
  - [ ] Serialize snapshot to JSON
  - [ ] Store checkpoint in database
  - [ ] Generate unique checkpoint_id (UUID)
  - [ ] Log checkpoint creation
  - [ ] Handle serialization errors

- [ ] Implement checkpoint types (AC: #3)
  - [ ] PRE_TRADE: Before executing any trade
  - [ ] POST_TRADE: After trade completes
  - [ ] HOURLY: Regular hourly snapshots
  - [ ] DAILY: Daily state summary
  - [ ] SAFE_MODE: When entering SAFE MODE
  - [ ] MANUAL: User-triggered checkpoint
  - [ ] Add metadata for each checkpoint type
  - [ ] Document when each type is created

- [ ] Implement checkpoint retrieval (AC: #3)
  - [ ] Implement GetCheckpoint(checkpointID) (Checkpoint, error)
  - [ ] Implement ListCheckpoints(type, limit) ([]Checkpoint, error)
  - [ ] Implement GetLatestCheckpoint(type) (Checkpoint, error)
  - [ ] Parse JSON snapshot into SystemState
  - [ ] Validate checkpoint data integrity
  - [ ] Handle missing/corrupted checkpoints
  - [ ] Add checkpoint query API endpoints

- [ ] Create sqlc queries for checkpoints (AC: #3)
  - [ ] Create queries/checkpoints.sql
  - [ ] Define InsertCheckpoint query (-- name: InsertCheckpoint :exec)
  - [ ] Define GetCheckpoint query (-- name: GetCheckpoint :one)
  - [ ] Define ListCheckpoints query (-- name: ListCheckpoints :many)
  - [ ] Define GetLatestCheckpoint query (-- name: GetLatestCheckpoint :one)
  - [ ] Define DeleteOldCheckpoints query (-- name: DeleteOldCheckpoints :exec)
  - [ ] Generate Go code with sqlc generate
  - [ ] Test generated code

- [ ] Implement checkpoint retention policy
  - [ ] Keep all PRE_TRADE and POST_TRADE checkpoints for 90 days
  - [ ] Keep HOURLY checkpoints for 7 days
  - [ ] Keep DAILY checkpoints for 30 days
  - [ ] Keep SAFE_MODE checkpoints indefinitely
  - [ ] Implement automatic cleanup (background goroutine)
  - [ ] Run cleanup daily at 3 AM
  - [ ] Log cleanup operations
  - [ ] Track cleanup metrics

- [ ] Integrate state persistence with bot lifecycle (AC: #1, #2)
  - [ ] Update bot startup to load state
  - [ ] Update bot shutdown to persist state
  - [ ] Update trade execution to update trades_today
  - [ ] Update mode changes to persist mode
  - [ ] Update SAFE MODE activation to persist state
  - [ ] Update PAUSED/RUNNING transitions to persist state
  - [ ] Ensure atomic state updates
  - [ ] Handle concurrent state updates

- [ ] Implement state synchronization
  - [ ] Create in-memory state cache
  - [ ] Synchronize cache with database every 10s
  - [ ] Handle cache invalidation
  - [ ] Resolve conflicts (DB vs cache)
  - [ ] Use database as source of truth
  - [ ] Add cache hit/miss metrics
  - [ ] Ensure consistency on failures

- [ ] Add state concurrency protection (AC: #1)
  - [ ] Use sync.RWMutex for in-memory state
  - [ ] Use PostgreSQL row locking for DB updates
  - [ ] Implement optimistic locking (version field)
  - [ ] Handle concurrent update conflicts
  - [ ] Retry on lock timeout
  - [ ] Log lock contention
  - [ ] Test race conditions with `go test -race`

- [ ] Create state validation logic (AC: #1, #2)
  - [ ] Validate state enum values
  - [ ] Validate mode enum values
  - [ ] Validate trades_today is non-negative
  - [ ] Validate capital_status format
  - [ ] Validate state transitions are legal
  - [ ] Reject invalid state updates
  - [ ] Log validation failures
  - [ ] Return detailed validation errors

- [ ] Implement state change logging (AC: #1)
  - [ ] Log all state transitions (INFO level)
  - [ ] Include: old_state, new_state, reason, timestamp
  - [ ] Log trades_today increments
  - [ ] Log mode changes
  - [ ] Log capital_status changes
  - [ ] Use structured logging (zerolog)
  - [ ] Add state change to audit trail
  - [ ] Create state change events

- [ ] Create state API endpoints (AC: #1)
  - [ ] GET /api/state → current system state
  - [ ] POST /api/state/transition → manual state transition
  - [ ] GET /api/state/history → recent state changes
  - [ ] GET /api/checkpoints → list checkpoints
  - [ ] GET /api/checkpoints/:id → get checkpoint details
  - [ ] POST /api/checkpoints → create manual checkpoint
  - [ ] Require authentication for all endpoints
  - [ ] Add rate limiting

- [ ] Implement state monitoring and metrics
  - [ ] Track state uptime (time in each state)
  - [ ] Track state transition frequency
  - [ ] Track trades_today counter
  - [ ] Track checkpoint creation rate
  - [ ] Expose metrics via /metrics endpoint
  - [ ] Add Prometheus counters/gauges
  - [ ] Create alerting rules
  - [ ] Monitor state consistency

- [ ] Create comprehensive unit tests for system state
  - [ ] Test SystemState struct validation
  - [ ] Test BotState enum values
  - [ ] Test TradingMode enum values
  - [ ] Test state transition validation
  - [ ] Test GetCurrentState()
  - [ ] Test UpdateState()
  - [ ] Test IncrementTradesCount()
  - [ ] Test concurrent state updates
  - [ ] Test state serialization/deserialization
  - [ ] Test invalid state rejection

- [ ] Create unit tests for checkpoint system
  - [ ] Test Checkpoint struct creation
  - [ ] Test checkpoint serialization
  - [ ] Test CreateCheckpoint()
  - [ ] Test GetCheckpoint()
  - [ ] Test ListCheckpoints()
  - [ ] Test GetLatestCheckpoint()
  - [ ] Test checkpoint retention policy
  - [ ] Test checkpoint cleanup
  - [ ] Test corrupted checkpoint handling
  - [ ] Test checkpoint JSON parsing

- [ ] Create unit tests for state recovery
  - [ ] Test LoadStateOnStartup() with RUNNING state
  - [ ] Test LoadStateOnStartup() with PAUSED state
  - [ ] Test LoadStateOnStartup() with SAFE state
  - [ ] Test LoadStateOnStartup() with no previous state
  - [ ] Test state validation on load
  - [ ] Test stale state handling
  - [ ] Test state reset on validation failure
  - [ ] Test concurrent startup (race conditions)

- [ ] Create integration tests with database
  - [ ] Test full state persistence flow
  - [ ] Test state load on restart
  - [ ] Test checkpoint creation and retrieval
  - [ ] Test state transitions with DB
  - [ ] Test concurrent state updates
  - [ ] Test transaction rollback on errors
  - [ ] Test PostgreSQL connection failures
  - [ ] Test database recovery scenarios

- [ ] Create integration tests for recovery scenarios
  - [ ] Test bot crash during trade execution
  - [ ] Test bot crash during state transition
  - [ ] Test bot restart after unclean shutdown
  - [ ] Test state recovery with corrupted data
  - [ ] Test checkpoint-based recovery
  - [ ] Test recovery from multiple checkpoints
  - [ ] Test recovery priority (checkpoint vs state table)
  - [ ] Document recovery procedures

- [ ] Implement health check integration
  - [ ] Include state in health check response
  - [ ] Check state table connectivity
  - [ ] Check last state update timestamp
  - [ ] Detect stale state (>1 minute)
  - [ ] Report state consistency issues
  - [ ] Add state-specific health metrics
  - [ ] Fail health check if state unavailable

- [ ] Create state migration utilities
  - [ ] Script to migrate state from old format
  - [ ] Script to reset state to initial values
  - [ ] Script to fix corrupted state
  - [ ] Script to export state for backup
  - [ ] Script to import state from backup
  - [ ] Document migration procedures
  - [ ] Test migration scripts

- [ ] Update dashboard to display system state
  - [ ] Show current bot state (RUNNING/PAUSED/SAFE)
  - [ ] Show current trading mode (dry-run/paper/live)
  - [ ] Show trades_today counter
  - [ ] Show capital_status
  - [ ] Show last state change timestamp
  - [ ] Show recent checkpoints
  - [ ] Add manual checkpoint trigger button
  - [ ] Color-code state (green/orange/red/grey)

- [ ] Update CLI to display system state
  - [ ] Add state details to `botctl status`
  - [ ] Show state in `botctl status --json`
  - [ ] Add `botctl state` command for detailed state
  - [ ] Add `botctl checkpoint` command to create checkpoint
  - [ ] Add `botctl checkpoint list` to list checkpoints
  - [ ] Add `botctl checkpoint restore` to restore from checkpoint
  - [ ] Add `botctl state reset` to reset state (admin only)

- [ ] Add Telegram notifications for state changes
  - [ ] Notify on state transition (RUNNING → PAUSED)
  - [ ] Notify on mode change (dry-run → live)
  - [ ] Notify on SAFE MODE activation
  - [ ] Notify on unexpected state recovery
  - [ ] Include state details in notifications
  - [ ] Rate limit state notifications (1/minute)
  - [ ] Format notifications clearly

- [ ] Update documentation
  - [ ] Document system state architecture
  - [ ] Document state transition rules
  - [ ] Document checkpoint system
  - [ ] Document recovery procedures
  - [ ] Document state API endpoints
  - [ ] Document CLI state commands
  - [ ] Create troubleshooting guide for state issues
  - [ ] Document best practices for state management

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements system state and checkpoint persistence:
- **FR38:** Persistence état, snapshots, checkpoints, incidents
- **FR39:** Consultation directe SQLite forensics (Note: system_state uses PostgreSQL)
- **FR52:** Persistence PID fichier local
- **FR53:** Heartbeat 10s en base de données
- **NFR-REL-2:** Auto-restart ≤30s, intervention humaine ≤24h
- **NFR-REL-3:** CRITIQUE - Tolérance ZÉRO perte données trades

See: `_bmad-output/planning-artifacts/epics.md` lines 1553-1576 for Epic 6 Story 6.3 details.

### System State Architecture

**System State represents the current operational state of the bot:**

```go
// internal/state/types.go
package state

import (
	"database/sql"
	"fmt"
	"time"
)

// BotState represents the operational state of the bot.
type BotState string

const (
	// StateRunning indicates bot is actively trading.
	StateRunning BotState = "RUNNING"

	// StatePaused indicates bot is paused (monitoring only, no trading).
	StatePaused BotState = "PAUSED"

	// StateSafe indicates bot is in SAFE MODE (critical issue detected).
	StateSafe BotState = "SAFE"

	// StateError indicates bot encountered an unrecoverable error.
	StateError BotState = "ERROR"
)

// String returns string representation of BotState.
func (s BotState) String() string {
	return string(s)
}

// IsValid returns true if state is valid.
func (s BotState) IsValid() bool {
	switch s {
	case StateRunning, StatePaused, StateSafe, StateError:
		return true
	default:
		return false
	}
}

// IsRunning returns true if bot is actively trading.
func (s BotState) IsRunning() bool {
	return s == StateRunning
}

// IsPaused returns true if bot is paused.
func (s BotState) IsPaused() bool {
	return s == StatePaused
}

// IsSafe returns true if bot is in SAFE MODE.
func (s BotState) IsSafe() bool {
	return s == StateSafe
}

// IsError returns true if bot is in ERROR state.
func (s BotState) IsError() bool {
	return s == StateError
}

// CanTransitionTo returns true if transition to newState is valid.
func (s BotState) CanTransitionTo(newState BotState) bool {
	// RUNNING can transition to: PAUSED, SAFE, ERROR
	if s == StateRunning {
		return newState == StatePaused || newState == StateSafe || newState == StateError
	}

	// PAUSED can transition to: RUNNING, SAFE, ERROR
	if s == StatePaused {
		return newState == StateRunning || newState == StateSafe || newState == StateError
	}

	// SAFE can transition to: PAUSED (with confirmation), ERROR
	if s == StateSafe {
		return newState == StatePaused || newState == StateError
	}

	// ERROR can transition to: SAFE (recovery attempt)
	if s == StateError {
		return newState == StateSafe
	}

	return false
}

// TradingMode represents the trading execution mode.
type TradingMode string

const (
	// ModeDryRun simulates trades without API calls.
	ModeDryRun TradingMode = "dry-run"

	// ModePaper simulates trades with realistic delays/slippage.
	ModePaper TradingMode = "paper"

	// ModeLive executes real trades on exchanges.
	ModeLive TradingMode = "live"
)

// String returns string representation of TradingMode.
func (m TradingMode) String() string {
	return string(m)
}

// IsValid returns true if mode is valid.
func (m TradingMode) IsValid() bool {
	switch m {
	case ModeDryRun, ModePaper, ModeLive:
		return true
	default:
		return false
	}
}

// IsLive returns true if mode is live trading.
func (m TradingMode) IsLive() bool {
	return m == ModeLive
}

// SystemState represents the complete system state.
type SystemState struct {
	// Operational state
	State BotState `json:"state" db:"state"`

	// Trading mode
	Mode TradingMode `json:"mode" db:"mode"`

	// Trading metrics
	TradesToday int `json:"trades_today" db:"trades_today"`

	// Capital status (JSON string with balance info)
	CapitalStatus string `json:"capital_status" db:"capital_status"`

	// Last heartbeat timestamp
	LastHeartbeat time.Time `json:"last_heartbeat" db:"last_heartbeat"`

	// Last state change timestamp
	LastStateChange time.Time `json:"last_state_change" db:"last_state_change"`

	// State change reason
	ChangeReason sql.NullString `json:"change_reason,omitempty" db:"change_reason"`

	// Metadata
	UpdatedAt time.Time `json:"updated_at" db:"updated_at"`
	CreatedAt time.Time `json:"created_at" db:"created_at"`
}

// Validate validates the system state.
func (s *SystemState) Validate() error {
	// Validate state
	if !s.State.IsValid() {
		return fmt.Errorf("invalid bot state: %q", s.State)
	}

	// Validate mode
	if !s.Mode.IsValid() {
		return fmt.Errorf("invalid trading mode: %q", s.Mode)
	}

	// Validate trades_today
	if s.TradesToday < 0 {
		return fmt.Errorf("trades_today cannot be negative: %d", s.TradesToday)
	}

	// Validate capital_status (must be valid JSON)
	if s.CapitalStatus == "" {
		return fmt.Errorf("capital_status cannot be empty")
	}

	// Validate timestamps
	if s.LastHeartbeat.IsZero() {
		return fmt.Errorf("last_heartbeat cannot be zero")
	}

	if s.LastStateChange.IsZero() {
		return fmt.Errorf("last_state_change cannot be zero")
	}

	return nil
}

// IsStale returns true if state is stale (last heartbeat >1 minute).
func (s *SystemState) IsStale() bool {
	return time.Since(s.LastHeartbeat) > 1*time.Minute
}

// NeedsRecovery returns true if state indicates bot crashed.
func (s *SystemState) NeedsRecovery() bool {
	// If state was RUNNING and bot restarted, needs recovery
	if s.State == StateRunning && s.IsStale() {
		return true
	}

	// If state is ERROR, needs recovery
	if s.State == StateError {
		return true
	}

	return false
}
```

### Database Schema (PostgreSQL)

**system_state table (created in migrations/002_system_state.up.sql):**

```sql
-- migrations/002_system_state.up.sql
-- NOTE: This migration should already exist from Story 2.4
-- This is the complete schema for reference

CREATE TABLE IF NOT EXISTS system_state (
    id SERIAL PRIMARY KEY,
    state VARCHAR(20) NOT NULL CHECK (state IN ('RUNNING', 'PAUSED', 'SAFE', 'ERROR')),
    mode VARCHAR(20) NOT NULL CHECK (mode IN ('dry-run', 'paper', 'live')),
    trades_today INT NOT NULL DEFAULT 0 CHECK (trades_today >= 0),
    capital_status TEXT NOT NULL DEFAULT '{}',
    last_heartbeat TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    last_state_change TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    change_reason TEXT,
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Ensure only one row exists (singleton pattern)
CREATE UNIQUE INDEX IF NOT EXISTS system_state_singleton ON system_state ((id IS NOT NULL));

-- Index for performance
CREATE INDEX IF NOT EXISTS idx_system_state_updated_at ON system_state(updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_system_state_state ON system_state(state);

-- Trigger to update updated_at automatically
CREATE OR REPLACE FUNCTION update_system_state_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER system_state_updated_at
    BEFORE UPDATE ON system_state
    FOR EACH ROW
    EXECUTE FUNCTION update_system_state_updated_at();

-- Down migration
-- migrations/002_system_state.down.sql
DROP TRIGGER IF EXISTS system_state_updated_at ON system_state;
DROP FUNCTION IF EXISTS update_system_state_updated_at();
DROP INDEX IF EXISTS idx_system_state_state;
DROP INDEX IF EXISTS idx_system_state_updated_at;
DROP INDEX IF EXISTS system_state_singleton;
DROP TABLE IF EXISTS system_state;
```

**checkpoints table (new migration):**

```sql
-- migrations/006_checkpoints.up.sql
CREATE TABLE IF NOT EXISTS checkpoints (
    id SERIAL PRIMARY KEY,
    checkpoint_id UUID NOT NULL UNIQUE,
    checkpoint_type VARCHAR(50) NOT NULL CHECK (checkpoint_type IN ('PRE_TRADE', 'POST_TRADE', 'HOURLY', 'DAILY', 'SAFE_MODE', 'MANUAL')),
    state_snapshot JSONB NOT NULL,
    additional_data JSONB,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX IF NOT EXISTS idx_checkpoints_created_at ON checkpoints(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_checkpoints_type ON checkpoints(checkpoint_type);
CREATE INDEX IF NOT EXISTS idx_checkpoints_checkpoint_id ON checkpoints(checkpoint_id);

-- Down migration
-- migrations/006_checkpoints.down.sql
DROP INDEX IF EXISTS idx_checkpoints_checkpoint_id;
DROP INDEX IF EXISTS idx_checkpoints_type;
DROP INDEX IF EXISTS idx_checkpoints_created_at;
DROP TABLE IF EXISTS checkpoints;
```

### sqlc Queries

**System State Queries:**

```sql
-- queries/system_state.sql

-- name: GetSystemState :one
SELECT id, state, mode, trades_today, capital_status, last_heartbeat, last_state_change, change_reason, updated_at, created_at
FROM system_state
ORDER BY id ASC
LIMIT 1;

-- name: UpsertSystemState :exec
INSERT INTO system_state (id, state, mode, trades_today, capital_status, last_heartbeat, last_state_change, change_reason)
VALUES (1, $1, $2, $3, $4, $5, $6, $7)
ON CONFLICT (id) DO UPDATE SET
    state = EXCLUDED.state,
    mode = EXCLUDED.mode,
    trades_today = EXCLUDED.trades_today,
    capital_status = EXCLUDED.capital_status,
    last_heartbeat = EXCLUDED.last_heartbeat,
    last_state_change = EXCLUDED.last_state_change,
    change_reason = EXCLUDED.change_reason,
    updated_at = NOW();

-- name: UpdateBotState :exec
UPDATE system_state
SET state = $1,
    last_state_change = NOW(),
    change_reason = $2,
    updated_at = NOW()
WHERE id = 1;

-- name: IncrementTradesCount :exec
UPDATE system_state
SET trades_today = trades_today + 1,
    updated_at = NOW()
WHERE id = 1;

-- name: UpdateTradingMode :exec
UPDATE system_state
SET mode = $1,
    updated_at = NOW()
WHERE id = 1;

-- name: UpdateHeartbeat :exec
UPDATE system_state
SET last_heartbeat = $1,
    updated_at = NOW()
WHERE id = 1;

-- name: ResetDailyTradesCount :exec
UPDATE system_state
SET trades_today = 0,
    updated_at = NOW()
WHERE id = 1;

-- name: UpdateCapitalStatus :exec
UPDATE system_state
SET capital_status = $1,
    updated_at = NOW()
WHERE id = 1;
```

**Checkpoint Queries:**

```sql
-- queries/checkpoints.sql

-- name: InsertCheckpoint :exec
INSERT INTO checkpoints (checkpoint_id, checkpoint_type, state_snapshot, additional_data, created_at)
VALUES ($1, $2, $3, $4, $5);

-- name: GetCheckpoint :one
SELECT id, checkpoint_id, checkpoint_type, state_snapshot, additional_data, created_at
FROM checkpoints
WHERE checkpoint_id = $1;

-- name: ListCheckpoints :many
SELECT id, checkpoint_id, checkpoint_type, state_snapshot, additional_data, created_at
FROM checkpoints
WHERE ($1::VARCHAR IS NULL OR checkpoint_type = $1)
ORDER BY created_at DESC
LIMIT $2;

-- name: GetLatestCheckpoint :one
SELECT id, checkpoint_id, checkpoint_type, state_snapshot, additional_data, created_at
FROM checkpoints
WHERE checkpoint_type = $1
ORDER BY created_at DESC
LIMIT 1;

-- name: DeleteOldCheckpoints :exec
DELETE FROM checkpoints
WHERE checkpoint_type = $1
AND created_at < $2;

-- name: CountCheckpoints :one
SELECT COUNT(*) as total
FROM checkpoints
WHERE ($1::VARCHAR IS NULL OR checkpoint_type = $1);
```

### State Repository Implementation

**Repository Interface and Implementation:**

```go
// internal/state/repository.go
package state

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/storage"
)

// Repository manages system state persistence.
type Repository interface {
	// GetCurrentState retrieves current system state.
	GetCurrentState(ctx context.Context) (*SystemState, error)

	// UpdateState updates the complete system state.
	UpdateState(ctx context.Context, state *SystemState) error

	// UpdateBotState updates only the bot state field.
	UpdateBotState(ctx context.Context, state BotState, reason string) error

	// UpdateTradingMode updates only the trading mode.
	UpdateTradingMode(ctx context.Context, mode TradingMode) error

	// IncrementTradesCount increments the trades_today counter.
	IncrementTradesCount(ctx context.Context) error

	// UpdateHeartbeat updates the last_heartbeat timestamp.
	UpdateHeartbeat(ctx context.Context) error

	// UpdateCapitalStatus updates the capital_status JSON.
	UpdateCapitalStatus(ctx context.Context, status string) error

	// CreateCheckpoint creates a new checkpoint.
	CreateCheckpoint(ctx context.Context, checkpoint *Checkpoint) error

	// GetCheckpoint retrieves a specific checkpoint.
	GetCheckpoint(ctx context.Context, checkpointID uuid.UUID) (*Checkpoint, error)

	// ListCheckpoints lists checkpoints with optional type filter.
	ListCheckpoints(ctx context.Context, checkpointType *string, limit int) ([]*Checkpoint, error)

	// GetLatestCheckpoint gets the most recent checkpoint of a type.
	GetLatestCheckpoint(ctx context.Context, checkpointType string) (*Checkpoint, error)

	// CleanupOldCheckpoints deletes checkpoints older than retention period.
	CleanupOldCheckpoints(ctx context.Context, checkpointType string, olderThan time.Time) error
}

// PostgresRepository implements Repository using PostgreSQL.
type PostgresRepository struct {
	db      *sql.DB
	queries *storage.Queries // sqlc generated queries
}

// NewPostgresRepository creates a new PostgreSQL repository.
func NewPostgresRepository(db *sql.DB) *PostgresRepository {
	return &PostgresRepository{
		db:      db,
		queries: storage.New(db),
	}
}

// GetCurrentState retrieves current system state from database.
func (r *PostgresRepository) GetCurrentState(ctx context.Context) (*SystemState, error) {
	row, err := r.queries.GetSystemState(ctx)
	if err != nil {
		if err == sql.ErrNoRows {
			// No state exists yet - return default initial state
			return r.createInitialState(ctx)
		}
		return nil, fmt.Errorf("fetching system state: %w", err)
	}

	state := &SystemState{
		State:           BotState(row.State),
		Mode:            TradingMode(row.Mode),
		TradesToday:     int(row.TradesToday),
		CapitalStatus:   row.CapitalStatus,
		LastHeartbeat:   row.LastHeartbeat,
		LastStateChange: row.LastStateChange,
		ChangeReason:    row.ChangeReason,
		UpdatedAt:       row.UpdatedAt,
		CreatedAt:       row.CreatedAt,
	}

	// Validate loaded state
	if err := state.Validate(); err != nil {
		log.Error().
			Err(err).
			Interface("state", state).
			Msg("loaded state is invalid, resetting to default")
		return r.createInitialState(ctx)
	}

	return state, nil
}

// createInitialState creates and persists initial default state.
func (r *PostgresRepository) createInitialState(ctx context.Context) (*SystemState, error) {
	now := time.Now()
	initialState := &SystemState{
		State:           StatePaused, // Start in PAUSED for safety
		Mode:            ModeDryRun,  // Start in dry-run mode
		TradesToday:     0,
		CapitalStatus:   "{}",
		LastHeartbeat:   now,
		LastStateChange: now,
		ChangeReason:    sql.NullString{String: "initial_state", Valid: true},
		UpdatedAt:       now,
		CreatedAt:       now,
	}

	// Persist initial state
	if err := r.UpdateState(ctx, initialState); err != nil {
		return nil, fmt.Errorf("creating initial state: %w", err)
	}

	log.Info().Msg("created initial system state (PAUSED, dry-run)")

	return initialState, nil
}

// UpdateState updates the complete system state.
func (r *PostgresRepository) UpdateState(ctx context.Context, state *SystemState) error {
	// Validate state before persisting
	if err := state.Validate(); err != nil {
		return fmt.Errorf("state validation failed: %w", err)
	}

	err := r.queries.UpsertSystemState(ctx, storage.UpsertSystemStateParams{
		State:           string(state.State),
		Mode:            string(state.Mode),
		TradesToday:     int32(state.TradesToday),
		CapitalStatus:   state.CapitalStatus,
		LastHeartbeat:   state.LastHeartbeat,
		LastStateChange: state.LastStateChange,
		ChangeReason:    state.ChangeReason,
	})

	if err != nil {
		return fmt.Errorf("updating system state: %w", err)
	}

	log.Debug().
		Str("state", string(state.State)).
		Str("mode", string(state.Mode)).
		Int("trades_today", state.TradesToday).
		Msg("system state updated")

	return nil
}

// UpdateBotState updates only the bot state field.
func (r *PostgresRepository) UpdateBotState(ctx context.Context, state BotState, reason string) error {
	if !state.IsValid() {
		return fmt.Errorf("invalid bot state: %q", state)
	}

	err := r.queries.UpdateBotState(ctx, storage.UpdateBotStateParams{
		State:        string(state),
		ChangeReason: sql.NullString{String: reason, Valid: reason != ""},
	})

	if err != nil {
		return fmt.Errorf("updating bot state: %w", err)
	}

	log.Info().
		Str("state", string(state)).
		Str("reason", reason).
		Msg("bot state updated")

	return nil
}

// UpdateTradingMode updates only the trading mode.
func (r *PostgresRepository) UpdateTradingMode(ctx context.Context, mode TradingMode) error {
	if !mode.IsValid() {
		return fmt.Errorf("invalid trading mode: %q", mode)
	}

	err := r.queries.UpdateTradingMode(ctx, string(mode))
	if err != nil {
		return fmt.Errorf("updating trading mode: %w", err)
	}

	log.Info().
		Str("mode", string(mode)).
		Msg("trading mode updated")

	return nil
}

// IncrementTradesCount increments the trades_today counter.
func (r *PostgresRepository) IncrementTradesCount(ctx context.Context) error {
	err := r.queries.IncrementTradesCount(ctx)
	if err != nil {
		return fmt.Errorf("incrementing trades count: %w", err)
	}

	log.Debug().Msg("trades_today incremented")

	return nil
}

// UpdateHeartbeat updates the last_heartbeat timestamp.
func (r *PostgresRepository) UpdateHeartbeat(ctx context.Context) error {
	err := r.queries.UpdateHeartbeat(ctx, time.Now())
	if err != nil {
		return fmt.Errorf("updating heartbeat: %w", err)
	}

	return nil
}

// UpdateCapitalStatus updates the capital_status JSON.
func (r *PostgresRepository) UpdateCapitalStatus(ctx context.Context, status string) error {
	// Validate JSON format
	var jsonCheck map[string]interface{}
	if err := json.Unmarshal([]byte(status), &jsonCheck); err != nil {
		return fmt.Errorf("capital_status must be valid JSON: %w", err)
	}

	err := r.queries.UpdateCapitalStatus(ctx, status)
	if err != nil {
		return fmt.Errorf("updating capital status: %w", err)
	}

	log.Debug().
		Str("capital_status", status).
		Msg("capital status updated")

	return nil
}
```

### Checkpoint System Implementation

**Checkpoint Types and Creation:**

```go
// internal/state/checkpoint.go
package state

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/storage"
)

// CheckpointType represents the type of checkpoint.
type CheckpointType string

const (
	// CheckpointPreTrade is created before executing a trade.
	CheckpointPreTrade CheckpointType = "PRE_TRADE"

	// CheckpointPostTrade is created after a trade completes.
	CheckpointPostTrade CheckpointType = "POST_TRADE"

	// CheckpointHourly is created every hour.
	CheckpointHourly CheckpointType = "HOURLY"

	// CheckpointDaily is created once per day.
	CheckpointDaily CheckpointType = "DAILY"

	// CheckpointSafeMode is created when entering SAFE MODE.
	CheckpointSafeMode CheckpointType = "SAFE_MODE"

	// CheckpointManual is created manually by user.
	CheckpointManual CheckpointType = "MANUAL"
)

// String returns string representation of CheckpointType.
func (t CheckpointType) String() string {
	return string(t)
}

// IsValid returns true if checkpoint type is valid.
func (t CheckpointType) IsValid() bool {
	switch t {
	case CheckpointPreTrade, CheckpointPostTrade, CheckpointHourly,
		CheckpointDaily, CheckpointSafeMode, CheckpointManual:
		return true
	default:
		return false
	}
}

// Checkpoint represents a system state snapshot at a point in time.
type Checkpoint struct {
	// Unique checkpoint ID
	CheckpointID uuid.UUID `json:"checkpoint_id" db:"checkpoint_id"`

	// Checkpoint type
	Type CheckpointType `json:"checkpoint_type" db:"checkpoint_type"`

	// Complete system state snapshot
	StateSnapshot SystemState `json:"state_snapshot"`

	// Additional metadata (JSON)
	AdditionalData map[string]interface{} `json:"additional_data,omitempty"`

	// Creation timestamp
	CreatedAt time.Time `json:"created_at" db:"created_at"`
}

// CreateCheckpoint creates and persists a new checkpoint.
func (r *PostgresRepository) CreateCheckpoint(ctx context.Context, checkpoint *Checkpoint) error {
	// Validate checkpoint type
	if !checkpoint.Type.IsValid() {
		return fmt.Errorf("invalid checkpoint type: %q", checkpoint.Type)
	}

	// Validate state snapshot
	if err := checkpoint.StateSnapshot.Validate(); err != nil {
		return fmt.Errorf("checkpoint state snapshot invalid: %w", err)
	}

	// Generate checkpoint ID if not set
	if checkpoint.CheckpointID == uuid.Nil {
		checkpoint.CheckpointID = uuid.New()
	}

	// Set creation timestamp if not set
	if checkpoint.CreatedAt.IsZero() {
		checkpoint.CreatedAt = time.Now()
	}

	// Serialize state snapshot to JSON
	stateSnapshotJSON, err := json.Marshal(checkpoint.StateSnapshot)
	if err != nil {
		return fmt.Errorf("serializing state snapshot: %w", err)
	}

	// Serialize additional data to JSON
	var additionalDataJSON []byte
	if checkpoint.AdditionalData != nil {
		additionalDataJSON, err = json.Marshal(checkpoint.AdditionalData)
		if err != nil {
			return fmt.Errorf("serializing additional data: %w", err)
		}
	} else {
		additionalDataJSON = []byte("{}")
	}

	// Insert checkpoint into database
	err = r.queries.InsertCheckpoint(ctx, storage.InsertCheckpointParams{
		CheckpointID:   checkpoint.CheckpointID,
		CheckpointType: string(checkpoint.Type),
		StateSnapshot:  stateSnapshotJSON,
		AdditionalData: additionalDataJSON,
		CreatedAt:      checkpoint.CreatedAt,
	})

	if err != nil {
		return fmt.Errorf("inserting checkpoint: %w", err)
	}

	log.Info().
		Str("checkpoint_id", checkpoint.CheckpointID.String()).
		Str("type", string(checkpoint.Type)).
		Str("state", string(checkpoint.StateSnapshot.State)).
		Msg("checkpoint created")

	return nil
}

// GetCheckpoint retrieves a specific checkpoint by ID.
func (r *PostgresRepository) GetCheckpoint(ctx context.Context, checkpointID uuid.UUID) (*Checkpoint, error) {
	row, err := r.queries.GetCheckpoint(ctx, checkpointID)
	if err != nil {
		return nil, fmt.Errorf("fetching checkpoint: %w", err)
	}

	// Parse state snapshot JSON
	var stateSnapshot SystemState
	if err := json.Unmarshal(row.StateSnapshot, &stateSnapshot); err != nil {
		return nil, fmt.Errorf("parsing state snapshot: %w", err)
	}

	// Parse additional data JSON
	var additionalData map[string]interface{}
	if len(row.AdditionalData) > 0 && string(row.AdditionalData) != "{}" {
		if err := json.Unmarshal(row.AdditionalData, &additionalData); err != nil {
			log.Warn().
				Err(err).
				Str("checkpoint_id", checkpointID.String()).
				Msg("failed to parse additional data, ignoring")
		}
	}

	checkpoint := &Checkpoint{
		CheckpointID:   row.CheckpointID,
		Type:           CheckpointType(row.CheckpointType),
		StateSnapshot:  stateSnapshot,
		AdditionalData: additionalData,
		CreatedAt:      row.CreatedAt,
	}

	return checkpoint, nil
}

// ListCheckpoints lists checkpoints with optional type filter.
func (r *PostgresRepository) ListCheckpoints(ctx context.Context, checkpointType *string, limit int) ([]*Checkpoint, error) {
	if limit <= 0 {
		limit = 100 // Default limit
	}

	rows, err := r.queries.ListCheckpoints(ctx, storage.ListCheckpointsParams{
		CheckpointType: sql.NullString{
			String: *checkpointType,
			Valid:  checkpointType != nil,
		},
		Limit: int32(limit),
	})

	if err != nil {
		return nil, fmt.Errorf("listing checkpoints: %w", err)
	}

	checkpoints := make([]*Checkpoint, 0, len(rows))

	for _, row := range rows {
		// Parse state snapshot
		var stateSnapshot SystemState
		if err := json.Unmarshal(row.StateSnapshot, &stateSnapshot); err != nil {
			log.Warn().
				Err(err).
				Str("checkpoint_id", row.CheckpointID.String()).
				Msg("failed to parse checkpoint, skipping")
			continue
		}

		// Parse additional data
		var additionalData map[string]interface{}
		if len(row.AdditionalData) > 0 {
			if err := json.Unmarshal(row.AdditionalData, &additionalData); err != nil {
				log.Warn().Err(err).Msg("failed to parse additional data")
			}
		}

		checkpoint := &Checkpoint{
			CheckpointID:   row.CheckpointID,
			Type:           CheckpointType(row.CheckpointType),
			StateSnapshot:  stateSnapshot,
			AdditionalData: additionalData,
			CreatedAt:      row.CreatedAt,
		}

		checkpoints = append(checkpoints, checkpoint)
	}

	return checkpoints, nil
}

// GetLatestCheckpoint gets the most recent checkpoint of a type.
func (r *PostgresRepository) GetLatestCheckpoint(ctx context.Context, checkpointType string) (*Checkpoint, error) {
	row, err := r.queries.GetLatestCheckpoint(ctx, checkpointType)
	if err != nil {
		return nil, fmt.Errorf("fetching latest checkpoint: %w", err)
	}

	// Parse state snapshot
	var stateSnapshot SystemState
	if err := json.Unmarshal(row.StateSnapshot, &stateSnapshot); err != nil {
		return nil, fmt.Errorf("parsing state snapshot: %w", err)
	}

	// Parse additional data
	var additionalData map[string]interface{}
	if len(row.AdditionalData) > 0 {
		if err := json.Unmarshal(row.AdditionalData, &additionalData); err != nil {
			log.Warn().Err(err).Msg("failed to parse additional data")
		}
	}

	checkpoint := &Checkpoint{
		CheckpointID:   row.CheckpointID,
		Type:           CheckpointType(row.CheckpointType),
		StateSnapshot:  stateSnapshot,
		AdditionalData: additionalData,
		CreatedAt:      row.CreatedAt,
	}

	return checkpoint, nil
}

// CleanupOldCheckpoints deletes checkpoints older than retention period.
func (r *PostgresRepository) CleanupOldCheckpoints(ctx context.Context, checkpointType string, olderThan time.Time) error {
	err := r.queries.DeleteOldCheckpoints(ctx, storage.DeleteOldCheckpointsParams{
		CheckpointType: checkpointType,
		CreatedAt:      olderThan,
	})

	if err != nil {
		return fmt.Errorf("cleaning up old checkpoints: %w", err)
	}

	log.Info().
		Str("checkpoint_type", checkpointType).
		Time("older_than", olderThan).
		Msg("cleaned up old checkpoints")

	return nil
}
```

### State Recovery on Startup

**Recovery Logic:**

```go
// internal/state/recovery.go
package state

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"
)

// RecoveryManager handles state recovery on startup.
type RecoveryManager struct {
	repo Repository
}

// NewRecoveryManager creates a new recovery manager.
func NewRecoveryManager(repo Repository) *RecoveryManager {
	return &RecoveryManager{
		repo: repo,
	}
}

// LoadStateOnStartup loads state from database and applies recovery logic.
// CRITICAL: Implements safe recovery rules:
// - RUNNING → PAUSED (safety: avoid resuming trades after crash)
// - PAUSED → PAUSED (no change)
// - SAFE → SAFE (no change)
// - ERROR → SAFE (attempt recovery)
func (m *RecoveryManager) LoadStateOnStartup(ctx context.Context) (*SystemState, error) {
	log.Info().Msg("loading system state on startup")

	// Load current state from database
	state, err := m.repo.GetCurrentState(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to load state from database")
		return nil, fmt.Errorf("loading state: %w", err)
	}

	log.Info().
		Str("loaded_state", string(state.State)).
		Str("mode", string(state.Mode)).
		Int("trades_today", state.TradesToday).
		Time("last_heartbeat", state.LastHeartbeat).
		Msg("state loaded from database")

	// Check if state is stale
	if state.IsStale() {
		log.Warn().
			Str("state", string(state.State)).
			Time("last_heartbeat", state.LastHeartbeat).
			Dur("age", time.Since(state.LastHeartbeat)).
			Msg("state is stale (last heartbeat >1 minute)")
	}

	// Apply recovery logic based on previous state
	recoveredState, changed := m.applyRecoveryLogic(state)

	if changed {
		// Persist recovered state
		if err := m.repo.UpdateState(ctx, recoveredState); err != nil {
			log.Error().Err(err).Msg("failed to persist recovered state")
			return nil, fmt.Errorf("persisting recovered state: %w", err)
		}

		log.Info().
			Str("old_state", string(state.State)).
			Str("new_state", string(recoveredState.State)).
			Msg("state recovered and persisted")

		// Create checkpoint for recovery event
		checkpoint := &Checkpoint{
			Type:          CheckpointSafeMode,
			StateSnapshot: *recoveredState,
			AdditionalData: map[string]interface{}{
				"recovery_reason": "startup_recovery",
				"previous_state":  string(state.State),
				"recovered_state": string(recoveredState.State),
			},
			CreatedAt: time.Now(),
		}

		if err := m.repo.CreateCheckpoint(ctx, checkpoint); err != nil {
			log.Warn().Err(err).Msg("failed to create recovery checkpoint (non-critical)")
		}
	}

	return recoveredState, nil
}

// applyRecoveryLogic applies recovery rules and returns recovered state.
// Returns (recoveredState, changed bool).
func (m *RecoveryManager) applyRecoveryLogic(state *SystemState) (*SystemState, bool) {
	originalState := state.State
	recoveredState := *state // Copy state
	changed := false

	// Update heartbeat and last state change timestamp
	recoveredState.LastHeartbeat = time.Now()

	switch state.State {
	case StateRunning:
		// CRITICAL SAFETY RULE: If bot was RUNNING and restarted, go to PAUSED
		// Rationale: Avoid automatically resuming trades after crash/restart
		log.Warn().Msg("bot was RUNNING before restart, transitioning to PAUSED for safety")
		recoveredState.State = StatePaused
		recoveredState.LastStateChange = time.Now()
		recoveredState.ChangeReason = sql.NullString{
			String: "startup_recovery_running_to_paused",
			Valid:  true,
		}
		changed = true

	case StatePaused:
		// PAUSED → PAUSED (no change, this is expected)
		log.Info().Msg("bot was PAUSED, remaining in PAUSED state")

	case StateSafe:
		// SAFE → SAFE (no change, manual intervention required)
		log.Warn().Msg("bot was in SAFE MODE, remaining in SAFE MODE (manual intervention required)")

	case StateError:
		// ERROR → SAFE (attempt recovery)
		log.Error().Msg("bot was in ERROR state, transitioning to SAFE MODE")
		recoveredState.State = StateSafe
		recoveredState.LastStateChange = time.Now()
		recoveredState.ChangeReason = sql.NullString{
			String: "startup_recovery_error_to_safe",
			Valid:  true,
		}
		changed = true

	default:
		// Unknown state → SAFE (defensive)
		log.Error().
			Str("state", string(state.State)).
			Msg("unknown state detected, transitioning to SAFE MODE")
		recoveredState.State = StateSafe
		recoveredState.LastStateChange = time.Now()
		recoveredState.ChangeReason = sql.NullString{
			String: "startup_recovery_unknown_state",
			Valid:  true,
		}
		changed = true
	}

	if changed {
		log.Info().
			Str("original_state", string(originalState)).
			Str("recovered_state", string(recoveredState.State)).
			Msg("recovery logic applied")
	}

	return &recoveredState, changed
}

// ValidateState validates loaded state for consistency.
func (m *RecoveryManager) ValidateState(state *SystemState) error {
	// Basic validation (already done by SystemState.Validate())
	if err := state.Validate(); err != nil {
		return fmt.Errorf("state validation failed: %w", err)
	}

	// Check if state timestamp is reasonable (not too old)
	maxAge := 10 * time.Minute
	if time.Since(state.LastStateChange) > maxAge {
		return fmt.Errorf("state is too old (last change: %s, max age: %s)",
			state.LastStateChange.Format(time.RFC3339), maxAge)
	}

	// Validate trades_today is reasonable
	maxTradesPerDay := 1000 // Sanity check
	if state.TradesToday > maxTradesPerDay {
		return fmt.Errorf("trades_today is suspiciously high: %d (max expected: %d)",
			state.TradesToday, maxTradesPerDay)
	}

	return nil
}

// ResetState resets state to initial values (admin operation).
func (m *RecoveryManager) ResetState(ctx context.Context) error {
	log.Warn().Msg("resetting system state to initial values (admin operation)")

	now := time.Now()
	initialState := &SystemState{
		State:           StatePaused,
		Mode:            ModeDryRun,
		TradesToday:     0,
		CapitalStatus:   "{}",
		LastHeartbeat:   now,
		LastStateChange: now,
		ChangeReason: sql.NullString{
			String: "manual_reset",
			Valid:  true,
		},
		UpdatedAt: now,
		CreatedAt: now,
	}

	if err := m.repo.UpdateState(ctx, initialState); err != nil {
		return fmt.Errorf("resetting state: %w", err)
	}

	log.Info().Msg("system state reset to initial values")

	return nil
}
```

### Checkpoint Retention Policy

**Automatic Cleanup Background Task:**

```go
// internal/state/cleanup.go
package state

import (
	"context"
	"time"

	"github.com/rs/zerolog/log"
)

// CheckpointCleanupService manages checkpoint cleanup.
type CheckpointCleanupService struct {
	repo Repository

	// Retention policies (duration to keep checkpoints)
	retentionPolicies map[CheckpointType]time.Duration
}

// NewCheckpointCleanupService creates a new cleanup service.
func NewCheckpointCleanupService(repo Repository) *CheckpointCleanupService {
	return &CheckpointCleanupService{
		repo: repo,
		retentionPolicies: map[CheckpointType]time.Duration{
			CheckpointPreTrade:  90 * 24 * time.Hour, // 90 days
			CheckpointPostTrade: 90 * 24 * time.Hour, // 90 days
			CheckpointHourly:    7 * 24 * time.Hour,  // 7 days
			CheckpointDaily:     30 * 24 * time.Hour, // 30 days
			CheckpointSafeMode:  0,                   // Keep indefinitely
			CheckpointManual:    30 * 24 * time.Hour, // 30 days
		},
	}
}

// Start starts the cleanup background task.
func (s *CheckpointCleanupService) Start(ctx context.Context) {
	log.Info().Msg("starting checkpoint cleanup service")

	// Run cleanup immediately on startup
	s.RunCleanup(ctx)

	// Schedule daily cleanup at 3 AM
	ticker := time.NewTicker(1 * time.Hour)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			log.Info().Msg("checkpoint cleanup service stopped")
			return

		case now := <-ticker.C:
			// Run cleanup at 3 AM
			if now.Hour() == 3 && now.Minute() < 5 {
				s.RunCleanup(ctx)
			}
		}
	}
}

// RunCleanup runs checkpoint cleanup for all types.
func (s *CheckpointCleanupService) RunCleanup(ctx context.Context) {
	log.Info().Msg("running checkpoint cleanup")

	for checkpointType, retention := range s.retentionPolicies {
		// Skip types with zero retention (keep indefinitely)
		if retention == 0 {
			log.Debug().
				Str("type", string(checkpointType)).
				Msg("skipping cleanup (keep indefinitely)")
			continue
		}

		// Calculate cutoff time
		cutoff := time.Now().Add(-retention)

		log.Debug().
			Str("type", string(checkpointType)).
			Dur("retention", retention).
			Time("cutoff", cutoff).
			Msg("cleaning up old checkpoints")

		// Delete old checkpoints
		err := s.repo.CleanupOldCheckpoints(ctx, string(checkpointType), cutoff)
		if err != nil {
			log.Error().
				Err(err).
				Str("type", string(checkpointType)).
				Msg("failed to cleanup checkpoints")
			continue
		}

		log.Info().
			Str("type", string(checkpointType)).
			Time("cutoff", cutoff).
			Msg("checkpoint cleanup completed")
	}
}
```

### Unit Tests

**System State Tests:**

```go
// internal/state/types_test.go
package state

import (
	"database/sql"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestBotState_IsValid(t *testing.T) {
	tests := []struct {
		name  string
		state BotState
		want  bool
	}{
		{"RUNNING is valid", StateRunning, true},
		{"PAUSED is valid", StatePaused, true},
		{"SAFE is valid", StateSafe, true},
		{"ERROR is valid", StateError, true},
		{"invalid state", BotState("INVALID"), false},
		{"empty state", BotState(""), false},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := tt.state.IsValid()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestBotState_CanTransitionTo(t *testing.T) {
	tests := []struct {
		name     string
		from     BotState
		to       BotState
		wantOK   bool
	}{
		{"RUNNING → PAUSED allowed", StateRunning, StatePaused, true},
		{"RUNNING → SAFE allowed", StateRunning, StateSafe, true},
		{"RUNNING → ERROR allowed", StateRunning, StateError, true},
		{"RUNNING → RUNNING not allowed", StateRunning, StateRunning, false},
		{"PAUSED → RUNNING allowed", StatePaused, StateRunning, true},
		{"PAUSED → SAFE allowed", StatePaused, StateSafe, true},
		{"SAFE → PAUSED allowed", StateSafe, StatePaused, true},
		{"SAFE → RUNNING not allowed", StateSafe, StateRunning, false},
		{"ERROR → SAFE allowed", StateError, StateSafe, true},
		{"ERROR → RUNNING not allowed", StateError, StateRunning, false},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := tt.from.CanTransitionTo(tt.to)
			assert.Equal(t, tt.wantOK, got)
		})
	}
}

func TestSystemState_Validate(t *testing.T) {
	validState := &SystemState{
		State:           StateRunning,
		Mode:            ModeDryRun,
		TradesToday:     5,
		CapitalStatus:   "{}",
		LastHeartbeat:   time.Now(),
		LastStateChange: time.Now(),
		ChangeReason:    sql.NullString{String: "test", Valid: true},
		UpdatedAt:       time.Now(),
		CreatedAt:       time.Now(),
	}

	t.Run("valid state", func(t *testing.T) {
		err := validState.Validate()
		assert.NoError(t, err)
	})

	t.Run("invalid bot state", func(t *testing.T) {
		state := *validState
		state.State = BotState("INVALID")
		err := state.Validate()
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "invalid bot state")
	})

	t.Run("invalid mode", func(t *testing.T) {
		state := *validState
		state.Mode = TradingMode("INVALID")
		err := state.Validate()
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "invalid trading mode")
	})

	t.Run("negative trades_today", func(t *testing.T) {
		state := *validState
		state.TradesToday = -1
		err := state.Validate()
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "trades_today cannot be negative")
	})

	t.Run("empty capital_status", func(t *testing.T) {
		state := *validState
		state.CapitalStatus = ""
		err := state.Validate()
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "capital_status cannot be empty")
	})

	t.Run("zero last_heartbeat", func(t *testing.T) {
		state := *validState
		state.LastHeartbeat = time.Time{}
		err := state.Validate()
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "last_heartbeat cannot be zero")
	})
}

func TestSystemState_IsStale(t *testing.T) {
	t.Run("fresh state", func(t *testing.T) {
		state := &SystemState{
			LastHeartbeat: time.Now(),
		}
		assert.False(t, state.IsStale())
	})

	t.Run("stale state", func(t *testing.T) {
		state := &SystemState{
			LastHeartbeat: time.Now().Add(-2 * time.Minute),
		}
		assert.True(t, state.IsStale())
	})
}

func TestSystemState_NeedsRecovery(t *testing.T) {
	t.Run("RUNNING with stale heartbeat needs recovery", func(t *testing.T) {
		state := &SystemState{
			State:         StateRunning,
			LastHeartbeat: time.Now().Add(-2 * time.Minute),
		}
		assert.True(t, state.NeedsRecovery())
	})

	t.Run("ERROR state needs recovery", func(t *testing.T) {
		state := &SystemState{
			State:         StateError,
			LastHeartbeat: time.Now(),
		}
		assert.True(t, state.NeedsRecovery())
	})

	t.Run("PAUSED with fresh heartbeat does not need recovery", func(t *testing.T) {
		state := &SystemState{
			State:         StatePaused,
			LastHeartbeat: time.Now(),
		}
		assert.False(t, state.NeedsRecovery())
	})
}
```

**Checkpoint Tests:**

```go
// internal/state/checkpoint_test.go
package state

import (
	"testing"
	"time"

	"github.com/google/uuid"
	"github.com/stretchr/testify/assert"
)

func TestCheckpointType_IsValid(t *testing.T) {
	tests := []struct {
		name string
		typ  CheckpointType
		want bool
	}{
		{"PRE_TRADE is valid", CheckpointPreTrade, true},
		{"POST_TRADE is valid", CheckpointPostTrade, true},
		{"HOURLY is valid", CheckpointHourly, true},
		{"DAILY is valid", CheckpointDaily, true},
		{"SAFE_MODE is valid", CheckpointSafeMode, true},
		{"MANUAL is valid", CheckpointManual, true},
		{"invalid type", CheckpointType("INVALID"), false},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := tt.typ.IsValid()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestCheckpoint_Creation(t *testing.T) {
	now := time.Now()
	state := SystemState{
		State:           StateRunning,
		Mode:            ModeDryRun,
		TradesToday:     10,
		CapitalStatus:   "{}",
		LastHeartbeat:   now,
		LastStateChange: now,
		UpdatedAt:       now,
		CreatedAt:       now,
	}

	checkpoint := &Checkpoint{
		CheckpointID:  uuid.New(),
		Type:          CheckpointPreTrade,
		StateSnapshot: state,
		AdditionalData: map[string]interface{}{
			"trade_id": "abc123",
		},
		CreatedAt: now,
	}

	assert.NotEqual(t, uuid.Nil, checkpoint.CheckpointID)
	assert.Equal(t, CheckpointPreTrade, checkpoint.Type)
	assert.Equal(t, StateRunning, checkpoint.StateSnapshot.State)
	assert.NotNil(t, checkpoint.AdditionalData)
	assert.Equal(t, "abc123", checkpoint.AdditionalData["trade_id"])
}
```

**Recovery Tests:**

```go
// internal/state/recovery_test.go
package state

import (
	"context"
	"database/sql"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestRecoveryManager_ApplyRecoveryLogic(t *testing.T) {
	repo := NewMockRepository() // Mock implementation
	manager := NewRecoveryManager(repo)

	tests := []struct {
		name          string
		inputState    BotState
		expectedState BotState
		expectChange  bool
	}{
		{
			name:          "RUNNING → PAUSED (safety)",
			inputState:    StateRunning,
			expectedState: StatePaused,
			expectChange:  true,
		},
		{
			name:          "PAUSED → PAUSED (no change)",
			inputState:    StatePaused,
			expectedState: StatePaused,
			expectChange:  false,
		},
		{
			name:          "SAFE → SAFE (no change)",
			inputState:    StateSafe,
			expectedState: StateSafe,
			expectChange:  false,
		},
		{
			name:          "ERROR → SAFE (recovery)",
			inputState:    StateError,
			expectedState: StateSafe,
			expectChange:  true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			now := time.Now()
			inputState := &SystemState{
				State:           tt.inputState,
				Mode:            ModeDryRun,
				TradesToday:     0,
				CapitalStatus:   "{}",
				LastHeartbeat:   now.Add(-5 * time.Minute), // Stale
				LastStateChange: now.Add(-5 * time.Minute),
				UpdatedAt:       now,
				CreatedAt:       now,
			}

			recoveredState, changed := manager.applyRecoveryLogic(inputState)

			assert.Equal(t, tt.expectChange, changed)
			assert.Equal(t, tt.expectedState, recoveredState.State)

			// Heartbeat should be updated
			assert.WithinDuration(t, time.Now(), recoveredState.LastHeartbeat, 1*time.Second)

			if changed {
				// Last state change should be updated
				assert.WithinDuration(t, time.Now(), recoveredState.LastStateChange, 1*time.Second)
				// Change reason should be set
				assert.True(t, recoveredState.ChangeReason.Valid)
			}
		})
	}
}
```

### Critical Go Patterns

**🚨 STATE PERSISTENCE GOLDEN RULES:**

1. **ALWAYS validate state before persist** → Validate() before UpdateState()
2. **ALWAYS use atomic updates** → Single UPDATE query, no read-modify-write
3. **ALWAYS recover safely on restart** → RUNNING → PAUSED (never auto-resume)
4. **ALWAYS create checkpoints for critical operations** → PRE_TRADE, POST_TRADE
5. **ALWAYS use PostgreSQL for system_state** → Operational data (not SQLite)
6. **ALWAYS handle stale state** → Check IsStale() before using
7. **ALWAYS use transactions for multi-step updates** → Ensure consistency
8. **NEVER skip state validation** → Invalid state = data corruption
9. **NEVER allow concurrent state updates without locking** → Use RWMutex or DB locks
10. **NEVER trust loaded state blindly** → Validate on load, reset if invalid

### References

**Story Source:**
- Epic 6, Story 6.3: `_bmad-output/planning-artifacts/epics.md` lines 1553-1576

**Functional Requirements:**
- **FR38:** Persistence état courant (RUNNING/PAUSED/SAFE), snapshots balances, checkpoints validés, incidents dans SQLite
- **FR39:** Consultation directe base de données SQLite pour forensics
- **FR52:** Persistence PID fichier local pour détection crash
- **FR53:** Heartbeat 10s en base de données

**Non-Functional Requirements:**
- **NFR-REL-2:** Auto-restart ≤30s, intervention humaine ≤24h
- **NFR-REL-3:** CRITIQUE - Tolérance ZÉRO perte données trades
- **NFR-MAINT-1:** CRITIQUE - Complexité code ≤50 lignes/fonction, cyclomatic ≤10

**Architecture Requirements:**
- **ARCH-5:** Database Layer (sqlc v1.27+ pour type-safe code generation)
- **ARCH-6:** Databases (SQLite trades immutables, PostgreSQL état système, Redis cache)
- **ARCH-7:** Database Migrations (golang-migrate v4.17+ versionnées rigoureuses)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)
- **ARCH-19:** Code Organization (Dependency Injection, Interface-based design, Error wrapping)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring (system_state table creation)
- Story 2.6: SAFE MODE implementation (state transitions)
- Story 5.3: Trade execution with balance snapshots (checkpoint triggers)
- Story 6.1: Database schema & migrations (migration patterns)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (wrapping, sentinel errors)
- Database patterns (sqlc, migrations, transactions)
- Concurrency patterns (sync.RWMutex, context)
- Logging patterns (zerolog structured logs)

**External Documentation:**
- [sqlc Documentation](https://docs.sqlc.dev/)
- [golang-migrate Documentation](https://github.com/golang-migrate/migrate)
- [PostgreSQL JSONB Type](https://www.postgresql.org/docs/current/datatype-json.html)
- [Go database/sql Package](https://pkg.go.dev/database/sql)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/state/types.go (SystemState, BotState, TradingMode)
- internal/state/types_test.go (state types tests)
- internal/state/repository.go (StateRepository interface + PostgresRepository)
- internal/state/repository_test.go (repository tests)
- internal/state/checkpoint.go (Checkpoint types and operations)
- internal/state/checkpoint_test.go (checkpoint tests)
- internal/state/recovery.go (RecoveryManager)
- internal/state/recovery_test.go (recovery tests)
- internal/state/cleanup.go (CheckpointCleanupService)
- queries/system_state.sql (sqlc queries for system_state)
- queries/checkpoints.sql (sqlc queries for checkpoints)
- migrations/006_checkpoints.up.sql (checkpoint table creation)
- migrations/006_checkpoints.down.sql (checkpoint table removal)
- tests/integration/state_persistence_test.go (integration tests)
