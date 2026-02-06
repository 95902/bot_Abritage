# Story 7.1: Telegram Bot Integration

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want Telegram notifications for critical events,
So that I'm alerted even when not at my computer.

## Acceptance Criteria

**Given** I configure TELEGRAM_BOT_TOKEN in .env
**When** the bot starts
**Then** Telegram integration is initialized and tested

**Given** Telegram API is reachable
**When** bot starts successfully
**Then** a welcome message is sent: "bot_Abritage connected - monitoring active"

**Given** Telegram API is down
**When** notification fails
**Then** error is logged but bot continues operating

**And** Telegram library: go-telegram-bot-api

## Tasks / Subtasks

- [ ] Design Telegram notification data structures (AC: #1)
  - [ ] Create `internal/notifications/telegram.go`
  - [ ] Define TelegramNotifier struct
  - [ ] Define NotificationMessage struct
  - [ ] Define NotificationPriority enum (INFO, WARNING, CRITICAL)
  - [ ] Define NotificationTemplate interface
  - [ ] Add JSON serialization tags (snake_case)
  - [ ] Document notification message format
  - [ ] Define retry policy for failed notifications

- [ ] Implement Telegram client initialization (AC: #1)
  - [ ] Load TELEGRAM_BOT_TOKEN from environment variables
  - [ ] Validate token format (non-empty, correct structure)
  - [ ] Initialize go-telegram-bot-api client
  - [ ] Configure HTTP client timeouts (5s default)
  - [ ] Store client instance in TelegramNotifier
  - [ ] Handle initialization errors gracefully
  - [ ] Log successful initialization
  - [ ] Implement client health check

- [ ] Implement Telegram API connectivity test (AC: #2)
  - [ ] Send test message on bot startup
  - [ ] Verify API response success
  - [ ] Log successful connection
  - [ ] Handle test message failure gracefully
  - [ ] Implement retry logic for test (max 3 retries)
  - [ ] Timeout for connectivity test (10s)
  - [ ] Log detailed error on failure
  - [ ] Continue bot operation even if test fails

- [ ] Implement welcome message notification (AC: #2)
  - [ ] Generate welcome message text
  - [ ] Include bot version and startup timestamp
  - [ ] Include current mode (dry-run/paper/live)
  - [ ] Include system configuration summary
  - [ ] Send welcome message via Telegram API
  - [ ] Format message with Markdown
  - [ ] Handle send failure gracefully
  - [ ] Log welcome message delivery status

- [ ] Implement core notification sending (AC: #3)
  - [ ] Create SendNotification(msg NotificationMessage) method
  - [ ] Build message text from template
  - [ ] Format message with Markdown/HTML
  - [ ] Add timestamp to message
  - [ ] Add priority indicator (emoji)
  - [ ] Send message via Telegram API
  - [ ] Handle rate limiting (Telegram API limits)
  - [ ] Implement retry logic (exponential backoff)
  - [ ] Log successful sends
  - [ ] Log failures with full context

- [ ] Implement notification templates (AC: #2, #3)
  - [ ] Create template for welcome message
  - [ ] Create template for bot started
  - [ ] Create template for bot stopped
  - [ ] Create template for mode change (dry-run → live)
  - [ ] Create template for generic INFO message
  - [ ] Create template for WARNING message
  - [ ] Create template for CRITICAL alert
  - [ ] Support template variables (e.g., {{version}}, {{timestamp}})
  - [ ] Format templates with Markdown

- [ ] Implement notification priority levels (AC: #3)
  - [ ] Define priority: INFO (ℹ️)
  - [ ] Define priority: WARNING (⚠️)
  - [ ] Define priority: CRITICAL (🚨)
  - [ ] Map priority to emoji prefix
  - [ ] Apply different formatting per priority
  - [ ] Support priority-based filtering
  - [ ] Log priority in structured logs
  - [ ] Document priority usage guidelines

- [ ] Implement notification rate limiting (AC: #3)
  - [ ] Create rate limiter (max 5 messages/minute)
  - [ ] Track message timestamps
  - [ ] Queue messages when rate limit hit
  - [ ] Implement message queue (buffered channel)
  - [ ] Process queue with rate limiting
  - [ ] Drop messages if queue full (log warning)
  - [ ] Log rate limit events
  - [ ] Make rate limit configurable

- [ ] Implement notification retry logic (AC: #3)
  - [ ] Detect Telegram API errors
  - [ ] Implement exponential backoff (1s, 2s, 4s)
  - [ ] Max retry attempts: 3
  - [ ] Retry only on transient errors (network, timeout)
  - [ ] Don't retry on permanent errors (invalid token)
  - [ ] Log retry attempts
  - [ ] Give up after max retries
  - [ ] Continue bot operation on failure

- [ ] Implement graceful degradation (AC: #3)
  - [ ] Detect Telegram API unavailable
  - [ ] Log ERROR but continue bot operation
  - [ ] Store failed notifications (optional)
  - [ ] Don't block critical bot operations
  - [ ] Periodic retry of failed notifications
  - [ ] Alert when Telegram unavailable for >1h
  - [ ] Document degraded mode behavior
  - [ ] Support fallback notification channels (future)

- [ ] Implement notification configuration (AC: #1)
  - [ ] Add telegram_enabled to config (default: true)
  - [ ] Add telegram_chat_id to config (required)
  - [ ] Add telegram_retry_max_attempts (default: 3)
  - [ ] Add telegram_rate_limit_per_minute (default: 5)
  - [ ] Add telegram_timeout_seconds (default: 5)
  - [ ] Validate configuration at startup
  - [ ] Support multiple chat IDs (future)
  - [ ] Document configuration options

- [ ] Implement chat ID discovery (AC: #1)
  - [ ] Create botctl command: telegram-setup
  - [ ] Display instructions to user
  - [ ] Poll Telegram API for updates
  - [ ] Detect user sending message to bot
  - [ ] Extract chat_id from update
  - [ ] Display chat_id to user
  - [ ] Prompt to add to .env file
  - [ ] Validate chat_id works (send test message)

- [ ] Implement notification delivery status tracking
  - [ ] Track sent notifications count
  - [ ] Track failed notifications count
  - [ ] Track retry attempts count
  - [ ] Track rate limit hits count
  - [ ] Expose metrics via dashboard API
  - [ ] Log statistics periodically
  - [ ] Create notification_history table (optional)
  - [ ] Support delivery status queries

- [ ] Implement notification message formatting
  - [ ] Support Markdown format
  - [ ] Support HTML format (future)
  - [ ] Escape special characters
  - [ ] Format code blocks (```...```)
  - [ ] Format bold (**text**)
  - [ ] Format italic (*text*)
  - [ ] Format links [text](url)
  - [ ] Handle long messages (split if >4096 chars)

- [ ] Implement notification context enrichment
  - [ ] Add bot version to all messages
  - [ ] Add timestamp to all messages
  - [ ] Add current mode (dry-run/live) to alerts
  - [ ] Add system state to critical alerts
  - [ ] Add trade ID to trade-related notifications
  - [ ] Add incident ID to incident notifications
  - [ ] Format context clearly
  - [ ] Make context optional per notification

- [ ] Create notification testing tools
  - [ ] CLI command: botctl notify test
  - [ ] Send test notification via CLI
  - [ ] Specify priority (--priority CRITICAL)
  - [ ] Specify message (--message "Test")
  - [ ] Verify delivery
  - [ ] Display delivery status
  - [ ] Document testing procedure
  - [ ] Create automated notification tests

- [ ] Implement notification filtering
  - [ ] Filter by priority (only send CRITICAL)
  - [ ] Filter by category (only crashes, not trades)
  - [ ] Support whitelist/blacklist patterns
  - [ ] Make filtering configurable
  - [ ] Document filtering rules
  - [ ] Default: send all notifications
  - [ ] Log filtered notifications
  - [ ] Support dynamic filter updates

- [ ] Implement notification batching (future)
  - [ ] Batch multiple INFO messages
  - [ ] Send batches every N minutes
  - [ ] Don't batch WARNING/CRITICAL
  - [ ] Format batched messages clearly
  - [ ] Make batching configurable
  - [ ] Default: no batching for MVP
  - [ ] Document batching behavior

- [ ] Create comprehensive unit tests
  - [ ] Test TelegramNotifier initialization
  - [ ] Test SendNotification success
  - [ ] Test SendNotification failure
  - [ ] Test retry logic
  - [ ] Test rate limiting
  - [ ] Test message formatting
  - [ ] Test template rendering
  - [ ] Test priority mapping
  - [ ] Test configuration validation
  - [ ] Test graceful degradation

- [ ] Create integration tests
  - [ ] Test full notification flow
  - [ ] Test Telegram API connectivity
  - [ ] Test welcome message on startup
  - [ ] Test notification delivery
  - [ ] Test retry on transient failure
  - [ ] Test graceful degradation on API down
  - [ ] Test rate limiting behavior
  - [ ] Test chat ID discovery
  - [ ] Use mock Telegram API for tests
  - [ ] Document integration test setup

- [ ] Create manual testing guide
  - [ ] Test bot startup with valid token
  - [ ] Test bot startup with invalid token
  - [ ] Test welcome message delivery
  - [ ] Test sending test notification
  - [ ] Test rate limiting (send >5 messages/min)
  - [ ] Test Telegram API unavailable
  - [ ] Test chat ID discovery
  - [ ] Document expected behaviors

- [ ] Implement notification security
  - [ ] Validate TELEGRAM_BOT_TOKEN format
  - [ ] Never log token in plaintext
  - [ ] Mask token in logs (show first/last 4 chars)
  - [ ] Validate chat_id format
  - [ ] Prevent notification injection
  - [ ] Sanitize message content
  - [ ] Rate limit per chat_id
  - [ ] Document security considerations

- [ ] Implement error handling patterns
  - [ ] Handle network timeouts
  - [ ] Handle invalid token errors
  - [ ] Handle invalid chat_id errors
  - [ ] Handle rate limit errors (429)
  - [ ] Handle Telegram API errors
  - [ ] Handle message too long errors
  - [ ] Provide clear error messages
  - [ ] Log all errors with context

- [ ] Update documentation
  - [ ] Document Telegram integration setup
  - [ ] Document TELEGRAM_BOT_TOKEN creation
  - [ ] Document chat ID discovery process
  - [ ] Document notification configuration
  - [ ] Document notification priorities
  - [ ] Document message templates
  - [ ] Provide troubleshooting guide
  - [ ] Document rate limiting behavior

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements Telegram bot integration for critical notifications:
- **FR46:** Notifier User #0 via Telegram en cas de crash (PID, timestamp, traceback)
- **FR47:** Notifier User #0 via Telegram lorsque SAFE MODE activé
- **FR48:** Notifier User #0 via Telegram en cas d'incident critique
- **FR49:** Limiter notifications aux événements critiques (pas de spam)
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux (log ERROR, système continue)
- **UX-10:** Notifications intelligentes (critiques + trades symboliques)

See: `_bmad-output/planning-artifacts/epics.md` lines 1656-1677 for Epic 7 Story 7.1 details.

### Telegram Integration Architecture

**Core Components:**

```go
// internal/notifications/telegram.go
package notifications

import (
	"context"
	"fmt"
	"strings"
	"sync"
	"time"

	tgbotapi "github.com/go-telegram-bot-api/telegram-bot-api/v5"
	"github.com/rs/zerolog/log"
)

// TelegramNotifier sends notifications via Telegram.
type TelegramNotifier struct {
	bot              *tgbotapi.BotAPI
	chatID           int64
	enabled          bool
	rateLimiter      *RateLimiter
	retryPolicy      RetryPolicy
	messageQueue     chan *NotificationMessage
	mu               sync.RWMutex
	sentCount        int64
	failedCount      int64
	retryCount       int64
	rateLimitHits    int64
}

// NotificationMessage represents a notification to be sent.
type NotificationMessage struct {
	Text            string                 `json:"text"`
	Priority        NotificationPriority   `json:"priority"`
	Category        NotificationCategory   `json:"category"`
	Context         map[string]interface{} `json:"context,omitempty"`
	Timestamp       time.Time              `json:"timestamp"`
	MessageID       string                 `json:"message_id"`
	RetryAttempt    int                    `json:"retry_attempt"`
}

// NotificationPriority represents the priority level of a notification.
type NotificationPriority string

const (
	PriorityInfo     NotificationPriority = "INFO"
	PriorityWarning  NotificationPriority = "WARNING"
	PriorityCritical NotificationPriority = "CRITICAL"
)

// NotificationCategory represents the category of a notification.
type NotificationCategory string

const (
	CategorySystem       NotificationCategory = "SYSTEM"
	CategoryTrade        NotificationCategory = "TRADE"
	CategoryIncident     NotificationCategory = "INCIDENT"
	CategoryReconciliation NotificationCategory = "RECONCILIATION"
	CategorySafeMode     NotificationCategory = "SAFE_MODE"
)

// String returns the emoji for the priority.
func (p NotificationPriority) Emoji() string {
	switch p {
	case PriorityInfo:
		return "ℹ️"
	case PriorityWarning:
		return "⚠️"
	case PriorityCritical:
		return "🚨"
	default:
		return "📢"
	}
}

// String returns the string representation of the priority.
func (p NotificationPriority) String() string {
	return string(p)
}

// RetryPolicy defines retry behavior for failed notifications.
type RetryPolicy struct {
	MaxAttempts    int           `json:"max_attempts"`
	InitialBackoff time.Duration `json:"initial_backoff"`
	MaxBackoff     time.Duration `json:"max_backoff"`
	BackoffFactor  float64       `json:"backoff_factor"`
}

// DefaultRetryPolicy returns the default retry policy.
func DefaultRetryPolicy() RetryPolicy {
	return RetryPolicy{
		MaxAttempts:    3,
		InitialBackoff: 1 * time.Second,
		MaxBackoff:     10 * time.Second,
		BackoffFactor:  2.0,
	}
}

// RateLimiter limits notification sending rate.
type RateLimiter struct {
	maxPerMinute int
	timestamps   []time.Time
	mu           sync.Mutex
}

// NewRateLimiter creates a new rate limiter.
func NewRateLimiter(maxPerMinute int) *RateLimiter {
	return &RateLimiter{
		maxPerMinute: maxPerMinute,
		timestamps:   make([]time.Time, 0),
	}
}

// Allow checks if a message can be sent based on rate limits.
func (r *RateLimiter) Allow() bool {
	r.mu.Lock()
	defer r.mu.Unlock()

	now := time.Now()
	oneMinuteAgo := now.Add(-1 * time.Minute)

	// Remove timestamps older than 1 minute
	validTimestamps := make([]time.Time, 0)
	for _, ts := range r.timestamps {
		if ts.After(oneMinuteAgo) {
			validTimestamps = append(validTimestamps, ts)
		}
	}
	r.timestamps = validTimestamps

	// Check if under limit
	if len(r.timestamps) >= r.maxPerMinute {
		return false
	}

	// Add current timestamp
	r.timestamps = append(r.timestamps, now)
	return true
}

// Wait waits until a message can be sent.
func (r *RateLimiter) Wait() time.Duration {
	r.mu.Lock()
	defer r.mu.Unlock()

	if len(r.timestamps) < r.maxPerMinute {
		return 0
	}

	// Calculate how long to wait
	oldestTimestamp := r.timestamps[0]
	waitTime := time.Until(oldestTimestamp.Add(1 * time.Minute))

	if waitTime < 0 {
		return 0
	}

	return waitTime
}
```

### Telegram Notifier Implementation

**Complete notification system:**

```go
// TelegramConfig contains Telegram configuration.
type TelegramConfig struct {
	Enabled            bool          `json:"enabled"`
	BotToken           string        `json:"bot_token"`
	ChatID             int64         `json:"chat_id"`
	RetryMaxAttempts   int           `json:"retry_max_attempts"`
	RateLimitPerMinute int           `json:"rate_limit_per_minute"`
	TimeoutSeconds     int           `json:"timeout_seconds"`
}

// NewTelegramNotifier creates a new Telegram notifier.
func NewTelegramNotifier(config TelegramConfig) (*TelegramNotifier, error) {
	if !config.Enabled {
		log.Info().Msg("Telegram notifications disabled")
		return &TelegramNotifier{
			enabled: false,
		}, nil
	}

	// Validate configuration
	if err := validateConfig(config); err != nil {
		return nil, fmt.Errorf("invalid Telegram configuration: %w", err)
	}

	// Initialize Telegram bot
	bot, err := tgbotapi.NewBotAPI(config.BotToken)
	if err != nil {
		return nil, fmt.Errorf("initializing Telegram bot: %w", err)
	}

	// Configure bot
	bot.Debug = false
	client := bot.Client
	client.Timeout = time.Duration(config.TimeoutSeconds) * time.Second

	log.Info().
		Str("bot_username", bot.Self.UserName).
		Int64("chat_id", config.ChatID).
		Msg("Telegram bot initialized successfully")

	// Create notifier
	notifier := &TelegramNotifier{
		bot:          bot,
		chatID:       config.ChatID,
		enabled:      true,
		rateLimiter:  NewRateLimiter(config.RateLimitPerMinute),
		retryPolicy:  DefaultRetryPolicy(),
		messageQueue: make(chan *NotificationMessage, 100), // Buffer 100 messages
	}

	// Override retry policy from config
	if config.RetryMaxAttempts > 0 {
		notifier.retryPolicy.MaxAttempts = config.RetryMaxAttempts
	}

	// Start message queue processor
	go notifier.processQueue()

	return notifier, nil
}

// validateConfig validates Telegram configuration.
func validateConfig(config TelegramConfig) error {
	if config.BotToken == "" {
		return fmt.Errorf("bot_token is required")
	}

	if config.ChatID == 0 {
		return fmt.Errorf("chat_id is required")
	}

	if config.RateLimitPerMinute <= 0 {
		return fmt.Errorf("rate_limit_per_minute must be positive")
	}

	if config.TimeoutSeconds <= 0 {
		return fmt.Errorf("timeout_seconds must be positive")
	}

	return nil
}

// TestConnection tests Telegram API connectivity.
func (n *TelegramNotifier) TestConnection(ctx context.Context) error {
	if !n.enabled {
		return nil
	}

	log.Info().Msg("testing Telegram API connectivity")

	// Send test message
	msg := tgbotapi.NewMessage(n.chatID, "🤖 bot_Abritage - Test de connexion Telegram")
	msg.ParseMode = "Markdown"

	ctx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	// Send message with retry
	for attempt := 1; attempt <= 3; attempt++ {
		_, err := n.bot.Send(msg)
		if err == nil {
			log.Info().Msg("Telegram API connectivity test successful")
			return nil
		}

		log.Warn().
			Err(err).
			Int("attempt", attempt).
			Msg("Telegram API connectivity test failed, retrying")

		if attempt < 3 {
			time.Sleep(time.Duration(attempt) * time.Second)
		}
	}

	log.Error().Msg("Telegram API connectivity test failed after 3 attempts")
	return fmt.Errorf("Telegram API connectivity test failed")
}

// SendWelcomeMessage sends a welcome message on bot startup.
func (n *TelegramNotifier) SendWelcomeMessage(ctx context.Context, version, mode string) error {
	if !n.enabled {
		return nil
	}

	text := fmt.Sprintf(
		"✅ *bot_Abritage connecté*\n\n"+
			"Version: `%s`\n"+
			"Mode: `%s`\n"+
			"Timestamp: `%s`\n"+
			"Statut: Monitoring actif\n\n"+
			"Le bot surveille activement les opportunités d'arbitrage.",
		version,
		mode,
		time.Now().Format(time.RFC3339),
	)

	msg := &NotificationMessage{
		Text:      text,
		Priority:  PriorityInfo,
		Category:  CategorySystem,
		Timestamp: time.Now(),
		MessageID: generateMessageID(),
	}

	return n.SendNotification(ctx, msg)
}

// SendNotification sends a notification via Telegram.
func (n *TelegramNotifier) SendNotification(ctx context.Context, msg *NotificationMessage) error {
	if !n.enabled {
		log.Debug().Msg("Telegram notifications disabled, skipping")
		return nil
	}

	// Check rate limit
	if !n.rateLimiter.Allow() {
		log.Warn().
			Str("message_id", msg.MessageID).
			Msg("rate limit exceeded, queueing message")

		n.incrementRateLimitHits()

		// Queue message for later delivery
		select {
		case n.messageQueue <- msg:
			return nil
		default:
			log.Error().
				Str("message_id", msg.MessageID).
				Msg("message queue full, dropping message")
			n.incrementFailedCount()
			return fmt.Errorf("message queue full")
		}
	}

	// Send message with retry
	err := n.sendWithRetry(ctx, msg)
	if err != nil {
		log.Error().
			Err(err).
			Str("message_id", msg.MessageID).
			Str("priority", msg.Priority.String()).
			Msg("failed to send Telegram notification")

		n.incrementFailedCount()
		return err
	}

	n.incrementSentCount()
	return nil
}

// sendWithRetry sends a message with retry logic.
func (n *TelegramNotifier) sendWithRetry(ctx context.Context, msg *NotificationMessage) error {
	backoff := n.retryPolicy.InitialBackoff

	for attempt := 1; attempt <= n.retryPolicy.MaxAttempts; attempt++ {
		msg.RetryAttempt = attempt

		// Format message text with priority emoji
		formattedText := fmt.Sprintf("%s *%s*\n\n%s",
			msg.Priority.Emoji(),
			msg.Priority.String(),
			msg.Text)

		// Add context if present
		if len(msg.Context) > 0 {
			formattedText += "\n\n_Context:_"
			for key, value := range msg.Context {
				formattedText += fmt.Sprintf("\n• %s: `%v`", key, value)
			}
		}

		// Create Telegram message
		telegramMsg := tgbotapi.NewMessage(n.chatID, formattedText)
		telegramMsg.ParseMode = "Markdown"

		// Send message
		_, err := n.bot.Send(telegramMsg)
		if err == nil {
			if attempt > 1 {
				log.Info().
					Str("message_id", msg.MessageID).
					Int("attempt", attempt).
					Msg("Telegram notification sent successfully after retry")
			}
			return nil
		}

		// Check if error is retryable
		if !isRetryableError(err) {
			log.Error().
				Err(err).
				Str("message_id", msg.MessageID).
				Msg("permanent Telegram API error, not retrying")
			return err
		}

		// Log retry
		log.Warn().
			Err(err).
			Str("message_id", msg.MessageID).
			Int("attempt", attempt).
			Int("max_attempts", n.retryPolicy.MaxAttempts).
			Dur("backoff", backoff).
			Msg("Telegram notification failed, retrying")

		n.incrementRetryCount()

		// Wait before retry
		if attempt < n.retryPolicy.MaxAttempts {
			select {
			case <-time.After(backoff):
				// Calculate next backoff
				backoff = time.Duration(float64(backoff) * n.retryPolicy.BackoffFactor)
				if backoff > n.retryPolicy.MaxBackoff {
					backoff = n.retryPolicy.MaxBackoff
				}
			case <-ctx.Done():
				return ctx.Err()
			}
		}
	}

	return fmt.Errorf("failed to send notification after %d attempts", n.retryPolicy.MaxAttempts)
}

// isRetryableError checks if an error is retryable.
func isRetryableError(err error) bool {
	errStr := err.Error()

	// Network errors are retryable
	if strings.Contains(errStr, "timeout") ||
		strings.Contains(errStr, "connection refused") ||
		strings.Contains(errStr, "network") ||
		strings.Contains(errStr, "i/o timeout") {
		return true
	}

	// Rate limit errors are retryable
	if strings.Contains(errStr, "429") ||
		strings.Contains(errStr, "Too Many Requests") {
		return true
	}

	// Invalid token is NOT retryable
	if strings.Contains(errStr, "Unauthorized") ||
		strings.Contains(errStr, "401") {
		return false
	}

	// Invalid chat_id is NOT retryable
	if strings.Contains(errStr, "Bad Request: chat not found") ||
		strings.Contains(errStr, "400") {
		return false
	}

	// Default: retry
	return true
}

// processQueue processes the message queue with rate limiting.
func (n *TelegramNotifier) processQueue() {
	log.Info().Msg("Telegram notification queue processor started")

	for msg := range n.messageQueue {
		// Wait for rate limit
		waitTime := n.rateLimiter.Wait()
		if waitTime > 0 {
			log.Debug().
				Dur("wait_time", waitTime).
				Msg("waiting for rate limit")
			time.Sleep(waitTime)
		}

		// Send message
		ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
		err := n.sendWithRetry(ctx, msg)
		cancel()

		if err != nil {
			log.Error().
				Err(err).
				Str("message_id", msg.MessageID).
				Msg("failed to send queued notification")
		}
	}

	log.Info().Msg("Telegram notification queue processor stopped")
}

// GetStats returns notification statistics.
func (n *TelegramNotifier) GetStats() NotificationStats {
	n.mu.RLock()
	defer n.mu.RUnlock()

	return NotificationStats{
		SentCount:     n.sentCount,
		FailedCount:   n.failedCount,
		RetryCount:    n.retryCount,
		RateLimitHits: n.rateLimitHits,
	}
}

// NotificationStats contains notification statistics.
type NotificationStats struct {
	SentCount     int64 `json:"sent_count"`
	FailedCount   int64 `json:"failed_count"`
	RetryCount    int64 `json:"retry_count"`
	RateLimitHits int64 `json:"rate_limit_hits"`
}

// incrementSentCount increments the sent counter.
func (n *TelegramNotifier) incrementSentCount() {
	n.mu.Lock()
	defer n.mu.Unlock()
	n.sentCount++
}

// incrementFailedCount increments the failed counter.
func (n *TelegramNotifier) incrementFailedCount() {
	n.mu.Lock()
	defer n.mu.Unlock()
	n.failedCount++
}

// incrementRetryCount increments the retry counter.
func (n *TelegramNotifier) incrementRetryCount() {
	n.mu.Lock()
	defer n.mu.Unlock()
	n.retryCount++
}

// incrementRateLimitHits increments the rate limit hits counter.
func (n *TelegramNotifier) incrementRateLimitHits() {
	n.mu.Lock()
	defer n.mu.Unlock()
	n.rateLimitHits++
}

// Close closes the notifier and releases resources.
func (n *TelegramNotifier) Close() error {
	if !n.enabled {
		return nil
	}

	log.Info().Msg("closing Telegram notifier")

	// Close message queue
	close(n.messageQueue)

	// Wait for queue to drain (with timeout)
	timeout := time.After(10 * time.Second)
	ticker := time.NewTicker(100 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-timeout:
			log.Warn().Msg("timeout waiting for Telegram message queue to drain")
			return nil
		case <-ticker.C:
			if len(n.messageQueue) == 0 {
				log.Info().Msg("Telegram message queue drained")
				return nil
			}
		}
	}
}

// generateMessageID generates a unique message ID.
func generateMessageID() string {
	return fmt.Sprintf("msg_%d", time.Now().UnixNano())
}
```

### Notification Templates

**Predefined message templates:**

```go
// internal/notifications/templates.go
package notifications

import (
	"fmt"
	"strings"
	"time"
)

// NotificationTemplate defines a notification template.
type NotificationTemplate interface {
	Render(data map[string]interface{}) string
}

// SimpleTemplate is a simple string template with variable substitution.
type SimpleTemplate struct {
	template string
}

// NewSimpleTemplate creates a new simple template.
func NewSimpleTemplate(template string) *SimpleTemplate {
	return &SimpleTemplate{
		template: template,
	}
}

// Render renders the template with data.
func (t *SimpleTemplate) Render(data map[string]interface{}) string {
	result := t.template

	for key, value := range data {
		placeholder := fmt.Sprintf("{{%s}}", key)
		result = strings.ReplaceAll(result, placeholder, fmt.Sprintf("%v", value))
	}

	return result
}

// Predefined templates
var (
	TemplateWelcome = NewSimpleTemplate(
		"✅ *bot_Abritage connecté*\n\n" +
			"Version: `{{version}}`\n" +
			"Mode: `{{mode}}`\n" +
			"Timestamp: `{{timestamp}}`\n" +
			"Statut: Monitoring actif\n\n" +
			"Le bot surveille activement les opportunités d'arbitrage.",
	)

	TemplateBotStarted = NewSimpleTemplate(
		"🚀 *Bot démarré*\n\n" +
			"Le bot a démarré avec succès en mode `{{mode}}`.\n" +
			"Configuration: {{config_summary}}",
	)

	TemplateBotStopped = NewSimpleTemplate(
		"🛑 *Bot arrêté*\n\n" +
			"Le bot a été arrêté.\n" +
			"Uptime: {{uptime}}\n" +
			"Trades exécutés: {{trade_count}}",
	)

	TemplateModeChange = NewSimpleTemplate(
		"🔄 *Changement de mode*\n\n" +
			"Mode changé: `{{old_mode}}` → `{{new_mode}}`\n" +
			"Timestamp: `{{timestamp}}`\n\n" +
			"⚠️ ATTENTION: {{warning_message}}",
	)

	TemplateLiveModeActivated = NewSimpleTemplate(
		"🚨 *MODE LIVE ACTIVÉ*\n\n" +
			"Le bot passe en mode LIVE.\n" +
			"Les trades seront exécutés avec de l'argent réel.\n\n" +
			"⚠️ *Vérifiez la configuration avant de continuer.*",
	)

	TemplateInfoMessage = NewSimpleTemplate(
		"ℹ️ *{{title}}*\n\n" +
			"{{message}}",
	)

	TemplateWarningMessage = NewSimpleTemplate(
		"⚠️ *AVERTISSEMENT: {{title}}*\n\n" +
			"{{message}}\n\n" +
			"Action requise: {{action}}",
	)

	TemplateCriticalAlert = NewSimpleTemplate(
		"🚨 *ALERTE CRITIQUE: {{title}}*\n\n" +
			"{{message}}\n\n" +
			"*Action immédiate requise*\n" +
			"{{action}}",
	)
)

// RenderTemplate renders a template with data and returns a NotificationMessage.
func RenderTemplate(
	template NotificationTemplate,
	priority NotificationPriority,
	category NotificationCategory,
	data map[string]interface{},
) *NotificationMessage {
	// Add default timestamp if not present
	if _, ok := data["timestamp"]; !ok {
		data["timestamp"] = time.Now().Format(time.RFC3339)
	}

	text := template.Render(data)

	return &NotificationMessage{
		Text:      text,
		Priority:  priority,
		Category:  category,
		Context:   data,
		Timestamp: time.Now(),
		MessageID: generateMessageID(),
	}
}
```

### Chat ID Discovery Tool

**CLI command to discover chat ID:**

```go
// cmd/botctl/telegram_setup.go
package main

import (
	"context"
	"fmt"
	"os"
	"time"

	tgbotapi "github.com/go-telegram-bot-api/telegram-bot-api/v5"
	"github.com/spf13/cobra"
)

var telegramSetupCmd = &cobra.Command{
	Use:   "telegram-setup",
	Short: "Configuration interactive de Telegram",
	Long: `Assistant de configuration pour obtenir le chat_id Telegram.

Cette commande vous guide à travers les étapes nécessaires pour
configurer les notifications Telegram.

Prérequis:
  1. Créer un bot via @BotFather sur Telegram
  2. Obtenir le token du bot
  3. Définir TELEGRAM_BOT_TOKEN dans .env

Exemple:
  botctl telegram-setup
`,
	RunE: runTelegramSetup,
}

func init() {
	rootCmd.AddCommand(telegramSetupCmd)
}

func runTelegramSetup(cmd *cobra.Command, args []string) error {
	fmt.Println("=================================================")
	fmt.Println("   bot_Abritage - Configuration Telegram")
	fmt.Println("=================================================")
	fmt.Println()

	// Step 1: Check for TELEGRAM_BOT_TOKEN
	botToken := os.Getenv("TELEGRAM_BOT_TOKEN")
	if botToken == "" {
		fmt.Println("❌ TELEGRAM_BOT_TOKEN non trouvé dans l'environnement.")
		fmt.Println()
		fmt.Println("Étapes pour créer un bot Telegram:")
		fmt.Println("  1. Ouvrir Telegram et rechercher @BotFather")
		fmt.Println("  2. Envoyer /newbot et suivre les instructions")
		fmt.Println("  3. Copier le token fourni par BotFather")
		fmt.Println("  4. Ajouter à votre fichier .env:")
		fmt.Println()
		fmt.Println("     TELEGRAM_BOT_TOKEN=votre_token_ici")
		fmt.Println()
		return fmt.Errorf("TELEGRAM_BOT_TOKEN manquant")
	}

	fmt.Printf("✓ TELEGRAM_BOT_TOKEN trouvé: %s...%s\n\n",
		botToken[:4], botToken[len(botToken)-4:])

	// Step 2: Initialize bot
	fmt.Println("🔌 Connexion au bot Telegram...")
	bot, err := tgbotapi.NewBotAPI(botToken)
	if err != nil {
		return fmt.Errorf("échec de connexion au bot Telegram: %w", err)
	}

	fmt.Printf("✓ Bot connecté: @%s\n\n", bot.Self.UserName)

	// Step 3: Instructions for user
	fmt.Println("📱 Instructions:")
	fmt.Println("  1. Ouvrir Telegram")
	fmt.Printf("  2. Rechercher votre bot: @%s\n", bot.Self.UserName)
	fmt.Println("  3. Envoyer n'importe quel message au bot (ex: /start)")
	fmt.Println()
	fmt.Println("⏳ En attente de votre message...")
	fmt.Println("   (Appuyez sur Ctrl+C pour annuler)")
	fmt.Println()

	// Step 4: Poll for updates
	u := tgbotapi.NewUpdate(0)
	u.Timeout = 60
	updates := bot.GetUpdatesChan(u)

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Minute)
	defer cancel()

	for {
		select {
		case update := <-updates:
			if update.Message == nil {
				continue
			}

			chatID := update.Message.Chat.ID
			username := update.Message.From.UserName
			firstName := update.Message.From.FirstName

			// Display discovered chat ID
			fmt.Println()
			fmt.Println("✅ Message reçu!")
			fmt.Printf("   Utilisateur: %s (@%s)\n", firstName, username)
			fmt.Printf("   Chat ID: %d\n\n", chatID)

			// Send confirmation message
			msg := tgbotapi.NewMessage(chatID,
				fmt.Sprintf("✅ Configuration réussie!\n\nVotre Chat ID est: `%d`\n\nAjoutez cette ligne à votre fichier .env:\n\n```\nTELEGRAM_CHAT_ID=%d\n```",
					chatID, chatID))
			msg.ParseMode = "Markdown"
			bot.Send(msg)

			// Display next steps
			fmt.Println("📝 Prochaines étapes:")
			fmt.Println("  1. Ajouter à votre fichier .env:")
			fmt.Println()
			fmt.Printf("     TELEGRAM_CHAT_ID=%d\n", chatID)
			fmt.Println()
			fmt.Println("  2. Redémarrer le bot")
			fmt.Println()
			fmt.Println("✓ Configuration terminée!")

			return nil

		case <-ctx.Done():
			fmt.Println()
			fmt.Println("⏱️ Timeout: Aucun message reçu après 5 minutes")
			fmt.Println()
			fmt.Println("Veuillez réessayer et envoyer un message au bot.")
			return fmt.Errorf("timeout en attente du message")
		}
	}
}
```

### Notification Testing Command

**CLI command to test notifications:**

```go
// cmd/botctl/notify_test.go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/spf13/cobra"

	"github.com/marcel/bot_Abritage/internal/notifications"
)

var (
	notifyTestPriority string
	notifyTestMessage  string
	notifyTestCategory string
)

var notifyTestCmd = &cobra.Command{
	Use:   "notify-test",
	Short: "Envoyer une notification de test via Telegram",
	Long: `Envoyer une notification de test pour vérifier la configuration Telegram.

Exemples:
  # Notification INFO
  botctl notify-test --message "Test de notification"

  # Notification WARNING
  botctl notify-test --priority WARNING --message "Test d'avertissement"

  # Notification CRITICAL
  botctl notify-test --priority CRITICAL --message "Test d'alerte critique"
`,
	RunE: runNotifyTest,
}

func init() {
	notifyTestCmd.Flags().StringVar(&notifyTestPriority, "priority", "INFO", "Priorité (INFO, WARNING, CRITICAL)")
	notifyTestCmd.Flags().StringVar(&notifyTestMessage, "message", "Message de test", "Message à envoyer")
	notifyTestCmd.Flags().StringVar(&notifyTestCategory, "category", "SYSTEM", "Catégorie (SYSTEM, TRADE, INCIDENT)")

	rootCmd.AddCommand(notifyTestCmd)
}

func runNotifyTest(cmd *cobra.Command, args []string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	// Parse priority
	var priority notifications.NotificationPriority
	switch notifyTestPriority {
	case "INFO":
		priority = notifications.PriorityInfo
	case "WARNING":
		priority = notifications.PriorityWarning
	case "CRITICAL":
		priority = notifications.PriorityCritical
	default:
		return fmt.Errorf("priorité invalide: %s (attendu: INFO, WARNING, CRITICAL)", notifyTestPriority)
	}

	// Parse category
	var category notifications.NotificationCategory
	switch notifyTestCategory {
	case "SYSTEM":
		category = notifications.CategorySystem
	case "TRADE":
		category = notifications.CategoryTrade
	case "INCIDENT":
		category = notifications.CategoryIncident
	default:
		return fmt.Errorf("catégorie invalide: %s", notifyTestCategory)
	}

	// Load configuration
	config := loadTelegramConfig()

	// Create notifier
	notifier, err := notifications.NewTelegramNotifier(config)
	if err != nil {
		return fmt.Errorf("initialisation du notificateur: %w", err)
	}
	defer notifier.Close()

	// Test connection
	fmt.Println("🔌 Test de connexion Telegram...")
	if err := notifier.TestConnection(ctx); err != nil {
		return fmt.Errorf("test de connexion échoué: %w", err)
	}
	fmt.Println("✓ Connexion réussie\n")

	// Create notification message
	msg := &notifications.NotificationMessage{
		Text:      notifyTestMessage,
		Priority:  priority,
		Category:  category,
		Timestamp: time.Now(),
		Context: map[string]interface{}{
			"test":    true,
			"version": "1.0.0",
		},
	}

	// Send notification
	fmt.Printf("📤 Envoi de la notification (%s)...\n", priority)
	if err := notifier.SendNotification(ctx, msg); err != nil {
		return fmt.Errorf("échec de l'envoi: %w", err)
	}

	fmt.Println("✓ Notification envoyée avec succès!\n")

	// Display statistics
	stats := notifier.GetStats()
	fmt.Println("Statistiques:")
	fmt.Printf("  Messages envoyés: %d\n", stats.SentCount)
	fmt.Printf("  Messages échoués: %d\n", stats.FailedCount)
	fmt.Printf("  Tentatives de retry: %d\n", stats.RetryCount)
	fmt.Printf("  Rate limit hits: %d\n", stats.RateLimitHits)

	return nil
}

func loadTelegramConfig() notifications.TelegramConfig {
	// Load from environment and config file
	// This is simplified for the example
	return notifications.TelegramConfig{
		Enabled:            true,
		BotToken:           os.Getenv("TELEGRAM_BOT_TOKEN"),
		ChatID:             getEnvInt64("TELEGRAM_CHAT_ID", 0),
		RetryMaxAttempts:   3,
		RateLimitPerMinute: 5,
		TimeoutSeconds:     5,
	}
}

func getEnvInt64(key string, defaultValue int64) int64 {
	valStr := os.Getenv(key)
	if valStr == "" {
		return defaultValue
	}
	val, err := strconv.ParseInt(valStr, 10, 64)
	if err != nil {
		return defaultValue
	}
	return val
}
```

### Integration with System Events

**Hook notifications into bot lifecycle:**

```go
// internal/bot/bot.go
package bot

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/notifications"
)

// Bot represents the main bot application.
type Bot struct {
	notifier     *notifications.TelegramNotifier
	version      string
	mode         string
	startTime    time.Time
	// ... other fields
}

// Start starts the bot.
func (b *Bot) Start(ctx context.Context) error {
	b.startTime = time.Now()

	log.Info().
		Str("version", b.version).
		Str("mode", b.mode).
		Msg("starting bot")

	// Test Telegram connection
	if err := b.notifier.TestConnection(ctx); err != nil {
		log.Error().Err(err).Msg("Telegram connection test failed, continuing anyway")
	}

	// Send welcome message
	if err := b.notifier.SendWelcomeMessage(ctx, b.version, b.mode); err != nil {
		log.Error().Err(err).Msg("failed to send welcome message, continuing anyway")
	}

	// Start bot components...
	// ...

	log.Info().Msg("bot started successfully")

	return nil
}

// Stop stops the bot.
func (b *Bot) Stop(ctx context.Context) error {
	log.Info().Msg("stopping bot")

	uptime := time.Since(b.startTime)

	// Send shutdown notification
	msg := notifications.RenderTemplate(
		notifications.TemplateBotStopped,
		notifications.PriorityInfo,
		notifications.CategorySystem,
		map[string]interface{}{
			"uptime":      formatDuration(uptime),
			"trade_count": b.getTradeCount(),
		},
	)

	if err := b.notifier.SendNotification(ctx, msg); err != nil {
		log.Error().Err(err).Msg("failed to send shutdown notification")
	}

	// Close notifier
	if err := b.notifier.Close(); err != nil {
		log.Error().Err(err).Msg("failed to close notifier")
	}

	log.Info().Msg("bot stopped")

	return nil
}

// NotifyCrash sends a crash notification.
func (b *Bot) NotifyCrash(ctx context.Context, err error, stackTrace string) {
	msg := notifications.RenderTemplate(
		notifications.TemplateCriticalAlert,
		notifications.PriorityCritical,
		notifications.CategorySystem,
		map[string]interface{}{
			"title":   "Bot Crash",
			"message": fmt.Sprintf("Le bot a crashé: %v", err),
			"action":  "Vérifier les logs et redémarrer si nécessaire",
		},
	)

	// Add stack trace to context
	msg.Context["stack_trace"] = stackTrace
	msg.Context["pid"] = os.Getpid()

	if err := b.notifier.SendNotification(ctx, msg); err != nil {
		log.Error().Err(err).Msg("failed to send crash notification")
	}
}

// NotifySafeMode sends a safe mode notification.
func (b *Bot) NotifySafeMode(ctx context.Context, reason string) {
	msg := notifications.RenderTemplate(
		notifications.TemplateCriticalAlert,
		notifications.PriorityCritical,
		notifications.CategorySafeMode,
		map[string]interface{}{
			"title":   "SAFE MODE Activé",
			"message": fmt.Sprintf("Le bot est passé en SAFE MODE.\n\nRaison: %s", reason),
			"action":  "Vérifier les logs et utiliser `botctl resume --confirm-safe` pour reprendre",
		},
	)

	if err := b.notifier.SendNotification(ctx, msg); err != nil {
		log.Error().Err(err).Msg("failed to send safe mode notification")
	}
}

// NotifyModeChange sends a mode change notification.
func (b *Bot) NotifyModeChange(ctx context.Context, oldMode, newMode string) {
	warningMessage := ""
	priority := notifications.PriorityInfo

	if newMode == "live" {
		warningMessage = "Les trades seront exécutés avec de l'argent réel!"
		priority = notifications.PriorityCritical
	}

	msg := notifications.RenderTemplate(
		notifications.TemplateModeChange,
		priority,
		notifications.CategorySystem,
		map[string]interface{}{
			"old_mode":        oldMode,
			"new_mode":        newMode,
			"warning_message": warningMessage,
		},
	)

	if err := b.notifier.SendNotification(ctx, msg); err != nil {
		log.Error().Err(err).Msg("failed to send mode change notification")
	}
}

func formatDuration(d time.Duration) string {
	hours := int(d.Hours())
	minutes := int(d.Minutes()) % 60
	return fmt.Sprintf("%dh %dm", hours, minutes)
}
```

### Unit Tests

**Comprehensive notification tests:**

```go
// internal/notifications/telegram_test.go
package notifications

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestTelegramConfig_Validation(t *testing.T) {
	tests := []struct {
		name    string
		config  TelegramConfig
		wantErr bool
	}{
		{
			name: "valid config",
			config: TelegramConfig{
				Enabled:            true,
				BotToken:           "valid_token",
				ChatID:             123456789,
				RetryMaxAttempts:   3,
				RateLimitPerMinute: 5,
				TimeoutSeconds:     5,
			},
			wantErr: false,
		},
		{
			name: "missing bot token",
			config: TelegramConfig{
				Enabled:            true,
				BotToken:           "",
				ChatID:             123456789,
				RateLimitPerMinute: 5,
				TimeoutSeconds:     5,
			},
			wantErr: true,
		},
		{
			name: "missing chat ID",
			config: TelegramConfig{
				Enabled:            true,
				BotToken:           "valid_token",
				ChatID:             0,
				RateLimitPerMinute: 5,
				TimeoutSeconds:     5,
			},
			wantErr: true,
		},
		{
			name: "invalid rate limit",
			config: TelegramConfig{
				Enabled:            true,
				BotToken:           "valid_token",
				ChatID:             123456789,
				RateLimitPerMinute: 0,
				TimeoutSeconds:     5,
			},
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := validateConfig(tt.config)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestRateLimiter_Allow(t *testing.T) {
	limiter := NewRateLimiter(3) // Max 3 per minute

	// First 3 should be allowed
	assert.True(t, limiter.Allow())
	assert.True(t, limiter.Allow())
	assert.True(t, limiter.Allow())

	// 4th should be denied
	assert.False(t, limiter.Allow())

	// Wait and check again
	time.Sleep(100 * time.Millisecond)
	assert.False(t, limiter.Allow())
}

func TestRateLimiter_Wait(t *testing.T) {
	limiter := NewRateLimiter(2) // Max 2 per minute

	// Allow first 2
	limiter.Allow()
	limiter.Allow()

	// Should need to wait
	waitTime := limiter.Wait()
	assert.Greater(t, waitTime, 0*time.Second)
	assert.LessOrEqual(t, waitTime, 1*time.Minute)
}

func TestNotificationPriority_Emoji(t *testing.T) {
	tests := []struct {
		priority NotificationPriority
		want     string
	}{
		{PriorityInfo, "ℹ️"},
		{PriorityWarning, "⚠️"},
		{PriorityCritical, "🚨"},
	}

	for _, tt := range tests {
		t.Run(string(tt.priority), func(t *testing.T) {
			got := tt.priority.Emoji()
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestIsRetryableError(t *testing.T) {
	tests := []struct {
		name      string
		err       error
		retryable bool
	}{
		{
			name:      "network timeout",
			err:       fmt.Errorf("network timeout"),
			retryable: true,
		},
		{
			name:      "connection refused",
			err:       fmt.Errorf("connection refused"),
			retryable: true,
		},
		{
			name:      "rate limit",
			err:       fmt.Errorf("429 Too Many Requests"),
			retryable: true,
		},
		{
			name:      "unauthorized",
			err:       fmt.Errorf("401 Unauthorized"),
			retryable: false,
		},
		{
			name:      "bad request",
			err:       fmt.Errorf("400 Bad Request: chat not found"),
			retryable: false,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := isRetryableError(tt.err)
			assert.Equal(t, tt.retryable, got)
		})
	}
}

func TestSimpleTemplate_Render(t *testing.T) {
	template := NewSimpleTemplate("Hello {{name}}, you have {{count}} messages")

	result := template.Render(map[string]interface{}{
		"name":  "Alice",
		"count": 5,
	})

	assert.Equal(t, "Hello Alice, you have 5 messages", result)
}

func TestRenderTemplate(t *testing.T) {
	template := NewSimpleTemplate("Test: {{message}}")

	msg := RenderTemplate(
		template,
		PriorityInfo,
		CategorySystem,
		map[string]interface{}{
			"message": "Hello World",
		},
	)

	assert.Equal(t, "Test: Hello World", msg.Text)
	assert.Equal(t, PriorityInfo, msg.Priority)
	assert.Equal(t, CategorySystem, msg.Category)
	assert.NotEmpty(t, msg.MessageID)
	assert.NotZero(t, msg.Timestamp)
}
```

### Critical Go Patterns

**🚨 TELEGRAM NOTIFICATION GOLDEN RULES:**

1. **ALWAYS handle Telegram failures gracefully** → Log ERROR but continue bot operation
2. **ALWAYS use rate limiting** → Max 5 messages/minute to avoid API bans
3. **ALWAYS retry transient errors** → Network timeouts, rate limits (3 retries max)
4. **NEVER retry permanent errors** → Invalid token, invalid chat_id (fail fast)
5. **ALWAYS use exponential backoff** → 1s, 2s, 4s for retries
6. **ALWAYS mask bot token in logs** → Show only first/last 4 characters
7. **ALWAYS use context timeouts** → 5s for normal sends, 10s for startup test
8. **NEVER block critical bot operations** → Notifications are best-effort

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Block bot on Telegram failure
notifier.SendNotification(ctx, msg)
if err != nil {
	return err // Bot stops if Telegram fails
}

// ❌ WRONG - No rate limiting
for i := 0; i < 100; i++ {
	notifier.SendNotification(ctx, msg) // API ban guaranteed
}

// ❌ WRONG - Log bot token in plaintext
log.Info().Str("token", botToken).Msg("connecting")

// ❌ WRONG - Retry forever
for {
	err := sendMessage()
	if err == nil { break }
	// Infinite loop on permanent error
}

// ❌ WRONG - No timeout
bot.Send(msg) // Can hang forever
```

**Correct Patterns:**

```go
// ✅ CORRECT - Graceful degradation
if err := notifier.SendNotification(ctx, msg); err != nil {
	log.Error().Err(err).Msg("notification failed, continuing")
	// Bot continues operation
}

// ✅ CORRECT - Rate limiting
if !rateLimiter.Allow() {
	queueMessage(msg) // Queue for later
	return nil
}

// ✅ CORRECT - Mask token in logs
log.Info().
	Str("token", fmt.Sprintf("%s...%s", token[:4], token[len(token)-4:])).
	Msg("connecting")

// ✅ CORRECT - Retry with backoff and max attempts
for attempt := 1; attempt <= maxAttempts; attempt++ {
	err := sendMessage()
	if err == nil { return nil }
	if !isRetryable(err) { return err }
	time.Sleep(backoff * time.Duration(attempt))
}

// ✅ CORRECT - Context timeout
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()
bot.Send(msg)
```

### References

**Story Source:**
- Epic 7, Story 7.1: `_bmad-output/planning-artifacts/epics.md` lines 1656-1677

**Functional Requirements:**
- **FR46:** Notifier User #0 via Telegram crash service
- **FR47:** Notifier User #0 via Telegram SAFE MODE activé
- **FR48:** Notifier User #0 via Telegram incident critique
- **FR49:** Limiter notifications critiques uniquement (pas spam)

**Non-Functional Requirements:**
- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux

**UX Requirements:**
- **UX-10:** Notifications intelligentes (critiques + trades symboliques)

**Architecture Requirements:**
- **ARCH-17:** Concurrency (Goroutines, Channels, Context)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-19:** Code Organization (Dependency Injection, Error wrapping)

**Dependencies:**
- Story 2.1: Daemon service architecture (bot lifecycle hooks)
- Story 2.6: SAFE MODE implementation (safe mode notifications)
- Story 5.4: Loss detection & auto-pause (incident notifications)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (graceful degradation, retry logic)
- Concurrency (goroutines for queue processing)
- Logging (zerolog structured logs, secret masking)

**External Documentation:**
- [go-telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Telegram Rate Limits](https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/notifications/telegram.go (Telegram notifier implementation)
- internal/notifications/telegram_test.go (notifier tests)
- internal/notifications/templates.go (notification templates)
- internal/notifications/templates_test.go (template tests)
- cmd/botctl/telegram_setup.go (chat ID discovery command)
- cmd/botctl/notify_test.go (notification testing command)
- internal/bot/bot.go (integration with bot lifecycle)
- tests/integration/telegram_notifications_test.go (integration tests)
