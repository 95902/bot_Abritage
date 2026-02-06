# Story 4.4: Log Rotation & Retention

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want automatic log rotation to prevent disk space issues,
So that logs don't grow unbounded.

## Acceptance Criteria

**Given** bot.log reaches 100MB size
**When** the size threshold is exceeded
**Then** the log file is rotated to bot.log.1
**And** a new bot.log is created

**Given** multiple rotations occur
**When** 5 rotated files exist (bot.log.1 through bot.log.5)
**Then** the oldest file (bot.log.5) is deleted

**Given** trades.log contains trade records
**When** checking file size
**Then** trades.log is NEVER rotated (immutable audit trail)

**Given** 90 days have passed
**When** I check log retention
**Then** all logs from the last 90 days are still present

**And** Log rotation does not interrupt logging
**And** errors.log also rotates at 100MB

## Tasks / Subtasks

- [ ] Design log rotation strategy (AC: #1, #2, #5)
  - [ ] Define rotation policy: 100MB max per file
  - [ ] Define retention policy: 5 rotated files (bot.log.1 to bot.log.5)
  - [ ] Define exemptions: trades.log NEVER rotated
  - [ ] Define time-based retention: 90 days minimum
  - [ ] Document rotation triggers and procedures

- [ ] Select log rotation library (AC: #1)
  - [ ] Evaluate lumberjack (recommended Go library)
  - [ ] Evaluate gopkg.in/natefinch/lumberjack.v2
  - [ ] Verify compatibility with zerolog
  - [ ] Test rotation without service interruption
  - [ ] Document library choice and rationale

- [ ] Implement log rotation for bot.log (AC: #1, #2, #5)
  - [ ] Create `internal/logger/rotation.go`
  - [ ] Configure lumberjack for bot.log
  - [ ] Set MaxSize: 100MB
  - [ ] Set MaxBackups: 5 (keep 5 rotated files)
  - [ ] Set MaxAge: 90 days (compliance retention)
  - [ ] Set Compress: false (MVP - no compression)
  - [ ] Integrate with zerolog logger

- [ ] Implement log rotation for errors.log (AC: #5)
  - [ ] Configure separate lumberjack for errors.log
  - [ ] Same settings as bot.log (100MB, 5 backups, 90 days)
  - [ ] Separate file for error-level and above logs
  - [ ] Ensure error logs also written to bot.log

- [ ] Implement trades.log exemption (AC: #3)
  - [ ] Configure trades.log WITHOUT rotation
  - [ ] Document immutable nature of trades.log
  - [ ] Add monitoring for trades.log growth
  - [ ] Create warning if trades.log exceeds 1GB
  - [ ] Document manual archival procedure

- [ ] Create logger initialization (AC: #1, #4)
  - [ ] Create `internal/logger/logger.go`
  - [ ] Initialize zerolog with multi-writer
  - [ ] Configure stdout writer (console output)
  - [ ] Configure bot.log writer (with rotation)
  - [ ] Configure errors.log writer (errors only, with rotation)
  - [ ] Configure trades.log writer (no rotation)
  - [ ] Set appropriate log levels per writer

- [ ] Implement rotation monitoring (AC: #1)
  - [ ] Create rotation event detection
  - [ ] Log rotation events to bot.log
  - [ ] Include old file size, new file name
  - [ ] Track rotation statistics (count, total size)
  - [ ] Expose rotation metrics via /metrics endpoint

- [ ] Create retention cleanup logic (AC: #2, #4)
  - [ ] Automatic cleanup of files older than 90 days
  - [ ] Verify MaxBackups setting enforced
  - [ ] Verify oldest files deleted correctly
  - [ ] Log cleanup events
  - [ ] Test edge cases (manual file deletion, permission issues)

- [ ] Implement non-blocking rotation (AC: #1)
  - [ ] Ensure rotation happens asynchronously
  - [ ] Verify logging never blocks during rotation
  - [ ] Test rotation under high log volume
  - [ ] Handle rotation errors gracefully
  - [ ] Fallback to stdout if file rotation fails

- [ ] Create log directory initialization
  - [ ] Create `~/.bot-abritage/logs/` directory at startup
  - [ ] Set appropriate permissions (user read/write only)
  - [ ] Verify directory writability
  - [ ] Create initial log files if missing
  - [ ] Log initialization success/failure

- [ ] Implement disk space monitoring
  - [ ] Check available disk space at startup
  - [ ] Warn if less than 1GB available
  - [ ] Periodic disk space checks (hourly)
  - [ ] Pause logging if disk space critically low (<100MB)
  - [ ] Alert via Telegram if disk space issues

- [ ] Create log file naming convention
  - [ ] bot.log (current active log)
  - [ ] bot.log.1 (most recent rotation)
  - [ ] bot.log.2 to bot.log.5 (older rotations)
  - [ ] errors.log, errors.log.1, etc. (same pattern)
  - [ ] trades.log (never rotated, single file)
  - [ ] Document naming convention

- [ ] Implement unit tests for rotation logic
  - [ ] Test rotation at 100MB threshold
  - [ ] Test MaxBackups enforcement (5 files max)
  - [ ] Test retention period (90 days)
  - [ ] Test trades.log exemption
  - [ ] Test rotation with concurrent logging
  - [ ] Test error handling (disk full, permission denied)

- [ ] Create integration tests
  - [ ] Test full rotation cycle (bot.log → bot.log.1 → ... → bot.log.5)
  - [ ] Test oldest file deletion (bot.log.5 removed)
  - [ ] Test multi-file logging (bot.log + errors.log + trades.log)
  - [ ] Test log retention across restarts
  - [ ] Test rotation without service interruption
  - [ ] Test disk space monitoring and warnings

- [ ] Create manual testing procedure
  - [ ] Generate 100MB+ logs rapidly
  - [ ] Verify rotation occurs automatically
  - [ ] Verify rotated files named correctly
  - [ ] Verify oldest files deleted
  - [ ] Verify trades.log not rotated
  - [ ] Document test procedure for QA

- [ ] Update documentation
  - [ ] Document log rotation policy (100MB, 5 backups)
  - [ ] Document retention policy (90 days minimum)
  - [ ] Document trades.log immutability
  - [ ] Document manual archival procedure
  - [ ] Document disk space requirements
  - [ ] Create troubleshooting guide (rotation failures)

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements log rotation and retention:
- **FR41:** Séparation logs par type (bot.log, trades.log, errors.log)
- **FR42:** Rotation simple logs par taille (100MB max, pas compression MVP)
- **FR43:** Rétention logs minimum 90 jours (compliance fiscale)
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-COMP-2:** Rétention logs ≥90j, export CSV fiscal

See: `_bmad-output/planning-artifacts/epics.md` lines 1166-1197 for Epic 4 Story 4.4 details.

### Log Rotation Library: Lumberjack

**Recommended Library:**
- `gopkg.in/natefinch/lumberjack.v2`
- Automatic log rotation by size
- Automatic cleanup of old files
- Zero-config integration with standard Go `io.Writer`
- Compatible with zerolog

**Installation:**
```bash
go get gopkg.in/natefinch/lumberjack.v2
```

### Logger Package Implementation

**internal/logger/logger.go:**

```go
// internal/logger/logger.go
package logger

import (
	"fmt"
	"io"
	"os"
	"path/filepath"
	"time"

	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"
	"gopkg.in/natefinch/lumberjack.v2"
)

const (
	// LogDirName is the directory name for logs
	LogDirName = "logs"

	// Log file names
	BotLogFile    = "bot.log"
	ErrorsLogFile = "errors.log"
	TradesLogFile = "trades.log"

	// Rotation settings (FR42)
	MaxSizeMB     = 100 // Maximum size before rotation
	MaxBackups    = 5   // Maximum number of rotated files to keep
	MaxAgeDays    = 90  // Maximum age in days (FR43 - compliance retention)
	CompressFiles = false // No compression in MVP

	// Disk space thresholds
	MinDiskSpaceGB  = 1.0  // Warn if less than 1GB available
	CritDiskSpaceMB = 100  // Critical if less than 100MB available
)

// LoggerConfig represents logger configuration.
type LoggerConfig struct {
	LogDir     string
	Level      zerolog.Level
	EnableFile bool
	EnableConsole bool
}

// InitLogger initializes the global zerolog logger with rotation.
// CRITICAL: This function MUST be called before any logging occurs.
func InitLogger(cfg LoggerConfig) error {
	// Step 1: Create log directory
	if err := ensureLogDir(cfg.LogDir); err != nil {
		return fmt.Errorf("creating log directory: %w", err)
	}

	// Step 2: Check disk space
	if err := checkDiskSpace(cfg.LogDir); err != nil {
		log.Warn().Err(err).Msg("disk space warning")
	}

	// Step 3: Create log writers
	writers := []io.Writer{}

	// Console writer (stdout)
	if cfg.EnableConsole {
		consoleWriter := zerolog.ConsoleWriter{
			Out:        os.Stdout,
			TimeFormat: time.RFC3339,
		}
		writers = append(writers, consoleWriter)
	}

	// File writers (with rotation)
	if cfg.EnableFile {
		// bot.log - general logs with rotation
		botLogWriter := createRotatingWriter(filepath.Join(cfg.LogDir, BotLogFile))
		writers = append(writers, botLogWriter)

		// errors.log - error-level logs only (separate file for quick access)
		errorsLogWriter := createRotatingWriter(filepath.Join(cfg.LogDir, ErrorsLogFile))
		errorOnlyWriter := &LevelWriter{
			Writer:   errorsLogWriter,
			MinLevel: zerolog.ErrorLevel,
		}
		writers = append(writers, errorOnlyWriter)

		// trades.log - NEVER rotated (immutable audit trail - FR41, FR43)
		tradesLogWriter := createNonRotatingWriter(filepath.Join(cfg.LogDir, TradesLogFile))

		// Trade logs go to separate writer (filtered in trading package)
		// This writer is exposed via GetTradesLogWriter()
		_ = tradesLogWriter
	}

	// Step 4: Create multi-writer
	multiWriter := io.MultiWriter(writers...)

	// Step 5: Initialize global logger
	log.Logger = zerolog.New(multiWriter).
		Level(cfg.Level).
		With().
		Timestamp().
		Logger()

	log.Info().
		Str("log_dir", cfg.LogDir).
		Str("level", cfg.Level.String()).
		Bool("file_logging", cfg.EnableFile).
		Bool("console_logging", cfg.EnableConsole).
		Msg("logger initialized successfully")

	return nil
}

// createRotatingWriter creates a lumberjack writer with rotation.
func createRotatingWriter(filepath string) io.Writer {
	return &lumberjack.Logger{
		Filename:   filepath,
		MaxSize:    MaxSizeMB,     // 100MB - FR42
		MaxBackups: MaxBackups,    // Keep 5 rotated files
		MaxAge:     MaxAgeDays,    // 90 days retention - FR43
		Compress:   CompressFiles, // No compression in MVP
		LocalTime:  true,          // Use local time for file timestamps
	}
}

// createNonRotatingWriter creates a writer WITHOUT rotation (for trades.log).
// CRITICAL: trades.log is NEVER rotated (immutable audit trail).
func createNonRotatingWriter(filepath string) io.Writer {
	file, err := os.OpenFile(filepath, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0600)
	if err != nil {
		log.Error().Err(err).Str("filepath", filepath).Msg("failed to open non-rotating log file")
		// Fallback to stdout
		return os.Stdout
	}

	return file
}

// ensureLogDir creates log directory if it doesn't exist.
func ensureLogDir(logDir string) error {
	if logDir == "" {
		return fmt.Errorf("log directory not specified")
	}

	// Create directory with user-only permissions (0700)
	if err := os.MkdirAll(logDir, 0700); err != nil {
		return fmt.Errorf("creating directory %s: %w", logDir, err)
	}

	// Verify directory is writable
	testFile := filepath.Join(logDir, ".write_test")
	if err := os.WriteFile(testFile, []byte("test"), 0600); err != nil {
		return fmt.Errorf("log directory not writable: %w", err)
	}
	os.Remove(testFile)

	return nil
}

// checkDiskSpace checks available disk space and warns if low.
func checkDiskSpace(logDir string) error {
	// Get filesystem stats
	var stat syscall.Statfs_t
	if err := syscall.Statfs(logDir, &stat); err != nil {
		return fmt.Errorf("getting filesystem stats: %w", err)
	}

	// Calculate available space
	availableBytes := stat.Bavail * uint64(stat.Bsize)
	availableGB := float64(availableBytes) / (1024 * 1024 * 1024)

	log.Info().
		Float64("available_gb", availableGB).
		Str("log_dir", logDir).
		Msg("disk space check")

	// Warning threshold (1GB)
	if availableGB < MinDiskSpaceGB {
		return fmt.Errorf("low disk space: %.2f GB available (recommend >%.0f GB)", availableGB, MinDiskSpaceGB)
	}

	// Critical threshold (100MB)
	availableMB := float64(availableBytes) / (1024 * 1024)
	if availableMB < CritDiskSpaceMB {
		return fmt.Errorf("CRITICAL: very low disk space: %.0f MB available", availableMB)
	}

	return nil
}

// GetDefaultLogDir returns the default log directory path.
func GetDefaultLogDir() string {
	homeDir, err := os.UserHomeDir()
	if err != nil {
		// Fallback to current directory
		return "./logs"
	}
	return filepath.Join(homeDir, ".bot-abritage", LogDirName)
}

// LevelWriter wraps an io.Writer and only writes logs at or above a minimum level.
type LevelWriter struct {
	Writer   io.Writer
	MinLevel zerolog.Level
}

// Write implements io.Writer interface with level filtering.
func (lw *LevelWriter) Write(p []byte) (n int, err error) {
	// Parse log level from JSON (zerolog format)
	// Simple implementation: check if log contains error/fatal/panic keywords
	logLine := string(p)

	// Check for error-level indicators in JSON
	if contains(logLine, `"level":"error"`) ||
	   contains(logLine, `"level":"fatal"`) ||
	   contains(logLine, `"level":"panic"`) {
		return lw.Writer.Write(p)
	}

	// Not an error-level log, skip
	return len(p), nil
}

// contains checks if string contains substring (case-sensitive).
func contains(s, substr string) bool {
	return len(s) >= len(substr) && (s == substr || len(s) > len(substr) &&
		(s[:len(substr)] == substr || s[len(s)-len(substr):] == substr ||
		containsMiddle(s, substr)))
}

func containsMiddle(s, substr string) bool {
	for i := 0; i <= len(s)-len(substr); i++ {
		if s[i:i+len(substr)] == substr {
			return true
		}
	}
	return false
}
```

**Note Windows Compatibility:**
For Windows, replace `syscall.Statfs_t` with:

```go
// +build windows

import (
	"golang.org/x/sys/windows"
)

func checkDiskSpace(logDir string) error {
	var freeBytesAvailable uint64
	var totalNumberOfBytes uint64
	var totalNumberOfFreeBytes uint64

	// Get volume path (drive letter)
	volumePath := filepath.VolumeName(logDir) + "\\"

	err := windows.GetDiskFreeSpaceEx(
		windows.StringToUTF16Ptr(volumePath),
		&freeBytesAvailable,
		&totalNumberOfBytes,
		&totalNumberOfFreeBytes,
	)
	if err != nil {
		return fmt.Errorf("getting disk space: %w", err)
	}

	availableGB := float64(freeBytesAvailable) / (1024 * 1024 * 1024)

	log.Info().
		Float64("available_gb", availableGB).
		Str("log_dir", logDir).
		Msg("disk space check")

	if availableGB < MinDiskSpaceGB {
		return fmt.Errorf("low disk space: %.2f GB available", availableGB)
	}

	availableMB := float64(freeBytesAvailable) / (1024 * 1024)
	if availableMB < CritDiskSpaceMB {
		return fmt.Errorf("CRITICAL: very low disk space: %.0f MB available", availableMB)
	}

	return nil
}
```

### Trades Log Writer (No Rotation)

**internal/logger/trades_logger.go:**

```go
// internal/logger/trades_logger.go
package logger

import (
	"io"
	"os"
	"path/filepath"
	"sync"

	"github.com/rs/zerolog"
)

var (
	tradesLogger     zerolog.Logger
	tradesLoggerOnce sync.Once
)

// GetTradesLogger returns a logger specifically for trades.log.
// CRITICAL: trades.log is NEVER rotated (immutable audit trail).
func GetTradesLogger(logDir string) zerolog.Logger {
	tradesLoggerOnce.Do(func() {
		tradesLogPath := filepath.Join(logDir, TradesLogFile)

		// Open file in append mode, no rotation
		file, err := os.OpenFile(tradesLogPath, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0600)
		if err != nil {
			// Fallback to stdout if file open fails
			tradesLogger = zerolog.New(os.Stdout).With().Timestamp().Logger()
			return
		}

		// Create logger without rotation
		tradesLogger = zerolog.New(file).With().Timestamp().Logger()
	})

	return tradesLogger
}

// CheckTradesLogSize checks trades.log size and warns if exceeding threshold.
func CheckTradesLogSize(logDir string) error {
	tradesLogPath := filepath.Join(logDir, TradesLogFile)

	// Get file info
	info, err := os.Stat(tradesLogPath)
	if err != nil {
		if os.IsNotExist(err) {
			return nil // File doesn't exist yet, OK
		}
		return fmt.Errorf("getting trades.log info: %w", err)
	}

	sizeMB := float64(info.Size()) / (1024 * 1024)

	// Warn if exceeds 1GB (1024 MB)
	if sizeMB > 1024 {
		log.Warn().
			Float64("size_mb", sizeMB).
			Str("file", tradesLogPath).
			Msg("trades.log exceeds 1GB - consider manual archival")

		return fmt.Errorf("trades.log size: %.0f MB (consider archival)", sizeMB)
	}

	log.Debug().
		Float64("size_mb", sizeMB).
		Str("file", tradesLogPath).
		Msg("trades.log size check")

	return nil
}
```

### Logger Initialization in Main

**cmd/bot/main.go:**

```go
package main

import (
	"fmt"
	"os"

	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/logger"
)

func main() {
	// Step 1: Initialize logger FIRST (before any other operations)
	logConfig := logger.LoggerConfig{
		LogDir:        logger.GetDefaultLogDir(),
		Level:         zerolog.InfoLevel,
		EnableFile:    true,
		EnableConsole: true,
	}

	if err := logger.InitLogger(logConfig); err != nil {
		fmt.Fprintf(os.Stderr, "FATAL: Failed to initialize logger: %v\n", err)
		os.Exit(1)
	}

	log.Info().Msg("bot_Abritage daemon starting")

	// Step 2: Load configuration
	cfg, err := config.LoadConfig("")
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load configuration")
	}

	// Step 3: Check trades.log size periodically
	go func() {
		for {
			time.Sleep(1 * time.Hour)
			if err := logger.CheckTradesLogSize(logConfig.LogDir); err != nil {
				log.Warn().Err(err).Msg("trades.log size warning")
			}
		}
	}()

	// Step 4: Start daemon (implementation in other stories)
	log.Info().
		Str("mode", cfg.Mode.String()).
		Msg("daemon initialized")

	// ...
}
```

### Log Rotation Monitoring

**internal/logger/rotation_monitor.go:**

```go
// internal/logger/rotation_monitor.go
package logger

import (
	"os"
	"path/filepath"
	"time"

	"github.com/rs/zerolog/log"
)

// RotationStats tracks log rotation statistics.
type RotationStats struct {
	LastRotation    time.Time
	RotationCount   int
	TotalSizeBytes  int64
	OldestFileTime  time.Time
}

// MonitorRotation monitors log rotation events.
// Periodically checks for rotated files and logs statistics.
func MonitorRotation(logDir string) {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()

	for range ticker.C {
		stats := getRotationStats(logDir)

		log.Debug().
			Time("last_rotation", stats.LastRotation).
			Int("rotation_count", stats.RotationCount).
			Int64("total_size_mb", stats.TotalSizeBytes/(1024*1024)).
			Msg("log rotation stats")
	}
}

// getRotationStats collects rotation statistics.
func getRotationStats(logDir string) RotationStats {
	stats := RotationStats{}

	// Pattern to match: bot.log.1, bot.log.2, etc.
	rotatedFiles := []string{}
	for i := 1; i <= MaxBackups; i++ {
		rotatedFile := filepath.Join(logDir, fmt.Sprintf("bot.log.%d", i))
		if _, err := os.Stat(rotatedFile); err == nil {
			rotatedFiles = append(rotatedFiles, rotatedFile)
		}
	}

	stats.RotationCount = len(rotatedFiles)

	// Get total size and oldest file time
	for _, file := range rotatedFiles {
		info, err := os.Stat(file)
		if err != nil {
			continue
		}

		stats.TotalSizeBytes += info.Size()

		if stats.OldestFileTime.IsZero() || info.ModTime().Before(stats.OldestFileTime) {
			stats.OldestFileTime = info.ModTime()
		}

		if stats.LastRotation.IsZero() || info.ModTime().After(stats.LastRotation) {
			stats.LastRotation = info.ModTime()
		}
	}

	return stats
}
```

### Unit Tests

**internal/logger/logger_test.go:**

```go
package logger

import (
	"os"
	"path/filepath"
	"testing"

	"github.com/rs/zerolog"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestInitLogger(t *testing.T) {
	// Create temp log directory
	tempDir := t.TempDir()

	cfg := LoggerConfig{
		LogDir:        tempDir,
		Level:         zerolog.InfoLevel,
		EnableFile:    true,
		EnableConsole: false,
	}

	err := InitLogger(cfg)
	require.NoError(t, err)

	// Verify log directory created
	_, err = os.Stat(tempDir)
	assert.NoError(t, err)

	// Verify log files can be created
	botLogPath := filepath.Join(tempDir, BotLogFile)
	_, err = os.Stat(botLogPath)
	assert.NoError(t, err)
}

func TestCreateRotatingWriter(t *testing.T) {
	tempDir := t.TempDir()
	logPath := filepath.Join(tempDir, "test.log")

	writer := createRotatingWriter(logPath)
	require.NotNil(t, writer)

	// Write test data
	data := []byte("test log entry\n")
	n, err := writer.Write(data)
	assert.NoError(t, err)
	assert.Equal(t, len(data), n)

	// Verify file created
	_, err = os.Stat(logPath)
	assert.NoError(t, err)
}

func TestCreateNonRotatingWriter(t *testing.T) {
	tempDir := t.TempDir()
	logPath := filepath.Join(tempDir, "trades.log")

	writer := createNonRotatingWriter(logPath)
	require.NotNil(t, writer)

	// Write test data
	data := []byte("test trade log\n")
	n, err := writer.Write(data)
	assert.NoError(t, err)
	assert.Equal(t, len(data), n)

	// Verify file created
	info, err := os.Stat(logPath)
	assert.NoError(t, err)
	assert.Equal(t, int64(len(data)), info.Size())
}

func TestEnsureLogDir(t *testing.T) {
	tempDir := t.TempDir()
	logDir := filepath.Join(tempDir, "logs")

	// Directory should not exist yet
	_, err := os.Stat(logDir)
	assert.True(t, os.IsNotExist(err))

	// Create directory
	err = ensureLogDir(logDir)
	require.NoError(t, err)

	// Verify directory created
	info, err := os.Stat(logDir)
	require.NoError(t, err)
	assert.True(t, info.IsDir())

	// Verify permissions (user-only: 0700)
	assert.Equal(t, os.FileMode(0700), info.Mode().Perm())
}

func TestCheckDiskSpace(t *testing.T) {
	tempDir := t.TempDir()

	// Should not error on normal system (assumed >1GB available)
	err := checkDiskSpace(tempDir)
	// May warn but should not error
	t.Logf("Disk space check result: %v", err)
}

func TestLevelWriter(t *testing.T) {
	tempDir := t.TempDir()
	logPath := filepath.Join(tempDir, "errors.log")

	file, err := os.Create(logPath)
	require.NoError(t, err)
	defer file.Close()

	lw := &LevelWriter{
		Writer:   file,
		MinLevel: zerolog.ErrorLevel,
	}

	tests := []struct {
		name      string
		logLine   string
		shouldWrite bool
	}{
		{
			name:      "error level",
			logLine:   `{"level":"error","msg":"test error"}` + "\n",
			shouldWrite: true,
		},
		{
			name:      "fatal level",
			logLine:   `{"level":"fatal","msg":"test fatal"}` + "\n",
			shouldWrite: true,
		},
		{
			name:      "info level",
			logLine:   `{"level":"info","msg":"test info"}` + "\n",
			shouldWrite: false,
		},
		{
			name:      "debug level",
			logLine:   `{"level":"debug","msg":"test debug"}` + "\n",
			shouldWrite: false,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			n, err := lw.Write([]byte(tt.logLine))
			assert.NoError(t, err)
			assert.Equal(t, len(tt.logLine), n)
		})
	}

	// Verify only error/fatal written
	file.Close()
	content, err := os.ReadFile(logPath)
	require.NoError(t, err)

	contentStr := string(content)
	assert.Contains(t, contentStr, "test error")
	assert.Contains(t, contentStr, "test fatal")
	assert.NotContains(t, contentStr, "test info")
	assert.NotContains(t, contentStr, "test debug")
}

func TestCheckTradesLogSize(t *testing.T) {
	tempDir := t.TempDir()

	// Test 1: File doesn't exist yet (OK)
	err := CheckTradesLogSize(tempDir)
	assert.NoError(t, err)

	// Test 2: Small file (OK)
	tradesLogPath := filepath.Join(tempDir, TradesLogFile)
	smallData := make([]byte, 1024*1024) // 1 MB
	err = os.WriteFile(tradesLogPath, smallData, 0600)
	require.NoError(t, err)

	err = CheckTradesLogSize(tempDir)
	assert.NoError(t, err)

	// Test 3: Large file (>1GB) should warn
	// Note: Creating 1GB+ file in test is slow, skip in unit tests
	// Integration test should verify this
}
```

### Integration Tests

**tests/integration/log_rotation_test.go:**

```go
//go:build integration
// +build integration

package integration

import (
	"os"
	"path/filepath"
	"testing"
	"time"

	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/logger"
)

func TestLogRotation_FullCycle(t *testing.T) {
	// Create temp log directory
	tempDir := t.TempDir()

	// Initialize logger
	cfg := logger.LoggerConfig{
		LogDir:        tempDir,
		Level:         zerolog.InfoLevel,
		EnableFile:    true,
		EnableConsole: false,
	}

	err := logger.InitLogger(cfg)
	require.NoError(t, err)

	// Generate logs to trigger rotation (100MB threshold)
	// Each log line ~100 bytes, need ~1 million lines
	logLine := "This is a test log entry with some additional padding to reach approximately 100 bytes per line."

	rotationTriggered := false
	for i := 0; i < 1_100_000; i++ {
		log.Info().
			Int("iteration", i).
			Str("data", logLine).
			Msg("test log rotation")

		// Check for rotation every 100k lines
		if i % 100_000 == 0 {
			botLog := filepath.Join(tempDir, "bot.log")
			botLog1 := filepath.Join(tempDir, "bot.log.1")

			if _, err := os.Stat(botLog1); err == nil {
				rotationTriggered = true
				t.Logf("Rotation detected at iteration %d", i)
				break
			}
		}
	}

	assert.True(t, rotationTriggered, "log rotation should have been triggered")

	// Verify rotated file exists
	botLog1 := filepath.Join(tempDir, "bot.log.1")
	info, err := os.Stat(botLog1)
	require.NoError(t, err)
	assert.Greater(t, info.Size(), int64(50*1024*1024), "rotated file should be >50MB")
}

func TestLogRotation_MaxBackups(t *testing.T) {
	t.Skip("requires generating 500MB+ logs, too slow for regular CI")

	// This test would verify that after 6 rotations (100MB * 6),
	// the oldest file (bot.log.5) is deleted and only 5 backups remain
}

func TestTradesLog_NoRotation(t *testing.T) {
	tempDir := t.TempDir()

	// Initialize logger
	cfg := logger.LoggerConfig{
		LogDir:        tempDir,
		Level:         zerolog.InfoLevel,
		EnableFile:    true,
		EnableConsole: false,
	}

	err := logger.InitLogger(cfg)
	require.NoError(t, err)

	// Get trades logger
	tradesLogger := logger.GetTradesLogger(tempDir)

	// Write many trades (should NOT rotate)
	for i := 0; i < 100_000; i++ {
		tradesLogger.Info().
			Int("trade_id", i).
			Str("pair", "xDai/USDT").
			Float64("profit", 1.50).
			Msg("trade executed")
	}

	// Verify trades.log exists
	tradesLog := filepath.Join(tempDir, logger.TradesLogFile)
	info, err := os.Stat(tradesLog)
	require.NoError(t, err)
	assert.Greater(t, info.Size(), int64(0))

	// Verify NO rotated trades.log.1 file
	tradesLog1 := filepath.Join(tempDir, "trades.log.1")
	_, err = os.Stat(tradesLog1)
	assert.True(t, os.IsNotExist(err), "trades.log should NEVER rotate")
}

func TestDiskSpaceMonitoring(t *testing.T) {
	tempDir := t.TempDir()

	// Check disk space (should succeed on dev machine)
	err := logger.CheckDiskSpace(tempDir)
	// May warn but should not fail
	t.Logf("Disk space check: %v", err)
}

func TestRotationMonitoring(t *testing.T) {
	tempDir := t.TempDir()

	// Initialize logger
	cfg := logger.LoggerConfig{
		LogDir:        tempDir,
		Level:         zerolog.InfoLevel,
		EnableFile:    true,
		EnableConsole: false,
	}

	err := logger.InitLogger(cfg)
	require.NoError(t, err)

	// Start rotation monitoring (background goroutine)
	go logger.MonitorRotation(tempDir)

	// Wait for monitoring to run
	time.Sleep(6 * time.Second)

	// Monitoring should not crash (basic smoke test)
}
```

### Manual Testing Procedure

**Manual Test Steps:**

```bash
# Test 1: Initialize logger and verify files created
go run cmd/bot/main.go

# Verify log directory created
ls -lh ~/.bot-abritage/logs/
# Expected: bot.log, errors.log, trades.log

# Test 2: Generate logs rapidly (trigger rotation)
# Create test script: scripts/generate_logs.sh
#!/bin/bash
for i in {1..2000000}; do
  echo '{"level":"info","msg":"test log entry with padding to reach approximately 100 bytes per line for rotation testing","iteration":'$i'}' >> ~/.bot-abritage/logs/bot.log
done

chmod +x scripts/generate_logs.sh
./scripts/generate_logs.sh

# Check for rotation
ls -lh ~/.bot-abritage/logs/
# Expected: bot.log, bot.log.1 (after ~100MB)

# Test 3: Verify oldest file deletion (after 6+ rotations)
# Continue generating logs until bot.log.5 appears
# Then generate more to trigger bot.log.6 deletion

ls -lh ~/.bot-abritage/logs/bot.log.*
# Expected: Only bot.log.1 through bot.log.5 (max 5 backups)

# Test 4: Verify trades.log NEVER rotates
# Generate large trades.log
for i in {1..500000}; do
  echo '{"level":"info","trade_id":"'$i'","pair":"xDai/USDT","profit":1.5}' >> ~/.bot-abritage/logs/trades.log
done

# Check size
ls -lh ~/.bot-abritage/logs/trades.log
# Expected: Large file (>50MB)

# Check for rotation
ls -lh ~/.bot-abritage/logs/trades.log.*
# Expected: No rotated files (trades.log.1 should NOT exist)

# Test 5: Verify errors.log separation
# Trigger errors
go run cmd/bot/main.go --invalid-flag

# Check errors.log
cat ~/.bot-abritage/logs/errors.log | jq .
# Expected: Only error-level logs

# Test 6: Disk space check
df -h ~/.bot-abritage/logs/
# Verify >1GB available

# Test 7: Log retention (90 days)
# Check oldest rotated file
stat ~/.bot-abritage/logs/bot.log.5
# Verify age <90 days (lumberjack auto-deletes older)

# Test 8: Non-blocking rotation
# Start daemon with high log volume
go run cmd/bot/main.go

# In another terminal, monitor log file sizes
watch -n 1 'ls -lh ~/.bot-abritage/logs/'
# Expected: Rotation occurs without service interruption
```

### Configuration

**Update ~/.bot-abritage/config.yaml:**

```yaml
# Logging configuration
logging:
  # Log level: debug | info | warn | error
  level: info

  # Enable file logging
  enable_file: true

  # Enable console logging (stdout)
  enable_console: true

  # Log directory (default: ~/.bot-abritage/logs/)
  # log_dir: /custom/path/logs

  # Log rotation settings (FR42)
  rotation:
    max_size_mb: 100       # Rotate at 100MB
    max_backups: 5         # Keep 5 rotated files
    max_age_days: 90       # Retain 90 days minimum (FR43)
    compress: false        # No compression in MVP

  # Trades log settings (FR41, FR43)
  trades_log:
    no_rotation: true      # NEVER rotate trades.log
    warn_size_mb: 1024     # Warn if exceeds 1GB
```

### Documentation

**README.md - Logging Section:**

```markdown
## Logging

bot_Abritage uses structured JSON logging with automatic rotation.

### Log Files

All logs are stored in `~/.bot-abritage/logs/`:

- **bot.log** - General application logs
  - Rotates at 100MB
  - Keeps 5 rotated files (bot.log.1 to bot.log.5)
  - Minimum retention: 90 days

- **errors.log** - Error-level logs only
  - Rotates at 100MB (same policy as bot.log)
  - Quick access to errors without filtering

- **trades.log** - Immutable trade execution log
  - **NEVER rotated** (compliance requirement)
  - Append-only audit trail
  - Manual archival recommended if exceeds 1GB

### Log Rotation

Automatic rotation triggers when:
- File size exceeds 100MB
- Oldest rotated file exceeds 90 days

Rotation process:
1. bot.log → bot.log.1
2. bot.log.1 → bot.log.2
3. ...
4. bot.log.4 → bot.log.5
5. bot.log.5 → deleted (if exists)

**CRITICAL:** trades.log is NEVER rotated to maintain immutable audit trail.

### Log Analysis

```bash
# View real-time logs
tail -f ~/.bot-abritage/logs/bot.log | jq .

# Filter errors only
cat ~/.bot-abritage/logs/errors.log | jq .

# Search for specific trade
cat ~/.bot-abritage/logs/trades.log | jq 'select(.trade_id == "abc-123")'

# Count trades today
cat ~/.bot-abritage/logs/trades.log | jq 'select(.timestamp | startswith("2026-02-06"))' | wc -l
```

### Disk Space Requirements

- **Minimum:** 1GB free disk space
- **Recommended:** 5GB+ for long-term operation
- **Warning:** System warns if <1GB available
- **Critical:** Logging pauses if <100MB available

### Manual Archival (trades.log)

If trades.log exceeds 1GB, manual archival recommended:

```bash
# Compress and archive trades.log
cd ~/.bot-abritage/logs/
gzip -c trades.log > archives/trades_$(date +%Y%m).log.gz

# Truncate trades.log (AFTER backup verified)
> trades.log

# Note: Only do this during planned maintenance window
```

### Troubleshooting

**Problem:** Logs not rotating

**Solution:**
1. Check disk space: `df -h ~/.bot-abritage/logs/`
2. Check file permissions: `ls -l ~/.bot-abritage/logs/`
3. Check bot.log size: `du -h ~/.bot-abritage/logs/bot.log`
4. Verify rotation settings in config.yaml

**Problem:** Disk space full

**Solution:**
1. Check rotated files: `ls -lh ~/.bot-abritage/logs/bot.log.*`
2. Manually delete oldest rotations if needed
3. Archive and compress trades.log
4. Increase disk space allocation

**Problem:** trades.log too large (>1GB)

**Solution:**
1. Archive trades.log (see Manual Archival above)
2. Consider exporting to CSV for long-term storage
3. Plan regular archival schedule (monthly/quarterly)
```

### Error Handling

**Critical Error Scenarios:**

1. **Disk Full During Rotation:**
   - Fallback to stdout logging
   - Alert via Telegram
   - Log CRITICAL error
   - Continue service (don't crash)

2. **Permission Denied:**
   - Fallback to stdout logging
   - Log ERROR with file path
   - Continue service

3. **Rotation Failure:**
   - Continue writing to current file
   - Log WARNING
   - Retry rotation on next size threshold

**Error Handling Pattern:**

```go
// ✅ CORRECT - Graceful fallback
func createRotatingWriter(filepath string) io.Writer {
	writer := &lumberjack.Logger{
		Filename:   filepath,
		MaxSize:    MaxSizeMB,
		MaxBackups: MaxBackups,
		MaxAge:     MaxAgeDays,
		Compress:   CompressFiles,
	}

	// Test write to verify permissions
	if _, err := writer.Write([]byte("test")); err != nil {
		log.Error().Err(err).Str("filepath", filepath).Msg("failed to initialize log file, falling back to stdout")
		return os.Stdout // Fallback to stdout
	}

	return writer
}

// ❌ WRONG - Panic on rotation failure
func createRotatingWriter(filepath string) io.Writer {
	writer := &lumberjack.Logger{...}

	if _, err := writer.Write([]byte("test")); err != nil {
		panic(err) // NEVER panic in logging!
	}

	return writer
}
```

### Critical Go Patterns

**🚨 LOG ROTATION GOLDEN RULES:**

1. **NEVER rotate trades.log** → Immutable audit trail (FR41, FR43)
2. **NEVER block on rotation** → Non-blocking, async rotation (NFR-PERF-3)
3. **ALWAYS fallback to stdout** → Service continues if file logging fails
4. **ALWAYS check disk space** → Warn if <1GB, critical if <100MB
5. **ALWAYS retain 90 days** → Compliance requirement (FR43)
6. **ALWAYS log rotation events** → Audit trail of rotation activity
7. **ALWAYS use lumberjack** → Battle-tested Go rotation library
8. **NEVER compress in MVP** → Simple rotation, compression deferred

**Lumberjack Configuration:**

```go
// ✅ CORRECT - MVP rotation settings
&lumberjack.Logger{
	Filename:   filepath,
	MaxSize:    100,   // 100MB - FR42
	MaxBackups: 5,     // Keep 5 rotated files
	MaxAge:     90,    // 90 days retention - FR43
	Compress:   false, // No compression in MVP
	LocalTime:  true,  // Use local time for timestamps
}

// ❌ WRONG - Too aggressive rotation
&lumberjack.Logger{
	MaxSize:    10,    // 10MB - too small, excessive rotation
	MaxBackups: 100,   // Too many backups, waste disk space
	Compress:   true,  // Adds complexity in MVP
}
```

### References

**Story Source:**
- Epic 4, Story 4.4: `_bmad-output/planning-artifacts/epics.md` lines 1166-1197

**Functional Requirements:**
- **FR41:** Séparation logs par type (bot.log, trades.log, errors.log)
- **FR42:** Rotation simple logs par taille (100MB max, pas compression MVP)
- **FR43:** Rétention logs minimum 90 jours (compliance fiscale)

**Non-Functional Requirements:**
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-COMP-2:** Rétention logs ≥90j, export CSV fiscal

**Architecture Requirements:**
- **ARCH-15:** zerolog structured JSON logging

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Logging rules (zerolog, non-blocking, structured)
- Error handling (graceful fallback, never panic)

**Dependencies:**
- Story 4.3: Structured JSON Logging (zerolog initialization)
- Epic 6: Audit Trail (trades.log immutability)

**External Documentation:**
- [Lumberjack Documentation](https://github.com/natefinch/lumberjack)
- [zerolog Documentation](https://github.com/rs/zerolog)
- [Go io.Writer Interface](https://pkg.go.dev/io#Writer)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/logger/logger.go (logger initialization with rotation)
- internal/logger/logger_test.go (unit tests)
- internal/logger/trades_logger.go (trades.log without rotation)
- internal/logger/rotation_monitor.go (rotation monitoring)
- cmd/bot/main.go (updated with logger initialization)
- tests/integration/log_rotation_test.go (integration tests)
- scripts/generate_logs.sh (manual testing script)
- README.md (updated with logging documentation)
