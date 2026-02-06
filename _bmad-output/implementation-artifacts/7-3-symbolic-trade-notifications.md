# Story 7.3: Notifications Symboliques de Trades

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want notifications for milestone trades,
So that I'm aware of important moments without constant updates.

## Acceptance Criteria

**Given** the first LIVE trade completes
**When** the trade is successful
**Then** Telegram notification sent: "🎉 First LIVE trade completed - Profit: $3.45"

**Given** a trade executes during night hours (00:00-07:00)
**When** the first nocturnal trade completes
**Then** Telegram notification sent: "🌙 First night trade executed while you slept - Profit: $2.80"

**Given** the bot exits SAFE MODE successfully
**When** trading resumes
**Then** Telegram notification sent: "✅ Resumed from SAFE MODE - monitoring active"

**And** Symbolic notifications are sent ONCE per milestone (not repeated)

## Tasks / Subtasks

- [ ] Design symbolic notification system architecture (AC: #1, #2, #3, #4)
  - [ ] Create `internal/notifications/symbolic_events.go`
  - [ ] Define SymbolicEvent enum (FIRST_LIVE_TRADE, FIRST_NIGHT_TRADE, SAFE_MODE_EXIT, etc.)
  - [ ] Define SymbolicNotification struct
  - [ ] Design milestone tracking mechanism (prevent duplicates)
  - [ ] Create notification message templates
  - [ ] Document symbolic notification types
  - [ ] Document notification lifecycle
  - [ ] Add JSON serialization for persistence

- [ ] Implement milestone tracking storage (AC: #4)
  - [ ] Create `internal/notifications/milestone_tracker.go`
  - [ ] Define MilestoneTracker interface
  - [ ] Implement in-memory milestone cache
  - [ ] Implement persistent milestone storage (database)
  - [ ] Track milestones by type and timestamp
  - [ ] Implement HasOccurred(eventType) check
  - [ ] Implement MarkOccurred(eventType) operation
  - [ ] Ensure thread-safe milestone tracking
  - [ ] Add milestone reset capability (for testing)

- [ ] Create database schema for milestones (AC: #4)
  - [ ] Create migration `007_notification_milestones.up.sql`
  - [ ] Table: notification_milestones (milestone_type, first_occurrence, last_notification)
  - [ ] Add unique constraint on milestone_type
  - [ ] Add indexes for efficient lookup
  - [ ] Create corresponding down migration
  - [ ] Document schema design
  - [ ] Add JSONB column for milestone metadata

- [ ] Implement first LIVE trade detection (AC: #1)
  - [ ] Create `internal/notifications/trade_milestones.go`
  - [ ] Implement FirstLiveTradeDetector
  - [ ] Detect when mode transitions to LIVE
  - [ ] Detect when first trade completes in LIVE mode
  - [ ] Extract trade profit for notification
  - [ ] Format notification message with emoji
  - [ ] Check milestone tracker to prevent duplicates
  - [ ] Mark milestone as occurred after notification
  - [ ] Log milestone event

- [ ] Implement first night trade detection (AC: #2)
  - [ ] Implement FirstNightTradeDetector
  - [ ] Define night hours (00:00-07:00 local time)
  - [ ] Detect trades executing during night hours
  - [ ] Track first nocturnal trade milestone
  - [ ] Extract trade profit for notification
  - [ ] Format notification message with moon emoji
  - [ ] Check milestone tracker to prevent duplicates
  - [ ] Mark milestone as occurred after notification
  - [ ] Handle timezone configuration

- [ ] Implement SAFE MODE exit detection (AC: #3)
  - [ ] Create `internal/notifications/system_milestones.go`
  - [ ] Implement SafeModeExitDetector
  - [ ] Detect state transition from SAFE to RUNNING
  - [ ] Verify system is healthy after exit
  - [ ] Format notification message
  - [ ] Include reason for original SAFE MODE entry
  - [ ] Include duration spent in SAFE MODE
  - [ ] Send notification on successful exit
  - [ ] Log milestone event

- [ ] Create notification message templates (AC: #1, #2, #3)
  - [ ] Create `internal/notifications/message_templates.go`
  - [ ] Template: First LIVE trade message
  - [ ] Template: First night trade message
  - [ ] Template: SAFE MODE exit message
  - [ ] Template: Milestone achievement message (generic)
  - [ ] Support dynamic fields (profit, duration, reason)
  - [ ] Include relevant emojis for visual impact
  - [ ] Support markdown formatting for Telegram
  - [ ] Keep messages concise (<280 characters)

- [ ] Implement notification formatter (AC: #1, #2, #3)
  - [ ] Create `internal/notifications/formatter.go`
  - [ ] Implement FormatSymbolicNotification function
  - [ ] Format profit amounts (currency formatting)
  - [ ] Format durations (human-readable)
  - [ ] Format timestamps (localized)
  - [ ] Apply emoji based on event type
  - [ ] Apply markdown formatting
  - [ ] Validate message length
  - [ ] Support message truncation if needed

- [ ] Integrate with trade execution flow (AC: #1, #2)
  - [ ] Hook into trade completion event
  - [ ] Check if trade is first LIVE trade
  - [ ] Check if trade is first night trade
  - [ ] Extract trade result data
  - [ ] Create symbolic notification event
  - [ ] Publish to notification system
  - [ ] Ensure non-blocking notification (async)
  - [ ] Log notification dispatch

- [ ] Integrate with SAFE MODE state manager (AC: #3)
  - [ ] Hook into state transition events
  - [ ] Detect SAFE → RUNNING transition
  - [ ] Extract SAFE MODE entry reason
  - [ ] Calculate SAFE MODE duration
  - [ ] Create symbolic notification event
  - [ ] Publish to notification system
  - [ ] Ensure non-blocking notification (async)
  - [ ] Log notification dispatch

- [ ] Implement notification deduplication (AC: #4)
  - [ ] Create `internal/notifications/deduplicator.go`
  - [ ] Implement NotificationDeduplicator
  - [ ] Check milestone tracker before sending
  - [ ] Prevent duplicate notifications for same milestone
  - [ ] Support milestone reset (for testing)
  - [ ] Log deduplication events
  - [ ] Track attempted duplicate sends
  - [ ] Expose deduplication metrics

- [ ] Implement Telegram sender integration (AC: #1, #2, #3)
  - [ ] Extend existing Telegram client
  - [ ] Add SendSymbolicNotification method
  - [ ] Format message with Telegram markdown
  - [ ] Handle Telegram API errors gracefully
  - [ ] Log send success/failure
  - [ ] Apply rate limiting (reuse existing limiter)
  - [ ] Retry on transient failures
  - [ ] Track notification delivery metrics

- [ ] Create symbolic notification event bus (AC: #1, #2, #3)
  - [ ] Create `internal/events/symbolic_notification_events.go`
  - [ ] Define SymbolicNotificationEvent struct
  - [ ] Implement event publisher
  - [ ] Implement event subscriber
  - [ ] Use Go channels for event routing
  - [ ] Ensure non-blocking publish
  - [ ] Support multiple subscribers
  - [ ] Handle subscriber errors gracefully

- [ ] Implement notification history logging (AC: #4)
  - [ ] Create table: notification_history
  - [ ] Record all symbolic notifications sent
  - [ ] Include milestone_type, timestamp, message, success
  - [ ] Create indexes for efficient queries
  - [ ] Implement query functions (sqlc)
  - [ ] Support notification history retrieval
  - [ ] Support filtering by milestone type
  - [ ] Support pagination

- [ ] Create notification metrics tracking
  - [ ] Track notifications sent by type
  - [ ] Track notification delivery success rate
  - [ ] Track notification latency
  - [ ] Track milestone achievements
  - [ ] Expose metrics via dashboard API
  - [ ] Create monitoring alerts
  - [ ] Log metric updates
  - [ ] Support metric export

- [ ] Implement CLI commands for notifications (debugging)
  - [ ] Create `cmd/botctl/notifications.go`
  - [ ] Command: botctl notifications list
  - [ ] Command: botctl notifications history
  - [ ] Command: botctl notifications test <type>
  - [ ] Command: botctl notifications reset-milestones (dev only)
  - [ ] Display notification history in CLI
  - [ ] Support filtering by milestone type
  - [ ] Format output for human readability

- [ ] Create configuration for symbolic notifications
  - [ ] Add symbolic_notifications section to config.yaml
  - [ ] Config: enabled (default: true)
  - [ ] Config: night_hours_start (default: "00:00")
  - [ ] Config: night_hours_end (default: "07:00")
  - [ ] Config: timezone (default: "UTC")
  - [ ] Config: emoji_enabled (default: true)
  - [ ] Validate configuration on startup
  - [ ] Support config override via CLI

- [ ] Implement additional milestone types
  - [ ] Milestone: First profitable day
  - [ ] Milestone: First $100 profit achieved
  - [ ] Milestone: 100 trades completed
  - [ ] Milestone: 7 days uptime
  - [ ] Milestone: First weekend trade
  - [ ] Milestone: Recovery from incident
  - [ ] Document all milestone types
  - [ ] Make milestones configurable

- [ ] Create comprehensive unit tests for milestone tracking
  - [ ] Test MilestoneTracker initialization
  - [ ] Test HasOccurred returns false initially
  - [ ] Test MarkOccurred persists milestone
  - [ ] Test HasOccurred returns true after mark
  - [ ] Test thread-safety of milestone tracking
  - [ ] Test milestone reset functionality
  - [ ] Test milestone persistence to database
  - [ ] Test milestone retrieval from database

- [ ] Create comprehensive unit tests for event detection
  - [ ] Test FirstLiveTradeDetector with first trade
  - [ ] Test FirstLiveTradeDetector with subsequent trades
  - [ ] Test FirstNightTradeDetector during night hours
  - [ ] Test FirstNightTradeDetector during day hours
  - [ ] Test SafeModeExitDetector on state transition
  - [ ] Test SafeModeExitDetector with no transition
  - [ ] Test event data extraction
  - [ ] Test notification message formatting

- [ ] Create comprehensive unit tests for deduplication
  - [ ] Test first notification sends successfully
  - [ ] Test duplicate notification is blocked
  - [ ] Test deduplication across restarts (persistence)
  - [ ] Test milestone reset allows re-notification
  - [ ] Test concurrent notification attempts
  - [ ] Test deduplication metrics tracking
  - [ ] Test deduplication logging
  - [ ] Test error handling

- [ ] Create comprehensive unit tests for formatters
  - [ ] Test profit amount formatting ($1.23)
  - [ ] Test duration formatting (2h 30m)
  - [ ] Test timestamp formatting (localized)
  - [ ] Test emoji insertion
  - [ ] Test markdown formatting
  - [ ] Test message length validation
  - [ ] Test message truncation
  - [ ] Test special character escaping

- [ ] Create integration tests with Telegram
  - [ ] Test first LIVE trade notification end-to-end
  - [ ] Test first night trade notification end-to-end
  - [ ] Test SAFE MODE exit notification end-to-end
  - [ ] Test notification deduplication end-to-end
  - [ ] Test Telegram API error handling
  - [ ] Test notification retry logic
  - [ ] Test rate limiting behavior
  - [ ] Mock Telegram API for testing

- [ ] Create integration tests with database
  - [ ] Test milestone persistence
  - [ ] Test milestone retrieval
  - [ ] Test notification history logging
  - [ ] Test history retrieval with filters
  - [ ] Test database migration up/down
  - [ ] Test concurrent database access
  - [ ] Test transaction rollback on failure
  - [ ] Use in-memory SQLite for testing

- [ ] Create manual testing scenarios
  - [ ] Scenario: Execute first LIVE trade, verify notification
  - [ ] Scenario: Execute trade at 03:00, verify night notification
  - [ ] Scenario: Trigger SAFE MODE, exit, verify notification
  - [ ] Scenario: Attempt duplicate milestone, verify blocked
  - [ ] Scenario: Test all milestone types
  - [ ] Scenario: Test Telegram API failure handling
  - [ ] Scenario: Test notification history CLI
  - [ ] Document testing results

- [ ] Implement notification preferences (future enhancement)
  - [ ] Allow user to enable/disable specific milestones
  - [ ] Allow user to customize notification messages
  - [ ] Allow user to set custom night hours
  - [ ] Store preferences in database
  - [ ] Provide CLI commands for preference management
  - [ ] Document preference options
  - [ ] Support preference validation
  - [ ] Note: Mark as post-MVP if needed

- [ ] Update dashboard to display milestones
  - [ ] Create milestones section in dashboard
  - [ ] Display achieved milestones
  - [ ] Display pending milestones
  - [ ] Show milestone timestamps
  - [ ] Add visual indicators (badges/icons)
  - [ ] Create API endpoint: GET /milestones
  - [ ] Support milestone filtering
  - [ ] Add refresh capability

- [ ] Update documentation
  - [ ] Document symbolic notification system
  - [ ] Document all milestone types
  - [ ] Document notification message formats
  - [ ] Document milestone tracking mechanism
  - [ ] Document deduplication strategy
  - [ ] Provide configuration examples
  - [ ] Create troubleshooting guide
  - [ ] Document Telegram integration

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements symbolic trade notifications:
- **FR49:** Limitation notifications critiques uniquement (pas de spam)
- **UX-10:** Notifications intelligentes: Critiques + trades symboliques uniquement
- **Epic 7 Story 7.3:** Notifications for milestone trades

See: `_bmad-output/planning-artifacts/epics.md` lines 1712-1737 for Epic 7 Story 7.3 details.

### Symbolic Notification Architecture

**Core Design Principles:**
1. **Milestones are tracked persistently** → Notifications sent ONCE per milestone
2. **Non-blocking notification** → Never block trading on notification failure
3. **Deduplication at source** → Check milestone tracker before sending
4. **Event-driven architecture** → Use Go channels for event routing
5. **Graceful degradation** → Telegram failure does not affect trading

### Symbolic Event Types

**Milestone Event Definitions:**

```go
// internal/notifications/symbolic_events.go
package notifications

import (
	"time"
)

// SymbolicEventType represents types of symbolic milestone events.
type SymbolicEventType string

const (
	// Trade milestones
	EventFirstLiveTrade    SymbolicEventType = "FIRST_LIVE_TRADE"
	EventFirstNightTrade   SymbolicEventType = "FIRST_NIGHT_TRADE"
	EventFirstProfitableDay SymbolicEventType = "FIRST_PROFITABLE_DAY"
	EventFirst100Profit    SymbolicEventType = "FIRST_100_PROFIT"
	EventHundredthTrade    SymbolicEventType = "HUNDREDTH_TRADE"
	EventFirstWeekendTrade SymbolicEventType = "FIRST_WEEKEND_TRADE"

	// System milestones
	EventSafeModeExit       SymbolicEventType = "SAFE_MODE_EXIT"
	EventSevenDaysUptime    SymbolicEventType = "SEVEN_DAYS_UPTIME"
	EventRecoveryFromIncident SymbolicEventType = "RECOVERY_FROM_INCIDENT"
)

// String returns the string representation of the event type.
func (e SymbolicEventType) String() string {
	return string(e)
}

// SymbolicEvent represents a symbolic milestone event.
type SymbolicEvent struct {
	Type      SymbolicEventType      `json:"type"`
	Timestamp time.Time              `json:"timestamp"`
	Data      map[string]interface{} `json:"data"`
}

// SymbolicNotification represents a notification for a symbolic milestone.
type SymbolicNotification struct {
	EventType   SymbolicEventType `json:"event_type" db:"event_type"`
	Message     string            `json:"message"`
	Emoji       string            `json:"emoji"`
	Timestamp   time.Time         `json:"timestamp" db:"timestamp"`
	TradeID     string            `json:"trade_id,omitempty" db:"trade_id"`
	ProfitUSD   float64           `json:"profit_usd,omitempty" db:"profit_usd"`
	Metadata    map[string]string `json:"metadata,omitempty" db:"metadata"`
	Sent        bool              `json:"sent" db:"sent"`
	SentAt      *time.Time        `json:"sent_at,omitempty" db:"sent_at"`
	Error       string            `json:"error,omitempty" db:"error"`
}

// NightHoursConfig defines night hours configuration.
type NightHoursConfig struct {
	StartHour int    // 0-23
	EndHour   int    // 0-23
	Timezone  string // IANA timezone (e.g., "Europe/Paris", "UTC")
}

// DefaultNightHoursConfig returns default night hours configuration.
func DefaultNightHoursConfig() NightHoursConfig {
	return NightHoursConfig{
		StartHour: 0,  // 00:00
		EndHour:   7,  // 07:00
		Timezone:  "UTC",
	}
}

// IsNightTime checks if the given time is within night hours.
func (c NightHoursConfig) IsNightTime(t time.Time) bool {
	// Load timezone
	loc, err := time.LoadLocation(c.Timezone)
	if err != nil {
		// Fallback to UTC on error
		loc = time.UTC
	}

	// Convert to configured timezone
	localTime := t.In(loc)
	hour := localTime.Hour()

	// Check if within night hours
	// Handle case where end hour is after midnight (e.g., 22:00-07:00)
	if c.StartHour < c.EndHour {
		// Simple case: 00:00-07:00
		return hour >= c.StartHour && hour < c.EndHour
	}

	// Complex case: 22:00-07:00 (crosses midnight)
	return hour >= c.StartHour || hour < c.EndHour
}
```

### Milestone Tracker Implementation

**Persistent Milestone Tracking:**

```go
// internal/notifications/milestone_tracker.go
package notifications

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/storage"
)

// MilestoneTracker tracks which symbolic milestones have occurred.
type MilestoneTracker struct {
	mu sync.RWMutex

	// In-memory cache for fast lookups
	cache map[SymbolicEventType]*MilestoneRecord

	// Database storage for persistence
	store storage.Store
}

// MilestoneRecord represents a recorded milestone occurrence.
type MilestoneRecord struct {
	EventType        SymbolicEventType `json:"event_type" db:"event_type"`
	FirstOccurrence  time.Time         `json:"first_occurrence" db:"first_occurrence"`
	LastNotification time.Time         `json:"last_notification" db:"last_notification"`
	OccurrenceCount  int               `json:"occurrence_count" db:"occurrence_count"`
}

// NewMilestoneTracker creates a new milestone tracker.
func NewMilestoneTracker(store storage.Store) (*MilestoneTracker, error) {
	tracker := &MilestoneTracker{
		cache: make(map[SymbolicEventType]*MilestoneRecord),
		store: store,
	}

	// Load existing milestones from database
	if err := tracker.loadFromDatabase(context.Background()); err != nil {
		return nil, fmt.Errorf("loading milestones from database: %w", err)
	}

	return tracker, nil
}

// loadFromDatabase loads milestone records from database into cache.
func (t *MilestoneTracker) loadFromDatabase(ctx context.Context) error {
	milestones, err := t.store.GetAllMilestones(ctx)
	if err != nil {
		return fmt.Errorf("fetching milestones: %w", err)
	}

	t.mu.Lock()
	defer t.mu.Unlock()

	for _, milestone := range milestones {
		t.cache[milestone.EventType] = &milestone
	}

	log.Info().
		Int("count", len(milestones)).
		Msg("loaded milestones from database")

	return nil
}

// HasOccurred checks if a milestone has occurred before.
func (t *MilestoneTracker) HasOccurred(eventType SymbolicEventType) bool {
	t.mu.RLock()
	defer t.mu.RUnlock()

	_, exists := t.cache[eventType]
	return exists
}

// MarkOccurred marks a milestone as occurred.
func (t *MilestoneTracker) MarkOccurred(ctx context.Context, eventType SymbolicEventType) error {
	t.mu.Lock()
	defer t.mu.Unlock()

	now := time.Now()

	// Check if already exists
	record, exists := t.cache[eventType]
	if exists {
		// Update occurrence count and last notification
		record.OccurrenceCount++
		record.LastNotification = now

		log.Debug().
			Str("event_type", eventType.String()).
			Int("occurrence_count", record.OccurrenceCount).
			Msg("milestone already occurred, incrementing count")

		// Update in database
		if err := t.store.UpdateMilestone(ctx, *record); err != nil {
			return fmt.Errorf("updating milestone in database: %w", err)
		}

		return nil
	}

	// Create new milestone record
	record = &MilestoneRecord{
		EventType:        eventType,
		FirstOccurrence:  now,
		LastNotification: now,
		OccurrenceCount:  1,
	}

	// Add to cache
	t.cache[eventType] = record

	// Persist to database
	if err := t.store.InsertMilestone(ctx, *record); err != nil {
		// Rollback cache on database error
		delete(t.cache, eventType)
		return fmt.Errorf("inserting milestone to database: %w", err)
	}

	log.Info().
		Str("event_type", eventType.String()).
		Time("first_occurrence", now).
		Msg("milestone marked as occurred")

	return nil
}

// GetMilestone retrieves a milestone record.
func (t *MilestoneTracker) GetMilestone(eventType SymbolicEventType) (*MilestoneRecord, bool) {
	t.mu.RLock()
	defer t.mu.RUnlock()

	record, exists := t.cache[eventType]
	return record, exists
}

// GetAllMilestones returns all milestone records.
func (t *MilestoneTracker) GetAllMilestones() []MilestoneRecord {
	t.mu.RLock()
	defer t.mu.RUnlock()

	records := make([]MilestoneRecord, 0, len(t.cache))
	for _, record := range t.cache {
		records = append(records, *record)
	}

	return records
}

// Reset clears a specific milestone (for testing/debugging).
func (t *MilestoneTracker) Reset(ctx context.Context, eventType SymbolicEventType) error {
	t.mu.Lock()
	defer t.mu.Unlock()

	// Remove from cache
	delete(t.cache, eventType)

	// Remove from database
	if err := t.store.DeleteMilestone(ctx, eventType.String()); err != nil {
		return fmt.Errorf("deleting milestone from database: %w", err)
	}

	log.Warn().
		Str("event_type", eventType.String()).
		Msg("milestone reset (cleared)")

	return nil
}

// ResetAll clears all milestones (for testing/debugging).
func (t *MilestoneTracker) ResetAll(ctx context.Context) error {
	t.mu.Lock()
	defer t.mu.Unlock()

	// Clear cache
	t.cache = make(map[SymbolicEventType]*MilestoneRecord)

	// Clear database
	if err := t.store.DeleteAllMilestones(ctx); err != nil {
		return fmt.Errorf("deleting all milestones from database: %w", err)
	}

	log.Warn().Msg("all milestones reset (cleared)")

	return nil
}
```

### Trade Milestone Detection

**First LIVE Trade & First Night Trade:**

```go
// internal/notifications/trade_milestones.go
package notifications

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/trading/execution"
)

// TradeMilestoneDetector detects trade-related symbolic milestones.
type TradeMilestoneDetector struct {
	tracker          *MilestoneTracker
	nightHoursConfig NightHoursConfig
	notifier         *SymbolicNotifier
}

// NewTradeMilestoneDetector creates a new trade milestone detector.
func NewTradeMilestoneDetector(
	tracker *MilestoneTracker,
	nightHoursConfig NightHoursConfig,
	notifier *SymbolicNotifier,
) *TradeMilestoneDetector {
	return &TradeMilestoneDetector{
		tracker:          tracker,
		nightHoursConfig: nightHoursConfig,
		notifier:         notifier,
	}
}

// OnTradeCompleted is called when a trade completes successfully.
func (d *TradeMilestoneDetector) OnTradeCompleted(ctx context.Context, trade *execution.TradeResult) error {
	// Check first LIVE trade milestone
	if err := d.checkFirstLiveTrade(ctx, trade); err != nil {
		log.Error().Err(err).Msg("failed to check first LIVE trade milestone")
		// Don't fail the trade on notification error
	}

	// Check first night trade milestone
	if err := d.checkFirstNightTrade(ctx, trade); err != nil {
		log.Error().Err(err).Msg("failed to check first night trade milestone")
		// Don't fail the trade on notification error
	}

	return nil
}

// checkFirstLiveTrade checks if this is the first LIVE trade.
func (d *TradeMilestoneDetector) checkFirstLiveTrade(ctx context.Context, trade *execution.TradeResult) error {
	// Only for LIVE trades (not dry-run or paper)
	if trade.DryRun {
		return nil
	}

	// Check if milestone already occurred
	if d.tracker.HasOccurred(EventFirstLiveTrade) {
		log.Debug().Msg("first LIVE trade milestone already achieved")
		return nil
	}

	// This is the first LIVE trade!
	log.Info().
		Str("trade_id", trade.TradeID).
		Float64("profit_usd", trade.NetProfit).
		Msg("MILESTONE: First LIVE trade completed")

	// Create notification
	notification := &SymbolicNotification{
		EventType: EventFirstLiveTrade,
		Message:   fmt.Sprintf("🎉 First LIVE trade completed - Profit: $%.2f", trade.NetProfit),
		Emoji:     "🎉",
		Timestamp: time.Now(),
		TradeID:   trade.TradeID,
		ProfitUSD: trade.NetProfit,
		Metadata: map[string]string{
			"pair":   trade.Pair,
			"amount": fmt.Sprintf("%.2f", trade.ActualAmount),
		},
	}

	// Send notification
	if err := d.notifier.SendSymbolicNotification(ctx, notification); err != nil {
		return fmt.Errorf("sending first LIVE trade notification: %w", err)
	}

	// Mark milestone as occurred
	if err := d.tracker.MarkOccurred(ctx, EventFirstLiveTrade); err != nil {
		return fmt.Errorf("marking first LIVE trade milestone: %w", err)
	}

	return nil
}

// checkFirstNightTrade checks if this is the first night trade.
func (d *TradeMilestoneDetector) checkFirstNightTrade(ctx context.Context, trade *execution.TradeResult) error {
	// Check if trade occurred during night hours
	if !d.nightHoursConfig.IsNightTime(trade.Timestamp) {
		log.Debug().
			Time("trade_time", trade.Timestamp).
			Msg("trade not during night hours")
		return nil
	}

	// Check if milestone already occurred
	if d.tracker.HasOccurred(EventFirstNightTrade) {
		log.Debug().Msg("first night trade milestone already achieved")
		return nil
	}

	// This is the first night trade!
	log.Info().
		Str("trade_id", trade.TradeID).
		Time("trade_time", trade.Timestamp).
		Float64("profit_usd", trade.NetProfit).
		Msg("MILESTONE: First night trade completed")

	// Create notification
	notification := &SymbolicNotification{
		EventType: EventFirstNightTrade,
		Message:   fmt.Sprintf("🌙 First night trade executed while you slept - Profit: $%.2f", trade.NetProfit),
		Emoji:     "🌙",
		Timestamp: time.Now(),
		TradeID:   trade.TradeID,
		ProfitUSD: trade.NetProfit,
		Metadata: map[string]string{
			"pair":       trade.Pair,
			"trade_time": trade.Timestamp.Format("15:04:05"),
		},
	}

	// Send notification
	if err := d.notifier.SendSymbolicNotification(ctx, notification); err != nil {
		return fmt.Errorf("sending first night trade notification: %w", err)
	}

	// Mark milestone as occurred
	if err := d.tracker.MarkOccurred(ctx, EventFirstNightTrade); err != nil {
		return fmt.Errorf("marking first night trade milestone: %w", err)
	}

	return nil
}
```

### System Milestone Detection

**SAFE MODE Exit:**

```go
// internal/notifications/system_milestones.go
package notifications

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"
)

// SystemMilestoneDetector detects system-related symbolic milestones.
type SystemMilestoneDetector struct {
	tracker  *MilestoneTracker
	notifier *SymbolicNotifier
}

// NewSystemMilestoneDetector creates a new system milestone detector.
func NewSystemMilestoneDetector(tracker *MilestoneTracker, notifier *SymbolicNotifier) *SystemMilestoneDetector {
	return &SystemMilestoneDetector{
		tracker:  tracker,
		notifier: notifier,
	}
}

// OnSafeModeExit is called when the bot exits SAFE MODE successfully.
func (d *SystemMilestoneDetector) OnSafeModeExit(ctx context.Context, entryReason string, duration time.Duration) error {
	log.Info().
		Str("entry_reason", entryReason).
		Dur("duration", duration).
		Msg("MILESTONE: Exited SAFE MODE successfully")

	// Create notification
	durationStr := formatDuration(duration)
	notification := &SymbolicNotification{
		EventType: EventSafeModeExit,
		Message:   fmt.Sprintf("✅ Resumed from SAFE MODE - monitoring active (was paused for %s)", durationStr),
		Emoji:     "✅",
		Timestamp: time.Now(),
		Metadata: map[string]string{
			"entry_reason": entryReason,
			"duration":     durationStr,
		},
	}

	// Send notification
	if err := d.notifier.SendSymbolicNotification(ctx, notification); err != nil {
		return fmt.Errorf("sending SAFE MODE exit notification: %w", err)
	}

	// NOTE: We DO NOT mark this as "occurred" in milestone tracker
	// because SAFE MODE exit can happen multiple times and we want
	// notifications each time for awareness.

	return nil
}

// formatDuration formats a duration in human-readable form.
func formatDuration(d time.Duration) string {
	if d < time.Minute {
		return fmt.Sprintf("%ds", int(d.Seconds()))
	}
	if d < time.Hour {
		return fmt.Sprintf("%dm", int(d.Minutes()))
	}
	if d < 24*time.Hour {
		hours := int(d.Hours())
		minutes := int(d.Minutes()) % 60
		if minutes > 0 {
			return fmt.Sprintf("%dh %dm", hours, minutes)
		}
		return fmt.Sprintf("%dh", hours)
	}

	days := int(d.Hours()) / 24
	hours := int(d.Hours()) % 24
	if hours > 0 {
		return fmt.Sprintf("%dd %dh", days, hours)
	}
	return fmt.Sprintf("%dd", days)
}
```

### Symbolic Notifier Implementation

**Telegram Integration:**

```go
// internal/notifications/symbolic_notifier.go
package notifications

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/telegram"
)

// SymbolicNotifier sends symbolic milestone notifications via Telegram.
type SymbolicNotifier struct {
	telegramClient *telegram.Client
	store          storage.Store
	deduplicator   *NotificationDeduplicator
}

// NewSymbolicNotifier creates a new symbolic notifier.
func NewSymbolicNotifier(
	telegramClient *telegram.Client,
	store storage.Store,
	deduplicator *NotificationDeduplicator,
) *SymbolicNotifier {
	return &SymbolicNotifier{
		telegramClient: telegramClient,
		store:          store,
		deduplicator:   deduplicator,
	}
}

// SendSymbolicNotification sends a symbolic notification via Telegram.
func (n *SymbolicNotifier) SendSymbolicNotification(ctx context.Context, notification *SymbolicNotification) error {
	// Check deduplication
	if n.deduplicator.ShouldBlock(notification.EventType) {
		log.Debug().
			Str("event_type", notification.EventType.String()).
			Msg("symbolic notification blocked by deduplicator")
		return nil // Not an error, just blocked
	}

	// Format message for Telegram
	message := n.formatMessageForTelegram(notification)

	// Send to Telegram (non-blocking)
	go func() {
		sendCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()

		if err := n.telegramClient.SendMessage(sendCtx, message); err != nil {
			log.Error().
				Err(err).
				Str("event_type", notification.EventType.String()).
				Msg("failed to send symbolic notification to Telegram")

			// Record failure in database
			notification.Sent = false
			notification.Error = err.Error()
		} else {
			log.Info().
				Str("event_type", notification.EventType.String()).
				Msg("symbolic notification sent successfully")

			// Record success
			notification.Sent = true
			now := time.Now()
			notification.SentAt = &now
		}

		// Persist notification to history
		if err := n.store.InsertNotificationHistory(sendCtx, *notification); err != nil {
			log.Error().Err(err).Msg("failed to persist notification history")
		}
	}()

	return nil
}

// formatMessageForTelegram formats a symbolic notification for Telegram.
func (n *SymbolicNotifier) formatMessageForTelegram(notification *SymbolicNotification) string {
	// Use Telegram markdown formatting
	// Escape special characters if needed
	message := notification.Message

	// Add timestamp footer
	timestamp := notification.Timestamp.Format("2006-01-02 15:04:05 MST")
	message += fmt.Sprintf("\n\n_Timestamp: %s_", timestamp)

	// Add trade ID if present
	if notification.TradeID != "" {
		message += fmt.Sprintf("\nTrade ID: `%s`", notification.TradeID)
	}

	return message
}
```

### Notification Deduplicator

**Prevent Duplicate Notifications:**

```go
// internal/notifications/deduplicator.go
package notifications

import (
	"sync"

	"github.com/rs/zerolog/log"
)

// NotificationDeduplicator prevents duplicate symbolic notifications.
type NotificationDeduplicator struct {
	mu sync.RWMutex

	tracker *MilestoneTracker
}

// NewNotificationDeduplicator creates a new notification deduplicator.
func NewNotificationDeduplicator(tracker *MilestoneTracker) *NotificationDeduplicator {
	return &NotificationDeduplicator{
		tracker: tracker,
	}
}

// ShouldBlock returns true if the notification should be blocked (duplicate).
func (d *NotificationDeduplicator) ShouldBlock(eventType SymbolicEventType) bool {
	d.mu.RLock()
	defer d.mu.RUnlock()

	// Check if milestone has already occurred
	hasOccurred := d.tracker.HasOccurred(eventType)

	if hasOccurred {
		log.Debug().
			Str("event_type", eventType.String()).
			Msg("blocking duplicate symbolic notification")
	}

	return hasOccurred
}
```

### Database Schema

**Milestone Tracking Tables:**

```sql
-- migrations/007_notification_milestones.up.sql

-- Table for tracking symbolic milestones (prevent duplicates)
CREATE TABLE IF NOT EXISTS notification_milestones (
    event_type VARCHAR(50) PRIMARY KEY,
    first_occurrence TIMESTAMP NOT NULL,
    last_notification TIMESTAMP NOT NULL,
    occurrence_count INTEGER DEFAULT 1,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Index for queries
CREATE INDEX IF NOT EXISTS idx_notification_milestones_first_occurrence
ON notification_milestones(first_occurrence DESC);

-- Table for notification history (audit trail)
CREATE TABLE IF NOT EXISTS notification_history (
    id SERIAL PRIMARY KEY,
    event_type VARCHAR(50) NOT NULL,
    message TEXT NOT NULL,
    emoji VARCHAR(10),
    trade_id VARCHAR(36),
    profit_usd DECIMAL(20, 6),
    metadata JSONB,
    sent BOOLEAN NOT NULL DEFAULT FALSE,
    sent_at TIMESTAMP,
    error TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for notification history
CREATE INDEX IF NOT EXISTS idx_notification_history_event_type
ON notification_history(event_type);

CREATE INDEX IF NOT EXISTS idx_notification_history_created_at
ON notification_history(created_at DESC);

CREATE INDEX IF NOT EXISTS idx_notification_history_sent
ON notification_history(sent);

-- Comments
COMMENT ON TABLE notification_milestones IS 'Tracks symbolic milestones to prevent duplicate notifications';
COMMENT ON TABLE notification_history IS 'Complete history of all symbolic notifications sent';
COMMENT ON COLUMN notification_milestones.event_type IS 'Unique milestone type (e.g., FIRST_LIVE_TRADE)';
COMMENT ON COLUMN notification_milestones.first_occurrence IS 'When this milestone was first achieved';
COMMENT ON COLUMN notification_milestones.last_notification IS 'When the last notification for this milestone was sent';
COMMENT ON COLUMN notification_milestones.occurrence_count IS 'Number of times milestone occurred (for metrics)';
```

```sql
-- migrations/007_notification_milestones.down.sql

-- Drop tables
DROP TABLE IF EXISTS notification_history;
DROP TABLE IF EXISTS notification_milestones;
```

### Database Queries (sqlc)

**Type-Safe Milestone Queries:**

```sql
-- internal/storage/queries/notification_queries.sql

-- name: GetAllMilestones :many
SELECT
    event_type,
    first_occurrence,
    last_notification,
    occurrence_count,
    metadata
FROM notification_milestones
ORDER BY first_occurrence DESC;

-- name: GetMilestone :one
SELECT
    event_type,
    first_occurrence,
    last_notification,
    occurrence_count,
    metadata
FROM notification_milestones
WHERE event_type = $1;

-- name: InsertMilestone :exec
INSERT INTO notification_milestones (
    event_type,
    first_occurrence,
    last_notification,
    occurrence_count,
    metadata
) VALUES ($1, $2, $3, $4, $5);

-- name: UpdateMilestone :exec
UPDATE notification_milestones
SET
    last_notification = $2,
    occurrence_count = $3,
    updated_at = NOW()
WHERE event_type = $1;

-- name: DeleteMilestone :exec
DELETE FROM notification_milestones
WHERE event_type = $1;

-- name: DeleteAllMilestones :exec
DELETE FROM notification_milestones;

-- name: InsertNotificationHistory :exec
INSERT INTO notification_history (
    event_type,
    message,
    emoji,
    trade_id,
    profit_usd,
    metadata,
    sent,
    sent_at,
    error
) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9);

-- name: GetNotificationHistory :many
SELECT
    id,
    event_type,
    message,
    emoji,
    trade_id,
    profit_usd,
    metadata,
    sent,
    sent_at,
    error,
    created_at
FROM notification_history
ORDER BY created_at DESC
LIMIT $1
OFFSET $2;

-- name: GetNotificationHistoryByType :many
SELECT
    id,
    event_type,
    message,
    emoji,
    trade_id,
    profit_usd,
    metadata,
    sent,
    sent_at,
    error,
    created_at
FROM notification_history
WHERE event_type = $1
ORDER BY created_at DESC
LIMIT $2
OFFSET $3;

-- name: GetNotificationStats :one
SELECT
    COUNT(*) AS total_sent,
    COUNT(*) FILTER (WHERE sent = TRUE) AS successful,
    COUNT(*) FILTER (WHERE sent = FALSE) AS failed,
    COUNT(DISTINCT event_type) AS unique_milestones
FROM notification_history;
```

### CLI Commands

**Notification Management:**

```go
// cmd/botctl/notifications.go
package main

import (
	"context"
	"fmt"
	"os"
	"text/tabwriter"
	"time"

	"github.com/spf13/cobra"

	"github.com/marcel/bot_Abritage/internal/notifications"
	"github.com/marcel/bot_Abritage/internal/storage"
)

var notificationsCmd = &cobra.Command{
	Use:   "notifications",
	Short: "Manage symbolic notifications and milestones",
	Long:  "Commands for viewing notification history and managing milestones",
}

var notificationsListCmd = &cobra.Command{
	Use:   "list",
	Short: "List all achieved milestones",
	RunE:  runNotificationsList,
}

var notificationsHistoryCmd = &cobra.Command{
	Use:   "history [event_type]",
	Short: "View notification history (optionally filter by event type)",
	Args:  cobra.MaximumNArgs(1),
	RunE:  runNotificationsHistory,
}

var notificationsTestCmd = &cobra.Command{
	Use:   "test <event_type>",
	Short: "Send a test notification for an event type",
	Args:  cobra.ExactArgs(1),
	RunE:  runNotificationsTest,
}

var notificationsResetCmd = &cobra.Command{
	Use:   "reset-milestones",
	Short: "Reset all milestones (development only - USE WITH CAUTION)",
	RunE:  runNotificationsReset,
}

func init() {
	notificationsCmd.AddCommand(notificationsListCmd)
	notificationsCmd.AddCommand(notificationsHistoryCmd)
	notificationsCmd.AddCommand(notificationsTestCmd)
	notificationsCmd.AddCommand(notificationsResetCmd)

	rootCmd.AddCommand(notificationsCmd)
}

func runNotificationsList(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Initialize storage
	store, err := storage.NewStore(config.DatabaseURL)
	if err != nil {
		return fmt.Errorf("initializing storage: %w", err)
	}
	defer store.Close()

	// Get all milestones
	milestones, err := store.GetAllMilestones(ctx)
	if err != nil {
		return fmt.Errorf("fetching milestones: %w", err)
	}

	if len(milestones) == 0 {
		fmt.Println("No milestones achieved yet.")
		return nil
	}

	fmt.Printf("Achieved Milestones (%d)\n", len(milestones))
	fmt.Printf("===================\n\n")

	// Create tabwriter for aligned output
	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "Event Type\tFirst Achieved\tLast Notification\tCount")
	fmt.Fprintln(w, "----------\t--------------\t-----------------\t-----")

	for _, milestone := range milestones {
		fmt.Fprintf(w, "%s\t%s\t%s\t%d\n",
			milestone.EventType,
			milestone.FirstOccurrence.Format("2006-01-02 15:04"),
			milestone.LastNotification.Format("2006-01-02 15:04"),
			milestone.OccurrenceCount,
		)
	}

	w.Flush()

	return nil
}

func runNotificationsHistory(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Initialize storage
	store, err := storage.NewStore(config.DatabaseURL)
	if err != nil {
		return fmt.Errorf("initializing storage: %w", err)
	}
	defer store.Close()

	// Get notification history
	var history []notifications.SymbolicNotification
	if len(args) > 0 {
		// Filter by event type
		eventType := args[0]
		history, err = store.GetNotificationHistoryByType(ctx, eventType, 50, 0)
	} else {
		// Get all
		history, err = store.GetNotificationHistory(ctx, 50, 0)
	}

	if err != nil {
		return fmt.Errorf("fetching notification history: %w", err)
	}

	if len(history) == 0 {
		fmt.Println("No notification history found.")
		return nil
	}

	fmt.Printf("Notification History (%d)\n", len(history))
	fmt.Printf("=====================\n\n")

	// Display each notification
	for _, notif := range history {
		status := "✅ Sent"
		if !notif.Sent {
			status = "❌ Failed"
		}

		fmt.Printf("%s %s\n", notif.Emoji, notif.EventType)
		fmt.Printf("  Message: %s\n", notif.Message)
		fmt.Printf("  Status: %s\n", status)
		fmt.Printf("  Timestamp: %s\n", notif.Timestamp.Format("2006-01-02 15:04:05 MST"))
		if notif.TradeID != "" {
			fmt.Printf("  Trade ID: %s\n", notif.TradeID)
		}
		if notif.ProfitUSD != 0 {
			fmt.Printf("  Profit: $%.2f\n", notif.ProfitUSD)
		}
		if notif.Error != "" {
			fmt.Printf("  Error: %s\n", notif.Error)
		}
		fmt.Println()
	}

	return nil
}

func runNotificationsTest(cmd *cobra.Command, args []string) error {
	eventType := args[0]

	fmt.Printf("Sending test notification for event: %s\n", eventType)
	fmt.Println("(Not implemented in MVP - manual testing required)")

	return nil
}

func runNotificationsReset(cmd *cobra.Command, args []string) error {
	fmt.Println("⚠️  WARNING: This will reset ALL milestones!")
	fmt.Println("Notifications will be sent again for milestones that occur after reset.")
	fmt.Println()
	fmt.Print("Are you sure? Type 'CONFIRM' to proceed: ")

	var confirmation string
	fmt.Scanln(&confirmation)

	if confirmation != "CONFIRM" {
		fmt.Println("Reset cancelled.")
		return nil
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Initialize storage
	store, err := storage.NewStore(config.DatabaseURL)
	if err != nil {
		return fmt.Errorf("initializing storage: %w", err)
	}
	defer store.Close()

	// Initialize tracker
	tracker, err := notifications.NewMilestoneTracker(store)
	if err != nil {
		return fmt.Errorf("initializing milestone tracker: %w", err)
	}

	// Reset all milestones
	if err := tracker.ResetAll(ctx); err != nil {
		return fmt.Errorf("resetting milestones: %w", err)
	}

	fmt.Println("✅ All milestones reset successfully.")

	return nil
}
```

### Unit Tests

**Milestone Tracker Tests:**

```go
// internal/notifications/milestone_tracker_test.go
package notifications

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestMilestoneTracker_MarkAndCheck(t *testing.T) {
	ctx := context.Background()

	// Use in-memory store for testing
	store := newInMemoryStore()
	tracker, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	// Initially, milestone should not have occurred
	assert.False(t, tracker.HasOccurred(EventFirstLiveTrade))

	// Mark milestone as occurred
	err = tracker.MarkOccurred(ctx, EventFirstLiveTrade)
	require.NoError(t, err)

	// Now it should be marked
	assert.True(t, tracker.HasOccurred(EventFirstLiveTrade))

	// Get milestone record
	record, exists := tracker.GetMilestone(EventFirstLiveTrade)
	assert.True(t, exists)
	assert.Equal(t, EventFirstLiveTrade, record.EventType)
	assert.Equal(t, 1, record.OccurrenceCount)
}

func TestMilestoneTracker_Reset(t *testing.T) {
	ctx := context.Background()

	store := newInMemoryStore()
	tracker, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	// Mark milestone
	err = tracker.MarkOccurred(ctx, EventFirstLiveTrade)
	require.NoError(t, err)
	assert.True(t, tracker.HasOccurred(EventFirstLiveTrade))

	// Reset milestone
	err = tracker.Reset(ctx, EventFirstLiveTrade)
	require.NoError(t, err)

	// Should no longer be marked
	assert.False(t, tracker.HasOccurred(EventFirstLiveTrade))
}

func TestMilestoneTracker_Persistence(t *testing.T) {
	ctx := context.Background()

	store := newInMemoryStore()

	// Create first tracker and mark milestone
	tracker1, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	err = tracker1.MarkOccurred(ctx, EventFirstLiveTrade)
	require.NoError(t, err)

	// Create second tracker (simulates restart)
	tracker2, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	// Milestone should still be marked after "restart"
	assert.True(t, tracker2.HasOccurred(EventFirstLiveTrade))
}

func TestNightHoursConfig_IsNightTime(t *testing.T) {
	config := NightHoursConfig{
		StartHour: 0,
		EndHour:   7,
		Timezone:  "UTC",
	}

	tests := []struct {
		name     string
		hour     int
		expected bool
	}{
		{"midnight", 0, true},
		{"3am", 3, true},
		{"6am", 6, true},
		{"7am", 7, false},
		{"noon", 12, false},
		{"6pm", 18, false},
		{"11pm", 23, false},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			testTime := time.Date(2026, 2, 6, tt.hour, 0, 0, 0, time.UTC)
			result := config.IsNightTime(testTime)
			assert.Equal(t, tt.expected, result)
		})
	}
}

func TestNightHoursConfig_CrossMidnight(t *testing.T) {
	// Night hours from 22:00 to 07:00 (crosses midnight)
	config := NightHoursConfig{
		StartHour: 22,
		EndHour:   7,
		Timezone:  "UTC",
	}

	tests := []struct {
		name     string
		hour     int
		expected bool
	}{
		{"10pm", 22, true},
		{"11pm", 23, true},
		{"midnight", 0, true},
		{"3am", 3, true},
		{"6am", 6, true},
		{"7am", 7, false},
		{"noon", 12, false},
		{"9pm", 21, false},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			testTime := time.Date(2026, 2, 6, tt.hour, 0, 0, 0, time.UTC)
			result := config.IsNightTime(testTime)
			assert.Equal(t, tt.expected, result)
		})
	}
}
```

**Trade Milestone Detection Tests:**

```go
// internal/notifications/trade_milestones_test.go
package notifications

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/trading/execution"
)

func TestTradeMilestoneDetector_FirstLiveTrade(t *testing.T) {
	ctx := context.Background()

	store := newInMemoryStore()
	tracker, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	notifier := newMockNotifier()
	detector := NewTradeMilestoneDetector(tracker, DefaultNightHoursConfig(), notifier)

	// Create LIVE trade result
	trade := &execution.TradeResult{
		TradeID:   "trade-123",
		DryRun:    false, // LIVE
		Success:   true,
		NetProfit: 5.50,
		Pair:      "xDai/USDT",
		Timestamp: time.Now(),
	}

	// First LIVE trade should trigger notification
	err = detector.OnTradeCompleted(ctx, trade)
	require.NoError(t, err)

	// Check milestone was marked
	assert.True(t, tracker.HasOccurred(EventFirstLiveTrade))

	// Check notification was sent
	assert.Equal(t, 1, notifier.sentCount)
	assert.Contains(t, notifier.lastMessage, "First LIVE trade")

	// Second LIVE trade should NOT trigger notification
	trade2 := &execution.TradeResult{
		TradeID:   "trade-124",
		DryRun:    false,
		Success:   true,
		NetProfit: 3.20,
		Timestamp: time.Now(),
	}

	err = detector.OnTradeCompleted(ctx, trade2)
	require.NoError(t, err)

	// Notification count should still be 1
	assert.Equal(t, 1, notifier.sentCount)
}

func TestTradeMilestoneDetector_FirstNightTrade(t *testing.T) {
	ctx := context.Background()

	store := newInMemoryStore()
	tracker, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	notifier := newMockNotifier()
	nightConfig := NightHoursConfig{
		StartHour: 0,
		EndHour:   7,
		Timezone:  "UTC",
	}
	detector := NewTradeMilestoneDetector(tracker, nightConfig, notifier)

	// Create trade during night hours (3am)
	nightTime := time.Date(2026, 2, 6, 3, 0, 0, 0, time.UTC)
	trade := &execution.TradeResult{
		TradeID:   "trade-night",
		DryRun:    false,
		Success:   true,
		NetProfit: 2.80,
		Timestamp: nightTime,
	}

	// First night trade should trigger notification
	err = detector.OnTradeCompleted(ctx, trade)
	require.NoError(t, err)

	// Check milestone was marked
	assert.True(t, tracker.HasOccurred(EventFirstNightTrade))

	// Check notification was sent
	assert.Equal(t, 1, notifier.sentCount)
	assert.Contains(t, notifier.lastMessage, "night trade")
}

func TestTradeMilestoneDetector_DryRunIgnored(t *testing.T) {
	ctx := context.Background()

	store := newInMemoryStore()
	tracker, err := NewMilestoneTracker(store)
	require.NoError(t, err)

	notifier := newMockNotifier()
	detector := NewTradeMilestoneDetector(tracker, DefaultNightHoursConfig(), notifier)

	// Create DRY-RUN trade
	trade := &execution.TradeResult{
		TradeID:   "trade-dry",
		DryRun:    true, // DRY-RUN
		Success:   true,
		NetProfit: 5.50,
		Timestamp: time.Now(),
	}

	// Dry-run trade should NOT trigger milestone
	err = detector.OnTradeCompleted(ctx, trade)
	require.NoError(t, err)

	// Milestone should NOT be marked
	assert.False(t, tracker.HasOccurred(EventFirstLiveTrade))

	// No notification sent
	assert.Equal(t, 0, notifier.sentCount)
}
```

### Critical Go Patterns

**🚨 SYMBOLIC NOTIFICATION GOLDEN RULES:**

1. **ALWAYS check milestone tracker before sending** → Prevent duplicate notifications
2. **ALWAYS mark milestone after notification** → Ensure one-time notification
3. **NEVER block trading on notification failure** → Notifications are non-critical
4. **ALWAYS persist milestones to database** → Survive restarts
5. **ALWAYS use async notification sending** → Non-blocking via goroutines
6. **NEVER send spam** → Only meaningful milestones
7. **ALWAYS include context in notifications** → Profit, timestamp, trade ID
8. **ALWAYS log milestone achievements** → Audit trail

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Block trading on notification failure
err := sendNotification(notification)
if err != nil {
	return err // Blocks trade execution!
}

// ❌ WRONG - Send notification without checking milestone
sendNotification(EventFirstLiveTrade)
// Missing: if tracker.HasOccurred(EventFirstLiveTrade) { return }

// ❌ WRONG - Forget to mark milestone
sendNotification(notification)
// Missing: tracker.MarkOccurred(eventType)

// ❌ WRONG - Synchronous notification sending
err := telegramClient.SendMessage(message)
// Should be: go func() { telegramClient.SendMessage(message) }()
```

**Correct Patterns:**

```go
// ✅ CORRECT - Check milestone before sending
if tracker.HasOccurred(EventFirstLiveTrade) {
	return nil // Already notified
}

sendNotification(notification)
tracker.MarkOccurred(ctx, EventFirstLiveTrade)

// ✅ CORRECT - Non-blocking notification
go func() {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := sendNotification(ctx, notification); err != nil {
		log.Error().Err(err).Msg("notification failed")
		// Don't fail the trade
	}
}()

// ✅ CORRECT - Persist milestone for restart survival
tracker.MarkOccurred(ctx, EventFirstLiveTrade)
// This writes to database automatically

// ✅ CORRECT - Include context in notification
message := fmt.Sprintf("🎉 First LIVE trade - Profit: $%.2f", trade.NetProfit)
```

### References

**Story Source:**
- Epic 7, Story 7.3: `_bmad-output/planning-artifacts/epics.md` lines 1712-1737

**Functional Requirements:**
- **FR49:** Limitation notifications critiques uniquement (pas de spam)

**Non-Functional Requirements:**
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux

**UX Requirements:**
- **UX-10:** Notifications intelligentes: Critiques + trades symboliques uniquement (premier LIVE, premier nocturne)

**Architecture Requirements:**
- **ARCH-12:** Inter-Service Communication (Channels Go pour events)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)

**Dependencies:**
- Story 7.1: Telegram Bot Integration (Telegram client)
- Story 7.2: Critical Event Notifications (notification infrastructure)
- Story 2.6: SAFE MODE implementation (state transitions)
- Story 5.3: Trade execution (trade completion events)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Concurrency (goroutines, channels, non-blocking)
- Database patterns (sqlc, migrations, persistence)
- Error handling (graceful degradation)

**External Documentation:**
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Go time package](https://pkg.go.dev/time)
- [Go sync package](https://pkg.go.dev/sync)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/notifications/symbolic_events.go (event types and structs)
- internal/notifications/milestone_tracker.go (milestone tracking)
- internal/notifications/trade_milestones.go (trade milestone detection)
- internal/notifications/system_milestones.go (system milestone detection)
- internal/notifications/symbolic_notifier.go (Telegram integration)
- internal/notifications/deduplicator.go (deduplication logic)
- internal/notifications/message_templates.go (message formatting)
- internal/notifications/formatter.go (message formatter)
- internal/notifications/milestone_tracker_test.go (tracker tests)
- internal/notifications/trade_milestones_test.go (trade detection tests)
- internal/notifications/system_milestones_test.go (system detection tests)
- internal/notifications/deduplicator_test.go (deduplication tests)
- internal/storage/queries/notification_queries.sql (sqlc queries)
- migrations/007_notification_milestones.up.sql (database migration up)
- migrations/007_notification_milestones.down.sql (database migration down)
- cmd/botctl/notifications.go (CLI commands)
- tests/integration/symbolic_notifications_test.go (integration tests)
