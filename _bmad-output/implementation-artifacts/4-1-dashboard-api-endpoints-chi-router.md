# Story 4.1: Dashboard API Endpoints (Chi Router)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want HTTP API endpoints to retrieve bot status and data,
So that the dashboard can display real-time information.

## Acceptance Criteria

**Given** the bot daemon is running
**When** I query GET /health
**Then** returns JSON: {"status": "healthy", "uptime_seconds": 3600, "last_heartbeat": "2026-02-06T10:30:00Z"}

**Given** I want bot status
**When** I query GET /status
**Then** returns JSON with: state (RUNNING/PAUSED/SAFE), mode (dry-run/live), trades_today, capital_status

**Given** I want recent trades
**When** I query GET /trades?limit=10
**Then** returns JSON array of last 10 trades with: trade_id, timestamp, pair, profit_net, status

**Given** I want P&L summary
**When** I query GET /pnl?period=today
**Then** returns JSON: {"today": 45.50, "7days": 310.20, "30days": 1250.00}

**Given** I want active alerts
**When** I query GET /alerts
**Then** returns JSON array of unresolved incidents

**Given** no trades have been executed yet (empty database)
**When** I query GET /trades?limit=10
**Then** returns JSON: {"trades": [], "total": 0} (not an error, empty array OK)

**Given** no trades today
**When** I query GET /pnl?period=today
**Then** returns JSON: {"today": 0.00, "7days": 0.00, "30days": 0.00} (zeros acceptable)

**And** All endpoints require X-Bot-Auth-Token header
**And** All endpoints bind to 127.0.0.1:8080 only
**And** Error responses follow standard format: {"error": "message", "code": "ERROR_CODE"}
**And** Empty state responses (zero trades) are valid and non-error conditions

## Tasks / Subtasks

- [ ] Setup Chi router infrastructure (AC: #8)
  - [ ] Create `internal/api/router.go`
  - [ ] Initialize Chi router with standard middleware
  - [ ] Configure bind address (127.0.0.1:8080 ONLY)
  - [ ] Setup CORS for localhost only
  - [ ] Configure request logging middleware
  - [ ] Add recovery middleware (panic handling)
  - [ ] Setup timeout middleware (5s default)

- [ ] Implement authentication middleware (AC: #8)
  - [ ] Create `internal/api/middleware/auth.go`
  - [ ] Read X-Bot-Auth-Token header
  - [ ] Validate token against stored token (~/.bot-abritage/token)
  - [ ] Return 401 Unauthorized if invalid/missing
  - [ ] Log authentication attempts (success/failure)
  - [ ] Support token rotation in future (stub for now)

- [ ] Create error handling utilities (AC: #8)
  - [ ] Create `internal/api/errors.go`
  - [ ] Standard error response struct: {"error": "message", "code": "ERROR_CODE"}
  - [ ] Error codes: INVALID_TOKEN, NOT_FOUND, INTERNAL_ERROR, BAD_REQUEST
  - [ ] Helper functions: respondError, respondJSON
  - [ ] HTTP status code mapping (400, 401, 404, 500)
  - [ ] Error logging with context (request ID, path, method)

- [ ] Implement /health endpoint (AC: #1)
  - [ ] Create `internal/api/handlers/health.go`
  - [ ] Query last heartbeat from database
  - [ ] Calculate uptime from daemon start time
  - [ ] Return JSON: {"status": "healthy", "uptime_seconds": N, "last_heartbeat": "ISO8601"}
  - [ ] Return 200 OK if healthy
  - [ ] Return 503 Service Unavailable if heartbeat stale (>60s)
  - [ ] No authentication required for /health

- [ ] Implement /status endpoint (AC: #2)
  - [ ] Create `internal/api/handlers/status.go`
  - [ ] Query system_state table for current state
  - [ ] Return state: RUNNING, PAUSED, SAFE_MODE
  - [ ] Return mode: dry-run, paper, live
  - [ ] Query trades count for today from trades table
  - [ ] Calculate capital_status (total exposure, remaining capacity)
  - [ ] Return JSON with all status fields
  - [ ] Require authentication (X-Bot-Auth-Token)

- [ ] Implement /trades endpoint (AC: #3, #6)
  - [ ] Create `internal/api/handlers/trades.go`
  - [ ] Parse query parameter: limit (default: 10, max: 100)
  - [ ] Query trades table ordered by timestamp DESC
  - [ ] Return array of trades with: trade_id, timestamp, pair, profit_net, status
  - [ ] Handle empty state: return {"trades": [], "total": 0}
  - [ ] Support filtering by: dry_run, pair, date_range (future)
  - [ ] Require authentication

- [ ] Implement /pnl endpoint (AC: #4, #7)
  - [ ] Create `internal/api/handlers/pnl.go`
  - [ ] Parse query parameter: period (today, 7days, 30days)
  - [ ] Calculate P&L for today (sum profit_net where date=today)
  - [ ] Calculate P&L for 7 days (sum profit_net where date >= now-7d)
  - [ ] Calculate P&L for 30 days (sum profit_net where date >= now-30d)
  - [ ] Return JSON: {"today": 0.00, "7days": 0.00, "30days": 0.00}
  - [ ] Handle no trades: return zeros (not error)
  - [ ] Require authentication

- [ ] Implement /alerts endpoint (AC: #5)
  - [ ] Create `internal/api/handlers/alerts.go`
  - [ ] Query incidents table where resolved=false
  - [ ] Order by timestamp DESC
  - [ ] Return array of incidents with: incident_id, timestamp, severity, message
  - [ ] Handle no alerts: return empty array []
  - [ ] Support filtering by severity (critical, warning, info)
  - [ ] Require authentication

- [ ] Create API response models (AC: #1-#5)
  - [ ] Create `internal/api/models/responses.go`
  - [ ] HealthResponse struct
  - [ ] StatusResponse struct
  - [ ] TradeResponse struct (for /trades)
  - [ ] PnLResponse struct (for /pnl)
  - [ ] AlertResponse struct (for /alerts)
  - [ ] All structs with JSON tags (snake_case)

- [ ] Implement request/response logging (AC: #8)
  - [ ] Create `internal/api/middleware/logging.go`
  - [ ] Log incoming requests: method, path, remote_addr
  - [ ] Log response: status_code, duration, bytes_written
  - [ ] Use structured logging (zerolog)
  - [ ] Generate request_id for tracing
  - [ ] Include request_id in all logs for request lifetime

- [ ] Create API server lifecycle management
  - [ ] Create `internal/api/server.go`
  - [ ] Initialize HTTP server with Chi router
  - [ ] Graceful shutdown support (handle SIGTERM, SIGINT)
  - [ ] Timeout for graceful shutdown (30s)
  - [ ] Log server start/stop events
  - [ ] Support systemd readiness notification (sd_notify)

- [ ] Implement comprehensive unit tests
  - [ ] Test health endpoint (healthy, stale heartbeat)
  - [ ] Test status endpoint (all states, modes)
  - [ ] Test trades endpoint (empty, multiple, limit param)
  - [ ] Test pnl endpoint (today, 7days, 30days, no trades)
  - [ ] Test alerts endpoint (empty, multiple, filtering)
  - [ ] Test authentication middleware (valid, invalid, missing token)
  - [ ] Test error responses (401, 404, 500)

- [ ] Create integration tests
  - [ ] Test full request flow (auth → handler → response)
  - [ ] Test empty database state (all endpoints)
  - [ ] Test with populated database
  - [ ] Test concurrent requests (race conditions)
  - [ ] Test graceful shutdown (requests in flight)
  - [ ] Test localhost-only binding (reject external IPs)

- [ ] Update documentation
  - [ ] Document API endpoints (request/response formats)
  - [ ] Document authentication mechanism
  - [ ] Document error codes and meanings
  - [ ] Create API usage examples (curl commands)
  - [ ] Document empty state behavior
  - [ ] Add troubleshooting guide

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements HTTP API endpoints for dashboard:
- **FR17-FR21:** Dashboard web status global, trades, P&L, alertes, config
- **FR25:** Health check endpoint `/health`
- **FR26-FR27:** Statut complet via commande CLI (uses API)
- **ARCH-4:** API Framework Chi v5.1+ (router minimaliste, 100% compatible net/http)
- **ARCH-9:** Authentication CLI-Backend (Token Statique, HTTP Header validation)
- **ARCH-11:** API Error Handling (HTTP Status Codes + JSON Error Body Simple)
- **NFR-SEC-2:** Token auth ≥32 chars random pour CLI-Backend
- **NFR-SEC-4:** Bind 127.0.0.1 uniquement (jamais expose externe)
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s

See: `_bmad-output/planning-artifacts/epics.md` lines 1036-1083 for Epic 4 Story 4.1 details.

### Chi Router Setup

**Chi Router Patterns (v5.1+):**

Chi uses `{param}` syntax (NOT Express.js `:param` syntax). This is critical for Go compatibility.

```go
// internal/api/router.go
package api

import (
	"context"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/api/handlers"
	apimiddleware "github.com/marcel/bot_Abritage/internal/api/middleware"
)

// Server represents the HTTP API server.
type Server struct {
	router     *chi.Mux
	httpServer *http.Server
	handlers   *handlers.Handlers
}

// NewServer creates a new API server.
func NewServer(handlers *handlers.Handlers) *Server {
	s := &Server{
		router:   chi.NewRouter(),
		handlers: handlers,
	}

	s.setupMiddleware()
	s.setupRoutes()

	return s
}

// setupMiddleware configures Chi middleware stack.
func (s *Server) setupMiddleware() {
	// CRITICAL: Middleware order matters
	// 1. Recovery (must be first - catch panics)
	s.router.Use(middleware.Recoverer)

	// 2. Request ID (for tracing)
	s.router.Use(middleware.RequestID)

	// 3. Real IP (for logging)
	s.router.Use(middleware.RealIP)

	// 4. Logging (custom structured logger)
	s.router.Use(apimiddleware.StructuredLogger)

	// 5. Timeout (5s default)
	s.router.Use(middleware.Timeout(5 * time.Second))

	// 6. Compress (gzip responses)
	s.router.Use(middleware.Compress(5))
}

// setupRoutes configures API routes.
func (s *Server) setupRoutes() {
	// Public routes (no authentication)
	s.router.Get("/health", s.handlers.Health)

	// Protected routes (require authentication)
	s.router.Group(func(r chi.Router) {
		// Authentication middleware
		r.Use(apimiddleware.AuthMiddleware)

		// Bot status
		r.Get("/api/status", s.handlers.GetStatus)

		// Trades
		r.Get("/api/trades", s.handlers.GetTrades)

		// P&L summary
		r.Get("/api/pnl", s.handlers.GetPnL)

		// Active alerts
		r.Get("/api/alerts", s.handlers.GetAlerts)
	})

	// Debug routes (development only)
	if os.Getenv("ENVIRONMENT") == "development" {
		s.router.Mount("/debug", middleware.Profiler())
	}
}

// Start starts the HTTP server.
// CRITICAL: Binds to 127.0.0.1:8080 ONLY (never 0.0.0.0)
func (s *Server) Start(port int) error {
	// CRITICAL: Bind to localhost ONLY (NFR-SEC-4)
	addr := fmt.Sprintf("127.0.0.1:%d", port)

	s.httpServer = &http.Server{
		Addr:              addr,
		Handler:           s.router,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
		ReadHeaderTimeout: 5 * time.Second,
	}

	log.Info().
		Str("addr", addr).
		Msg("starting HTTP API server")

	// Start server in goroutine
	go func() {
		if err := s.httpServer.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatal().Err(err).Msg("HTTP server failed")
		}
	}()

	log.Info().Msg("HTTP API server started successfully")

	return nil
}

// Shutdown gracefully shuts down the HTTP server.
func (s *Server) Shutdown(ctx context.Context) error {
	log.Info().Msg("shutting down HTTP API server")

	// Graceful shutdown with timeout
	shutdownCtx, cancel := context.WithTimeout(ctx, 30*time.Second)
	defer cancel()

	if err := s.httpServer.Shutdown(shutdownCtx); err != nil {
		return fmt.Errorf("HTTP server shutdown: %w", err)
	}

	log.Info().Msg("HTTP API server shut down successfully")
	return nil
}

// WaitForShutdown blocks until shutdown signal received.
func (s *Server) WaitForShutdown() {
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM, syscall.SIGINT)

	sig := <-sigChan
	log.Info().
		Str("signal", sig.String()).
		Msg("shutdown signal received")

	ctx := context.Background()
	if err := s.Shutdown(ctx); err != nil {
		log.Error().Err(err).Msg("error during shutdown")
	}
}
```

### Authentication Middleware

**Token-Based Authentication:**

```go
// internal/api/middleware/auth.go
package middleware

import (
	"context"
	"net/http"
	"os"
	"path/filepath"
	"strings"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/rs/zerolog/log"
)

const (
	// AuthHeaderName is the HTTP header name for authentication token.
	AuthHeaderName = "X-Bot-Auth-Token"

	// ContextKeyRequestID is the context key for request ID.
	ContextKeyRequestID = "request_id"
)

// AuthMiddleware validates the authentication token.
// CRITICAL: All API endpoints (except /health) require authentication.
func AuthMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Extract token from header
		token := r.Header.Get(AuthHeaderName)
		if token == "" {
			log.Warn().
				Str("path", r.URL.Path).
				Str("remote_addr", r.RemoteAddr).
				Msg("authentication failed: missing token")

			api.RespondError(w, r, http.StatusUnauthorized, api.ErrCodeInvalidToken, "missing authentication token")
			return
		}

		// Validate token
		validToken, err := loadAuthToken()
		if err != nil {
			log.Error().Err(err).Msg("failed to load auth token")
			api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "authentication system error")
			return
		}

		// Compare tokens (constant-time comparison)
		if !secureCompare(token, validToken) {
			log.Warn().
				Str("path", r.URL.Path).
				Str("remote_addr", r.RemoteAddr).
				Msg("authentication failed: invalid token")

			api.RespondError(w, r, http.StatusUnauthorized, api.ErrCodeInvalidToken, "invalid authentication token")
			return
		}

		// Token valid - proceed to handler
		log.Debug().
			Str("path", r.URL.Path).
			Msg("authentication successful")

		next.ServeHTTP(w, r)
	})
}

// loadAuthToken loads the authentication token from file.
func loadAuthToken() (string, error) {
	homeDir, err := os.UserHomeDir()
	if err != nil {
		return "", fmt.Errorf("getting home directory: %w", err)
	}

	tokenPath := filepath.Join(homeDir, ".bot-abritage", "token")
	tokenBytes, err := os.ReadFile(tokenPath)
	if err != nil {
		return "", fmt.Errorf("reading token file: %w", err)
	}

	// Trim whitespace
	token := strings.TrimSpace(string(tokenBytes))
	if token == "" {
		return "", fmt.Errorf("token file is empty")
	}

	return token, nil
}

// secureCompare performs constant-time string comparison.
// CRITICAL: Prevents timing attacks on token validation.
func secureCompare(a, b string) bool {
	if len(a) != len(b) {
		return false
	}

	result := 0
	for i := 0; i < len(a); i++ {
		result |= int(a[i]) ^ int(b[i])
	}

	return result == 0
}
```

### Error Handling

**Standard Error Responses:**

```go
// internal/api/errors.go
package api

import (
	"encoding/json"
	"net/http"

	"github.com/go-chi/chi/v5/middleware"
	"github.com/rs/zerolog/log"
)

// Error codes
const (
	ErrCodeInvalidToken   = "INVALID_TOKEN"
	ErrCodeNotFound       = "NOT_FOUND"
	ErrCodeBadRequest     = "BAD_REQUEST"
	ErrCodeInternalError  = "INTERNAL_ERROR"
	ErrCodeServiceUnavailable = "SERVICE_UNAVAILABLE"
)

// ErrorResponse represents a standard API error response.
type ErrorResponse struct {
	Error string `json:"error"`
	Code  string `json:"code"`
	RequestID string `json:"request_id,omitempty"`
}

// RespondError sends a standard error response.
func RespondError(w http.ResponseWriter, r *http.Request, status int, code, message string) {
	// Get request ID from context
	requestID := middleware.GetReqID(r.Context())

	errResp := ErrorResponse{
		Error: message,
		Code:  code,
		RequestID: requestID,
	}

	// Log error
	log.Error().
		Int("status", status).
		Str("code", code).
		Str("message", message).
		Str("request_id", requestID).
		Str("path", r.URL.Path).
		Msg("API error response")

	// Send response
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(errResp)
}

// RespondJSON sends a standard JSON response.
func RespondJSON(w http.ResponseWriter, r *http.Request, status int, data interface{}) {
	// Get request ID from context
	requestID := middleware.GetReqID(r.Context())

	// Log response
	log.Debug().
		Int("status", status).
		Str("request_id", requestID).
		Str("path", r.URL.Path).
		Msg("API success response")

	// Send response
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(data)
}
```

### API Response Models

**Response Structs:**

```go
// internal/api/models/responses.go
package models

import "time"

// HealthResponse represents /health endpoint response.
type HealthResponse struct {
	Status         string    `json:"status"` // "healthy" | "degraded" | "unhealthy"
	UptimeSeconds  int64     `json:"uptime_seconds"`
	LastHeartbeat  time.Time `json:"last_heartbeat"`
}

// StatusResponse represents /api/status endpoint response.
type StatusResponse struct {
	State          string  `json:"state"` // "RUNNING" | "PAUSED" | "SAFE_MODE"
	Mode           string  `json:"mode"`  // "dry-run" | "paper" | "live"
	TradesToday    int     `json:"trades_today"`
	CapitalStatus  CapitalStatus `json:"capital_status"`
	Uptime         int64   `json:"uptime_seconds"`
	LastHeartbeat  time.Time `json:"last_heartbeat"`
}

// CapitalStatus represents capital allocation status.
type CapitalStatus struct {
	TotalExposureUSD     float64 `json:"total_exposure_usd"`
	MaxExposureUSD       float64 `json:"max_exposure_usd"`
	RemainingCapacityUSD float64 `json:"remaining_capacity_usd"`
	UtilizationPercent   float64 `json:"utilization_percent"`
}

// TradeResponse represents a single trade in /api/trades response.
type TradeResponse struct {
	TradeID    string    `json:"trade_id"`
	Timestamp  time.Time `json:"timestamp"`
	Pair       string    `json:"pair"`
	Mode       string    `json:"mode"` // "dry-run" | "paper" | "live"
	DryRun     bool      `json:"dry_run"`
	ProfitNet  float64   `json:"profit_net"`
	Status     string    `json:"status"` // "simulated" | "completed" | "failed"
}

// TradesResponse represents /api/trades endpoint response.
type TradesResponse struct {
	Trades []TradeResponse `json:"trades"`
	Total  int             `json:"total"`
}

// PnLResponse represents /api/pnl endpoint response.
type PnLResponse struct {
	Today    float64 `json:"today"`
	SevenDays float64 `json:"7days"`
	ThirtyDays float64 `json:"30days"`
}

// AlertResponse represents a single alert in /api/alerts response.
type AlertResponse struct {
	IncidentID string    `json:"incident_id"`
	Timestamp  time.Time `json:"timestamp"`
	Severity   string    `json:"severity"` // "critical" | "warning" | "info"
	Message    string    `json:"message"`
	Source     string    `json:"source"`
}

// AlertsResponse represents /api/alerts endpoint response.
type AlertsResponse struct {
	Alerts []AlertResponse `json:"alerts"`
	Total  int             `json:"total"`
}
```

### Health Endpoint Handler

**Health Check Implementation:**

```go
// internal/api/handlers/health.go
package handlers

import (
	"database/sql"
	"net/http"
	"time"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/models"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

const (
	// HeartbeatStaleThreshold is the time after which heartbeat is considered stale.
	HeartbeatStaleThreshold = 60 * time.Second
)

// Health handles GET /health requests.
// No authentication required (public endpoint).
func (h *Handlers) Health(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// Query last heartbeat from database
	heartbeat, err := h.queries.GetLastHeartbeat(ctx)
	if err != nil {
		if err == sql.ErrNoRows {
			// No heartbeat yet - bot just started
			resp := models.HealthResponse{
				Status:        "healthy",
				UptimeSeconds: 0,
				LastHeartbeat: time.Time{}, // Zero time
			}
			api.RespondJSON(w, r, http.StatusOK, resp)
			return
		}

		log.Error().Err(err).Msg("failed to get last heartbeat")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to check health")
		return
	}

	// Calculate time since last heartbeat
	timeSinceHeartbeat := time.Since(heartbeat.Timestamp)

	// Determine health status
	status := "healthy"
	httpStatus := http.StatusOK

	if timeSinceHeartbeat > HeartbeatStaleThreshold {
		status = "unhealthy"
		httpStatus = http.StatusServiceUnavailable
		log.Warn().
			Dur("time_since_heartbeat", timeSinceHeartbeat).
			Msg("heartbeat is stale - bot may be frozen")
	}

	// Calculate uptime
	uptime := heartbeat.UptimeSeconds

	resp := models.HealthResponse{
		Status:        status,
		UptimeSeconds: uptime,
		LastHeartbeat: heartbeat.Timestamp,
	}

	api.RespondJSON(w, r, httpStatus, resp)
}
```

### Status Endpoint Handler

**Bot Status Implementation:**

```go
// internal/api/handlers/status.go
package handlers

import (
	"database/sql"
	"net/http"
	"time"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/models"
	"github.com/rs/zerolog/log"
)

// GetStatus handles GET /api/status requests.
// Requires authentication.
func (h *Handlers) GetStatus(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// Query system state
	systemState, err := h.queries.GetSystemState(ctx)
	if err != nil {
		if err == sql.ErrNoRows {
			// No system state yet - return default
			resp := models.StatusResponse{
				State:         "PAUSED", // Default state for safety
				Mode:          "dry-run",
				TradesToday:   0,
				CapitalStatus: models.CapitalStatus{},
				UptimeSeconds: 0,
				LastHeartbeat: time.Time{},
			}
			api.RespondJSON(w, r, http.StatusOK, resp)
			return
		}

		log.Error().Err(err).Msg("failed to get system state")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to get status")
		return
	}

	// Query trades count for today
	tradesToday, err := h.getTradesToday(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to get trades today count")
		// Continue with zero - not critical
		tradesToday = 0
	}

	// Query last heartbeat
	heartbeat, err := h.queries.GetLastHeartbeat(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to get last heartbeat")
		// Continue with zero heartbeat - not critical
	}

	// Calculate capital status
	capitalStatus := h.calculateCapitalStatus(ctx, systemState)

	resp := models.StatusResponse{
		State:          systemState.State,
		Mode:           systemState.Mode,
		TradesToday:    tradesToday,
		CapitalStatus:  capitalStatus,
		UptimeSeconds:  heartbeat.UptimeSeconds,
		LastHeartbeat:  heartbeat.Timestamp,
	}

	api.RespondJSON(w, r, http.StatusOK, resp)
}

// getTradesToday queries the count of trades executed today.
func (h *Handlers) getTradesToday(ctx context.Context) (int, error) {
	// Get start of today (midnight UTC)
	now := time.Now().UTC()
	todayStart := time.Date(now.Year(), now.Month(), now.Day(), 0, 0, 0, 0, time.UTC)

	count, err := h.queries.GetTradesCountSince(ctx, todayStart)
	if err != nil {
		return 0, fmt.Errorf("querying trades count: %w", err)
	}

	return int(count), nil
}

// calculateCapitalStatus calculates capital allocation status.
func (h *Handlers) calculateCapitalStatus(ctx context.Context, state storage.SystemState) models.CapitalStatus {
	// Query total exposure (sum of active trade amounts)
	totalExposure, err := h.queries.GetTotalActiveExposure(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to get total exposure")
		totalExposure = 0
	}

	// Get max exposure from config (stored in system_state)
	maxExposure := state.MaxTotalExposureUsd

	// Calculate remaining capacity
	remaining := maxExposure - totalExposure
	if remaining < 0 {
		remaining = 0
	}

	// Calculate utilization percentage
	utilization := 0.0
	if maxExposure > 0 {
		utilization = (totalExposure / maxExposure) * 100
	}

	return models.CapitalStatus{
		TotalExposureUSD:     totalExposure,
		MaxExposureUSD:       maxExposure,
		RemainingCapacityUSD: remaining,
		UtilizationPercent:   utilization,
	}
}
```

### Trades Endpoint Handler

**Trades Query Implementation:**

```go
// internal/api/handlers/trades.go
package handlers

import (
	"net/http"
	"strconv"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/models"
	"github.com/rs/zerolog/log"
)

const (
	// DefaultTradesLimit is the default number of trades to return.
	DefaultTradesLimit = 10

	// MaxTradesLimit is the maximum number of trades to return.
	MaxTradesLimit = 100
)

// GetTrades handles GET /api/trades requests.
// Requires authentication.
func (h *Handlers) GetTrades(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// Parse limit query parameter
	limitStr := r.URL.Query().Get("limit")
	limit := DefaultTradesLimit

	if limitStr != "" {
		parsedLimit, err := strconv.Atoi(limitStr)
		if err != nil {
			api.RespondError(w, r, http.StatusBadRequest, api.ErrCodeBadRequest, "invalid limit parameter")
			return
		}

		// Validate limit range
		if parsedLimit < 1 {
			limit = 1
		} else if parsedLimit > MaxTradesLimit {
			limit = MaxTradesLimit
		} else {
			limit = parsedLimit
		}
	}

	// Query trades from database
	dbTrades, err := h.queries.ListTrades(ctx, int64(limit))
	if err != nil {
		log.Error().Err(err).Msg("failed to list trades")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to retrieve trades")
		return
	}

	// Convert to response models
	trades := make([]models.TradeResponse, len(dbTrades))
	for i, dbTrade := range dbTrades {
		trades[i] = models.TradeResponse{
			TradeID:   dbTrade.TradeID,
			Timestamp: dbTrade.Timestamp,
			Pair:      dbTrade.Pair,
			Mode:      dbTrade.Mode,
			DryRun:    dbTrade.DryRun,
			ProfitNet: dbTrade.ActualNetProfit.Float64, // Use actual for live, simulated for dry-run
			Status:    dbTrade.Status.String,
		}

		// Use simulated profit for dry-run trades
		if dbTrade.DryRun {
			trades[i].ProfitNet = dbTrade.SimulatedNetProfit.Float64
		}
	}

	resp := models.TradesResponse{
		Trades: trades,
		Total:  len(trades),
	}

	// CRITICAL: Empty state is valid (not an error)
	api.RespondJSON(w, r, http.StatusOK, resp)
}
```

### P&L Endpoint Handler

**P&L Calculation Implementation:**

```go
// internal/api/handlers/pnl.go
package handlers

import (
	"database/sql"
	"net/http"
	"time"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/models"
	"github.com/rs/zerolog/log"
)

// GetPnL handles GET /api/pnl requests.
// Requires authentication.
func (h *Handlers) GetPnL(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	now := time.Now().UTC()

	// Calculate today's P&L (from midnight UTC to now)
	todayStart := time.Date(now.Year(), now.Month(), now.Day(), 0, 0, 0, 0, time.UTC)
	pnlToday, err := h.queries.GetPnLSince(ctx, todayStart)
	if err != nil && err != sql.ErrNoRows {
		log.Error().Err(err).Msg("failed to get today's P&L")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to calculate P&L")
		return
	}

	// Calculate 7-day P&L
	sevenDaysAgo := now.AddDate(0, 0, -7)
	pnl7Days, err := h.queries.GetPnLSince(ctx, sevenDaysAgo)
	if err != nil && err != sql.ErrNoRows {
		log.Error().Err(err).Msg("failed to get 7-day P&L")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to calculate P&L")
		return
	}

	// Calculate 30-day P&L
	thirtyDaysAgo := now.AddDate(0, 0, -30)
	pnl30Days, err := h.queries.GetPnLSince(ctx, thirtyDaysAgo)
	if err != nil && err != sql.ErrNoRows {
		log.Error().Err(err).Msg("failed to get 30-day P&L")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to calculate P&L")
		return
	}

	resp := models.PnLResponse{
		Today:      pnlToday,
		SevenDays:  pnl7Days,
		ThirtyDays: pnl30Days,
	}

	// CRITICAL: Zero P&L is valid (not an error)
	api.RespondJSON(w, r, http.StatusOK, resp)
}
```

### Alerts Endpoint Handler

**Alerts Query Implementation:**

```go
// internal/api/handlers/alerts.go
package handlers

import (
	"net/http"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/models"
	"github.com/rs/zerolog/log"
)

// GetAlerts handles GET /api/alerts requests.
// Requires authentication.
func (h *Handlers) GetAlerts(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// Query unresolved incidents
	dbIncidents, err := h.queries.GetUnresolvedIncidents(ctx)
	if err != nil {
		log.Error().Err(err).Msg("failed to get unresolved incidents")
		api.RespondError(w, r, http.StatusInternalServerError, api.ErrCodeInternalError, "failed to retrieve alerts")
		return
	}

	// Convert to response models
	alerts := make([]models.AlertResponse, len(dbIncidents))
	for i, dbIncident := range dbIncidents {
		alerts[i] = models.AlertResponse{
			IncidentID: dbIncident.ID.String(),
			Timestamp:  dbIncident.CreatedAt,
			Severity:   dbIncident.Level,
			Message:    dbIncident.Message,
			Source:     dbIncident.Source,
		}
	}

	resp := models.AlertsResponse{
		Alerts: alerts,
		Total:  len(alerts),
	}

	// CRITICAL: Empty alerts is valid (not an error)
	api.RespondJSON(w, r, http.StatusOK, resp)
}
```

### Handlers Initialization

**Handlers Struct:**

```go
// internal/api/handlers/handlers.go
package handlers

import (
	"github.com/marcel/bot_Abritage/internal/storage"
)

// Handlers contains all HTTP handlers.
type Handlers struct {
	queries *storage.Queries
}

// NewHandlers creates a new handlers instance.
func NewHandlers(queries *storage.Queries) *Handlers {
	return &Handlers{
		queries: queries,
	}
}
```

### sqlc Queries for API

**queries/api.sql:**

```sql
-- name: GetLastHeartbeat :one
SELECT * FROM heartbeats
ORDER BY timestamp DESC
LIMIT 1;

-- name: GetSystemState :one
SELECT * FROM system_state
LIMIT 1;

-- name: GetTradesCountSince :one
SELECT COUNT(*) FROM trades
WHERE timestamp >= ?;

-- name: GetTotalActiveExposure :one
SELECT COALESCE(SUM(would_buy_amount), 0) as total_exposure
FROM trades
WHERE status = 'pending' OR status = 'in_progress';

-- name: ListTrades :many
SELECT * FROM trades
ORDER BY timestamp DESC
LIMIT ?;

-- name: GetPnLSince :one
SELECT COALESCE(SUM(
  CASE
    WHEN dry_run = true THEN simulated_net_profit
    ELSE actual_net_profit
  END
), 0) as total_pnl
FROM trades
WHERE timestamp >= ?
AND status IN ('simulated', 'completed');

-- name: GetUnresolvedIncidents :many
SELECT * FROM incidents
WHERE resolved = false
ORDER BY created_at DESC;
```

### Structured Logging Middleware

**Request/Response Logging:**

```go
// internal/api/middleware/logging.go
package middleware

import (
	"net/http"
	"time"

	"github.com/go-chi/chi/v5/middleware"
	"github.com/rs/zerolog/log"
)

// StructuredLogger logs HTTP requests with structured logging.
func StructuredLogger(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()

		// Wrap response writer to capture status code
		ww := middleware.NewWrapResponseWriter(w, r.ProtoMajor)

		// Get request ID
		requestID := middleware.GetReqID(r.Context())

		// Log request
		log.Info().
			Str("request_id", requestID).
			Str("method", r.Method).
			Str("path", r.URL.Path).
			Str("remote_addr", r.RemoteAddr).
			Msg("incoming request")

		// Call next handler
		next.ServeHTTP(ww, r)

		// Log response
		duration := time.Since(start)

		log.Info().
			Str("request_id", requestID).
			Str("method", r.Method).
			Str("path", r.URL.Path).
			Int("status", ww.Status()).
			Int("bytes_written", ww.BytesWritten()).
			Dur("duration_ms", duration).
			Msg("response sent")
	})
}
```

### Unit Tests

**internal/api/handlers/health_test.go:**

```go
package handlers

import (
	"net/http"
	"net/http/httptest"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/storage"
)

func TestHealth_Healthy(t *testing.T) {
	// Setup test database with recent heartbeat
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	// Insert recent heartbeat
	err := queries.CreateHeartbeat(context.Background(), storage.CreateHeartbeatParams{
		Timestamp:     time.Now(),
		UptimeSeconds: 3600,
	})
	require.NoError(t, err)

	// Create request
	req := httptest.NewRequest(http.MethodGet, "/health", nil)
	w := httptest.NewRecorder()

	// Call handler
	handlers.Health(w, req)

	// Assert response
	assert.Equal(t, http.StatusOK, w.Code)

	var resp models.HealthResponse
	err = json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, "healthy", resp.Status)
	assert.Equal(t, int64(3600), resp.UptimeSeconds)
	assert.False(t, resp.LastHeartbeat.IsZero())
}

func TestHealth_StaleHeartbeat(t *testing.T) {
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	// Insert stale heartbeat (2 minutes ago)
	staleTime := time.Now().Add(-2 * time.Minute)
	err := queries.CreateHeartbeat(context.Background(), storage.CreateHeartbeatParams{
		Timestamp:     staleTime,
		UptimeSeconds: 3600,
	})
	require.NoError(t, err)

	req := httptest.NewRequest(http.MethodGet, "/health", nil)
	w := httptest.NewRecorder()

	handlers.Health(w, req)

	// Expect 503 Service Unavailable
	assert.Equal(t, http.StatusServiceUnavailable, w.Code)

	var resp models.HealthResponse
	err = json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, "unhealthy", resp.Status)
}

func TestHealth_NoHeartbeat(t *testing.T) {
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	// No heartbeat in database (bot just started)
	req := httptest.NewRequest(http.MethodGet, "/health", nil)
	w := httptest.NewRecorder()

	handlers.Health(w, req)

	assert.Equal(t, http.StatusOK, w.Code)

	var resp models.HealthResponse
	err := json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, "healthy", resp.Status)
	assert.Equal(t, int64(0), resp.UptimeSeconds)
	assert.True(t, resp.LastHeartbeat.IsZero())
}
```

**internal/api/handlers/trades_test.go:**

```go
package handlers

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestGetTrades_EmptyDatabase(t *testing.T) {
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	req := httptest.NewRequest(http.MethodGet, "/api/trades?limit=10", nil)
	w := httptest.NewRecorder()

	handlers.GetTrades(w, req)

	assert.Equal(t, http.StatusOK, w.Code)

	var resp models.TradesResponse
	err := json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	// CRITICAL: Empty state is valid (not an error)
	assert.Equal(t, 0, resp.Total)
	assert.Empty(t, resp.Trades)
}

func TestGetTrades_WithTrades(t *testing.T) {
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	// Insert test trades
	createTestTrades(t, queries, 5)

	req := httptest.NewRequest(http.MethodGet, "/api/trades?limit=10", nil)
	w := httptest.NewRecorder()

	handlers.GetTrades(w, req)

	assert.Equal(t, http.StatusOK, w.Code)

	var resp models.TradesResponse
	err := json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, 5, resp.Total)
	assert.Len(t, resp.Trades, 5)
}

func TestGetTrades_LimitParameter(t *testing.T) {
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	// Insert 20 test trades
	createTestTrades(t, queries, 20)

	// Request only 5
	req := httptest.NewRequest(http.MethodGet, "/api/trades?limit=5", nil)
	w := httptest.NewRecorder()

	handlers.GetTrades(w, req)

	var resp models.TradesResponse
	err := json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, 5, resp.Total)
	assert.Len(t, resp.Trades, 5)
}

func TestGetTrades_InvalidLimit(t *testing.T) {
	queries := setupTestQueries(t)
	handlers := NewHandlers(queries)

	req := httptest.NewRequest(http.MethodGet, "/api/trades?limit=invalid", nil)
	w := httptest.NewRecorder()

	handlers.GetTrades(w, req)

	assert.Equal(t, http.StatusBadRequest, w.Code)

	var resp api.ErrorResponse
	err := json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, api.ErrCodeBadRequest, resp.Code)
}
```

**internal/api/middleware/auth_test.go:**

```go
package middleware

import (
	"net/http"
	"net/http/httptest"
	"os"
	"path/filepath"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestAuthMiddleware_ValidToken(t *testing.T) {
	// Setup test token file
	tokenDir := t.TempDir()
	tokenPath := filepath.Join(tokenDir, "token")
	testToken := "test-token-12345678901234567890"
	err := os.WriteFile(tokenPath, []byte(testToken), 0600)
	require.NoError(t, err)

	// Override home directory
	oldHome := os.Getenv("HOME")
	os.Setenv("HOME", tokenDir)
	defer os.Setenv("HOME", oldHome)

	// Create test handler
	handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		w.Write([]byte("OK"))
	})

	// Wrap with auth middleware
	authHandler := AuthMiddleware(handler)

	// Create request with valid token
	req := httptest.NewRequest(http.MethodGet, "/api/status", nil)
	req.Header.Set(AuthHeaderName, testToken)
	w := httptest.NewRecorder()

	authHandler.ServeHTTP(w, req)

	assert.Equal(t, http.StatusOK, w.Code)
	assert.Equal(t, "OK", w.Body.String())
}

func TestAuthMiddleware_InvalidToken(t *testing.T) {
	// Setup test token file
	tokenDir := t.TempDir()
	tokenPath := filepath.Join(tokenDir, "token")
	validToken := "test-token-12345678901234567890"
	err := os.WriteFile(tokenPath, []byte(validToken), 0600)
	require.NoError(t, err)

	oldHome := os.Getenv("HOME")
	os.Setenv("HOME", tokenDir)
	defer os.Setenv("HOME", oldHome)

	handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
	})

	authHandler := AuthMiddleware(handler)

	// Request with invalid token
	req := httptest.NewRequest(http.MethodGet, "/api/status", nil)
	req.Header.Set(AuthHeaderName, "invalid-token")
	w := httptest.NewRecorder()

	authHandler.ServeHTTP(w, req)

	assert.Equal(t, http.StatusUnauthorized, w.Code)

	var resp api.ErrorResponse
	err = json.NewDecoder(w.Body).Decode(&resp)
	require.NoError(t, err)

	assert.Equal(t, api.ErrCodeInvalidToken, resp.Code)
}

func TestAuthMiddleware_MissingToken(t *testing.T) {
	handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
	})

	authHandler := AuthMiddleware(handler)

	// Request without token
	req := httptest.NewRequest(http.MethodGet, "/api/status", nil)
	w := httptest.NewRecorder()

	authHandler.ServeHTTP(w, req)

	assert.Equal(t, http.StatusUnauthorized, w.Code)
}
```

### Integration Tests

**tests/integration/api_test.go:**

```go
//go:build integration
// +build integration

package integration

import (
	"context"
	"encoding/json"
	"net/http"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/api/models"
)

func TestAPI_FullFlow(t *testing.T) {
	// Setup test system with API server
	system := setupTestSystemWithAPI(t)
	defer system.Shutdown()

	// Get auth token
	token := system.GetAuthToken()

	// Test /health endpoint (no auth required)
	healthResp := makeRequest(t, "GET", "http://127.0.0.1:8080/health", "", nil)
	assert.Equal(t, http.StatusOK, healthResp.StatusCode)

	var health models.HealthResponse
	err := json.NewDecoder(healthResp.Body).Decode(&health)
	require.NoError(t, err)
	assert.Equal(t, "healthy", health.Status)

	// Test /api/status endpoint (requires auth)
	statusResp := makeRequest(t, "GET", "http://127.0.0.1:8080/api/status", token, nil)
	assert.Equal(t, http.StatusOK, statusResp.StatusCode)

	var status models.StatusResponse
	err = json.NewDecoder(statusResp.Body).Decode(&status)
	require.NoError(t, err)
	assert.NotEmpty(t, status.State)
	assert.NotEmpty(t, status.Mode)

	// Test /api/trades endpoint (empty database)
	tradesResp := makeRequest(t, "GET", "http://127.0.0.1:8080/api/trades?limit=10", token, nil)
	assert.Equal(t, http.StatusOK, tradesResp.StatusCode)

	var trades models.TradesResponse
	err = json.NewDecoder(tradesResp.Body).Decode(&trades)
	require.NoError(t, err)
	assert.Equal(t, 0, trades.Total) // Empty state is valid
	assert.Empty(t, trades.Trades)

	// Test /api/pnl endpoint (empty database)
	pnlResp := makeRequest(t, "GET", "http://127.0.0.1:8080/api/pnl", token, nil)
	assert.Equal(t, http.StatusOK, pnlResp.StatusCode)

	var pnl models.PnLResponse
	err = json.NewDecoder(pnlResp.Body).Decode(&pnl)
	require.NoError(t, err)
	assert.Equal(t, 0.0, pnl.Today) // Zero P&L is valid
	assert.Equal(t, 0.0, pnl.SevenDays)
	assert.Equal(t, 0.0, pnl.ThirtyDays)

	// Test /api/alerts endpoint (empty database)
	alertsResp := makeRequest(t, "GET", "http://127.0.0.1:8080/api/alerts", token, nil)
	assert.Equal(t, http.StatusOK, alertsResp.StatusCode)

	var alerts models.AlertsResponse
	err = json.NewDecoder(alertsResp.Body).Decode(&alerts)
	require.NoError(t, err)
	assert.Equal(t, 0, alerts.Total) // Empty alerts is valid
	assert.Empty(t, alerts.Alerts)
}

func TestAPI_Authentication(t *testing.T) {
	system := setupTestSystemWithAPI(t)
	defer system.Shutdown()

	// Test without token
	resp := makeRequest(t, "GET", "http://127.0.0.1:8080/api/status", "", nil)
	assert.Equal(t, http.StatusUnauthorized, resp.StatusCode)

	// Test with invalid token
	resp = makeRequest(t, "GET", "http://127.0.0.1:8080/api/status", "invalid-token", nil)
	assert.Equal(t, http.StatusUnauthorized, resp.StatusCode)

	// Test with valid token
	token := system.GetAuthToken()
	resp = makeRequest(t, "GET", "http://127.0.0.1:8080/api/status", token, nil)
	assert.Equal(t, http.StatusOK, resp.StatusCode)
}

func TestAPI_LocalhostOnly(t *testing.T) {
	system := setupTestSystemWithAPI(t)
	defer system.Shutdown()

	// Attempt connection from non-localhost should fail
	// This test requires network configuration - skip in basic CI
	t.Skip("requires network configuration to test localhost-only binding")
}

func makeRequest(t *testing.T, method, url, token string, body io.Reader) *http.Response {
	req, err := http.NewRequest(method, url, body)
	require.NoError(t, err)

	if token != "" {
		req.Header.Set("X-Bot-Auth-Token", token)
	}

	client := &http.Client{Timeout: 5 * time.Second}
	resp, err := client.Do(req)
	require.NoError(t, err)

	return resp
}
```

### Critical Go Patterns

**🚨 API ENDPOINTS GOLDEN RULES:**

1. **ALWAYS Chi syntax `{id}`** → NEVER Express `:id` syntax
2. **ALWAYS bind 127.0.0.1** → NEVER 0.0.0.0 (NFR-SEC-4)
3. **ALWAYS authenticate** → Except /health (public endpoint)
4. **ALWAYS handle empty state** → Return empty arrays, not errors
5. **ALWAYS use snake_case JSON** → NEVER camelCase
6. **ALWAYS structured logging** → Use zerolog with request_id
7. **ALWAYS timeout context** → 5s default for API calls
8. **ALWAYS graceful shutdown** → Handle in-flight requests

**Error Handling:**

```go
// ✅ CORRECT - Standard error response
api.RespondError(w, r, http.StatusBadRequest, api.ErrCodeBadRequest, "invalid limit parameter")

// ❌ WRONG - Plain text error
http.Error(w, "error", http.StatusBadRequest)

// ✅ CORRECT - Empty state handling
resp := models.TradesResponse{
	Trades: []models.TradeResponse{}, // Empty array, not nil
	Total: 0,
}

// ❌ WRONG - Nil slice (marshals to null)
resp := models.TradesResponse{
	Trades: nil, // Bad - will be null in JSON
	Total: 0,
}
```

**Chi Router Gotchas:**

```go
// ✅ CORRECT - Chi route params
r.Get("/api/trades/{trade_id}", handler)
tradeID := chi.URLParam(r, "trade_id")

// ❌ WRONG - Express syntax (will not work)
r.Get("/api/trades/:trade_id", handler) // BROKEN!
```

**Localhost Binding:**

```go
// ✅ CORRECT - Localhost only (NFR-SEC-4)
addr := "127.0.0.1:8080"

// ❌ WRONG - Exposed to network (SECURITY RISK)
addr := "0.0.0.0:8080" // DANGEROUS!
addr := ":8080" // Also binds to 0.0.0.0 - DANGEROUS!
```

### References

**Story Source:**
- Epic 4, Story 4.1: `_bmad-output/planning-artifacts/epics.md` lines 1036-1083

**Functional Requirements:**
- **FR17:** Dashboard web status global (état RUNNING/PAUSED/SAFE, uptime, dernier heartbeat)
- **FR18:** Consulter 5-10 derniers trades via dashboard
- **FR19:** Visualiser P&L agrégé (aujourd'hui, 7j, 30j)
- **FR20:** Visualiser alertes actives et incidents non-résolus
- **FR21:** Consulter configuration active en mode read-only
- **FR25:** Health check endpoint `/health`
- **FR26:** Statut complet système via commande CLI
- **FR27:** Statut JSON pour scripting

**Non-Functional Requirements:**
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s
- **NFR-SEC-2:** Token auth ≥32 chars random pour CLI-Backend
- **NFR-SEC-4:** Bind 127.0.0.1 uniquement (jamais expose externe)

**Architecture Requirements:**
- **ARCH-4:** API Framework Chi v5.1+ (router minimaliste, 100% compatible net/http)
- **ARCH-9:** Authentication CLI-Backend (Token Statique, HTTP Header validation)
- **ARCH-11:** API Error Handling (HTTP Status Codes + JSON Error Body Simple)
- **ARCH-15:** zerolog structured JSON logging

**Project Context:**
- Chi router patterns: `_bmad-output/project-context.md`
- Go conventions (snake_case JSON tags, error handling)
- Security rules (localhost binding, token auth)

**Dependencies:**
- Story 2.4: Heartbeat & Health Monitoring (heartbeats table)
- Story 2.7: CLI-Backend Communication & Authentication (token generation)
- Epic 5: Trading Automation (trades table)
- Epic 6: Audit Trail (incidents table)

**External Documentation:**
- [Chi Router Documentation](https://github.com/go-chi/chi)
- [Chi v5 Guide](https://go-chi.io/#/pages/getting_started)
- [Go net/http Package](https://pkg.go.dev/net/http)
- [zerolog Documentation](https://github.com/rs/zerolog)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/api/router.go (Chi router setup)
- internal/api/server.go (HTTP server lifecycle)
- internal/api/errors.go (error handling utilities)
- internal/api/middleware/auth.go (authentication middleware)
- internal/api/middleware/auth_test.go (auth tests)
- internal/api/middleware/logging.go (structured logging middleware)
- internal/api/models/responses.go (response structs)
- internal/api/handlers/handlers.go (handlers initialization)
- internal/api/handlers/health.go (health endpoint)
- internal/api/handlers/health_test.go (health tests)
- internal/api/handlers/status.go (status endpoint)
- internal/api/handlers/status_test.go (status tests)
- internal/api/handlers/trades.go (trades endpoint)
- internal/api/handlers/trades_test.go (trades tests)
- internal/api/handlers/pnl.go (P&L endpoint)
- internal/api/handlers/pnl_test.go (P&L tests)
- internal/api/handlers/alerts.go (alerts endpoint)
- internal/api/handlers/alerts_test.go (alerts tests)
- queries/api.sql (sqlc queries for API)
- tests/integration/api_test.go (integration tests)
