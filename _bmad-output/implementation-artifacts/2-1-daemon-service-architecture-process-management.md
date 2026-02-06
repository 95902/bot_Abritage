# Story 2.1: Daemon Service Architecture & Process Management

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want the bot to run as a long-running daemon service,
So that it can operate continuously without manual intervention.

## Acceptance Criteria

**Given** the bot daemon is implemented
**When** I run `botctl start`
**Then** a daemon process starts in the background
**And** the daemon PID is written to `~/.bot-abritage/bot.pid`
**And** the daemon continues running even after I close the terminal

**Given** the daemon is running
**When** I check the process
**Then** I see the bot process with the correct PID

**Given** I want to check if the daemon is running
**When** I run `botctl status`
**Then** the CLI reads the PID file and confirms the daemon status

**And** systemd integration is prepared (service file created)
**And** Daemon listens on localhost:8080 for CLI communication

## Tasks / Subtasks

- [ ] Implement daemon main entry point (AC: #1, #2)
  - [ ] Create cmd/bot/main.go with daemon bootstrap
  - [ ] Setup signal handling (SIGTERM, SIGINT, SIGHUP)
  - [ ] Implement graceful shutdown with context cancellation
  - [ ] Add version and build info logging

- [ ] Implement PID file management (AC: #2, #3, #4)
  - [ ] Create pkg/daemon/pid.go with WritePID function
  - [ ] Write PID to ~/.bot-abritage/bot.pid on startup
  - [ ] Verify PID file is not stale (check if process exists)
  - [ ] Remove PID file on graceful shutdown
  - [ ] Handle PID file errors (permissions, directory creation)

- [ ] Implement background process handling (AC: #1, #5)
  - [ ] Detach daemon from terminal (run as background service)
  - [ ] Redirect stdout/stderr to log files
  - [ ] Setup file descriptor management
  - [ ] Ensure daemon continues after parent process exits

- [ ] Implement systemd integration (AC: #6)
  - [ ] Create pkg/daemon/systemd.go using coreos/go-systemd
  - [ ] Send sd_notify(READY=1) on successful startup
  - [ ] Send sd_notify(STOPPING=1) on shutdown
  - [ ] Implement systemd watchdog support (optional)
  - [ ] Create scripts/bot_abritage.service file

- [ ] Implement HTTP API server for CLI communication (AC: #7)
  - [ ] Setup Chi router on localhost:8080
  - [ ] Add /health endpoint for health checks
  - [ ] Add /status endpoint for daemon status
  - [ ] Bind to 127.0.0.1 ONLY (security requirement)
  - [ ] Add basic authentication middleware (token-based)

- [ ] Implement graceful shutdown (AC: #1, #5)
  - [ ] Setup signal handler with context cancellation
  - [ ] Wait for in-flight operations to complete (max 30s timeout)
  - [ ] Flush logs and close database connections
  - [ ] Send shutdown notifications if enabled
  - [ ] Exit with appropriate exit codes

- [ ] Create botctl start command (AC: #1)
  - [ ] Implement start command in cmd/botctl/main.go
  - [ ] Check if daemon is already running (PID file check)
  - [ ] Start daemon process in background
  - [ ] Wait for daemon readiness (HTTP health check)
  - [ ] Report success or failure to user

- [ ] Create botctl status command (AC: #4, #5)
  - [ ] Read PID from ~/.bot-abritage/bot.pid
  - [ ] Verify process is running with that PID
  - [ ] Query /status endpoint via HTTP
  - [ ] Display daemon status (RUNNING/STOPPED/CRASHED)
  - [ ] Show uptime, last heartbeat, trading state

- [ ] Create testing infrastructure (AC: all)
  - [ ] Write unit tests for PID file management
  - [ ] Write integration tests for daemon lifecycle
  - [ ] Test signal handling (SIGTERM, SIGINT)
  - [ ] Test graceful shutdown scenarios
  - [ ] Test crash recovery (stale PID files)

- [ ] Create documentation (AC: #6, #7)
  - [ ] Document systemd service installation
  - [ ] Document daemon startup/shutdown procedures
  - [ ] Document troubleshooting (logs, PID files, ports)
  - [ ] Add deployment guide for production

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements the foundational daemon architecture documented in:
- **FR50:** Daemon local long-running (processus unique, non-distribué)
- **FR52:** Persistence PID dans fichier local pour détection de crash
- **FR54:** Communication CLI↔Backend via API HTTP local (localhost:PORT)
- **FR55:** Refuser toute connexion non-localhost (bind 127.0.0.1 uniquement)
- **FR56:** Authentification requêtes CLI→Backend via token local
- **ARCH-16:** Daemon Management: systemd Type=notify avec coreos/go-systemd

See: `_bmad-output/planning-artifacts/architecture.md` lines 432-441, 2419-2437

### Daemon Architecture

**System Overview:**
```
┌─────────────────────────────────────────────────────────────┐
│                          User #0                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ CLI commands
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    botctl (CLI Tool)                         │
│  Commands: start, stop, status, pause, resume                │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP (localhost:8080)
                              │ Token Authentication
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    bot (Daemon Service)                      │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Signal Handler (SIGTERM, SIGINT, SIGHUP)               │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ HTTP Server (127.0.0.1:8080)                           │ │
│  │  - /health                                              │ │
│  │  - /status                                              │ │
│  │  - /pause, /resume, /stop                              │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ PID Manager                                             │ │
│  │  - Write: ~/.bot-abritage/bot.pid                      │ │
│  │  - Read: Verify running                                │ │
│  │  - Cleanup: Remove on shutdown                         │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ systemd Integration (coreos/go-systemd)                │ │
│  │  - sd_notify(READY=1) on startup                       │ │
│  │  - sd_notify(STOPPING=1) on shutdown                   │ │
│  │  - Watchdog support (optional)                         │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Core Services (placeholder for future stories)         │ │
│  │  - Price Monitor, Decision Engine, Execution, etc.     │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ Logs, DB, Heartbeats
                              ▼
┌─────────────────────────────────────────────────────────────┐
│               File System & System Resources                 │
│  - ~/.bot-abritage/bot.pid                                  │
│  - ~/.bot-abritage/logs/                                    │
│  - ~/.bot-abritage/bot.db (SQLite)                          │
└─────────────────────────────────────────────────────────────┘
```

**Process Lifecycle:**
```
START REQUEST (botctl start)
    ↓
Check PID file exists?
    ├── YES → Check process running?
    │         ├── YES → Error: "Already running"
    │         └── NO → Stale PID, remove and continue
    └── NO → Continue
    ↓
Fork daemon process (background)
    ↓
Daemon: Write PID to file
    ↓
Daemon: Setup signal handlers
    ↓
Daemon: Start HTTP server (localhost:8080)
    ↓
Daemon: Send systemd READY=1 notification
    ↓
Daemon: Start core services (future stories)
    ↓
Daemon: Enter main event loop
    ↓
SIGNAL RECEIVED (SIGTERM/SIGINT)
    ↓
Daemon: Send systemd STOPPING=1
    ↓
Daemon: Cancel context (graceful shutdown)
    ↓
Daemon: Wait for services to finish (max 30s)
    ↓
Daemon: Close HTTP server
    ↓
Daemon: Close database connections
    ↓
Daemon: Flush logs
    ↓
Daemon: Remove PID file
    ↓
EXIT (code 0)
```

### Complete Daemon Implementation (cmd/bot/main.go)

**CRITICAL IMPLEMENTATION:**

```go
// cmd/bot/main.go
package main

import (
	"context"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/coreos/go-systemd/v22/daemon"
	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

const (
	Version   = "0.1.0"
	BuildTime = "2026-02-06"
)

func main() {
	// Setup structured logging
	zerolog.TimeFieldFormat = zerolog.TimeFormatUnix
	log.Logger = log.Output(zerolog.ConsoleOutput{Out: os.Stderr})

	log.Info().
		Str("version", Version).
		Str("build_time", BuildTime).
		Msg("bot_Abritage daemon starting")

	// Run daemon
	if err := run(); err != nil {
		log.Fatal().Err(err).Msg("daemon failed")
	}

	log.Info().Msg("daemon shutdown complete")
}

func run() error {
	// Load configuration
	cfg, err := config.Load()
	if err != nil {
		return fmt.Errorf("loading config: %w", err)
	}

	// Create context for graceful shutdown
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// Setup signal handling
	sigCh := make(chan os.Signal, 1)
	signal.Notify(sigCh, syscall.SIGTERM, syscall.SIGINT, syscall.SIGHUP)

	// Setup PID file management
	pidFile := cfg.PIDFile // Default: ~/.bot-abritage/bot.pid
	if err := daemon.WritePID(pidFile); err != nil {
		return fmt.Errorf("writing PID file: %w", err)
	}
	defer daemon.RemovePID(pidFile)

	log.Info().
		Str("pid_file", pidFile).
		Int("pid", os.Getpid()).
		Msg("PID file created")

	// Setup HTTP server for CLI communication
	router := setupRouter(cfg)
	server := &http.Server{
		Addr:         "127.0.0.1:8080", // CRITICAL: localhost only!
		Handler:      router,
		ReadTimeout:  10 * time.Second,
		WriteTimeout: 10 * time.Second,
		IdleTimeout:  60 * time.Second,
	}

	// Start HTTP server in goroutine
	serverErr := make(chan error, 1)
	go func() {
		log.Info().Str("addr", server.Addr).Msg("HTTP server starting")
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			serverErr <- fmt.Errorf("HTTP server error: %w", err)
		}
	}()

	// Wait for server to be ready
	time.Sleep(100 * time.Millisecond)

	// Notify systemd that daemon is ready
	if supported, err := daemon.SdNotify(false, daemon.SdNotifyReady); err != nil {
		log.Warn().Err(err).Msg("systemd notification failed")
	} else if supported {
		log.Info().Msg("systemd notification sent: READY=1")
	}

	log.Info().Msg("daemon ready and accepting connections")

	// Wait for shutdown signal or error
	select {
	case sig := <-sigCh:
		log.Info().Str("signal", sig.String()).Msg("shutdown signal received")
	case err := <-serverErr:
		return err
	}

	// Notify systemd that daemon is stopping
	if supported, err := daemon.SdNotify(false, daemon.SdNotifyStopping); err != nil {
		log.Warn().Err(err).Msg("systemd stopping notification failed")
	} else if supported {
		log.Info().Msg("systemd notification sent: STOPPING=1")
	}

	// Graceful shutdown with timeout
	shutdownCtx, shutdownCancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer shutdownCancel()

	log.Info().Msg("shutting down HTTP server")
	if err := server.Shutdown(shutdownCtx); err != nil {
		log.Error().Err(err).Msg("HTTP server shutdown error")
	}

	// Cancel main context to stop all services
	cancel()

	// TODO: Wait for all services to finish (future stories)
	// - Price monitor shutdown
	// - Decision engine shutdown
	// - Execution service shutdown
	// - Database connection close
	// - Log flush

	log.Info().Msg("all services stopped")

	return nil
}

func setupRouter(cfg *config.Config) *chi.Mux {
	r := chi.NewRouter()

	// Middleware
	r.Use(middleware.RequestID)
	r.Use(middleware.RealIP)
	r.Use(middleware.Logger)
	r.Use(middleware.Recoverer)

	// TODO: Add token authentication middleware (Story 2.2)

	// Health check endpoint
	r.Get("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusOK)
		fmt.Fprintf(w, `{"status":"healthy","timestamp":"%s"}`, time.Now().Format(time.RFC3339))
	})

	// Status endpoint
	r.Get("/status", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusOK)
		fmt.Fprintf(w, `{"state":"RUNNING","uptime_seconds":%d,"pid":%d}`,
			int(time.Since(time.Now()).Seconds()), // TODO: Track actual uptime
			os.Getpid())
	})

	// Control endpoints (TODO: Story 2.2)
	r.Post("/pause", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusNotImplemented)
		fmt.Fprint(w, `{"error":"not implemented yet"}`)
	})

	r.Post("/resume", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusNotImplemented)
		fmt.Fprint(w, `{"error":"not implemented yet"}`)
	})

	r.Post("/stop", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusNotImplemented)
		fmt.Fprint(w, `{"error":"not implemented yet"}`)
	})

	return r
}
```

### PID File Management (pkg/daemon/pid.go)

**CRITICAL IMPLEMENTATION:**

```go
// pkg/daemon/pid.go
package daemon

import (
	"fmt"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"syscall"
)

// WritePID writes the current process PID to the specified file.
// If a PID file already exists, it checks if the process is still running.
// Returns an error if:
// - The directory doesn't exist and can't be created
// - The file can't be written
// - Another instance is already running
func WritePID(pidFile string) error {
	// Ensure directory exists
	dir := filepath.Dir(pidFile)
	if err := os.MkdirAll(dir, 0755); err != nil {
		return fmt.Errorf("creating PID directory: %w", err)
	}

	// Check if PID file already exists
	if _, err := os.Stat(pidFile); err == nil {
		// PID file exists, check if process is running
		data, err := os.ReadFile(pidFile)
		if err != nil {
			return fmt.Errorf("reading existing PID file: %w", err)
		}

		pidStr := strings.TrimSpace(string(data))
		pid, err := strconv.Atoi(pidStr)
		if err != nil {
			// Invalid PID file, remove it
			os.Remove(pidFile)
		} else {
			// Check if process is running
			if processExists(pid) {
				return fmt.Errorf("daemon already running with PID %d", pid)
			}
			// Stale PID file, remove it
			os.Remove(pidFile)
		}
	}

	// Write current PID
	pid := os.Getpid()
	data := []byte(fmt.Sprintf("%d\n", pid))
	if err := os.WriteFile(pidFile, data, 0644); err != nil {
		return fmt.Errorf("writing PID file: %w", err)
	}

	return nil
}

// RemovePID removes the PID file if it contains the current process PID.
// This prevents removing a PID file that was created by another process
// (race condition during restart).
func RemovePID(pidFile string) error {
	// Read current PID file
	data, err := os.ReadFile(pidFile)
	if err != nil {
		if os.IsNotExist(err) {
			return nil // PID file doesn't exist, nothing to do
		}
		return fmt.Errorf("reading PID file: %w", err)
	}

	// Parse PID
	pidStr := strings.TrimSpace(string(data))
	pid, err := strconv.Atoi(pidStr)
	if err != nil {
		return fmt.Errorf("parsing PID: %w", err)
	}

	// Only remove if PID matches current process
	if pid == os.Getpid() {
		if err := os.Remove(pidFile); err != nil {
			return fmt.Errorf("removing PID file: %w", err)
		}
	}

	return nil
}

// ReadPID reads the PID from the specified file and returns it.
// Returns an error if the file doesn't exist or can't be read.
func ReadPID(pidFile string) (int, error) {
	data, err := os.ReadFile(pidFile)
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

// processExists checks if a process with the given PID is running.
// On Unix systems, it sends signal 0 to the process (doesn't actually signal,
// just checks if the process exists and we have permission to signal it).
func processExists(pid int) bool {
	// Send signal 0 (no-op signal, just checks existence)
	process, err := os.FindProcess(pid)
	if err != nil {
		return false
	}

	// On Unix, os.FindProcess always succeeds, so we need to actually signal
	err = process.Signal(syscall.Signal(0))
	if err == nil {
		return true // Process exists
	}

	// Check specific error conditions
	if err == syscall.ESRCH {
		return false // Process doesn't exist
	}
	if err == syscall.EPERM {
		return true // Process exists but we don't have permission
	}

	return false
}

// GetDaemonStatus checks if the daemon is running based on the PID file.
// Returns:
// - "running" if daemon is running
// - "stopped" if PID file doesn't exist
// - "crashed" if PID file exists but process is not running
func GetDaemonStatus(pidFile string) (string, int, error) {
	// Check if PID file exists
	pid, err := ReadPID(pidFile)
	if err != nil {
		if os.IsNotExist(err) {
			return "stopped", 0, nil
		}
		return "unknown", 0, fmt.Errorf("reading PID: %w", err)
	}

	// Check if process is running
	if processExists(pid) {
		return "running", pid, nil
	}

	return "crashed", pid, nil
}
```

### PID File Management Tests (pkg/daemon/pid_test.go)

**CRITICAL IMPLEMENTATION:**

```go
// pkg/daemon/pid_test.go
package daemon

import (
	"os"
	"path/filepath"
	"strconv"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestWritePID(t *testing.T) {
	// Create temporary directory for test
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Test: Write PID successfully
	err := WritePID(pidFile)
	require.NoError(t, err)

	// Verify PID file contains current process PID
	data, err := os.ReadFile(pidFile)
	require.NoError(t, err)

	expectedPID := strconv.Itoa(os.Getpid())
	actualPID := string(data)
	assert.Contains(t, actualPID, expectedPID)

	// Clean up
	RemovePID(pidFile)
}

func TestWritePID_AlreadyRunning(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Write PID first time
	err := WritePID(pidFile)
	require.NoError(t, err)

	// Try to write PID again (should fail)
	err = WritePID(pidFile)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "already running")

	// Clean up
	RemovePID(pidFile)
}

func TestWritePID_StaleFile(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Write PID of non-existent process
	stalePID := 99999
	err := os.WriteFile(pidFile, []byte(strconv.Itoa(stalePID)+"\n"), 0644)
	require.NoError(t, err)

	// WritePID should succeed (removes stale file)
	err = WritePID(pidFile)
	assert.NoError(t, err)

	// Verify new PID was written
	data, err := os.ReadFile(pidFile)
	require.NoError(t, err)
	assert.Contains(t, string(data), strconv.Itoa(os.Getpid()))

	// Clean up
	RemovePID(pidFile)
}

func TestRemovePID(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Write PID
	err := WritePID(pidFile)
	require.NoError(t, err)

	// Remove PID
	err = RemovePID(pidFile)
	require.NoError(t, err)

	// Verify file was removed
	_, err = os.Stat(pidFile)
	assert.True(t, os.IsNotExist(err))
}

func TestRemovePID_DifferentPID(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Write different PID
	differentPID := 12345
	err := os.WriteFile(pidFile, []byte(strconv.Itoa(differentPID)+"\n"), 0644)
	require.NoError(t, err)

	// Try to remove (should not remove file with different PID)
	err = RemovePID(pidFile)
	require.NoError(t, err)

	// Verify file still exists
	_, err = os.Stat(pidFile)
	assert.NoError(t, err)
}

func TestReadPID(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Write PID
	expectedPID := os.Getpid()
	err := WritePID(pidFile)
	require.NoError(t, err)

	// Read PID
	actualPID, err := ReadPID(pidFile)
	require.NoError(t, err)
	assert.Equal(t, expectedPID, actualPID)

	// Clean up
	RemovePID(pidFile)
}

func TestReadPID_FileNotExist(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "nonexistent.pid")

	// Try to read non-existent file
	_, err := ReadPID(pidFile)
	assert.Error(t, err)
}

func TestGetDaemonStatus(t *testing.T) {
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "test.pid")

	// Test: stopped (no PID file)
	status, pid, err := GetDaemonStatus(pidFile)
	require.NoError(t, err)
	assert.Equal(t, "stopped", status)
	assert.Equal(t, 0, pid)

	// Test: running (current process)
	err = WritePID(pidFile)
	require.NoError(t, err)

	status, pid, err = GetDaemonStatus(pidFile)
	require.NoError(t, err)
	assert.Equal(t, "running", status)
	assert.Equal(t, os.Getpid(), pid)

	// Test: crashed (stale PID)
	stalePID := 99999
	err = os.WriteFile(pidFile, []byte(strconv.Itoa(stalePID)+"\n"), 0644)
	require.NoError(t, err)

	status, pid, err = GetDaemonStatus(pidFile)
	require.NoError(t, err)
	assert.Equal(t, "crashed", status)
	assert.Equal(t, stalePID, pid)

	// Clean up
	os.Remove(pidFile)
}
```

### systemd Integration (pkg/daemon/systemd.go)

**CRITICAL IMPLEMENTATION:**

```go
// pkg/daemon/systemd.go
package daemon

import (
	"github.com/coreos/go-systemd/v22/daemon"
)

// systemd notification constants (re-exported for convenience)
const (
	// SdNotifyReady tells systemd that the daemon is ready to serve requests
	SdNotifyReady = daemon.SdNotifyReady

	// SdNotifyStopping tells systemd that the daemon is stopping
	SdNotifyStopping = daemon.SdNotifyStopping

	// SdNotifyWatchdog tells systemd that the daemon is alive (watchdog keepalive)
	SdNotifyWatchdog = daemon.SdNotifyWatchdog
)

// SdNotify sends a notification to systemd.
// The state parameter should be one of the SdNotify* constants.
// Returns (true, nil) if systemd is available and notification succeeded.
// Returns (false, nil) if systemd is not available (not running under systemd).
// Returns (_, error) if an error occurred.
//
// Example usage:
//   if supported, err := SdNotify(false, SdNotifyReady); err != nil {
//       log.Warn().Err(err).Msg("systemd notification failed")
//   } else if supported {
//       log.Info().Msg("systemd notified: READY=1")
//   }
func SdNotify(unsetEnvironment bool, state string) (bool, error) {
	return daemon.SdNotify(unsetEnvironment, state)
}

// SdWatchdogEnabled checks if systemd watchdog is enabled and returns the
// watchdog interval. Returns (0, nil) if watchdog is not enabled.
//
// Example usage:
//   interval, err := SdWatchdogEnabled(false)
//   if err != nil {
//       return err
//   }
//   if interval > 0 {
//       // Start watchdog ticker
//       ticker := time.NewTicker(interval / 2)
//       go func() {
//           for range ticker.C {
//               SdNotify(false, SdNotifyWatchdog)
//           }
//       }()
//   }
func SdWatchdogEnabled(unsetEnvironment bool) (interval int64, err error) {
	return daemon.SdWatchdogEnabled(unsetEnvironment)
}
```

### systemd Service File (scripts/bot_abritage.service)

**CRITICAL CONFIGURATION:**

```ini
# scripts/bot_abritage.service
[Unit]
Description=bot_Abritage Trading Automation Daemon
Documentation=https://github.com/marcel/bot_Abritage
After=network.target
Wants=network-online.target

[Service]
Type=notify
User=botuser
Group=botuser
WorkingDirectory=/opt/bot_abritage

# Daemon binary
ExecStart=/opt/bot_abritage/bot

# Reload configuration on SIGHUP
ExecReload=/bin/kill -HUP $MAINPID

# Graceful shutdown timeout (30 seconds)
TimeoutStopSec=30

# Restart policy
Restart=on-failure
RestartSec=10s

# Limit restart attempts to prevent crash loops
StartLimitInterval=600
StartLimitBurst=3

# Environment files
EnvironmentFile=-/etc/bot_abritage/.env

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/bot_abritage /var/log/bot_abritage

# Resource limits
LimitNOFILE=65535
MemoryLimit=1G
CPUQuota=200%

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=bot_abritage

# Watchdog (optional - ping every 30s, kill after 60s)
WatchdogSec=60

[Install]
WantedBy=multi-user.target
```

### systemd Service Installation Script (scripts/install-systemd.sh)

```bash
#!/bin/bash
# scripts/install-systemd.sh
# Installs bot_abritage as a systemd service

set -e

# Check if running as root
if [ "$EUID" -ne 0 ]; then
    echo "Error: This script must be run as root"
    exit 1
fi

echo "Installing bot_abritage systemd service..."

# Create service user if doesn't exist
if ! id -u botuser > /dev/null 2>&1; then
    echo "Creating botuser user..."
    useradd --system --no-create-home --shell /usr/sbin/nologin botuser
fi

# Create directories
echo "Creating directories..."
mkdir -p /opt/bot_abritage
mkdir -p /var/lib/bot_abritage
mkdir -p /var/log/bot_abritage
mkdir -p /etc/bot_abritage

# Set ownership
chown -R botuser:botuser /opt/bot_abritage
chown -R botuser:botuser /var/lib/bot_abritage
chown -R botuser:botuser /var/log/bot_abritage
chown -R botuser:botuser /etc/bot_abritage

# Copy service file
echo "Installing systemd service..."
cp scripts/bot_abritage.service /etc/systemd/system/
chmod 644 /etc/systemd/system/bot_abritage.service

# Copy binary
echo "Copying daemon binary..."
cp bot /opt/bot_abritage/
chmod 755 /opt/bot_abritage/bot

# Copy configuration (if exists)
if [ -f configs/config.yaml ]; then
    echo "Copying configuration..."
    cp configs/config.yaml /etc/bot_abritage/
fi

# Reload systemd
echo "Reloading systemd daemon..."
systemctl daemon-reload

echo ""
echo "Installation complete!"
echo ""
echo "Next steps:"
echo "1. Configure environment variables: sudo nano /etc/bot_abritage/.env"
echo "2. Configure settings: sudo nano /etc/bot_abritage/config.yaml"
echo "3. Enable service: sudo systemctl enable bot_abritage"
echo "4. Start service: sudo systemctl start bot_abritage"
echo "5. Check status: sudo systemctl status bot_abritage"
echo ""
```

### botctl start Command (cmd/botctl/main.go - partial)

**CRITICAL IMPLEMENTATION:**

```go
// cmd/botctl/main.go
package main

import (
	"context"
	"fmt"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"time"

	"github.com/rs/zerolog/log"
	"github.com/spf13/cobra"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/pkg/daemon"
)

var (
	Version   = "0.1.0"
	BuildTime = "2026-02-06"
)

func main() {
	rootCmd := &cobra.Command{
		Use:   "botctl",
		Short: "bot_Abritage CLI Control Tool",
		Long:  "Command-line interface for controlling bot_Abritage trading daemon",
	}

	rootCmd.AddCommand(versionCmd())
	rootCmd.AddCommand(startCmd())
	rootCmd.AddCommand(statusCmd())
	// TODO: Add stop, pause, resume, etc. (Story 2.2)

	if err := rootCmd.Execute(); err != nil {
		os.Exit(1)
	}
}

func versionCmd() *cobra.Command {
	return &cobra.Command{
		Use:   "version",
		Short: "Print version information",
		Run: func(cmd *cobra.Command, args []string) {
			fmt.Printf("botctl version %s (built %s)\n", Version, BuildTime)
		},
	}
}

func startCmd() *cobra.Command {
	return &cobra.Command{
		Use:   "start",
		Short: "Start the bot_Abritage daemon",
		Long: `Start the bot_Abritage daemon in the background.

The daemon will continue running even after you close the terminal.
Use 'botctl status' to check if the daemon is running.
Use 'botctl stop' to stop the daemon.`,
		RunE: func(cmd *cobra.Command, args []string) error {
			return startDaemon()
		},
	}
}

func startDaemon() error {
	// Load configuration to get PID file location
	cfg, err := config.Load()
	if err != nil {
		return fmt.Errorf("loading config: %w", err)
	}

	pidFile := cfg.PIDFile
	if pidFile == "" {
		home, _ := os.UserHomeDir()
		pidFile = filepath.Join(home, ".bot-abritage", "bot.pid")
	}

	// Check if daemon is already running
	status, pid, err := daemon.GetDaemonStatus(pidFile)
	if err != nil {
		return fmt.Errorf("checking daemon status: %w", err)
	}

	if status == "running" {
		return fmt.Errorf("daemon is already running with PID %d", pid)
	}

	if status == "crashed" {
		log.Warn().Int("stale_pid", pid).Msg("removing stale PID file")
		os.Remove(pidFile)
	}

	// Find daemon binary
	daemonPath, err := findDaemonBinary()
	if err != nil {
		return fmt.Errorf("finding daemon binary: %w", err)
	}

	log.Info().Str("daemon_path", daemonPath).Msg("starting daemon")

	// Start daemon process in background
	cmd := exec.Command(daemonPath)
	cmd.Stdout = nil // Redirect to null (daemon will handle its own logging)
	cmd.Stderr = nil
	cmd.Stdin = nil

	// Start the process
	if err := cmd.Start(); err != nil {
		return fmt.Errorf("starting daemon: %w", err)
	}

	// Release the process (let it run independently)
	if err := cmd.Process.Release(); err != nil {
		return fmt.Errorf("releasing daemon process: %w", err)
	}

	log.Info().Int("pid", cmd.Process.Pid).Msg("daemon started")

	// Wait for daemon to be ready (health check)
	fmt.Println("Waiting for daemon to be ready...")
	if err := waitForDaemonReady(cfg.DashboardPort, 10*time.Second); err != nil {
		return fmt.Errorf("daemon failed to start: %w", err)
	}

	fmt.Println("✓ Daemon started successfully")
	fmt.Printf("  PID file: %s\n", pidFile)
	fmt.Printf("  HTTP API: http://127.0.0.1:%d\n", cfg.DashboardPort)
	fmt.Println("\nUse 'botctl status' to check daemon status")

	return nil
}

func findDaemonBinary() (string, error) {
	// Check common locations for daemon binary
	locations := []string{
		"./bot",                              // Current directory (development)
		"/opt/bot_abritage/bot",              // Production installation
		filepath.Join(os.Getenv("HOME"), "bin", "bot"), // User bin directory
	}

	for _, path := range locations {
		if _, err := os.Stat(path); err == nil {
			return path, nil
		}
	}

	// Try to find in PATH
	path, err := exec.LookPath("bot")
	if err == nil {
		return path, nil
	}

	return "", fmt.Errorf("daemon binary 'bot' not found in standard locations")
}

func waitForDaemonReady(port int, timeout time.Duration) error {
	ctx, cancel := context.WithTimeout(context.Background(), timeout)
	defer cancel()

	url := fmt.Sprintf("http://127.0.0.1:%d/health", port)
	client := &http.Client{Timeout: 2 * time.Second}

	ticker := time.NewTicker(500 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return fmt.Errorf("timeout waiting for daemon to be ready")
		case <-ticker.C:
			resp, err := client.Get(url)
			if err == nil {
				resp.Body.Close()
				if resp.StatusCode == http.StatusOK {
					return nil // Daemon is ready
				}
			}
		}
	}
}

func statusCmd() *cobra.Command {
	return &cobra.Command{
		Use:   "status",
		Short: "Check daemon status",
		Long:  "Check if the bot_Abritage daemon is running and display its status",
		RunE: func(cmd *cobra.Command, args []string) error {
			return checkStatus()
		},
	}
}

func checkStatus() error {
	// Load configuration to get PID file location
	cfg, err := config.Load()
	if err != nil {
		return fmt.Errorf("loading config: %w", err)
	}

	pidFile := cfg.PIDFile
	if pidFile == "" {
		home, _ := os.UserHomeDir()
		pidFile = filepath.Join(home, ".bot-abritage", "bot.pid")
	}

	// Check daemon status
	status, pid, err := daemon.GetDaemonStatus(pidFile)
	if err != nil {
		return fmt.Errorf("checking daemon status: %w", err)
	}

	fmt.Printf("Daemon Status: %s\n", status)
	if pid > 0 {
		fmt.Printf("PID: %d\n", pid)
	}

	if status == "running" {
		// Query HTTP API for detailed status
		url := fmt.Sprintf("http://127.0.0.1:%d/status", cfg.DashboardPort)
		client := &http.Client{Timeout: 2 * time.Second}
		resp, err := client.Get(url)
		if err != nil {
			fmt.Printf("Warning: Could not connect to daemon HTTP API: %v\n", err)
			return nil
		}
		defer resp.Body.Close()

		// TODO: Parse and display detailed status (Story 2.2)
		fmt.Println("HTTP API: Reachable")
	}

	if status == "crashed" {
		fmt.Println("\nWarning: Daemon has crashed. Check logs for details.")
		fmt.Printf("Stale PID file: %s\n", pidFile)
	}

	return nil
}
```

### Configuration Extension (internal/config/config.go - partial)

**Add daemon-specific configuration fields:**

```go
// internal/config/config.go
package config

type Config struct {
	// ... existing fields ...

	// Daemon configuration
	PIDFile       string `mapstructure:"pid_file"`
	DashboardPort int    `mapstructure:"dashboard_port"`
	HTTPTimeout   int    `mapstructure:"http_timeout_seconds"`

	// ... other fields ...
}

// Default values
func setDefaults() {
	viper.SetDefault("pid_file", "~/.bot-abritage/bot.pid")
	viper.SetDefault("dashboard_port", 8080)
	viper.SetDefault("http_timeout_seconds", 10)
	// ... other defaults ...
}
```

### Signal Handling Best Practices

**CRITICAL PATTERNS:**

```go
// Signal handling with context cancellation
func setupSignalHandler(ctx context.Context, cancel context.CancelFunc) {
	sigCh := make(chan os.Signal, 1)
	signal.Notify(sigCh, syscall.SIGTERM, syscall.SIGINT, syscall.SIGHUP)

	go func() {
		for {
			select {
			case sig := <-sigCh:
				log.Info().Str("signal", sig.String()).Msg("signal received")
				switch sig {
				case syscall.SIGTERM, syscall.SIGINT:
					// Graceful shutdown
					cancel()
					return
				case syscall.SIGHUP:
					// Reload configuration
					log.Info().Msg("reloading configuration")
					// TODO: Implement config reload (future story)
				}
			case <-ctx.Done():
				return
			}
		}
	}()
}
```

### Graceful Shutdown Pattern

**CRITICAL IMPLEMENTATION:**

```go
// Graceful shutdown with timeout
func gracefulShutdown(ctx context.Context, server *http.Server, services []Service) error {
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	// Create error group for parallel shutdown
	errCh := make(chan error, len(services)+1)

	// Shutdown HTTP server
	go func() {
		log.Info().Msg("shutting down HTTP server")
		if err := server.Shutdown(shutdownCtx); err != nil {
			errCh <- fmt.Errorf("HTTP server shutdown: %w", err)
			return
		}
		errCh <- nil
	}()

	// Shutdown all services
	for _, service := range services {
		go func(svc Service) {
			log.Info().Str("service", svc.Name()).Msg("shutting down service")
			if err := svc.Shutdown(shutdownCtx); err != nil {
				errCh <- fmt.Errorf("service %s shutdown: %w", svc.Name(), err)
				return
			}
			errCh <- nil
		}(service)
	}

	// Wait for all shutdowns to complete
	for i := 0; i < len(services)+1; i++ {
		if err := <-errCh; err != nil {
			log.Error().Err(err).Msg("shutdown error")
		}
	}

	// Final cleanup
	log.Info().Msg("flushing logs")
	// TODO: Flush logs (future story)

	log.Info().Msg("closing database connections")
	// TODO: Close DB connections (future story)

	return nil
}
```

### Testing: Daemon Lifecycle Integration Test

**CRITICAL TEST IMPLEMENTATION:**

```go
// tests/integration/daemon_test.go
package integration

import (
	"context"
	"net/http"
	"os"
	"os/exec"
	"path/filepath"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/pkg/daemon"
)

func TestDaemonLifecycle(t *testing.T) {
	if testing.Short() {
		t.Skip("Skipping integration test")
	}

	// Setup test environment
	tmpDir := t.TempDir()
	pidFile := filepath.Join(tmpDir, "bot.pid")

	// Build daemon binary
	daemonPath := filepath.Join(tmpDir, "bot")
	buildCmd := exec.Command("go", "build", "-o", daemonPath, "../../cmd/bot")
	err := buildCmd.Run()
	require.NoError(t, err, "failed to build daemon")

	// Set environment for test
	os.Setenv("BOT_PID_FILE", pidFile)
	os.Setenv("BOT_DASHBOARD_PORT", "8081")
	defer os.Unsetenv("BOT_PID_FILE")
	defer os.Unsetenv("BOT_DASHBOARD_PORT")

	// Test: Start daemon
	t.Run("start_daemon", func(t *testing.T) {
		cmd := exec.Command(daemonPath)
		err := cmd.Start()
		require.NoError(t, err, "failed to start daemon")

		// Wait for daemon to be ready
		time.Sleep(2 * time.Second)

		// Verify PID file exists
		_, err = os.Stat(pidFile)
		assert.NoError(t, err, "PID file should exist")

		// Verify daemon is running
		status, pid, err := daemon.GetDaemonStatus(pidFile)
		require.NoError(t, err)
		assert.Equal(t, "running", status)
		assert.Greater(t, pid, 0)

		// Verify HTTP server is responding
		resp, err := http.Get("http://127.0.0.1:8081/health")
		require.NoError(t, err)
		assert.Equal(t, http.StatusOK, resp.StatusCode)
		resp.Body.Close()

		// Cleanup: Stop daemon
		cmd.Process.Signal(os.Interrupt)
		cmd.Wait()
	})

	// Test: Graceful shutdown
	t.Run("graceful_shutdown", func(t *testing.T) {
		cmd := exec.Command(daemonPath)
		err := cmd.Start()
		require.NoError(t, err)

		time.Sleep(2 * time.Second)

		// Send SIGTERM
		err = cmd.Process.Signal(os.Interrupt)
		require.NoError(t, err)

		// Wait for shutdown (should complete within 30s)
		done := make(chan error, 1)
		go func() {
			done <- cmd.Wait()
		}()

		select {
		case err := <-done:
			assert.NoError(t, err, "daemon should exit cleanly")
		case <-time.After(35 * time.Second):
			t.Fatal("daemon did not shutdown within timeout")
		}

		// Verify PID file was removed
		_, err = os.Stat(pidFile)
		assert.True(t, os.IsNotExist(err), "PID file should be removed")
	})

	// Test: Cannot start when already running
	t.Run("prevent_duplicate_start", func(t *testing.T) {
		cmd1 := exec.Command(daemonPath)
		err := cmd1.Start()
		require.NoError(t, err)

		time.Sleep(2 * time.Second)

		// Try to start second instance
		cmd2 := exec.Command(daemonPath)
		err = cmd2.Start()
		require.NoError(t, err) // Process starts but should exit

		// Wait for second instance (should fail)
		err = cmd2.Wait()
		assert.Error(t, err, "second instance should fail")

		// First instance should still be running
		status, _, err := daemon.GetDaemonStatus(pidFile)
		require.NoError(t, err)
		assert.Equal(t, "running", status)

		// Cleanup
		cmd1.Process.Signal(os.Interrupt)
		cmd1.Wait()
	})
}
```

### Makefile Additions

**Add daemon management commands:**

```makefile
# Makefile additions for daemon management

# Build daemon binary (with CGO for SQLite)
build-daemon:
	CGO_ENABLED=1 go build -o bot ./cmd/bot

# Build CLI binary
build-cli:
	CGO_ENABLED=0 go build -o botctl ./cmd/botctl

# Build both binaries
build: build-daemon build-cli

# Run daemon in foreground (development)
run-daemon:
	go run ./cmd/bot

# Install systemd service (requires root)
install-systemd:
	sudo ./scripts/install-systemd.sh

# Start daemon via systemd
start:
	sudo systemctl start bot_abritage

# Stop daemon via systemd
stop:
	sudo systemctl stop bot_abritage

# Check daemon status
status:
	./botctl status

# View daemon logs
logs:
	sudo journalctl -u bot_abritage -f

# Test daemon lifecycle
test-daemon:
	go test -v ./tests/integration/daemon_test.go
```

### Security Considerations (CRITICAL)

**🔒 LOCALHOST BINDING:**

```go
// ✅ CORRECT - Bind to localhost only
server := &http.Server{
	Addr: "127.0.0.1:8080", // CRITICAL: localhost only!
	// ...
}

// ❌ WRONG - Exposes to network!
server := &http.Server{
	Addr: "0.0.0.0:8080", // SECURITY BREACH!
	// or
	Addr: ":8080",        // Also binds to 0.0.0.0!
	// ...
}
```

**🔒 PID FILE PERMISSIONS:**

```go
// ✅ CORRECT - Write PID with secure permissions
os.WriteFile(pidFile, data, 0644) // rw-r--r--

// ❌ WRONG - World-writable PID file
os.WriteFile(pidFile, data, 0666) // Security risk
```

**🔒 SIGNAL HANDLING:**

```go
// ✅ CORRECT - Handle all critical signals
signal.Notify(sigCh, syscall.SIGTERM, syscall.SIGINT, syscall.SIGHUP)

// ❌ WRONG - Missing SIGTERM (systemd uses this)
signal.Notify(sigCh, syscall.SIGINT) // Won't work with systemd!
```

### Deployment Guide

**Production Deployment Steps:**

1. **Build binaries:**
   ```bash
   make build
   ```

2. **Install systemd service:**
   ```bash
   sudo ./scripts/install-systemd.sh
   ```

3. **Configure environment variables:**
   ```bash
   sudo nano /etc/bot_abritage/.env
   # Add API keys and secrets
   ```

4. **Configure settings:**
   ```bash
   sudo nano /etc/bot_abritage/config.yaml
   # Set trading limits, mode, etc.
   ```

5. **Enable and start service:**
   ```bash
   sudo systemctl enable bot_abritage
   sudo systemctl start bot_abritage
   ```

6. **Verify service is running:**
   ```bash
   sudo systemctl status bot_abritage
   ./botctl status
   ```

7. **View logs:**
   ```bash
   sudo journalctl -u bot_abritage -f
   ```

### Troubleshooting

**Common Issues:**

1. **Daemon won't start:**
   - Check if already running: `./botctl status`
   - Check logs: `sudo journalctl -u bot_abritage -n 50`
   - Verify permissions: `ls -la /var/lib/bot_abritage`
   - Check port availability: `netstat -tuln | grep 8080`

2. **Stale PID file:**
   - Check status: `./botctl status`
   - Remove manually: `rm ~/.bot-abritage/bot.pid`
   - Restart daemon: `./botctl start`

3. **Permission denied errors:**
   - Check file ownership: `ls -la /var/lib/bot_abritage`
   - Verify systemd user: `cat /etc/systemd/system/bot_abritage.service | grep User=`
   - Fix permissions: `sudo chown -R botuser:botuser /var/lib/bot_abritage`

4. **Cannot connect to HTTP API:**
   - Verify daemon is running: `./botctl status`
   - Check port: `netstat -tuln | grep 8080`
   - Test locally: `curl http://127.0.0.1:8080/health`
   - Check firewall: `sudo ufw status`

5. **systemd service won't start:**
   - Check service file: `sudo systemctl cat bot_abritage`
   - Reload systemd: `sudo systemctl daemon-reload`
   - Check service logs: `sudo journalctl -u bot_abritage -xe`
   - Verify binary exists: `ls -la /opt/bot_abritage/bot`

### References

**Story Source:**
- Epic 2, Story 2.1: `_bmad-output/planning-artifacts/epics.md` lines 734-760

**Functional Requirements:**
- **FR50:** Daemon local long-running (processus unique, non-distribué)
- **FR52:** Persistence PID dans fichier local pour détection de crash
- **FR54:** Communication CLI↔Backend via API HTTP local (localhost:PORT)
- **FR55:** Refuser toute connexion non-localhost (bind 127.0.0.1 uniquement)
- **FR56:** Authentification requêtes CLI→Backend via token local

**Architecture Requirements:**
- **ARCH-16:** Daemon Management: systemd Type=notify avec coreos/go-systemd
- **ARCH-17:** Concurrency patterns (goroutines, channels, context)

**Non-Functional Requirements:**
- **NFR-SEC-4:** Bind 127.0.0.1 only (localhost)
- **NFR-REL-2:** systemd auto-restart after crash
- **NFR-COMP-1:** ZERO telemetry, 100% local

**Project Context:**
- Critical rules: `_bmad-output/project-context.md`
- Signal handling patterns, graceful shutdown, context propagation
- Security anti-patterns (localhost binding, file permissions)

**External Documentation:**
- [coreos/go-systemd](https://github.com/coreos/go-systemd)
- [Running Go Applications in Background](https://blog.questionable.services/article/running-go-applications-in-the-background/)
- [Integration of Go service with systemd](https://vincent.bernat.ch/en/blog/2017-systemd-golang)
- [systemd.service — Service unit configuration](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
- [Go Context Package](https://pkg.go.dev/context)
- [Go Signal Package](https://pkg.go.dev/os/signal)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- cmd/bot/main.go (daemon entry point)
- pkg/daemon/pid.go (PID management)
- pkg/daemon/pid_test.go (PID tests)
- pkg/daemon/systemd.go (systemd integration)
- scripts/bot_abritage.service (systemd service file)
- scripts/install-systemd.sh (installation script)
- cmd/botctl/main.go (updated with start/status commands)
- internal/config/config.go (updated with daemon config)
- tests/integration/daemon_test.go (integration tests)
- Makefile (updated with daemon commands)
