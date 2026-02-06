# Story 6.4: Incident Logging & Forensics

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want critical incidents logged persistently,
So that I can investigate issues after they occur.

## Acceptance Criteria

**Given** a critical event occurs (crash, SAFE MODE, loss detected)
**When** the incident is recorded
**Then** incidents table is populated with: incident_id, timestamp, type, severity, description, system_state_snapshot_json

**Given** I want to review incidents
**When** I query incidents table
**Then** I see all historical incidents with full context

**Given** I run `botctl status --incidents`
**When** the command executes
**Then** CLI displays recent incidents in human-readable format

## Tasks / Subtasks

- [ ] Create incidents database migration (AC: #1)
  - [ ] Create `migrations/006_incidents.up.sql`
  - [ ] Define incidents table schema (PostgreSQL)
  - [ ] Fields: incident_id (UUID PK), timestamp, type, severity
  - [ ] Fields: message (text), context_json (JSONB), resolved (boolean)
  - [ ] Add indexes on timestamp, type, severity, resolved
  - [ ] Create `migrations/006_incidents.down.sql`
  - [ ] Test migration up/down idempotency
  - [ ] Document schema decisions

- [ ] Define incident types and severity levels (AC: #1)
  - [ ] Create `internal/incidents/types.go`
  - [ ] Define IncidentType enum (CRASH, SAFE_MODE, LOSS, API_FAILURE)
  - [ ] Define Severity enum (CRITICAL, WARNING, INFO)
  - [ ] Implement String() methods for enums
  - [ ] Add validation methods
  - [ ] Document when each type should be used
  - [ ] Create type constants for common incidents

- [ ] Create incident model struct (AC: #1)
  - [ ] Create `internal/incidents/incident.go`
  - [ ] Define Incident struct with all fields
  - [ ] Use proper JSON/DB tags (snake_case)
  - [ ] Add timestamp validation
  - [ ] Include system state snapshot field (JSONB)
  - [ ] Add helper methods (IsResolved, IsCritical, etc.)
  - [ ] Document struct fields with godoc

- [ ] Implement incident repository (AC: #1, #2)
  - [ ] Create `internal/storage/incident_repository.go`
  - [ ] Define IncidentRepository interface
  - [ ] Implement CreateIncident(ctx, incident) method
  - [ ] Implement GetIncident(ctx, incidentID) method
  - [ ] Implement ListIncidents(ctx, filters) method
  - [ ] Implement MarkResolved(ctx, incidentID) method
  - [ ] Implement GetUnresolvedIncidents(ctx) method
  - [ ] Use sqlc for type-safe queries

- [ ] Create sqlc queries for incidents (AC: #1, #2)
  - [ ] Create `queries/incidents.sql`
  - [ ] Write CreateIncident query (-- name: CreateIncident :one)
  - [ ] Write GetIncident query (-- name: GetIncident :one)
  - [ ] Write ListIncidents query (-- name: ListIncidents :many)
  - [ ] Write GetUnresolvedIncidents query (-- name: GetUnresolvedIncidents :many)
  - [ ] Write MarkIncidentResolved query (-- name: MarkIncidentResolved :exec)
  - [ ] Write GetIncidentsByType query (-- name: GetIncidentsByType :many)
  - [ ] Run `sqlc generate` to create type-safe code

- [ ] Implement incident logger service (AC: #1)
  - [ ] Create `internal/incidents/logger.go`
  - [ ] Define IncidentLogger interface
  - [ ] Implement LogCrash(ctx, error, stackTrace) method
  - [ ] Implement LogSafeMode(ctx, reason, context) method
  - [ ] Implement LogLossDetected(ctx, expected, actual, diff) method
  - [ ] Implement LogAPIFailure(ctx, endpoint, errorRate) method
  - [ ] Capture system state snapshot for each incident
  - [ ] Use zerolog for structured logging

- [ ] Capture system state snapshots (AC: #1)
  - [ ] Create `internal/incidents/snapshot.go`
  - [ ] Define SystemStateSnapshot struct
  - [ ] Capture bot state (RUNNING/PAUSED/SAFE)
  - [ ] Capture mode (dry-run/paper/live)
  - [ ] Capture recent trades (last 5)
  - [ ] Capture current balances (all exchanges)
  - [ ] Capture active limits (trades today, exposure)
  - [ ] Serialize to JSON for storage

- [ ] Implement crash incident logging (AC: #1)
  - [ ] Detect crashes via panic recovery
  - [ ] Capture full stack trace
  - [ ] Extract error message and type
  - [ ] Capture goroutine state if available
  - [ ] Create CRASH incident with CRITICAL severity
  - [ ] Include PID and process info
  - [ ] Log to both database and errors.log
  - [ ] Send Telegram notification

- [ ] Implement SAFE MODE incident logging (AC: #1)
  - [ ] Detect SAFE MODE activation
  - [ ] Capture trigger reason (crash threshold, heartbeat, API errors)
  - [ ] Capture last successful trade details
  - [ ] Capture current error rates
  - [ ] Create SAFE_MODE incident with CRITICAL severity
  - [ ] Include mode transition history
  - [ ] Log to both database and errors.log
  - [ ] Send Telegram notification

- [ ] Implement loss detection incident logging (AC: #1)
  - [ ] Detect balance discrepancies >0.1%
  - [ ] Capture expected vs actual profit
  - [ ] Capture difference amount (USD)
  - [ ] Capture balance snapshots (before/after)
  - [ ] Create LOSS incident with CRITICAL severity
  - [ ] Include trade ID and reconciliation details
  - [ ] Log to both database and errors.log
  - [ ] Send Telegram notification with loss amount

- [ ] Implement API failure incident logging (AC: #1)
  - [ ] Detect API error rate threshold (>20%)
  - [ ] Capture error rate percentage
  - [ ] Capture failing endpoints
  - [ ] Capture error types distribution
  - [ ] Create API_FAILURE incident with WARNING severity
  - [ ] Include last N failed API calls
  - [ ] Log to both database and errors.log
  - [ ] Send Telegram notification if persists

- [ ] Implement incident query filters (AC: #2)
  - [ ] Create `internal/incidents/filters.go`
  - [ ] Define IncidentFilters struct
  - [ ] Filter by type (CRASH, SAFE_MODE, LOSS, API_FAILURE)
  - [ ] Filter by severity (CRITICAL, WARNING, INFO)
  - [ ] Filter by date range (start, end)
  - [ ] Filter by resolved status (true/false/all)
  - [ ] Support pagination (limit, offset)
  - [ ] Support ordering (timestamp DESC default)

- [ ] Implement CLI incidents command (AC: #3)
  - [ ] Create `cmd/botctl/incidents.go`
  - [ ] Implement `botctl status --incidents` command
  - [ ] Implement `botctl incidents list` command
  - [ ] Implement `botctl incidents show <id>` command
  - [ ] Display incidents in human-readable format
  - [ ] Color code by severity (red=CRITICAL, yellow=WARNING)
  - [ ] Show timestamp in local timezone
  - [ ] Support --json flag for machine-readable output

- [ ] Format incidents for CLI display (AC: #3)
  - [ ] Create `internal/incidents/formatter.go`
  - [ ] Format incident summary (one line per incident)
  - [ ] Format full incident details (multi-line with context)
  - [ ] Format system state snapshot (readable JSON)
  - [ ] Include relative timestamps ("2 hours ago")
  - [ ] Truncate long messages for list view
  - [ ] Highlight unresolved incidents
  - [ ] Add color coding via ANSI escape codes

- [ ] Implement incident resolution workflow (AC: #2)
  - [ ] Create MarkResolved(incidentID, notes) method
  - [ ] Update resolved field to true
  - [ ] Record resolution timestamp
  - [ ] Record resolution notes (optional)
  - [ ] Log resolution event
  - [ ] Support `botctl incidents resolve <id>` command
  - [ ] Require confirmation for bulk resolution
  - [ ] Update dashboard to show only unresolved

- [ ] Add incident metrics tracking
  - [ ] Track incident count by type
  - [ ] Track incident count by severity
  - [ ] Track time to resolution (MTTR)
  - [ ] Track incident frequency (per day/week)
  - [ ] Track unresolved incident count
  - [ ] Expose metrics via dashboard API
  - [ ] Create incident trend visualization
  - [ ] Alert on spike in incidents

- [ ] Implement incident dashboard view
  - [ ] Update dashboard API to include incidents
  - [ ] Add GET /incidents endpoint
  - [ ] Return last 10 unresolved incidents
  - [ ] Display incident banner on dashboard
  - [ ] Color code by severity
  - [ ] Link to full incident details
  - [ ] Auto-refresh every 10 seconds
  - [ ] Show "No incidents" when clean

- [ ] Implement forensics query helpers (AC: #2)
  - [ ] Create GetIncidentsBeforeCrash(ctx, crashTime) query
  - [ ] Create GetIncidentsRelatedToTrade(ctx, tradeID) query
  - [ ] Create GetIncidentTimeline(ctx, startTime, endTime) query
  - [ ] Create GetIncidentCorrelation(ctx, incidentID) query
  - [ ] Return related incidents (same timeframe)
  - [ ] Include system state changes
  - [ ] Support forensics investigation workflow
  - [ ] Document forensics patterns

- [ ] Implement incident context enrichment
  - [ ] Enrich with trade context (if related to trade)
  - [ ] Enrich with API call context (if related to API)
  - [ ] Enrich with system metrics at incident time
  - [ ] Enrich with recent log entries
  - [ ] Store enriched context in context_json field
  - [ ] Make context searchable
  - [ ] Support context filtering
  - [ ] Document context schema

- [ ] Add incident log rotation prevention
  - [ ] Incidents table is append-only (no DELETE)
  - [ ] Implement archive strategy for old incidents (>90 days)
  - [ ] Archive to separate table (incidents_archive)
  - [ ] Maintain indexes on archive table
  - [ ] Support querying archived incidents
  - [ ] Document retention policy
  - [ ] Create archive cleanup job
  - [ ] Test archive/restore workflow

- [ ] Implement incident deduplication
  - [ ] Detect duplicate incidents (same type within 5 minutes)
  - [ ] Update existing incident instead of creating new
  - [ ] Increment occurrence count
  - [ ] Update last_occurrence timestamp
  - [ ] Log deduplication event
  - [ ] Prevent incident spam
  - [ ] Support burst detection
  - [ ] Document deduplication logic

- [ ] Create comprehensive unit tests
  - [ ] Test IncidentType enum values
  - [ ] Test Severity enum values
  - [ ] Test Incident struct validation
  - [ ] Test incident repository methods
  - [ ] Test incident logger methods
  - [ ] Test system state snapshot capture
  - [ ] Test incident filters
  - [ ] Test incident formatting
  - [ ] Test incident resolution workflow
  - [ ] Test incident deduplication

- [ ] Create integration tests
  - [ ] Test incident creation flow (crash → database)
  - [ ] Test incident retrieval flow (database → CLI)
  - [ ] Test incident resolution flow (CLI → database)
  - [ ] Test incident query filters
  - [ ] Test forensics queries
  - [ ] Test incident dashboard display
  - [ ] Test Telegram notifications
  - [ ] Test concurrent incident logging
  - [ ] Test incident archive workflow

- [ ] Create forensics documentation
  - [ ] Document incident types and when they occur
  - [ ] Document system state snapshot structure
  - [ ] Document how to query incidents for investigation
  - [ ] Document common forensics patterns
  - [ ] Provide investigation checklist
  - [ ] Create troubleshooting guide
  - [ ] Document incident resolution workflow
  - [ ] Provide post-mortem template

- [ ] Update documentation
  - [ ] Document incident logging architecture
  - [ ] Document incident types and severity levels
  - [ ] Document incident query patterns
  - [ ] Document CLI incident commands
  - [ ] Document dashboard incident view
  - [ ] Document forensics workflow
  - [ ] Provide examples for common scenarios
  - [ ] Create incident response runbook

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements incident logging and forensics:
- **FR38:** Persistence état, snapshots, checkpoints, incidents dans PostgreSQL
- **FR40:** Logging JSON structuré événements significatifs
- **NFR-REL-3:** TOLÉRANCE ZÉRO perte données trades
- **NFR-MAINT-3:** Stack traces complètes en logs ERROR/CRITICAL
- **NFR-COMP-2:** Rétention logs ≥90j, export CSV fiscal

See: `_bmad-output/planning-artifacts/epics.md` lines 1577-1598 for Epic 6 Story 6.4 details.

### Database Schema

**Incidents Table (PostgreSQL):**

```sql
-- migrations/006_incidents.up.sql

BEGIN;

-- Incidents table for critical event tracking
CREATE TABLE IF NOT EXISTS incidents (
    incident_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Incident classification
    type VARCHAR(50) NOT NULL,  -- CRASH, SAFE_MODE, LOSS, API_FAILURE
    severity VARCHAR(20) NOT NULL,  -- CRITICAL, WARNING, INFO

    -- Incident details
    message TEXT NOT NULL,
    context_json JSONB NOT NULL DEFAULT '{}',

    -- Resolution tracking
    resolved BOOLEAN NOT NULL DEFAULT FALSE,
    resolved_at TIMESTAMPTZ,
    resolution_notes TEXT,

    -- Metadata
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes for efficient querying
CREATE INDEX idx_incidents_timestamp ON incidents(timestamp DESC);
CREATE INDEX idx_incidents_type ON incidents(type);
CREATE INDEX idx_incidents_severity ON incidents(severity);
CREATE INDEX idx_incidents_resolved ON incidents(resolved);
CREATE INDEX idx_incidents_type_timestamp ON incidents(type, timestamp DESC);
CREATE INDEX idx_incidents_unresolved ON incidents(resolved, timestamp DESC) WHERE resolved = FALSE;

-- Index for JSONB context queries
CREATE INDEX idx_incidents_context_json ON incidents USING GIN (context_json);

-- Trigger to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_incidents_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_incidents_updated_at
    BEFORE UPDATE ON incidents
    FOR EACH ROW
    EXECUTE FUNCTION update_incidents_updated_at();

-- Comments for documentation
COMMENT ON TABLE incidents IS 'Critical system incidents for forensics and post-mortem analysis';
COMMENT ON COLUMN incidents.incident_id IS 'Unique incident identifier (UUID)';
COMMENT ON COLUMN incidents.timestamp IS 'When the incident occurred (UTC)';
COMMENT ON COLUMN incidents.type IS 'Incident type: CRASH, SAFE_MODE, LOSS, API_FAILURE';
COMMENT ON COLUMN incidents.severity IS 'Incident severity: CRITICAL, WARNING, INFO';
COMMENT ON COLUMN incidents.message IS 'Human-readable incident description';
COMMENT ON COLUMN incidents.context_json IS 'Structured incident context (system state, stack trace, etc.)';
COMMENT ON COLUMN incidents.resolved IS 'Whether incident has been investigated and resolved';

COMMIT;
```

**Down Migration:**

```sql
-- migrations/006_incidents.down.sql

BEGIN;

DROP TRIGGER IF EXISTS trigger_incidents_updated_at ON incidents;
DROP FUNCTION IF EXISTS update_incidents_updated_at();

DROP INDEX IF EXISTS idx_incidents_context_json;
DROP INDEX IF EXISTS idx_incidents_unresolved;
DROP INDEX IF EXISTS idx_incidents_type_timestamp;
DROP INDEX IF EXISTS idx_incidents_resolved;
DROP INDEX IF EXISTS idx_incidents_severity;
DROP INDEX IF EXISTS idx_incidents_type;
DROP INDEX IF EXISTS idx_incidents_timestamp;

DROP TABLE IF EXISTS incidents;

COMMIT;
```

### Incident Types & Severity

**Incident Type Definitions:**

```go
// internal/incidents/types.go
package incidents

import (
	"fmt"
	"strings"
)

// IncidentType represents the category of incident.
type IncidentType int

const (
	// IncidentTypeCrash indicates bot process crashed.
	IncidentTypeCrash IncidentType = iota

	// IncidentTypeSafeMode indicates SAFE MODE was activated.
	IncidentTypeSafeMode

	// IncidentTypeLoss indicates unexplained loss detected.
	IncidentTypeLoss

	// IncidentTypeAPIFailure indicates API error rate threshold exceeded.
	IncidentTypeAPIFailure

	// IncidentTypeHeartbeatLost indicates heartbeat monitoring detected timeout.
	IncidentTypeHeartbeatLost

	// IncidentTypeConfigError indicates configuration validation failed.
	IncidentTypeConfigError

	// IncidentTypeManualStop indicates user triggered emergency stop.
	IncidentTypeManualStop
)

// String returns the string representation of the incident type.
func (t IncidentType) String() string {
	switch t {
	case IncidentTypeCrash:
		return "CRASH"
	case IncidentTypeSafeMode:
		return "SAFE_MODE"
	case IncidentTypeLoss:
		return "LOSS"
	case IncidentTypeAPIFailure:
		return "API_FAILURE"
	case IncidentTypeHeartbeatLost:
		return "HEARTBEAT_LOST"
	case IncidentTypeConfigError:
		return "CONFIG_ERROR"
	case IncidentTypeManualStop:
		return "MANUAL_STOP"
	default:
		return fmt.Sprintf("UNKNOWN(%d)", t)
	}
}

// ParseIncidentType parses a string into an IncidentType.
func ParseIncidentType(s string) (IncidentType, error) {
	switch strings.ToUpper(strings.TrimSpace(s)) {
	case "CRASH":
		return IncidentTypeCrash, nil
	case "SAFE_MODE", "SAFEMODE":
		return IncidentTypeSafeMode, nil
	case "LOSS":
		return IncidentTypeLoss, nil
	case "API_FAILURE", "APIFAILURE":
		return IncidentTypeAPIFailure, nil
	case "HEARTBEAT_LOST", "HEARTBEATLOST":
		return IncidentTypeHeartbeatLost, nil
	case "CONFIG_ERROR", "CONFIGERROR":
		return IncidentTypeConfigError, nil
	case "MANUAL_STOP", "MANUALSTOP":
		return IncidentTypeManualStop, nil
	default:
		return IncidentTypeCrash, fmt.Errorf("invalid incident type: %q", s)
	}
}

// Severity represents the severity level of an incident.
type Severity int

const (
	// SeverityCritical indicates critical incident requiring immediate attention.
	SeverityCritical Severity = iota

	// SeverityWarning indicates warning-level incident to be investigated.
	SeverityWarning

	// SeverityInfo indicates informational incident for audit trail.
	SeverityInfo
)

// String returns the string representation of the severity.
func (s Severity) String() string {
	switch s {
	case SeverityCritical:
		return "CRITICAL"
	case SeverityWarning:
		return "WARNING"
	case SeverityInfo:
		return "INFO"
	default:
		return fmt.Sprintf("UNKNOWN(%d)", s)
	}
}

// ParseSeverity parses a string into a Severity.
func ParseSeverity(str string) (Severity, error) {
	switch strings.ToUpper(strings.TrimSpace(str)) {
	case "CRITICAL", "CRIT":
		return SeverityCritical, nil
	case "WARNING", "WARN":
		return SeverityWarning, nil
	case "INFO", "INFORMATION":
		return SeverityInfo, nil
	default:
		return SeverityInfo, fmt.Errorf("invalid severity: %q", str)
	}
}

// IsCritical returns true if severity is critical.
func (s Severity) IsCritical() bool {
	return s == SeverityCritical
}

// IsWarning returns true if severity is warning.
func (s Severity) IsWarning() bool {
	return s == SeverityWarning
}
```

### Incident Model

**Incident Struct:**

```go
// internal/incidents/incident.go
package incidents

import (
	"encoding/json"
	"time"

	"github.com/google/uuid"
)

// Incident represents a critical system incident.
type Incident struct {
	// Identification
	IncidentID uuid.UUID `json:"incident_id" db:"incident_id"`
	Timestamp  time.Time `json:"timestamp" db:"timestamp"`

	// Classification
	Type     IncidentType `json:"type" db:"type"`
	Severity Severity     `json:"severity" db:"severity"`

	// Details
	Message     string                 `json:"message" db:"message"`
	ContextJSON map[string]interface{} `json:"context_json" db:"context_json"`

	// Resolution
	Resolved        bool       `json:"resolved" db:"resolved"`
	ResolvedAt      *time.Time `json:"resolved_at,omitempty" db:"resolved_at"`
	ResolutionNotes string     `json:"resolution_notes,omitempty" db:"resolution_notes"`

	// Metadata
	CreatedAt time.Time `json:"created_at" db:"created_at"`
	UpdatedAt time.Time `json:"updated_at" db:"updated_at"`
}

// NewIncident creates a new incident.
func NewIncident(incidentType IncidentType, severity Severity, message string, context map[string]interface{}) *Incident {
	now := time.Now().UTC()

	return &Incident{
		IncidentID:  uuid.New(),
		Timestamp:   now,
		Type:        incidentType,
		Severity:    severity,
		Message:     message,
		ContextJSON: context,
		Resolved:    false,
		CreatedAt:   now,
		UpdatedAt:   now,
	}
}

// IsResolved returns true if incident has been resolved.
func (i *Incident) IsResolved() bool {
	return i.Resolved
}

// IsCritical returns true if incident is critical severity.
func (i *Incident) IsCritical() bool {
	return i.Severity.IsCritical()
}

// IsWarning returns true if incident is warning severity.
func (i *Incident) IsWarning() bool {
	return i.Severity.IsWarning()
}

// Age returns how long ago the incident occurred.
func (i *Incident) Age() time.Duration {
	return time.Since(i.Timestamp)
}

// GetContextValue retrieves a value from context JSON.
func (i *Incident) GetContextValue(key string) (interface{}, bool) {
	if i.ContextJSON == nil {
		return nil, false
	}
	val, ok := i.ContextJSON[key]
	return val, ok
}

// SetContextValue sets a value in context JSON.
func (i *Incident) SetContextValue(key string, value interface{}) {
	if i.ContextJSON == nil {
		i.ContextJSON = make(map[string]interface{})
	}
	i.ContextJSON[key] = value
}

// ContextAsJSON returns context as JSON string.
func (i *Incident) ContextAsJSON() (string, error) {
	if i.ContextJSON == nil {
		return "{}", nil
	}

	data, err := json.MarshalIndent(i.ContextJSON, "", "  ")
	if err != nil {
		return "", err
	}

	return string(data), nil
}
```

### System State Snapshot

**Snapshot Capture:**

```go
// internal/incidents/snapshot.go
package incidents

import (
	"context"
	"time"

	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/marcel/bot_Abritage/internal/trading"
	"github.com/rs/zerolog/log"
)

// SystemStateSnapshot captures complete system state at incident time.
type SystemStateSnapshot struct {
	// Bot state
	BotState      string    `json:"bot_state"`       // RUNNING/PAUSED/SAFE
	TradingMode   string    `json:"trading_mode"`    // dry-run/paper/live
	CapturedAt    time.Time `json:"captured_at"`
	Uptime        int64     `json:"uptime_seconds"`

	// Recent activity
	RecentTrades  []TradeSnapshot   `json:"recent_trades,omitempty"`
	ActiveLimits  LimitsSnapshot    `json:"active_limits"`

	// Balances
	Balances map[string]float64 `json:"balances,omitempty"`

	// Error rates
	APIErrorRate float64 `json:"api_error_rate"`

	// Configuration
	ConfigSnapshot map[string]interface{} `json:"config_snapshot,omitempty"`
}

// TradeSnapshot is a minimal trade summary for incident context.
type TradeSnapshot struct {
	TradeID     string    `json:"trade_id"`
	Timestamp   time.Time `json:"timestamp"`
	Pair        string    `json:"pair"`
	AmountUSD   float64   `json:"amount_usd"`
	NetProfit   float64   `json:"net_profit"`
	Status      string    `json:"status"`
	IsDryRun    bool      `json:"is_dry_run"`
}

// LimitsSnapshot captures current limit state.
type LimitsSnapshot struct {
	MaxTradesPerDay      int     `json:"max_trades_per_day"`
	TradesExecutedToday  int     `json:"trades_executed_today"`
	MaxAmountPerTradeUSD float64 `json:"max_amount_per_trade_usd"`
	MaxTotalExposureUSD  float64 `json:"max_total_exposure_usd"`
	CurrentExposureUSD   float64 `json:"current_exposure_usd"`
}

// SnapshotCapture captures system state snapshot for incident logging.
type SnapshotCapture struct {
	store        storage.Store
	modeManager  *trading.ModeManager
	startTime    time.Time
}

// NewSnapshotCapture creates a new snapshot capture service.
func NewSnapshotCapture(store storage.Store, modeManager *trading.ModeManager, startTime time.Time) *SnapshotCapture {
	return &SnapshotCapture{
		store:       store,
		modeManager: modeManager,
		startTime:   startTime,
	}
}

// CaptureSystemState captures current system state snapshot.
func (sc *SnapshotCapture) CaptureSystemState(ctx context.Context) (*SystemStateSnapshot, error) {
	snapshot := &SystemStateSnapshot{
		CapturedAt: time.Now().UTC(),
		Uptime:     int64(time.Since(sc.startTime).Seconds()),
	}

	// Capture bot state
	systemState, err := sc.store.GetSystemState(ctx)
	if err != nil {
		log.Warn().Err(err).Msg("failed to get system state for snapshot")
		snapshot.BotState = "UNKNOWN"
	} else {
		snapshot.BotState = systemState.State
	}

	// Capture trading mode
	if sc.modeManager != nil {
		snapshot.TradingMode = sc.modeManager.GetMode().String()
	} else {
		snapshot.TradingMode = "unknown"
	}

	// Capture recent trades (last 5)
	trades, err := sc.store.ListRecentTrades(ctx, 5)
	if err != nil {
		log.Warn().Err(err).Msg("failed to get recent trades for snapshot")
	} else {
		snapshot.RecentTrades = make([]TradeSnapshot, len(trades))
		for i, trade := range trades {
			snapshot.RecentTrades[i] = TradeSnapshot{
				TradeID:   trade.TradeID,
				Timestamp: trade.Timestamp,
				Pair:      trade.Pair,
				AmountUSD: trade.AmountUSD,
				NetProfit: trade.NetProfit,
				Status:    trade.Status,
				IsDryRun:  trade.IsDryRun,
			}
		}
	}

	// Capture active limits
	limitsState, err := sc.store.GetLimitsState(ctx)
	if err != nil {
		log.Warn().Err(err).Msg("failed to get limits state for snapshot")
	} else {
		snapshot.ActiveLimits = LimitsSnapshot{
			MaxTradesPerDay:      limitsState.MaxTradesPerDay,
			TradesExecutedToday:  limitsState.TradesExecutedToday,
			MaxAmountPerTradeUSD: limitsState.MaxAmountPerTradeUSD,
			MaxTotalExposureUSD:  limitsState.MaxTotalExposureUSD,
			CurrentExposureUSD:   limitsState.CurrentExposureUSD,
		}
	}

	// Note: Balances and API error rate would be captured if available
	// For now, we'll set them to default values
	snapshot.Balances = make(map[string]float64)
	snapshot.APIErrorRate = 0.0

	return snapshot, nil
}

// SnapshotToContext converts snapshot to context map for incident.
func SnapshotToContext(snapshot *SystemStateSnapshot) map[string]interface{} {
	if snapshot == nil {
		return make(map[string]interface{})
	}

	return map[string]interface{}{
		"bot_state":      snapshot.BotState,
		"trading_mode":   snapshot.TradingMode,
		"captured_at":    snapshot.CapturedAt.Format(time.RFC3339),
		"uptime_seconds": snapshot.Uptime,
		"recent_trades":  snapshot.RecentTrades,
		"active_limits":  snapshot.ActiveLimits,
		"balances":       snapshot.Balances,
		"api_error_rate": snapshot.APIErrorRate,
	}
}
```

### Incident Logger Service

**Incident Logger Implementation:**

```go
// internal/incidents/logger.go
package incidents

import (
	"context"
	"fmt"
	"runtime"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/notifications"
	"github.com/marcel/bot_Abritage/internal/storage"
)

// Logger logs critical incidents to database and sends notifications.
type Logger struct {
	store            storage.Store
	snapshotCapture  *SnapshotCapture
	notifier         notifications.Notifier
	deduplicateCache map[string]time.Time // incident type → last occurrence
}

// NewLogger creates a new incident logger.
func NewLogger(store storage.Store, snapshotCapture *SnapshotCapture, notifier notifications.Notifier) *Logger {
	return &Logger{
		store:            store,
		snapshotCapture:  snapshotCapture,
		notifier:         notifier,
		deduplicateCache: make(map[string]time.Time),
	}
}

// LogCrash logs a crash incident.
func (l *Logger) LogCrash(ctx context.Context, err error, stackTrace string) error {
	// Check deduplication (allow crash incidents every time - don't deduplicate)
	// Crashes are critical and should always be logged

	// Capture system state
	snapshot, snapErr := l.snapshotCapture.CaptureSystemState(ctx)
	if snapErr != nil {
		log.Warn().Err(snapErr).Msg("failed to capture system state for crash incident")
	}

	// Build context
	context := SnapshotToContext(snapshot)
	context["error_message"] = err.Error()
	context["stack_trace"] = stackTrace
	context["goroutines"] = runtime.NumGoroutine()

	// Create incident
	incident := NewIncident(
		IncidentTypeCrash,
		SeverityCritical,
		fmt.Sprintf("Bot crashed: %s", err.Error()),
		context,
	)

	// Persist incident
	if err := l.store.CreateIncident(ctx, incident); err != nil {
		log.Error().Err(err).Msg("failed to persist crash incident")
		return fmt.Errorf("persisting crash incident: %w", err)
	}

	// Log to zerolog
	log.Error().
		Str("incident_id", incident.IncidentID.String()).
		Str("type", incident.Type.String()).
		Err(err).
		Str("stack_trace", stackTrace).
		Msg("INCIDENT: Bot crashed")

	// Send Telegram notification
	if l.notifier != nil {
		message := fmt.Sprintf(
			"🚨 CRASH DÉTECTÉ\n\n"+
				"Incident ID: %s\n"+
				"Heure: %s\n"+
				"Erreur: %s\n\n"+
				"Le bot a crashé et nécessite une investigation.",
			incident.IncidentID.String()[:8],
			incident.Timestamp.Format("2006-01-02 15:04:05"),
			err.Error(),
		)

		if notifErr := l.notifier.SendMessage(ctx, message); notifErr != nil {
			log.Error().Err(notifErr).Msg("failed to send crash notification")
		}
	}

	return nil
}

// LogSafeMode logs a SAFE MODE activation incident.
func (l *Logger) LogSafeMode(ctx context.Context, reason string, triggerContext map[string]interface{}) error {
	// Check deduplication (5 minutes)
	if l.shouldDeduplicate(IncidentTypeSafeMode, 5*time.Minute) {
		log.Debug().Msg("SAFE MODE incident deduplicated (within 5 minutes)")
		return nil
	}

	// Capture system state
	snapshot, snapErr := l.snapshotCapture.CaptureSystemState(ctx)
	if snapErr != nil {
		log.Warn().Err(snapErr).Msg("failed to capture system state for SAFE MODE incident")
	}

	// Build context
	context := SnapshotToContext(snapshot)
	context["reason"] = reason
	for k, v := range triggerContext {
		context[k] = v
	}

	// Create incident
	incident := NewIncident(
		IncidentTypeSafeMode,
		SeverityCritical,
		fmt.Sprintf("SAFE MODE activé: %s", reason),
		context,
	)

	// Persist incident
	if err := l.store.CreateIncident(ctx, incident); err != nil {
		log.Error().Err(err).Msg("failed to persist SAFE MODE incident")
		return fmt.Errorf("persisting SAFE MODE incident: %w", err)
	}

	// Log to zerolog
	log.Error().
		Str("incident_id", incident.IncidentID.String()).
		Str("type", incident.Type.String()).
		Str("reason", reason).
		Interface("context", triggerContext).
		Msg("INCIDENT: SAFE MODE activated")

	// Send Telegram notification
	if l.notifier != nil {
		message := fmt.Sprintf(
			"⚠️ SAFE MODE ACTIVÉ\n\n"+
				"Incident ID: %s\n"+
				"Heure: %s\n"+
				"Raison: %s\n\n"+
				"Le trading a été désactivé automatiquement pour protéger le capital.",
			incident.IncidentID.String()[:8],
			incident.Timestamp.Format("2006-01-02 15:04:05"),
			reason,
		)

		if notifErr := l.notifier.SendMessage(ctx, message); notifErr != nil {
			log.Error().Err(notifErr).Msg("failed to send SAFE MODE notification")
		}
	}

	// Update deduplication cache
	l.deduplicateCache[IncidentTypeSafeMode.String()] = time.Now()

	return nil
}

// LogLossDetected logs an unexplained loss detection incident.
func (l *Logger) LogLossDetected(ctx context.Context, expectedProfit, actualProfit, difference float64, tradeID string) error {
	// Check deduplication (1 minute for loss incidents - they're critical)
	if l.shouldDeduplicate(IncidentTypeLoss, 1*time.Minute) {
		log.Debug().Msg("Loss incident deduplicated (within 1 minute)")
		return nil
	}

	// Capture system state
	snapshot, snapErr := l.snapshotCapture.CaptureSystemState(ctx)
	if snapErr != nil {
		log.Warn().Err(snapErr).Msg("failed to capture system state for loss incident")
	}

	// Build context
	context := SnapshotToContext(snapshot)
	context["trade_id"] = tradeID
	context["expected_profit"] = expectedProfit
	context["actual_profit"] = actualProfit
	context["difference"] = difference
	context["difference_percent"] = (difference / expectedProfit) * 100.0

	// Create incident
	incident := NewIncident(
		IncidentTypeLoss,
		SeverityCritical,
		fmt.Sprintf("Perte inexpliquée détectée: attendu $%.2f, réel $%.2f, différence $%.2f", expectedProfit, actualProfit, difference),
		context,
	)

	// Persist incident
	if err := l.store.CreateIncident(ctx, incident); err != nil {
		log.Error().Err(err).Msg("failed to persist loss incident")
		return fmt.Errorf("persisting loss incident: %w", err)
	}

	// Log to zerolog
	log.Error().
		Str("incident_id", incident.IncidentID.String()).
		Str("type", incident.Type.String()).
		Str("trade_id", tradeID).
		Float64("expected_profit", expectedProfit).
		Float64("actual_profit", actualProfit).
		Float64("difference", difference).
		Msg("INCIDENT: Unexplained loss detected")

	// Send Telegram notification
	if l.notifier != nil {
		message := fmt.Sprintf(
			"💰 PERTE INEXPLIQUÉE DÉTECTÉE\n\n"+
				"Incident ID: %s\n"+
				"Heure: %s\n"+
				"Trade ID: %s\n"+
				"Profit attendu: $%.2f\n"+
				"Profit réel: $%.2f\n"+
				"Différence: $%.2f\n\n"+
				"Le trading a été automatiquement mis en pause.",
			incident.IncidentID.String()[:8],
			incident.Timestamp.Format("2006-01-02 15:04:05"),
			tradeID,
			expectedProfit,
			actualProfit,
			difference,
		)

		if notifErr := l.notifier.SendMessage(ctx, message); notifErr != nil {
			log.Error().Err(notifErr).Msg("failed to send loss notification")
		}
	}

	// Update deduplication cache
	l.deduplicateCache[IncidentTypeLoss.String()] = time.Now()

	return nil
}

// LogAPIFailure logs API error rate threshold incident.
func (l *Logger) LogAPIFailure(ctx context.Context, errorRate float64, failingEndpoints []string) error {
	// Check deduplication (10 minutes for API failures)
	if l.shouldDeduplicate(IncidentTypeAPIFailure, 10*time.Minute) {
		log.Debug().Msg("API failure incident deduplicated (within 10 minutes)")
		return nil
	}

	// Capture system state
	snapshot, snapErr := l.snapshotCapture.CaptureSystemState(ctx)
	if snapErr != nil {
		log.Warn().Err(snapErr).Msg("failed to capture system state for API failure incident")
	}

	// Build context
	context := SnapshotToContext(snapshot)
	context["error_rate"] = errorRate
	context["error_rate_percent"] = errorRate * 100.0
	context["failing_endpoints"] = failingEndpoints

	// Create incident
	incident := NewIncident(
		IncidentTypeAPIFailure,
		SeverityWarning,
		fmt.Sprintf("Taux d'erreur API élevé: %.1f%% (seuil: 20%%)", errorRate*100.0),
		context,
	)

	// Persist incident
	if err := l.store.CreateIncident(ctx, incident); err != nil {
		log.Error().Err(err).Msg("failed to persist API failure incident")
		return fmt.Errorf("persisting API failure incident: %w", err)
	}

	// Log to zerolog
	log.Warn().
		Str("incident_id", incident.IncidentID.String()).
		Str("type", incident.Type.String()).
		Float64("error_rate", errorRate).
		Strs("failing_endpoints", failingEndpoints).
		Msg("INCIDENT: API error rate threshold exceeded")

	// Send Telegram notification (only if persists)
	if l.notifier != nil && errorRate >= 0.30 {
		message := fmt.Sprintf(
			"⚠️ TAUX D'ERREUR API ÉLEVÉ\n\n"+
				"Incident ID: %s\n"+
				"Heure: %s\n"+
				"Taux d'erreur: %.1f%%\n"+
				"Endpoints affectés: %d\n\n"+
				"Surveillance accrue recommandée.",
			incident.IncidentID.String()[:8],
			incident.Timestamp.Format("2006-01-02 15:04:05"),
			errorRate*100.0,
			len(failingEndpoints),
		)

		if notifErr := l.notifier.SendMessage(ctx, message); notifErr != nil {
			log.Error().Err(notifErr).Msg("failed to send API failure notification")
		}
	}

	// Update deduplication cache
	l.deduplicateCache[IncidentTypeAPIFailure.String()] = time.Now()

	return nil
}

// shouldDeduplicate checks if incident should be deduplicated.
func (l *Logger) shouldDeduplicate(incidentType IncidentType, window time.Duration) bool {
	lastOccurrence, exists := l.deduplicateCache[incidentType.String()]
	if !exists {
		return false
	}

	return time.Since(lastOccurrence) < window
}
```

### sqlc Queries

**Incidents Queries:**

```sql
-- queries/incidents.sql

-- name: CreateIncident :one
INSERT INTO incidents (
    incident_id,
    timestamp,
    type,
    severity,
    message,
    context_json,
    resolved
) VALUES (
    $1, $2, $3, $4, $5, $6, $7
) RETURNING *;

-- name: GetIncident :one
SELECT * FROM incidents
WHERE incident_id = $1;

-- name: ListIncidents :many
SELECT * FROM incidents
ORDER BY timestamp DESC
LIMIT $1 OFFSET $2;

-- name: GetUnresolvedIncidents :many
SELECT * FROM incidents
WHERE resolved = FALSE
ORDER BY timestamp DESC
LIMIT $1;

-- name: GetIncidentsByType :many
SELECT * FROM incidents
WHERE type = $1
ORDER BY timestamp DESC
LIMIT $2 OFFSET $3;

-- name: GetIncidentsBySeverity :many
SELECT * FROM incidents
WHERE severity = $1
ORDER BY timestamp DESC
LIMIT $2 OFFSET $3;

-- name: GetIncidentsInTimeRange :many
SELECT * FROM incidents
WHERE timestamp >= $1 AND timestamp <= $2
ORDER BY timestamp DESC;

-- name: MarkIncidentResolved :exec
UPDATE incidents
SET resolved = TRUE,
    resolved_at = $2,
    resolution_notes = $3,
    updated_at = NOW()
WHERE incident_id = $1;

-- name: CountIncidentsByType :one
SELECT COUNT(*) FROM incidents
WHERE type = $1;

-- name: CountUnresolvedIncidents :one
SELECT COUNT(*) FROM incidents
WHERE resolved = FALSE;

-- name: GetRecentIncidents :many
SELECT * FROM incidents
WHERE timestamp >= NOW() - INTERVAL '24 hours'
ORDER BY timestamp DESC;
```

### CLI Incidents Command

**CLI Implementation:**

```go
// cmd/botctl/incidents.go
package main

import (
	"context"
	"fmt"
	"os"
	"strings"
	"text/tabwriter"
	"time"

	"github.com/spf13/cobra"

	"github.com/marcel/bot_Abritage/internal/incidents"
	"github.com/marcel/bot_Abritage/internal/storage"
)

var incidentsCmd = &cobra.Command{
	Use:   "incidents",
	Short: "Gestion des incidents critiques",
	Long:  "Commandes pour consulter et gérer les incidents critiques du système",
}

var incidentsListCmd = &cobra.Command{
	Use:   "list",
	Short: "Liste les incidents récents",
	RunE:  runIncidentsList,
}

var incidentsShowCmd = &cobra.Command{
	Use:   "show <incident-id>",
	Short: "Affiche les détails d'un incident",
	Args:  cobra.ExactArgs(1),
	RunE:  runIncidentsShow,
}

var incidentsResolveCmd = &cobra.Command{
	Use:   "resolve <incident-id>",
	Short: "Marque un incident comme résolu",
	Args:  cobra.ExactArgs(1),
	RunE:  runIncidentsResolve,
}

func init() {
	// Add subcommands
	incidentsCmd.AddCommand(incidentsListCmd)
	incidentsCmd.AddCommand(incidentsShowCmd)
	incidentsCmd.AddCommand(incidentsResolveCmd)

	// Flags for list command
	incidentsListCmd.Flags().IntP("limit", "n", 10, "Nombre d'incidents à afficher")
	incidentsListCmd.Flags().StringP("type", "t", "", "Filtrer par type (CRASH, SAFE_MODE, LOSS, API_FAILURE)")
	incidentsListCmd.Flags().StringP("severity", "s", "", "Filtrer par sévérité (CRITICAL, WARNING, INFO)")
	incidentsListCmd.Flags().BoolP("unresolved", "u", false, "Afficher uniquement les incidents non résolus")
	incidentsListCmd.Flags().BoolP("json", "j", false, "Sortie au format JSON")

	// Flags for resolve command
	incidentsResolveCmd.Flags().StringP("notes", "n", "", "Notes de résolution")

	// Add to root command
	rootCmd.AddCommand(incidentsCmd)
}

func runIncidentsList(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Get flags
	limit, _ := cmd.Flags().GetInt("limit")
	typeFilter, _ := cmd.Flags().GetString("type")
	severityFilter, _ := cmd.Flags().GetString("severity")
	unresolvedOnly, _ := cmd.Flags().GetBool("unresolved")
	jsonOutput, _ := cmd.Flags().GetBool("json")

	// Connect to database
	store, err := storage.NewStore(cfg.DatabaseURL)
	if err != nil {
		return fmt.Errorf("connecting to database: %w", err)
	}
	defer store.Close()

	// Build filters
	filters := &incidents.Filters{
		Limit:          limit,
		UnresolvedOnly: unresolvedOnly,
	}

	if typeFilter != "" {
		incidentType, err := incidents.ParseIncidentType(typeFilter)
		if err != nil {
			return fmt.Errorf("invalid type filter: %w", err)
		}
		filters.Type = &incidentType
	}

	if severityFilter != "" {
		severity, err := incidents.ParseSeverity(severityFilter)
		if err != nil {
			return fmt.Errorf("invalid severity filter: %w", err)
		}
		filters.Severity = &severity
	}

	// Query incidents
	incidentList, err := store.ListIncidents(ctx, filters)
	if err != nil {
		return fmt.Errorf("listing incidents: %w", err)
	}

	// Output
	if jsonOutput {
		return outputIncidentsJSON(incidentList)
	}

	return outputIncidentsTable(incidentList)
}

func runIncidentsShow(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	incidentID := args[0]

	// Connect to database
	store, err := storage.NewStore(cfg.DatabaseURL)
	if err != nil {
		return fmt.Errorf("connecting to database: %w", err)
	}
	defer store.Close()

	// Get incident
	incident, err := store.GetIncident(ctx, incidentID)
	if err != nil {
		return fmt.Errorf("getting incident: %w", err)
	}

	// Display incident details
	return displayIncidentDetails(incident)
}

func runIncidentsResolve(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	incidentID := args[0]
	notes, _ := cmd.Flags().GetString("notes")

	// Connect to database
	store, err := storage.NewStore(cfg.DatabaseURL)
	if err != nil {
		return fmt.Errorf("connecting to database: %w", err)
	}
	defer store.Close()

	// Mark as resolved
	if err := store.MarkIncidentResolved(ctx, incidentID, notes); err != nil {
		return fmt.Errorf("marking incident as resolved: %w", err)
	}

	fmt.Printf("✓ Incident %s marqué comme résolu\n", incidentID[:8])

	return nil
}

func outputIncidentsTable(incidents []*incidents.Incident) error {
	if len(incidents) == 0 {
		fmt.Println("Aucun incident trouvé")
		return nil
	}

	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	defer w.Flush()

	// Header
	fmt.Fprintln(w, "ID\tTYPE\tSÉVÉRITÉ\tHEURE\tMESSAGE\tRÉSOLU")
	fmt.Fprintln(w, strings.Repeat("-", 100))

	// Rows
	for _, incident := range incidents {
		// Format severity with color
		severityStr := formatSeverity(incident.Severity)

		// Format timestamp (relative)
		timeStr := formatRelativeTime(incident.Timestamp)

		// Truncate message
		message := incident.Message
		if len(message) > 50 {
			message = message[:47] + "..."
		}

		// Resolved status
		resolvedStr := "Non"
		if incident.Resolved {
			resolvedStr = "Oui"
		}

		fmt.Fprintf(w, "%s\t%s\t%s\t%s\t%s\t%s\n",
			incident.IncidentID.String()[:8],
			incident.Type.String(),
			severityStr,
			timeStr,
			message,
			resolvedStr,
		)
	}

	return nil
}

func displayIncidentDetails(incident *incidents.Incident) error {
	fmt.Printf("\n=== Incident %s ===\n\n", incident.IncidentID.String())
	fmt.Printf("Type:       %s\n", incident.Type.String())
	fmt.Printf("Sévérité:   %s\n", formatSeverity(incident.Severity))
	fmt.Printf("Heure:      %s (%s)\n", incident.Timestamp.Format("2006-01-02 15:04:05"), formatRelativeTime(incident.Timestamp))
	fmt.Printf("Message:    %s\n", incident.Message)
	fmt.Printf("Résolu:     %v\n", incident.Resolved)

	if incident.Resolved && incident.ResolvedAt != nil {
		fmt.Printf("Résolu le:  %s\n", incident.ResolvedAt.Format("2006-01-02 15:04:05"))
		if incident.ResolutionNotes != "" {
			fmt.Printf("Notes:      %s\n", incident.ResolutionNotes)
		}
	}

	fmt.Println("\nContexte:")
	contextJSON, err := incident.ContextAsJSON()
	if err != nil {
		fmt.Printf("Erreur lors de la récupération du contexte: %v\n", err)
	} else {
		fmt.Println(contextJSON)
	}

	fmt.Println()

	return nil
}

func formatSeverity(severity incidents.Severity) string {
	switch severity {
	case incidents.SeverityCritical:
		return "\033[31mCRITICAL\033[0m" // Red
	case incidents.SeverityWarning:
		return "\033[33mWARNING\033[0m"  // Yellow
	case incidents.SeverityInfo:
		return "\033[36mINFO\033[0m"     // Cyan
	default:
		return severity.String()
	}
}

func formatRelativeTime(t time.Time) string {
	duration := time.Since(t)

	if duration < time.Minute {
		return "à l'instant"
	} else if duration < time.Hour {
		minutes := int(duration.Minutes())
		return fmt.Sprintf("il y a %d min", minutes)
	} else if duration < 24*time.Hour {
		hours := int(duration.Hours())
		return fmt.Sprintf("il y a %d h", hours)
	} else {
		days := int(duration.Hours() / 24)
		return fmt.Sprintf("il y a %d j", days)
	}
}
```

### Unit Tests

**Incident Types Tests:**

```go
// internal/incidents/types_test.go
package incidents

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestIncidentType_String(t *testing.T) {
	tests := []struct {
		name string
		typ  IncidentType
		want string
	}{
		{
			name: "crash type",
			typ:  IncidentTypeCrash,
			want: "CRASH",
		},
		{
			name: "safe mode type",
			typ:  IncidentTypeSafeMode,
			want: "SAFE_MODE",
		},
		{
			name: "loss type",
			typ:  IncidentTypeLoss,
			want: "LOSS",
		},
		{
			name: "api failure type",
			typ:  IncidentTypeAPIFailure,
			want: "API_FAILURE",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := tt.typ.String()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestParseIncidentType(t *testing.T) {
	tests := []struct {
		name    string
		input   string
		want    IncidentType
		wantErr bool
	}{
		{
			name:    "parse CRASH",
			input:   "CRASH",
			want:    IncidentTypeCrash,
			wantErr: false,
		},
		{
			name:    "parse SAFE_MODE",
			input:   "SAFE_MODE",
			want:    IncidentTypeSafeMode,
			wantErr: false,
		},
		{
			name:    "parse invalid",
			input:   "INVALID",
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParseIncidentType(tt.input)

			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
				assert.Equal(t, tt.want, got)
			}
		})
	}
}

func TestSeverity_String(t *testing.T) {
	tests := []struct {
		name     string
		severity Severity
		want     string
	}{
		{
			name:     "critical severity",
			severity: SeverityCritical,
			want:     "CRITICAL",
		},
		{
			name:     "warning severity",
			severity: SeverityWarning,
			want:     "WARNING",
		},
		{
			name:     "info severity",
			severity: SeverityInfo,
			want:     "INFO",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := tt.severity.String()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestSeverity_IsCritical(t *testing.T) {
	assert.True(t, SeverityCritical.IsCritical())
	assert.False(t, SeverityWarning.IsCritical())
	assert.False(t, SeverityInfo.IsCritical())
}
```

### Critical Go Patterns

**🚨 INCIDENT LOGGING GOLDEN RULES:**

1. **ALWAYS capture system state** → Include full context in every incident
2. **NEVER lose incident data** → Database persistence is mandatory
3. **ALWAYS log to both DB and files** → Dual logging for redundancy
4. **NEVER block on incident logging** → Async logging, fail gracefully
5. **ALWAYS deduplicate similar incidents** → Prevent incident spam
6. **ALWAYS send critical notifications** → Telegram for CRASH, SAFE_MODE, LOSS
7. **NEVER modify incidents** → Append-only, immutable audit trail
8. **ALWAYS include timestamps (UTC)** → ISO 8601 format

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Lose incident if database fails
incident := NewIncident(...)
store.CreateIncident(ctx, incident) // No error handling!

// ❌ WRONG - Block execution on incident logging
logIncident(incident) // Synchronous, could hang

// ❌ WRONG - Incomplete context
incident.Message = "Something failed" // No stack trace, no state!

// ❌ WRONG - Log duplicate incidents
for i := 0; i < 100; i++ {
	logIncident("API failed") // Spam!
}
```

**Correct Patterns:**

```go
// ✅ CORRECT - Handle errors gracefully
if err := logger.LogCrash(ctx, crashErr, stackTrace); err != nil {
	log.Error().Err(err).Msg("failed to log crash incident (non-fatal)")
	// Continue - don't crash while logging crash!
}

// ✅ CORRECT - Async logging (if needed)
go func() {
	if err := logger.LogIncident(ctx, incident); err != nil {
		log.Error().Err(err).Msg("incident logging failed")
	}
}()

// ✅ CORRECT - Rich context
snapshot, _ := snapshotCapture.CaptureSystemState(ctx)
context := SnapshotToContext(snapshot)
context["error"] = err.Error()
context["stack_trace"] = debug.Stack()

// ✅ CORRECT - Deduplication
if logger.shouldDeduplicate(IncidentTypeAPIFailure, 10*time.Minute) {
	return nil // Skip duplicate
}
```

### References

**Story Source:**
- Epic 6, Story 6.4: `_bmad-output/planning-artifacts/epics.md` lines 1577-1598

**Functional Requirements:**
- **FR38:** Persistence état, snapshots, checkpoints, incidents dans PostgreSQL
- **FR40:** Logging JSON structuré événements significatifs
- **FR45:** Traçabilité complète chaque euro (audit trail)

**Non-Functional Requirements:**
- **NFR-REL-3:** TOLÉRANCE ZÉRO perte données trades
- **NFR-MAINT-3:** Stack traces complètes en logs ERROR/CRITICAL
- **NFR-COMP-2:** Rétention logs ≥90j, export CSV fiscal

**Architecture Requirements:**
- **ARCH-5:** Databases (SQLite + PostgreSQL + Redis)
- **ARCH-6:** sqlc v1.27+ (type-safe code generation)
- **ARCH-7:** golang-migrate v4.17+ (migrations versionnées)
- **ARCH-15:** Structured Logging (zerolog)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring (system_state table)
- Story 2.6: SAFE MODE implementation
- Story 5.3: Trade execution with balance snapshots
- Story 5.4: Loss detection & auto-pause
- Story 6.1: Database schema & migrations (audit tables)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Database patterns (PostgreSQL, sqlc, migrations)
- Error handling (context wrapping, logging)
- Structured logging (zerolog)

**External Documentation:**
- [PostgreSQL JSONB](https://www.postgresql.org/docs/current/datatype-json.html)
- [golang-migrate](https://github.com/golang-migrate/migrate)
- [sqlc](https://docs.sqlc.dev/)
- [zerolog](https://github.com/rs/zerolog)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- migrations/006_incidents.up.sql (incidents table migration)
- migrations/006_incidents.down.sql (rollback migration)
- queries/incidents.sql (sqlc queries)
- internal/incidents/types.go (incident types and severity)
- internal/incidents/types_test.go (types tests)
- internal/incidents/incident.go (incident model)
- internal/incidents/incident_test.go (incident tests)
- internal/incidents/snapshot.go (system state snapshot)
- internal/incidents/snapshot_test.go (snapshot tests)
- internal/incidents/logger.go (incident logger service)
- internal/incidents/logger_test.go (logger tests)
- internal/incidents/filters.go (incident query filters)
- internal/incidents/formatter.go (CLI formatting)
- internal/storage/incident_repository.go (incident repository)
- internal/storage/incident_repository_test.go (repository tests)
- cmd/botctl/incidents.go (CLI incidents command)
- tests/integration/incident_logging_test.go (integration tests)
