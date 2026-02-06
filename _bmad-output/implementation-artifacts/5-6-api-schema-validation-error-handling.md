# Story 5.6: API Schema Validation & Error Handling

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want API responses validated for correctness,
So that corrupted data doesn't cause incorrect trades.

## Acceptance Criteria

**Given** the bot receives an API response
**When** the response is parsed
**Then** critical fields are validated:
- price: must be positive number
- balance: must be positive number
- order_status: must be valid enum

**Given** a required field is missing
**When** validation runs
**Then** the trade is aborted
**And** logged: "API validation failed: missing field 'price'"

**Given** API errors exceed 20% over 10 minutes
**When** the threshold is reached
**Then** the bot enters SAFE MODE automatically

**And** Retry logic: max 2 retries with exponential backoff (1s, 3s)

## Tasks / Subtasks

- [ ] Design API response schema validation framework (AC: #1)
  - [ ] Create `internal/validation/schema_validator.go`
  - [ ] Define ValidationRule interface
  - [ ] Implement field presence validators (required fields)
  - [ ] Implement type validators (string, number, boolean)
  - [ ] Implement range validators (positive numbers, min/max)
  - [ ] Implement enum validators (allowed values)
  - [ ] Create composite validation (multiple rules per field)
  - [ ] Document validation rule patterns

- [ ] Define exchange API schemas (AC: #1)
  - [ ] Create `internal/exchanges/schemas/ascendex_schemas.go`
  - [ ] Define PriceResponse schema (AscendEX)
  - [ ] Define BalanceResponse schema (AscendEX)
  - [ ] Define OrderResponse schema (AscendEX)
  - [ ] Create `internal/exchanges/schemas/mtpelerin_schemas.go`
  - [ ] Define PriceResponse schema (Mt Pelerin)
  - [ ] Define BalanceResponse schema (Mt Pelerin)
  - [ ] Define OrderResponse schema (Mt Pelerin)
  - [ ] Document expected field types and constraints
  - [ ] Add schema versioning support

- [ ] Implement price response validation (AC: #1)
  - [ ] Validate price field exists
  - [ ] Validate price is numeric type
  - [ ] Validate price is positive (>0)
  - [ ] Validate timestamp field exists
  - [ ] Validate timestamp format (ISO 8601)
  - [ ] Validate symbol field matches expected
  - [ ] Validate optional fields (volume, bid/ask)
  - [ ] Return detailed error on validation failure

- [ ] Implement balance response validation (AC: #1)
  - [ ] Validate balance field exists
  - [ ] Validate balance is numeric type
  - [ ] Validate balance is non-negative (≥0)
  - [ ] Validate currency field exists
  - [ ] Validate currency matches expected (USDT, xDai)
  - [ ] Validate available vs locked balances
  - [ ] Handle missing optional fields gracefully
  - [ ] Return detailed error on validation failure

- [ ] Implement order response validation (AC: #1)
  - [ ] Validate order_id field exists
  - [ ] Validate order_status field exists
  - [ ] Validate order_status is valid enum
  - [ ] Valid statuses: "pending", "filled", "cancelled", "rejected"
  - [ ] Validate filled_amount is numeric and non-negative
  - [ ] Validate fee_amount is numeric and non-negative
  - [ ] Validate timestamp fields
  - [ ] Return detailed error on validation failure

- [ ] Implement missing field detection (AC: #2)
  - [ ] Create MissingFieldError type
  - [ ] Check required fields presence before parsing
  - [ ] Generate descriptive error messages
  - [ ] Include field path in error (e.g., "data.price")
  - [ ] Log missing field errors with context
  - [ ] Abort trade execution on missing required fields
  - [ ] Track missing field incidents for monitoring

- [ ] Implement API error tracking (AC: #3)
  - [ ] Create `internal/monitoring/api_error_tracker.go`
  - [ ] Track API call success/failure rates per endpoint
  - [ ] Implement sliding window (10 minutes)
  - [ ] Calculate error rate percentage
  - [ ] Expose error metrics for monitoring
  - [ ] Log error rate changes
  - [ ] Trigger alerts on threshold breach

- [ ] Implement SAFE MODE activation on error threshold (AC: #3)
  - [ ] Monitor API error rate continuously
  - [ ] Detect when error rate exceeds 20%
  - [ ] Calculate error rate over 10-minute window
  - [ ] Trigger SAFE MODE activation
  - [ ] Log SAFE MODE trigger reason
  - [ ] Send Telegram notification
  - [ ] Create incident record
  - [ ] Disable trading immediately

- [ ] Implement retry logic with exponential backoff (AC: #4)
  - [ ] Create `internal/api/retry_handler.go`
  - [ ] Implement RetryableHTTPClient wrapper
  - [ ] Max retry attempts: 2
  - [ ] Backoff strategy: 1s, 3s (exponential)
  - [ ] Retry only on transient errors (5xx, timeout)
  - [ ] Do NOT retry on client errors (4xx)
  - [ ] Log retry attempts with context
  - [ ] Track retry metrics

- [ ] Implement validation error logging (AC: #2)
  - [ ] Log all validation failures with ERROR level
  - [ ] Include full error context (endpoint, response, expected)
  - [ ] Log raw response body (truncated to 500 chars)
  - [ ] Log validation rule that failed
  - [ ] Include timestamp and request ID
  - [ ] Mask sensitive data in logs
  - [ ] Create structured log format

- [ ] Create validation error types
  - [ ] Define ValidationError interface
  - [ ] Implement MissingFieldError
  - [ ] Implement InvalidTypeError
  - [ ] Implement OutOfRangeError
  - [ ] Implement InvalidEnumError
  - [ ] Implement CompositeValidationError
  - [ ] Support error wrapping with context
  - [ ] Provide user-friendly error messages

- [ ] Implement AscendEX API client validation
  - [ ] Integrate schema validation in GetPrice()
  - [ ] Integrate schema validation in GetBalance()
  - [ ] Integrate schema validation in PlaceOrder()
  - [ ] Integrate schema validation in GetOrderStatus()
  - [ ] Validate all responses before parsing
  - [ ] Abort on validation failure
  - [ ] Log validation errors with context
  - [ ] Return structured errors to caller

- [ ] Implement Mt Pelerin API client validation
  - [ ] Integrate schema validation in GetPrice()
  - [ ] Integrate schema validation in GetBalance()
  - [ ] Integrate schema validation in PlaceOrder()
  - [ ] Integrate schema validation in GetOrderStatus()
  - [ ] Validate all responses before parsing
  - [ ] Abort on validation failure
  - [ ] Log validation errors with context
  - [ ] Return structured errors to caller

- [ ] Create comprehensive unit tests for validators
  - [ ] Test field presence validation
  - [ ] Test type validation (string, number, bool)
  - [ ] Test range validation (positive, min/max)
  - [ ] Test enum validation (valid/invalid values)
  - [ ] Test missing field detection
  - [ ] Test invalid type detection
  - [ ] Test composite validation (multiple rules)
  - [ ] Test error message generation
  - [ ] Test edge cases (null, empty, zero)

- [ ] Create unit tests for API schemas
  - [ ] Test AscendEX PriceResponse validation
  - [ ] Test AscendEX BalanceResponse validation
  - [ ] Test AscendEX OrderResponse validation
  - [ ] Test Mt Pelerin PriceResponse validation
  - [ ] Test Mt Pelerin BalanceResponse validation
  - [ ] Test Mt Pelerin OrderResponse validation
  - [ ] Test malformed responses
  - [ ] Test partial responses (missing optional fields)

- [ ] Create unit tests for error tracking
  - [ ] Test error rate calculation
  - [ ] Test sliding window logic
  - [ ] Test threshold detection (20%)
  - [ ] Test SAFE MODE trigger
  - [ ] Test error reset after recovery
  - [ ] Test concurrent error tracking
  - [ ] Test metrics export

- [ ] Create unit tests for retry logic
  - [ ] Test retry on transient errors (503, timeout)
  - [ ] Test no retry on client errors (400, 401)
  - [ ] Test exponential backoff timing (1s, 3s)
  - [ ] Test max retry limit (2 attempts)
  - [ ] Test success after retry
  - [ ] Test final failure after max retries
  - [ ] Test retry metrics tracking

- [ ] Create integration tests with mocked APIs
  - [ ] Test full validation flow (API call → validate → parse)
  - [ ] Test validation failure → abort trade
  - [ ] Test missing field → error logging
  - [ ] Test error threshold → SAFE MODE
  - [ ] Test retry on transient failure
  - [ ] Test successful retry recovery
  - [ ] Test end-to-end error handling

- [ ] Create integration tests with real API responses
  - [ ] Capture real AscendEX responses (anonymized)
  - [ ] Capture real Mt Pelerin responses (anonymized)
  - [ ] Test validation against real response schemas
  - [ ] Test edge cases from production data
  - [ ] Test schema evolution (old vs new formats)
  - [ ] Document real-world validation issues
  - [ ] Create regression test suite

- [ ] Implement validation metrics
  - [ ] Track validation success rate
  - [ ] Track validation failure rate by field
  - [ ] Track validation failure rate by exchange
  - [ ] Track retry attempts per endpoint
  - [ ] Track SAFE MODE activations due to validation
  - [ ] Expose metrics via dashboard
  - [ ] Create monitoring alerts

- [ ] Update documentation
  - [ ] Document validation framework architecture
  - [ ] Document schema definition patterns
  - [ ] Document error handling flow
  - [ ] Document retry logic behavior
  - [ ] Document SAFE MODE trigger conditions
  - [ ] Provide examples of adding new schemas
  - [ ] Create troubleshooting guide for validation errors

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements API schema validation and error handling:
- **NFR-INT-2:** Safe mode si échecs API >20%
- **NFR-INT-3:** Validation schemas API responses (éviter données corrompues)
- **NFR-PERF-4:** API timeout 5s max, pause si latence moyenne >3s
- **FR13:** Détection pertes inexpliquées + pause auto
- **FR32:** SAFE MODE auto après N crashes
- **FR36:** Principe "Pause > Action"

See: `_bmad-output/planning-artifacts/epics.md` lines 1449-1476 for Epic 5 Story 5.6 details.

### Validation Framework Architecture

**Schema Validator Pattern:**

```go
// internal/validation/schema_validator.go
package validation

import (
	"fmt"
	"reflect"
)

// ValidationRule defines a validation rule for a single field.
type ValidationRule interface {
	// Validate checks if the value satisfies the rule.
	Validate(value interface{}) error

	// Name returns the rule name for error messages.
	Name() string
}

// SchemaValidator validates entire API response schemas.
type SchemaValidator struct {
	rules map[string][]ValidationRule // field name → validation rules
}

// NewSchemaValidator creates a new schema validator.
func NewSchemaValidator() *SchemaValidator {
	return &SchemaValidator{
		rules: make(map[string][]ValidationRule),
	}
}

// AddRule adds a validation rule for a field.
func (sv *SchemaValidator) AddRule(fieldName string, rule ValidationRule) {
	sv.rules[fieldName] = append(sv.rules[fieldName], rule)
}

// Validate validates a struct against the defined schema.
func (sv *SchemaValidator) Validate(data interface{}) error {
	v := reflect.ValueOf(data)

	// Handle pointer to struct
	if v.Kind() == reflect.Ptr {
		v = v.Elem()
	}

	if v.Kind() != reflect.Struct {
		return fmt.Errorf("validation target must be a struct, got %s", v.Kind())
	}

	// Validate each field
	for fieldName, rules := range sv.rules {
		// Get field value
		field := v.FieldByName(fieldName)
		if !field.IsValid() {
			return &MissingFieldError{
				FieldName: fieldName,
			}
		}

		// Apply all rules to field
		for _, rule := range rules {
			if err := rule.Validate(field.Interface()); err != nil {
				return &FieldValidationError{
					FieldName: fieldName,
					RuleName:  rule.Name(),
					Err:       err,
				}
			}
		}
	}

	return nil
}
```

### Validation Rules Implementation

**Common Validation Rules:**

```go
// internal/validation/rules.go
package validation

import (
	"fmt"
	"reflect"
	"time"
)

// RequiredRule ensures field is not zero value.
type RequiredRule struct{}

func (r *RequiredRule) Name() string { return "required" }

func (r *RequiredRule) Validate(value interface{}) error {
	v := reflect.ValueOf(value)

	// Check if zero value
	if !v.IsValid() || v.IsZero() {
		return fmt.Errorf("field is required but missing or zero")
	}

	return nil
}

// PositiveNumberRule ensures numeric field is > 0.
type PositiveNumberRule struct{}

func (r *PositiveNumberRule) Name() string { return "positive_number" }

func (r *PositiveNumberRule) Validate(value interface{}) error {
	v := reflect.ValueOf(value)

	switch v.Kind() {
	case reflect.Float32, reflect.Float64:
		if v.Float() <= 0 {
			return fmt.Errorf("number must be positive, got %.6f", v.Float())
		}
	case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
		if v.Int() <= 0 {
			return fmt.Errorf("number must be positive, got %d", v.Int())
		}
	case reflect.Uint, reflect.Uint8, reflect.Uint16, reflect.Uint32, reflect.Uint64:
		if v.Uint() == 0 {
			return fmt.Errorf("number must be positive, got 0")
		}
	default:
		return fmt.Errorf("expected numeric type, got %s", v.Kind())
	}

	return nil
}

// NonNegativeNumberRule ensures numeric field is ≥ 0.
type NonNegativeNumberRule struct{}

func (r *NonNegativeNumberRule) Name() string { return "non_negative_number" }

func (r *NonNegativeNumberRule) Validate(value interface{}) error {
	v := reflect.ValueOf(value)

	switch v.Kind() {
	case reflect.Float32, reflect.Float64:
		if v.Float() < 0 {
			return fmt.Errorf("number must be non-negative, got %.6f", v.Float())
		}
	case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
		if v.Int() < 0 {
			return fmt.Errorf("number must be non-negative, got %d", v.Int())
		}
	case reflect.Uint, reflect.Uint8, reflect.Uint16, reflect.Uint32, reflect.Uint64:
		// Unsigned types are always non-negative
		return nil
	default:
		return fmt.Errorf("expected numeric type, got %s", v.Kind())
	}

	return nil
}

// EnumRule ensures string field is one of allowed values.
type EnumRule struct {
	AllowedValues []string
}

func (r *EnumRule) Name() string { return "enum" }

func (r *EnumRule) Validate(value interface{}) error {
	str, ok := value.(string)
	if !ok {
		return fmt.Errorf("expected string for enum, got %T", value)
	}

	for _, allowed := range r.AllowedValues {
		if str == allowed {
			return nil
		}
	}

	return fmt.Errorf("invalid enum value %q, allowed: %v", str, r.AllowedValues)
}

// TimestampRule ensures timestamp field is valid ISO 8601.
type TimestampRule struct{}

func (r *TimestampRule) Name() string { return "timestamp" }

func (r *TimestampRule) Validate(value interface{}) error {
	var t time.Time

	switch v := value.(type) {
	case string:
		// Parse ISO 8601 timestamp
		var err error
		t, err = time.Parse(time.RFC3339, v)
		if err != nil {
			return fmt.Errorf("invalid timestamp format (expected ISO 8601): %w", err)
		}
	case time.Time:
		t = v
	default:
		return fmt.Errorf("expected string or time.Time for timestamp, got %T", value)
	}

	// Check if timestamp is reasonable (not zero, not too far in future)
	if t.IsZero() {
		return fmt.Errorf("timestamp is zero")
	}

	if t.After(time.Now().Add(24 * time.Hour)) {
		return fmt.Errorf("timestamp is too far in the future: %s", t.Format(time.RFC3339))
	}

	return nil
}

// StringMatchRule ensures string field matches expected value.
type StringMatchRule struct {
	ExpectedValue string
}

func (r *StringMatchRule) Name() string { return "string_match" }

func (r *StringMatchRule) Validate(value interface{}) error {
	str, ok := value.(string)
	if !ok {
		return fmt.Errorf("expected string, got %T", value)
	}

	if str != r.ExpectedValue {
		return fmt.Errorf("expected %q, got %q", r.ExpectedValue, str)
	}

	return nil
}
```

### Validation Error Types

**Structured Validation Errors:**

```go
// internal/validation/errors.go
package validation

import (
	"fmt"
)

// MissingFieldError indicates a required field is missing.
type MissingFieldError struct {
	FieldName string
}

func (e *MissingFieldError) Error() string {
	return fmt.Sprintf("API validation failed: missing field %q", e.FieldName)
}

// FieldValidationError indicates field validation failed.
type FieldValidationError struct {
	FieldName string
	RuleName  string
	Err       error
}

func (e *FieldValidationError) Error() string {
	return fmt.Sprintf("API validation failed: field %q failed rule %q: %v",
		e.FieldName, e.RuleName, e.Err)
}

func (e *FieldValidationError) Unwrap() error {
	return e.Err
}

// InvalidTypeError indicates field has wrong type.
type InvalidTypeError struct {
	FieldName    string
	ExpectedType string
	ActualType   string
}

func (e *InvalidTypeError) Error() string {
	return fmt.Sprintf("API validation failed: field %q has type %s, expected %s",
		e.FieldName, e.ActualType, e.ExpectedType)
}

// OutOfRangeError indicates numeric field out of valid range.
type OutOfRangeError struct {
	FieldName string
	Value     float64
	Min       *float64
	Max       *float64
}

func (e *OutOfRangeError) Error() string {
	var msg string
	if e.Min != nil && e.Max != nil {
		msg = fmt.Sprintf("value %.6f out of range [%.6f, %.6f]", e.Value, *e.Min, *e.Max)
	} else if e.Min != nil {
		msg = fmt.Sprintf("value %.6f below minimum %.6f", e.Value, *e.Min)
	} else if e.Max != nil {
		msg = fmt.Sprintf("value %.6f above maximum %.6f", e.Value, *e.Max)
	} else {
		msg = fmt.Sprintf("value %.6f out of valid range", e.Value)
	}

	return fmt.Sprintf("API validation failed: field %q: %s", e.FieldName, msg)
}

// InvalidEnumError indicates field has invalid enum value.
type InvalidEnumError struct {
	FieldName     string
	Value         string
	AllowedValues []string
}

func (e *InvalidEnumError) Error() string {
	return fmt.Sprintf("API validation failed: field %q has invalid value %q, allowed: %v",
		e.FieldName, e.Value, e.AllowedValues)
}
```

### Exchange API Schemas

**AscendEX Schemas:**

```go
// internal/exchanges/schemas/ascendex_schemas.go
package schemas

import (
	"github.com/marcel/bot_Abritage/internal/validation"
)

// AscendEXPriceResponse represents price data from AscendEX.
type AscendEXPriceResponse struct {
	Symbol    string  `json:"symbol"`
	Price     float64 `json:"price"`
	Timestamp string  `json:"timestamp"`
	Volume    float64 `json:"volume,omitempty"`
}

// NewAscendEXPriceValidator creates validator for AscendEX price responses.
func NewAscendEXPriceValidator(expectedSymbol string) *validation.SchemaValidator {
	v := validation.NewSchemaValidator()

	// Symbol validation
	v.AddRule("Symbol", &validation.RequiredRule{})
	v.AddRule("Symbol", &validation.StringMatchRule{ExpectedValue: expectedSymbol})

	// Price validation
	v.AddRule("Price", &validation.RequiredRule{})
	v.AddRule("Price", &validation.PositiveNumberRule{})

	// Timestamp validation
	v.AddRule("Timestamp", &validation.RequiredRule{})
	v.AddRule("Timestamp", &validation.TimestampRule{})

	// Volume is optional but must be non-negative if present
	v.AddRule("Volume", &validation.NonNegativeNumberRule{})

	return v
}

// AscendEXBalanceResponse represents balance data from AscendEX.
type AscendEXBalanceResponse struct {
	Currency  string  `json:"currency"`
	Available float64 `json:"available"`
	Locked    float64 `json:"locked"`
	Total     float64 `json:"total"`
}

// NewAscendEXBalanceValidator creates validator for AscendEX balance responses.
func NewAscendEXBalanceValidator(expectedCurrency string) *validation.SchemaValidator {
	v := validation.NewSchemaValidator()

	// Currency validation
	v.AddRule("Currency", &validation.RequiredRule{})
	v.AddRule("Currency", &validation.StringMatchRule{ExpectedValue: expectedCurrency})

	// Balance validation (all fields required and non-negative)
	v.AddRule("Available", &validation.RequiredRule{})
	v.AddRule("Available", &validation.NonNegativeNumberRule{})

	v.AddRule("Locked", &validation.RequiredRule{})
	v.AddRule("Locked", &validation.NonNegativeNumberRule{})

	v.AddRule("Total", &validation.RequiredRule{})
	v.AddRule("Total", &validation.NonNegativeNumberRule{})

	return v
}

// AscendEXOrderResponse represents order data from AscendEX.
type AscendEXOrderResponse struct {
	OrderID      string  `json:"order_id"`
	Symbol       string  `json:"symbol"`
	Status       string  `json:"status"`
	Side         string  `json:"side"`
	Type         string  `json:"type"`
	FilledAmount float64 `json:"filled_amount"`
	FeeAmount    float64 `json:"fee_amount"`
	Timestamp    string  `json:"timestamp"`
}

// NewAscendEXOrderValidator creates validator for AscendEX order responses.
func NewAscendEXOrderValidator() *validation.SchemaValidator {
	v := validation.NewSchemaValidator()

	// Order ID validation
	v.AddRule("OrderID", &validation.RequiredRule{})

	// Symbol validation
	v.AddRule("Symbol", &validation.RequiredRule{})

	// Status validation (enum)
	v.AddRule("Status", &validation.RequiredRule{})
	v.AddRule("Status", &validation.EnumRule{
		AllowedValues: []string{"pending", "filled", "partially_filled", "cancelled", "rejected"},
	})

	// Side validation (enum)
	v.AddRule("Side", &validation.RequiredRule{})
	v.AddRule("Side", &validation.EnumRule{
		AllowedValues: []string{"buy", "sell"},
	})

	// Type validation (enum)
	v.AddRule("Type", &validation.RequiredRule{})
	v.AddRule("Type", &validation.EnumRule{
		AllowedValues: []string{"market", "limit"},
	})

	// Filled amount validation (non-negative)
	v.AddRule("FilledAmount", &validation.RequiredRule{})
	v.AddRule("FilledAmount", &validation.NonNegativeNumberRule{})

	// Fee amount validation (non-negative)
	v.AddRule("FeeAmount", &validation.RequiredRule{})
	v.AddRule("FeeAmount", &validation.NonNegativeNumberRule{})

	// Timestamp validation
	v.AddRule("Timestamp", &validation.RequiredRule{})
	v.AddRule("Timestamp", &validation.TimestampRule{})

	return v
}
```

**Mt Pelerin Schemas:**

```go
// internal/exchanges/schemas/mtpelerin_schemas.go
package schemas

import (
	"github.com/marcel/bot_Abritage/internal/validation"
)

// MtPelerinPriceResponse represents price data from Mt Pelerin.
type MtPelerinPriceResponse struct {
	Pair      string  `json:"pair"`
	BidPrice  float64 `json:"bid_price"`
	AskPrice  float64 `json:"ask_price"`
	Timestamp string  `json:"timestamp"`
}

// NewMtPelerinPriceValidator creates validator for Mt Pelerin price responses.
func NewMtPelerinPriceValidator(expectedPair string) *validation.SchemaValidator {
	v := validation.NewSchemaValidator()

	// Pair validation
	v.AddRule("Pair", &validation.RequiredRule{})
	v.AddRule("Pair", &validation.StringMatchRule{ExpectedValue: expectedPair})

	// Bid price validation
	v.AddRule("BidPrice", &validation.RequiredRule{})
	v.AddRule("BidPrice", &validation.PositiveNumberRule{})

	// Ask price validation
	v.AddRule("AskPrice", &validation.RequiredRule{})
	v.AddRule("AskPrice", &validation.PositiveNumberRule{})

	// Timestamp validation
	v.AddRule("Timestamp", &validation.RequiredRule{})
	v.AddRule("Timestamp", &validation.TimestampRule{})

	return v
}

// MtPelerinBalanceResponse represents balance data from Mt Pelerin.
type MtPelerinBalanceResponse struct {
	Asset     string  `json:"asset"`
	Balance   float64 `json:"balance"`
	Reserved  float64 `json:"reserved"`
	Available float64 `json:"available"`
}

// NewMtPelerinBalanceValidator creates validator for Mt Pelerin balance responses.
func NewMtPelerinBalanceValidator(expectedAsset string) *validation.SchemaValidator {
	v := validation.NewSchemaValidator()

	// Asset validation
	v.AddRule("Asset", &validation.RequiredRule{})
	v.AddRule("Asset", &validation.StringMatchRule{ExpectedValue: expectedAsset})

	// Balance validation (all fields required and non-negative)
	v.AddRule("Balance", &validation.RequiredRule{})
	v.AddRule("Balance", &validation.NonNegativeNumberRule{})

	v.AddRule("Reserved", &validation.RequiredRule{})
	v.AddRule("Reserved", &validation.NonNegativeNumberRule{})

	v.AddRule("Available", &validation.RequiredRule{})
	v.AddRule("Available", &validation.NonNegativeNumberRule{})

	return v
}

// MtPelerinOrderResponse represents order data from Mt Pelerin.
type MtPelerinOrderResponse struct {
	ID            string  `json:"id"`
	Status        string  `json:"status"`
	ExecutedQty   float64 `json:"executed_qty"`
	Fee           float64 `json:"fee"`
	TransactionID string  `json:"transaction_id"`
	CreatedAt     string  `json:"created_at"`
}

// NewMtPelerinOrderValidator creates validator for Mt Pelerin order responses.
func NewMtPelerinOrderValidator() *validation.SchemaValidator {
	v := validation.NewSchemaValidator()

	// Order ID validation
	v.AddRule("ID", &validation.RequiredRule{})

	// Status validation (enum)
	v.AddRule("Status", &validation.RequiredRule{})
	v.AddRule("Status", &validation.EnumRule{
		AllowedValues: []string{"pending", "completed", "failed", "cancelled"},
	})

	// Executed quantity validation (non-negative)
	v.AddRule("ExecutedQty", &validation.RequiredRule{})
	v.AddRule("ExecutedQty", &validation.NonNegativeNumberRule{})

	// Fee validation (non-negative)
	v.AddRule("Fee", &validation.RequiredRule{})
	v.AddRule("Fee", &validation.NonNegativeNumberRule{})

	// Transaction ID validation
	v.AddRule("TransactionID", &validation.RequiredRule{})

	// Created at timestamp validation
	v.AddRule("CreatedAt", &validation.RequiredRule{})
	v.AddRule("CreatedAt", &validation.TimestampRule{})

	return v
}
```

### API Error Tracking

**Error Rate Monitoring:**

```go
// internal/monitoring/api_error_tracker.go
package monitoring

import (
	"context"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
)

// APIErrorTracker tracks API call success/failure rates.
type APIErrorTracker struct {
	mu sync.RWMutex

	// Sliding window of API call results (10 minutes)
	window     []APICallResult
	windowSize time.Duration

	// Error threshold for SAFE MODE (20%)
	errorThreshold float64

	// Callback when threshold exceeded
	onThresholdExceeded func(errorRate float64)
}

// APICallResult represents the result of a single API call.
type APICallResult struct {
	Timestamp time.Time
	Endpoint  string
	Success   bool
	ErrorType string // e.g., "timeout", "validation_failed", "5xx_error"
}

// NewAPIErrorTracker creates a new API error tracker.
func NewAPIErrorTracker(onThresholdExceeded func(errorRate float64)) *APIErrorTracker {
	return &APIErrorTracker{
		window:              make([]APICallResult, 0, 1000),
		windowSize:          10 * time.Minute,
		errorThreshold:      0.20, // 20%
		onThresholdExceeded: onThresholdExceeded,
	}
}

// RecordAPICall records the result of an API call.
func (t *APIErrorTracker) RecordAPICall(endpoint string, success bool, errorType string) {
	t.mu.Lock()
	defer t.mu.Unlock()

	result := APICallResult{
		Timestamp: time.Now(),
		Endpoint:  endpoint,
		Success:   success,
		ErrorType: errorType,
	}

	// Add to window
	t.window = append(t.window, result)

	// Clean up old results (outside 10-minute window)
	t.cleanupOldResults()

	// Check error rate
	errorRate := t.calculateErrorRate()

	log.Debug().
		Str("endpoint", endpoint).
		Bool("success", success).
		Str("error_type", errorType).
		Float64("error_rate", errorRate).
		Int("window_size", len(t.window)).
		Msg("API call recorded")

	// Trigger threshold check
	if errorRate >= t.errorThreshold {
		log.Error().
			Float64("error_rate", errorRate).
			Float64("threshold", t.errorThreshold).
			Msg("API error rate threshold exceeded")

		if t.onThresholdExceeded != nil {
			t.onThresholdExceeded(errorRate)
		}
	}
}

// cleanupOldResults removes results outside the sliding window.
func (t *APIErrorTracker) cleanupOldResults() {
	cutoff := time.Now().Add(-t.windowSize)

	// Find first result within window
	firstValid := 0
	for i, result := range t.window {
		if result.Timestamp.After(cutoff) {
			firstValid = i
			break
		}
	}

	// Remove old results
	if firstValid > 0 {
		t.window = t.window[firstValid:]
	}
}

// calculateErrorRate calculates current error rate (0.0 to 1.0).
func (t *APIErrorTracker) calculateErrorRate() float64 {
	if len(t.window) == 0 {
		return 0.0
	}

	errorCount := 0
	for _, result := range t.window {
		if !result.Success {
			errorCount++
		}
	}

	return float64(errorCount) / float64(len(t.window))
}

// GetErrorRate returns the current error rate (thread-safe).
func (t *APIErrorTracker) GetErrorRate() float64 {
	t.mu.RLock()
	defer t.mu.RUnlock()

	return t.calculateErrorRate()
}

// GetMetrics returns detailed error tracking metrics.
func (t *APIErrorTracker) GetMetrics() APIErrorMetrics {
	t.mu.RLock()
	defer t.mu.RUnlock()

	metrics := APIErrorMetrics{
		TotalCalls:  len(t.window),
		ErrorRate:   t.calculateErrorRate(),
		WindowSize:  t.windowSize,
		ErrorsByType: make(map[string]int),
		ErrorsByEndpoint: make(map[string]int),
	}

	// Count errors by type and endpoint
	successCount := 0
	for _, result := range t.window {
		if result.Success {
			successCount++
		} else {
			metrics.ErrorsByType[result.ErrorType]++
			metrics.ErrorsByEndpoint[result.Endpoint]++
		}
	}

	metrics.SuccessCount = successCount
	metrics.ErrorCount = len(t.window) - successCount

	return metrics
}

// APIErrorMetrics contains detailed error tracking statistics.
type APIErrorMetrics struct {
	TotalCalls       int                `json:"total_calls"`
	SuccessCount     int                `json:"success_count"`
	ErrorCount       int                `json:"error_count"`
	ErrorRate        float64            `json:"error_rate"`
	WindowSize       time.Duration      `json:"window_size"`
	ErrorsByType     map[string]int     `json:"errors_by_type"`
	ErrorsByEndpoint map[string]int     `json:"errors_by_endpoint"`
}
```

### Retry Handler with Exponential Backoff

**HTTP Client with Retry Logic:**

```go
// internal/api/retry_handler.go
package api

import (
	"context"
	"fmt"
	"net/http"
	"time"

	"github.com/rs/zerolog/log"
)

// RetryableHTTPClient wraps http.Client with retry logic.
type RetryableHTTPClient struct {
	client      *http.Client
	maxRetries  int
	backoffBase time.Duration // First retry delay (1s)
}

// NewRetryableHTTPClient creates a new retryable HTTP client.
func NewRetryableHTTPClient(timeout time.Duration) *RetryableHTTPClient {
	return &RetryableHTTPClient{
		client: &http.Client{
			Timeout: timeout,
		},
		maxRetries:  2,            // Max 2 retries (3 total attempts)
		backoffBase: 1 * time.Second, // Exponential: 1s, 3s
	}
}

// Do executes HTTP request with retry logic.
func (rc *RetryableHTTPClient) Do(req *http.Request) (*http.Response, error) {
	var resp *http.Response
	var err error

	attempt := 0
	maxAttempts := rc.maxRetries + 1 // Total attempts = retries + 1

	for attempt < maxAttempts {
		// Execute request
		resp, err = rc.client.Do(req)

		// Success - return immediately
		if err == nil && !isRetryableStatusCode(resp.StatusCode) {
			return resp, nil
		}

		// Log attempt
		log.Warn().
			Err(err).
			Int("attempt", attempt+1).
			Int("max_attempts", maxAttempts).
			Str("url", req.URL.String()).
			Msg("API request failed, will retry")

		// Last attempt - return error
		if attempt == rc.maxRetries {
			if err != nil {
				return nil, fmt.Errorf("API request failed after %d attempts: %w", maxAttempts, err)
			}
			return resp, fmt.Errorf("API request failed with status %d after %d attempts", resp.StatusCode, maxAttempts)
		}

		// Calculate backoff delay (exponential: 1s, 3s)
		backoff := rc.calculateBackoff(attempt)

		log.Info().
			Dur("backoff", backoff).
			Int("attempt", attempt+1).
			Msg("waiting before retry")

		// Wait before retry
		select {
		case <-time.After(backoff):
			// Continue to next attempt
		case <-req.Context().Done():
			// Context cancelled
			return nil, req.Context().Err()
		}

		attempt++
	}

	// Should not reach here
	return nil, fmt.Errorf("retry logic error: exceeded max attempts")
}

// calculateBackoff calculates exponential backoff delay.
// Attempt 0: 1s
// Attempt 1: 3s (1s * 3^1)
func (rc *RetryableHTTPClient) calculateBackoff(attempt int) time.Duration {
	if attempt == 0 {
		return rc.backoffBase
	}

	// Exponential backoff: base * 3^attempt
	multiplier := 1
	for i := 0; i < attempt; i++ {
		multiplier *= 3
	}

	return rc.backoffBase * time.Duration(multiplier)
}

// isRetryableStatusCode returns true if HTTP status code is retryable.
func isRetryableStatusCode(statusCode int) bool {
	// Retry on server errors (5xx) and specific client errors
	switch statusCode {
	case http.StatusInternalServerError,      // 500
		http.StatusBadGateway,                 // 502
		http.StatusServiceUnavailable,         // 503
		http.StatusGatewayTimeout,             // 504
		http.StatusRequestTimeout:             // 408
		return true
	default:
		return false
	}
}

// isRetryableError returns true if error is retryable.
func isRetryableError(err error) bool {
	// Retry on timeout and temporary network errors
	if err == nil {
		return false
	}

	// Check for timeout
	if err == context.DeadlineExceeded {
		return true
	}

	// Check error message for common retryable patterns
	errMsg := err.Error()
	retryablePatterns := []string{
		"timeout",
		"temporary failure",
		"connection reset",
		"connection refused",
		"no such host",
	}

	for _, pattern := range retryablePatterns {
		if contains(errMsg, pattern) {
			return true
		}
	}

	return false
}

// contains checks if string contains substring (case-insensitive).
func contains(s, substr string) bool {
	return len(s) >= len(substr) &&
		(s == substr || len(s) > len(substr) &&
		(s[:len(substr)] == substr || s[len(s)-len(substr):] == substr ||
		len(s) > len(substr) && s[1:len(substr)+1] == substr))
}
```

### Integration with Exchange Clients

**AscendEX Client with Validation:**

```go
// internal/exchanges/ascendex/client.go
package ascendex

import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/exchanges/schemas"
	"github.com/marcel/bot_Abritage/internal/monitoring"
	"github.com/rs/zerolog/log"
)

// Client is an AscendEX API client with validation.
type Client struct {
	httpClient   *api.RetryableHTTPClient
	baseURL      string
	apiKey       string
	apiSecret    string
	errorTracker *monitoring.APIErrorTracker
}

// NewClient creates a new AscendEX client.
func NewClient(apiKey, apiSecret string, errorTracker *monitoring.APIErrorTracker) *Client {
	return &Client{
		httpClient:   api.NewRetryableHTTPClient(5 * time.Second),
		baseURL:      "https://api.ascendex.com",
		apiKey:       apiKey,
		apiSecret:    apiSecret,
		errorTracker: errorTracker,
	}
}

// GetPrice fetches current price for a trading pair with validation.
func (c *Client) GetPrice(ctx context.Context, symbol string) (*schemas.AscendEXPriceResponse, error) {
	endpoint := "/api/v1/ticker"

	// Create request
	req, err := http.NewRequestWithContext(ctx, "GET", c.baseURL+endpoint, nil)
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Add query parameters
	q := req.URL.Query()
	q.Add("symbol", symbol)
	req.URL.RawQuery = q.Encode()

	// Execute request with retry
	resp, err := c.httpClient.Do(req)
	if err != nil {
		// Record failure
		c.errorTracker.RecordAPICall(endpoint, false, "request_error")
		return nil, fmt.Errorf("executing request: %w", err)
	}
	defer resp.Body.Close()

	// Check HTTP status
	if resp.StatusCode != http.StatusOK {
		c.errorTracker.RecordAPICall(endpoint, false, fmt.Sprintf("http_%d", resp.StatusCode))
		body, _ := io.ReadAll(resp.Body)
		return nil, fmt.Errorf("API returned status %d: %s", resp.StatusCode, string(body))
	}

	// Parse response
	var priceResp schemas.AscendEXPriceResponse
	if err := json.NewDecoder(resp.Body).Decode(&priceResp); err != nil {
		c.errorTracker.RecordAPICall(endpoint, false, "json_decode_error")
		return nil, fmt.Errorf("decoding response: %w", err)
	}

	// CRITICAL: Validate response schema
	validator := schemas.NewAscendEXPriceValidator(symbol)
	if err := validator.Validate(priceResp); err != nil {
		// Log validation failure with response context
		log.Error().
			Err(err).
			Str("endpoint", endpoint).
			Str("symbol", symbol).
			Interface("response", priceResp).
			Msg("API validation failed for price response")

		c.errorTracker.RecordAPICall(endpoint, false, "validation_failed")
		return nil, fmt.Errorf("price response validation failed: %w", err)
	}

	// Record success
	c.errorTracker.RecordAPICall(endpoint, true, "")

	log.Debug().
		Str("symbol", symbol).
		Float64("price", priceResp.Price).
		Msg("price retrieved and validated successfully")

	return &priceResp, nil
}

// GetBalance fetches account balance with validation.
func (c *Client) GetBalance(ctx context.Context, currency string) (*schemas.AscendEXBalanceResponse, error) {
	endpoint := "/api/v1/balance"

	// Create authenticated request
	req, err := c.createAuthenticatedRequest(ctx, "GET", endpoint, nil)
	if err != nil {
		return nil, fmt.Errorf("creating authenticated request: %w", err)
	}

	// Execute request with retry
	resp, err := c.httpClient.Do(req)
	if err != nil {
		c.errorTracker.RecordAPICall(endpoint, false, "request_error")
		return nil, fmt.Errorf("executing request: %w", err)
	}
	defer resp.Body.Close()

	// Check HTTP status
	if resp.StatusCode != http.StatusOK {
		c.errorTracker.RecordAPICall(endpoint, false, fmt.Sprintf("http_%d", resp.StatusCode))
		body, _ := io.ReadAll(resp.Body)
		return nil, fmt.Errorf("API returned status %d: %s", resp.StatusCode, string(body))
	}

	// Parse response
	var balanceResp schemas.AscendEXBalanceResponse
	if err := json.NewDecoder(resp.Body).Decode(&balanceResp); err != nil {
		c.errorTracker.RecordAPICall(endpoint, false, "json_decode_error")
		return nil, fmt.Errorf("decoding response: %w", err)
	}

	// CRITICAL: Validate response schema
	validator := schemas.NewAscendEXBalanceValidator(currency)
	if err := validator.Validate(balanceResp); err != nil {
		log.Error().
			Err(err).
			Str("endpoint", endpoint).
			Str("currency", currency).
			Interface("response", balanceResp).
			Msg("API validation failed for balance response")

		c.errorTracker.RecordAPICall(endpoint, false, "validation_failed")
		return nil, fmt.Errorf("balance response validation failed: %w", err)
	}

	// Record success
	c.errorTracker.RecordAPICall(endpoint, true, "")

	log.Debug().
		Str("currency", currency).
		Float64("available", balanceResp.Available).
		Msg("balance retrieved and validated successfully")

	return &balanceResp, nil
}

// createAuthenticatedRequest creates HTTP request with authentication headers.
func (c *Client) createAuthenticatedRequest(ctx context.Context, method, endpoint string, body io.Reader) (*http.Request, error) {
	req, err := http.NewRequestWithContext(ctx, method, c.baseURL+endpoint, body)
	if err != nil {
		return nil, err
	}

	// Add authentication headers
	req.Header.Set("X-API-Key", c.apiKey)
	// Add signature logic here based on AscendEX API requirements

	return req, nil
}
```

### Unit Tests

**Validation Rules Tests:**

```go
// internal/validation/rules_test.go
package validation

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestRequiredRule(t *testing.T) {
	rule := &RequiredRule{}

	tests := []struct {
		name    string
		value   interface{}
		wantErr bool
	}{
		{
			name:    "non-zero string",
			value:   "hello",
			wantErr: false,
		},
		{
			name:    "zero string",
			value:   "",
			wantErr: true,
		},
		{
			name:    "non-zero number",
			value:   42,
			wantErr: false,
		},
		{
			name:    "zero number",
			value:   0,
			wantErr: true,
		},
		{
			name:    "nil value",
			value:   nil,
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := rule.Validate(tt.value)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestPositiveNumberRule(t *testing.T) {
	rule := &PositiveNumberRule{}

	tests := []struct {
		name    string
		value   interface{}
		wantErr bool
	}{
		{
			name:    "positive float",
			value:   3.14,
			wantErr: false,
		},
		{
			name:    "zero float",
			value:   0.0,
			wantErr: true,
		},
		{
			name:    "negative float",
			value:   -1.5,
			wantErr: true,
		},
		{
			name:    "positive int",
			value:   42,
			wantErr: false,
		},
		{
			name:    "zero int",
			value:   0,
			wantErr: true,
		},
		{
			name:    "negative int",
			value:   -10,
			wantErr: true,
		},
		{
			name:    "non-numeric",
			value:   "not a number",
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := rule.Validate(tt.value)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestEnumRule(t *testing.T) {
	rule := &EnumRule{
		AllowedValues: []string{"pending", "filled", "cancelled"},
	}

	tests := []struct {
		name    string
		value   interface{}
		wantErr bool
	}{
		{
			name:    "valid enum value",
			value:   "pending",
			wantErr: false,
		},
		{
			name:    "another valid value",
			value:   "filled",
			wantErr: false,
		},
		{
			name:    "invalid enum value",
			value:   "unknown",
			wantErr: true,
		},
		{
			name:    "wrong type",
			value:   123,
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := rule.Validate(tt.value)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestTimestampRule(t *testing.T) {
	rule := &TimestampRule{}

	now := time.Now()

	tests := []struct {
		name    string
		value   interface{}
		wantErr bool
	}{
		{
			name:    "valid ISO 8601 string",
			value:   now.Format(time.RFC3339),
			wantErr: false,
		},
		{
			name:    "valid time.Time",
			value:   now,
			wantErr: false,
		},
		{
			name:    "zero time",
			value:   time.Time{},
			wantErr: true,
		},
		{
			name:    "future timestamp (too far)",
			value:   now.Add(48 * time.Hour).Format(time.RFC3339),
			wantErr: true,
		},
		{
			name:    "invalid format",
			value:   "2026-02-06",
			wantErr: true,
		},
		{
			name:    "wrong type",
			value:   123,
			wantErr: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := rule.Validate(tt.value)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}
```

**Schema Validator Tests:**

```go
// internal/validation/schema_validator_test.go
package validation

import (
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

type TestStruct struct {
	Name   string
	Price  float64
	Status string
}

func TestSchemaValidator_Success(t *testing.T) {
	v := NewSchemaValidator()

	// Add validation rules
	v.AddRule("Name", &RequiredRule{})
	v.AddRule("Price", &RequiredRule{})
	v.AddRule("Price", &PositiveNumberRule{})
	v.AddRule("Status", &RequiredRule{})
	v.AddRule("Status", &EnumRule{AllowedValues: []string{"active", "inactive"}})

	// Valid struct
	data := TestStruct{
		Name:   "Test Product",
		Price:  99.99,
		Status: "active",
	}

	err := v.Validate(data)
	assert.NoError(t, err)
}

func TestSchemaValidator_MissingField(t *testing.T) {
	v := NewSchemaValidator()
	v.AddRule("NonExistentField", &RequiredRule{})

	data := TestStruct{
		Name: "Test",
	}

	err := v.Validate(data)
	require.Error(t, err)

	var missingFieldErr *MissingFieldError
	assert.ErrorAs(t, err, &missingFieldErr)
	assert.Equal(t, "NonExistentField", missingFieldErr.FieldName)
}

func TestSchemaValidator_FieldValidationFailed(t *testing.T) {
	v := NewSchemaValidator()
	v.AddRule("Price", &PositiveNumberRule{})

	// Invalid: negative price
	data := TestStruct{
		Name:  "Test",
		Price: -10.0,
	}

	err := v.Validate(data)
	require.Error(t, err)

	var fieldErr *FieldValidationError
	assert.ErrorAs(t, err, &fieldErr)
	assert.Equal(t, "Price", fieldErr.FieldName)
	assert.Equal(t, "positive_number", fieldErr.RuleName)
}
```

**API Error Tracker Tests:**

```go
// internal/monitoring/api_error_tracker_test.go
package monitoring

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestAPIErrorTracker_ErrorRateCalculation(t *testing.T) {
	thresholdExceeded := false
	tracker := NewAPIErrorTracker(func(errorRate float64) {
		thresholdExceeded = true
	})

	// Record 8 successes and 2 failures (20% error rate)
	for i := 0; i < 8; i++ {
		tracker.RecordAPICall("/api/price", true, "")
	}
	for i := 0; i < 2; i++ {
		tracker.RecordAPICall("/api/price", false, "timeout")
	}

	errorRate := tracker.GetErrorRate()
	assert.Equal(t, 0.20, errorRate)
	assert.True(t, thresholdExceeded, "threshold callback should be triggered at 20%")
}

func TestAPIErrorTracker_SlidingWindow(t *testing.T) {
	tracker := NewAPIErrorTracker(nil)
	tracker.windowSize = 1 * time.Second // Short window for testing

	// Record old failure (outside window)
	tracker.RecordAPICall("/api/price", false, "timeout")

	// Wait for window to expire
	time.Sleep(2 * time.Second)

	// Record new success
	tracker.RecordAPICall("/api/price", true, "")

	// Error rate should be 0% (old failure outside window)
	errorRate := tracker.GetErrorRate()
	assert.Equal(t, 0.0, errorRate)
}

func TestAPIErrorTracker_Metrics(t *testing.T) {
	tracker := NewAPIErrorTracker(nil)

	// Record various results
	tracker.RecordAPICall("/api/price", true, "")
	tracker.RecordAPICall("/api/balance", false, "timeout")
	tracker.RecordAPICall("/api/balance", false, "validation_failed")
	tracker.RecordAPICall("/api/order", true, "")

	metrics := tracker.GetMetrics()

	assert.Equal(t, 4, metrics.TotalCalls)
	assert.Equal(t, 2, metrics.SuccessCount)
	assert.Equal(t, 2, metrics.ErrorCount)
	assert.Equal(t, 0.5, metrics.ErrorRate)
	assert.Equal(t, 1, metrics.ErrorsByType["timeout"])
	assert.Equal(t, 1, metrics.ErrorsByType["validation_failed"])
	assert.Equal(t, 2, metrics.ErrorsByEndpoint["/api/balance"])
}
```

### Critical Go Patterns

**🚨 API VALIDATION GOLDEN RULES:**

1. **ALWAYS validate API responses** → Validate BEFORE parsing/using data
2. **NEVER trust external API data** → Assume APIs can return corrupted data
3. **ALWAYS abort on validation failure** → Do not guess or use partial data
4. **ALWAYS log validation errors** → Include full context (endpoint, response, rule)
5. **ALWAYS track error rates** → Monitor API health continuously
6. **ALWAYS trigger SAFE MODE on threshold** → 20% error rate = immediate stop
7. **ALWAYS retry transient errors** → Max 2 retries with exponential backoff (1s, 3s)
8. **NEVER retry client errors** → 4xx errors are not transient

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Use data without validation
var priceResp PriceResponse
json.Unmarshal(body, &priceResp)
price := priceResp.Price // Could be 0, negative, or corrupt!

// ❌ WRONG - Ignore missing fields
if priceResp.Price == 0 {
	price = 100.0 // NEVER GUESS!
}

// ❌ WRONG - Retry non-retryable errors
if resp.StatusCode == 401 {
	// Retry won't fix authentication!
	time.Sleep(1 * time.Second)
	retry()
}

// ❌ WRONG - Ignore error rate
if apiCallFailed {
	log.Warn().Msg("API call failed")
	// Continue trading anyway - DANGEROUS!
}
```

**Correct Patterns:**

```go
// ✅ CORRECT - Validate before use
var priceResp PriceResponse
json.Unmarshal(body, &priceResp)

validator := NewPriceValidator()
if err := validator.Validate(priceResp); err != nil {
	tracker.RecordAPICall(endpoint, false, "validation_failed")
	return nil, fmt.Errorf("validation failed: %w", err)
}

price := priceResp.Price // Safe to use

// ✅ CORRECT - Abort on missing fields
if priceResp.Price == 0 {
	return nil, fmt.Errorf("price field missing or zero")
}

// ✅ CORRECT - Retry only transient errors
if isRetryableError(err) {
	backoff := calculateBackoff(attempt)
	time.Sleep(backoff)
	retry()
} else {
	return err // Don't retry 4xx errors
}

// ✅ CORRECT - Monitor and trigger SAFE MODE
tracker.RecordAPICall(endpoint, success, errorType)
if tracker.GetErrorRate() >= 0.20 {
	activateSafeMode("api_error_threshold_exceeded")
}
```

### References

**Story Source:**
- Epic 5, Story 5.6: `_bmad-output/planning-artifacts/epics.md` lines 1449-1476

**Functional Requirements:**
- **FR13:** Détection pertes inexpliquées + pause auto
- **FR32:** SAFE MODE auto après N crashes
- **FR36:** Principe "Pause > Action" (en cas de doute, arrêter plutôt que continuer)

**Non-Functional Requirements:**
- **NFR-PERF-4:** API timeout 5s max, pause si latence moyenne >3s
- **NFR-INT-1:** Respect strict rate limits API
- **NFR-INT-2:** CRITIQUE - Safe mode si échecs API >20%
- **NFR-INT-3:** CRITIQUE - Validation schemas API responses (éviter données corrompues)

**Architecture Requirements:**
- **ARCH-17:** Concurrency (Goroutines natives, Channels, Context pour cancellation/timeouts)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-19:** Code Organization (Dependency Injection, Interface-based design, Error wrapping)

**Dependencies:**
- Story 2.6: SAFE MODE implementation
- Story 5.1: Price monitoring & opportunity detection
- Story 5.2: Trade decision engine with limits
- Story 5.3: Trade execution with balance snapshots

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (context wrapping, sentinel errors)
- Concurrency (goroutines, channels, context)
- Logging (zerolog structured logs)

**External Documentation:**
- [Go reflect package](https://pkg.go.dev/reflect)
- [Go time package](https://pkg.go.dev/time)
- [Exponential Backoff Algorithm](https://en.wikipedia.org/wiki/Exponential_backoff)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/validation/schema_validator.go (validation framework)
- internal/validation/rules.go (validation rules)
- internal/validation/errors.go (validation error types)
- internal/validation/schema_validator_test.go (validator tests)
- internal/validation/rules_test.go (rules tests)
- internal/exchanges/schemas/ascendex_schemas.go (AscendEX API schemas)
- internal/exchanges/schemas/mtpelerin_schemas.go (Mt Pelerin API schemas)
- internal/monitoring/api_error_tracker.go (error rate tracking)
- internal/monitoring/api_error_tracker_test.go (error tracker tests)
- internal/api/retry_handler.go (HTTP retry logic)
- internal/api/retry_handler_test.go (retry handler tests)
- internal/exchanges/ascendex/client.go (updated with validation)
- internal/exchanges/mtpelerin/client.go (updated with validation)
- tests/integration/api_validation_test.go (integration tests)
