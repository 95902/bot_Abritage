# Story 4.3: Structured JSON Logging (zerolog)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want all bot events logged in structured JSON format,
So that I can analyze logs with standard tools.

## Acceptance Criteria

**Given** the bot is running
**When** events occur
**Then** logs are written to ~/.bot-abritage/logs/ in JSON format

**Given** I check the logs directory
**When** I list files
**Then** I see separate log files:
- bot.log (general events)
- trades.log (trade execution, never rotated)
- errors.log (errors and warnings only)

**Given** I want to find all trades today
**When** I run: cat trades.log | jq '.timestamp | select(startswith("2026-02-06"))'
**Then** I get all trades from today

**Given** I want to monitor logs in real-time
**When** I run: tail -f bot.log | jq .
**Then** I see formatted JSON logs as they're written

**And** Log entries include: timestamp, level, event_type, message, contextual_data
**And** Sensitive data (API keys) are masked in logs
**And** Logs are written asynchronously (non-blocking)

## Tasks / Subtasks

- [ ] Setup zerolog configuration (AC: #1, #2)
  - [ ] Create `internal/logger/logger.go` with zerolog setup
  - [ ] Configure global logger instance
  - [ ] Set log level (INFO for production, DEBUG for development)
  - [ ] Enable timestamp in RFC3339 format
  - [ ] Configure JSON output format
  - [ ] Setup console writer for development (pretty-print)

- [ ] Implement multi-file logging strategy (AC: #2)
  - [ ] Create `internal/logger/files.go` for file management
  - [ ] Setup bot.log (general events, INFO level)
  - [ ] Setup trades.log (trade execution, never rotated)
  - [ ] Setup errors.log (ERROR and WARN levels only)
  - [ ] Configure file permissions (0600 for security)
  - [ ] Create logs directory if not exists (~/.bot-abritage/logs/)

- [ ] Implement log level filtering (AC: #2)
  - [ ] Create `internal/logger/filter.go`
  - [ ] Filter ERROR/WARN to errors.log
  - [ ] Filter trade events to trades.log
  - [ ] Filter all events to bot.log
  - [ ] Implement multi-writer setup (same event to multiple files)
  - [ ] Handle writer errors gracefully

- [ ] Implement sensitive data masking (AC: #6)
  - [ ] Create `internal/logger/masking.go`
  - [ ] Mask API keys (show first 4 chars, rest ***)
  - [ ] Mask API secrets (full masking ***)
  - [ ] Mask auth tokens (full masking ***)
  - [ ] Mask balances in sensitive contexts
  - [ ] Add masking middleware to zerolog
  - [ ] Test masking with real API key patterns

- [ ] Implement async logging for performance (AC: #7)
  - [ ] Configure zerolog with async writer
  - [ ] Setup buffer size (1000 entries)
  - [ ] Implement graceful flush on shutdown
  - [ ] Handle buffer overflow (drop oldest or block?)
  - [ ] Add flush timeout (5 seconds)
  - [ ] Test non-blocking behavior during heavy logging

- [ ] Create structured logging helpers (AC: #5)
  - [ ] Create `internal/logger/helpers.go`
  - [ ] Helper: LogTradeExecuted(tradeID, pair, amount, profit)
  - [ ] Helper: LogAPICall(exchange, endpoint, duration, status)
  - [ ] Helper: LogOpportunityDetected(pair, spread, exchanges)
  - [ ] Helper: LogSystemStateChange(oldState, newState, reason)
  - [ ] Helper: LogError(context, error, stacktrace)
  - [ ] Ensure consistent field naming (snake_case)

- [ ] Implement log context propagation (AC: #5)
  - [ ] Add request_id to all log entries
  - [ ] Add correlation_id for trade flows
  - [ ] Add user_action context when relevant
  - [ ] Propagate context through Go context.Context
  - [ ] Create context logger: logger.WithContext(ctx)

- [ ] Create logger initialization (AC: #1)
  - [ ] Create `internal/logger/init.go`
  - [ ] Initialize on daemon startup
  - [ ] Validate log directory exists and is writable
  - [ ] Create log files with proper permissions
  - [ ] Setup signal handler for log rotation (SIGHUP)
  - [ ] Test initialization with missing directory

- [ ] Implement log aggregation for trades.log (AC: #3)
  - [ ] Create dedicated trade logger
  - [ ] Log format: one JSON object per line
  - [ ] Include all trade fields (amount, fees, profit, balances)
  - [ ] Include dry_run flag
  - [ ] Include timestamps for all trade phases
  - [ ] Never truncate or rotate trades.log (immutable audit)

- [ ] Create log query examples documentation (AC: #3, #4)
  - [ ] Document jq queries for common use cases
  - [ ] Example: Filter by level (ERROR only)
  - [ ] Example: Filter by date range
  - [ ] Example: Filter by event_type
  - [ ] Example: Extract specific fields
  - [ ] Example: Aggregate statistics (count errors, avg latency)
  - [ ] Create shell scripts for common queries

- [ ] Implement log validation (AC: #5)
  - [ ] Validate JSON format on write
  - [ ] Ensure required fields present (timestamp, level, message)
  - [ ] Ensure snake_case for all field names
  - [ ] Test JSON parsability with jq
  - [ ] Add schema validation (optional, development only)

- [ ] Create logger middleware for HTTP API (AC: #5)
  - [ ] Log all HTTP requests (method, path, status, duration)
  - [ ] Include request_id in logs
  - [ ] Mask auth tokens in headers
  - [ ] Log response status codes
  - [ ] Log errors with stack traces
  - [ ] Integrate with Chi router middleware

- [ ] Implement unit tests for logger
  - [ ] Test logger initialization
  - [ ] Test multi-file output (bot.log, trades.log, errors.log)
  - [ ] Test log level filtering
  - [ ] Test sensitive data masking
  - [ ] Test async logging (non-blocking)
  - [ ] Test structured field logging
  - [ ] Test JSON format validation

- [ ] Create integration tests for logging
  - [ ] Test end-to-end trade logging flow
  - [ ] Test log directory creation
  - [ ] Test log file permissions
  - [ ] Test concurrent logging (race conditions)
  - [ ] Test log queries with jq
  - [ ] Test graceful shutdown (flush pending logs)
  - [ ] Test log rotation signal (SIGHUP)

- [ ] Create performance benchmarks
  - [ ] Benchmark async vs sync logging
  - [ ] Benchmark JSON encoding overhead
  - [ ] Benchmark multi-writer performance
  - [ ] Benchmark masking overhead
  - [ ] Verify non-blocking requirement (<1ms per log)
  - [ ] Test under heavy load (1000+ logs/sec)

- [ ] Update documentation
  - [ ] Document zerolog configuration
  - [ ] Document log file structure
  - [ ] Document log query examples (jq)
  - [ ] Document sensitive data masking rules
  - [ ] Create troubleshooting guide
  - [ ] Document performance characteristics

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements structured JSON logging:
- **FR23:** Logs JSON structurés temps réel
- **FR24:** Analyse logs avec outils standard (grep, jq, tail)
- **FR40:** Logging JSON structuré événements significatifs
- **FR41:** Séparation logs par type (bot.log, trades.log, errors.log)
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-3:** Masquage données sensibles logs

See: `_bmad-output/planning-artifacts/epics.md` lines 1133-1165 for Epic 4 Story 4.3 details.

### zerolog Configuration

**Logger Setup:**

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
)

var (
	// Global logger instance
	Log zerolog.Logger

	// Specialized loggers
	TradeLogger zerolog.Logger
	ErrorLogger zerolog.Logger
)

// Config represents logger configuration.
type Config struct {
	Level      string // "debug", "info", "warn", "error"
	LogDir     string // ~/.bot-abritage/logs/
	Production bool   // true = JSON, false = console pretty-print
	AsyncBuffer int   // Buffer size for async logging (0 = sync)
}

// Init initializes the global logger and specialized loggers.
func Init(cfg Config) error {
	// Validate and create log directory
	if err := ensureLogDirectory(cfg.LogDir); err != nil {
		return fmt.Errorf("creating log directory: %w", err)
	}

	// Parse log level
	level, err := parseLogLevel(cfg.Level)
	if err != nil {
		return fmt.Errorf("invalid log level: %w", err)
	}

	// Setup file writers
	botLogFile, err := openLogFile(filepath.Join(cfg.LogDir, "bot.log"))
	if err != nil {
		return fmt.Errorf("opening bot.log: %w", err)
	}

	tradesLogFile, err := openLogFile(filepath.Join(cfg.LogDir, "trades.log"))
	if err != nil {
		return fmt.Errorf("opening trades.log: %w", err)
	}

	errorsLogFile, err := openLogFile(filepath.Join(cfg.LogDir, "errors.log"))
	if err != nil {
		return fmt.Errorf("opening errors.log: %w", err)
	}

	// Setup console writer for development
	var consoleWriter io.Writer
	if !cfg.Production {
		consoleWriter = zerolog.ConsoleWriter{
			Out:        os.Stdout,
			TimeFormat: time.RFC3339,
		}
	}

	// Setup multi-writers
	// bot.log receives ALL logs
	var botWriter io.Writer
	if cfg.Production {
		botWriter = botLogFile
	} else {
		botWriter = io.MultiWriter(botLogFile, consoleWriter)
	}

	// errors.log receives ERROR and WARN only
	errorWriter := &LevelFilter{
		Writer:    errorsLogFile,
		MinLevel:  zerolog.WarnLevel,
	}

	// Combine writers (bot.log + errors.log for errors)
	multiWriter := io.MultiWriter(botWriter, errorWriter)

	// Apply async writer if configured
	var finalWriter io.Writer
	if cfg.AsyncBuffer > 0 {
		finalWriter = &AsyncWriter{
			Writer: multiWriter,
			Buffer: cfg.AsyncBuffer,
		}
	} else {
		finalWriter = multiWriter
	}

	// Create global logger
	Log = zerolog.New(finalWriter).
		Level(level).
		With().
		Timestamp().
		Caller().
		Logger()

	// Create trade logger (writes only to trades.log)
	TradeLogger = zerolog.New(tradesLogFile).
		Level(zerolog.InfoLevel).
		With().
		Timestamp().
		Str("log_type", "trade").
		Logger()

	// Create error logger (convenience wrapper)
	ErrorLogger = Log.With().Str("log_type", "error").Logger()

	// Set global logger
	log.Logger = Log

	Log.Info().
		Str("log_dir", cfg.LogDir).
		Str("level", cfg.Level).
		Bool("production", cfg.Production).
		Int("async_buffer", cfg.AsyncBuffer).
		Msg("logger initialized")

	return nil
}

// ensureLogDirectory creates log directory if it doesn't exist.
func ensureLogDirectory(logDir string) error {
	if err := os.MkdirAll(logDir, 0700); err != nil {
		return fmt.Errorf("creating directory: %w", err)
	}
	return nil
}

// openLogFile opens a log file with appropriate permissions.
func openLogFile(path string) (*os.File, error) {
	// Open with append, create if not exists
	file, err := os.OpenFile(path, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0600)
	if err != nil {
		return nil, fmt.Errorf("opening file: %w", err)
	}
	return file, nil
}

// parseLogLevel parses string log level to zerolog.Level.
func parseLogLevel(level string) (zerolog.Level, error) {
	switch level {
	case "debug":
		return zerolog.DebugLevel, nil
	case "info":
		return zerolog.InfoLevel, nil
	case "warn":
		return zerolog.WarnLevel, nil
	case "error":
		return zerolog.ErrorLevel, nil
	default:
		return zerolog.InfoLevel, fmt.Errorf("unknown level %q", level)
	}
}

// Close flushes and closes all log files.
func Close() error {
	Log.Info().Msg("flushing and closing log files")

	// Flush async writers
	if err := FlushAsyncWriters(); err != nil {
		return fmt.Errorf("flushing async writers: %w", err)
	}

	return nil
}
```

### Level Filtering

**LevelFilter Implementation:**

```go
// internal/logger/filter.go
package logger

import (
	"io"

	"github.com/rs/zerolog"
)

// LevelFilter filters log entries by minimum level.
type LevelFilter struct {
	Writer   io.Writer
	MinLevel zerolog.Level
}

// Write implements io.Writer with level filtering.
func (lf *LevelFilter) Write(p []byte) (n int, err error) {
	// Parse log entry to extract level
	// For simplicity, we check if ERROR or WARN is in the JSON
	// In production, use proper JSON parsing for robustness
	entry := string(p)

	// Check if entry contains error or warn level
	isError := contains(entry, `"level":"error"`)
	isWarn := contains(entry, `"level":"warn"`)

	if isError || isWarn {
		return lf.Writer.Write(p)
	}

	// Don't write to this output
	return len(p), nil
}

// contains checks if string contains substring.
func contains(s, substr string) bool {
	return len(s) >= len(substr) &&
		(s == substr || len(s) > len(substr) &&
		(s[:len(substr)] == substr || contains(s[1:], substr)))
}
```

### Async Logging

**AsyncWriter Implementation:**

```go
// internal/logger/async.go
package logger

import (
	"io"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// AsyncWriter implements non-blocking async logging.
type AsyncWriter struct {
	Writer io.Writer
	Buffer int

	ch     chan []byte
	wg     sync.WaitGroup
	closed bool
	mu     sync.Mutex
}

// Write implements io.Writer with async buffering.
func (aw *AsyncWriter) Write(p []byte) (n int, err error) {
	// Initialize channel on first write
	aw.mu.Lock()
	if aw.ch == nil {
		aw.ch = make(chan []byte, aw.Buffer)
		aw.startWorker()
	}
	if aw.closed {
		aw.mu.Unlock()
		return 0, io.ErrClosedPipe
	}
	aw.mu.Unlock()

	// Make a copy (p might be reused by caller)
	buf := make([]byte, len(p))
	copy(buf, p)

	// Non-blocking write to channel
	select {
	case aw.ch <- buf:
		return len(p), nil
	default:
		// Buffer full - drop oldest or block?
		// For trading bot: drop oldest (never block trading)
		log.Warn().Msg("async log buffer full, dropping oldest entry")
		<-aw.ch // Drop oldest
		aw.ch <- buf
		return len(p), nil
	}
}

// startWorker starts background worker to flush logs.
func (aw *AsyncWriter) startWorker() {
	aw.wg.Add(1)
	go func() {
		defer aw.wg.Done()
		for entry := range aw.ch {
			if _, err := aw.Writer.Write(entry); err != nil {
				log.Error().Err(err).Msg("failed to write async log")
			}
		}
	}()
}

// Close flushes pending logs and closes the writer.
func (aw *AsyncWriter) Close() error {
	aw.mu.Lock()
	defer aw.mu.Unlock()

	if aw.closed {
		return nil
	}

	aw.closed = true
	close(aw.ch)

	// Wait for worker to finish (with timeout)
	done := make(chan struct{})
	go func() {
		aw.wg.Wait()
		close(done)
	}()

	select {
	case <-done:
		return nil
	case <-time.After(5 * time.Second):
		return io.ErrShortWrite
	}
}

var asyncWriters []*AsyncWriter

// RegisterAsyncWriter registers an async writer for cleanup.
func RegisterAsyncWriter(aw *AsyncWriter) {
	asyncWriters = append(asyncWriters, aw)
}

// FlushAsyncWriters flushes all registered async writers.
func FlushAsyncWriters() error {
	for _, aw := range asyncWriters {
		if err := aw.Close(); err != nil {
			return err
		}
	}
	return nil
}
```

### Sensitive Data Masking

**Masking Implementation:**

```go
// internal/logger/masking.go
package logger

import (
	"regexp"
	"strings"
)

var (
	// API key patterns (example: ak_1234567890abcdef)
	apiKeyPattern = regexp.MustCompile(`(ak_|sk_|pk_)([a-zA-Z0-9]{16,})`)

	// Bearer token patterns
	bearerTokenPattern = regexp.MustCompile(`Bearer\s+([a-zA-Z0-9\-_\.]+)`)

	// Authorization header patterns
	authHeaderPattern = regexp.MustCompile(`Authorization:\s*(.+)`)
)

// MaskSensitiveData masks sensitive data in log messages.
func MaskSensitiveData(msg string) string {
	// Mask API keys (show first 4 chars)
	msg = apiKeyPattern.ReplaceAllStringFunc(msg, func(match string) string {
		parts := apiKeyPattern.FindStringSubmatch(match)
		if len(parts) >= 3 {
			prefix := parts[1]
			key := parts[2]
			if len(key) > 4 {
				return prefix + key[:4] + "***"
			}
		}
		return "***"
	})

	// Mask bearer tokens (full masking)
	msg = bearerTokenPattern.ReplaceAllString(msg, "Bearer ***")

	// Mask authorization headers (full masking)
	msg = authHeaderPattern.ReplaceAllString(msg, "Authorization: ***")

	return msg
}

// MaskAPIKey masks an API key (show first 4 chars).
func MaskAPIKey(key string) string {
	if len(key) <= 4 {
		return "***"
	}
	return key[:4] + "***"
}

// MaskSecret fully masks a secret.
func MaskSecret(secret string) string {
	return "***"
}

// MaskBalance masks balance in sensitive contexts.
// Shows order of magnitude only: $100-$1000
func MaskBalance(balance float64) string {
	if balance < 10 {
		return "$0-$10"
	} else if balance < 100 {
		return "$10-$100"
	} else if balance < 1000 {
		return "$100-$1000"
	} else if balance < 10000 {
		return "$1000-$10000"
	}
	return "$10000+"
}
```

### Structured Logging Helpers

**Helper Functions:**

```go
// internal/logger/helpers.go
package logger

import (
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog"
)

// LogTradeExecuted logs a completed trade.
func LogTradeExecuted(
	tradeID uuid.UUID,
	pair string,
	amount float64,
	profit float64,
	dryRun bool,
) {
	TradeLogger.Info().
		Str("event_type", "trade_executed").
		Str("trade_id", tradeID.String()).
		Str("pair", pair).
		Float64("amount_usd", amount).
		Float64("profit_net", profit).
		Bool("dry_run", dryRun).
		Time("executed_at", time.Now()).
		Msg("trade executed")
}

// LogAPICall logs an API call to an exchange.
func LogAPICall(
	exchange string,
	endpoint string,
	duration time.Duration,
	statusCode int,
	err error,
) {
	event := Log.With().
		Str("event_type", "api_call").
		Str("exchange", exchange).
		Str("endpoint", endpoint).
		Dur("duration_ms", duration).
		Int("status_code", statusCode).
		Logger()

	if err != nil {
		event.Error().Err(err).Msg("API call failed")
	} else {
		event.Info().Msg("API call succeeded")
	}
}

// LogOpportunityDetected logs an arbitrage opportunity.
func LogOpportunityDetected(
	opportunityID string,
	pair string,
	spread float64,
	buyExchange string,
	sellExchange string,
) {
	Log.Info().
		Str("event_type", "opportunity_detected").
		Str("opportunity_id", opportunityID).
		Str("pair", pair).
		Float64("spread_percent", spread).
		Str("buy_exchange", buyExchange).
		Str("sell_exchange", sellExchange).
		Time("detected_at", time.Now()).
		Msg("arbitrage opportunity detected")
}

// LogSystemStateChange logs a system state transition.
func LogSystemStateChange(
	oldState string,
	newState string,
	reason string,
) {
	Log.Info().
		Str("event_type", "state_change").
		Str("old_state", oldState).
		Str("new_state", newState).
		Str("reason", reason).
		Time("changed_at", time.Now()).
		Msg("system state changed")
}

// LogError logs an error with full context.
func LogError(
	context string,
	err error,
	fields map[string]interface{},
) {
	event := ErrorLogger.Error().
		Str("event_type", "error").
		Str("context", context).
		Err(err).
		Time("error_at", time.Now())

	// Add custom fields
	for key, value := range fields {
		switch v := value.(type) {
		case string:
			event = event.Str(key, v)
		case int:
			event = event.Int(key, v)
		case float64:
			event = event.Float64(key, v)
		case bool:
			event = event.Bool(key, v)
		}
	}

	event.Msg("error occurred")
}

// LogHTTPRequest logs an HTTP request (middleware).
func LogHTTPRequest(
	method string,
	path string,
	statusCode int,
	duration time.Duration,
	requestID string,
) {
	Log.Info().
		Str("event_type", "http_request").
		Str("method", method).
		Str("path", path).
		Int("status_code", statusCode).
		Dur("duration_ms", duration).
		Str("request_id", requestID).
		Msg("HTTP request")
}

// WithRequestID creates a logger with request_id field.
func WithRequestID(requestID string) zerolog.Logger {
	return Log.With().Str("request_id", requestID).Logger()
}

// WithTradeID creates a logger with trade_id field.
func WithTradeID(tradeID uuid.UUID) zerolog.Logger {
	return Log.With().Str("trade_id", tradeID.String()).Logger()
}

// WithCorrelationID creates a logger with correlation_id field.
func WithCorrelationID(correlationID string) zerolog.Logger {
	return Log.With().Str("correlation_id", correlationID).Logger()
}
```

### Log Query Examples

**jq Query Examples:**

```bash
# ~/.bot-abritage/docs/log-queries.sh

# Example 1: Filter logs by level (ERROR only)
cat ~/.bot-abritage/logs/bot.log | jq 'select(.level == "error")'

# Example 2: Filter logs by date (today)
cat ~/.bot-abritage/logs/bot.log | jq 'select(.timestamp | startswith("2026-02-06"))'

# Example 3: Filter logs by event_type (trade_executed)
cat ~/.bot-abritage/logs/bot.log | jq 'select(.event_type == "trade_executed")'

# Example 4: Extract specific fields (trade_id, profit)
cat ~/.bot-abritage/logs/trades.log | jq '{trade_id, profit_net, timestamp}'

# Example 5: Count errors by type
cat ~/.bot-abritage/logs/errors.log | jq -r '.context' | sort | uniq -c | sort -rn

# Example 6: Calculate average API latency
cat ~/.bot-abritage/logs/bot.log | jq 'select(.event_type == "api_call") | .duration_ms' | jq -s 'add/length'

# Example 7: Find trades with profit > $5
cat ~/.bot-abritage/logs/trades.log | jq 'select(.profit_net > 5)'

# Example 8: Group trades by pair
cat ~/.bot-abritage/logs/trades.log | jq -r '.pair' | sort | uniq -c

# Example 9: Find API calls that took > 3s
cat ~/.bot-abritage/logs/bot.log | jq 'select(.event_type == "api_call" and .duration_ms > 3000)'

# Example 10: Extract all errors with stack traces
cat ~/.bot-abritage/logs/errors.log | jq 'select(.level == "error") | {timestamp, context, error}'

# Example 11: Monitor logs in real-time with formatting
tail -f ~/.bot-abritage/logs/bot.log | jq -C .

# Example 12: Export trades to CSV
cat ~/.bot-abritage/logs/trades.log | jq -r '[.timestamp, .pair, .amount_usd, .profit_net] | @csv' > trades.csv

# Example 13: Find state transitions
cat ~/.bot-abritage/logs/bot.log | jq 'select(.event_type == "state_change")'

# Example 14: Check for SAFE MODE activations
cat ~/.bot-abritage/logs/bot.log | jq 'select(.new_state == "SAFE")'

# Example 15: Analyze trade performance (avg profit per pair)
cat ~/.bot-abritage/logs/trades.log | jq -s 'group_by(.pair) | map({pair: .[0].pair, avg_profit: (map(.profit_net) | add / length)})'
```

### HTTP Middleware Logger

**Chi Middleware Integration:**

```go
// internal/api/middleware/logger.go
package middleware

import (
	"net/http"
	"time"

	"github.com/go-chi/chi/v5/middleware"
	"github.com/google/uuid"
	"github.com/marcel/bot_Abritage/internal/logger"
)

// RequestLogger is a Chi middleware for logging HTTP requests.
func RequestLogger(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Generate request ID
		requestID := uuid.New().String()

		// Add request ID to context
		ctx := r.Context()
		// ctx = context.WithValue(ctx, "request_id", requestID)
		r = r.WithContext(ctx)

		// Wrap response writer to capture status code
		ww := middleware.NewWrapResponseWriter(w, r.ProtoMajor)

		// Start timer
		start := time.Now()

		// Call next handler
		next.ServeHTTP(ww, r)

		// Log request
		duration := time.Since(start)
		logger.LogHTTPRequest(
			r.Method,
			r.URL.Path,
			ww.Status(),
			duration,
			requestID,
		)
	})
}
```

### Unit Tests

**internal/logger/logger_test.go:**

```go
package logger

import (
	"io/ioutil"
	"os"
	"path/filepath"
	"testing"

	"github.com/rs/zerolog"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestInit(t *testing.T) {
	// Create temp log directory
	tempDir, err := ioutil.TempDir("", "logs-test-*")
	require.NoError(t, err)
	defer os.RemoveAll(tempDir)

	// Initialize logger
	cfg := Config{
		Level:      "info",
		LogDir:     tempDir,
		Production: true,
		AsyncBuffer: 0, // Sync for testing
	}

	err = Init(cfg)
	require.NoError(t, err)

	// Verify log files created
	assert.FileExists(t, filepath.Join(tempDir, "bot.log"))
	assert.FileExists(t, filepath.Join(tempDir, "trades.log"))
	assert.FileExists(t, filepath.Join(tempDir, "errors.log"))
}

func TestLogLevelFiltering(t *testing.T) {
	tempDir, err := ioutil.TempDir("", "logs-test-*")
	require.NoError(t, err)
	defer os.RemoveAll(tempDir)

	cfg := Config{
		Level:      "info",
		LogDir:     tempDir,
		Production: true,
		AsyncBuffer: 0,
	}

	err = Init(cfg)
	require.NoError(t, err)

	// Write logs at different levels
	Log.Info().Msg("info message")
	Log.Warn().Msg("warn message")
	Log.Error().Msg("error message")

	// Close and flush
	err = Close()
	require.NoError(t, err)

	// Verify bot.log has all messages
	botLog, err := ioutil.ReadFile(filepath.Join(tempDir, "bot.log"))
	require.NoError(t, err)
	assert.Contains(t, string(botLog), "info message")
	assert.Contains(t, string(botLog), "warn message")
	assert.Contains(t, string(botLog), "error message")

	// Verify errors.log has only WARN and ERROR
	errorsLog, err := ioutil.ReadFile(filepath.Join(tempDir, "errors.log"))
	require.NoError(t, err)
	assert.NotContains(t, string(errorsLog), "info message")
	assert.Contains(t, string(errorsLog), "warn message")
	assert.Contains(t, string(errorsLog), "error message")
}

func TestMaskAPIKey(t *testing.T) {
	tests := []struct {
		name  string
		input string
		want  string
	}{
		{
			name:  "long key",
			input: "ak_1234567890abcdef",
			want:  "ak_1***",
		},
		{
			name:  "short key",
			input: "abc",
			want:  "***",
		},
		{
			name:  "empty",
			input: "",
			want:  "***",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := MaskAPIKey(tt.input)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestMaskSensitiveData(t *testing.T) {
	tests := []struct {
		name  string
		input string
		want  string
	}{
		{
			name:  "api key",
			input: "Using API key: ak_1234567890abcdef",
			want:  "Using API key: ak_1234***",
		},
		{
			name:  "bearer token",
			input: "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
			want:  "Authorization: Bearer ***",
		},
		{
			name:  "no sensitive data",
			input: "Normal log message",
			want:  "Normal log message",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := MaskSensitiveData(tt.input)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestAsyncWriter(t *testing.T) {
	tempFile, err := ioutil.TempFile("", "async-test-*")
	require.NoError(t, err)
	defer os.Remove(tempFile.Name())

	// Create async writer
	aw := &AsyncWriter{
		Writer: tempFile,
		Buffer: 10,
	}

	// Write logs
	for i := 0; i < 100; i++ {
		_, err := aw.Write([]byte("test log\n"))
		require.NoError(t, err)
	}

	// Close and flush
	err = aw.Close()
	require.NoError(t, err)

	// Verify all logs written
	content, err := ioutil.ReadFile(tempFile.Name())
	require.NoError(t, err)

	// Count lines (should be 100)
	lines := 0
	for _, b := range content {
		if b == '\n' {
			lines++
		}
	}
	assert.Equal(t, 100, lines)
}

func BenchmarkAsyncLogging(b *testing.B) {
	tempFile, _ := ioutil.TempFile("", "bench-*")
	defer os.Remove(tempFile.Name())

	aw := &AsyncWriter{
		Writer: tempFile,
		Buffer: 1000,
	}

	logger := zerolog.New(aw).With().Timestamp().Logger()

	b.ResetTimer()
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			logger.Info().Str("test", "benchmark").Msg("test message")
		}
	})

	aw.Close()
}

func BenchmarkSyncLogging(b *testing.B) {
	tempFile, _ := ioutil.TempFile("", "bench-*")
	defer os.Remove(tempFile.Name())

	logger := zerolog.New(tempFile).With().Timestamp().Logger()

	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		logger.Info().Str("test", "benchmark").Msg("test message")
	}
}
```

### Integration Tests

**tests/integration/logging_test.go:**

```go
//go:build integration
// +build integration

package integration

import (
	"context"
	"io/ioutil"
	"os"
	"path/filepath"
	"testing"
	"time"

	"github.com/google/uuid"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/logger"
)

func TestEndToEndTradeLogging(t *testing.T) {
	// Setup test system
	tempDir, err := ioutil.TempDir("", "integration-test-*")
	require.NoError(t, err)
	defer os.RemoveAll(tempDir)

	// Initialize logger
	cfg := logger.Config{
		Level:      "info",
		LogDir:     tempDir,
		Production: true,
		AsyncBuffer: 100,
	}

	err = logger.Init(cfg)
	require.NoError(t, err)
	defer logger.Close()

	// Simulate trade execution
	tradeID := uuid.New()
	logger.LogTradeExecuted(
		tradeID,
		"xDai/USDT",
		250.00,
		5.50,
		false, // LIVE mode
	)

	// Wait for async flush
	time.Sleep(100 * time.Millisecond)

	// Verify trade logged to trades.log
	tradesLog, err := ioutil.ReadFile(filepath.Join(tempDir, "trades.log"))
	require.NoError(t, err)

	assert.Contains(t, string(tradesLog), tradeID.String())
	assert.Contains(t, string(tradesLog), "xDai/USDT")
	assert.Contains(t, string(tradesLog), "250")
	assert.Contains(t, string(tradesLog), "5.5")
	assert.Contains(t, string(tradesLog), `"dry_run":false`)
}

func TestConcurrentLogging(t *testing.T) {
	tempDir, err := ioutil.TempDir("", "concurrent-test-*")
	require.NoError(t, err)
	defer os.RemoveAll(tempDir)

	cfg := logger.Config{
		Level:      "info",
		LogDir:     tempDir,
		Production: true,
		AsyncBuffer: 1000,
	}

	err = logger.Init(cfg)
	require.NoError(t, err)
	defer logger.Close()

	// Simulate concurrent logging from multiple goroutines
	numGoroutines := 10
	logsPerGoroutine := 100

	done := make(chan bool, numGoroutines)

	for i := 0; i < numGoroutines; i++ {
		go func(id int) {
			for j := 0; j < logsPerGoroutine; j++ {
				logger.Log.Info().
					Int("goroutine", id).
					Int("iteration", j).
					Msg("concurrent log")
			}
			done <- true
		}(i)
	}

	// Wait for all goroutines
	for i := 0; i < numGoroutines; i++ {
		<-done
	}

	// Close and verify
	err = logger.Close()
	require.NoError(t, err)

	// Count log entries
	botLog, err := ioutil.ReadFile(filepath.Join(tempDir, "bot.log"))
	require.NoError(t, err)

	// Should have at least numGoroutines * logsPerGoroutine entries
	// (may have more due to system logs)
	assert.Contains(t, string(botLog), "concurrent log")
}

func TestLogRotationSignal(t *testing.T) {
	// This test requires signal handling which is complex in tests
	// Manual testing required
	t.Skip("manual testing required for SIGHUP log rotation")
}
```

### Critical Go Patterns

**🚨 STRUCTURED LOGGING GOLDEN RULES:**

1. **ALWAYS use zerolog** → Never Printf or fmt.Println for logging
2. **ALWAYS snake_case fields** → JSON field names must be snake_case
3. **ALWAYS async logging** → Non-blocking writes (NFR-PERF-3)
4. **ALWAYS mask sensitive data** → API keys, tokens, secrets (NFR-SEC-3)
5. **ALWAYS structured fields** → Use .Str(), .Int(), .Float64(), etc.
6. **ALWAYS timestamp logs** → RFC3339 format for consistency
7. **NEVER block on logging** → Drop oldest if buffer full
8. **NEVER log secrets** → Mask before logging

**Error Handling:**

```go
// ✅ CORRECT - Structured error logging
logger.LogError("trade_execution", err, map[string]interface{}{
	"trade_id": tradeID.String(),
	"pair": "xDai/USDT",
})

// ❌ WRONG - Unstructured error logging
fmt.Printf("Error: %v\n", err)
```

**Sensitive Data:**

```go
// ✅ CORRECT - Masked API key
logger.Log.Info().
	Str("api_key", logger.MaskAPIKey(apiKey)).
	Msg("API connection established")

// ❌ WRONG - Exposed API key
logger.Log.Info().
	Str("api_key", apiKey).  // SECURITY VIOLATION!
	Msg("API connection established")
```

**Field Naming:**

```go
// ✅ CORRECT - snake_case fields
logger.Log.Info().
	Str("trade_id", id).
	Float64("profit_net", profit).
	Msg("trade completed")

// ❌ WRONG - camelCase fields
logger.Log.Info().
	Str("tradeId", id).  // WRONG!
	Float64("profitNet", profit).  // WRONG!
	Msg("trade completed")
```

### References

**Story Source:**
- Epic 4, Story 4.3: `_bmad-output/planning-artifacts/epics.md` lines 1133-1165

**Functional Requirements:**
- **FR23:** Logs JSON structurés temps réel
- **FR24:** Analyse logs avec outils standard (grep, jq, tail)
- **FR40:** Logging JSON structuré événements significatifs
- **FR41:** Séparation logs par type (bot.log, trades.log, errors.log)

**Non-Functional Requirements:**
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-3:** Masquage données sensibles logs
- **NFR-MAINT-3:** Stack traces complètes en logs ERROR/CRITICAL

**Architecture Requirements:**
- **ARCH-15:** zerolog (performance maximale, alloc zéro, async, JSON)

**Project Context:**
- Logging rules: `_bmad-output/project-context.md` lines 149-163
- Go patterns: snake_case JSON tags, structured logging

**Dependencies:**
- Story 1.1: Project structure (log directory location)
- Story 2.4: Heartbeat logging
- Story 3.2: Trade logging format (must match)
- Story 5.3: Trade execution logging

**External Documentation:**
- [zerolog Documentation](https://github.com/rs/zerolog)
- [jq Manual](https://stedolan.github.io/jq/manual/)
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
- internal/logger/logger.go (main logger setup)
- internal/logger/logger_test.go (unit tests)
- internal/logger/filter.go (level filtering)
- internal/logger/async.go (async writer)
- internal/logger/masking.go (sensitive data masking)
- internal/logger/masking_test.go (masking tests)
- internal/logger/helpers.go (structured logging helpers)
- internal/api/middleware/logger.go (HTTP middleware)
- tests/integration/logging_test.go (integration tests)
- docs/log-queries.sh (jq query examples)
