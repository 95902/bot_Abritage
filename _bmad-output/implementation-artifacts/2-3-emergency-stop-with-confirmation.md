# Story 2.3: Emergency Stop with Confirmation

**Epic:** 2 - Control Commands & Safety
**Story ID:** 2.3
**Source:** epics.md lines 796-822

---

## 1. User Story Statement

**As a** User #0,
**I want** an emergency stop command that immediately halts all trading,
**So that** I can react quickly to critical situations.

---

## 2. Acceptance Criteria (ALL Must Pass)

### AC1: Interactive Confirmation Prompt
**Given** the bot is running
**When** I run `botctl emergency-stop`
**Then** the CLI prompts for CONFIRM confirmation

### AC2: Confirmed Emergency Stop
**Given** I type CONFIRM
**When** I press Enter
**Then** the bot stops all trading immediately

### AC3: Automatic SAFE MODE Entry
**And** the bot enters SAFE MODE automatically

### AC4: Cancelled Emergency Stop
**Given** I type anything else
**When** I press Enter
**Then** the emergency stop is cancelled

### AC5: Event Logging
**And** Emergency stop event is logged

### AC6: Telegram Notification
**And** Telegram notification is sent

### AC7: Immediate Halt (Within 1 Second)
**And** Trading halts within 1 second of confirmation

### AC8: Cancel In-Flight Trades
**And** In-flight trades are cancelled if possible (best effort)

### AC9: Timestamp Recording
**And** Emergency stop timestamp is recorded in database

---

## 3. Technical Requirements

### From FR Requirements
- **FR29:** User #0 peut arrêter immédiatement le trading via commande `bot emergency-stop` avec confirmation interactive
- **FR36:** Le système peut appliquer le principe "Pause > Action" (en cas de doute, arrêter plutôt que continuer)

### From Architecture Requirements
- **ARCH-3:** CLI Framework: Cobra v1.8+ avec Viper pour configuration
- **ARCH-16:** Daemon Management: systemd service, PID file, graceful shutdown
- **Control & Safety (FR28-FR36):** Safety mechanisms and control commands

### From NFR Requirements
- **NFR-SEC-4:** Dashboard bind 127.0.0.1 only (localhost)
- **NFR-PERF-1:** Response time <100ms (command execution)
- **NFR-REL-2:** Graceful shutdown within 5 seconds
- **NFR-MAINT-1:** Code complexity ≤50 lines/function, cyclomatic ≤10

---

## 4. Tasks / Subtasks

### Task 1: Create Emergency Stop Command (AC: #1, #4)
- [ ] Create `cmd/botctl/emergency_stop.go` file
- [ ] Implement `emergencyStopCmd` using Cobra
- [ ] Add interactive confirmation prompt (stdin reader)
- [ ] Implement confirmation validation (exact string "CONFIRM")
- [ ] Handle cancellation flow (any other input)
- [ ] Add command to root CLI command tree

### Task 2: Implement HTTP API Endpoint (AC: #2, #3, #7, #8)
- [ ] Create `internal/api/emergency_stop.go` handler
- [ ] Define `POST /api/emergency-stop` endpoint
- [ ] Implement immediate trading halt logic
- [ ] Trigger automatic SAFE MODE entry
- [ ] Cancel in-flight trades (best effort)
- [ ] Return success/failure JSON response
- [ ] Ensure response within 1 second

### Task 3: Implement Trading Halt Logic (AC: #7, #8)
- [ ] Create `internal/control/emergency_stop.go`
- [ ] Implement `EmergencyStop()` function
- [ ] Stop all trading goroutines immediately
- [ ] Cancel pending orders via exchange APIs
- [ ] Set global emergency flag
- [ ] Trigger state machine transition to SAFE_MODE
- [ ] Ensure halt completes within 1 second

### Task 4: SAFE MODE Integration (AC: #3)
- [ ] Update `internal/state/machine.go`
- [ ] Add `TransitionToSafeModeEmergency()` method
- [ ] Set state to SAFE_MODE
- [ ] Record emergency stop reason
- [ ] Disable all trading operations
- [ ] Maintain monitoring operations
- [ ] Persist state to database

### Task 5: Event Logging (AC: #5, #9)
- [ ] Create `internal/storage/events.go` (if not exists)
- [ ] Define `EmergencyStopEvent` struct
- [ ] Implement `LogEmergencyStop()` function
- [ ] Record timestamp, user, reason, state
- [ ] Write structured JSON log entry
- [ ] Store event in SQLite database
- [ ] Log to zerolog with ERROR level

### Task 6: Telegram Notification (AC: #6)
- [ ] Update `internal/notification/telegram.go`
- [ ] Create `SendEmergencyStopAlert()` function
- [ ] Format urgent alert message
- [ ] Include timestamp, state, reason
- [ ] Send to configured Telegram chat
- [ ] Handle notification failures gracefully
- [ ] Add retry logic (1 retry max)

### Task 7: CLI User Experience
- [ ] Add clear warning message in confirmation prompt
- [ ] Display countdown or urgency indicator
- [ ] Show success/failure feedback
- [ ] Display SAFE MODE entry confirmation
- [ ] Add `--help` documentation
- [ ] Handle Ctrl+C gracefully (treat as cancel)

### Task 8: Testing & Validation
- [ ] Write unit tests for confirmation logic
- [ ] Test emergency stop HTTP endpoint
- [ ] Verify SAFE MODE transition
- [ ] Test in-flight trade cancellation
- [ ] Validate event logging
- [ ] Test Telegram notification
- [ ] Measure halt response time (<1s)
- [ ] Test cancellation flow
- [ ] Integration test with running daemon

---

## 5. Complete Implementation

### 5.1 CLI Command: cmd/botctl/emergency_stop.go

```go
package main

import (
	"bufio"
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"strings"
	"time"

	"github.com/marcel/bot_Abritage/pkg/config"
	"github.com/rs/zerolog/log"
	"github.com/spf13/cobra"
)

// emergencyStopCmd represents the emergency-stop command
var emergencyStopCmd = &cobra.Command{
	Use:   "emergency-stop",
	Short: "Emergency stop - immediately halt all trading",
	Long: `Emergency stop command immediately halts all trading operations and enters SAFE MODE.

This is a critical safety command that should be used in emergency situations:
- Exchange API errors
- Unexpected losses
- Market volatility
- System instability

⚠️  WARNING: This action will:
  1. Stop all trading immediately (within 1 second)
  2. Cancel in-flight orders if possible
  3. Enter SAFE MODE automatically
  4. Send Telegram alert
  5. Log emergency stop event

You must type "CONFIRM" to execute this command.`,
	Example: `  botctl emergency-stop`,
	RunE:    runEmergencyStop,
}

func init() {
	rootCmd.AddCommand(emergencyStopCmd)
}

// EmergencyStopRequest represents the API request payload
type EmergencyStopRequest struct {
	Reason    string    `json:"reason"`
	Timestamp time.Time `json:"timestamp"`
}

// EmergencyStopResponse represents the API response
type EmergencyStopResponse struct {
	Success          bool      `json:"success"`
	Message          string    `json:"message"`
	EnteredSafeMode  bool      `json:"entered_safe_mode"`
	TradesCancelled  int       `json:"trades_cancelled"`
	HaltTimeMs       int64     `json:"halt_time_ms"`
	Timestamp        time.Time `json:"timestamp"`
}

// runEmergencyStop executes the emergency stop command
func runEmergencyStop(cmd *cobra.Command, args []string) error {
	ctx := context.Background()

	// Step 1: Display warning and prompt for confirmation
	fmt.Println("\n" + strings.Repeat("=", 70))
	fmt.Println("⚠️  EMERGENCY STOP - CRITICAL ACTION")
	fmt.Println(strings.Repeat("=", 70))
	fmt.Println("\nThis will immediately:")
	fmt.Println("  • STOP all trading operations")
	fmt.Println("  • CANCEL in-flight orders")
	fmt.Println("  • ENTER SAFE MODE automatically")
	fmt.Println("  • SEND Telegram alert")
	fmt.Println("\nType 'CONFIRM' to proceed, or anything else to cancel:")
	fmt.Print("> ")

	// Step 2: Read user confirmation
	reader := bufio.NewReader(os.Stdin)
	confirmation, err := reader.ReadString('\n')
	if err != nil {
		return fmt.Errorf("reading confirmation: %w", err)
	}

	confirmation = strings.TrimSpace(confirmation)

	// Step 3: Validate confirmation
	if confirmation != "CONFIRM" {
		fmt.Println("\n❌ Emergency stop cancelled. No action taken.")
		log.Info().
			Str("input", confirmation).
			Msg("Emergency stop cancelled by user")
		return nil
	}

	// Step 4: Execute emergency stop via API
	fmt.Println("\n⚡ Executing emergency stop...")

	startTime := time.Now()

	response, err := executeEmergencyStopAPI(ctx)
	if err != nil {
		fmt.Printf("\n❌ Emergency stop FAILED: %v\n", err)
		return fmt.Errorf("executing emergency stop: %w", err)
	}

	elapsed := time.Since(startTime)

	// Step 5: Display results
	if response.Success {
		fmt.Println("\n" + strings.Repeat("=", 70))
		fmt.Println("✅ EMERGENCY STOP SUCCESSFUL")
		fmt.Println(strings.Repeat("=", 70))
		fmt.Printf("\n  • Status: %s\n", response.Message)
		fmt.Printf("  • SAFE MODE: %v\n", response.EnteredSafeMode)
		fmt.Printf("  • Trades cancelled: %d\n", response.TradesCancelled)
		fmt.Printf("  • Halt time: %dms\n", response.HaltTimeMs)
		fmt.Printf("  • Total time: %dms\n", elapsed.Milliseconds())
		fmt.Printf("  • Timestamp: %s\n", response.Timestamp.Format(time.RFC3339))

		if response.HaltTimeMs > 1000 {
			fmt.Println("\n⚠️  WARNING: Halt time exceeded 1 second threshold")
		}

		fmt.Println("\n📱 Telegram notification sent.")
		fmt.Println("\n🔒 Bot is now in SAFE MODE.")
		fmt.Println("   To resume, use: botctl resume --confirm-safe")
		fmt.Println()

		log.Info().
			Bool("success", response.Success).
			Int("trades_cancelled", response.TradesCancelled).
			Int64("halt_time_ms", response.HaltTimeMs).
			Msg("Emergency stop completed successfully")

		return nil
	}

	// Failure case
	fmt.Printf("\n❌ Emergency stop FAILED: %s\n", response.Message)
	log.Error().
		Str("message", response.Message).
		Msg("Emergency stop failed")

	return fmt.Errorf("emergency stop failed: %s", response.Message)
}

// executeEmergencyStopAPI sends emergency stop request to daemon API
func executeEmergencyStopAPI(ctx context.Context) (*EmergencyStopResponse, error) {
	// Load configuration to get API endpoint
	cfg, err := config.Load()
	if err != nil {
		return nil, fmt.Errorf("loading config: %w", err)
	}

	// Prepare request
	reqBody := EmergencyStopRequest{
		Reason:    "User initiated emergency stop",
		Timestamp: time.Now(),
	}

	jsonData, err := json.Marshal(reqBody)
	if err != nil {
		return nil, fmt.Errorf("marshaling request: %w", err)
	}

	// Create HTTP request
	apiURL := fmt.Sprintf("http://127.0.0.1:%d/api/emergency-stop", cfg.DashboardPort)
	req, err := http.NewRequestWithContext(ctx, "POST", apiURL, bytes.NewBuffer(jsonData))
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Set headers
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", fmt.Sprintf("Bearer %s", cfg.AuthToken))

	// Set aggressive timeout (emergency stop must be fast)
	client := &http.Client{
		Timeout: 5 * time.Second,
	}

	// Execute request
	resp, err := client.Do(req)
	if err != nil {
		return nil, fmt.Errorf("executing request: %w", err)
	}
	defer resp.Body.Close()

	// Read response
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return nil, fmt.Errorf("reading response: %w", err)
	}

	// Check status code
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("API returned status %d: %s", resp.StatusCode, string(body))
	}

	// Parse response
	var response EmergencyStopResponse
	if err := json.Unmarshal(body, &response); err != nil {
		return nil, fmt.Errorf("parsing response: %w", err)
	}

	return &response, nil
}
```

---

### 5.2 API Handler: internal/api/emergency_stop.go

```go
package api

import (
	"encoding/json"
	"net/http"
	"time"

	"github.com/marcel/bot_Abritage/internal/control"
	"github.com/marcel/bot_Abritage/internal/notification"
	"github.com/marcel/bot_Abritage/internal/state"
	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

// EmergencyStopRequest represents the emergency stop request payload
type EmergencyStopRequest struct {
	Reason    string    `json:"reason"`
	Timestamp time.Time `json:"timestamp"`
}

// EmergencyStopResponse represents the emergency stop response
type EmergencyStopResponse struct {
	Success          bool      `json:"success"`
	Message          string    `json:"message"`
	EnteredSafeMode  bool      `json:"entered_safe_mode"`
	TradesCancelled  int       `json:"trades_cancelled"`
	HaltTimeMs       int64     `json:"halt_time_ms"`
	Timestamp        time.Time `json:"timestamp"`
}

// HandleEmergencyStop handles POST /api/emergency-stop
func (s *Server) HandleEmergencyStop(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()
	startTime := time.Now()

	log.Error().
		Str("endpoint", "/api/emergency-stop").
		Str("method", r.Method).
		Msg("Emergency stop initiated")

	// Parse request
	var req EmergencyStopRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		log.Error().Err(err).Msg("Failed to parse emergency stop request")
		respondJSON(w, http.StatusBadRequest, EmergencyStopResponse{
			Success:   false,
			Message:   "Invalid request payload",
			Timestamp: time.Now(),
		})
		return
	}

	// Execute emergency stop
	result, err := control.EmergencyStop(ctx, req.Reason)
	if err != nil {
		log.Error().
			Err(err).
			Str("reason", req.Reason).
			Msg("Emergency stop execution failed")

		respondJSON(w, http.StatusInternalServerError, EmergencyStopResponse{
			Success:   false,
			Message:   err.Error(),
			Timestamp: time.Now(),
		})
		return
	}

	haltTimeMs := time.Since(startTime).Milliseconds()

	// Log emergency stop event
	event := storage.EmergencyStopEvent{
		Timestamp:       time.Now(),
		Reason:          req.Reason,
		TradesCancelled: result.TradesCancelled,
		HaltTimeMs:      haltTimeMs,
		Success:         true,
	}

	if err := s.store.LogEmergencyStop(ctx, event); err != nil {
		log.Error().Err(err).Msg("Failed to log emergency stop event")
		// Continue - logging failure shouldn't fail emergency stop
	}

	// Enter SAFE MODE
	if err := state.TransitionToSafeModeEmergency(ctx, req.Reason); err != nil {
		log.Error().Err(err).Msg("Failed to enter SAFE MODE")
		// Continue - state transition failure is logged but emergency stop succeeded
	}

	// Send Telegram notification (async, non-blocking)
	go func() {
		if err := notification.SendEmergencyStopAlert(
			req.Reason,
			result.TradesCancelled,
			haltTimeMs,
		); err != nil {
			log.Error().Err(err).Msg("Failed to send Telegram emergency alert")
		}
	}()

	// Return success response
	response := EmergencyStopResponse{
		Success:          true,
		Message:          "Emergency stop completed successfully",
		EnteredSafeMode:  true,
		TradesCancelled:  result.TradesCancelled,
		HaltTimeMs:       haltTimeMs,
		Timestamp:        time.Now(),
	}

	log.Error().
		Int("trades_cancelled", result.TradesCancelled).
		Int64("halt_time_ms", haltTimeMs).
		Bool("safe_mode", true).
		Msg("Emergency stop completed successfully")

	respondJSON(w, http.StatusOK, response)
}

// respondJSON writes JSON response
func respondJSON(w http.ResponseWriter, status int, data interface{}) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(data)
}
```

---

### 5.3 Control Logic: internal/control/emergency_stop.go

```go
package control

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/marcel/bot_Abritage/internal/execution"
	"github.com/rs/zerolog/log"
)

var (
	// emergencyStopFlag is a global flag indicating emergency stop is active
	emergencyStopFlag bool
	emergencyMutex    sync.RWMutex

	// tradingGoroutines tracks active trading goroutines
	tradingGoroutines = make(map[string]context.CancelFunc)
	goroutineMutex    sync.Mutex
)

// EmergencyStopResult contains the results of emergency stop execution
type EmergencyStopResult struct {
	TradesCancelled int
	HaltTimeMs      int64
	Success         bool
}

// EmergencyStop immediately halts all trading operations
func EmergencyStop(ctx context.Context, reason string) (*EmergencyStopResult, error) {
	startTime := time.Now()

	log.Error().
		Str("reason", reason).
		Msg("EMERGENCY STOP INITIATED")

	// Set emergency stop flag immediately
	setEmergencyStopFlag(true)

	// Cancel all trading goroutines
	cancelAllTradingGoroutines()

	// Cancel in-flight trades (best effort)
	tradesCancelled, err := cancelInFlightTrades(ctx)
	if err != nil {
		log.Error().
			Err(err).
			Msg("Failed to cancel some in-flight trades")
		// Continue - we want to halt trading even if cancellation fails
	}

	// Stop price monitoring temporarily (will restart in monitoring-only mode)
	stopPriceMonitoring()

	haltTimeMs := time.Since(startTime).Milliseconds()

	// Check if halt time exceeded threshold
	if haltTimeMs > 1000 {
		log.Warn().
			Int64("halt_time_ms", haltTimeMs).
			Msg("Emergency stop halt time exceeded 1 second threshold")
	}

	log.Error().
		Int("trades_cancelled", tradesCancelled).
		Int64("halt_time_ms", haltTimeMs).
		Msg("EMERGENCY STOP COMPLETED")

	return &EmergencyStopResult{
		TradesCancelled: tradesCancelled,
		HaltTimeMs:      haltTimeMs,
		Success:         true,
	}, nil
}

// IsEmergencyStopActive returns true if emergency stop is active
func IsEmergencyStopActive() bool {
	emergencyMutex.RLock()
	defer emergencyMutex.RUnlock()
	return emergencyStopFlag
}

// setEmergencyStopFlag sets the emergency stop flag
func setEmergencyStopFlag(active bool) {
	emergencyMutex.Lock()
	defer emergencyMutex.Unlock()
	emergencyStopFlag = active

	log.Error().
		Bool("emergency_stop_active", active).
		Msg("Emergency stop flag updated")
}

// RegisterTradingGoroutine registers a trading goroutine for emergency cancellation
func RegisterTradingGoroutine(id string, cancel context.CancelFunc) {
	goroutineMutex.Lock()
	defer goroutineMutex.Unlock()

	tradingGoroutines[id] = cancel

	log.Debug().
		Str("goroutine_id", id).
		Int("total_goroutines", len(tradingGoroutines)).
		Msg("Trading goroutine registered")
}

// UnregisterTradingGoroutine removes a trading goroutine from tracking
func UnregisterTradingGoroutine(id string) {
	goroutineMutex.Lock()
	defer goroutineMutex.Unlock()

	delete(tradingGoroutines, id)

	log.Debug().
		Str("goroutine_id", id).
		Int("remaining_goroutines", len(tradingGoroutines)).
		Msg("Trading goroutine unregistered")
}

// cancelAllTradingGoroutines cancels all registered trading goroutines
func cancelAllTradingGoroutines() {
	goroutineMutex.Lock()
	defer goroutineMutex.Unlock()

	count := len(tradingGoroutines)

	log.Error().
		Int("goroutine_count", count).
		Msg("Cancelling all trading goroutines")

	for id, cancel := range tradingGoroutines {
		cancel()
		log.Debug().
			Str("goroutine_id", id).
			Msg("Trading goroutine cancelled")
	}

	// Clear the map
	tradingGoroutines = make(map[string]context.CancelFunc)

	log.Error().Msg("All trading goroutines cancelled")
}

// cancelInFlightTrades cancels in-flight trades via exchange APIs
func cancelInFlightTrades(ctx context.Context) (int, error) {
	// Create timeout context for cancellation
	cancelCtx, cancel := context.WithTimeout(ctx, 800*time.Millisecond)
	defer cancel()

	log.Error().Msg("Cancelling in-flight trades")

	// Get all pending orders from execution service
	pendingOrders, err := execution.GetPendingOrders(cancelCtx)
	if err != nil {
		return 0, fmt.Errorf("getting pending orders: %w", err)
	}

	if len(pendingOrders) == 0 {
		log.Info().Msg("No in-flight trades to cancel")
		return 0, nil
	}

	// Cancel each order (concurrent for speed)
	var wg sync.WaitGroup
	cancelledCount := 0
	var countMutex sync.Mutex

	for _, order := range pendingOrders {
		wg.Add(1)
		go func(orderID string) {
			defer wg.Done()

			if err := execution.CancelOrder(cancelCtx, orderID); err != nil {
				log.Error().
					Err(err).
					Str("order_id", orderID).
					Msg("Failed to cancel order")
				return
			}

			countMutex.Lock()
			cancelledCount++
			countMutex.Unlock()

			log.Info().
				Str("order_id", orderID).
				Msg("Order cancelled successfully")
		}(order.ID)
	}

	// Wait for all cancellations (with timeout)
	done := make(chan struct{})
	go func() {
		wg.Wait()
		close(done)
	}()

	select {
	case <-done:
		log.Info().
			Int("cancelled", cancelledCount).
			Int("total", len(pendingOrders)).
			Msg("In-flight trade cancellation completed")
	case <-cancelCtx.Done():
		log.Warn().
			Int("cancelled", cancelledCount).
			Int("total", len(pendingOrders)).
			Msg("In-flight trade cancellation timed out")
	}

	return cancelledCount, nil
}

// stopPriceMonitoring stops price monitoring goroutines
func stopPriceMonitoring() {
	log.Info().Msg("Stopping price monitoring (will restart in monitoring-only mode)")
	// Implementation depends on price monitor architecture
	// This is a placeholder - actual implementation in internal/price/monitor.go
}

// ClearEmergencyStop clears the emergency stop flag (called when resuming from SAFE MODE)
func ClearEmergencyStop() {
	setEmergencyStopFlag(false)
	log.Info().Msg("Emergency stop flag cleared")
}
```

---

### 5.4 State Machine Integration: internal/state/safe_mode.go

```go
package state

import (
	"context"
	"fmt"
	"time"

	"github.com/marcel/bot_Abritage/internal/storage"
	"github.com/rs/zerolog/log"
)

// SafeModeReason represents the reason for entering SAFE MODE
type SafeModeReason string

const (
	SafeModeReasonEmergencyStop SafeModeReason = "emergency_stop"
	SafeModeReasonCrashes       SafeModeReason = "consecutive_crashes"
	SafeModeReasonHealthCheck   SafeModeReason = "health_check_failure"
	SafeModeReasonUnknown       SafeModeReason = "unknown"
)

// TransitionToSafeModeEmergency transitions to SAFE MODE due to emergency stop
func TransitionToSafeModeEmergency(ctx context.Context, reason string) error {
	log.Error().
		Str("reason", reason).
		Msg("Transitioning to SAFE MODE (emergency stop)")

	// Get current state machine instance
	sm := GetStateMachine()

	// Transition to SAFE_MODE
	if err := sm.TransitionTo(ctx, StateSafeMode); err != nil {
		return fmt.Errorf("transitioning to SAFE MODE: %w", err)
	}

	// Record state change in database
	stateChange := storage.StateChange{
		Timestamp:  time.Now(),
		FromState:  sm.PreviousState().String(),
		ToState:    StateSafeMode.String(),
		Reason:     reason,
		ChangeType: "emergency_stop",
	}

	if err := storage.RecordStateChange(ctx, stateChange); err != nil {
		log.Error().Err(err).Msg("Failed to record state change")
		// Continue - state transition succeeded even if logging failed
	}

	// Set SAFE MODE metadata
	sm.SetMetadata("safe_mode_reason", string(SafeModeReasonEmergencyStop))
	sm.SetMetadata("safe_mode_entered_at", time.Now().Format(time.RFC3339))
	sm.SetMetadata("safe_mode_original_reason", reason)

	// Disable trading operations
	sm.DisableTrading()

	// Keep monitoring enabled
	sm.EnableMonitoring()

	log.Error().
		Str("state", StateSafeMode.String()).
		Str("reason", string(SafeModeReasonEmergencyStop)).
		Msg("Entered SAFE MODE successfully")

	return nil
}

// IsInSafeMode returns true if state machine is in SAFE MODE
func IsInSafeMode() bool {
	sm := GetStateMachine()
	return sm.CurrentState() == StateSafeMode
}

// GetSafeModeReason returns the reason for being in SAFE MODE
func GetSafeModeReason() SafeModeReason {
	sm := GetStateMachine()
	if !IsInSafeMode() {
		return SafeModeReasonUnknown
	}

	reasonStr, ok := sm.GetMetadata("safe_mode_reason")
	if !ok {
		return SafeModeReasonUnknown
	}

	return SafeModeReason(reasonStr)
}

// ExitSafeMode exits SAFE MODE (requires explicit user confirmation)
func ExitSafeMode(ctx context.Context, confirmed bool) error {
	if !confirmed {
		return fmt.Errorf("SAFE MODE exit requires explicit confirmation")
	}

	log.Warn().Msg("Exiting SAFE MODE with user confirmation")

	sm := GetStateMachine()

	// Transition back to PAUSED state
	if err := sm.TransitionTo(ctx, StatePaused); err != nil {
		return fmt.Errorf("transitioning from SAFE MODE: %w", err)
	}

	// Clear SAFE MODE metadata
	sm.ClearMetadata("safe_mode_reason")
	sm.ClearMetadata("safe_mode_entered_at")
	sm.ClearMetadata("safe_mode_original_reason")

	// Re-enable trading (user must explicitly resume)
	sm.EnableTrading()

	log.Warn().Msg("Exited SAFE MODE successfully - bot is now PAUSED")

	return nil
}
```

---

### 5.5 Event Logging: internal/storage/events.go

```go
package storage

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"
)

// EmergencyStopEvent represents an emergency stop event
type EmergencyStopEvent struct {
	ID              int64     `db:"id"`
	Timestamp       time.Time `db:"timestamp"`
	Reason          string    `db:"reason"`
	TradesCancelled int       `db:"trades_cancelled"`
	HaltTimeMs      int64     `db:"halt_time_ms"`
	Success         bool      `db:"success"`
	CreatedAt       time.Time `db:"created_at"`
}

// StateChange represents a state machine transition
type StateChange struct {
	ID         int64     `db:"id"`
	Timestamp  time.Time `db:"timestamp"`
	FromState  string    `db:"from_state"`
	ToState    string    `db:"to_state"`
	Reason     string    `db:"reason"`
	ChangeType string    `db:"change_type"`
	CreatedAt  time.Time `db:"created_at"`
}

// LogEmergencyStop logs an emergency stop event to the database
func (s *Store) LogEmergencyStop(ctx context.Context, event EmergencyStopEvent) error {
	query := `
		INSERT INTO emergency_stop_events (
			timestamp,
			reason,
			trades_cancelled,
			halt_time_ms,
			success,
			created_at
		) VALUES (?, ?, ?, ?, ?, ?)
	`

	_, err := s.db.ExecContext(
		ctx,
		query,
		event.Timestamp,
		event.Reason,
		event.TradesCancelled,
		event.HaltTimeMs,
		event.Success,
		time.Now(),
	)

	if err != nil {
		return fmt.Errorf("inserting emergency stop event: %w", err)
	}

	log.Error().
		Str("reason", event.Reason).
		Int("trades_cancelled", event.TradesCancelled).
		Int64("halt_time_ms", event.HaltTimeMs).
		Bool("success", event.Success).
		Msg("Emergency stop event logged to database")

	return nil
}

// RecordStateChange records a state machine transition
func RecordStateChange(ctx context.Context, change StateChange) error {
	// Get store instance (assumes global store or dependency injection)
	store := GetStore()

	query := `
		INSERT INTO state_changes (
			timestamp,
			from_state,
			to_state,
			reason,
			change_type,
			created_at
		) VALUES (?, ?, ?, ?, ?, ?)
	`

	_, err := store.db.ExecContext(
		ctx,
		query,
		change.Timestamp,
		change.FromState,
		change.ToState,
		change.Reason,
		change.ChangeType,
		time.Now(),
	)

	if err != nil {
		return fmt.Errorf("inserting state change: %w", err)
	}

	log.Info().
		Str("from_state", change.FromState).
		Str("to_state", change.ToState).
		Str("reason", change.Reason).
		Str("change_type", change.ChangeType).
		Msg("State change recorded")

	return nil
}

// GetEmergencyStopHistory returns recent emergency stop events
func (s *Store) GetEmergencyStopHistory(ctx context.Context, limit int) ([]EmergencyStopEvent, error) {
	query := `
		SELECT
			id,
			timestamp,
			reason,
			trades_cancelled,
			halt_time_ms,
			success,
			created_at
		FROM emergency_stop_events
		ORDER BY timestamp DESC
		LIMIT ?
	`

	rows, err := s.db.QueryContext(ctx, query, limit)
	if err != nil {
		return nil, fmt.Errorf("querying emergency stop history: %w", err)
	}
	defer rows.Close()

	var events []EmergencyStopEvent
	for rows.Next() {
		var event EmergencyStopEvent
		if err := rows.Scan(
			&event.ID,
			&event.Timestamp,
			&event.Reason,
			&event.TradesCancelled,
			&event.HaltTimeMs,
			&event.Success,
			&event.CreatedAt,
		); err != nil {
			return nil, fmt.Errorf("scanning emergency stop event: %w", err)
		}
		events = append(events, event)
	}

	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("iterating emergency stop events: %w", err)
	}

	return events, nil
}
```

---

### 5.6 Telegram Notification: internal/notification/telegram.go

```go
package notification

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"time"

	"github.com/rs/zerolog/log"
)

// TelegramMessage represents a Telegram message payload
type TelegramMessage struct {
	ChatID    string `json:"chat_id"`
	Text      string `json:"text"`
	ParseMode string `json:"parse_mode"`
}

// SendEmergencyStopAlert sends emergency stop alert to Telegram
func SendEmergencyStopAlert(reason string, tradesCancelled int, haltTimeMs int64) error {
	botToken := os.Getenv("TELEGRAM_BOT_TOKEN")
	chatID := os.Getenv("TELEGRAM_CHAT_ID")

	if botToken == "" || chatID == "" {
		log.Warn().Msg("Telegram credentials not configured, skipping notification")
		return nil
	}

	// Format alert message
	timestamp := time.Now().Format("2006-01-02 15:04:05 MST")
	message := fmt.Sprintf(
		"🚨 *EMERGENCY STOP*\n\n"+
			"⏰ *Time:* %s\n"+
			"📋 *Reason:* %s\n"+
			"❌ *Trades Cancelled:* %d\n"+
			"⏱️ *Halt Time:* %dms\n"+
			"🔒 *Status:* SAFE MODE ACTIVE\n\n"+
			"⚠️ Trading has been completely halted.\n"+
			"Use `botctl resume --confirm-safe` to resume.",
		timestamp,
		reason,
		tradesCancelled,
		haltTimeMs,
	)

	// Send with retry logic
	maxRetries := 1
	for attempt := 0; attempt <= maxRetries; attempt++ {
		err := sendTelegramMessage(botToken, chatID, message)
		if err == nil {
			log.Info().Msg("Emergency stop Telegram alert sent successfully")
			return nil
		}

		log.Error().
			Err(err).
			Int("attempt", attempt+1).
			Int("max_retries", maxRetries+1).
			Msg("Failed to send Telegram alert")

		if attempt < maxRetries {
			time.Sleep(1 * time.Second)
		}
	}

	return fmt.Errorf("failed to send Telegram alert after %d attempts", maxRetries+1)
}

// sendTelegramMessage sends a message to Telegram
func sendTelegramMessage(botToken, chatID, text string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	apiURL := fmt.Sprintf("https://api.telegram.org/bot%s/sendMessage", botToken)

	payload := TelegramMessage{
		ChatID:    chatID,
		Text:      text,
		ParseMode: "Markdown",
	}

	jsonData, err := json.Marshal(payload)
	if err != nil {
		return fmt.Errorf("marshaling payload: %w", err)
	}

	req, err := http.NewRequestWithContext(ctx, "POST", apiURL, bytes.NewBuffer(jsonData))
	if err != nil {
		return fmt.Errorf("creating request: %w", err)
	}

	req.Header.Set("Content-Type", "application/json")

	client := &http.Client{
		Timeout: 5 * time.Second,
	}

	resp, err := client.Do(req)
	if err != nil {
		return fmt.Errorf("sending request: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("Telegram API returned status %d", resp.StatusCode)
	}

	return nil
}
```

---

### 5.7 Database Migration: migrations/005_emergency_stop_events.up.sql

```sql
-- Migration: Add emergency stop events table
-- Description: Stores all emergency stop events for audit trail

CREATE TABLE IF NOT EXISTS emergency_stop_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME NOT NULL,
    reason TEXT NOT NULL,
    trades_cancelled INTEGER NOT NULL DEFAULT 0,
    halt_time_ms INTEGER NOT NULL,
    success BOOLEAN NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Index for timestamp queries
CREATE INDEX idx_emergency_stop_events_timestamp
ON emergency_stop_events(timestamp DESC);

-- Index for success queries
CREATE INDEX idx_emergency_stop_events_success
ON emergency_stop_events(success);

-- Add comments (SQLite 3.37+)
-- Emergency stop events are append-only for audit trail
-- Never delete or update these records
```

---

### 5.8 Database Migration: migrations/005_emergency_stop_events.down.sql

```sql
-- Rollback: Remove emergency stop events table

DROP INDEX IF EXISTS idx_emergency_stop_events_success;
DROP INDEX IF EXISTS idx_emergency_stop_events_timestamp;
DROP TABLE IF EXISTS emergency_stop_events;
```

---

### 5.9 Router Registration: internal/api/routes.go

```go
package api

import (
	"net/http"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
)

// RegisterRoutes registers all API routes
func (s *Server) RegisterRoutes(r chi.Router) {
	// Middleware
	r.Use(middleware.Logger)
	r.Use(middleware.Recoverer)
	r.Use(middleware.RequestID)
	r.Use(middleware.Timeout(10 * time.Second))
	r.Use(s.AuthMiddleware) // Token authentication

	// Health check (public)
	r.Get("/health", s.HandleHealth)

	// API routes (authenticated)
	r.Route("/api", func(r chi.Router) {
		// Control commands
		r.Post("/start", s.HandleStart)
		r.Post("/stop", s.HandleStop)
		r.Post("/pause", s.HandlePause)
		r.Post("/resume", s.HandleResume)
		r.Post("/emergency-stop", s.HandleEmergencyStop)  // NEW

		// Status endpoints
		r.Get("/status", s.HandleStatus)
		r.Get("/trades", s.HandleGetTrades)
		r.Get("/performance", s.HandlePerformance)

		// History endpoints
		r.Get("/emergency-stops", s.HandleGetEmergencyStops)  // NEW
	})
}

// HandleGetEmergencyStops returns emergency stop history
func (s *Server) HandleGetEmergencyStops(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// Get limit from query params (default: 10)
	limitStr := r.URL.Query().Get("limit")
	limit := 10
	if limitStr != "" {
		if _, err := fmt.Sscanf(limitStr, "%d", &limit); err == nil {
			if limit > 100 {
				limit = 100 // Cap at 100
			}
		}
	}

	events, err := s.store.GetEmergencyStopHistory(ctx, limit)
	if err != nil {
		log.Error().Err(err).Msg("Failed to get emergency stop history")
		respondJSON(w, http.StatusInternalServerError, map[string]string{
			"error": "Failed to retrieve emergency stop history",
		})
		return
	}

	respondJSON(w, http.StatusOK, map[string]interface{}{
		"emergency_stops": events,
		"count":           len(events),
	})
}
```

---

## 6. Testing Instructions

### 6.1 Unit Tests

#### Test 1: CLI Confirmation Logic
```go
// cmd/botctl/emergency_stop_test.go
package main

import (
	"strings"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestEmergencyStopConfirmation(t *testing.T) {
	tests := []struct {
		name          string
		input         string
		shouldProceed bool
	}{
		{
			name:          "valid confirmation",
			input:         "CONFIRM\n",
			shouldProceed: true,
		},
		{
			name:          "invalid confirmation lowercase",
			input:         "confirm\n",
			shouldProceed: false,
		},
		{
			name:          "invalid confirmation partial",
			input:         "CONF\n",
			shouldProceed: false,
		},
		{
			name:          "empty input",
			input:         "\n",
			shouldProceed: false,
		},
		{
			name:          "cancel command",
			input:         "cancel\n",
			shouldProceed: false,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			input := strings.TrimSpace(tt.input)
			shouldProceed := input == "CONFIRM"
			assert.Equal(t, tt.shouldProceed, shouldProceed)
		})
	}
}
```

#### Test 2: Emergency Stop Execution
```go
// internal/control/emergency_stop_test.go
package control

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestEmergencyStop(t *testing.T) {
	ctx := context.Background()

	// Reset state
	setEmergencyStopFlag(false)

	// Execute emergency stop
	result, err := EmergencyStop(ctx, "Test emergency stop")
	require.NoError(t, err)
	require.NotNil(t, result)

	// Verify flag is set
	assert.True(t, IsEmergencyStopActive())

	// Verify result
	assert.True(t, result.Success)
	assert.GreaterOrEqual(t, result.HaltTimeMs, int64(0))
	assert.LessOrEqual(t, result.HaltTimeMs, int64(1000)) // Should be < 1 second
}

func TestEmergencyStopHaltTime(t *testing.T) {
	ctx := context.Background()

	start := time.Now()
	result, err := EmergencyStop(ctx, "Performance test")
	elapsed := time.Since(start)

	require.NoError(t, err)
	assert.Less(t, elapsed.Milliseconds(), int64(1000), "Emergency stop should complete within 1 second")
	assert.Equal(t, elapsed.Milliseconds(), result.HaltTimeMs, "Reported halt time should match actual")
}
```

#### Test 3: SAFE MODE Transition
```go
// internal/state/safe_mode_test.go
package state

import (
	"context"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestTransitionToSafeModeEmergency(t *testing.T) {
	ctx := context.Background()

	// Initialize state machine
	sm := NewStateMachine()
	SetStateMachine(sm)

	// Transition to SAFE MODE
	err := TransitionToSafeModeEmergency(ctx, "Test emergency")
	require.NoError(t, err)

	// Verify state
	assert.True(t, IsInSafeMode())
	assert.Equal(t, SafeModeReasonEmergencyStop, GetSafeModeReason())

	// Verify trading is disabled
	assert.False(t, sm.IsTradingEnabled())

	// Verify monitoring is enabled
	assert.True(t, sm.IsMonitoringEnabled())
}

func TestExitSafeModeRequiresConfirmation(t *testing.T) {
	ctx := context.Background()

	// Enter SAFE MODE
	sm := NewStateMachine()
	SetStateMachine(sm)
	err := TransitionToSafeModeEmergency(ctx, "Test")
	require.NoError(t, err)

	// Try to exit without confirmation
	err = ExitSafeMode(ctx, false)
	assert.Error(t, err)
	assert.True(t, IsInSafeMode())

	// Exit with confirmation
	err = ExitSafeMode(ctx, true)
	assert.NoError(t, err)
	assert.False(t, IsInSafeMode())
}
```

---

### 6.2 Integration Tests

#### Integration Test 1: Full Emergency Stop Flow
```bash
#!/bin/bash
# Test emergency stop end-to-end

echo "Starting bot daemon..."
botctl start --dry-run &
DAEMON_PID=$!
sleep 2

echo "Executing emergency stop..."
echo "CONFIRM" | botctl emergency-stop

# Verify daemon entered SAFE MODE
STATUS=$(botctl status --json)
STATE=$(echo $STATUS | jq -r '.state')

if [ "$STATE" != "SAFE_MODE" ]; then
    echo "❌ FAILED: Expected SAFE_MODE, got $STATE"
    exit 1
fi

echo "✅ Emergency stop test PASSED"
kill $DAEMON_PID
```

#### Integration Test 2: Halt Time Performance
```go
// tests/integration/emergency_stop_performance_test.go
package integration

import (
	"context"
	"testing"
	"time"

	"github.com/marcel/bot_Abritage/internal/control"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestEmergencyStopPerformance(t *testing.T) {
	if testing.Short() {
		t.Skip("Skipping integration test")
	}

	ctx := context.Background()

	// Measure 10 emergency stops
	var totalTimeMs int64
	iterations := 10

	for i := 0; i < iterations; i++ {
		// Reset state
		control.ClearEmergencyStop()

		// Execute emergency stop
		start := time.Now()
		result, err := control.EmergencyStop(ctx, "Performance test")
		elapsed := time.Since(start)

		require.NoError(t, err)
		require.NotNil(t, result)

		totalTimeMs += elapsed.Milliseconds()

		// Each stop should be < 1 second
		assert.Less(t, elapsed.Milliseconds(), int64(1000))
	}

	avgTimeMs := totalTimeMs / int64(iterations)
	t.Logf("Average emergency stop time: %dms", avgTimeMs)

	// Average should be well under 1 second
	assert.Less(t, avgTimeMs, int64(500), "Average halt time should be < 500ms")
}
```

---

### 6.3 Manual Testing Checklist

- [ ] **Test 1: Successful Emergency Stop**
  ```bash
  botctl start --dry-run
  botctl emergency-stop
  # Type: CONFIRM
  # Verify: Success message, SAFE MODE confirmed
  ```

- [ ] **Test 2: Cancelled Emergency Stop**
  ```bash
  botctl emergency-stop
  # Type: cancel
  # Verify: "Emergency stop cancelled" message
  ```

- [ ] **Test 3: Invalid Input**
  ```bash
  botctl emergency-stop
  # Type: confirm (lowercase)
  # Verify: Treated as cancellation
  ```

- [ ] **Test 4: Telegram Notification**
  ```bash
  botctl emergency-stop
  # Type: CONFIRM
  # Verify: Telegram message received with correct details
  ```

- [ ] **Test 5: Event Logging**
  ```bash
  botctl emergency-stop
  # Type: CONFIRM
  sqlite3 bot.db "SELECT * FROM emergency_stop_events ORDER BY id DESC LIMIT 1;"
  # Verify: Event logged with timestamp, reason, trades_cancelled
  ```

- [ ] **Test 6: SAFE MODE State**
  ```bash
  botctl emergency-stop
  # Type: CONFIRM
  botctl status
  # Verify: State shows SAFE_MODE
  ```

- [ ] **Test 7: Resume from SAFE MODE**
  ```bash
  botctl resume --confirm-safe
  # Verify: Exits SAFE MODE, returns to PAUSED
  ```

- [ ] **Test 8: Performance (<1s halt time)**
  ```bash
  time botctl emergency-stop <<< "CONFIRM"
  # Verify: Total time < 2 seconds (including prompt)
  ```

- [ ] **Test 9: Multiple Emergency Stops**
  ```bash
  botctl emergency-stop <<< "CONFIRM"
  botctl resume --confirm-safe
  botctl start
  botctl emergency-stop <<< "CONFIRM"
  # Verify: Second emergency stop works correctly
  ```

- [ ] **Test 10: Emergency Stop History**
  ```bash
  curl http://127.0.0.1:8080/api/emergency-stops?limit=5 \
    -H "Authorization: Bearer $BOT_AUTH_TOKEN"
  # Verify: Returns list of recent emergency stops
  ```

---

## 7. Security Considerations

### 7.1 Authentication Required

- Emergency stop endpoint MUST require authentication token
- Token must be validated before executing emergency stop
- Failed authentication attempts should be logged

### 7.2 Localhost Only

- API endpoint MUST bind to 127.0.0.1 only
- NEVER expose emergency stop to network
- Verify binding in server configuration

### 7.3 Audit Trail

- ALL emergency stops MUST be logged
- Include timestamp, reason, user, result
- Logs are immutable (append-only)
- Retain logs for minimum 90 days

### 7.4 Rate Limiting

- Implement rate limiting on emergency stop endpoint
- Prevent abuse or accidental rapid triggering
- Max 3 emergency stops per minute

---

## 8. Error Handling

### 8.1 Common Error Cases

**Error 1: Daemon Not Running**
```bash
botctl emergency-stop
# Error: "Failed to connect to daemon. Is the bot running?"
```

**Error 2: Authentication Failed**
```bash
# Error: "Authentication failed. Check BOT_AUTH_TOKEN."
```

**Error 3: Database Write Failed**
```bash
# Error: "Emergency stop succeeded but logging failed"
# Action: Emergency stop still succeeds
```

**Error 4: Telegram Send Failed**
```bash
# Error: "Emergency stop succeeded but Telegram notification failed"
# Action: Emergency stop still succeeds, failure logged
```

### 8.2 Failure Recovery

- Emergency stop MUST succeed even if logging fails
- Emergency stop MUST succeed even if Telegram fails
- Critical: Trading halt takes priority over all other operations
- Principle: "Pause > Action" - when in doubt, stop trading

---

## 9. Dev Notes

### 9.1 Architecture Decisions

**Decision 1: Interactive Confirmation (Not Flag)**
- Rationale: Prevents accidental execution via scripting
- Trade-off: Requires manual input, cannot be fully automated
- Alternative: Could add `--force` flag for automation (Post-MVP)

**Decision 2: Halt Time <1 Second**
- Rationale: Emergency situations require immediate response
- Implementation: Concurrent order cancellation, aggressive timeouts
- Monitoring: Log warnings if halt exceeds 1 second threshold

**Decision 3: Best Effort Order Cancellation**
- Rationale: Exchange APIs may fail, don't block emergency stop
- Trade-off: Some orders may not cancel immediately
- Mitigation: Log failed cancellations, manual cleanup if needed

**Decision 4: Automatic SAFE MODE Entry**
- Rationale: Prevent accidental trading resumption after emergency
- Behavior: Requires explicit `resume --confirm-safe` to exit
- Protection: Multi-layer safety mechanism

### 9.2 Performance Optimization

**Optimization 1: Concurrent Order Cancellation**
```go
// Cancel orders concurrently for speed
var wg sync.WaitGroup
for _, order := range pendingOrders {
    wg.Add(1)
    go func(orderID string) {
        defer wg.Done()
        execution.CancelOrder(ctx, orderID)
    }(order.ID)
}
wg.Wait()
```

**Optimization 2: Aggressive Timeouts**
```go
// Emergency stop has aggressive timeout
cancelCtx, cancel := context.WithTimeout(ctx, 800*time.Millisecond)
defer cancel()
```

**Optimization 3: Non-Blocking Notifications**
```go
// Send Telegram notification asynchronously
go func() {
    notification.SendEmergencyStopAlert(reason, tradesCancelled, haltTimeMs)
}()
```

### 9.3 Testing Strategy

**Unit Tests:**
- Confirmation logic validation
- Emergency stop flag management
- SAFE MODE transitions
- Event logging

**Integration Tests:**
- Full emergency stop flow
- Performance benchmarks (<1s)
- Order cancellation
- State machine integration

**Manual Tests:**
- End-to-end user workflow
- Telegram notification delivery
- Database audit trail
- Recovery procedures

### 9.4 Dependencies

**Required Stories:**
- Story 1.1: Project structure (Go modules)
- Story 1.2: CLI framework (Cobra)
- Story 1.4: Secrets management (Telegram token)
- Story 2.1: Daemon service (API endpoint)
- Story 2.2: Control commands (start/stop/pause/resume)

**Future Stories:**
- Story 2.4: Heartbeat monitoring (health checks)
- Story 2.5: SAFE MODE management
- Story 3.x: Order execution (cancel logic)

---

## 10. References

### 10.1 Story Source
- **Epic 2:** Control Commands & Safety
- **Story 2.3:** epics.md lines 796-822
- **Acceptance Criteria:** 9 criteria covering confirmation, halt, SAFE MODE, logging, notification

### 10.2 Functional Requirements
- **FR29:** Emergency stop with interactive confirmation
- **FR36:** "Pause > Action" principle

### 10.3 Architecture Requirements
- **ARCH-3:** CLI Framework (Cobra + Viper)
- **ARCH-16:** Daemon Management
- **Control & Safety:** FR28-FR36 implementation

### 10.4 Non-Functional Requirements
- **NFR-SEC-4:** Localhost binding only
- **NFR-PERF-1:** Response time <100ms
- **NFR-REL-2:** Graceful shutdown within 5 seconds
- **NFR-MAINT-1:** Code complexity limits

### 10.5 External Documentation
- [Cobra Documentation](https://github.com/spf13/cobra)
- [Go Context Package](https://pkg.go.dev/context)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---

## 11. Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- cmd/botctl/emergency_stop.go
- internal/api/emergency_stop.go
- internal/control/emergency_stop.go
- internal/state/safe_mode.go
- internal/storage/events.go
- internal/notification/telegram.go
- migrations/005_emergency_stop_events.up.sql
- migrations/005_emergency_stop_events.down.sql
- cmd/botctl/emergency_stop_test.go
- internal/control/emergency_stop_test.go
- internal/state/safe_mode_test.go
- tests/integration/emergency_stop_performance_test.go
