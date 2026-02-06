# Story 7.2: Critical Event Notifications

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to receive Telegram notifications for critical events only,
So that I'm alerted without being spammed.

## Acceptance Criteria

**Given** the bot crashes
**When** the crash is detected
**Then** Telegram notification sent: "🚨 Bot crashed - PID 12345, timestamp, error summary"

**Given** SAFE MODE is activated
**When** the state transition occurs
**Then** Telegram notification sent: "⚠️ SAFE MODE activated - reason: [crash_threshold/heartbeat_lost/api_failures], last_trade: [summary]"

**Given** an unexplained loss is detected
**When** reconciliation fails
**Then** Telegram notification sent: "💰 Loss detected - expected $5.20, actual $3.80, difference: -$1.40"

**Given** the bot starts in LIVE mode
**When** startup completes
**Then** Telegram notification sent: "✅ Bot started in LIVE mode - real trading active"

**And** Notifications include actionable information
**And** Rate limiting prevents spam (max 5 messages per minute)

## Tasks / Subtasks

- [ ] Design notification system architecture (AC: #1, #2, #3, #4, #5)
  - [ ] Create `internal/notifications/notifier.go`
  - [ ] Define Notifier interface
  - [ ] Define NotificationEvent struct
  - [ ] Define NotificationPriority enum (CRITICAL/HIGH/NORMAL/LOW)
  - [ ] Define NotificationType enum (CRASH/SAFE_MODE/LOSS/STARTUP/TRADE_MILESTONE)
  - [ ] Add JSON serialization tags (snake_case)
  - [ ] Document notification system design
  - [ ] Support multiple notification channels (Telegram, future: Email)

- [ ] Implement Telegram notification client (AC: #1)
  - [ ] Create `internal/notifications/telegram/client.go`
  - [ ] Implement TelegramClient struct
  - [ ] Implement SendMessage(ctx, message) method
  - [ ] Implement SendFormattedMessage(ctx, event) method
  - [ ] Use go-telegram-bot-api library
  - [ ] Configure bot token from environment variable
  - [ ] Configure chat ID from environment variable
  - [ ] Handle API errors gracefully
  - [ ] Log all notification attempts

- [ ] Implement notification formatting (AC: #1, #2, #3, #4)
  - [ ] Create `internal/notifications/formatter.go`
  - [ ] Implement FormatCrashNotification(event) function
  - [ ] Implement FormatSafeModeNotification(event) function
  - [ ] Implement FormatLossDetectionNotification(event) function
  - [ ] Implement FormatStartupNotification(event) function
  - [ ] Implement FormatTradeMilestoneNotification(event) function
  - [ ] Use emoji indicators (🚨, ⚠️, 💰, ✅, 🎉)
  - [ ] Include actionable information
  - [ ] Format timestamps in human-readable format
  - [ ] Keep messages concise (max 280 characters)

- [ ] Implement rate limiting (AC: #5)
  - [ ] Create `internal/notifications/rate_limiter.go`
  - [ ] Implement RateLimiter struct with token bucket algorithm
  - [ ] Configure max 5 messages per minute
  - [ ] Implement Allow() method (check if message can be sent)
  - [ ] Implement Wait(ctx) method (wait for rate limit availability)
  - [ ] Track message timestamps
  - [ ] Implement sliding window rate limiting
  - [ ] Log rate limit violations
  - [ ] Queue messages if rate limit exceeded

- [ ] Implement notification queue (AC: #5)
  - [ ] Create `internal/notifications/queue.go`
  - [ ] Implement NotificationQueue struct
  - [ ] Implement Enqueue(event) method
  - [ ] Implement Dequeue() method
  - [ ] Implement priority queue (CRITICAL first)
  - [ ] Use Go channels for queue implementation
  - [ ] Implement queue size limits (max 100 pending)
  - [ ] Implement queue persistence (optional for MVP)
  - [ ] Handle queue overflow (drop LOW priority messages)

- [ ] Implement crash notification (AC: #1)
  - [ ] Integrate with crash detection system
  - [ ] Capture crash details (PID, timestamp, error, stack trace)
  - [ ] Format crash notification message
  - [ ] Include last 5 log lines in notification
  - [ ] Send notification immediately (CRITICAL priority)
  - [ ] Bypass rate limiter for crash notifications
  - [ ] Log notification sent
  - [ ] Create incident record

- [ ] Implement SAFE MODE notification (AC: #2)
  - [ ] Integrate with SAFE MODE state transition
  - [ ] Capture SAFE MODE trigger reason
  - [ ] Include last trade summary if available
  - [ ] Include current balance snapshot
  - [ ] Format SAFE MODE notification message
  - [ ] Send notification immediately (CRITICAL priority)
  - [ ] Suggest next steps for user
  - [ ] Log notification sent

- [ ] Implement loss detection notification (AC: #3)
  - [ ] Integrate with reconciliation system
  - [ ] Capture expected vs actual profit
  - [ ] Calculate absolute and percentage difference
  - [ ] Format loss detection notification message
  - [ ] Include possible causes if available
  - [ ] Send notification immediately (CRITICAL priority)
  - [ ] Link to audit trail for investigation
  - [ ] Log notification sent

- [ ] Implement startup notification (AC: #4)
  - [ ] Integrate with bot startup sequence
  - [ ] Capture startup mode (dry-run/paper/live)
  - [ ] Include bot version and configuration summary
  - [ ] Format startup notification message
  - [ ] Send notification after successful startup (HIGH priority)
  - [ ] Include warning for LIVE mode
  - [ ] Log notification sent
  - [ ] Skip notification for dry-run mode (optional)

- [ ] Implement trade milestone notifications
  - [ ] Detect first LIVE trade completion
  - [ ] Detect first nocturnal trade (00:00-07:00)
  - [ ] Detect profit milestones (first $100, $1000, etc.)
  - [ ] Detect consecutive successful trades (10, 50, 100)
  - [ ] Format milestone notification messages
  - [ ] Send notifications with NORMAL priority
  - [ ] Ensure milestones are sent only once
  - [ ] Persist milestone state to database
  - [ ] Log milestone achievements

- [ ] Implement notification deduplication (AC: #5)
  - [ ] Create `internal/notifications/deduplicator.go`
  - [ ] Implement Deduplicator struct
  - [ ] Track recently sent notifications (last 10 minutes)
  - [ ] Implement IsDuplicate(event) method
  - [ ] Use content hash for duplicate detection
  - [ ] Skip duplicate notifications
  - [ ] Log deduplicated notifications
  - [ ] Configure deduplication window (default: 10 minutes)

- [ ] Implement notification retry logic
  - [ ] Retry failed notifications with exponential backoff
  - [ ] Max 3 retries per notification
  - [ ] Backoff sequence: 1s → 3s → 10s
  - [ ] Log retry attempts
  - [ ] Give up after max retries
  - [ ] Log failed notifications to errors.log
  - [ ] Do not retry low priority notifications
  - [ ] Continue bot operation even if notifications fail

- [ ] Implement notification history tracking
  - [ ] Create notifications table in database
  - [ ] Persist all sent notifications
  - [ ] Track notification status (SENT/FAILED/DEDUPLICATED)
  - [ ] Track retry attempts
  - [ ] Track delivery timestamp
  - [ ] Create database migration (007_notifications.up.sql)
  - [ ] Implement query functions with sqlc
  - [ ] Support notification history export

- [ ] Implement notification preferences (future)
  - [ ] Add notification_preferences to config.yaml
  - [ ] Configure notification types to enable/disable
  - [ ] Configure notification channels (Telegram, Email)
  - [ ] Configure notification priority thresholds
  - [ ] Configure quiet hours (no notifications)
  - [ ] Validate preferences at startup
  - [ ] Log active notification preferences
  - [ ] Document preference options

- [ ] Create notification event publishers
  - [ ] Integrate with crash detection (internal/system/crash_detector.go)
  - [ ] Integrate with SAFE MODE manager (internal/system/safe_mode.go)
  - [ ] Integrate with reconciliation engine (internal/audit/reconciliation.go)
  - [ ] Integrate with bot startup (cmd/bot/main.go)
  - [ ] Integrate with trade executor (internal/trading/execution/executor.go)
  - [ ] Use event bus pattern (Go channels)
  - [ ] Publish notification events to notifier
  - [ ] Log event publishing

- [ ] Implement Telegram message formatting
  - [ ] Use Markdown formatting for emphasis
  - [ ] Add code blocks for technical details
  - [ ] Add bold/italic for highlights
  - [ ] Format numbers with proper separators
  - [ ] Format timestamps in local timezone
  - [ ] Truncate long messages (max 4096 chars)
  - [ ] Add "See logs for details" footer
  - [ ] Test formatting with Telegram API

- [ ] Implement notification templates
  - [ ] Create `internal/notifications/templates.go`
  - [ ] Define templates for each notification type
  - [ ] Use Go text/template for rendering
  - [ ] Support template variables (timestamp, amount, etc.)
  - [ ] Validate templates at startup
  - [ ] Document template syntax
  - [ ] Support custom templates (future)
  - [ ] Support multiple languages (future)

- [ ] Create notification CLI commands
  - [ ] Command: botctl notify test
  - [ ] Send test notification to verify Telegram integration
  - [ ] Command: botctl notify history
  - [ ] List recent notifications sent
  - [ ] Command: botctl notify preferences
  - [ ] Display current notification preferences
  - [ ] Command: botctl notify send "custom message"
  - [ ] Send custom notification (admin use)
  - [ ] Add --dry-run flag to preview notifications

- [ ] Implement notification monitoring
  - [ ] Track notification send success rate
  - [ ] Track notification send latency
  - [ ] Track rate limiter hits
  - [ ] Track deduplicated notifications count
  - [ ] Expose metrics via dashboard
  - [ ] Create monitoring alerts for notification failures
  - [ ] Log metrics updates
  - [ ] Support metrics export

- [ ] Create comprehensive unit tests for notifier
  - [ ] Test Notifier initialization
  - [ ] Test SendNotification method
  - [ ] Test notification formatting
  - [ ] Test rate limiting logic
  - [ ] Test notification queue
  - [ ] Test priority ordering
  - [ ] Test deduplication logic
  - [ ] Test edge cases (nil events, empty messages)

- [ ] Create comprehensive unit tests for Telegram client
  - [ ] Test TelegramClient initialization
  - [ ] Test SendMessage method
  - [ ] Test API error handling
  - [ ] Test message formatting
  - [ ] Test retry logic
  - [ ] Test connection failures
  - [ ] Test invalid bot token
  - [ ] Test rate limit handling

- [ ] Create integration tests for notifications
  - [ ] Test full notification flow (event → Telegram)
  - [ ] Test crash notification end-to-end
  - [ ] Test SAFE MODE notification end-to-end
  - [ ] Test loss detection notification end-to-end
  - [ ] Test startup notification end-to-end
  - [ ] Test rate limiting with multiple notifications
  - [ ] Test notification queue overflow
  - [ ] Test concurrent notifications

- [ ] Create manual testing scenarios
  - [ ] Trigger crash and verify notification received
  - [ ] Trigger SAFE MODE and verify notification received
  - [ ] Simulate loss detection and verify notification
  - [ ] Start bot in LIVE mode and verify notification
  - [ ] Send 10 notifications rapidly and verify rate limiting
  - [ ] Test Telegram bot with real credentials
  - [ ] Test notification formatting on mobile device
  - [ ] Document testing results

- [ ] Implement graceful Telegram API failure handling
  - [ ] Handle network timeouts gracefully
  - [ ] Handle Telegram API downtime
  - [ ] Log errors without panicking
  - [ ] Continue bot operation even if Telegram unavailable
  - [ ] Queue notifications for later delivery
  - [ ] Implement health check for Telegram connectivity
  - [ ] Alert if Telegram unavailable for >5 minutes
  - [ ] Document failure scenarios

- [ ] Update documentation
  - [ ] Document notification system architecture
  - [ ] Document notification types and priorities
  - [ ] Document Telegram bot setup procedure
  - [ ] Document notification preferences
  - [ ] Document rate limiting behavior
  - [ ] Provide notification template examples
  - [ ] Create troubleshooting guide for notifications
  - [ ] Document privacy and security considerations

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements critical event notifications:
- **FR46:** Notification Telegram crash service
- **FR47:** Notification Telegram SAFE MODE activé
- **FR48:** Notification Telegram incident critique
- **FR49:** Limitation notifications critiques uniquement
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux
- **UX-10:** Notifications intelligentes: Critiques + trades symboliques uniquement

See: `_bmad-output/planning-artifacts/epics.md` lines 1680-1710 for Epic 7 Story 7.2 details.

### Notification System Architecture

**Complete Notification System:**

```go
// internal/notifications/notifier.go
package notifications

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/notifications/telegram"
)

// Notifier manages notification delivery across multiple channels.
type Notifier struct {
	telegram      *telegram.Client
	queue         *NotificationQueue
	rateLimiter   *RateLimiter
	deduplicator  *Deduplicator
	store         NotificationStore
	enabled       bool
	preferences   NotificationPreferences

	// Internal channels
	eventCh       chan NotificationEvent
	stopCh        chan struct{}
	wg            sync.WaitGroup
}

// NotificationEvent represents an event that triggers a notification.
type NotificationEvent struct {
	Type        NotificationType     `json:"type"`
	Priority    NotificationPriority `json:"priority"`
	Timestamp   time.Time            `json:"timestamp"`
	Title       string               `json:"title"`
	Message     string               `json:"message"`
	Details     map[string]interface{} `json:"details"`
	TradeID     string               `json:"trade_id,omitempty"`
	IncidentID  string               `json:"incident_id,omitempty"`
}

// NotificationType represents the type of notification.
type NotificationType string

const (
	NotificationTypeCrash           NotificationType = "CRASH"
	NotificationTypeSafeMode        NotificationType = "SAFE_MODE"
	NotificationTypeLossDetection   NotificationType = "LOSS_DETECTION"
	NotificationTypeStartup         NotificationType = "STARTUP"
	NotificationTypeTradeMilestone  NotificationType = "TRADE_MILESTONE"
	NotificationTypeReconciliation  NotificationType = "RECONCILIATION"
	NotificationTypeAPIFailure      NotificationType = "API_FAILURE"
	NotificationTypeBalanceAlert    NotificationType = "BALANCE_ALERT"
)

// String returns the string representation of the notification type.
func (n NotificationType) String() string {
	return string(n)
}

// NotificationPriority represents the priority of a notification.
type NotificationPriority int

const (
	PriorityLow      NotificationPriority = 0
	PriorityNormal   NotificationPriority = 1
	PriorityHigh     NotificationPriority = 2
	PriorityCritical NotificationPriority = 3
)

// String returns the string representation of the priority.
func (p NotificationPriority) String() string {
	switch p {
	case PriorityLow:
		return "LOW"
	case PriorityNormal:
		return "NORMAL"
	case PriorityHigh:
		return "HIGH"
	case PriorityCritical:
		return "CRITICAL"
	default:
		return "UNKNOWN"
	}
}

// NotificationPreferences contains user preferences for notifications.
type NotificationPreferences struct {
	Enabled           bool                       `yaml:"enabled"`
	TelegramEnabled   bool                       `yaml:"telegram_enabled"`
	EmailEnabled      bool                       `yaml:"email_enabled"`
	EnabledTypes      map[NotificationType]bool  `yaml:"enabled_types"`
	MinimumPriority   NotificationPriority       `yaml:"minimum_priority"`
	QuietHoursStart   int                        `yaml:"quiet_hours_start"`   // Hour (0-23)
	QuietHoursEnd     int                        `yaml:"quiet_hours_end"`     // Hour (0-23)
	RateLimitPerMin   int                        `yaml:"rate_limit_per_min"`  // Max messages per minute
}

// DefaultNotificationPreferences returns default preferences.
func DefaultNotificationPreferences() NotificationPreferences {
	return NotificationPreferences{
		Enabled:         true,
		TelegramEnabled: true,
		EmailEnabled:    false,
		EnabledTypes: map[NotificationType]bool{
			NotificationTypeCrash:          true,
			NotificationTypeSafeMode:       true,
			NotificationTypeLossDetection:  true,
			NotificationTypeStartup:        true,
			NotificationTypeTradeMilestone: true,
		},
		MinimumPriority: PriorityNormal,
		QuietHoursStart: 0,  // No quiet hours by default
		QuietHoursEnd:   0,
		RateLimitPerMin: 5,
	}
}

// NewNotifier creates a new notification manager.
func NewNotifier(
	telegramClient *telegram.Client,
	store NotificationStore,
	preferences NotificationPreferences,
) *Notifier {
	return &Notifier{
		telegram:     telegramClient,
		queue:        NewNotificationQueue(100), // Max 100 pending notifications
		rateLimiter:  NewRateLimiter(preferences.RateLimitPerMin, time.Minute),
		deduplicator: NewDeduplicator(10 * time.Minute),
		store:        store,
		enabled:      preferences.Enabled,
		preferences:  preferences,
		eventCh:      make(chan NotificationEvent, 50),
		stopCh:       make(chan struct{}),
	}
}

// Start starts the notification processing loop.
func (n *Notifier) Start(ctx context.Context) error {
	if !n.enabled {
		log.Info().Msg("notifications disabled in config")
		return nil
	}

	log.Info().
		Bool("telegram_enabled", n.preferences.TelegramEnabled).
		Str("minimum_priority", n.preferences.MinimumPriority.String()).
		Int("rate_limit_per_min", n.preferences.RateLimitPerMin).
		Msg("starting notification system")

	// Start notification processing goroutine
	n.wg.Add(1)
	go n.processNotifications(ctx)

	return nil
}

// Stop stops the notification system.
func (n *Notifier) Stop(ctx context.Context) error {
	log.Info().Msg("stopping notification system")

	close(n.stopCh)
	n.wg.Wait()

	log.Info().Msg("notification system stopped")
	return nil
}

// Notify sends a notification event to be processed.
func (n *Notifier) Notify(ctx context.Context, event NotificationEvent) error {
	if !n.enabled {
		log.Debug().
			Str("type", event.Type.String()).
			Msg("notification skipped - notifications disabled")
		return nil
	}

	// Check if notification type is enabled
	if enabled, ok := n.preferences.EnabledTypes[event.Type]; ok && !enabled {
		log.Debug().
			Str("type", event.Type.String()).
			Msg("notification skipped - type disabled in preferences")
		return nil
	}

	// Check minimum priority
	if event.Priority < n.preferences.MinimumPriority {
		log.Debug().
			Str("type", event.Type.String()).
			Str("priority", event.Priority.String()).
			Str("minimum_priority", n.preferences.MinimumPriority.String()).
			Msg("notification skipped - below minimum priority")
		return nil
	}

	// Check quiet hours
	if n.isQuietHours() && event.Priority < PriorityCritical {
		log.Debug().
			Str("type", event.Type.String()).
			Msg("notification skipped - quiet hours")
		return nil
	}

	// Set timestamp if not provided
	if event.Timestamp.IsZero() {
		event.Timestamp = time.Now()
	}

	// Send to event channel
	select {
	case n.eventCh <- event:
		log.Debug().
			Str("type", event.Type.String()).
			Str("priority", event.Priority.String()).
			Msg("notification event queued")
		return nil
	case <-ctx.Done():
		return ctx.Err()
	default:
		log.Warn().
			Str("type", event.Type.String()).
			Msg("notification event channel full - dropping notification")
		return fmt.Errorf("notification channel full")
	}
}

// processNotifications processes notification events from the queue.
func (n *Notifier) processNotifications(ctx context.Context) {
	defer n.wg.Done()

	log.Info().Msg("notification processing loop started")

	for {
		select {
		case event := <-n.eventCh:
			if err := n.handleNotification(ctx, event); err != nil {
				log.Error().
					Err(err).
					Str("type", event.Type.String()).
					Msg("failed to handle notification")
			}

		case <-n.stopCh:
			log.Info().Msg("notification processing loop stopped")
			return

		case <-ctx.Done():
			log.Info().Msg("notification processing loop cancelled")
			return
		}
	}
}

// handleNotification handles a single notification event.
func (n *Notifier) handleNotification(ctx context.Context, event NotificationEvent) error {
	// Check for duplicates
	if n.deduplicator.IsDuplicate(event) {
		log.Info().
			Str("type", event.Type.String()).
			Msg("notification deduplicated")

		// Persist as deduplicated
		if n.store != nil {
			_ = n.store.SaveNotification(ctx, NotificationRecord{
				Type:      event.Type,
				Priority:  event.Priority,
				Status:    NotificationStatusDeduplicated,
				Timestamp: event.Timestamp,
				Message:   event.Message,
			})
		}
		return nil
	}

	// Check rate limit (CRITICAL priority bypasses rate limiter)
	if event.Priority < PriorityCritical {
		if !n.rateLimiter.Allow() {
			log.Warn().
				Str("type", event.Type.String()).
				Msg("notification rate limited - queuing for later")

			// Queue for later delivery
			n.queue.Enqueue(event)
			return nil
		}
	}

	// Format notification message
	message, err := FormatNotification(event)
	if err != nil {
		return fmt.Errorf("formatting notification: %w", err)
	}

	// Send via Telegram
	if n.preferences.TelegramEnabled && n.telegram != nil {
		if err := n.sendTelegram(ctx, event, message); err != nil {
			log.Error().
				Err(err).
				Str("type", event.Type.String()).
				Msg("failed to send Telegram notification")

			// Persist as failed
			if n.store != nil {
				_ = n.store.SaveNotification(ctx, NotificationRecord{
					Type:      event.Type,
					Priority:  event.Priority,
					Status:    NotificationStatusFailed,
					Timestamp: event.Timestamp,
					Message:   message,
					Error:     err.Error(),
				})
			}

			// Continue bot operation even if notification fails
			return err
		}
	}

	// Persist as sent
	if n.store != nil {
		_ = n.store.SaveNotification(ctx, NotificationRecord{
			Type:      event.Type,
			Priority:  event.Priority,
			Status:    NotificationStatusSent,
			Timestamp: event.Timestamp,
			Message:   message,
			SentAt:    time.Now(),
		})
	}

	log.Info().
		Str("type", event.Type.String()).
		Str("priority", event.Priority.String()).
		Msg("notification sent successfully")

	return nil
}

// sendTelegram sends a notification via Telegram.
func (n *Notifier) sendTelegram(ctx context.Context, event NotificationEvent, message string) error {
	// Send with retry logic
	maxRetries := 3
	backoff := []time.Duration{1 * time.Second, 3 * time.Second, 10 * time.Second}

	for attempt := 0; attempt < maxRetries; attempt++ {
		if attempt > 0 {
			log.Info().
				Int("attempt", attempt+1).
				Str("type", event.Type.String()).
				Msg("retrying Telegram notification")
		}

		err := n.telegram.SendMessage(ctx, message)
		if err == nil {
			// Success
			if attempt > 0 {
				log.Info().
					Int("attempt", attempt+1).
					Msg("Telegram notification sent after retry")
			}
			return nil
		}

		log.Warn().
			Err(err).
			Int("attempt", attempt+1).
			Msg("Telegram notification failed")

		// Wait before retry (unless last attempt)
		if attempt < maxRetries-1 {
			select {
			case <-time.After(backoff[attempt]):
				continue
			case <-ctx.Done():
				return ctx.Err()
			}
		}
	}

	return fmt.Errorf("failed to send Telegram notification after %d attempts", maxRetries)
}

// isQuietHours checks if current time is within quiet hours.
func (n *Notifier) isQuietHours() bool {
	if n.preferences.QuietHoursStart == 0 && n.preferences.QuietHoursEnd == 0 {
		return false // No quiet hours configured
	}

	now := time.Now()
	currentHour := now.Hour()

	start := n.preferences.QuietHoursStart
	end := n.preferences.QuietHoursEnd

	// Handle overnight quiet hours (e.g., 22:00 to 07:00)
	if start > end {
		return currentHour >= start || currentHour < end
	}

	// Normal quiet hours (e.g., 01:00 to 06:00)
	return currentHour >= start && currentHour < end
}

// NotificationStore defines the interface for persisting notifications.
type NotificationStore interface {
	SaveNotification(ctx context.Context, record NotificationRecord) error
	GetNotificationHistory(ctx context.Context, limit int) ([]NotificationRecord, error)
}

// NotificationRecord represents a persisted notification.
type NotificationRecord struct {
	ID        int64                `json:"id" db:"id"`
	Type      NotificationType     `json:"type" db:"type"`
	Priority  NotificationPriority `json:"priority" db:"priority"`
	Status    NotificationStatus   `json:"status" db:"status"`
	Timestamp time.Time            `json:"timestamp" db:"timestamp"`
	Message   string               `json:"message" db:"message"`
	Error     string               `json:"error,omitempty" db:"error"`
	SentAt    time.Time            `json:"sent_at,omitempty" db:"sent_at"`
}

// NotificationStatus represents the delivery status of a notification.
type NotificationStatus string

const (
	NotificationStatusPending       NotificationStatus = "PENDING"
	NotificationStatusSent          NotificationStatus = "SENT"
	NotificationStatusFailed        NotificationStatus = "FAILED"
	NotificationStatusDeduplicated  NotificationStatus = "DEDUPLICATED"
)
```

### Notification Formatting

**Format notifications for Telegram:**

```go
// internal/notifications/formatter.go
package notifications

import (
	"fmt"
	"strings"
	"time"
)

// FormatNotification formats a notification event for display.
func FormatNotification(event NotificationEvent) (string, error) {
	switch event.Type {
	case NotificationTypeCrash:
		return formatCrashNotification(event), nil
	case NotificationTypeSafeMode:
		return formatSafeModeNotification(event), nil
	case NotificationTypeLossDetection:
		return formatLossDetectionNotification(event), nil
	case NotificationTypeStartup:
		return formatStartupNotification(event), nil
	case NotificationTypeTradeMilestone:
		return formatTradeMilestoneNotification(event), nil
	default:
		return formatGenericNotification(event), nil
	}
}

// formatCrashNotification formats a crash notification.
func formatCrashNotification(event NotificationEvent) string {
	var msg strings.Builder

	msg.WriteString("🚨 *BOT CRASHED*\n\n")
	msg.WriteString(fmt.Sprintf("*Time:* %s\n", formatTimestamp(event.Timestamp)))

	if pid, ok := event.Details["pid"].(int); ok {
		msg.WriteString(fmt.Sprintf("*PID:* %d\n", pid))
	}

	if errorMsg, ok := event.Details["error"].(string); ok {
		msg.WriteString(fmt.Sprintf("*Error:* %s\n", truncate(errorMsg, 200)))
	}

	if lastTrade, ok := event.Details["last_trade"].(string); ok {
		msg.WriteString(fmt.Sprintf("*Last Trade:* %s\n", lastTrade))
	}

	msg.WriteString("\n_Auto-restart will be attempted._")
	msg.WriteString("\n\nSee logs for details: `~/.bot-abritage/logs/errors.log`")

	return msg.String()
}

// formatSafeModeNotification formats a SAFE MODE notification.
func formatSafeModeNotification(event NotificationEvent) string {
	var msg strings.Builder

	msg.WriteString("⚠️ *SAFE MODE ACTIVATED*\n\n")
	msg.WriteString(fmt.Sprintf("*Time:* %s\n", formatTimestamp(event.Timestamp)))

	if reason, ok := event.Details["reason"].(string); ok {
		msg.WriteString(fmt.Sprintf("*Reason:* %s\n", reason))
	}

	if lastTrade, ok := event.Details["last_trade"].(string); ok {
		msg.WriteString(fmt.Sprintf("*Last Trade:* %s\n", lastTrade))
	}

	if balance, ok := event.Details["balance_usd"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Balance:* $%.2f\n", balance))
	}

	msg.WriteString("\n*Trading suspended* - monitoring continues.")
	msg.WriteString("\n\nAction required: Investigate and run `botctl resume --confirm-safe`")

	return msg.String()
}

// formatLossDetectionNotification formats a loss detection notification.
func formatLossDetectionNotification(event NotificationEvent) string {
	var msg strings.Builder

	msg.WriteString("💰 *LOSS DETECTED*\n\n")
	msg.WriteString(fmt.Sprintf("*Time:* %s\n", formatTimestamp(event.Timestamp)))

	if tradeID, ok := event.Details["trade_id"].(string); ok {
		msg.WriteString(fmt.Sprintf("*Trade ID:* `%s`\n", tradeID[:8]+"..."))
	}

	if expected, ok := event.Details["expected_profit"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Expected Profit:* $%.2f\n", expected))
	}

	if actual, ok := event.Details["actual_profit"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Actual Profit:* $%.2f\n", actual))
	}

	if difference, ok := event.Details["difference"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Difference:* $%.2f\n", difference))
	}

	if percent, ok := event.Details["difference_percent"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Discrepancy:* %.2f%%\n", percent))
	}

	msg.WriteString("\n*Trading paused* - reconciliation failed.")
	msg.WriteString("\n\nAction required: Investigate trade and check balances.")

	return msg.String()
}

// formatStartupNotification formats a startup notification.
func formatStartupNotification(event NotificationEvent) string {
	var msg strings.Builder

	mode := "unknown"
	if m, ok := event.Details["mode"].(string); ok {
		mode = m
	}

	if mode == "live" {
		msg.WriteString("✅ *BOT STARTED - LIVE MODE*\n\n")
		msg.WriteString("⚠️ *WARNING:* Real trading is active!\n\n")
	} else if mode == "dry-run" {
		msg.WriteString("✅ *BOT STARTED - DRY-RUN MODE*\n\n")
		msg.WriteString("Simulation mode - no real trades.\n\n")
	} else {
		msg.WriteString("✅ *BOT STARTED*\n\n")
	}

	msg.WriteString(fmt.Sprintf("*Time:* %s\n", formatTimestamp(event.Timestamp)))

	if version, ok := event.Details["version"].(string); ok {
		msg.WriteString(fmt.Sprintf("*Version:* %s\n", version))
	}

	if maxTradesPerDay, ok := event.Details["max_trades_per_day"].(int); ok {
		msg.WriteString(fmt.Sprintf("*Max Trades/Day:* %d\n", maxTradesPerDay))
	}

	if maxAmountPerTrade, ok := event.Details["max_amount_per_trade"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Max Amount/Trade:* $%.2f\n", maxAmountPerTrade))
	}

	msg.WriteString("\nMonitoring active. Good luck! 🚀")

	return msg.String()
}

// formatTradeMilestoneNotification formats a trade milestone notification.
func formatTradeMilestoneNotification(event NotificationEvent) string {
	var msg strings.Builder

	milestone := "unknown"
	if m, ok := event.Details["milestone"].(string); ok {
		milestone = m
	}

	switch milestone {
	case "first_live_trade":
		msg.WriteString("🎉 *FIRST LIVE TRADE COMPLETED*\n\n")
	case "first_nocturnal_trade":
		msg.WriteString("🌙 *FIRST NIGHT TRADE*\n\n")
		msg.WriteString("The bot traded while you slept!\n\n")
	case "profit_milestone_100":
		msg.WriteString("💰 *MILESTONE: $100 PROFIT*\n\n")
	case "profit_milestone_1000":
		msg.WriteString("💰 *MILESTONE: $1000 PROFIT*\n\n")
	case "consecutive_10":
		msg.WriteString("🔥 *10 CONSECUTIVE SUCCESSFUL TRADES*\n\n")
	default:
		msg.WriteString("🎉 *MILESTONE ACHIEVED*\n\n")
	}

	msg.WriteString(fmt.Sprintf("*Time:* %s\n", formatTimestamp(event.Timestamp)))

	if profit, ok := event.Details["profit"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Profit:* $%.2f\n", profit))
	}

	if totalProfit, ok := event.Details["total_profit"].(float64); ok {
		msg.WriteString(fmt.Sprintf("*Total Profit:* $%.2f\n", totalProfit))
	}

	if tradesCount, ok := event.Details["trades_count"].(int); ok {
		msg.WriteString(fmt.Sprintf("*Total Trades:* %d\n", tradesCount))
	}

	return msg.String()
}

// formatGenericNotification formats a generic notification.
func formatGenericNotification(event NotificationEvent) string {
	var msg strings.Builder

	msg.WriteString(fmt.Sprintf("*%s*\n\n", event.Title))
	msg.WriteString(event.Message)
	msg.WriteString(fmt.Sprintf("\n\n*Time:* %s", formatTimestamp(event.Timestamp)))

	return msg.String()
}

// formatTimestamp formats a timestamp for display.
func formatTimestamp(t time.Time) string {
	return t.Format("2006-01-02 15:04:05 MST")
}

// truncate truncates a string to a maximum length.
func truncate(s string, maxLen int) string {
	if len(s) <= maxLen {
		return s
	}
	return s[:maxLen-3] + "..."
}
```

### Rate Limiter

**Token bucket rate limiter:**

```go
// internal/notifications/rate_limiter.go
package notifications

import (
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// RateLimiter implements a token bucket rate limiter.
type RateLimiter struct {
	maxTokens   int           // Maximum tokens (messages) allowed
	refillRate  time.Duration // Time to refill one token
	tokens      int           // Current available tokens
	lastRefill  time.Time     // Last refill timestamp
	mu          sync.Mutex
}

// NewRateLimiter creates a new rate limiter.
// maxTokens: maximum messages allowed in the window
// window: time window for rate limiting
func NewRateLimiter(maxTokens int, window time.Duration) *RateLimiter {
	return &RateLimiter{
		maxTokens:  maxTokens,
		refillRate: window / time.Duration(maxTokens),
		tokens:     maxTokens,
		lastRefill: time.Now(),
	}
}

// Allow checks if a message can be sent (consumes a token if available).
func (r *RateLimiter) Allow() bool {
	r.mu.Lock()
	defer r.mu.Unlock()

	// Refill tokens based on time elapsed
	r.refill()

	// Check if tokens available
	if r.tokens > 0 {
		r.tokens--
		log.Debug().
			Int("tokens_remaining", r.tokens).
			Msg("rate limiter: token consumed")
		return true
	}

	log.Warn().
		Int("max_tokens", r.maxTokens).
		Dur("refill_rate", r.refillRate).
		Msg("rate limiter: no tokens available")
	return false
}

// refill refills tokens based on elapsed time.
// Must be called with lock held.
func (r *RateLimiter) refill() {
	now := time.Now()
	elapsed := now.Sub(r.lastRefill)

	// Calculate tokens to add
	tokensToAdd := int(elapsed / r.refillRate)

	if tokensToAdd > 0 {
		r.tokens += tokensToAdd
		if r.tokens > r.maxTokens {
			r.tokens = r.maxTokens
		}
		r.lastRefill = now

		log.Debug().
			Int("tokens_added", tokensToAdd).
			Int("tokens_current", r.tokens).
			Msg("rate limiter: tokens refilled")
	}
}

// Wait waits until a token becomes available.
// Returns immediately if a token is available.
// Returns error if context is cancelled.
func (r *RateLimiter) Wait(ctx context.Context) error {
	ticker := time.NewTicker(100 * time.Millisecond)
	defer ticker.Stop()

	for {
		if r.Allow() {
			return nil
		}

		select {
		case <-ticker.C:
			continue
		case <-ctx.Done():
			return ctx.Err()
		}
	}
}

// TokensRemaining returns the number of tokens currently available.
func (r *RateLimiter) TokensRemaining() int {
	r.mu.Lock()
	defer r.mu.Unlock()

	r.refill()
	return r.tokens
}
```

### Notification Queue

**Priority queue for notifications:**

```go
// internal/notifications/queue.go
package notifications

import (
	"container/heap"
	"sync"

	"github.com/rs/zerolog/log"
)

// NotificationQueue is a priority queue for notifications.
type NotificationQueue struct {
	items    *priorityQueue
	maxSize  int
	mu       sync.Mutex
}

// NewNotificationQueue creates a new notification queue.
func NewNotificationQueue(maxSize int) *NotificationQueue {
	pq := &priorityQueue{}
	heap.Init(pq)

	return &NotificationQueue{
		items:   pq,
		maxSize: maxSize,
	}
}

// Enqueue adds a notification to the queue.
func (q *NotificationQueue) Enqueue(event NotificationEvent) error {
	q.mu.Lock()
	defer q.mu.Unlock()

	// Check queue size
	if q.items.Len() >= q.maxSize {
		// Queue full - drop lowest priority item
		if event.Priority > (*q.items)[q.items.Len()-1].Priority {
			// New event has higher priority - drop lowest and add new
			heap.Pop(q.items)
			log.Warn().
				Str("type", event.Type.String()).
				Msg("notification queue full - dropped lowest priority notification")
		} else {
			// New event has lower or equal priority - drop it
			log.Warn().
				Str("type", event.Type.String()).
				Msg("notification queue full - dropping notification")
			return nil
		}
	}

	// Add to queue
	heap.Push(q.items, &queueItem{
		event:    event,
		priority: int(event.Priority),
	})

	log.Debug().
		Str("type", event.Type.String()).
		Str("priority", event.Priority.String()).
		Int("queue_size", q.items.Len()).
		Msg("notification queued")

	return nil
}

// Dequeue removes and returns the highest priority notification.
func (q *NotificationQueue) Dequeue() (NotificationEvent, bool) {
	q.mu.Lock()
	defer q.mu.Unlock()

	if q.items.Len() == 0 {
		return NotificationEvent{}, false
	}

	item := heap.Pop(q.items).(*queueItem)

	log.Debug().
		Str("type", item.event.Type.String()).
		Str("priority", item.event.Priority.String()).
		Int("queue_size", q.items.Len()).
		Msg("notification dequeued")

	return item.event, true
}

// Len returns the current size of the queue.
func (q *NotificationQueue) Len() int {
	q.mu.Lock()
	defer q.mu.Unlock()
	return q.items.Len()
}

// queueItem represents an item in the priority queue.
type queueItem struct {
	event    NotificationEvent
	priority int
	index    int
}

// priorityQueue implements heap.Interface for queueItem.
type priorityQueue []*queueItem

func (pq priorityQueue) Len() int { return len(pq) }

func (pq priorityQueue) Less(i, j int) bool {
	// Higher priority comes first
	return pq[i].priority > pq[j].priority
}

func (pq priorityQueue) Swap(i, j int) {
	pq[i], pq[j] = pq[j], pq[i]
	pq[i].index = i
	pq[j].index = j
}

func (pq *priorityQueue) Push(x interface{}) {
	n := len(*pq)
	item := x.(*queueItem)
	item.index = n
	*pq = append(*pq, item)
}

func (pq *priorityQueue) Pop() interface{} {
	old := *pq
	n := len(old)
	item := old[n-1]
	old[n-1] = nil  // avoid memory leak
	item.index = -1 // for safety
	*pq = old[0 : n-1]
	return item
}
```

### Deduplicator

**Prevent duplicate notifications:**

```go
// internal/notifications/deduplicator.go
package notifications

import (
	"crypto/sha256"
	"encoding/json"
	"fmt"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// Deduplicator prevents duplicate notifications within a time window.
type Deduplicator struct {
	window      time.Duration
	recentHashes map[string]time.Time
	mu          sync.RWMutex
}

// NewDeduplicator creates a new deduplicator.
func NewDeduplicator(window time.Duration) *Deduplicator {
	d := &Deduplicator{
		window:      window,
		recentHashes: make(map[string]time.Time),
	}

	// Start cleanup goroutine
	go d.cleanupExpired()

	return d
}

// IsDuplicate checks if an event is a duplicate of a recent notification.
func (d *Deduplicator) IsDuplicate(event NotificationEvent) bool {
	hash := d.calculateHash(event)

	d.mu.RLock()
	timestamp, exists := d.recentHashes[hash]
	d.mu.RUnlock()

	if !exists {
		// Not a duplicate - record it
		d.mu.Lock()
		d.recentHashes[hash] = time.Now()
		d.mu.Unlock()
		return false
	}

	// Check if within deduplication window
	if time.Since(timestamp) < d.window {
		log.Debug().
			Str("type", event.Type.String()).
			Dur("age", time.Since(timestamp)).
			Msg("duplicate notification detected")
		return true
	}

	// Expired - update timestamp
	d.mu.Lock()
	d.recentHashes[hash] = time.Now()
	d.mu.Unlock()

	return false
}

// calculateHash calculates a hash for deduplication.
func (d *Deduplicator) calculateHash(event NotificationEvent) string {
	// Create a canonical representation for hashing
	// Use type + title + key details (not timestamp)
	canonical := struct {
		Type    NotificationType
		Title   string
		TradeID string
	}{
		Type:    event.Type,
		Title:   event.Title,
		TradeID: event.TradeID,
	}

	data, _ := json.Marshal(canonical)
	hash := sha256.Sum256(data)
	return fmt.Sprintf("%x", hash)
}

// cleanupExpired removes expired hashes from the map.
func (d *Deduplicator) cleanupExpired() {
	ticker := time.NewTicker(1 * time.Minute)
	defer ticker.Stop()

	for range ticker.C {
		d.mu.Lock()
		now := time.Now()
		for hash, timestamp := range d.recentHashes {
			if now.Sub(timestamp) > d.window {
				delete(d.recentHashes, hash)
			}
		}
		d.mu.Unlock()
	}
}
```

### Telegram Client

**Telegram Bot API client:**

```go
// internal/notifications/telegram/client.go
package telegram

import (
	"context"
	"fmt"
	"os"
	"strconv"
	"time"

	tgbotapi "github.com/go-telegram-bot-api/telegram-bot-api/v5"
	"github.com/rs/zerolog/log"
)

// Client wraps the Telegram Bot API client.
type Client struct {
	bot    *tgbotapi.BotAPI
	chatID int64
}

// NewClient creates a new Telegram client.
func NewClient() (*Client, error) {
	// Get bot token from environment
	token := os.Getenv("TELEGRAM_BOT_TOKEN")
	if token == "" {
		return nil, fmt.Errorf("TELEGRAM_BOT_TOKEN not set")
	}

	// Get chat ID from environment
	chatIDStr := os.Getenv("TELEGRAM_CHAT_ID")
	if chatIDStr == "" {
		return nil, fmt.Errorf("TELEGRAM_CHAT_ID not set")
	}

	chatID, err := strconv.ParseInt(chatIDStr, 10, 64)
	if err != nil {
		return nil, fmt.Errorf("invalid TELEGRAM_CHAT_ID: %w", err)
	}

	// Create bot API client
	bot, err := tgbotapi.NewBotAPI(token)
	if err != nil {
		return nil, fmt.Errorf("creating Telegram bot: %w", err)
	}

	log.Info().
		Str("username", bot.Self.UserName).
		Int64("chat_id", chatID).
		Msg("Telegram client initialized")

	return &Client{
		bot:    bot,
		chatID: chatID,
	}, nil
}

// SendMessage sends a plain text message to the configured chat.
func (c *Client) SendMessage(ctx context.Context, message string) error {
	msg := tgbotapi.NewMessage(c.chatID, message)
	msg.ParseMode = "Markdown" // Enable Markdown formatting

	log.Debug().
		Int("message_length", len(message)).
		Msg("sending Telegram message")

	// Send with timeout
	ctx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	// Send asynchronously with context
	errCh := make(chan error, 1)
	go func() {
		_, err := c.bot.Send(msg)
		errCh <- err
	}()

	select {
	case err := <-errCh:
		if err != nil {
			return fmt.Errorf("sending Telegram message: %w", err)
		}
		log.Info().Msg("Telegram message sent successfully")
		return nil

	case <-ctx.Done():
		return fmt.Errorf("Telegram send timeout: %w", ctx.Err())
	}
}

// TestConnection sends a test message to verify connectivity.
func (c *Client) TestConnection(ctx context.Context) error {
	testMsg := "✅ bot_Abritage Telegram notification test - connection successful!"
	return c.SendMessage(ctx, testMsg)
}
```

### Database Schema for Notifications

**Persist notification history:**

```sql
-- migrations/007_notifications.up.sql

-- Create notifications table for notification history
CREATE TABLE IF NOT EXISTS notifications (
    id SERIAL PRIMARY KEY,
    type VARCHAR(50) NOT NULL,
    priority INTEGER NOT NULL,
    status VARCHAR(20) NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    message TEXT NOT NULL,
    error TEXT,
    sent_at TIMESTAMP,
    trade_id VARCHAR(36),
    incident_id VARCHAR(36),
    details_json JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create indexes for notifications queries
CREATE INDEX IF NOT EXISTS idx_notifications_timestamp ON notifications(timestamp DESC);
CREATE INDEX IF NOT EXISTS idx_notifications_type ON notifications(type);
CREATE INDEX IF NOT EXISTS idx_notifications_status ON notifications(status);
CREATE INDEX IF NOT EXISTS idx_notifications_priority ON notifications(priority DESC);
CREATE INDEX IF NOT EXISTS idx_notifications_trade_id ON notifications(trade_id) WHERE trade_id IS NOT NULL;

-- Create notification_milestones table to track achieved milestones
CREATE TABLE IF NOT EXISTS notification_milestones (
    milestone VARCHAR(100) PRIMARY KEY,
    achieved_at TIMESTAMP NOT NULL,
    trade_id VARCHAR(36),
    details_json JSONB
);

COMMENT ON TABLE notifications IS 'Notification delivery history';
COMMENT ON TABLE notification_milestones IS 'Achieved notification milestones (sent only once)';
COMMENT ON COLUMN notifications.type IS 'Notification type: CRASH, SAFE_MODE, LOSS_DETECTION, STARTUP, TRADE_MILESTONE';
COMMENT ON COLUMN notifications.priority IS 'Priority: 0=LOW, 1=NORMAL, 2=HIGH, 3=CRITICAL';
COMMENT ON COLUMN notifications.status IS 'Status: PENDING, SENT, FAILED, DEDUPLICATED';
```

```sql
-- migrations/007_notifications.down.sql

DROP TABLE IF EXISTS notification_milestones;
DROP TABLE IF EXISTS notifications;
```

### Notification Queries (sqlc)

**Type-safe notification queries:**

```sql
-- internal/storage/queries/notification_queries.sql

-- name: SaveNotification :exec
INSERT INTO notifications (
    type,
    priority,
    status,
    timestamp,
    message,
    error,
    sent_at,
    trade_id,
    incident_id,
    details_json
) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10);

-- name: GetNotificationHistory :many
SELECT
    id,
    type,
    priority,
    status,
    timestamp,
    message,
    error,
    sent_at,
    trade_id,
    created_at
FROM notifications
ORDER BY timestamp DESC
LIMIT $1;

-- name: GetNotificationsByType :many
SELECT
    id,
    type,
    priority,
    status,
    timestamp,
    message,
    sent_at
FROM notifications
WHERE type = $1
ORDER BY timestamp DESC
LIMIT $2;

-- name: GetNotificationStats :one
SELECT
    COUNT(*) AS total_notifications,
    COUNT(*) FILTER (WHERE status = 'SENT') AS sent_count,
    COUNT(*) FILTER (WHERE status = 'FAILED') AS failed_count,
    COUNT(*) FILTER (WHERE status = 'DEDUPLICATED') AS deduplicated_count,
    COUNT(*) FILTER (WHERE priority = 3) AS critical_count
FROM notifications
WHERE timestamp >= $1;

-- name: RecordMilestone :exec
INSERT INTO notification_milestones (
    milestone,
    achieved_at,
    trade_id,
    details_json
) VALUES ($1, $2, $3, $4)
ON CONFLICT (milestone) DO NOTHING;

-- name: CheckMilestoneAchieved :one
SELECT EXISTS(
    SELECT 1 FROM notification_milestones WHERE milestone = $1
) AS achieved;
```

### Helper Functions for Event Publishing

**Publish notification events:**

```go
// internal/notifications/helpers.go
package notifications

import (
	"context"
	"time"
)

// PublishCrashNotification publishes a crash notification event.
func PublishCrashNotification(
	ctx context.Context,
	notifier *Notifier,
	pid int,
	errorMsg string,
	stackTrace string,
	lastTrade string,
) error {
	event := NotificationEvent{
		Type:      NotificationTypeCrash,
		Priority:  PriorityCritical,
		Timestamp: time.Now(),
		Title:     "Bot Crashed",
		Message:   "The bot has crashed unexpectedly",
		Details: map[string]interface{}{
			"pid":         pid,
			"error":       errorMsg,
			"stack_trace": stackTrace,
			"last_trade":  lastTrade,
		},
	}

	return notifier.Notify(ctx, event)
}

// PublishSafeModeNotification publishes a SAFE MODE notification event.
func PublishSafeModeNotification(
	ctx context.Context,
	notifier *Notifier,
	reason string,
	lastTrade string,
	balanceUSD float64,
) error {
	event := NotificationEvent{
		Type:      NotificationTypeSafeMode,
		Priority:  PriorityCritical,
		Timestamp: time.Now(),
		Title:     "SAFE MODE Activated",
		Message:   "Trading has been suspended",
		Details: map[string]interface{}{
			"reason":      reason,
			"last_trade":  lastTrade,
			"balance_usd": balanceUSD,
		},
	}

	return notifier.Notify(ctx, event)
}

// PublishLossDetectionNotification publishes a loss detection notification event.
func PublishLossDetectionNotification(
	ctx context.Context,
	notifier *Notifier,
	tradeID string,
	expectedProfit float64,
	actualProfit float64,
	difference float64,
	differencePercent float64,
) error {
	event := NotificationEvent{
		Type:      NotificationTypeLossDetection,
		Priority:  PriorityCritical,
		Timestamp: time.Now(),
		Title:     "Loss Detected",
		Message:   "Reconciliation failed - unexpected loss",
		Details: map[string]interface{}{
			"trade_id":           tradeID,
			"expected_profit":    expectedProfit,
			"actual_profit":      actualProfit,
			"difference":         difference,
			"difference_percent": differencePercent,
		},
		TradeID: tradeID,
	}

	return notifier.Notify(ctx, event)
}

// PublishStartupNotification publishes a startup notification event.
func PublishStartupNotification(
	ctx context.Context,
	notifier *Notifier,
	mode string,
	version string,
	maxTradesPerDay int,
	maxAmountPerTrade float64,
) error {
	priority := PriorityHigh
	if mode == "live" {
		priority = PriorityCritical // LIVE mode startup is critical
	}

	event := NotificationEvent{
		Type:      NotificationTypeStartup,
		Priority:  priority,
		Timestamp: time.Now(),
		Title:     "Bot Started",
		Message:   fmt.Sprintf("Bot started in %s mode", mode),
		Details: map[string]interface{}{
			"mode":                 mode,
			"version":              version,
			"max_trades_per_day":   maxTradesPerDay,
			"max_amount_per_trade": maxAmountPerTrade,
		},
	}

	return notifier.Notify(ctx, event)
}

// PublishTradeMilestoneNotification publishes a trade milestone notification event.
func PublishTradeMilestoneNotification(
	ctx context.Context,
	notifier *Notifier,
	store NotificationStore,
	milestone string,
	profit float64,
	totalProfit float64,
	tradesCount int,
	tradeID string,
) error {
	// Check if milestone already achieved
	achieved, err := store.CheckMilestoneAchieved(ctx, milestone)
	if err != nil {
		return fmt.Errorf("checking milestone: %w", err)
	}

	if achieved {
		// Milestone already achieved - don't send duplicate
		return nil
	}

	event := NotificationEvent{
		Type:      NotificationTypeTradeMilestone,
		Priority:  PriorityNormal,
		Timestamp: time.Now(),
		Title:     "Milestone Achieved",
		Message:   fmt.Sprintf("Milestone: %s", milestone),
		Details: map[string]interface{}{
			"milestone":    milestone,
			"profit":       profit,
			"total_profit": totalProfit,
			"trades_count": tradesCount,
		},
		TradeID: tradeID,
	}

	// Send notification
	if err := notifier.Notify(ctx, event); err != nil {
		return err
	}

	// Record milestone as achieved
	return store.RecordMilestone(ctx, milestone, time.Now(), tradeID, event.Details)
}
```

### Unit Tests

**Notification System Tests:**

```go
// internal/notifications/notifier_test.go
package notifications

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestNotifier_Notify_Success(t *testing.T) {
	// Create mock Telegram client
	mockTelegram := &mockTelegramClient{
		sendFunc: func(ctx context.Context, message string) error {
			return nil // Success
		},
	}

	// Create notifier with default preferences
	prefs := DefaultNotificationPreferences()
	notifier := NewNotifier(mockTelegram, nil, prefs)

	ctx := context.Background()
	err := notifier.Start(ctx)
	require.NoError(t, err)
	defer notifier.Stop(ctx)

	// Send notification
	event := NotificationEvent{
		Type:     NotificationTypeCrash,
		Priority: PriorityCritical,
		Title:    "Test Crash",
		Message:  "Test crash notification",
	}

	err = notifier.Notify(ctx, event)
	assert.NoError(t, err)

	// Give time for async processing
	time.Sleep(100 * time.Millisecond)
}

func TestNotifier_Notify_Disabled(t *testing.T) {
	// Create notifier with notifications disabled
	prefs := DefaultNotificationPreferences()
	prefs.Enabled = false

	notifier := NewNotifier(nil, nil, prefs)

	ctx := context.Background()
	err := notifier.Start(ctx)
	require.NoError(t, err)
	defer notifier.Stop(ctx)

	// Send notification
	event := NotificationEvent{
		Type:     NotificationTypeCrash,
		Priority: PriorityCritical,
	}

	err = notifier.Notify(ctx, event)
	assert.NoError(t, err) // Should succeed but not send
}

func TestNotifier_Notify_BelowMinimumPriority(t *testing.T) {
	prefs := DefaultNotificationPreferences()
	prefs.MinimumPriority = PriorityHigh // Only HIGH and CRITICAL

	notifier := NewNotifier(nil, nil, prefs)

	ctx := context.Background()

	// Send low priority notification
	event := NotificationEvent{
		Type:     NotificationTypeTradeMilestone,
		Priority: PriorityNormal, // Below minimum
	}

	err := notifier.Notify(ctx, event)
	assert.NoError(t, err) // Filtered out, but no error
}

func TestRateLimiter_Allow(t *testing.T) {
	limiter := NewRateLimiter(3, time.Minute)

	// Should allow first 3 messages
	assert.True(t, limiter.Allow())
	assert.True(t, limiter.Allow())
	assert.True(t, limiter.Allow())

	// Should block 4th message
	assert.False(t, limiter.Allow())
}

func TestNotificationQueue_Priority(t *testing.T) {
	queue := NewNotificationQueue(10)

	// Enqueue events with different priorities
	lowEvent := NotificationEvent{Type: NotificationTypeTradeMilestone, Priority: PriorityLow}
	highEvent := NotificationEvent{Type: NotificationTypeSafeMode, Priority: PriorityHigh}
	criticalEvent := NotificationEvent{Type: NotificationTypeCrash, Priority: PriorityCritical}

	queue.Enqueue(lowEvent)
	queue.Enqueue(highEvent)
	queue.Enqueue(criticalEvent)

	// Dequeue should return in priority order (CRITICAL first)
	event1, ok := queue.Dequeue()
	assert.True(t, ok)
	assert.Equal(t, PriorityCritical, event1.Priority)

	event2, ok := queue.Dequeue()
	assert.True(t, ok)
	assert.Equal(t, PriorityHigh, event2.Priority)

	event3, ok := queue.Dequeue()
	assert.True(t, ok)
	assert.Equal(t, PriorityLow, event3.Priority)
}

func TestDeduplicator_IsDuplicate(t *testing.T) {
	dedup := NewDeduplicator(5 * time.Second)

	event := NotificationEvent{
		Type:    NotificationTypeCrash,
		Title:   "Test Crash",
		TradeID: "trade-123",
	}

	// First occurrence should not be duplicate
	assert.False(t, dedup.IsDuplicate(event))

	// Immediate second occurrence should be duplicate
	assert.True(t, dedup.IsDuplicate(event))

	// Wait for expiration
	time.Sleep(6 * time.Second)

	// After expiration, should not be duplicate
	assert.False(t, dedup.IsDuplicate(event))
}

// Mock Telegram client for testing
type mockTelegramClient struct {
	sendFunc func(ctx context.Context, message string) error
}

func (m *mockTelegramClient) SendMessage(ctx context.Context, message string) error {
	if m.sendFunc != nil {
		return m.sendFunc(ctx, message)
	}
	return nil
}

func (m *mockTelegramClient) TestConnection(ctx context.Context) error {
	return nil
}
```

### Critical Go Patterns

**🚨 NOTIFICATION SYSTEM GOLDEN RULES:**

1. **ALWAYS bypass rate limiter for CRITICAL priority** → CRASH/SAFE_MODE must always notify
2. **ALWAYS deduplicate notifications** → Prevent spam from repeated events
3. **ALWAYS continue bot operation on notification failure** → Telegram down != bot down
4. **ALWAYS use priority queue** → CRITICAL notifications sent first
5. **ALWAYS persist notification history** → Audit trail of all notifications
6. **NEVER block bot operation on notification** → Async, non-blocking design
7. **NEVER send duplicate milestones** → Check milestone_achieved before sending
8. **NEVER expose sensitive data in notifications** → Mask API keys, full balances

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Block bot operation waiting for Telegram
err := telegram.SendMessage(ctx, message)
if err != nil {
	return err // Bot stops if Telegram fails!
}

// ❌ WRONG - No rate limiting
for range events {
	telegram.SendMessage(ctx, message) // Spam!
}

// ❌ WRONG - Duplicate milestone notifications
PublishTradeMilestoneNotification(...) // Send every time!

// ❌ WRONG - Expose sensitive data
message := fmt.Sprintf("API Key: %s", apiKey) // SECURITY RISK!
```

**Correct Patterns:**

```go
// ✅ CORRECT - Non-blocking notification
go func() {
	if err := notifier.Notify(ctx, event); err != nil {
		log.Error().Err(err).Msg("notification failed")
		// Continue bot operation
	}
}()

// ✅ CORRECT - Rate limiting with priority bypass
if event.Priority < PriorityCritical {
	if !rateLimiter.Allow() {
		queue.Enqueue(event) // Queue for later
		return nil
	}
}

// ✅ CORRECT - Check milestone before sending
achieved, _ := store.CheckMilestoneAchieved(ctx, milestone)
if achieved {
	return nil // Don't send duplicate
}
```

### References

**Story Source:**
- Epic 7, Story 7.2: `_bmad-output/planning-artifacts/epics.md` lines 1680-1710

**Functional Requirements:**
- **FR46:** Notification Telegram crash service
- **FR47:** Notification Telegram SAFE MODE activé
- **FR48:** Notification Telegram incident critique
- **FR49:** Limitation notifications critiques uniquement

**Non-Functional Requirements:**
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux

**UX Requirements:**
- **UX-10:** Notifications intelligentes: Critiques + trades symboliques uniquement (premier LIVE, premier nocturne)

**Architecture Requirements:**
- **ARCH-12:** Inter-Service Communication (Channels Go)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)
- **ARCH-19:** Code Organization (Dependency Injection, Interface-based)

**Dependencies:**
- Story 2.5: Auto-restart after crash (crash detection)
- Story 2.6: SAFE MODE implementation (SAFE MODE state transitions)
- Story 5.4: Loss detection & auto-pause (loss detection events)
- Story 6.6: Complete audit trail with reconciliation (reconciliation failures)
- Story 7.1: Telegram bot integration (Telegram client)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (context wrapping, non-blocking)
- Concurrency (goroutines, channels, priority queues)
- Logging (zerolog structured logs)

**External Documentation:**
- [go-telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api)
- [Go container/heap](https://pkg.go.dev/container/heap)
- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/notifications/notifier.go (main notifier implementation)
- internal/notifications/formatter.go (notification formatting)
- internal/notifications/rate_limiter.go (rate limiting)
- internal/notifications/queue.go (priority queue)
- internal/notifications/deduplicator.go (deduplication)
- internal/notifications/helpers.go (event publishing helpers)
- internal/notifications/telegram/client.go (Telegram client)
- internal/notifications/notifier_test.go (notifier tests)
- internal/notifications/rate_limiter_test.go (rate limiter tests)
- internal/notifications/queue_test.go (queue tests)
- internal/notifications/deduplicator_test.go (deduplicator tests)
- internal/storage/queries/notification_queries.sql (notification queries)
- migrations/007_notifications.up.sql (database migration up)
- migrations/007_notifications.down.sql (database migration down)
- cmd/botctl/notify.go (notification CLI commands)
- tests/integration/notifications_test.go (integration tests)
