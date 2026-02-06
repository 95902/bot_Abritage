# Story 2.6: SAFE MODE Implementation

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want the bot to enter SAFE MODE automatically when critical issues occur,
So that my capital is protected.

## Acceptance Criteria

**Given** a critical condition occurs
**When** detected
**Then** bot automatically enters SAFE MODE

**Given** bot is in SAFE MODE
**When** I check the state
**Then** trading is disabled and monitoring continues

**Given** I try to resume from SAFE MODE
**When** I run `botctl resume`
**Then** command is rejected unless --confirm-safe flag is used

**And** SAFE MODE entry creates incident log

## Tasks / Subtasks

- [ ] Design SAFE MODE state machine (AC: #1, #2)
  - [ ] Define state transitions: RUNNING → SAFE_MODE
  - [ ] Define state transitions: PAUSED → SAFE_MODE
  - [ ] Define state transitions: SAFE_MODE → RUNNING (manual only)
  - [ ] Document all valid state transitions
  - [ ] Create state diagram documentation

- [ ] Implement SAFE MODE triggers (AC: #1)
  - [ ] Trigger 1: 3 crashes within 10 minutes
  - [ ] Trigger 2: Heartbeat lost (>60s without update)
  - [ ] Trigger 3: API failure rate >20% (NFR-INT-2)
  - [ ] Trigger 4: Critical system error (circuit breaker)
  - [ ] Create trigger detection logic in `internal/control/safe_mode_triggers.go`

- [ ] Create SAFE MODE orchestrator (AC: #1, #2)
  - [ ] Create `internal/control/safe_mode.go`
  - [ ] Implement `EnterSafeMode(reason string, context map[string]interface{}) error`
  - [ ] Implement `IsInSafeMode() bool`
  - [ ] Implement `GetSafeModeReason() string`
  - [ ] Implement state persistence to PostgreSQL system_state table
  - [ ] Verify trading is disabled when in SAFE_MODE
  - [ ] Verify monitoring continues when in SAFE_MODE

- [ ] Implement crash counter tracker (AC: #1, Trigger 1)
  - [ ] Create `internal/control/crash_tracker.go`
  - [ ] Track crash timestamps in-memory (last 10 minutes)
  - [ ] Implement sliding window logic
  - [ ] Trigger SAFE MODE after 3rd crash in 10 minutes
  - [ ] Reset counter after 10 minutes of stability
  - [ ] Persist crash history to incidents table

- [ ] Implement heartbeat monitor integration (AC: #1, Trigger 2)
  - [ ] Create `internal/control/heartbeat_monitor.go`
  - [ ] Monitor last heartbeat timestamp from database
  - [ ] Trigger SAFE MODE if heartbeat >60s old
  - [ ] Run check every 15 seconds
  - [ ] Handle database connection failures gracefully

- [ ] Implement API failure rate monitor (AC: #1, Trigger 3)
  - [ ] Create `internal/control/api_failure_monitor.go`
  - [ ] Track API call success/failure in sliding window (last 100 calls)
  - [ ] Calculate failure rate percentage
  - [ ] Trigger SAFE MODE if failure rate >20% (NFR-INT-2)
  - [ ] Track per-exchange failure rates (AscendEX, Mt Pelerin)
  - [ ] Log failure patterns for forensics

- [ ] Implement SAFE MODE behavior (AC: #2)
  - [ ] Disable all trading operations
  - [ ] Continue price monitoring
  - [ ] Continue wallet balance monitoring
  - [ ] Continue heartbeat updates
  - [ ] Continue logging
  - [ ] Block decision engine from approving trades
  - [ ] Block execution service from executing trades

- [ ] Implement incident logging (AC: #4)
  - [ ] Create `internal/audit/incident_logger.go`
  - [ ] Log incident to PostgreSQL incidents table
  - [ ] Capture trigger reason (crash_threshold/heartbeat_lost/api_failures)
  - [ ] Capture system state snapshot (JSON)
  - [ ] Capture last trade summary (if exists)
  - [ ] Capture current balances snapshot
  - [ ] Capture timestamp (ISO 8601)
  - [ ] Set severity to CRITICAL for SAFE MODE incidents

- [ ] Update botctl resume command (AC: #3)
  - [ ] Modify `cmd/botctl/commands/resume.go`
  - [ ] Add `--confirm-safe` flag
  - [ ] Check if bot is in SAFE_MODE state
  - [ ] Reject resume if in SAFE_MODE without --confirm-safe
  - [ ] Display error message explaining SAFE MODE
  - [ ] Display reason for SAFE MODE entry
  - [ ] Display incident ID for forensics
  - [ ] Prompt user to review logs before resuming

- [ ] Implement SAFE MODE exit logic (AC: #3)
  - [ ] Create `ExitSafeMode() error` in safe_mode.go
  - [ ] Verify --confirm-safe flag is present
  - [ ] Log SAFE MODE exit to incidents table
  - [ ] Update system_state to PAUSED (not RUNNING)
  - [ ] Require separate `resume` to go from PAUSED → RUNNING
  - [ ] Clear SAFE MODE reason and context
  - [ ] Reset crash counter

- [ ] Implement Dashboard SAFE MODE indicator (AC: #2)
  - [ ] Add SAFE MODE detection in dashboard API
  - [ ] Display red banner "⚠️ SAFE MODE ACTIVE" at top of dashboard
  - [ ] Display SAFE MODE reason below banner
  - [ ] Display timestamp of SAFE MODE entry
  - [ ] Display incident ID for reference
  - [ ] Disable "Resume" button (require CLI with --confirm-safe)
  - [ ] Show "Trading Disabled - Monitoring Active" status

- [ ] Create SAFE MODE integration tests
  - [ ] Test crash threshold trigger (3 crashes in 10 minutes)
  - [ ] Test heartbeat timeout trigger (>60s)
  - [ ] Test API failure rate trigger (>20%)
  - [ ] Test trading disabled in SAFE MODE
  - [ ] Test monitoring continues in SAFE MODE
  - [ ] Test resume rejection without --confirm-safe
  - [ ] Test resume acceptance with --confirm-safe
  - [ ] Test incident logging on SAFE MODE entry
  - [ ] Test dashboard red banner display

- [ ] Create SAFE MODE unit tests
  - [ ] Test state transitions
  - [ ] Test crash counter sliding window
  - [ ] Test heartbeat monitor logic
  - [ ] Test API failure rate calculation
  - [ ] Test EnterSafeMode function
  - [ ] Test ExitSafeMode function
  - [ ] Test IsInSafeMode function
  - [ ] Test GetSafeModeReason function

- [ ] Update system documentation
  - [ ] Document SAFE MODE triggers
  - [ ] Document SAFE MODE behavior
  - [ ] Document SAFE MODE exit procedure
  - [ ] Document incident log format
  - [ ] Create SAFE MODE troubleshooting guide
  - [ ] Add SAFE MODE examples to README

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements core safety features:
- **FR32:** Automatic SAFE MODE after 3 crashes in 10 minutes
- **FR33:** SAFE MODE disables trading, maintains monitoring
- **FR34:** Manual exit via `botctl resume --confirm-safe`
- **FR35:** Auto-pause if health check fails (heartbeat >60s)
- **FR36:** "Pause > Action" principle
- **NFR-INT-2:** SAFE MODE if API failures >20%

See: `_bmad-output/planning-artifacts/prd.md` lines 2278-2287 for FR32-FR36 details.
See: `_bmad-output/planning-artifacts/prd.md` lines 2469-2476 for NFR-INT-2 details.

### SAFE MODE State Machine

**State Diagram:**

```
                    ┌──────────────┐
                    │   STOPPED    │
                    └──────┬───────┘
                           │ start
                           ▼
                    ┌──────────────┐
          ┌────────►│   RUNNING    │◄────────┐
          │         └──────┬───────┘         │
          │                │                 │
          │ resume         │ pause           │ resume
          │         (manual)│                 │
          │                ▼                 │
          │         ┌──────────────┐         │
          │         │    PAUSED    │─────────┘
          │         └──────┬───────┘
          │                │
          │                │ critical trigger
          │                │ (auto)
          │                ▼
          │         ┌──────────────┐
          └─────────│  SAFE_MODE   │
 resume             └──────────────┘
 --confirm-safe
 (manual only)
```

**State Transitions:**

| From State | To State  | Trigger                           | Type      |
|------------|-----------|-----------------------------------|-----------|
| RUNNING    | PAUSED    | User `botctl pause`               | Manual    |
| RUNNING    | SAFE_MODE | 3 crashes in 10 min               | Automatic |
| RUNNING    | SAFE_MODE | Heartbeat timeout >60s            | Automatic |
| RUNNING    | SAFE_MODE | API failure rate >20%             | Automatic |
| RUNNING    | SAFE_MODE | Circuit breaker critical error   | Automatic |
| PAUSED     | RUNNING   | User `botctl resume`              | Manual    |
| PAUSED     | SAFE_MODE | 3 crashes in 10 min               | Automatic |
| PAUSED     | SAFE_MODE | Heartbeat timeout >60s            | Automatic |
| PAUSED     | SAFE_MODE | API failure rate >20%             | Automatic |
| SAFE_MODE  | PAUSED    | User `botctl resume --confirm-safe` | Manual  |
| PAUSED     | RUNNING   | User `botctl resume`              | Manual    |

**CRITICAL RULES:**
1. SAFE_MODE can ONLY be exited manually (never automatic)
2. SAFE_MODE exit requires `--confirm-safe` flag (explicit acknowledgment)
3. SAFE_MODE exit goes to PAUSED first, then requires second `resume` to RUNNING
4. Any state can transition to SAFE_MODE automatically (including PAUSED)
5. SAFE_MODE always creates incident log entry

### SAFE MODE Triggers

**Trigger 1: Crash Threshold (3 in 10 minutes)**

```go
// internal/control/crash_tracker.go
package control

import (
    "sync"
    "time"
)

type CrashTracker struct {
    mu             sync.RWMutex
    crashes        []time.Time
    maxCrashes     int           // 3
    timeWindow     time.Duration // 10 minutes
    safeModeOrch   *SafeModeOrchestrator
}

func NewCrashTracker(safeModeOrch *SafeModeOrchestrator) *CrashTracker {
    return &CrashTracker{
        crashes:      make([]time.Time, 0),
        maxCrashes:   3,
        timeWindow:   10 * time.Minute,
        safeModeOrch: safeModeOrch,
    }
}

func (ct *CrashTracker) RecordCrash() error {
    ct.mu.Lock()
    defer ct.mu.Unlock()

    now := time.Now()
    ct.crashes = append(ct.crashes, now)

    // Remove crashes older than time window (sliding window)
    cutoff := now.Add(-ct.timeWindow)
    validCrashes := make([]time.Time, 0)
    for _, crash := range ct.crashes {
        if crash.After(cutoff) {
            validCrashes = append(validCrashes, crash)
        }
    }
    ct.crashes = validCrashes

    // Check if threshold exceeded
    if len(ct.crashes) >= ct.maxCrashes {
        context := map[string]interface{}{
            "crash_count":     len(ct.crashes),
            "time_window_min": ct.timeWindow.Minutes(),
            "crashes":         ct.crashes,
        }
        return ct.safeModeOrch.EnterSafeMode("crash_threshold", context)
    }

    return nil
}

func (ct *CrashTracker) Reset() {
    ct.mu.Lock()
    defer ct.mu.Unlock()
    ct.crashes = make([]time.Time, 0)
}

func (ct *CrashTracker) GetCrashCount() int {
    ct.mu.RLock()
    defer ct.mu.RUnlock()

    now := time.Now()
    cutoff := now.Add(-ct.timeWindow)
    count := 0
    for _, crash := range ct.crashes {
        if crash.After(cutoff) {
            count++
        }
    }
    return count
}
```

**Trigger 2: Heartbeat Timeout (>60s)**

```go
// internal/control/heartbeat_monitor.go
package control

import (
    "context"
    "time"

    "github.com/marcel/bot_Abritage/internal/storage"
    "github.com/rs/zerolog/log"
)

type HeartbeatMonitor struct {
    repo          storage.Querier
    timeout       time.Duration // 60s
    checkInterval time.Duration // 15s
    safeModeOrch  *SafeModeOrchestrator
}

func NewHeartbeatMonitor(repo storage.Querier, safeModeOrch *SafeModeOrchestrator) *HeartbeatMonitor {
    return &HeartbeatMonitor{
        repo:          repo,
        timeout:       60 * time.Second,
        checkInterval: 15 * time.Second,
        safeModeOrch:  safeModeOrch,
    }
}

func (hm *HeartbeatMonitor) Start(ctx context.Context) error {
    ticker := time.NewTicker(hm.checkInterval)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-ticker.C:
            if err := hm.checkHeartbeat(ctx); err != nil {
                log.Error().Err(err).Msg("heartbeat check failed")
                // Don't trigger SAFE MODE on check failure, only on timeout
            }
        }
    }
}

func (hm *HeartbeatMonitor) checkHeartbeat(ctx context.Context) error {
    // Get last heartbeat from database
    heartbeat, err := hm.repo.GetLatestHeartbeat(ctx)
    if err != nil {
        return fmt.Errorf("getting latest heartbeat: %w", err)
    }

    // Check if heartbeat is too old
    timeSinceHeartbeat := time.Since(heartbeat.Timestamp)
    if timeSinceHeartbeat > hm.timeout {
        log.Warn().
            Dur("time_since_heartbeat", timeSinceHeartbeat).
            Dur("timeout", hm.timeout).
            Msg("heartbeat timeout detected")

        context := map[string]interface{}{
            "last_heartbeat":      heartbeat.Timestamp,
            "time_since_seconds":  timeSinceHeartbeat.Seconds(),
            "timeout_seconds":     hm.timeout.Seconds(),
        }
        return hm.safeModeOrch.EnterSafeMode("heartbeat_lost", context)
    }

    return nil
}
```

**Trigger 3: API Failure Rate >20% (NFR-INT-2)**

```go
// internal/control/api_failure_monitor.go
package control

import (
    "sync"
)

type APIFailureMonitor struct {
    mu              sync.RWMutex
    results         []bool // true = success, false = failure
    windowSize      int    // 100 calls
    failureThreshold float64 // 0.20 (20%)
    safeModeOrch    *SafeModeOrchestrator
}

func NewAPIFailureMonitor(safeModeOrch *SafeModeOrchestrator) *APIFailureMonitor {
    return &APIFailureMonitor{
        results:          make([]bool, 0, 100),
        windowSize:       100,
        failureThreshold: 0.20, // 20%
        safeModeOrch:     safeModeOrch,
    }
}

func (afm *APIFailureMonitor) RecordSuccess() {
    afm.recordResult(true)
}

func (afm *APIFailureMonitor) RecordFailure() error {
    return afm.recordResult(false)
}

func (afm *APIFailureMonitor) recordResult(success bool) error {
    afm.mu.Lock()
    defer afm.mu.Unlock()

    afm.results = append(afm.results, success)

    // Keep only last windowSize results
    if len(afm.results) > afm.windowSize {
        afm.results = afm.results[len(afm.results)-afm.windowSize:]
    }

    // Only check threshold if we have enough data
    if len(afm.results) < 20 {
        return nil // Not enough data yet
    }

    // Calculate failure rate
    failureRate := afm.calculateFailureRate()
    if failureRate > afm.failureThreshold {
        context := map[string]interface{}{
            "failure_rate":     failureRate,
            "threshold":        afm.failureThreshold,
            "window_size":      len(afm.results),
            "failure_count":    afm.countFailures(),
        }
        return afm.safeModeOrch.EnterSafeMode("api_failures", context)
    }

    return nil
}

func (afm *APIFailureMonitor) calculateFailureRate() float64 {
    if len(afm.results) == 0 {
        return 0.0
    }

    failures := afm.countFailures()
    return float64(failures) / float64(len(afm.results))
}

func (afm *APIFailureMonitor) countFailures() int {
    failures := 0
    for _, success := range afm.results {
        if !success {
            failures++
        }
    }
    return failures
}

func (afm *APIFailureMonitor) GetFailureRate() float64 {
    afm.mu.RLock()
    defer afm.mu.RUnlock()
    return afm.calculateFailureRate()
}

func (afm *APIFailureMonitor) Reset() {
    afm.mu.Lock()
    defer afm.mu.Unlock()
    afm.results = make([]bool, 0, afm.windowSize)
}
```

### SAFE MODE Orchestrator

**Core Implementation:**

```go
// internal/control/safe_mode.go
package control

import (
    "context"
    "encoding/json"
    "fmt"
    "sync"
    "time"

    "github.com/marcel/bot_Abritage/internal/audit"
    "github.com/marcel/bot_Abritage/internal/storage"
    "github.com/rs/zerolog/log"
)

type SafeModeOrchestrator struct {
    mu              sync.RWMutex
    inSafeMode      bool
    reason          string
    context         map[string]interface{}
    entryTimestamp  time.Time
    stateRepo       storage.Querier
    incidentLogger  *audit.IncidentLogger
}

func NewSafeModeOrchestrator(
    stateRepo storage.Querier,
    incidentLogger *audit.IncidentLogger,
) *SafeModeOrchestrator {
    return &SafeModeOrchestrator{
        inSafeMode:     false,
        stateRepo:      stateRepo,
        incidentLogger: incidentLogger,
    }
}

func (smo *SafeModeOrchestrator) EnterSafeMode(
    reason string,
    context map[string]interface{},
) error {
    smo.mu.Lock()
    defer smo.mu.Unlock()

    // Already in SAFE MODE
    if smo.inSafeMode {
        log.Warn().
            Str("reason", reason).
            Msg("already in SAFE MODE, ignoring duplicate trigger")
        return nil
    }

    smo.inSafeMode = true
    smo.reason = reason
    smo.context = context
    smo.entryTimestamp = time.Now()

    log.Error().
        Str("reason", reason).
        Interface("context", context).
        Msg("ENTERING SAFE MODE")

    // Update system state in database
    ctx := context.Background()
    if err := smo.updateSystemState(ctx, "SAFE_MODE"); err != nil {
        log.Error().Err(err).Msg("failed to update system state to SAFE_MODE")
        // Continue anyway - in-memory state is set
    }

    // Log incident
    if err := smo.logIncident(ctx, reason, context); err != nil {
        log.Error().Err(err).Msg("failed to log SAFE MODE incident")
        // Continue anyway - SAFE MODE is active
    }

    return nil
}

func (smo *SafeModeOrchestrator) ExitSafeMode(ctx context.Context) error {
    smo.mu.Lock()
    defer smo.mu.Unlock()

    if !smo.inSafeMode {
        return fmt.Errorf("not in SAFE MODE")
    }

    log.Info().
        Str("reason", smo.reason).
        Dur("duration", time.Since(smo.entryTimestamp)).
        Msg("EXITING SAFE MODE")

    // Update system state to PAUSED (not RUNNING)
    if err := smo.updateSystemState(ctx, "PAUSED"); err != nil {
        return fmt.Errorf("updating system state to PAUSED: %w", err)
    }

    // Log exit incident
    exitContext := map[string]interface{}{
        "previous_reason": smo.reason,
        "duration_seconds": time.Since(smo.entryTimestamp).Seconds(),
    }
    if err := smo.logIncident(ctx, "safe_mode_exit", exitContext); err != nil {
        log.Error().Err(err).Msg("failed to log SAFE MODE exit incident")
        // Continue anyway
    }

    smo.inSafeMode = false
    smo.reason = ""
    smo.context = nil
    smo.entryTimestamp = time.Time{}

    return nil
}

func (smo *SafeModeOrchestrator) IsInSafeMode() bool {
    smo.mu.RLock()
    defer smo.mu.RUnlock()
    return smo.inSafeMode
}

func (smo *SafeModeOrchestrator) GetSafeModeReason() string {
    smo.mu.RLock()
    defer smo.mu.RUnlock()
    return smo.reason
}

func (smo *SafeModeOrchestrator) GetSafeModeContext() map[string]interface{} {
    smo.mu.RLock()
    defer smo.mu.RUnlock()
    return smo.context
}

func (smo *SafeModeOrchestrator) GetSafeModeEntryTime() time.Time {
    smo.mu.RLock()
    defer smo.mu.RUnlock()
    return smo.entryTimestamp
}

func (smo *SafeModeOrchestrator) updateSystemState(ctx context.Context, state string) error {
    return smo.stateRepo.UpdateSystemState(ctx, storage.UpdateSystemStateParams{
        State:         state,
        LastHeartbeat: time.Now(),
    })
}

func (smo *SafeModeOrchestrator) logIncident(
    ctx context.Context,
    reason string,
    context map[string]interface{},
) error {
    // Get current system state snapshot
    stateSnapshot, err := smo.getSystemStateSnapshot(ctx)
    if err != nil {
        log.Error().Err(err).Msg("failed to get system state snapshot")
        stateSnapshot = map[string]interface{}{"error": err.Error()}
    }

    // Merge context with state snapshot
    fullContext := make(map[string]interface{})
    for k, v := range context {
        fullContext[k] = v
    }
    fullContext["state_snapshot"] = stateSnapshot

    contextJSON, err := json.Marshal(fullContext)
    if err != nil {
        return fmt.Errorf("marshaling context: %w", err)
    }

    incident := storage.CreateIncidentParams{
        Level:     "critical",
        Message:   fmt.Sprintf("SAFE MODE triggered: %s", reason),
        Source:    "safe_mode_orchestrator",
        Context:   contextJSON,
        Resolved:  false,
        CreatedAt: time.Now(),
    }

    if err := smo.incidentLogger.LogIncident(ctx, incident); err != nil {
        return fmt.Errorf("logging incident: %w", err)
    }

    return nil
}

func (smo *SafeModeOrchestrator) getSystemStateSnapshot(ctx context.Context) (map[string]interface{}, error) {
    state, err := smo.stateRepo.GetSystemState(ctx)
    if err != nil {
        return nil, fmt.Errorf("getting system state: %w", err)
    }

    snapshot := map[string]interface{}{
        "state":          state.State,
        "mode":           state.Mode,
        "last_heartbeat": state.LastHeartbeat,
        "uptime_seconds": state.UptimeSeconds,
        "version":        state.Version,
    }

    return snapshot, nil
}
```

### SAFE MODE Behavior Implementation

**Disable Trading in Decision Engine:**

```go
// internal/decision/engine.go
package decision

func (de *DecisionEngine) ApproveOpportunity(
    ctx context.Context,
    opp *Opportunity,
) (*ApprovedTrade, error) {
    // CRITICAL: Check SAFE MODE before approving any trade
    if de.safeModeOrch.IsInSafeMode() {
        log.Warn().
            Str("opportunity_id", opp.ID).
            Str("safe_mode_reason", de.safeModeOrch.GetSafeModeReason()).
            Msg("TRADE BLOCKED - SAFE MODE ACTIVE")
        return nil, fmt.Errorf("trading disabled: SAFE MODE active (reason: %s)",
            de.safeModeOrch.GetSafeModeReason())
    }

    // Continue with normal approval logic...
}
```

**Disable Trading in Execution Service:**

```go
// internal/execution/service.go
package execution

func (es *ExecutionService) ExecuteTrade(
    ctx context.Context,
    trade *ApprovedTrade,
) error {
    // CRITICAL: Double-check SAFE MODE before execution
    if es.safeModeOrch.IsInSafeMode() {
        log.Error().
            Str("trade_id", trade.ID).
            Str("safe_mode_reason", es.safeModeOrch.GetSafeModeReason()).
            Msg("EXECUTION BLOCKED - SAFE MODE ACTIVE")
        return fmt.Errorf("execution blocked: SAFE MODE active (reason: %s)",
            es.safeModeOrch.GetSafeModeReason())
    }

    // Continue with normal execution logic...
}
```

**Continue Monitoring in SAFE MODE:**

```go
// internal/price/monitor.go
package price

func (pm *PriceMonitor) Start(ctx context.Context) error {
    // Price monitoring continues even in SAFE MODE
    // No SAFE MODE check here - monitoring always runs
    ticker := time.NewTicker(pm.interval)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-ticker.C:
            if err := pm.fetchPrices(ctx); err != nil {
                log.Error().Err(err).Msg("failed to fetch prices")
            }
        }
    }
}
```

### Incident Logging

**Incident Table Schema (from Epic 6.1):**

```sql
-- migrations/003_create_incidents.up.sql
CREATE TABLE incidents (
    id UUID PRIMARY KEY,
    level TEXT NOT NULL,  -- warning | critical
    message TEXT NOT NULL,
    source TEXT NOT NULL,
    context JSONB,
    resolved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL
);

CREATE INDEX idx_incidents_created_at ON incidents(created_at DESC);
CREATE INDEX idx_incidents_level ON incidents(level);
CREATE INDEX idx_incidents_resolved ON incidents(resolved);
```

**Incident Logger Implementation:**

```go
// internal/audit/incident_logger.go
package audit

import (
    "context"
    "fmt"

    "github.com/google/uuid"
    "github.com/marcel/bot_Abritage/internal/storage"
    "github.com/rs/zerolog/log"
)

type IncidentLogger struct {
    repo storage.Querier
}

func NewIncidentLogger(repo storage.Querier) *IncidentLogger {
    return &IncidentLogger{
        repo: repo,
    }
}

func (il *IncidentLogger) LogIncident(
    ctx context.Context,
    params storage.CreateIncidentParams,
) error {
    // Generate UUID for incident
    incidentID := uuid.New()
    params.ID = incidentID

    log.Info().
        Str("incident_id", incidentID.String()).
        Str("level", params.Level).
        Str("source", params.Source).
        Msg("logging incident")

    if err := il.repo.CreateIncident(ctx, params); err != nil {
        return fmt.Errorf("creating incident: %w", err)
    }

    return nil
}

func (il *IncidentLogger) GetIncident(
    ctx context.Context,
    id uuid.UUID,
) (*storage.Incident, error) {
    incident, err := il.repo.GetIncident(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("getting incident: %w", err)
    }
    return &incident, nil
}

func (il *IncidentLogger) GetUnresolvedIncidents(
    ctx context.Context,
) ([]storage.Incident, error) {
    incidents, err := il.repo.GetUnresolvedIncidents(ctx)
    if err != nil {
        return nil, fmt.Errorf("getting unresolved incidents: %w", err)
    }
    return incidents, nil
}

func (il *IncidentLogger) ResolveIncident(
    ctx context.Context,
    id uuid.UUID,
) error {
    if err := il.repo.ResolveIncident(ctx, id); err != nil {
        return fmt.Errorf("resolving incident: %w", err)
    }

    log.Info().
        Str("incident_id", id.String()).
        Msg("incident resolved")

    return nil
}
```

### botctl resume Command Update

**Command Implementation:**

```go
// cmd/botctl/commands/resume.go
package commands

import (
    "context"
    "fmt"
    "os"
    "time"

    "github.com/marcel/bot_Abritage/internal/client"
    "github.com/spf13/cobra"
)

var (
    confirmSafe bool
)

var resumeCmd = &cobra.Command{
    Use:   "resume",
    Short: "Resume the bot from PAUSED or SAFE_MODE state",
    Long: `Resume the bot from PAUSED or SAFE_MODE state.

IMPORTANT: If the bot is in SAFE_MODE, you MUST use the --confirm-safe flag
to acknowledge that you have reviewed the incident logs and are certain it's
safe to resume operations.

Examples:
  botctl resume                    # Resume from PAUSED state
  botctl resume --confirm-safe     # Resume from SAFE_MODE state`,
    RunE: runResume,
}

func init() {
    resumeCmd.Flags().BoolVar(&confirmSafe, "confirm-safe", false,
        "Confirm safe to resume from SAFE_MODE (required for SAFE_MODE)")
    rootCmd.AddCommand(resumeCmd)
}

func runResume(cmd *cobra.Command, args []string) error {
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    // Create API client
    c := client.NewClient("http://127.0.0.1:8080", os.Getenv("BOT_AUTH_TOKEN"))

    // Get current state
    status, err := c.GetStatus(ctx)
    if err != nil {
        return fmt.Errorf("getting bot status: %w", err)
    }

    // Check if in SAFE_MODE
    if status.State == "SAFE_MODE" {
        if !confirmSafe {
            fmt.Fprintf(os.Stderr, `ERROR: Bot is in SAFE MODE

SAFE MODE was triggered due to: %s

You must review the incident logs before resuming:
  botctl logs --incident

To resume from SAFE MODE, you MUST explicitly confirm with:
  botctl resume --confirm-safe

This is a safety measure to prevent automatic resumption without human review.

Incident details:
- Reason: %s
- Timestamp: %s
- Incident ID: %s

`, status.SafeModeReason, status.SafeModeReason,
                status.SafeModeTimestamp, status.SafeModeIncidentID)
            return fmt.Errorf("--confirm-safe flag required to resume from SAFE_MODE")
        }

        fmt.Printf("⚠️  Resuming from SAFE MODE (reason: %s)\n", status.SafeModeReason)
        fmt.Printf("⚠️  Bot will transition to PAUSED state first\n")
        fmt.Printf("⚠️  Run 'botctl resume' again to go from PAUSED → RUNNING\n\n")
    }

    // Call resume API
    if err := c.Resume(ctx, confirmSafe); err != nil {
        return fmt.Errorf("resuming bot: %w", err)
    }

    if status.State == "SAFE_MODE" {
        fmt.Println("✓ Bot exited SAFE MODE → PAUSED")
        fmt.Println("  Run 'botctl resume' again to start trading")
    } else {
        fmt.Println("✓ Bot resumed → RUNNING")
    }

    return nil
}
```

**API Handler:**

```go
// internal/api/handlers.go
package api

func (h *Handlers) handleResume(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    // Parse request body
    var req struct {
        ConfirmSafe bool `json:"confirm_safe"`
    }
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "invalid request body", http.StatusBadRequest)
        return
    }

    // Get current state
    state, err := h.stateRepo.GetSystemState(ctx)
    if err != nil {
        http.Error(w, "failed to get system state", http.StatusInternalServerError)
        return
    }

    // Check if in SAFE_MODE
    if state.State == "SAFE_MODE" {
        if !req.ConfirmSafe {
            http.Error(w, "must use --confirm-safe flag to resume from SAFE_MODE",
                http.StatusBadRequest)
            return
        }

        // Exit SAFE MODE
        if err := h.safeModeOrch.ExitSafeMode(ctx); err != nil {
            http.Error(w, fmt.Sprintf("failed to exit SAFE MODE: %v", err),
                http.StatusInternalServerError)
            return
        }

        // State is now PAUSED
        w.WriteHeader(http.StatusOK)
        json.NewEncoder(w).Encode(map[string]string{
            "message": "exited SAFE MODE to PAUSED state",
            "state":   "PAUSED",
        })
        return
    }

    // Normal resume from PAUSED → RUNNING
    if state.State != "PAUSED" {
        http.Error(w, fmt.Sprintf("cannot resume from %s state", state.State),
            http.StatusBadRequest)
        return
    }

    if err := h.stateRepo.UpdateSystemState(ctx, storage.UpdateSystemStateParams{
        State:         "RUNNING",
        LastHeartbeat: time.Now(),
    }); err != nil {
        http.Error(w, "failed to update state", http.StatusInternalServerError)
        return
    }

    w.WriteHeader(http.StatusOK)
    json.NewEncoder(w).Encode(map[string]string{
        "message": "bot resumed",
        "state":   "RUNNING",
    })
}
```

### Dashboard SAFE MODE Indicator

**Dashboard HTML Update:**

```html
<!-- web/static/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bot_Abritage Dashboard</title>
    <style>
        /* Existing styles... */

        .safe-mode-banner {
            background-color: #e74c3c;
            color: white;
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 18px;
            border-bottom: 4px solid #c0392b;
            display: none; /* Hidden by default */
        }

        .safe-mode-banner.active {
            display: block;
        }

        .safe-mode-details {
            background-color: #fdecea;
            border: 2px solid #e74c3c;
            padding: 15px;
            margin: 15px 0;
            border-radius: 4px;
            display: none;
        }

        .safe-mode-details.active {
            display: block;
        }

        .safe-mode-details h3 {
            color: #e74c3c;
            margin-top: 0;
        }

        .safe-mode-details p {
            margin: 5px 0;
        }

        .safe-mode-details code {
            background-color: #f5f5f5;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: monospace;
        }
    </style>
</head>
<body>
    <!-- SAFE MODE Banner -->
    <div id="safeModeBar" class="safe-mode-banner">
        ⚠️ SAFE MODE ACTIVE ⚠️
    </div>

    <div class="container">
        <h1>bot_Abritage Dashboard</h1>

        <!-- SAFE MODE Details -->
        <div id="safeModeDetails" class="safe-mode-details">
            <h3>⚠️ SAFE MODE Active - Trading Disabled</h3>
            <p><strong>Reason:</strong> <span id="safeModeReason"></span></p>
            <p><strong>Activated:</strong> <span id="safeModeTimestamp"></span></p>
            <p><strong>Incident ID:</strong> <code id="safeModeIncidentID"></code></p>
            <p><strong>Status:</strong> Trading is DISABLED. Monitoring continues.</p>
            <p><strong>To Resume:</strong></p>
            <ol>
                <li>Review incident logs: <code>botctl logs --incident</code></li>
                <li>Verify system is stable</li>
                <li>Exit SAFE MODE: <code>botctl resume --confirm-safe</code></li>
                <li>Resume trading: <code>botctl resume</code></li>
            </ol>
        </div>

        <!-- Existing dashboard content... -->
    </div>

    <script>
        async function updateDashboard() {
            try {
                const response = await fetch('/api/status');
                const data = await response.json();

                // Update SAFE MODE banner
                const safeModeBar = document.getElementById('safeModeBar');
                const safeModeDetails = document.getElementById('safeModeDetails');

                if (data.state === 'SAFE_MODE') {
                    safeModeBar.classList.add('active');
                    safeModeDetails.classList.add('active');

                    document.getElementById('safeModeReason').textContent =
                        data.safe_mode_reason || 'Unknown';
                    document.getElementById('safeModeTimestamp').textContent =
                        new Date(data.safe_mode_timestamp).toLocaleString();
                    document.getElementById('safeModeIncidentID').textContent =
                        data.safe_mode_incident_id || 'N/A';
                } else {
                    safeModeBar.classList.remove('active');
                    safeModeDetails.classList.remove('active');
                }

                // Update other dashboard elements...
            } catch (error) {
                console.error('Failed to update dashboard:', error);
            }
        }

        // Update every 2 seconds
        setInterval(updateDashboard, 2000);
        updateDashboard(); // Initial load
    </script>
</body>
</html>
```

**API Status Response Update:**

```go
// internal/api/handlers.go
package api

type StatusResponse struct {
    State               string    `json:"state"`
    Mode                string    `json:"mode"`
    Uptime              int64     `json:"uptime_seconds"`
    LastHeartbeat       time.Time `json:"last_heartbeat"`
    Version             string    `json:"version"`
    SafeModeReason      string    `json:"safe_mode_reason,omitempty"`
    SafeModeTimestamp   time.Time `json:"safe_mode_timestamp,omitempty"`
    SafeModeIncidentID  string    `json:"safe_mode_incident_id,omitempty"`
    // ... other fields
}

func (h *Handlers) handleStatus(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    state, err := h.stateRepo.GetSystemState(ctx)
    if err != nil {
        http.Error(w, "failed to get system state", http.StatusInternalServerError)
        return
    }

    resp := StatusResponse{
        State:         state.State,
        Mode:          state.Mode,
        Uptime:        state.UptimeSeconds,
        LastHeartbeat: state.LastHeartbeat,
        Version:       state.Version,
    }

    // Add SAFE MODE details if in SAFE MODE
    if state.State == "SAFE_MODE" && h.safeModeOrch.IsInSafeMode() {
        resp.SafeModeReason = h.safeModeOrch.GetSafeModeReason()
        resp.SafeModeTimestamp = h.safeModeOrch.GetSafeModeEntryTime()

        // Get incident ID from context
        context := h.safeModeOrch.GetSafeModeContext()
        if incidentID, ok := context["incident_id"].(string); ok {
            resp.SafeModeIncidentID = incidentID
        }
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}
```

### Testing Instructions

**Unit Tests:**

```go
// internal/control/safe_mode_test.go
package control

import (
    "context"
    "testing"
    "time"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestSafeModeOrchestrator_EnterSafeMode(t *testing.T) {
    // Setup
    repo := newMockStateRepo()
    incidentLogger := newMockIncidentLogger()
    smo := NewSafeModeOrchestrator(repo, incidentLogger)

    // Test
    err := smo.EnterSafeMode("test_reason", map[string]interface{}{
        "test_key": "test_value",
    })

    // Assertions
    require.NoError(t, err)
    assert.True(t, smo.IsInSafeMode())
    assert.Equal(t, "test_reason", smo.GetSafeModeReason())
    assert.Equal(t, "test_value", smo.GetSafeModeContext()["test_key"])
}

func TestSafeModeOrchestrator_ExitSafeMode(t *testing.T) {
    // Setup
    repo := newMockStateRepo()
    incidentLogger := newMockIncidentLogger()
    smo := NewSafeModeOrchestrator(repo, incidentLogger)

    // Enter SAFE MODE first
    err := smo.EnterSafeMode("test_reason", nil)
    require.NoError(t, err)

    // Test
    ctx := context.Background()
    err = smo.ExitSafeMode(ctx)

    // Assertions
    require.NoError(t, err)
    assert.False(t, smo.IsInSafeMode())
    assert.Empty(t, smo.GetSafeModeReason())

    // Verify state updated to PAUSED
    assert.Equal(t, "PAUSED", repo.lastState)
}

func TestCrashTracker_ThresholdExceeded(t *testing.T) {
    // Setup
    smo := newMockSafeModeOrchestrator()
    ct := NewCrashTracker(smo)

    // Record 2 crashes - should NOT trigger SAFE MODE
    err := ct.RecordCrash()
    require.NoError(t, err)
    assert.False(t, smo.IsInSafeMode())

    err = ct.RecordCrash()
    require.NoError(t, err)
    assert.False(t, smo.IsInSafeMode())

    // Record 3rd crash - should trigger SAFE MODE
    err = ct.RecordCrash()
    require.NoError(t, err)
    assert.True(t, smo.IsInSafeMode())
    assert.Equal(t, "crash_threshold", smo.GetSafeModeReason())
}

func TestCrashTracker_SlidingWindow(t *testing.T) {
    // Setup
    smo := newMockSafeModeOrchestrator()
    ct := NewCrashTracker(smo)
    ct.timeWindow = 100 * time.Millisecond // Short window for test

    // Record crash
    err := ct.RecordCrash()
    require.NoError(t, err)

    // Wait for window to expire
    time.Sleep(150 * time.Millisecond)

    // Record 2 more crashes - should NOT trigger (old crash expired)
    err = ct.RecordCrash()
    require.NoError(t, err)
    err = ct.RecordCrash()
    require.NoError(t, err)

    assert.False(t, smo.IsInSafeMode())
    assert.Equal(t, 2, ct.GetCrashCount())
}

func TestAPIFailureMonitor_ThresholdExceeded(t *testing.T) {
    // Setup
    smo := newMockSafeModeOrchestrator()
    afm := NewAPIFailureMonitor(smo)
    afm.windowSize = 10 // Small window for test

    // Record 7 successes, 3 failures = 30% failure rate (> 20% threshold)
    for i := 0; i < 7; i++ {
        afm.RecordSuccess()
    }
    for i := 0; i < 2; i++ {
        err := afm.RecordFailure()
        require.NoError(t, err)
    }

    // 3rd failure should trigger SAFE MODE
    err := afm.RecordFailure()
    require.NoError(t, err)

    assert.True(t, smo.IsInSafeMode())
    assert.Equal(t, "api_failures", smo.GetSafeModeReason())
    assert.Equal(t, 0.30, afm.GetFailureRate())
}

func TestHeartbeatMonitor_TimeoutDetected(t *testing.T) {
    // Setup
    repo := newMockStateRepo()
    smo := newMockSafeModeOrchestrator()
    hm := NewHeartbeatMonitor(repo, smo)
    hm.timeout = 100 * time.Millisecond // Short timeout for test

    // Set old heartbeat
    repo.heartbeat.Timestamp = time.Now().Add(-200 * time.Millisecond)

    // Test
    ctx := context.Background()
    err := hm.checkHeartbeat(ctx)

    // Assertions
    require.NoError(t, err)
    assert.True(t, smo.IsInSafeMode())
    assert.Equal(t, "heartbeat_lost", smo.GetSafeModeReason())
}
```

**Integration Tests:**

```go
// tests/integration/safe_mode_test.go
package integration

import (
    "context"
    "testing"
    "time"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestSafeModeIntegration_CrashThreshold(t *testing.T) {
    // Setup full system
    system := setupTestSystem(t)
    defer system.Shutdown()

    // Simulate 3 crashes
    for i := 0; i < 3; i++ {
        system.SimulateCrash()
        time.Sleep(100 * time.Millisecond)
    }

    // Verify SAFE MODE activated
    status := system.GetStatus()
    assert.Equal(t, "SAFE_MODE", status.State)
    assert.Equal(t, "crash_threshold", status.SafeModeReason)

    // Verify incident logged
    incidents := system.GetIncidents()
    require.Len(t, incidents, 1)
    assert.Equal(t, "critical", incidents[0].Level)
    assert.Contains(t, incidents[0].Message, "SAFE MODE triggered")
}

func TestSafeModeIntegration_TradingDisabled(t *testing.T) {
    // Setup
    system := setupTestSystem(t)
    defer system.Shutdown()

    // Enter SAFE MODE
    system.EnterSafeMode("test_trigger", nil)

    // Try to execute trade
    trade := system.CreateTestTrade()
    err := system.ExecuteTrade(trade)

    // Verify trade blocked
    require.Error(t, err)
    assert.Contains(t, err.Error(), "SAFE MODE active")

    // Verify no trade in database
    trades := system.GetTrades()
    assert.Empty(t, trades)
}

func TestSafeModeIntegration_MonitoringContinues(t *testing.T) {
    // Setup
    system := setupTestSystem(t)
    defer system.Shutdown()

    // Enter SAFE MODE
    system.EnterSafeMode("test_trigger", nil)

    // Wait for price update
    time.Sleep(2 * time.Second)

    // Verify prices still being fetched
    prices := system.GetLatestPrices()
    assert.NotEmpty(t, prices)

    // Verify heartbeat still updating
    heartbeat := system.GetLatestHeartbeat()
    assert.WithinDuration(t, time.Now(), heartbeat.Timestamp, 15*time.Second)
}

func TestSafeModeIntegration_ResumeRequiresConfirmSafe(t *testing.T) {
    // Setup
    system := setupTestSystem(t)
    defer system.Shutdown()

    // Enter SAFE MODE
    system.EnterSafeMode("test_trigger", nil)

    // Try to resume without --confirm-safe
    err := system.Resume(false)
    require.Error(t, err)
    assert.Contains(t, err.Error(), "--confirm-safe flag required")

    // Verify still in SAFE MODE
    status := system.GetStatus()
    assert.Equal(t, "SAFE_MODE", status.State)

    // Resume with --confirm-safe
    err = system.Resume(true)
    require.NoError(t, err)

    // Verify transitioned to PAUSED
    status = system.GetStatus()
    assert.Equal(t, "PAUSED", status.State)
}

func TestSafeModeIntegration_DashboardBanner(t *testing.T) {
    // Setup
    system := setupTestSystem(t)
    defer system.Shutdown()

    // Enter SAFE MODE
    system.EnterSafeMode("api_failures", map[string]interface{}{
        "failure_rate": 0.25,
    })

    // Fetch dashboard
    resp := system.HTTPGet("/")
    require.Equal(t, 200, resp.StatusCode)

    body := resp.BodyString()
    assert.Contains(t, body, "SAFE MODE ACTIVE")
    assert.Contains(t, body, "api_failures")

    // Fetch status API
    statusResp := system.HTTPGet("/api/status")
    require.Equal(t, 200, statusResp.StatusCode)

    var status map[string]interface{}
    json.Unmarshal(statusResp.Body, &status)

    assert.Equal(t, "SAFE_MODE", status["state"])
    assert.Equal(t, "api_failures", status["safe_mode_reason"])
}
```

### SAFE MODE Troubleshooting Guide

**Common SAFE MODE Triggers:**

1. **crash_threshold**
   - **Cause:** Bot crashed 3 times within 10 minutes
   - **Resolution:**
     - Check logs for crash stack traces
     - Identify root cause (API errors, bugs, network issues)
     - Fix underlying issue
     - Resume with `botctl resume --confirm-safe`

2. **heartbeat_lost**
   - **Cause:** No heartbeat update for >60 seconds
   - **Resolution:**
     - Check if daemon is still running
     - Check database connectivity
     - Check system resources (CPU, memory, disk)
     - Restart daemon if needed
     - Resume with `botctl resume --confirm-safe`

3. **api_failures**
   - **Cause:** API failure rate >20% over last 100 calls
   - **Resolution:**
     - Check exchange API status
     - Check network connectivity
     - Check API credentials validity
     - Check rate limiting (may need to reduce request frequency)
     - Wait for API stability to improve
     - Resume with `botctl resume --confirm-safe`

4. **circuit_breaker**
   - **Cause:** Critical system error or safety limit exceeded
   - **Resolution:**
     - Review incident logs
     - Check trading limits configuration
     - Check wallet balances
     - Verify exchange connectivity
     - Resume with `botctl resume --confirm-safe`

**Exit SAFE MODE Procedure:**

```bash
# 1. Review incident logs
botctl logs --incident

# 2. Check system status
botctl status

# 3. Verify daemon is healthy
botctl health

# 4. Exit SAFE MODE (requires --confirm-safe flag)
botctl resume --confirm-safe

# 5. Bot is now in PAUSED state. Resume trading:
botctl resume

# 6. Verify bot is RUNNING
botctl status
```

**SAFE MODE Forensics:**

```sql
-- Query recent incidents
SELECT
    id,
    level,
    message,
    source,
    context,
    created_at
FROM incidents
WHERE created_at > NOW() - INTERVAL '24 hours'
ORDER BY created_at DESC;

-- Query SAFE MODE incidents specifically
SELECT
    id,
    message,
    context->>'state_snapshot' as state,
    created_at
FROM incidents
WHERE message LIKE '%SAFE MODE%'
ORDER BY created_at DESC;

-- Query system state history
SELECT
    state,
    last_heartbeat,
    created_at
FROM system_state_history
ORDER BY created_at DESC
LIMIT 100;
```

### Critical Go Patterns (Financial Safety)

**🚨 SAFE MODE GOLDEN RULES:**

1. **NEVER auto-exit SAFE MODE** → Always require manual `--confirm-safe`
2. **NEVER skip incident logging** → Every SAFE MODE entry MUST log incident
3. **NEVER allow trading in SAFE MODE** → Decision Engine AND Execution Service check
4. **ALWAYS continue monitoring** → Prices, balances, heartbeat continue
5. **ALWAYS two-step exit** → SAFE_MODE → PAUSED → RUNNING (never direct)
6. **ALWAYS sliding window** → Crash counter resets after 10 minutes
7. **ALWAYS capture context** → State snapshot + trigger details in incident log
8. **ALWAYS thread-safe** → Use mutex for SAFE MODE state reads/writes

**Error Handling:**

```go
// ✅ CORRECT - SAFE MODE check before trade
func (de *DecisionEngine) ApproveOpportunity(opp *Opportunity) error {
    if de.safeModeOrch.IsInSafeMode() {
        return fmt.Errorf("trading disabled: SAFE MODE active (reason: %s)",
            de.safeModeOrch.GetSafeModeReason())
    }
    // Continue...
}

// ❌ WRONG - No SAFE MODE check
func (de *DecisionEngine) ApproveOpportunity(opp *Opportunity) error {
    // Approves trade even in SAFE MODE - FINANCIAL LOSS RISK!
}
```

**Thread Safety:**

```go
// ✅ CORRECT - Mutex protected
func (smo *SafeModeOrchestrator) IsInSafeMode() bool {
    smo.mu.RLock()
    defer smo.mu.RUnlock()
    return smo.inSafeMode
}

// ❌ WRONG - Race condition
func (smo *SafeModeOrchestrator) IsInSafeMode() bool {
    return smo.inSafeMode // Data race!
}
```

### References

**Story Source:**
- Epic 2, Story 2.6: `_bmad-output/planning-artifacts/epics.md` lines 891-916

**Functional Requirements:**
- **FR32:** SAFE MODE auto après N crashes (N=3 en 10 minutes)
- **FR33:** SAFE MODE désactive trading, maintient monitoring
- **FR34:** Sortie manuelle via `botctl resume --confirm-safe`
- **FR35:** Pause auto si heartbeat >60s
- **FR36:** Principe "Pause > Action"

**Non-Functional Requirements:**
- **NFR-INT-2:** SAFE MODE si échecs API >20%
- **NFR-REL-2:** Auto-restart ≤30s, intervention humaine ≤24h

**Architecture Requirements:**
- **ARCH-19:** State machine for control flow
- **ARCH-5:** PostgreSQL for system state persistence
- **ARCH-6:** Type-safe DB access with sqlc

**Dependencies:**
- Story 2.1: CLI start/stop/pause/resume commands
- Story 2.4: Heartbeat & health monitoring (heartbeats table)
- Story 2.5: Auto-restart after crash (crash detection)
- Story 6.1: Incident logging (incidents table)

**Database Tables Required:**
- `system_state` (from Story 2.4)
- `heartbeats` (from Story 2.4)
- `incidents` (from Story 6.1)

**External Documentation:**
- [Go sync.RWMutex](https://pkg.go.dev/sync#RWMutex)
- [Context with Timeout](https://pkg.go.dev/context#WithTimeout)
- [State Machine Patterns in Go](https://www.calhoun.io/using-functional-options-instead-of-method-chaining-in-go/)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/control/safe_mode.go
- internal/control/safe_mode_test.go
- internal/control/crash_tracker.go
- internal/control/crash_tracker_test.go
- internal/control/heartbeat_monitor.go
- internal/control/heartbeat_monitor_test.go
- internal/control/api_failure_monitor.go
- internal/control/api_failure_monitor_test.go
- internal/audit/incident_logger.go
- internal/audit/incident_logger_test.go
- cmd/botctl/commands/resume.go (updated)
- internal/api/handlers.go (updated - resume endpoint)
- internal/decision/engine.go (updated - SAFE MODE check)
- internal/execution/service.go (updated - SAFE MODE check)
- web/static/index.html (updated - SAFE MODE banner)
- tests/integration/safe_mode_test.go
- migrations/003_create_incidents.up.sql (from Epic 6.1)
- migrations/003_create_incidents.down.sql (from Epic 6.1)
