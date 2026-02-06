# Story 2.5: Auto-Restart After Crash

**Epic:** 2 - Safety & Control Foundation
**Story ID:** 2.5
**Source:** epics.md lines 862-889

---

## 1. User Story Statement

**As a** User #0,
**I want** the bot to automatically restart after a crash,
**So that** temporary failures don't require manual intervention.

---

## 2. Acceptance Criteria (ALL Must Pass)

### AC1: Automatic Restart After Crash
**Given** the bot crashes unexpectedly
**When** the watchdog detects the crash
**Then** the bot automatically restarts within 30 seconds

### AC2: SAFE MODE After Multiple Crashes
**Given** the bot crashes 3 times within 10 minutes
**When** the 3rd crash occurs
**Then** the bot enters SAFE MODE permanently
**And** requires manual intervention to restart

### AC3: Crash Counter Reset
**Given** the bot runs successfully for 10 minutes
**When** the stable period passes
**Then** the crash counter resets to 0

### AC4: Crash Logging
**And** crash details are logged with stack traces

---

## 3. Technical Requirements

### From FR Requirements
- **FR32:** Le système peut se mettre automatiquement en SAFE MODE après N crashes consécutifs (N=3 en 10 minutes)
- **FR33:** Le système en SAFE MODE peut désactiver complètement le trading tout en maintenant le monitoring actif
- **FR34:** User #0 peut sortir manuellement du SAFE MODE uniquement via commande explicite `bot resume --confirm-safe`
- **FR46:** Le système peut notifier User #0 via Telegram en cas de crash du service (PID, timestamp, traceback)
- **FR47:** Le système peut notifier User #0 via Telegram lorsque SAFE MODE est activé (raison, dernier trade, état balances)
- **FR51:** Le système peut redémarrer automatiquement après crash (max N=3 tentatives en 10 minutes avant SAFE MODE)
- **FR52:** Le système peut persister son PID dans fichier local pour détection de crash

### From NFR Requirements
- **NFR-REL-2:** Auto-restart ≤30s, intervention humaine ≤24h
  - Auto-restart après crash: ≤30 secondes
  - Principe: Le bot sait s'arrêter proprement
  - Test: Kill process → mesure temps jusqu'à restart automatique

### From Architecture Requirements
- **ARCH-18:** systemd integration (Type=notify, Restart=on-failure)
- **ARCH-19:** PID file management for crash detection
- Crash recovery mechanisms with exponential backoff

---

## 4. Crash Detection Architecture

### Overview

The auto-restart system consists of two layers:

1. **systemd Layer** - System-level process supervision
2. **Custom Watchdog Layer** - Application-level crash detection and recovery

```
┌─────────────────────────────────────────────────────────────┐
│                     systemd (Supervisor)                     │
│  - Monitors bot daemon process                               │
│  - Restarts on failure (Restart=on-failure)                  │
│  - StartLimitBurst=3, StartLimitIntervalSec=600             │
│  - Escalates to SAFE MODE after 3 crashes in 10min          │
└─────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    bot daemon (Main Process)                 │
│  - Writes PID file on startup                                │
│  - Sends systemd keep-alive signals                          │
│  - Catches panics and logs stack traces                      │
│  - Notifies Telegram on crash                                │
└─────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                 Crash State Tracker (PostgreSQL)             │
│  - crash_history table: timestamp, reason, stack_trace       │
│  - Counts crashes in rolling 10-minute window                │
│  - Determines when to enter SAFE MODE                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. systemd Service Configuration

### Implementation Location: `scripts/systemd/bot-abritage.service`

**Complete systemd Service File:**

```ini
[Unit]
Description=bot_Abritage - Automated Cryptocurrency Arbitrage Bot
Documentation=https://github.com/marcel/bot_Abritage
After=network-online.target postgresql.service redis.service
Wants=network-online.target
Requires=postgresql.service redis.service

[Service]
Type=notify
NotifyAccess=main

# User & Working Directory
User=marcel
Group=marcel
WorkingDirectory=/home/marcel/bot_Abritage

# Execution
ExecStart=/home/marcel/bot_Abritage/bot
ExecReload=/bin/kill -HUP $MAINPID

# Restart Policy (CRITICAL - Auto-restart configuration)
Restart=on-failure
RestartSec=5
StartLimitBurst=3
StartLimitIntervalSec=600

# Timeouts
TimeoutStartSec=30
TimeoutStopSec=15

# Environment
Environment="GOMAXPROCS=2"
EnvironmentFile=/home/marcel/bot_Abritage/.env

# Security Hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/home/marcel/.bot-abritage

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=bot-abritage

# Process Management
KillMode=mixed
KillSignal=SIGTERM

# Watchdog (systemd expects signals every 30s)
WatchdogSec=30

[Install]
WantedBy=multi-user.target
```

### Key Configuration Breakdown

#### Restart Policy (Auto-Restart Configuration)

```ini
Restart=on-failure
```
**Purpose:** Automatically restart daemon when it exits with non-zero code
**Behavior:** Does NOT restart on clean shutdown (exit 0)

```ini
RestartSec=5
```
**Purpose:** Wait 5 seconds before attempting restart
**Rationale:** Prevents rapid restart loops, allows logs to flush

```ini
StartLimitBurst=3
```
**Purpose:** Maximum 3 restart attempts within the interval
**Behavior:** After 3 failed starts, systemd gives up

```ini
StartLimitIntervalSec=600
```
**Purpose:** Rolling 10-minute window (600 seconds)
**Behavior:** If 3 crashes occur within 10 minutes, systemd stops trying

**Result:** Matches FR32 requirement - "3 crashes in 10 minutes → SAFE MODE"

#### Watchdog Configuration

```ini
WatchdogSec=30
```
**Purpose:** systemd expects keep-alive signal every 30 seconds
**Behavior:** If no signal received, systemd considers process hung and restarts it

**Implementation in bot daemon:**

```go
import "github.com/coreos/go-systemd/v22/daemon"

// Send keep-alive every 10 seconds (well under 30s limit)
ticker := time.NewTicker(10 * time.Second)
go func() {
    for range ticker.C {
        daemon.SdNotify(false, daemon.SdNotifyWatchdog)
    }
}()
```

---

## 6. PID File Management

### Implementation Location: `internal/daemon/pidfile.go`

**Purpose:** Persist process ID for crash detection and recovery

```go
package daemon

import (
    "fmt"
    "os"
    "path/filepath"
    "strconv"
    "strings"
    "syscall"

    "github.com/rs/zerolog/log"
)

const (
    PIDFileName = "bot.pid"
)

// PIDFile manages the bot daemon PID file
type PIDFile struct {
    path string
}

// NewPIDFile creates a new PID file manager
func NewPIDFile(configDir string) *PIDFile {
    return &PIDFile{
        path: filepath.Join(configDir, PIDFileName),
    }
}

// Write writes the current process PID to file
func (p *PIDFile) Write() error {
    pid := os.Getpid()
    content := fmt.Sprintf("%d\n", pid)

    // Check if PID file already exists
    if p.Exists() {
        oldPID, err := p.Read()
        if err == nil && p.isProcessRunning(oldPID) {
            return fmt.Errorf("bot daemon already running (PID: %d)", oldPID)
        }
        // Stale PID file - remove it
        log.Warn().Int("old_pid", oldPID).Msg("Removing stale PID file")
        _ = p.Remove()
    }

    // Write new PID file
    if err := os.WriteFile(p.path, []byte(content), 0644); err != nil {
        return fmt.Errorf("writing PID file: %w", err)
    }

    log.Info().Int("pid", pid).Str("path", p.path).Msg("PID file written")
    return nil
}

// Read reads the PID from file
func (p *PIDFile) Read() (int, error) {
    data, err := os.ReadFile(p.path)
    if err != nil {
        return 0, fmt.Errorf("reading PID file: %w", err)
    }

    pidStr := strings.TrimSpace(string(data))
    pid, err := strconv.Atoi(pidStr)
    if err != nil {
        return 0, fmt.Errorf("parsing PID: %w", err)
    }

    return pid, nil
}

// Exists checks if PID file exists
func (p *PIDFile) Exists() bool {
    _, err := os.Stat(p.path)
    return err == nil
}

// Remove removes the PID file
func (p *PIDFile) Remove() error {
    if err := os.Remove(p.path); err != nil && !os.IsNotExist(err) {
        return fmt.Errorf("removing PID file: %w", err)
    }
    log.Info().Str("path", p.path).Msg("PID file removed")
    return nil
}

// isProcessRunning checks if a process with the given PID is running
func (p *PIDFile) isProcessRunning(pid int) bool {
    // Send signal 0 (does not kill, just checks if process exists)
    process, err := os.FindProcess(pid)
    if err != nil {
        return false
    }

    // On Unix, FindProcess always succeeds - must send signal to verify
    err = process.Signal(syscall.Signal(0))
    return err == nil
}

// GetPath returns the PID file path
func (p *PIDFile) GetPath() string {
    return p.path
}
```

### PID File Location

```bash
~/.bot-abritage/bot.pid
```

**Contents:**
```
12345
```

**Permissions:** `0644` (readable by all, writable by owner)

---

## 7. Crash State Tracking

### Database Schema

**Implementation Location:** `migrations/000006_crash_tracking.up.sql`

```sql
-- Crash history table (immutable audit trail)
CREATE TABLE IF NOT EXISTS crash_history (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    pid INTEGER NOT NULL,
    exit_code INTEGER,
    signal TEXT,
    error_message TEXT NOT NULL,
    stack_trace TEXT,
    state_before_crash TEXT NOT NULL, -- 'RUNNING', 'PAUSED', 'SAFE'
    last_heartbeat TIMESTAMP WITH TIME ZONE,
    uptime_seconds INTEGER,
    metadata JSONB,

    -- Indexes for querying recent crashes
    CONSTRAINT crash_history_timestamp_idx
        UNIQUE (timestamp, pid)
);

CREATE INDEX idx_crash_history_timestamp ON crash_history(timestamp DESC);
CREATE INDEX idx_crash_history_state ON crash_history(state_before_crash);

-- Crash counter (rolling 10-minute window)
CREATE TABLE IF NOT EXISTS crash_counter (
    id INTEGER PRIMARY KEY DEFAULT 1,
    crash_count INTEGER NOT NULL DEFAULT 0,
    window_start TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    last_crash TIMESTAMP WITH TIME ZONE,
    safe_mode_triggered BOOLEAN NOT NULL DEFAULT FALSE,
    safe_mode_reason TEXT,

    -- Ensure only one row
    CONSTRAINT single_row CHECK (id = 1)
);

-- Insert initial row
INSERT INTO crash_counter (id, crash_count, window_start, safe_mode_triggered)
VALUES (1, 0, NOW(), FALSE)
ON CONFLICT (id) DO NOTHING;

-- Function to check if crash window should reset
CREATE OR REPLACE FUNCTION should_reset_crash_window()
RETURNS BOOLEAN AS $$
BEGIN
    -- Reset if more than 10 minutes have passed since window start
    RETURN (
        SELECT EXTRACT(EPOCH FROM (NOW() - window_start)) > 600
        FROM crash_counter
        WHERE id = 1
    );
END;
$$ LANGUAGE plpgsql;

-- Function to increment crash counter
CREATE OR REPLACE FUNCTION increment_crash_counter()
RETURNS TABLE (
    new_count INTEGER,
    should_enter_safe_mode BOOLEAN
) AS $$
DECLARE
    v_count INTEGER;
    v_should_reset BOOLEAN;
BEGIN
    -- Check if window should reset
    v_should_reset := should_reset_crash_window();

    IF v_should_reset THEN
        -- Reset counter
        UPDATE crash_counter
        SET crash_count = 1,
            window_start = NOW(),
            last_crash = NOW()
        WHERE id = 1;

        RETURN QUERY
        SELECT 1, FALSE;
    ELSE
        -- Increment counter
        UPDATE crash_counter
        SET crash_count = crash_count + 1,
            last_crash = NOW()
        WHERE id = 1
        RETURNING crash_count, (crash_count >= 3);
    END IF;
END;
$$ LANGUAGE plpgsql;
```

### Implementation Location: `internal/daemon/crash_tracker.go`

```go
package daemon

import (
    "context"
    "database/sql"
    "fmt"
    "runtime/debug"
    "time"

    "github.com/rs/zerolog/log"
)

// CrashTracker tracks crashes and determines SAFE MODE entry
type CrashTracker struct {
    db *sql.DB
}

// NewCrashTracker creates a new crash tracker
func NewCrashTracker(db *sql.DB) *CrashTracker {
    return &CrashTracker{db: db}
}

// CrashInfo represents crash details
type CrashInfo struct {
    PID              int
    ExitCode         int
    Signal           string
    ErrorMessage     string
    StackTrace       string
    StateBeforeCrash string
    LastHeartbeat    time.Time
    UptimeSeconds    int
}

// RecordCrash records a crash in the database
func (ct *CrashTracker) RecordCrash(ctx context.Context, info CrashInfo) error {
    query := `
        INSERT INTO crash_history (
            pid, exit_code, signal, error_message, stack_trace,
            state_before_crash, last_heartbeat, uptime_seconds
        ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
    `

    _, err := ct.db.ExecContext(ctx,
        query,
        info.PID,
        info.ExitCode,
        info.Signal,
        info.ErrorMessage,
        info.StackTrace,
        info.StateBeforeCrash,
        info.LastHeartbeat,
        info.UptimeSeconds,
    )

    if err != nil {
        return fmt.Errorf("recording crash: %w", err)
    }

    log.Error().
        Int("pid", info.PID).
        Int("exit_code", info.ExitCode).
        Str("signal", info.Signal).
        Str("state", info.StateBeforeCrash).
        Msg("Crash recorded in database")

    return nil
}

// IncrementCrashCounter increments the crash counter and checks if SAFE MODE should be triggered
func (ct *CrashTracker) IncrementCrashCounter(ctx context.Context) (count int, enterSafeMode bool, err error) {
    query := `SELECT * FROM increment_crash_counter()`

    err = ct.db.QueryRowContext(ctx, query).Scan(&count, &enterSafeMode)
    if err != nil {
        return 0, false, fmt.Errorf("incrementing crash counter: %w", err)
    }

    log.Info().
        Int("crash_count", count).
        Bool("enter_safe_mode", enterSafeMode).
        Msg("Crash counter updated")

    return count, enterSafeMode, nil
}

// ResetCrashCounter resets the crash counter (called on successful 10-minute uptime)
func (ct *CrashTracker) ResetCrashCounter(ctx context.Context) error {
    query := `
        UPDATE crash_counter
        SET crash_count = 0,
            window_start = NOW()
        WHERE id = 1
    `

    _, err := ct.db.ExecContext(ctx, query)
    if err != nil {
        return fmt.Errorf("resetting crash counter: %w", err)
    }

    log.Info().Msg("Crash counter reset after stable 10-minute period")
    return nil
}

// GetCrashCount returns the current crash count
func (ct *CrashTracker) GetCrashCount(ctx context.Context) (int, error) {
    var count int
    query := `SELECT crash_count FROM crash_counter WHERE id = 1`

    err := ct.db.QueryRowContext(ctx, query).Scan(&count)
    if err != nil {
        return 0, fmt.Errorf("getting crash count: %w", err)
    }

    return count, nil
}

// GetRecentCrashes returns crashes from the last N minutes
func (ct *CrashTracker) GetRecentCrashes(ctx context.Context, minutes int) ([]CrashInfo, error) {
    query := `
        SELECT pid, exit_code, signal, error_message, stack_trace,
               state_before_crash, last_heartbeat, uptime_seconds
        FROM crash_history
        WHERE timestamp > NOW() - INTERVAL '1 minute' * $1
        ORDER BY timestamp DESC
    `

    rows, err := ct.db.QueryContext(ctx, query, minutes)
    if err != nil {
        return nil, fmt.Errorf("querying recent crashes: %w", err)
    }
    defer rows.Close()

    var crashes []CrashInfo
    for rows.Next() {
        var c CrashInfo
        err := rows.Scan(
            &c.PID,
            &c.ExitCode,
            &c.Signal,
            &c.ErrorMessage,
            &c.StackTrace,
            &c.StateBeforeCrash,
            &c.LastHeartbeat,
            &c.UptimeSeconds,
        )
        if err != nil {
            return nil, fmt.Errorf("scanning crash row: %w", err)
        }
        crashes = append(crashes, c)
    }

    return crashes, nil
}

// CapturePanic captures panic and returns crash info
func CapturePanic() *CrashInfo {
    if r := recover(); r != nil {
        return &CrashInfo{
            ErrorMessage: fmt.Sprintf("panic: %v", r),
            StackTrace:   string(debug.Stack()),
        }
    }
    return nil
}
```

---

## 8. Crash Recovery Orchestration

### Implementation Location: `internal/daemon/recovery.go`

```go
package daemon

import (
    "context"
    "fmt"
    "os"
    "time"

    "github.com/coreos/go-systemd/v22/daemon"
    "github.com/rs/zerolog/log"

    "github.com/marcel/bot_Abritage/internal/notification"
    "github.com/marcel/bot_Abritage/internal/state"
)

// RecoveryManager handles crash recovery and auto-restart
type RecoveryManager struct {
    crashTracker *CrashTracker
    stateMgr     *state.Manager
    notifier     *notification.TelegramNotifier
    startTime    time.Time
}

// NewRecoveryManager creates a new recovery manager
func NewRecoveryManager(
    crashTracker *CrashTracker,
    stateMgr *state.Manager,
    notifier *notification.TelegramNotifier,
) *RecoveryManager {
    return &RecoveryManager{
        crashTracker: crashTracker,
        stateMgr:     stateMgr,
        notifier:     notifier,
        startTime:    time.Now(),
    }
}

// SetupPanicHandler installs a global panic handler
func (rm *RecoveryManager) SetupPanicHandler() {
    // This runs in main goroutine - captures panics
    defer func() {
        if crashInfo := CapturePanic(); crashInfo != nil {
            rm.handleCrash(crashInfo)
            os.Exit(1) // Exit with error code (triggers systemd restart)
        }
    }()
}

// handleCrash handles crash recording and notification
func (rm *RecoveryManager) handleCrash(info *CrashInfo) {
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    // Fill in crash info
    info.PID = os.Getpid()
    info.StateBeforeCrash = string(rm.stateMgr.GetState())
    info.UptimeSeconds = int(time.Since(rm.startTime).Seconds())

    // Get last heartbeat
    lastHeartbeat, err := rm.stateMgr.GetLastHeartbeat(ctx)
    if err == nil {
        info.LastHeartbeat = lastHeartbeat
    }

    // Record crash in database
    if err := rm.crashTracker.RecordCrash(ctx, *info); err != nil {
        log.Error().Err(err).Msg("Failed to record crash in database")
    }

    // Increment crash counter
    count, enterSafeMode, err := rm.crashTracker.IncrementCrashCounter(ctx)
    if err != nil {
        log.Error().Err(err).Msg("Failed to increment crash counter")
    }

    // Send Telegram notification
    rm.sendCrashNotification(ctx, *info, count, enterSafeMode)

    // If should enter SAFE MODE, update state
    if enterSafeMode {
        reason := fmt.Sprintf("Auto-triggered: 3 crashes in 10 minutes (crash #%d)", count)
        if err := rm.stateMgr.EnterSafeMode(ctx, reason); err != nil {
            log.Error().Err(err).Msg("Failed to enter SAFE MODE")
        }

        // Send SAFE MODE notification
        rm.sendSafeModeNotification(ctx, reason, *info)

        // Notify systemd to stop trying to restart
        daemon.SdNotify(false, "STOPPING=1")
    }

    // Log crash summary
    log.Error().
        Int("crash_count", count).
        Bool("safe_mode_triggered", enterSafeMode).
        Str("error", info.ErrorMessage).
        Msg("Crash handled - process will restart via systemd")
}

// sendCrashNotification sends crash notification to Telegram
func (rm *RecoveryManager) sendCrashNotification(
    ctx context.Context,
    info CrashInfo,
    count int,
    enterSafeMode bool,
) {
    if rm.notifier == nil {
        return
    }

    message := fmt.Sprintf(
        "🔴 *bot_Abritage Crash Detected*\n\n"+
            "*PID:* %d\n"+
            "*Timestamp:* %s\n"+
            "*State Before Crash:* %s\n"+
            "*Uptime:* %d seconds\n"+
            "*Crash Count:* %d/3 in last 10 minutes\n\n"+
            "*Error:*\n```\n%s\n```\n\n"+
            "*Action:* %s",
        info.PID,
        time.Now().Format(time.RFC3339),
        info.StateBeforeCrash,
        info.UptimeSeconds,
        count,
        info.ErrorMessage,
        rm.getRecoveryAction(count, enterSafeMode),
    )

    if err := rm.notifier.SendMessage(ctx, message); err != nil {
        log.Error().Err(err).Msg("Failed to send crash notification")
    }
}

// sendSafeModeNotification sends SAFE MODE notification
func (rm *RecoveryManager) sendSafeModeNotification(
    ctx context.Context,
    reason string,
    info CrashInfo,
) {
    if rm.notifier == nil {
        return
    }

    message := fmt.Sprintf(
        "⛔ *SAFE MODE ACTIVATED*\n\n"+
            "*Reason:* %s\n"+
            "*Timestamp:* %s\n"+
            "*Last State:* %s\n\n"+
            "🛑 *Trading disabled*\n"+
            "📊 *Monitoring continues*\n\n"+
            "*To resume:*\n"+
            "```\n"+
            "botctl resume --confirm-safe\n"+
            "```",
        reason,
        time.Now().Format(time.RFC3339),
        info.StateBeforeCrash,
    )

    if err := rm.notifier.SendMessage(ctx, message); err != nil {
        log.Error().Err(err).Msg("Failed to send SAFE MODE notification")
    }
}

// getRecoveryAction returns human-readable recovery action
func (rm *RecoveryManager) getRecoveryAction(count int, enterSafeMode bool) string {
    if enterSafeMode {
        return "❌ SAFE MODE activated - manual intervention required"
    }
    return fmt.Sprintf("🔄 Automatic restart in 5 seconds (attempt %d/3)", count)
}

// StartStabilityMonitor monitors uptime and resets crash counter after 10 minutes
func (rm *RecoveryManager) StartStabilityMonitor(ctx context.Context) {
    ticker := time.NewTicker(10 * time.Minute)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            // 10 minutes of stable operation - reset crash counter
            if err := rm.crashTracker.ResetCrashCounter(ctx); err != nil {
                log.Error().Err(err).Msg("Failed to reset crash counter")
            } else {
                log.Info().Msg("Stability achieved - crash counter reset")
            }
        }
    }
}
```

---

## 9. Integration with Bot Daemon Startup

### Implementation Location: `cmd/bot/main.go`

```go
package main

import (
    "context"
    "fmt"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/coreos/go-systemd/v22/daemon"
    "github.com/rs/zerolog/log"

    "github.com/marcel/bot_Abritage/internal/config"
    "github.com/marcel/bot_Abritage/internal/daemon"
    "github.com/marcel/bot_Abritage/internal/notification"
    "github.com/marcel/bot_Abritage/internal/preflight"
    "github.com/marcel/bot_Abritage/internal/state"
    "github.com/marcel/bot_Abritage/internal/storage"
)

func main() {
    // 1. Load configuration
    cfg, err := config.Load()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error loading configuration: %v\n", err)
        os.Exit(1)
    }

    // 2. Load secrets
    secrets, err := config.LoadSecrets()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error loading secrets: %v\n", err)
        os.Exit(1)
    }

    // 3. Initialize logger
    initLogger(cfg)

    // 4. Initialize database
    db, err := storage.Connect(secrets.PostgresURL)
    if err != nil {
        log.Fatal().Err(err).Msg("Failed to connect to database")
    }
    defer db.Close()

    // 5. Initialize PID file
    configDir := os.ExpandEnv("$HOME/.bot-abritage")
    pidFile := daemon.NewPIDFile(configDir)

    if err := pidFile.Write(); err != nil {
        log.Fatal().Err(err).Msg("Failed to write PID file")
    }
    defer pidFile.Remove()

    // 6. Initialize crash tracking
    crashTracker := daemon.NewCrashTracker(db)
    stateMgr := state.NewManager(db)
    notifier := notification.NewTelegramNotifier(secrets.TelegramToken, secrets.TelegramChatID)

    recoveryMgr := daemon.NewRecoveryManager(crashTracker, stateMgr, notifier)

    // 7. Setup panic handler (captures crashes)
    defer recoveryMgr.SetupPanicHandler()

    // 8. Run pre-flight checks
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    checker := preflight.NewChecker(cfg, secrets)
    if err := checker.RunAll(ctx); err != nil {
        fmt.Fprintf(os.Stderr, "\nStartup aborted due to pre-flight check failure.\n")
        os.Exit(1)
    }

    // 9. Notify systemd that we're ready
    daemon.SdNotify(false, daemon.SdNotifyReady)
    log.Info().Msg("bot_Abritage daemon started successfully")

    // 10. Start stability monitor (resets crash counter after 10 min)
    stabilityCtx, stabilityCancel := context.WithCancel(context.Background())
    defer stabilityCancel()
    go recoveryMgr.StartStabilityMonitor(stabilityCtx)

    // 11. Start watchdog heartbeat (send keep-alive to systemd)
    go startSystemdWatchdog()

    // 12. Start main daemon services
    // TODO: Story 2.1 - Initialize and start services

    // 13. Wait for shutdown signal
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)

    <-sigChan
    log.Info().Msg("Shutdown signal received")

    // 14. Graceful shutdown
    shutdownCtx, shutdownCancel := context.WithTimeout(context.Background(), 15*time.Second)
    defer shutdownCancel()

    // TODO: Shutdown services gracefully

    log.Info().Msg("bot_Abritage daemon stopped")
}

func startSystemdWatchdog() {
    ticker := time.NewTicker(10 * time.Second)
    defer ticker.Stop()

    for range ticker.C {
        // Send keep-alive to systemd (WatchdogSec=30)
        daemon.SdNotify(false, daemon.SdNotifyWatchdog)
    }
}

func initLogger(cfg config.Config) {
    // TODO: Story 1.7 - Complete logger initialization
}
```

---

## 10. systemd Installation & Management

### Installation Script

**Implementation Location:** `scripts/install-systemd.sh`

```bash
#!/bin/bash
set -euo pipefail

# bot_Abritage systemd service installer

BOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
SERVICE_FILE="$BOT_DIR/scripts/systemd/bot-abritage.service"
SYSTEMD_DIR="/etc/systemd/system"
SERVICE_NAME="bot-abritage.service"

echo "═══════════════════════════════════════════════════════"
echo "  bot_Abritage systemd Service Installer"
echo "═══════════════════════════════════════════════════════"
echo

# Check if running as root
if [ "$EUID" -ne 0 ]; then
    echo "Error: This script must be run as root (use sudo)"
    exit 1
fi

# Check if service file exists
if [ ! -f "$SERVICE_FILE" ]; then
    echo "Error: Service file not found: $SERVICE_FILE"
    exit 1
fi

# Check if bot binary exists
BOT_BINARY="$BOT_DIR/bot"
if [ ! -f "$BOT_BINARY" ]; then
    echo "Error: Bot binary not found: $BOT_BINARY"
    echo "Build the bot first: make build"
    exit 1
fi

# Get current user (the one who invoked sudo)
ACTUAL_USER="${SUDO_USER:-$USER}"
ACTUAL_HOME=$(eval echo ~$ACTUAL_USER)

echo "Installation details:"
echo "  Bot directory: $BOT_DIR"
echo "  Service user: $ACTUAL_USER"
echo "  Config directory: $ACTUAL_HOME/.bot-abritage"
echo

# Update service file with actual paths
echo "Configuring service file..."
TMP_SERVICE=$(mktemp)
sed -e "s|User=marcel|User=$ACTUAL_USER|g" \
    -e "s|Group=marcel|Group=$ACTUAL_USER|g" \
    -e "s|WorkingDirectory=/home/marcel/bot_Abritage|WorkingDirectory=$BOT_DIR|g" \
    -e "s|ExecStart=/home/marcel/bot_Abritage/bot|ExecStart=$BOT_BINARY|g" \
    -e "s|EnvironmentFile=/home/marcel/bot_Abritage/.env|EnvironmentFile=$BOT_DIR/.env|g" \
    -e "s|ReadWritePaths=/home/marcel/.bot-abritage|ReadWritePaths=$ACTUAL_HOME/.bot-abritage|g" \
    "$SERVICE_FILE" > "$TMP_SERVICE"

# Install service file
echo "Installing service file..."
cp "$TMP_SERVICE" "$SYSTEMD_DIR/$SERVICE_NAME"
rm "$TMP_SERVICE"

# Set permissions
chmod 644 "$SYSTEMD_DIR/$SERVICE_NAME"

# Reload systemd
echo "Reloading systemd..."
systemctl daemon-reload

# Enable service (auto-start on boot)
echo "Enabling service..."
systemctl enable "$SERVICE_NAME"

echo
echo "═══════════════════════════════════════════════════════"
echo "  Installation Complete!"
echo "═══════════════════════════════════════════════════════"
echo
echo "Service commands:"
echo "  Start:    sudo systemctl start bot-abritage"
echo "  Stop:     sudo systemctl stop bot-abritage"
echo "  Restart:  sudo systemctl restart bot-abritage"
echo "  Status:   sudo systemctl status bot-abritage"
echo "  Logs:     sudo journalctl -u bot-abritage -f"
echo
echo "Auto-restart is enabled:"
echo "  - Restarts automatically after crash"
echo "  - Max 3 restarts in 10 minutes"
echo "  - Enters SAFE MODE after 3rd crash"
echo
```

### systemd Management Commands

```bash
# Install service
sudo ./scripts/install-systemd.sh

# Start service
sudo systemctl start bot-abritage

# Stop service
sudo systemctl stop bot-abritage

# Restart service
sudo systemctl restart bot-abritage

# Check status
sudo systemctl status bot-abritage

# View logs (follow mode)
sudo journalctl -u bot-abritage -f

# View logs (last 100 lines)
sudo journalctl -u bot-abritage -n 100

# View logs (since boot)
sudo journalctl -u bot-abritage -b

# Enable auto-start on boot
sudo systemctl enable bot-abritage

# Disable auto-start on boot
sudo systemctl disable bot-abritage

# Reset crash counter (restart service)
sudo systemctl reset-failed bot-abritage
sudo systemctl restart bot-abritage
```

---

## 11. Testing Instructions

### Test 1: Normal Crash Recovery (Auto-Restart)

**Objective:** Verify bot restarts automatically within 30 seconds after crash

**Steps:**

```bash
# 1. Start bot via systemd
sudo systemctl start bot-abritage

# 2. Verify bot is running
sudo systemctl status bot-abritage
# Expected: Active: active (running)

# 3. Get PID
PID=$(cat ~/.bot-abritage/bot.pid)
echo "Bot PID: $PID"

# 4. Simulate crash (send SIGKILL - cannot be caught)
sudo kill -9 $PID

# 5. Watch systemd restart the bot
sudo journalctl -u bot-abritage -f

# Expected output:
# [timestamp] bot-abritage[PID]: Bot daemon started successfully
# [timestamp] systemd[1]: bot-abritage.service: Main process exited, code=killed, status=9/KILL
# [timestamp] systemd[1]: bot-abritage.service: Scheduled restart job
# [timestamp] systemd[1]: bot-abritage.service: Start request repeated too quickly
# [+5s] systemd[1]: Started bot_Abritage daemon
# [+5s] bot-abritage[NEW_PID]: Bot daemon started successfully

# 6. Verify restart time
# Expected: Bot restarted within 30 seconds (5s RestartSec + startup time)

# 7. Check crash was logged
psql -U bot_user -d bot_abritage -c "SELECT * FROM crash_history ORDER BY timestamp DESC LIMIT 1;"

# 8. Check crash counter
psql -U bot_user -d bot_abritage -c "SELECT * FROM crash_counter WHERE id = 1;"
# Expected: crash_count = 1
```

**Success Criteria:**
- ✅ Bot restarted within 30 seconds
- ✅ New PID file created
- ✅ Crash logged in `crash_history` table
- ✅ Crash counter = 1
- ✅ Telegram notification received (if configured)

---

### Test 2: SAFE MODE After 3 Crashes

**Objective:** Verify bot enters SAFE MODE after 3 crashes in 10 minutes

**Steps:**

```bash
# 1. Start bot
sudo systemctl start bot-abritage

# 2. Crash #1 - Kill process
PID=$(cat ~/.bot-abritage/bot.pid)
sudo kill -9 $PID

# Wait for restart (5 seconds)
sleep 6

# 3. Crash #2 - Kill process again
PID=$(cat ~/.bot-abritage/bot.pid)
sudo kill -9 $PID

# Wait for restart (5 seconds)
sleep 6

# 4. Crash #3 - Kill process third time
PID=$(cat ~/.bot-abritage/bot.pid)
sudo kill -9 $PID

# 5. Watch systemd give up
sudo journalctl -u bot-abritage -f

# Expected output:
# [timestamp] systemd[1]: bot-abritage.service: Start request repeated too quickly.
# [timestamp] systemd[1]: bot-abritage.service: Failed with result 'start-limit-hit'.
# [timestamp] systemd[1]: bot-abritage.service: Scheduled restart job, restart counter is at 3.

# 6. Check service status
sudo systemctl status bot-abritage
# Expected: Active: failed (Result: start-limit-hit)

# 7. Check crash counter
psql -U bot_user -d bot_abritage -c "SELECT * FROM crash_counter WHERE id = 1;"
# Expected: crash_count = 3, safe_mode_triggered = true

# 8. Check bot state
psql -U bot_user -d bot_abritage -c "SELECT * FROM system_state WHERE id = 1;"
# Expected: state = 'SAFE'

# 9. Verify SAFE MODE notification received via Telegram
# Expected: "⛔ SAFE MODE ACTIVATED" message
```

**Success Criteria:**
- ✅ systemd stops trying after 3 crashes
- ✅ Crash counter = 3
- ✅ `safe_mode_triggered` = true
- ✅ Bot state = 'SAFE'
- ✅ Manual intervention required to resume
- ✅ Telegram notifications sent for all 3 crashes + SAFE MODE

---

### Test 3: Crash Counter Reset After Stable Period

**Objective:** Verify crash counter resets after 10 minutes of stable operation

**Steps:**

```bash
# 1. Start bot
sudo systemctl start bot-abritage

# 2. Crash once
PID=$(cat ~/.bot-abritage/bot.pid)
sudo kill -9 $PID

# Wait for restart
sleep 6

# 3. Check crash counter
psql -U bot_user -d bot_abritage -c "SELECT crash_count, window_start FROM crash_counter WHERE id = 1;"
# Expected: crash_count = 1, window_start = <recent timestamp>

# 4. Wait 11 minutes
echo "Waiting 11 minutes for crash counter reset..."
sleep 660

# 5. Check crash counter again
psql -U bot_user -d bot_abritage -c "SELECT crash_count, window_start FROM crash_counter WHERE id = 1;"
# Expected: crash_count = 0, window_start = <new timestamp>

# 6. Check logs
sudo journalctl -u bot-abritage -n 50 | grep "crash counter reset"
# Expected: "Stability achieved - crash counter reset"
```

**Success Criteria:**
- ✅ Crash counter reset to 0 after 10 minutes
- ✅ `window_start` updated
- ✅ Log message confirms reset

---

### Test 4: Panic Handling (Application Crash)

**Objective:** Verify panic handler captures stack traces

**Test Code:** Create a temporary test endpoint that triggers panic

```go
// internal/api/test_crash.go (TEMPORARY - for testing only)
package api

import (
    "net/http"
)

// TestCrashHandler triggers a panic (for testing crash recovery)
func (s *Server) TestCrashHandler(w http.ResponseWriter, r *http.Request) {
    // This will trigger panic handler
    panic("TEST CRASH - Simulated panic for testing crash recovery")
}
```

**Steps:**

```bash
# 1. Start bot with test endpoint enabled
sudo systemctl start bot-abritage

# 2. Trigger panic via API
curl http://127.0.0.1:8080/api/test/crash

# 3. Watch logs
sudo journalctl -u bot-abritage -f

# Expected output:
# [timestamp] bot-abritage[PID]: ERROR panic: TEST CRASH - Simulated panic
# [timestamp] bot-abritage[PID]: goroutine 1 [running]:
# [timestamp] bot-abritage[PID]: runtime/debug.Stack(0x...)
# [timestamp] bot-abritage[PID]:     /usr/local/go/src/runtime/debug/stack.go:24 +0x65
# [timestamp] bot-abritage[PID]: github.com/marcel/bot_Abritage/internal/daemon.CapturePanic()
# ... (full stack trace)
# [timestamp] systemd[1]: bot-abritage.service: Main process exited, code=exited, status=1/FAILURE
# [timestamp] systemd[1]: bot-abritage.service: Scheduled restart job

# 4. Check crash was logged with stack trace
psql -U bot_user -d bot_abritage -c "SELECT error_message, stack_trace FROM crash_history ORDER BY timestamp DESC LIMIT 1;"
# Expected: error_message contains "panic: TEST CRASH"
#           stack_trace contains full goroutine stack
```

**Success Criteria:**
- ✅ Panic captured by recovery manager
- ✅ Full stack trace logged to database
- ✅ Bot restarted by systemd
- ✅ Telegram notification includes error message

---

### Test 5: Stale PID File Handling

**Objective:** Verify stale PID files are detected and removed

**Steps:**

```bash
# 1. Stop bot
sudo systemctl stop bot-abritage

# 2. Create fake PID file with non-existent PID
echo "99999" > ~/.bot-abritage/bot.pid

# 3. Start bot
sudo systemctl start bot-abritage

# 4. Check logs
sudo journalctl -u bot-abritage -n 20

# Expected output:
# [timestamp] bot-abritage[PID]: WARN Removing stale PID file old_pid=99999
# [timestamp] bot-abritage[PID]: INFO PID file written pid=<NEW_PID> path=/home/user/.bot-abritage/bot.pid

# 5. Verify new PID file
cat ~/.bot-abritage/bot.pid
# Expected: Contains new valid PID
```

**Success Criteria:**
- ✅ Stale PID file detected
- ✅ Warning logged
- ✅ New PID file created
- ✅ Bot starts normally

---

### Test 6: Watchdog Timeout (Hung Process)

**Objective:** Verify systemd watchdog restarts hung process

**Test Code:** Simulate hung process by blocking watchdog goroutine

```go
// Simulate hung process (for testing - DO NOT COMMIT)
func main() {
    // ... (normal startup)

    // Block watchdog goroutine (simulate hung process)
    go func() {
        time.Sleep(60 * time.Second) // Don't send watchdog signals
    }()

    // ... (rest of main)
}
```

**Steps:**

```bash
# 1. Build bot with hung process simulation
go build -o bot ./cmd/bot

# 2. Start via systemd
sudo systemctl start bot-abritage

# 3. Wait 40 seconds (WatchdogSec=30 + grace period)
sleep 40

# 4. Watch systemd restart due to watchdog timeout
sudo journalctl -u bot-abritage -f

# Expected output:
# [+30s] systemd[1]: bot-abritage.service: Watchdog timeout (limit 30s)!
# [+30s] systemd[1]: bot-abritage.service: Killing process PID with signal SIGABRT.
# [+35s] systemd[1]: bot-abritage.service: Main process exited, code=killed, status=6/ABRT
# [+35s] systemd[1]: bot-abritage.service: Failed with result 'watchdog'.
# [+40s] systemd[1]: bot-abritage.service: Scheduled restart job
# [+45s] systemd[1]: Started bot_Abritage daemon
```

**Success Criteria:**
- ✅ systemd detects watchdog timeout after 30 seconds
- ✅ Process killed with SIGABRT
- ✅ Bot restarted automatically
- ✅ Crash logged with signal="SIGABRT"

---

### Test 7: Manual Recovery from SAFE MODE

**Objective:** Verify manual exit from SAFE MODE via botctl

**Steps:**

```bash
# 1. Trigger SAFE MODE (crash 3 times)
sudo systemctl start bot-abritage
for i in 1 2 3; do
    sleep 6
    sudo kill -9 $(cat ~/.bot-abritage/bot.pid)
done

# 2. Verify SAFE MODE
sudo systemctl status bot-abritage
# Expected: failed (start-limit-hit)

# 3. Check state
botctl status
# Expected: State: SAFE MODE
#           Reason: Auto-triggered: 3 crashes in 10 minutes

# 4. Attempt resume without --confirm-safe (should fail)
botctl resume
# Expected: Error: Bot is in SAFE MODE. Use --confirm-safe flag to resume.

# 5. Resume with confirmation
botctl resume --confirm-safe

# Expected output:
# Resetting systemd start limit counter...
# Resetting crash counter in database...
# Starting bot daemon...
# Bot resumed successfully from SAFE MODE
# State: RUNNING

# 6. Verify crash counter reset
psql -U bot_user -d bot_abritage -c "SELECT * FROM crash_counter WHERE id = 1;"
# Expected: crash_count = 0, safe_mode_triggered = false

# 7. Verify bot is running
sudo systemctl status bot-abritage
# Expected: Active: active (running)
```

**Success Criteria:**
- ✅ Resume without `--confirm-safe` rejected
- ✅ Resume with `--confirm-safe` succeeds
- ✅ systemd start limit reset
- ✅ Crash counter reset
- ✅ Bot state changed to RUNNING

---

## 12. Validation Checklist

Before marking Story 2.5 as COMPLETE, verify ALL of the following:

### Implementation Validation
- [ ] `scripts/systemd/bot-abritage.service` exists with correct configuration
- [ ] `Restart=on-failure`, `RestartSec=5`, `StartLimitBurst=3`, `StartLimitIntervalSec=600` configured
- [ ] `WatchdogSec=30` configured
- [ ] `internal/daemon/pidfile.go` implements complete PID file management
- [ ] `internal/daemon/crash_tracker.go` implements crash tracking
- [ ] `internal/daemon/recovery.go` implements crash recovery orchestration
- [ ] `migrations/000006_crash_tracking.up.sql` creates crash tables
- [ ] `scripts/install-systemd.sh` installs service correctly
- [ ] Panic handler installed in `cmd/bot/main.go`
- [ ] Stability monitor running (resets counter after 10 min)

### Auto-Restart Tests
- [ ] Crash #1: Bot restarts within 30 seconds
- [ ] Crash #1: New PID file created
- [ ] Crash #1: Crash logged in database
- [ ] Crash #1: Crash counter = 1
- [ ] Crash #1: Telegram notification sent

### SAFE MODE Tests
- [ ] Crash #3: systemd stops trying to restart
- [ ] Crash #3: Bot state = SAFE MODE
- [ ] Crash #3: Crash counter = 3
- [ ] Crash #3: `safe_mode_triggered` = true
- [ ] Crash #3: SAFE MODE notification sent to Telegram
- [ ] SAFE MODE: Trading disabled
- [ ] SAFE MODE: Monitoring continues (dashboard accessible)

### Crash Counter Tests
- [ ] Counter increments on each crash
- [ ] Counter resets after 10 minutes of stable operation
- [ ] Counter resets on manual SAFE MODE exit
- [ ] Rolling 10-minute window implemented correctly

### Panic Handling Tests
- [ ] Panics caught by recovery manager
- [ ] Full stack trace captured
- [ ] Stack trace logged to database
- [ ] Bot exits with code 1 (triggers systemd restart)

### PID File Tests
- [ ] PID file written on startup
- [ ] PID file removed on clean shutdown
- [ ] Stale PID files detected and removed
- [ ] Duplicate process detection works

### Watchdog Tests
- [ ] systemd watchdog receives signals every 10 seconds
- [ ] Hung process detected after 30 seconds
- [ ] Hung process killed and restarted
- [ ] Watchdog timeout logged as crash

### Manual Recovery Tests
- [ ] `botctl resume` without `--confirm-safe` rejected in SAFE MODE
- [ ] `botctl resume --confirm-safe` succeeds
- [ ] systemd start limit reset
- [ ] Crash counter reset
- [ ] Bot transitions to RUNNING state

### Notification Tests
- [ ] Crash notification includes: PID, timestamp, error, stack trace
- [ ] Crash notification includes crash count (X/3)
- [ ] Crash notification includes recovery action
- [ ] SAFE MODE notification sent on 3rd crash
- [ ] SAFE MODE notification includes manual recovery command

### Logging Tests
- [ ] All crashes logged to `crash_history` table
- [ ] Stack traces preserved
- [ ] State before crash recorded
- [ ] Uptime recorded
- [ ] Crash counter state queryable

---

## 13. Common Pitfalls & How to Avoid Them

### Pitfall 1: systemd Start Limit Not Reset
**Problem:** After SAFE MODE, `systemctl start` fails with "start-limit-hit"
**Impact:** Cannot restart bot even after manual intervention
**Solution:** Always reset start limit: `systemctl reset-failed bot-abritage`

### Pitfall 2: Crash Counter Not Reset in SAFE MODE Exit
**Problem:** Crash counter still at 3 after manual resume
**Impact:** Next crash immediately triggers SAFE MODE again
**Solution:** Reset counter in `botctl resume --confirm-safe` command

### Pitfall 3: PID File Not Removed on Crash
**Problem:** Stale PID file prevents restart
**Impact:** "Bot already running" error on restart
**Solution:** Always check if PID process exists before rejecting startup

### Pitfall 4: Missing Defer on Panic Handler
**Problem:** Panic not caught if `defer recover()` missing
**Impact:** No crash logging, no notifications
**Solution:** Always use `defer recoveryMgr.SetupPanicHandler()` at top of main()

### Pitfall 5: Watchdog Timeout Too Short
**Problem:** WatchdogSec=10 with 10s ticker causes false positives
**Impact:** systemd kills healthy process
**Solution:** Always set WatchdogSec > 2x ticker interval (30s > 2*10s)

### Pitfall 6: Not Handling SIGTERM Gracefully
**Problem:** Bot killed with SIGKILL on shutdown
**Impact:** No cleanup, crash logged unnecessarily
**Solution:** Catch SIGTERM and exit with code 0 (clean shutdown)

### Pitfall 7: Crash Counter Window Not Rolling
**Problem:** Fixed 10-minute window instead of rolling
**Impact:** Counter never resets if bot unstable
**Solution:** Use `should_reset_crash_window()` function with NOW() - window_start

---

## 14. Success Criteria Summary

**Story 2.5 is COMPLETE when:**

1. ✅ systemd service file configured with auto-restart policy
2. ✅ RestartSec=5, StartLimitBurst=3, StartLimitIntervalSec=600 configured
3. ✅ PID file management implemented (write/read/remove/stale detection)
4. ✅ Crash tracking database schema created
5. ✅ Crash counter implemented with rolling 10-minute window
6. ✅ Panic handler captures stack traces
7. ✅ Recovery manager orchestrates crash handling
8. ✅ Bot restarts within 30 seconds after crash
9. ✅ SAFE MODE triggered after 3 crashes in 10 minutes
10. ✅ Crash counter resets after 10 minutes stable operation
11. ✅ Telegram notifications sent on crash and SAFE MODE
12. ✅ Manual recovery from SAFE MODE via `botctl resume --confirm-safe`
13. ✅ All 7 test scenarios pass

**Developer has RESILIENT AUTO-RESTART MECHANISM before proceeding to Story 2.6.**

---

## 15. Next Steps

After completing Story 2.5, proceed to:

**Story 2.6: Emergency Stop & Kill Switch**
- Implement immediate emergency stop command
- Kill switch for instant trading halt
- Emergency state persistence
- Notification on emergency activation

---

## 16. References

**Epic & Story Source:**
- epics.md lines 862-889 (Story 2.5 definition)

**Functional Requirements:**
- FR32: SAFE MODE after N crashes (N=3 in 10 minutes)
- FR33: SAFE MODE disables trading, maintains monitoring
- FR34: Manual exit from SAFE MODE via `bot resume --confirm-safe`
- FR46: Telegram notification on crash
- FR47: Telegram notification on SAFE MODE activation
- FR51: Auto-restart after crash (max 3 in 10 minutes)
- FR52: PID persistence for crash detection

**Non-Functional Requirements:**
- NFR-REL-2: Auto-restart ≤30s, intervention ≤24h

**Architecture References:**
- ARCH-18: systemd integration (Type=notify, Restart=on-failure)
- ARCH-19: PID file management

**Project Context:**
- Error handling: Always wrap errors with context
- Panic recovery: Capture stack traces
- Database: PostgreSQL for state persistence
- Notifications: Telegram for critical alerts

**External Documentation:**
- [systemd.service man page](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
- [systemd.unit man page](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)
- [go-systemd documentation](https://github.com/coreos/go-systemd)

---

**END OF STORY 2.5 DEVELOPER GUIDE**
