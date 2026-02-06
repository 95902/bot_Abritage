# Story 6.1: Database Schema & Migrations - Audit Tables (sqlc + golang-migrate)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **Developer (User #0)**,
I want additional audit-specific database tables for comprehensive compliance,
So that incident tracking and forensic analysis are complete.

## Acceptance Criteria

**Given** the project uses sqlc and golang-migrate
**When** I create a migration file
**Then** migrations are versioned: 006_incidents.up.sql and 006_incidents.down.sql

**⚠️ Note:** Les tables `trades` (Epic 5), `system_state` (Epic 2), et `heartbeats` (Epic 2) sont créées par leurs epics respectifs. Epic 6 ajoute uniquement les tables d'audit additionnelles.

**Given** Epic 6 migrations run
**When** the bot starts
**Then** the following audit table is created:
- incidents (critical events: crash, safe_mode, unexplained_loss, api_failures)

**Given** incidents table is created
**When** I inspect the schema
**Then** it includes:
- incident_id (UUID PK)
- timestamp (ISO 8601)
- type (CRASH/SAFE_MODE/LOSS/API_FAILURE)
- severity (CRITICAL/WARNING/INFO)
- message (text description)
- context_json (JSONB: additional data)
- resolved (boolean)

**Given** I write SQL queries in queries/ directory
**When** I run sqlc generate
**Then** type-safe Go code is generated in internal/storage

**And** PostgreSQL is used for incidents table (operational data)
**And** incidents table supports forensics and post-mortem analysis
**And** Migration dependencies: requires Epic 2 (system_state, heartbeats) and Epic 5 (trades) migrations to exist

## Tasks / Subtasks

- [ ] Setup sqlc configuration (AC: #4)
  - [ ] Create `sqlc.yaml` in project root
  - [ ] Configure version 2 schema
  - [ ] Define PostgreSQL database connection
  - [ ] Set output directory: internal/storage/postgres
  - [ ] Configure SQL package name
  - [ ] Enable emit_json_tags: true
  - [ ] Enable emit_db_tags: true
  - [ ] Enable emit_empty_slices: true
  - [ ] Document sqlc workflow

- [ ] Create migration directory structure (AC: #1)
  - [ ] Create `migrations/` directory in project root
  - [ ] Create subdirectory `migrations/postgres/` for PostgreSQL migrations
  - [ ] Create subdirectory `migrations/sqlite/` for SQLite migrations
  - [ ] Create README.md documenting migration conventions
  - [ ] Document up/down migration pairing requirement
  - [ ] Document sequential numbering (001, 002, 003...)
  - [ ] Document idempotency requirement

- [ ] Create incidents table migration (AC: #2, #3)
  - [ ] Create `migrations/postgres/006_incidents.up.sql`
  - [ ] Create `migrations/postgres/006_incidents.down.sql`
  - [ ] Define incidents table schema (PostgreSQL)
  - [ ] Add incident_id UUID PRIMARY KEY
  - [ ] Add timestamp TIMESTAMPTZ NOT NULL
  - [ ] Add type VARCHAR(50) NOT NULL
  - [ ] Add severity VARCHAR(20) NOT NULL
  - [ ] Add message TEXT NOT NULL
  - [ ] Add context_json JSONB
  - [ ] Add resolved BOOLEAN DEFAULT FALSE
  - [ ] Add created_at TIMESTAMPTZ DEFAULT NOW()
  - [ ] Create index on timestamp for performance
  - [ ] Create index on type for filtering
  - [ ] Create index on resolved for active incidents query
  - [ ] Add CHECK constraint for type enum
  - [ ] Add CHECK constraint for severity enum
  - [ ] Document table purpose and usage

- [ ] Define incidents SQL queries (AC: #4)
  - [ ] Create `queries/postgres/incidents.sql`
  - [ ] Define CreateIncident query (-- name: CreateIncident :one)
  - [ ] Define GetIncident query (-- name: GetIncident :one)
  - [ ] Define ListIncidents query (-- name: ListIncidents :many)
  - [ ] Define ListUnresolvedIncidents query (-- name: ListUnresolvedIncidents :many)
  - [ ] Define MarkIncidentResolved query (-- name: MarkIncidentResolved :exec)
  - [ ] Define CountIncidentsByType query (-- name: CountIncidentsByType :one)
  - [ ] Define ListRecentIncidents query (-- name: ListRecentIncidents :many)
  - [ ] Add pagination support for list queries
  - [ ] Add ordering by timestamp DESC
  - [ ] Document each query purpose

- [ ] Configure golang-migrate integration (AC: #1)
  - [ ] Install golang-migrate/migrate v4.17+
  - [ ] Create migration runner in `internal/storage/migrate.go`
  - [ ] Implement RunMigrationsPostgres function
  - [ ] Implement RunMigrationsSQLite function
  - [ ] Add version tracking in schema_migrations table
  - [ ] Add force version rollback capability
  - [ ] Add migration status check
  - [ ] Document migration commands

- [ ] Implement migration execution logic (AC: #1, #6)
  - [ ] Create `cmd/migrate/main.go` CLI tool
  - [ ] Implement "up" command (apply migrations)
  - [ ] Implement "down" command (rollback migrations)
  - [ ] Implement "version" command (show current version)
  - [ ] Implement "force" command (set version)
  - [ ] Implement "goto" command (migrate to specific version)
  - [ ] Add dry-run mode for testing
  - [ ] Add verbose logging
  - [ ] Validate migration files before execution
  - [ ] Handle PostgreSQL and SQLite separately

- [ ] Generate sqlc code for incidents (AC: #4)
  - [ ] Run `sqlc generate` to create type-safe Go code
  - [ ] Verify generated file: internal/storage/postgres/incidents.sql.go
  - [ ] Verify generated structs: Incident, CreateIncidentParams
  - [ ] Verify generated Queries interface
  - [ ] Verify JSON tags are snake_case
  - [ ] Verify DB tags are snake_case
  - [ ] Verify all queries compile successfully
  - [ ] Document generated code structure

- [ ] Create incident repository implementation (AC: #4)
  - [ ] Create `internal/storage/incident_repository.go`
  - [ ] Implement IncidentRepository struct
  - [ ] Wrap sqlc Queries for incidents
  - [ ] Add CreateIncident method
  - [ ] Add GetIncidentByID method
  - [ ] Add ListIncidents method with filters
  - [ ] Add ListUnresolvedIncidents method
  - [ ] Add MarkResolved method
  - [ ] Add GetIncidentStats method
  - [ ] Implement context propagation
  - [ ] Add error wrapping with context

- [ ] Define incident types and constants (AC: #3)
  - [ ] Create `internal/types/incident.go`
  - [ ] Define IncidentType enum (typed string)
  - [ ] Define incident types: CRASH, SAFE_MODE, LOSS, API_FAILURE
  - [ ] Define IncidentSeverity enum (typed string)
  - [ ] Define severities: CRITICAL, WARNING, INFO
  - [ ] Implement String() methods
  - [ ] Implement validation methods
  - [ ] Add parsing functions (ParseIncidentType)
  - [ ] Document each incident type purpose

- [ ] Create incident models (AC: #3)
  - [ ] Create `internal/models/incident.go`
  - [ ] Define Incident struct (matches DB schema)
  - [ ] Define CreateIncidentRequest struct
  - [ ] Define IncidentFilter struct (for queries)
  - [ ] Define IncidentStats struct
  - [ ] Add JSON tags (snake_case)
  - [ ] Add DB tags (snake_case)
  - [ ] Add validation tags
  - [ ] Document struct fields

- [ ] Implement incident creation service (AC: #3)
  - [ ] Create `internal/services/incident_service.go`
  - [ ] Implement IncidentService struct
  - [ ] Add dependency: IncidentRepository
  - [ ] Implement CreateIncident method
  - [ ] Generate UUID for incident_id
  - [ ] Set timestamp to current UTC time
  - [ ] Validate incident type and severity
  - [ ] Persist incident to database
  - [ ] Log incident creation
  - [ ] Return created incident

- [ ] Implement incident query service (AC: #3)
  - [ ] Add GetIncidentByID method to IncidentService
  - [ ] Add ListIncidents method with filters
  - [ ] Add ListUnresolvedIncidents method
  - [ ] Add GetIncidentStats method (counts by type/severity)
  - [ ] Add GetRecentIncidents method (last 24h)
  - [ ] Implement pagination logic
  - [ ] Add sorting options (by timestamp, type, severity)
  - [ ] Handle database errors gracefully

- [ ] Implement incident resolution (AC: #3)
  - [ ] Add MarkIncidentResolved method to IncidentService
  - [ ] Validate incident exists before marking resolved
  - [ ] Update resolved field to true
  - [ ] Log resolution action
  - [ ] Return updated incident
  - [ ] Prevent duplicate resolution

- [ ] Create context_json helpers (AC: #3)
  - [ ] Create `internal/models/incident_context.go`
  - [ ] Define IncidentContext interface
  - [ ] Implement CrashContext struct (PID, traceback, timestamp)
  - [ ] Implement SafeModeContext struct (reason, last_trade, balances)
  - [ ] Implement LossContext struct (expected, actual, difference)
  - [ ] Implement APIFailureContext struct (endpoint, error_rate, errors)
  - [ ] Add ToJSON() methods for each context type
  - [ ] Add FromJSON() parsing methods
  - [ ] Document context structure for each incident type

- [ ] Integrate incident logging with SAFE MODE (AC: #5)
  - [ ] Update SAFE MODE activation to create incident
  - [ ] Create incident with type SAFE_MODE
  - [ ] Set severity CRITICAL
  - [ ] Include SafeModeContext in context_json
  - [ ] Log incident creation
  - [ ] Return incident ID for reference

- [ ] Integrate incident logging with crash detection (AC: #5)
  - [ ] Update crash handler to create incident
  - [ ] Create incident with type CRASH
  - [ ] Set severity CRITICAL
  - [ ] Include CrashContext with stack trace
  - [ ] Log incident creation before shutdown
  - [ ] Ensure incident persisted before exit

- [ ] Integrate incident logging with loss detection (AC: #5)
  - [ ] Update loss detection to create incident
  - [ ] Create incident with type LOSS
  - [ ] Set severity WARNING or CRITICAL (based on magnitude)
  - [ ] Include LossContext with balance snapshots
  - [ ] Log incident creation
  - [ ] Trigger SAFE MODE if critical

- [ ] Integrate incident logging with API failures (AC: #5)
  - [ ] Update API error tracker to create incident
  - [ ] Create incident when error rate exceeds threshold
  - [ ] Set incident type API_FAILURE
  - [ ] Set severity CRITICAL
  - [ ] Include APIFailureContext with error details
  - [ ] Log incident creation
  - [ ] Trigger SAFE MODE activation

- [ ] Create database connection pooling (AC: #4)
  - [ ] Create `internal/storage/db.go`
  - [ ] Implement NewPostgresDB function
  - [ ] Configure connection pool (max open connections: 25)
  - [ ] Configure connection pool (max idle connections: 10)
  - [ ] Configure connection pool (max lifetime: 5 minutes)
  - [ ] Add health check with Ping()
  - [ ] Implement graceful shutdown
  - [ ] Add connection retry logic with exponential backoff
  - [ ] Log connection events

- [ ] Implement migration initialization (AC: #6)
  - [ ] Add migration check on bot startup
  - [ ] Run migrations automatically if needed
  - [ ] Fail startup if migrations fail
  - [ ] Log migration version applied
  - [ ] Display migration status in startup banner
  - [ ] Add --skip-migrations flag for testing
  - [ ] Document migration failure recovery

- [ ] Create unit tests for incident repository
  - [ ] Test CreateIncident with valid data
  - [ ] Test CreateIncident with invalid data
  - [ ] Test GetIncidentByID (found and not found)
  - [ ] Test ListIncidents with various filters
  - [ ] Test ListUnresolvedIncidents
  - [ ] Test MarkIncidentResolved
  - [ ] Test GetIncidentStats
  - [ ] Test concurrent incident creation
  - [ ] Use in-memory PostgreSQL for tests (pgx/testdb)
  - [ ] Clean up test data after each test

- [ ] Create unit tests for incident service
  - [ ] Test incident creation flow
  - [ ] Test incident type validation
  - [ ] Test incident severity validation
  - [ ] Test context JSON serialization
  - [ ] Test incident resolution flow
  - [ ] Test incident query filters
  - [ ] Test pagination logic
  - [ ] Test error handling (DB errors)
  - [ ] Mock repository with gomock
  - [ ] Verify logging calls

- [ ] Create unit tests for incident types
  - [ ] Test IncidentType enum values
  - [ ] Test IncidentType String() method
  - [ ] Test ParseIncidentType with valid values
  - [ ] Test ParseIncidentType with invalid values
  - [ ] Test IncidentSeverity enum values
  - [ ] Test IncidentSeverity validation
  - [ ] Test incident type constants

- [ ] Create integration tests with real database
  - [ ] Test full migration up/down cycle
  - [ ] Test incident creation with real DB
  - [ ] Test incident retrieval from DB
  - [ ] Test incident updates (mark resolved)
  - [ ] Test query performance with 1000+ incidents
  - [ ] Test concurrent incident creation (race conditions)
  - [ ] Test transaction rollback on error
  - [ ] Test JSONB context storage and retrieval
  - [ ] Use Docker container for PostgreSQL test DB
  - [ ] Clean up test database after tests

- [ ] Create migration rollback tests
  - [ ] Test 006_incidents.down.sql drops table correctly
  - [ ] Verify no data loss on rollback (if possible)
  - [ ] Test idempotent up migration (can re-run)
  - [ ] Test idempotent down migration (can re-run)
  - [ ] Test migration version tracking
  - [ ] Test forced version migration
  - [ ] Document rollback procedures

- [ ] Create performance benchmarks
  - [ ] Benchmark incident creation (single)
  - [ ] Benchmark incident creation (batch 100)
  - [ ] Benchmark incident retrieval by ID
  - [ ] Benchmark incident list query (1000 records)
  - [ ] Benchmark incident list with filters
  - [ ] Benchmark JSONB context query performance
  - [ ] Benchmark concurrent writes
  - [ ] Document performance baseline

- [ ] Create CLI commands for incident management
  - [ ] Add `botctl incidents list` command
  - [ ] Add `botctl incidents show <id>` command
  - [ ] Add `botctl incidents resolve <id>` command
  - [ ] Add `botctl incidents stats` command
  - [ ] Add filtering flags (--type, --severity, --unresolved)
  - [ ] Add pagination flags (--limit, --offset)
  - [ ] Add output format flags (--json, --table)
  - [ ] Document CLI commands in README

- [ ] Implement dashboard incident display
  - [ ] Add GET /api/incidents endpoint
  - [ ] Return list of recent incidents (last 50)
  - [ ] Support filtering by type, severity, resolved
  - [ ] Add GET /api/incidents/:id endpoint
  - [ ] Return single incident with full context
  - [ ] Add PATCH /api/incidents/:id/resolve endpoint
  - [ ] Mark incident as resolved
  - [ ] Add authentication to endpoints
  - [ ] Document API endpoints

- [ ] Create dashboard UI for incidents
  - [ ] Add incidents section to dashboard
  - [ ] Display incident table (type, severity, message, timestamp)
  - [ ] Color code by severity (red=CRITICAL, orange=WARNING, grey=INFO)
  - [ ] Add expand/collapse for context details
  - [ ] Add "Mark Resolved" button for unresolved incidents
  - [ ] Add filter dropdowns (type, severity, resolved)
  - [ ] Add auto-refresh every 30 seconds
  - [ ] Add incident count badge in header

- [ ] Implement incident retention policy
  - [ ] Create cleanup job for old incidents
  - [ ] Retain CRITICAL incidents for 180 days
  - [ ] Retain WARNING incidents for 90 days
  - [ ] Retain INFO incidents for 30 days
  - [ ] Run cleanup daily at 03:00 UTC
  - [ ] Log cleanup actions (incidents deleted)
  - [ ] Add --dry-run mode for cleanup
  - [ ] Make retention configurable via config.yaml

- [ ] Create incident export functionality
  - [ ] Add export command: `botctl incidents export`
  - [ ] Export to CSV format
  - [ ] Include all incident fields
  - [ ] Flatten context_json for CSV columns
  - [ ] Add date range filters
  - [ ] Add type/severity filters
  - [ ] Support JSON export format
  - [ ] Document export usage

- [ ] Add incident metrics to monitoring
  - [ ] Track incident count by type (Prometheus metrics)
  - [ ] Track incident count by severity
  - [ ] Track unresolved incident count
  - [ ] Track incident creation rate (per hour)
  - [ ] Expose metrics via /metrics endpoint
  - [ ] Create Grafana dashboard template
  - [ ] Document metric names

- [ ] Update documentation
  - [ ] Document incidents table schema
  - [ ] Document incident types and when they're created
  - [ ] Document incident context structures
  - [ ] Document CLI commands for incidents
  - [ ] Document API endpoints for incidents
  - [ ] Document migration workflow
  - [ ] Document sqlc code generation workflow
  - [ ] Create troubleshooting guide for migration failures
  - [ ] Create forensics guide using incidents table

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements audit-specific database tables and migrations:
- **FR38:** Persistence état courant (RUNNING/PAUSED/SAFE), snapshots balances, checkpoints validés, incidents dans PostgreSQL
- **FR39:** Consultation directe base de données PostgreSQL pour forensics
- **FR40:** Logging chaque événement significatif au format JSON structuré
- **ARCH-5:** Database Layer: sqlc v1.27+ pour type-safe code generation from SQL
- **ARCH-6:** Databases: SQLite (trades immutables), PostgreSQL (état système), Redis (cache prix, locks)
- **ARCH-7:** Database Migrations: golang-migrate v4.17+ (versionnées rigoureuses)
- **NFR-REL-3:** Tolérance ZÉRO perte données trades

See: `_bmad-output/planning-artifacts/epics.md` lines 1485-1523 for Epic 6 Story 6.1 details.

### Database Schema Design

**PostgreSQL Incidents Table (Audit Log):**

```sql
-- migrations/postgres/006_incidents.up.sql
-- Incidents table for audit trail and forensics
-- Epic 6, Story 6.1

BEGIN;

-- Create incidents table
CREATE TABLE IF NOT EXISTS incidents (
    incident_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    type VARCHAR(50) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    context_json JSONB,
    resolved BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT incidents_type_check CHECK (type IN (
        'CRASH',
        'SAFE_MODE',
        'LOSS',
        'API_FAILURE',
        'HEARTBEAT_LOST',
        'CONFIG_ERROR',
        'BALANCE_MISMATCH'
    )),

    CONSTRAINT incidents_severity_check CHECK (severity IN (
        'CRITICAL',
        'WARNING',
        'INFO'
    ))
);

-- Create indexes for performance
CREATE INDEX IF NOT EXISTS idx_incidents_timestamp ON incidents(timestamp DESC);
CREATE INDEX IF NOT EXISTS idx_incidents_type ON incidents(type);
CREATE INDEX IF NOT EXISTS idx_incidents_severity ON incidents(severity);
CREATE INDEX IF NOT EXISTS idx_incidents_resolved ON incidents(resolved);
CREATE INDEX IF NOT EXISTS idx_incidents_type_unresolved ON incidents(type, resolved) WHERE resolved = FALSE;

-- Create GIN index for JSONB context queries
CREATE INDEX IF NOT EXISTS idx_incidents_context_json ON incidents USING GIN (context_json);

-- Comment on table
COMMENT ON TABLE incidents IS 'Audit log for critical incidents: crashes, SAFE MODE activations, losses, API failures';

COMMENT ON COLUMN incidents.incident_id IS 'UUID primary key for incident';
COMMENT ON COLUMN incidents.timestamp IS 'When the incident occurred (UTC)';
COMMENT ON COLUMN incidents.type IS 'Incident type: CRASH, SAFE_MODE, LOSS, API_FAILURE, etc.';
COMMENT ON COLUMN incidents.severity IS 'Incident severity: CRITICAL, WARNING, INFO';
COMMENT ON COLUMN incidents.message IS 'Human-readable incident description';
COMMENT ON COLUMN incidents.context_json IS 'Additional context data (JSON): stack traces, balances, error details';
COMMENT ON COLUMN incidents.resolved IS 'Whether incident has been investigated and resolved';
COMMENT ON COLUMN incidents.created_at IS 'When the incident record was created (UTC)';

COMMIT;
```

**Migration Rollback:**

```sql
-- migrations/postgres/006_incidents.down.sql
-- Rollback incidents table
-- Epic 6, Story 6.1

BEGIN;

-- Drop indexes
DROP INDEX IF EXISTS idx_incidents_context_json;
DROP INDEX IF EXISTS idx_incidents_type_unresolved;
DROP INDEX IF EXISTS idx_incidents_resolved;
DROP INDEX IF EXISTS idx_incidents_severity;
DROP INDEX IF EXISTS idx_incidents_type;
DROP INDEX IF EXISTS idx_incidents_timestamp;

-- Drop table
DROP TABLE IF EXISTS incidents;

COMMIT;
```

### sqlc Configuration

**Project Root: sqlc.yaml:**

```yaml
# sqlc.yaml - Configuration for type-safe SQL code generation
# Epic 6, Story 6.1
version: "2"

sql:
  # PostgreSQL queries
  - engine: "postgresql"
    schema: "migrations/postgres"
    queries: "queries/postgres"
    gen:
      go:
        package: "postgres"
        out: "internal/storage/postgres"
        sql_package: "pgx/v5"
        emit_json_tags: true
        emit_db_tags: true
        emit_prepared_queries: false
        emit_interface: true
        emit_exact_table_names: false
        emit_empty_slices: true
        emit_pointers_for_null_types: true
        json_tags_case_style: "snake"
        overrides:
          # Map PostgreSQL UUID to google/uuid
          - db_type: "uuid"
            go_type:
              import: "github.com/google/uuid"
              type: "UUID"
          # Map JSONB to json.RawMessage
          - db_type: "jsonb"
            go_type: "encoding/json.RawMessage"
          # Map TIMESTAMPTZ to time.Time
          - db_type: "timestamptz"
            go_type: "time.Time"

  # SQLite queries (for trades table - created in Epic 5)
  - engine: "sqlite"
    schema: "migrations/sqlite"
    queries: "queries/sqlite"
    gen:
      go:
        package: "sqlite"
        out: "internal/storage/sqlite"
        emit_json_tags: true
        emit_db_tags: true
        emit_prepared_queries: false
        emit_interface: true
        emit_exact_table_names: false
        emit_empty_slices: true
        json_tags_case_style: "snake"
```

### sqlc Queries for Incidents

**queries/postgres/incidents.sql:**

```sql
-- queries/postgres/incidents.sql
-- Type-safe SQL queries for incidents table
-- Epic 6, Story 6.1

-- name: CreateIncident :one
-- Creates a new incident record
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
-- Retrieves a single incident by ID
SELECT * FROM incidents
WHERE incident_id = $1
LIMIT 1;

-- name: ListIncidents :many
-- Lists incidents with optional filters and pagination
SELECT * FROM incidents
WHERE (sqlc.narg('type')::VARCHAR IS NULL OR type = sqlc.narg('type'))
  AND (sqlc.narg('severity')::VARCHAR IS NULL OR severity = sqlc.narg('severity'))
  AND (sqlc.narg('resolved')::BOOLEAN IS NULL OR resolved = sqlc.narg('resolved'))
ORDER BY timestamp DESC
LIMIT $1 OFFSET $2;

-- name: ListUnresolvedIncidents :many
-- Lists all unresolved incidents
SELECT * FROM incidents
WHERE resolved = FALSE
ORDER BY severity DESC, timestamp DESC;

-- name: MarkIncidentResolved :exec
-- Marks an incident as resolved
UPDATE incidents
SET resolved = TRUE
WHERE incident_id = $1;

-- name: CountIncidentsByType :one
-- Counts incidents grouped by type
SELECT
    COUNT(*) FILTER (WHERE type = 'CRASH') AS crash_count,
    COUNT(*) FILTER (WHERE type = 'SAFE_MODE') AS safe_mode_count,
    COUNT(*) FILTER (WHERE type = 'LOSS') AS loss_count,
    COUNT(*) FILTER (WHERE type = 'API_FAILURE') AS api_failure_count,
    COUNT(*) FILTER (WHERE type = 'HEARTBEAT_LOST') AS heartbeat_lost_count,
    COUNT(*) FILTER (WHERE type = 'CONFIG_ERROR') AS config_error_count,
    COUNT(*) FILTER (WHERE type = 'BALANCE_MISMATCH') AS balance_mismatch_count,
    COUNT(*) AS total_count
FROM incidents
WHERE timestamp >= $1;

-- name: ListRecentIncidents :many
-- Lists incidents from the last N hours
SELECT * FROM incidents
WHERE timestamp >= NOW() - ($1 || ' hours')::INTERVAL
ORDER BY timestamp DESC;

-- name: CountUnresolvedIncidents :one
-- Counts unresolved incidents
SELECT COUNT(*) FROM incidents
WHERE resolved = FALSE;

-- name: GetIncidentsBySeverity :many
-- Lists incidents by severity
SELECT * FROM incidents
WHERE severity = $1
ORDER BY timestamp DESC
LIMIT $2 OFFSET $3;

-- name: DeleteOldIncidents :exec
-- Deletes incidents older than specified date (for cleanup)
DELETE FROM incidents
WHERE timestamp < $1;

-- name: GetIncidentContext :one
-- Retrieves incident with parsed context
SELECT
    incident_id,
    timestamp,
    type,
    severity,
    message,
    context_json,
    resolved,
    created_at
FROM incidents
WHERE incident_id = $1;
```

### Incident Types and Models

**Go Types for Incidents:**

```go
// internal/types/incident.go
package types

import (
	"fmt"
	"strings"
)

// IncidentType represents the type of incident.
type IncidentType string

const (
	// IncidentTypeCrash indicates bot crashed unexpectedly.
	IncidentTypeCrash IncidentType = "CRASH"

	// IncidentTypeSafeMode indicates SAFE MODE was activated.
	IncidentTypeSafeMode IncidentType = "SAFE_MODE"

	// IncidentTypeLoss indicates unexplained loss detected.
	IncidentTypeLoss IncidentType = "LOSS"

	// IncidentTypeAPIFailure indicates API error rate exceeded threshold.
	IncidentTypeAPIFailure IncidentType = "API_FAILURE"

	// IncidentTypeHeartbeatLost indicates heartbeat timeout.
	IncidentTypeHeartbeatLost IncidentType = "HEARTBEAT_LOST"

	// IncidentTypeConfigError indicates configuration validation error.
	IncidentTypeConfigError IncidentType = "CONFIG_ERROR"

	// IncidentTypeBalanceMismatch indicates balance reconciliation failure.
	IncidentTypeBalanceMismatch IncidentType = "BALANCE_MISMATCH"
)

// String returns the string representation of IncidentType.
func (t IncidentType) String() string {
	return string(t)
}

// IsValid returns true if incident type is valid.
func (t IncidentType) IsValid() bool {
	switch t {
	case IncidentTypeCrash, IncidentTypeSafeMode, IncidentTypeLoss,
		IncidentTypeAPIFailure, IncidentTypeHeartbeatLost,
		IncidentTypeConfigError, IncidentTypeBalanceMismatch:
		return true
	default:
		return false
	}
}

// ParseIncidentType parses string to IncidentType.
func ParseIncidentType(s string) (IncidentType, error) {
	t := IncidentType(strings.ToUpper(strings.TrimSpace(s)))
	if !t.IsValid() {
		return "", fmt.Errorf("invalid incident type: %q", s)
	}
	return t, nil
}

// IncidentSeverity represents the severity of an incident.
type IncidentSeverity string

const (
	// SeverityCritical indicates immediate action required.
	SeverityCritical IncidentSeverity = "CRITICAL"

	// SeverityWarning indicates potential issue requiring attention.
	SeverityWarning IncidentSeverity = "WARNING"

	// SeverityInfo indicates informational event.
	SeverityInfo IncidentSeverity = "INFO"
)

// String returns the string representation of IncidentSeverity.
func (s IncidentSeverity) String() string {
	return string(s)
}

// IsValid returns true if severity is valid.
func (s IncidentSeverity) IsValid() bool {
	switch s {
	case SeverityCritical, SeverityWarning, SeverityInfo:
		return true
	default:
		return false
	}
}

// ParseIncidentSeverity parses string to IncidentSeverity.
func ParseIncidentSeverity(s string) (IncidentSeverity, error) {
	sev := IncidentSeverity(strings.ToUpper(strings.TrimSpace(s)))
	if !sev.IsValid() {
		return "", fmt.Errorf("invalid incident severity: %q", s)
	}
	return sev, nil
}
```

### Incident Models

**Domain Models for Incidents:**

```go
// internal/models/incident.go
package models

import (
	"encoding/json"
	"time"

	"github.com/google/uuid"
	"github.com/marcel/bot_Abritage/internal/types"
)

// Incident represents a critical system incident for audit trail.
type Incident struct {
	IncidentID  uuid.UUID              `json:"incident_id" db:"incident_id"`
	Timestamp   time.Time              `json:"timestamp" db:"timestamp"`
	Type        types.IncidentType     `json:"type" db:"type"`
	Severity    types.IncidentSeverity `json:"severity" db:"severity"`
	Message     string                 `json:"message" db:"message"`
	ContextJSON json.RawMessage        `json:"context_json,omitempty" db:"context_json"`
	Resolved    bool                   `json:"resolved" db:"resolved"`
	CreatedAt   time.Time              `json:"created_at" db:"created_at"`
}

// CreateIncidentRequest represents request to create an incident.
type CreateIncidentRequest struct {
	Type        types.IncidentType     `json:"type"`
	Severity    types.IncidentSeverity `json:"severity"`
	Message     string                 `json:"message"`
	ContextJSON json.RawMessage        `json:"context_json,omitempty"`
}

// Validate validates the create incident request.
func (r *CreateIncidentRequest) Validate() error {
	if !r.Type.IsValid() {
		return fmt.Errorf("invalid incident type: %s", r.Type)
	}

	if !r.Severity.IsValid() {
		return fmt.Errorf("invalid incident severity: %s", r.Severity)
	}

	if strings.TrimSpace(r.Message) == "" {
		return fmt.Errorf("incident message is required")
	}

	return nil
}

// IncidentFilter represents filters for querying incidents.
type IncidentFilter struct {
	Type      *types.IncidentType     `json:"type,omitempty"`
	Severity  *types.IncidentSeverity `json:"severity,omitempty"`
	Resolved  *bool                   `json:"resolved,omitempty"`
	Limit     int                     `json:"limit"`
	Offset    int                     `json:"offset"`
	SinceDate *time.Time              `json:"since_date,omitempty"`
}

// IncidentStats represents incident statistics.
type IncidentStats struct {
	CrashCount           int64 `json:"crash_count"`
	SafeModeCount        int64 `json:"safe_mode_count"`
	LossCount            int64 `json:"loss_count"`
	APIFailureCount      int64 `json:"api_failure_count"`
	HeartbeatLostCount   int64 `json:"heartbeat_lost_count"`
	ConfigErrorCount     int64 `json:"config_error_count"`
	BalanceMismatchCount int64 `json:"balance_mismatch_count"`
	TotalCount           int64 `json:"total_count"`
	UnresolvedCount      int64 `json:"unresolved_count"`
}
```

### Incident Context Structures

**Type-safe Context for Each Incident Type:**

```go
// internal/models/incident_context.go
package models

import (
	"encoding/json"
	"time"
)

// CrashContext contains context for CRASH incidents.
type CrashContext struct {
	PID        int       `json:"pid"`
	Traceback  string    `json:"traceback"`
	ErrorMsg   string    `json:"error_msg"`
	Timestamp  time.Time `json:"timestamp"`
	Version    string    `json:"version"`
	Goroutines int       `json:"goroutines"`
}

// ToJSON converts CrashContext to JSON bytes.
func (c *CrashContext) ToJSON() (json.RawMessage, error) {
	return json.Marshal(c)
}

// FromJSON parses JSON bytes into CrashContext.
func (c *CrashContext) FromJSON(data json.RawMessage) error {
	return json.Unmarshal(data, c)
}

// SafeModeContext contains context for SAFE_MODE incidents.
type SafeModeContext struct {
	Reason        string             `json:"reason"`
	Trigger       string             `json:"trigger"`
	LastTradeID   *string            `json:"last_trade_id,omitempty"`
	ErrorCount    int                `json:"error_count"`
	Balances      map[string]float64 `json:"balances"`
	Timestamp     time.Time          `json:"timestamp"`
	PreviousState string             `json:"previous_state"`
}

// ToJSON converts SafeModeContext to JSON bytes.
func (c *SafeModeContext) ToJSON() (json.RawMessage, error) {
	return json.Marshal(c)
}

// FromJSON parses JSON bytes into SafeModeContext.
func (c *SafeModeContext) FromJSON(data json.RawMessage) error {
	return json.Unmarshal(data, c)
}

// LossContext contains context for LOSS incidents.
type LossContext struct {
	TradeID         string             `json:"trade_id"`
	ExpectedProfit  float64            `json:"expected_profit"`
	ActualProfit    float64            `json:"actual_profit"`
	Difference      float64            `json:"difference"`
	DifferencePerc  float64            `json:"difference_percent"`
	BalancesBefore  map[string]float64 `json:"balances_before"`
	BalancesAfter   map[string]float64 `json:"balances_after"`
	Timestamp       time.Time          `json:"timestamp"`
	DetectionMethod string             `json:"detection_method"`
}

// ToJSON converts LossContext to JSON bytes.
func (c *LossContext) ToJSON() (json.RawMessage, error) {
	return json.Marshal(c)
}

// FromJSON parses JSON bytes into LossContext.
func (c *LossContext) FromJSON(data json.RawMessage) error {
	return json.Unmarshal(data, c)
}

// APIFailureContext contains context for API_FAILURE incidents.
type APIFailureContext struct {
	Endpoint       string            `json:"endpoint"`
	ErrorRate      float64           `json:"error_rate"`
	ErrorThreshold float64           `json:"error_threshold"`
	TotalCalls     int               `json:"total_calls"`
	FailedCalls    int               `json:"failed_calls"`
	ErrorsByType   map[string]int    `json:"errors_by_type"`
	WindowMinutes  int               `json:"window_minutes"`
	Timestamp      time.Time         `json:"timestamp"`
	SampleErrors   []string          `json:"sample_errors,omitempty"`
}

// ToJSON converts APIFailureContext to JSON bytes.
func (c *APIFailureContext) ToJSON() (json.RawMessage, error) {
	return json.Marshal(c)
}

// FromJSON parses JSON bytes into APIFailureContext.
func (c *APIFailureContext) FromJSON(data json.RawMessage) error {
	return json.Unmarshal(data, c)
}

// HeartbeatLostContext contains context for HEARTBEAT_LOST incidents.
type HeartbeatLostContext struct {
	LastHeartbeat    time.Time `json:"last_heartbeat"`
	ExpectedInterval int       `json:"expected_interval_seconds"`
	ActualInterval   int       `json:"actual_interval_seconds"`
	DetectedAt       time.Time `json:"detected_at"`
	BotState         string    `json:"bot_state"`
	ProcessAlive     bool      `json:"process_alive"`
}

// ToJSON converts HeartbeatLostContext to JSON bytes.
func (c *HeartbeatLostContext) ToJSON() (json.RawMessage, error) {
	return json.Marshal(c)
}

// FromJSON parses JSON bytes into HeartbeatLostContext.
func (c *HeartbeatLostContext) FromJSON(data json.RawMessage) error {
	return json.Unmarshal(data, c)
}

// BalanceMismatchContext contains context for BALANCE_MISMATCH incidents.
type BalanceMismatchContext struct {
	Exchange         string  `json:"exchange"`
	Currency         string  `json:"currency"`
	ExpectedBalance  float64 `json:"expected_balance"`
	ActualBalance    float64 `json:"actual_balance"`
	Difference       float64 `json:"difference"`
	DifferencePerc   float64 `json:"difference_percent"`
	ReconciliationID string  `json:"reconciliation_id"`
	Timestamp        time.Time `json:"timestamp"`
}

// ToJSON converts BalanceMismatchContext to JSON bytes.
func (c *BalanceMismatchContext) ToJSON() (json.RawMessage, error) {
	return json.Marshal(c)
}

// FromJSON parses JSON bytes into BalanceMismatchContext.
func (c *BalanceMismatchContext) FromJSON(data json.RawMessage) error {
	return json.Unmarshal(data, c)
}
```

### Incident Repository Implementation

**Database Access Layer for Incidents:**

```go
// internal/storage/incident_repository.go
package storage

import (
	"context"
	"fmt"

	"github.com/google/uuid"
	"github.com/jackc/pgx/v5/pgxpool"

	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/marcel/bot_Abritage/internal/storage/postgres"
	"github.com/marcel/bot_Abritage/internal/types"
)

// IncidentRepository provides database access for incidents.
type IncidentRepository struct {
	db      *pgxpool.Pool
	queries *postgres.Queries
}

// NewIncidentRepository creates a new incident repository.
func NewIncidentRepository(db *pgxpool.Pool) *IncidentRepository {
	return &IncidentRepository{
		db:      db,
		queries: postgres.New(db),
	}
}

// CreateIncident creates a new incident in the database.
func (r *IncidentRepository) CreateIncident(ctx context.Context, req *models.CreateIncidentRequest) (*models.Incident, error) {
	// Validate request
	if err := req.Validate(); err != nil {
		return nil, fmt.Errorf("validating incident request: %w", err)
	}

	// Generate incident ID
	incidentID := uuid.New()

	// Create incident
	params := postgres.CreateIncidentParams{
		IncidentID:  incidentID,
		Timestamp:   time.Now().UTC(),
		Type:        string(req.Type),
		Severity:    string(req.Severity),
		Message:     req.Message,
		ContextJson: req.ContextJSON,
		Resolved:    false,
	}

	dbIncident, err := r.queries.CreateIncident(ctx, params)
	if err != nil {
		return nil, fmt.Errorf("creating incident in database: %w", err)
	}

	// Convert to domain model
	incident := &models.Incident{
		IncidentID:  dbIncident.IncidentID,
		Timestamp:   dbIncident.Timestamp,
		Type:        types.IncidentType(dbIncident.Type),
		Severity:    types.IncidentSeverity(dbIncident.Severity),
		Message:     dbIncident.Message,
		ContextJSON: dbIncident.ContextJson,
		Resolved:    dbIncident.Resolved,
		CreatedAt:   dbIncident.CreatedAt,
	}

	return incident, nil
}

// GetIncidentByID retrieves an incident by ID.
func (r *IncidentRepository) GetIncidentByID(ctx context.Context, incidentID uuid.UUID) (*models.Incident, error) {
	dbIncident, err := r.queries.GetIncident(ctx, incidentID)
	if err != nil {
		return nil, fmt.Errorf("getting incident %s: %w", incidentID, err)
	}

	incident := &models.Incident{
		IncidentID:  dbIncident.IncidentID,
		Timestamp:   dbIncident.Timestamp,
		Type:        types.IncidentType(dbIncident.Type),
		Severity:    types.IncidentSeverity(dbIncident.Severity),
		Message:     dbIncident.Message,
		ContextJSON: dbIncident.ContextJson,
		Resolved:    dbIncident.Resolved,
		CreatedAt:   dbIncident.CreatedAt,
	}

	return incident, nil
}

// ListIncidents lists incidents with filters.
func (r *IncidentRepository) ListIncidents(ctx context.Context, filter models.IncidentFilter) ([]*models.Incident, error) {
	// Build query parameters
	params := postgres.ListIncidentsParams{
		Limit:  int32(filter.Limit),
		Offset: int32(filter.Offset),
	}

	// Add optional filters
	if filter.Type != nil {
		typeStr := string(*filter.Type)
		params.Type = &typeStr
	}

	if filter.Severity != nil {
		sevStr := string(*filter.Severity)
		params.Severity = &sevStr
	}

	if filter.Resolved != nil {
		params.Resolved = filter.Resolved
	}

	// Execute query
	dbIncidents, err := r.queries.ListIncidents(ctx, params)
	if err != nil {
		return nil, fmt.Errorf("listing incidents: %w", err)
	}

	// Convert to domain models
	incidents := make([]*models.Incident, len(dbIncidents))
	for i, dbInc := range dbIncidents {
		incidents[i] = &models.Incident{
			IncidentID:  dbInc.IncidentID,
			Timestamp:   dbInc.Timestamp,
			Type:        types.IncidentType(dbInc.Type),
			Severity:    types.IncidentSeverity(dbInc.Severity),
			Message:     dbInc.Message,
			ContextJSON: dbInc.ContextJson,
			Resolved:    dbInc.Resolved,
			CreatedAt:   dbInc.CreatedAt,
		}
	}

	return incidents, nil
}

// ListUnresolvedIncidents lists all unresolved incidents.
func (r *IncidentRepository) ListUnresolvedIncidents(ctx context.Context) ([]*models.Incident, error) {
	dbIncidents, err := r.queries.ListUnresolvedIncidents(ctx)
	if err != nil {
		return nil, fmt.Errorf("listing unresolved incidents: %w", err)
	}

	incidents := make([]*models.Incident, len(dbIncidents))
	for i, dbInc := range dbIncidents {
		incidents[i] = &models.Incident{
			IncidentID:  dbInc.IncidentID,
			Timestamp:   dbInc.Timestamp,
			Type:        types.IncidentType(dbInc.Type),
			Severity:    types.IncidentSeverity(dbInc.Severity),
			Message:     dbInc.Message,
			ContextJSON: dbInc.ContextJson,
			Resolved:    dbInc.Resolved,
			CreatedAt:   dbInc.CreatedAt,
		}
	}

	return incidents, nil
}

// MarkIncidentResolved marks an incident as resolved.
func (r *IncidentRepository) MarkIncidentResolved(ctx context.Context, incidentID uuid.UUID) error {
	if err := r.queries.MarkIncidentResolved(ctx, incidentID); err != nil {
		return fmt.Errorf("marking incident %s as resolved: %w", incidentID, err)
	}
	return nil
}

// GetIncidentStats retrieves incident statistics.
func (r *IncidentRepository) GetIncidentStats(ctx context.Context, since time.Time) (*models.IncidentStats, error) {
	dbStats, err := r.queries.CountIncidentsByType(ctx, since)
	if err != nil {
		return nil, fmt.Errorf("getting incident stats: %w", err)
	}

	unresolvedCount, err := r.queries.CountUnresolvedIncidents(ctx)
	if err != nil {
		return nil, fmt.Errorf("counting unresolved incidents: %w", err)
	}

	stats := &models.IncidentStats{
		CrashCount:           dbStats.CrashCount,
		SafeModeCount:        dbStats.SafeModeCount,
		LossCount:            dbStats.LossCount,
		APIFailureCount:      dbStats.ApiFailureCount,
		HeartbeatLostCount:   dbStats.HeartbeatLostCount,
		ConfigErrorCount:     dbStats.ConfigErrorCount,
		BalanceMismatchCount: dbStats.BalanceMismatchCount,
		TotalCount:           dbStats.TotalCount,
		UnresolvedCount:      unresolvedCount,
	}

	return stats, nil
}
```

### Incident Service Implementation

**Business Logic for Incidents:**

```go
// internal/services/incident_service.go
package services

import (
	"context"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/marcel/bot_Abritage/internal/types"
)

// IncidentService provides business logic for incident management.
type IncidentService struct {
	repo *storage.IncidentRepository
}

// NewIncidentService creates a new incident service.
func NewIncidentService(repo *storage.IncidentRepository) *IncidentService {
	return &IncidentService{
		repo: repo,
	}
}

// CreateIncident creates a new incident.
func (s *IncidentService) CreateIncident(ctx context.Context, req *models.CreateIncidentRequest) (*models.Incident, error) {
	// Validate request
	if err := req.Validate(); err != nil {
		return nil, fmt.Errorf("invalid incident request: %w", err)
	}

	// Create incident in database
	incident, err := s.repo.CreateIncident(ctx, req)
	if err != nil {
		return nil, fmt.Errorf("creating incident: %w", err)
	}

	// Log incident creation
	log.Error().
		Str("incident_id", incident.IncidentID.String()).
		Str("type", string(incident.Type)).
		Str("severity", string(incident.Severity)).
		Str("message", incident.Message).
		Time("timestamp", incident.Timestamp).
		Msg("Incident created")

	return incident, nil
}

// GetIncidentByID retrieves an incident by ID.
func (s *IncidentService) GetIncidentByID(ctx context.Context, incidentID uuid.UUID) (*models.Incident, error) {
	incident, err := s.repo.GetIncidentByID(ctx, incidentID)
	if err != nil {
		return nil, fmt.Errorf("getting incident: %w", err)
	}
	return incident, nil
}

// ListIncidents lists incidents with filters.
func (s *IncidentService) ListIncidents(ctx context.Context, filter models.IncidentFilter) ([]*models.Incident, error) {
	// Set default pagination if not provided
	if filter.Limit == 0 {
		filter.Limit = 50
	}
	if filter.Limit > 500 {
		filter.Limit = 500 // Max limit
	}

	incidents, err := s.repo.ListIncidents(ctx, filter)
	if err != nil {
		return nil, fmt.Errorf("listing incidents: %w", err)
	}

	return incidents, nil
}

// ListUnresolvedIncidents lists all unresolved incidents.
func (s *IncidentService) ListUnresolvedIncidents(ctx context.Context) ([]*models.Incident, error) {
	incidents, err := s.repo.ListUnresolvedIncidents(ctx)
	if err != nil {
		return nil, fmt.Errorf("listing unresolved incidents: %w", err)
	}
	return incidents, nil
}

// MarkIncidentResolved marks an incident as resolved.
func (s *IncidentService) MarkIncidentResolved(ctx context.Context, incidentID uuid.UUID) error {
	// Verify incident exists
	incident, err := s.repo.GetIncidentByID(ctx, incidentID)
	if err != nil {
		return fmt.Errorf("incident not found: %w", err)
	}

	// Prevent duplicate resolution
	if incident.Resolved {
		log.Warn().
			Str("incident_id", incidentID.String()).
			Msg("incident already resolved")
		return nil
	}

	// Mark as resolved
	if err := s.repo.MarkIncidentResolved(ctx, incidentID); err != nil {
		return fmt.Errorf("marking incident resolved: %w", err)
	}

	log.Info().
		Str("incident_id", incidentID.String()).
		Str("type", string(incident.Type)).
		Msg("incident marked as resolved")

	return nil
}

// GetIncidentStats retrieves incident statistics.
func (s *IncidentService) GetIncidentStats(ctx context.Context, since time.Time) (*models.IncidentStats, error) {
	stats, err := s.repo.GetIncidentStats(ctx, since)
	if err != nil {
		return nil, fmt.Errorf("getting incident stats: %w", err)
	}
	return stats, nil
}

// GetRecentIncidents retrieves incidents from the last 24 hours.
func (s *IncidentService) GetRecentIncidents(ctx context.Context) ([]*models.Incident, error) {
	since := time.Now().Add(-24 * time.Hour)
	filter := models.IncidentFilter{
		SinceDate: &since,
		Limit:     100,
	}

	incidents, err := s.repo.ListIncidents(ctx, filter)
	if err != nil {
		return nil, fmt.Errorf("getting recent incidents: %w", err)
	}

	return incidents, nil
}
```

### Database Connection with pgx

**Connection Pooling for PostgreSQL:**

```go
// internal/storage/db.go
package storage

import (
	"context"
	"fmt"
	"time"

	"github.com/jackc/pgx/v5/pgxpool"
	"github.com/rs/zerolog/log"
)

// PostgresConfig contains PostgreSQL connection configuration.
type PostgresConfig struct {
	Host     string
	Port     int
	Database string
	User     string
	Password string
	SSLMode  string

	// Connection pool settings
	MaxOpenConns    int
	MaxIdleConns    int
	ConnMaxLifetime time.Duration
	ConnMaxIdleTime time.Duration
}

// NewPostgresDB creates a new PostgreSQL database connection pool.
func NewPostgresDB(ctx context.Context, cfg PostgresConfig) (*pgxpool.Pool, error) {
	// Build connection string
	connStr := fmt.Sprintf(
		"host=%s port=%d dbname=%s user=%s password=%s sslmode=%s",
		cfg.Host, cfg.Port, cfg.Database, cfg.User, cfg.Password, cfg.SSLMode,
	)

	// Parse configuration
	poolConfig, err := pgxpool.ParseConfig(connStr)
	if err != nil {
		return nil, fmt.Errorf("parsing postgres config: %w", err)
	}

	// Configure connection pool
	poolConfig.MaxConns = int32(cfg.MaxOpenConns)
	if poolConfig.MaxConns == 0 {
		poolConfig.MaxConns = 25 // Default
	}

	poolConfig.MinConns = int32(cfg.MaxIdleConns)
	if poolConfig.MinConns == 0 {
		poolConfig.MinConns = 10 // Default
	}

	poolConfig.MaxConnLifetime = cfg.ConnMaxLifetime
	if poolConfig.MaxConnLifetime == 0 {
		poolConfig.MaxConnLifetime = 5 * time.Minute // Default
	}

	poolConfig.MaxConnIdleTime = cfg.ConnMaxIdleTime
	if poolConfig.MaxConnIdleTime == 0 {
		poolConfig.MaxConnIdleTime = 1 * time.Minute // Default
	}

	// Create connection pool
	pool, err := pgxpool.NewWithConfig(ctx, poolConfig)
	if err != nil {
		return nil, fmt.Errorf("creating postgres connection pool: %w", err)
	}

	// Verify connection
	if err := pool.Ping(ctx); err != nil {
		pool.Close()
		return nil, fmt.Errorf("pinging postgres database: %w", err)
	}

	log.Info().
		Str("host", cfg.Host).
		Int("port", cfg.Port).
		Str("database", cfg.Database).
		Int32("max_conns", poolConfig.MaxConns).
		Int32("min_conns", poolConfig.MinConns).
		Msg("PostgreSQL connection pool created")

	return pool, nil
}

// ClosePostgresDB closes the PostgreSQL connection pool gracefully.
func ClosePostgresDB(pool *pgxpool.Pool) {
	if pool != nil {
		pool.Close()
		log.Info().Msg("PostgreSQL connection pool closed")
	}
}
```

### Migration Runner with golang-migrate

**Migration Execution Logic:**

```go
// internal/storage/migrate.go
package storage

import (
	"fmt"

	"github.com/golang-migrate/migrate/v4"
	_ "github.com/golang-migrate/migrate/v4/database/postgres"
	_ "github.com/golang-migrate/migrate/v4/database/sqlite3"
	_ "github.com/golang-migrate/migrate/v4/source/file"
	"github.com/rs/zerolog/log"
)

// RunMigrationsPostgres runs PostgreSQL migrations.
func RunMigrationsPostgres(databaseURL string, migrationsPath string) error {
	log.Info().
		Str("database", "postgres").
		Str("migrations_path", migrationsPath).
		Msg("Running PostgreSQL migrations")

	m, err := migrate.New(
		fmt.Sprintf("file://%s", migrationsPath),
		databaseURL,
	)
	if err != nil {
		return fmt.Errorf("creating migration instance: %w", err)
	}
	defer m.Close()

	// Run migrations
	if err := m.Up(); err != nil {
		if err == migrate.ErrNoChange {
			log.Info().Msg("PostgreSQL migrations: no changes (already up to date)")
			return nil
		}
		return fmt.Errorf("running migrations: %w", err)
	}

	version, dirty, err := m.Version()
	if err != nil {
		return fmt.Errorf("getting migration version: %w", err)
	}

	log.Info().
		Uint("version", version).
		Bool("dirty", dirty).
		Msg("PostgreSQL migrations completed successfully")

	return nil
}

// RunMigrationsSQLite runs SQLite migrations.
func RunMigrationsSQLite(databasePath string, migrationsPath string) error {
	log.Info().
		Str("database", "sqlite").
		Str("database_path", databasePath).
		Str("migrations_path", migrationsPath).
		Msg("Running SQLite migrations")

	databaseURL := fmt.Sprintf("sqlite3://%s", databasePath)

	m, err := migrate.New(
		fmt.Sprintf("file://%s", migrationsPath),
		databaseURL,
	)
	if err != nil {
		return fmt.Errorf("creating migration instance: %w", err)
	}
	defer m.Close()

	// Run migrations
	if err := m.Up(); err != nil {
		if err == migrate.ErrNoChange {
			log.Info().Msg("SQLite migrations: no changes (already up to date)")
			return nil
		}
		return fmt.Errorf("running migrations: %w", err)
	}

	version, dirty, err := m.Version()
	if err != nil {
		return fmt.Errorf("getting migration version: %w", err)
	}

	log.Info().
		Uint("version", version).
		Bool("dirty", dirty).
		Msg("SQLite migrations completed successfully")

	return nil
}

// RollbackMigration rolls back the last migration.
func RollbackMigration(databaseURL string, migrationsPath string, steps int) error {
	log.Warn().
		Int("steps", steps).
		Msg("Rolling back migrations")

	m, err := migrate.New(
		fmt.Sprintf("file://%s", migrationsPath),
		databaseURL,
	)
	if err != nil {
		return fmt.Errorf("creating migration instance: %w", err)
	}
	defer m.Close()

	// Rollback migrations
	if err := m.Steps(-steps); err != nil {
		return fmt.Errorf("rolling back migrations: %w", err)
	}

	log.Info().Msg("Migrations rolled back successfully")
	return nil
}
```

### Integration with Bot Startup

**Run Migrations on Bot Initialization:**

```go
// cmd/bot/main.go (excerpt)
package main

import (
	"context"
	"os"

	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

func initializeDatabase(ctx context.Context) error {
	// Load database configuration
	dbConfig := storage.PostgresConfig{
		Host:            os.Getenv("POSTGRES_HOST"),
		Port:            5432,
		Database:        os.Getenv("POSTGRES_DB"),
		User:            os.Getenv("POSTGRES_USER"),
		Password:        os.Getenv("POSTGRES_PASSWORD"),
		SSLMode:         "disable", // Use "require" in production
		MaxOpenConns:    25,
		MaxIdleConns:    10,
		ConnMaxLifetime: 5 * time.Minute,
	}

	// Run PostgreSQL migrations
	postgresURL := fmt.Sprintf(
		"postgres://%s:%s@%s:%d/%s?sslmode=%s",
		dbConfig.User, dbConfig.Password, dbConfig.Host, dbConfig.Port, dbConfig.Database, dbConfig.SSLMode,
	)

	if err := storage.RunMigrationsPostgres(postgresURL, "migrations/postgres"); err != nil {
		return fmt.Errorf("running PostgreSQL migrations: %w", err)
	}

	// Run SQLite migrations (for trades table)
	sqlitePath := os.Getenv("SQLITE_DB_PATH")
	if sqlitePath == "" {
		sqlitePath = "~/.bot-abritage/trades.db"
	}

	if err := storage.RunMigrationsSQLite(sqlitePath, "migrations/sqlite"); err != nil {
		return fmt.Errorf("running SQLite migrations: %w", err)
	}

	// Create PostgreSQL connection pool
	pool, err := storage.NewPostgresDB(ctx, dbConfig)
	if err != nil {
		return fmt.Errorf("creating PostgreSQL connection: %w", err)
	}

	// Store pool globally or in app context
	// appContext.PostgresPool = pool

	log.Info().Msg("Database initialized successfully")
	return nil
}
```

### Unit Tests

**Incident Repository Tests:**

```go
// internal/storage/incident_repository_test.go
package storage

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/models"
	"github.com/marcel/bot_Abritage/internal/types"
)

func TestIncidentRepository_CreateIncident(t *testing.T) {
	// Setup test database (use testcontainers or similar)
	ctx := context.Background()
	db := setupTestPostgresDB(t)
	defer db.Close()

	repo := NewIncidentRepository(db)

	// Prepare test request
	contextData, _ := (&models.CrashContext{
		PID:       12345,
		Traceback: "test traceback",
		ErrorMsg:  "test error",
		Timestamp: time.Now(),
	}).ToJSON()

	req := &models.CreateIncidentRequest{
		Type:        types.IncidentTypeCrash,
		Severity:    types.SeverityCritical,
		Message:     "Test crash incident",
		ContextJSON: contextData,
	}

	// Execute
	incident, err := repo.CreateIncident(ctx, req)

	// Verify
	require.NoError(t, err)
	assert.NotNil(t, incident)
	assert.NotEqual(t, uuid.Nil, incident.IncidentID)
	assert.Equal(t, types.IncidentTypeCrash, incident.Type)
	assert.Equal(t, types.SeverityCritical, incident.Severity)
	assert.Equal(t, "Test crash incident", incident.Message)
	assert.False(t, incident.Resolved)
}

func TestIncidentRepository_ListIncidents_WithFilters(t *testing.T) {
	ctx := context.Background()
	db := setupTestPostgresDB(t)
	defer db.Close()

	repo := NewIncidentRepository(db)

	// Create test incidents
	createTestIncident(t, repo, types.IncidentTypeCrash, types.SeverityCritical)
	createTestIncident(t, repo, types.IncidentTypeSafeMode, types.SeverityCritical)
	createTestIncident(t, repo, types.IncidentTypeLoss, types.SeverityWarning)

	// Test filter by type
	typeFilter := types.IncidentTypeCrash
	filter := models.IncidentFilter{
		Type:  &typeFilter,
		Limit: 10,
	}

	incidents, err := repo.ListIncidents(ctx, filter)

	require.NoError(t, err)
	assert.Len(t, incidents, 1)
	assert.Equal(t, types.IncidentTypeCrash, incidents[0].Type)
}

func TestIncidentRepository_MarkResolved(t *testing.T) {
	ctx := context.Background()
	db := setupTestPostgresDB(t)
	defer db.Close()

	repo := NewIncidentRepository(db)

	// Create test incident
	incident := createTestIncident(t, repo, types.IncidentTypeCrash, types.SeverityCritical)
	assert.False(t, incident.Resolved)

	// Mark resolved
	err := repo.MarkIncidentResolved(ctx, incident.IncidentID)
	require.NoError(t, err)

	// Verify
	updated, err := repo.GetIncidentByID(ctx, incident.IncidentID)
	require.NoError(t, err)
	assert.True(t, updated.Resolved)
}

// Helper functions
func setupTestPostgresDB(t *testing.T) *pgxpool.Pool {
	// Setup test database connection (use testcontainers)
	// Run migrations
	// Return pool
	t.Helper()
	// Implementation details...
	return nil
}

func createTestIncident(t *testing.T, repo *IncidentRepository, incType types.IncidentType, severity types.IncidentSeverity) *models.Incident {
	t.Helper()
	ctx := context.Background()

	req := &models.CreateIncidentRequest{
		Type:     incType,
		Severity: severity,
		Message:  "Test incident",
	}

	incident, err := repo.CreateIncident(ctx, req)
	require.NoError(t, err)

	return incident
}
```

### Critical Go Patterns

**🚨 DATABASE AUDIT TRAIL GOLDEN RULES:**

1. **ALWAYS use migrations** → Never alter schema manually
2. **ALWAYS version migrations** → Sequential numbering (001, 002, 003...)
3. **ALWAYS pair up/down migrations** → Every migration must be reversible
4. **ALWAYS use sqlc for queries** → Type-safe SQL, no string concatenation
5. **ALWAYS use snake_case** → JSON and DB tags (never camelCase)
6. **ALWAYS persist incidents** → Every critical event creates incident record
7. **ALWAYS include context** → Use context_json for forensic data
8. **ALWAYS use PostgreSQL for incidents** → Operational data, ACID transactions
9. **ALWAYS use connection pooling** → Efficient resource usage
10. **NEVER skip migrations** → Run migrations on every bot startup

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Manual SQL without sqlc
db.Exec("INSERT INTO incidents VALUES (?, ?, ?)", id, type, msg)

// ❌ WRONG - camelCase in JSON tags
type Incident struct {
	IncidentID string `json:"incidentId"` // Should be incident_id
}

// ❌ WRONG - Ignore migration errors
RunMigrations()
// Continue anyway - DANGEROUS!

// ❌ WRONG - Forget context_json
CreateIncident(type, severity, message) // No context data!

// ❌ WRONG - Use incidents table without indexes
// Performance will degrade with 10000+ incidents
```

**Correct Patterns:**

```go
// ✅ CORRECT - Use sqlc generated code
incident, err := queries.CreateIncident(ctx, CreateIncidentParams{
	IncidentID: uuid.New(),
	Type:       string(types.IncidentTypeCrash),
	Severity:   string(types.SeverityCritical),
	Message:    "Bot crashed",
	ContextJson: contextData,
})

// ✅ CORRECT - snake_case JSON tags
type Incident struct {
	IncidentID uuid.UUID `json:"incident_id" db:"incident_id"`
	Type       string    `json:"type" db:"type"`
}

// ✅ CORRECT - Check migration errors
if err := RunMigrations(); err != nil {
	log.Fatal().Err(err).Msg("migrations failed")
	return err
}

// ✅ CORRECT - Always include context
contextData, _ := (&CrashContext{
	PID:       os.Getpid(),
	Traceback: string(debug.Stack()),
	ErrorMsg:  err.Error(),
	Timestamp: time.Now(),
}).ToJSON()

incident := CreateIncidentRequest{
	Type:        types.IncidentTypeCrash,
	Severity:    types.SeverityCritical,
	Message:     "Bot crashed unexpectedly",
	ContextJSON: contextData,
}

// ✅ CORRECT - Use indexes for queries
CREATE INDEX idx_incidents_timestamp ON incidents(timestamp DESC);
CREATE INDEX idx_incidents_type ON incidents(type);
```

### References

**Story Source:**
- Epic 6, Story 6.1: `_bmad-output/planning-artifacts/epics.md` lines 1485-1523

**Functional Requirements:**
- **FR38:** Persistence état courant (RUNNING/PAUSED/SAFE), snapshots balances, checkpoints validés, incidents dans PostgreSQL
- **FR39:** Consultation directe base de données PostgreSQL pour forensics (`psql`)
- **FR40:** Logging chaque événement significatif au format JSON structuré (timestamp, level, event, données contextuelles)

**Non-Functional Requirements:**
- **NFR-REL-3:** CRITIQUE - Tolérance ZÉRO perte données trades
- **NFR-SEC-3:** Masquage données sensibles dans logs
- **NFR-MAINT-1:** CRITIQUE - Complexité code ≤50 lignes/fonction, cyclomatic ≤10
- **NFR-COMP-2:** CRITIQUE - Rétention logs ≥90j, export CSV fiscal

**Architecture Requirements:**
- **ARCH-5:** Database Layer: sqlc v1.27+ pour type-safe code generation from SQL
- **ARCH-6:** Databases: SQLite (trades immutables), PostgreSQL (état système), Redis (cache prix, locks)
- **ARCH-7:** Database Migrations: golang-migrate v4.17+ (versionnées rigoureuses)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-19:** Code Organization (Dependency Injection, Interface-based design, Error wrapping)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring (creates system_state table)
- Story 5.3: Trade execution with balance snapshots (creates trades table)
- Story 2.6: SAFE MODE implementation (triggers incidents)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Database patterns: migrations, sqlc, connection pooling
- Error handling: context wrapping, sentinel errors
- Logging: zerolog structured logs

**External Documentation:**
- [golang-migrate Documentation](https://github.com/golang-migrate/migrate)
- [sqlc Documentation](https://docs.sqlc.dev/)
- [pgx Documentation](https://github.com/jackc/pgx)
- [PostgreSQL JSONB](https://www.postgresql.org/docs/current/datatype-json.html)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- sqlc.yaml (sqlc configuration)
- migrations/postgres/006_incidents.up.sql (create incidents table)
- migrations/postgres/006_incidents.down.sql (drop incidents table)
- queries/postgres/incidents.sql (sqlc queries)
- internal/storage/postgres/incidents.sql.go (generated by sqlc)
- internal/storage/incident_repository.go (repository implementation)
- internal/storage/incident_repository_test.go (repository tests)
- internal/services/incident_service.go (business logic)
- internal/services/incident_service_test.go (service tests)
- internal/types/incident.go (incident types and enums)
- internal/types/incident_test.go (types tests)
- internal/models/incident.go (incident models)
- internal/models/incident_context.go (context structures)
- internal/storage/db.go (PostgreSQL connection)
- internal/storage/migrate.go (migration runner)
- cmd/migrate/main.go (migration CLI tool)
- tests/integration/incident_integration_test.go (integration tests)
