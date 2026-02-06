# Story 1.6: Pre-flight Checks & Connectivity Validation

**Epic:** 1 - Project Initialization & Configuration
**Story ID:** 1.6
**Source:** epics.md lines 644-683

---

## 1. User Story Statement

**As a** User #0,
**I want** comprehensive startup validation checks,
**So that** I know immediately if something is misconfigured before trading starts.

---

## 2. Acceptance Criteria (ALL Must Pass)

### AC1: Pre-flight Checks Sequence Execution
**Given** I start the bot with valid configuration
**When** the startup sequence runs
**Then** the following pre-flight checks are executed in order:
1. Configuration file validation (structure, types, ranges)
2. Environment variables validation (all required secrets present)
3. API connectivity test (ping AscendEX and Mt Pelerin APIs)
4. API authentication test (verify credentials are valid)
5. Balance checks (verify sufficient funds on exchanges)

### AC2: Configuration Invalid Error Handling
**Given** configuration is invalid
**When** pre-flight checks run
**Then** the bot exits with error code 1 and clear error message

### AC3: API Connectivity Failure Handling
**Given** API connectivity fails
**When** pre-flight checks run
**Then** the bot displays: "Cannot connect to AscendEX API (timeout 5s)" and exits

### AC4: API Authentication Failure Handling
**Given** API credentials are invalid
**When** authentication test runs
**Then** the bot displays: "Authentication failed for AscendEX: invalid API key" and exits

### AC5: Insufficient Balance Warning
**Given** exchange balances are insufficient
**When** balance check runs
**Then** the bot warns: "Warning: Low balance on Mt Pelerin (50 USDT available, 200 USDT recommended)" but continues

### AC6: All Checks Pass Success
**Given** all pre-flight checks pass
**When** startup completes
**Then** the bot logs: "✓ All pre-flight checks passed" and transitions to RUNNING state

---

## 3. Technical Requirements

### From FR Requirements
- **FR6:** Le système peut valider la configuration au démarrage (pre-flight checks : config valide, connectivité API, balances suffisantes)

### From Architecture Requirements
- **ARCH-3:** CLI Framework (Cobra + Viper) - configuration loading
- **ARCH-9:** Exchange API Clients - AscendEX and Mt Pelerin integration
- **ARCH-10:** Secrets Management - godotenv for environment variables

### From NFR Requirements
- **NFR-INT-1:** Respect strict rate limits API (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)
- **NFR-INT-2:** CRITIQUE - Safe mode si échecs API >20%
- **NFR-INT-3:** CRITIQUE - Validation schemas API responses (éviter données corrompues)
- **NFR-SEC-1:** API keys en env vars UNIQUEMENT (jamais dans code/DB)
- **NFR-PERF-4:** API timeout 5s (configurable)

---

## 4. Pre-flight Checks Detailed Specification

### Check 1: Configuration File Validation

**Purpose:** Ensure config.yaml has valid structure, types, and ranges

**Implementation Location:** `internal/config/validator.go`

**Validation Rules:**

```go
// Config validation rules (from FR4)
type ValidationRules struct {
    MaxTradesPerDay struct {
        Min int // 1
        Max int // 100
        Required bool // true
    }
    MaxAmountPerTradeUSD struct {
        Min int // 50
        Max int // 1000
        Required bool // true
    }
    MaxTotalExposureUSD struct {
        Min int // 100
        Max int // 10000
        Required bool // true
    }
    Mode struct {
        AllowedValues []string // ["dry-run", "paper", "live"]
        Required bool // true
    }
    APITimeoutSeconds struct {
        Min int // 1
        Max int // 30
        Required bool // true
    }
    DashboardPort struct {
        Min int // 1024
        Max int // 65535
        Required bool // false (default: 8080)
    }
    LogLevel struct {
        AllowedValues []string // ["debug", "info", "warn", "error"]
        Required bool // false (default: "info")
    }
}
```

**Example Implementation:**

```go
package config

import (
    "fmt"
    "strings"
)

// ValidationError represents a configuration validation error
type ValidationError struct {
    Field   string
    Value   interface{}
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("config validation failed [%s]: %s (value: %v)", e.Field, e.Message, e.Value)
}

// Validate performs comprehensive configuration validation
func Validate(cfg Config) error {
    var errors []ValidationError

    // Validate MaxTradesPerDay
    if cfg.MaxTradesPerDay < 1 || cfg.MaxTradesPerDay > 100 {
        errors = append(errors, ValidationError{
            Field:   "max_trades_per_day",
            Value:   cfg.MaxTradesPerDay,
            Message: "must be between 1 and 100",
        })
    }

    // Validate MaxAmountPerTradeUSD
    if cfg.MaxAmountPerTradeUSD < 50 || cfg.MaxAmountPerTradeUSD > 1000 {
        errors = append(errors, ValidationError{
            Field:   "max_amount_per_trade_usd",
            Value:   cfg.MaxAmountPerTradeUSD,
            Message: "must be between 50 and 1000",
        })
    }

    // Validate MaxTotalExposureUSD
    if cfg.MaxTotalExposureUSD < 100 || cfg.MaxTotalExposureUSD > 10000 {
        errors = append(errors, ValidationError{
            Field:   "max_total_exposure_usd",
            Value:   cfg.MaxTotalExposureUSD,
            Message: "must be between 100 and 10000",
        })
    }

    // Validate Mode
    validModes := []string{"dry-run", "paper", "live"}
    if !contains(validModes, cfg.Mode) {
        errors = append(errors, ValidationError{
            Field:   "mode",
            Value:   cfg.Mode,
            Message: fmt.Sprintf("must be one of: %s", strings.Join(validModes, ", ")),
        })
    }

    // Validate APITimeoutSeconds
    if cfg.APITimeoutSeconds < 1 || cfg.APITimeoutSeconds > 30 {
        errors = append(errors, ValidationError{
            Field:   "api_timeout_seconds",
            Value:   cfg.APITimeoutSeconds,
            Message: "must be between 1 and 30",
        })
    }

    // Validate DashboardPort (if set)
    if cfg.DashboardPort != 0 {
        if cfg.DashboardPort < 1024 || cfg.DashboardPort > 65535 {
            errors = append(errors, ValidationError{
                Field:   "dashboard_port",
                Value:   cfg.DashboardPort,
                Message: "must be between 1024 and 65535",
            })
        }
    }

    // Validate LogLevel (if set)
    if cfg.LogLevel != "" {
        validLevels := []string{"debug", "info", "warn", "error"}
        if !contains(validLevels, cfg.LogLevel) {
            errors = append(errors, ValidationError{
                Field:   "log_level",
                Value:   cfg.LogLevel,
                Message: fmt.Sprintf("must be one of: %s", strings.Join(validLevels, ", ")),
            })
        }
    }

    // Validate business rule: MaxAmountPerTrade <= MaxTotalExposure
    if cfg.MaxAmountPerTradeUSD > cfg.MaxTotalExposureUSD {
        errors = append(errors, ValidationError{
            Field:   "max_amount_per_trade_usd",
            Value:   cfg.MaxAmountPerTradeUSD,
            Message: "cannot exceed max_total_exposure_usd",
        })
    }

    if len(errors) > 0 {
        return &ValidationErrors{Errors: errors}
    }

    return nil
}

// ValidationErrors holds multiple validation errors
type ValidationErrors struct {
    Errors []ValidationError
}

func (e *ValidationErrors) Error() string {
    var msgs []string
    for _, err := range e.Errors {
        msgs = append(msgs, err.Error())
    }
    return fmt.Sprintf("configuration validation failed:\n  - %s", strings.Join(msgs, "\n  - "))
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if s == item {
            return true
        }
    }
    return false
}
```

**Error Messages:**

```
Configuration validation failed:
  - config validation failed [max_trades_per_day]: must be between 1 and 100 (value: 150)
  - config validation failed [mode]: must be one of: dry-run, paper, live (value: production)
```

**Exit Code:** 1

---

### Check 2: Environment Variables Validation

**Purpose:** Ensure all required API credentials and secrets are present

**Implementation Location:** `internal/config/secrets.go`

**Required Environment Variables:**

```bash
# Exchange API Credentials (MANDATORY)
ASCENDEX_API_KEY=<required>
ASCENDEX_API_SECRET=<required>
MTPELERIN_API_KEY=<required>
MTPELERIN_API_SECRET=<required>

# Bot Authentication (MANDATORY)
BOT_AUTH_TOKEN=<required, >=32 chars>

# Telegram Notifications (OPTIONAL - can be empty for MVP)
TELEGRAM_BOT_TOKEN=<optional>
TELEGRAM_CHAT_ID=<optional>

# Database URLs (OPTIONAL - defaults exist)
POSTGRES_URL=<optional, default: local>
REDIS_URL=<optional, default: local>
```

**Example Implementation:**

```go
package config

import (
    "fmt"
    "os"
    "strings"

    "github.com/joho/godotenv"
)

// Secrets holds sensitive configuration loaded from environment
type Secrets struct {
    AscendEXKey     string
    AscendEXSecret  string
    MtPelerinKey    string
    MtPelerinSecret string
    TelegramToken   string
    TelegramChatID  string
    BotAuthToken    string
    PostgresURL     string
    RedisURL        string
}

// LoadSecrets loads and validates environment variables
func LoadSecrets() (*Secrets, error) {
    // Load .env file (ignore error if not found - env vars may be set directly)
    _ = godotenv.Load()

    secrets := &Secrets{
        AscendEXKey:     os.Getenv("ASCENDEX_API_KEY"),
        AscendEXSecret:  os.Getenv("ASCENDEX_API_SECRET"),
        MtPelerinKey:    os.Getenv("MTPELERIN_API_KEY"),
        MtPelerinSecret: os.Getenv("MTPELERIN_API_SECRET"),
        TelegramToken:   os.Getenv("TELEGRAM_BOT_TOKEN"),
        TelegramChatID:  os.Getenv("TELEGRAM_CHAT_ID"),
        BotAuthToken:    os.Getenv("BOT_AUTH_TOKEN"),
        PostgresURL:     os.Getenv("POSTGRES_URL"),
        RedisURL:        os.Getenv("REDIS_URL"),
    }

    // Validate required secrets
    var missing []string

    if secrets.AscendEXKey == "" {
        missing = append(missing, "ASCENDEX_API_KEY")
    }
    if secrets.AscendEXSecret == "" {
        missing = append(missing, "ASCENDEX_API_SECRET")
    }
    if secrets.MtPelerinKey == "" {
        missing = append(missing, "MTPELERIN_API_KEY")
    }
    if secrets.MtPelerinSecret == "" {
        missing = append(missing, "MTPELERIN_API_SECRET")
    }
    if secrets.BotAuthToken == "" {
        missing = append(missing, "BOT_AUTH_TOKEN")
    }

    if len(missing) > 0 {
        return nil, fmt.Errorf("missing required environment variables: %s", strings.Join(missing, ", "))
    }

    // Validate BOT_AUTH_TOKEN length (must be >= 32 chars for security)
    if len(secrets.BotAuthToken) < 32 {
        return nil, fmt.Errorf("BOT_AUTH_TOKEN must be at least 32 characters (current: %d)", len(secrets.BotAuthToken))
    }

    return secrets, nil
}

// Redacted returns a copy of Secrets with sensitive values masked (for logging)
func (s *Secrets) Redacted() map[string]string {
    return map[string]string{
        "ASCENDEX_API_KEY":     maskSecret(s.AscendEXKey),
        "ASCENDEX_API_SECRET":  maskSecret(s.AscendEXSecret),
        "MTPELERIN_API_KEY":    maskSecret(s.MtPelerinKey),
        "MTPELERIN_API_SECRET": maskSecret(s.MtPelerinSecret),
        "TELEGRAM_BOT_TOKEN":   maskSecret(s.TelegramToken),
        "TELEGRAM_CHAT_ID":     s.TelegramChatID, // Not sensitive
        "BOT_AUTH_TOKEN":       maskSecret(s.BotAuthToken),
        "POSTGRES_URL":         maskSecret(s.PostgresURL),
        "REDIS_URL":            maskSecret(s.RedisURL),
    }
}

func maskSecret(secret string) string {
    if secret == "" {
        return "(not set)"
    }
    if len(secret) <= 8 {
        return "****"
    }
    return secret[:4] + "..." + secret[len(secret)-4:]
}
```

**Error Messages:**

```
Pre-flight check failed [Environment Variables]:
Missing required environment variables: ASCENDEX_API_KEY, MTPELERIN_API_SECRET

Solution:
1. Create a .env file in the project root or ~/.bot-abritage/.env
2. Add the following variables:
   ASCENDEX_API_KEY=your_key_here
   ASCENDEX_API_SECRET=your_secret_here
   MTPELERIN_API_KEY=your_key_here
   MTPELERIN_API_SECRET=your_secret_here
   BOT_AUTH_TOKEN=your_token_here (at least 32 characters)
```

**Exit Code:** 1

---

### Check 3: API Connectivity Test

**Purpose:** Verify network connectivity to exchange APIs (ping endpoints)

**Implementation Location:** `internal/exchanges/connectivity.go`

**Test Endpoints:**

- **AscendEX:** `GET https://ascendex.com/api/pro/v1/info` (no auth required)
- **Mt Pelerin:** `GET https://api.mtpelerin.com/currencies/prices` (public endpoint)

**Timeout:** 5 seconds (configurable via config.api_timeout_seconds)

**Example Implementation:**

```go
package exchanges

import (
    "context"
    "fmt"
    "net/http"
    "time"
)

// ConnectivityChecker tests connectivity to exchange APIs
type ConnectivityChecker struct {
    timeout time.Duration
    client  *http.Client
}

// NewConnectivityChecker creates a new connectivity checker
func NewConnectivityChecker(timeoutSeconds int) *ConnectivityChecker {
    timeout := time.Duration(timeoutSeconds) * time.Second
    return &ConnectivityChecker{
        timeout: timeout,
        client: &http.Client{
            Timeout: timeout,
        },
    }
}

// CheckAscendEX tests connectivity to AscendEX API
func (c *ConnectivityChecker) CheckAscendEX(ctx context.Context) error {
    url := "https://ascendex.com/api/pro/v1/info"

    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return fmt.Errorf("creating request: %w", err)
    }

    startTime := time.Now()
    resp, err := c.client.Do(req)
    latency := time.Since(startTime)

    if err != nil {
        return fmt.Errorf("cannot connect to AscendEX API (timeout %ds): %w", int(c.timeout.Seconds()), err)
    }
    defer resp.Body.Close()

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        return fmt.Errorf("AscendEX API returned unexpected status: %d %s", resp.StatusCode, resp.Status)
    }

    // Log successful connection
    fmt.Printf("✓ AscendEX API connectivity OK (latency: %dms)\n", latency.Milliseconds())
    return nil
}

// CheckMtPelerin tests connectivity to Mt Pelerin API
func (c *ConnectivityChecker) CheckMtPelerin(ctx context.Context) error {
    url := "https://api.mtpelerin.com/currencies/prices"

    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return fmt.Errorf("creating request: %w", err)
    }

    startTime := time.Now()
    resp, err := c.client.Do(req)
    latency := time.Since(startTime)

    if err != nil {
        return fmt.Errorf("cannot connect to Mt Pelerin API (timeout %ds): %w", int(c.timeout.Seconds()), err)
    }
    defer resp.Body.Close()

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        return fmt.Errorf("Mt Pelerin API returned unexpected status: %d %s", resp.StatusCode, resp.Status)
    }

    // Log successful connection
    fmt.Printf("✓ Mt Pelerin API connectivity OK (latency: %dms)\n", latency.Milliseconds())
    return nil
}

// CheckAll runs all connectivity checks
func (c *ConnectivityChecker) CheckAll(ctx context.Context) error {
    fmt.Println("\n[3/5] Testing API connectivity...")

    if err := c.CheckAscendEX(ctx); err != nil {
        return err
    }

    if err := c.CheckMtPelerin(ctx); err != nil {
        return err
    }

    return nil
}
```

**Error Messages:**

```
Pre-flight check failed [API Connectivity]:
Cannot connect to AscendEX API (timeout 5s): context deadline exceeded

Possible causes:
1. No internet connection
2. Exchange API is down
3. Firewall blocking requests
4. DNS resolution failure

Solution:
1. Check internet connection: ping google.com
2. Check exchange status: https://status.ascendex.com
3. Test API manually: curl https://ascendex.com/api/pro/v1/info
```

**Exit Code:** 1

---

### Check 4: API Authentication Test

**Purpose:** Verify API credentials are valid by making authenticated test requests

**Implementation Location:** `internal/exchanges/{ascendex,mtpelerin}/auth_test.go`

**Test Strategy:**

- **AscendEX:** `GET /api/pro/v1/cash/balance` (requires auth, returns balances)
- **Mt Pelerin:** `GET /api/v1/user/profile` (requires auth, returns user info)

**Important:** These are READ-ONLY requests that do NOT modify any state

**Example Implementation:**

```go
package ascendex

import (
    "context"
    "crypto/hmac"
    "crypto/sha256"
    "encoding/base64"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "strconv"
    "time"
)

// Client represents AscendEX API client
type Client struct {
    apiKey    string
    apiSecret string
    baseURL   string
    client    *http.Client
}

// NewClient creates a new AscendEX client
func NewClient(apiKey, apiSecret string, timeoutSeconds int) *Client {
    return &Client{
        apiKey:    apiKey,
        apiSecret: apiSecret,
        baseURL:   "https://ascendex.com",
        client: &http.Client{
            Timeout: time.Duration(timeoutSeconds) * time.Second,
        },
    }
}

// TestAuthentication verifies API credentials are valid
func (c *Client) TestAuthentication(ctx context.Context) error {
    // Endpoint: GET /api/pro/v1/cash/balance
    path := "/api/pro/v1/cash/balance"
    timestamp := strconv.FormatInt(time.Now().UnixMilli(), 10)

    // Create signature
    message := timestamp + path
    signature := c.sign(message)

    url := c.baseURL + path
    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return fmt.Errorf("creating request: %w", err)
    }

    // Add authentication headers
    req.Header.Set("x-auth-key", c.apiKey)
    req.Header.Set("x-auth-signature", signature)
    req.Header.Set("x-auth-timestamp", timestamp)

    resp, err := c.client.Do(req)
    if err != nil {
        return fmt.Errorf("request failed: %w", err)
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)

    if resp.StatusCode == 401 {
        return fmt.Errorf("authentication failed for AscendEX: invalid API key")
    }

    if resp.StatusCode == 403 {
        return fmt.Errorf("authentication failed for AscendEX: invalid signature or permissions")
    }

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        return fmt.Errorf("AscendEX API error: %d %s - %s", resp.StatusCode, resp.Status, string(body))
    }

    // Parse response to validate it's valid JSON
    var result map[string]interface{}
    if err := json.Unmarshal(body, &result); err != nil {
        return fmt.Errorf("invalid response from AscendEX: %w", err)
    }

    fmt.Println("✓ AscendEX authentication OK")
    return nil
}

// sign creates HMAC-SHA256 signature
func (c *Client) sign(message string) string {
    h := hmac.New(sha256.New, []byte(c.apiSecret))
    h.Write([]byte(message))
    return base64.StdEncoding.EncodeToString(h.Sum(nil))
}
```

**Similar implementation for Mt Pelerin:**

```go
package mtpelerin

import (
    "context"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "time"
)

// Client represents Mt Pelerin API client
type Client struct {
    apiKey    string
    apiSecret string
    baseURL   string
    client    *http.Client
}

// NewClient creates a new Mt Pelerin client
func NewClient(apiKey, apiSecret string, timeoutSeconds int) *Client {
    return &Client{
        apiKey:    apiKey,
        apiSecret: apiSecret,
        baseURL:   "https://api.mtpelerin.com",
        client: &http.Client{
            Timeout: time.Duration(timeoutSeconds) * time.Second,
        },
    }
}

// TestAuthentication verifies API credentials are valid
func (c *Client) TestAuthentication(ctx context.Context) error {
    url := c.baseURL + "/api/v1/user/profile"

    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return fmt.Errorf("creating request: %w", err)
    }

    // Add authentication header (Bearer token or API key)
    req.Header.Set("Authorization", "Bearer "+c.apiKey)

    resp, err := c.client.Do(req)
    if err != nil {
        return fmt.Errorf("request failed: %w", err)
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)

    if resp.StatusCode == 401 {
        return fmt.Errorf("authentication failed for Mt Pelerin: invalid API key")
    }

    if resp.StatusCode == 403 {
        return fmt.Errorf("authentication failed for Mt Pelerin: insufficient permissions")
    }

    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        return fmt.Errorf("Mt Pelerin API error: %d %s - %s", resp.StatusCode, resp.Status, string(body))
    }

    // Parse response to validate it's valid JSON
    var result map[string]interface{}
    if err := json.Unmarshal(body, &result); err != nil {
        return fmt.Errorf("invalid response from Mt Pelerin: %w", err)
    }

    fmt.Println("✓ Mt Pelerin authentication OK")
    return nil
}
```

**Error Messages:**

```
Pre-flight check failed [API Authentication]:
Authentication failed for AscendEX: invalid API key

Solution:
1. Verify ASCENDEX_API_KEY in .env matches your AscendEX account
2. Check API key permissions include "Read" access
3. Regenerate API key if necessary: https://ascendex.com/en/api-settings
```

**Exit Code:** 1

---

### Check 5: Balance Checks

**Purpose:** Verify sufficient funds on exchanges (warn if low, don't block startup)

**Implementation Location:** `internal/exchanges/{ascendex,mtpelerin}/balances.go`

**Recommended Minimums (from FR requirements):**

- **AscendEX:** 200 USDT (for one max trade of $250)
- **Mt Pelerin:** 200 EUR/CHF equivalent

**Warning Thresholds:**

- **Critical:** < 50 USDT (less than minimum trade)
- **Low:** < 200 USDT (less than recommended)
- **OK:** >= 200 USDT

**Example Implementation:**

```go
package exchanges

import (
    "context"
    "fmt"

    "github.com/marcel/bot_Abritage/internal/exchanges/ascendex"
    "github.com/marcel/bot_Abritage/internal/exchanges/mtpelerin"
)

// BalanceChecker checks exchange balances
type BalanceChecker struct {
    ascendex  *ascendex.Client
    mtpelerin *mtpelerin.Client
}

// NewBalanceChecker creates a new balance checker
func NewBalanceChecker(ax *ascendex.Client, mp *mtpelerin.Client) *BalanceChecker {
    return &BalanceChecker{
        ascendex:  ax,
        mtpelerin: mp,
    }
}

// BalanceStatus represents balance check result
type BalanceStatus struct {
    Exchange  string
    Asset     string
    Available float64
    Status    string // "OK", "LOW", "CRITICAL"
    Message   string
}

// CheckAll checks balances on all exchanges
func (bc *BalanceChecker) CheckAll(ctx context.Context) ([]BalanceStatus, error) {
    fmt.Println("\n[5/5] Checking exchange balances...")

    var statuses []BalanceStatus

    // Check AscendEX USDT balance
    axBalance, err := bc.ascendex.GetUSDTBalance(ctx)
    if err != nil {
        return nil, fmt.Errorf("checking AscendEX balance: %w", err)
    }

    axStatus := bc.evaluateBalance("AscendEX", "USDT", axBalance, 200.0)
    statuses = append(statuses, axStatus)

    // Check Mt Pelerin balance
    mpBalance, err := bc.mtpelerin.GetUSDTBalance(ctx)
    if err != nil {
        return nil, fmt.Errorf("checking Mt Pelerin balance: %w", err)
    }

    mpStatus := bc.evaluateBalance("Mt Pelerin", "USDT", mpBalance, 200.0)
    statuses = append(statuses, mpStatus)

    // Print results
    for _, status := range statuses {
        switch status.Status {
        case "OK":
            fmt.Printf("✓ %s\n", status.Message)
        case "LOW":
            fmt.Printf("⚠ WARNING: %s\n", status.Message)
        case "CRITICAL":
            fmt.Printf("✗ CRITICAL: %s\n", status.Message)
        }
    }

    // Don't fail startup for low balances, just warn
    return statuses, nil
}

func (bc *BalanceChecker) evaluateBalance(exchange, asset string, available, recommended float64) BalanceStatus {
    status := BalanceStatus{
        Exchange:  exchange,
        Asset:     asset,
        Available: available,
    }

    if available >= recommended {
        status.Status = "OK"
        status.Message = fmt.Sprintf("%s balance OK (%.2f %s available)", exchange, available, asset)
    } else if available >= 50.0 {
        status.Status = "LOW"
        status.Message = fmt.Sprintf("Low balance on %s (%.2f %s available, %.2f %s recommended)",
            exchange, available, asset, recommended, asset)
    } else {
        status.Status = "CRITICAL"
        status.Message = fmt.Sprintf("Critical balance on %s (%.2f %s available, minimum 50 %s required)",
            exchange, available, asset, asset)
    }

    return status
}
```

**Balance API Methods:**

```go
// internal/exchanges/ascendex/balances.go
func (c *Client) GetUSDTBalance(ctx context.Context) (float64, error) {
    // GET /api/pro/v1/cash/balance
    // Parse response and extract USDT available balance
    // Returns available balance (not total, not frozen)
}

// internal/exchanges/mtpelerin/balances.go
func (c *Client) GetUSDTBalance(ctx context.Context) (float64, error) {
    // GET /api/v1/balances
    // Parse response and extract USDT/EUR equivalent
    // Returns available balance
}
```

**Warning Messages (Non-blocking):**

```
[5/5] Checking exchange balances...
✓ AscendEX balance OK (500.00 USDT available)
⚠ WARNING: Low balance on Mt Pelerin (50 USDT available, 200 USDT recommended)

Note: Trading will continue, but consider depositing more funds for optimal operation.
```

**Critical Balance (Informational only - does NOT block startup):**

```
✗ CRITICAL: Critical balance on Mt Pelerin (25 USDT available, minimum 50 USDT required)

WARNING: Balance is below minimum trade amount. Bot will start but may not execute trades.
```

---

## 5. Pre-flight Orchestrator

**Implementation Location:** `internal/preflight/checker.go`

**Complete Pre-flight Check Sequence:**

```go
package preflight

import (
    "context"
    "fmt"
    "os"
    "time"

    "github.com/rs/zerolog/log"

    "github.com/marcel/bot_Abritage/internal/config"
    "github.com/marcel/bot_Abritage/internal/exchanges"
    "github.com/marcel/bot_Abritage/internal/exchanges/ascendex"
    "github.com/marcel/bot_Abritage/internal/exchanges/mtpelerin"
)

// Checker orchestrates all pre-flight checks
type Checker struct {
    cfg     config.Config
    secrets *config.Secrets
}

// NewChecker creates a new pre-flight checker
func NewChecker(cfg config.Config, secrets *config.Secrets) *Checker {
    return &Checker{
        cfg:     cfg,
        secrets: secrets,
    }
}

// RunAll executes all pre-flight checks in sequence
func (c *Checker) RunAll(ctx context.Context) error {
    fmt.Println("═══════════════════════════════════════════════════════")
    fmt.Println("  bot_Abritage - Pre-flight Checks")
    fmt.Println("═══════════════════════════════════════════════════════")
    fmt.Println()

    startTime := time.Now()

    // Check 1: Configuration Validation
    if err := c.checkConfiguration(); err != nil {
        return c.failCheck(1, "Configuration Validation", err)
    }
    c.passCheck(1, "Configuration Validation")

    // Check 2: Environment Variables Validation
    if err := c.checkEnvironmentVariables(); err != nil {
        return c.failCheck(2, "Environment Variables", err)
    }
    c.passCheck(2, "Environment Variables")

    // Check 3: API Connectivity
    if err := c.checkAPIConnectivity(ctx); err != nil {
        return c.failCheck(3, "API Connectivity", err)
    }
    c.passCheck(3, "API Connectivity")

    // Check 4: API Authentication
    if err := c.checkAPIAuthentication(ctx); err != nil {
        return c.failCheck(4, "API Authentication", err)
    }
    c.passCheck(4, "API Authentication")

    // Check 5: Balance Checks (warnings only)
    if err := c.checkBalances(ctx); err != nil {
        // Balance check errors are logged but don't fail startup
        log.Warn().Err(err).Msg("Balance check had errors (non-fatal)")
    }
    c.passCheck(5, "Balance Checks")

    elapsed := time.Since(startTime)

    fmt.Println()
    fmt.Println("═══════════════════════════════════════════════════════")
    fmt.Printf("  ✓ All pre-flight checks passed (%.2fs)\n", elapsed.Seconds())
    fmt.Println("═══════════════════════════════════════════════════════")
    fmt.Println()

    log.Info().
        Dur("elapsed_ms", elapsed).
        Str("mode", c.cfg.Mode).
        Int("max_trades_per_day", c.cfg.MaxTradesPerDay).
        Msg("Pre-flight checks completed successfully")

    return nil
}

func (c *Checker) checkConfiguration() error {
    fmt.Println("[1/5] Validating configuration...")

    if err := config.Validate(c.cfg); err != nil {
        return err
    }

    fmt.Printf("  ✓ Config file valid\n")
    fmt.Printf("  ✓ Mode: %s\n", c.cfg.Mode)
    fmt.Printf("  ✓ Max trades/day: %d\n", c.cfg.MaxTradesPerDay)
    fmt.Printf("  ✓ Max amount/trade: $%d\n", c.cfg.MaxAmountPerTradeUSD)
    fmt.Printf("  ✓ Max total exposure: $%d\n", c.cfg.MaxTotalExposureUSD)

    return nil
}

func (c *Checker) checkEnvironmentVariables() error {
    fmt.Println("\n[2/5] Validating environment variables...")

    // Secrets already loaded in main.go, just verify they're valid
    redacted := c.secrets.Redacted()

    fmt.Printf("  ✓ ASCENDEX_API_KEY: %s\n", redacted["ASCENDEX_API_KEY"])
    fmt.Printf("  ✓ ASCENDEX_API_SECRET: %s\n", redacted["ASCENDEX_API_SECRET"])
    fmt.Printf("  ✓ MTPELERIN_API_KEY: %s\n", redacted["MTPELERIN_API_KEY"])
    fmt.Printf("  ✓ MTPELERIN_API_SECRET: %s\n", redacted["MTPELERIN_API_SECRET"])
    fmt.Printf("  ✓ BOT_AUTH_TOKEN: %s (length: %d)\n", redacted["BOT_AUTH_TOKEN"], len(c.secrets.BotAuthToken))

    if c.secrets.TelegramToken != "" {
        fmt.Printf("  ✓ TELEGRAM_BOT_TOKEN: %s\n", redacted["TELEGRAM_BOT_TOKEN"])
    } else {
        fmt.Println("  ℹ TELEGRAM_BOT_TOKEN: not set (notifications disabled)")
    }

    return nil
}

func (c *Checker) checkAPIConnectivity(ctx context.Context) error {
    checker := exchanges.NewConnectivityChecker(c.cfg.APITimeoutSeconds)
    return checker.CheckAll(ctx)
}

func (c *Checker) checkAPIAuthentication(ctx context.Context) error {
    fmt.Println("\n[4/5] Testing API authentication...")

    // Create API clients
    axClient := ascendex.NewClient(
        c.secrets.AscendEXKey,
        c.secrets.AscendEXSecret,
        c.cfg.APITimeoutSeconds,
    )

    mpClient := mtpelerin.NewClient(
        c.secrets.MtPelerinKey,
        c.secrets.MtPelerinSecret,
        c.cfg.APITimeoutSeconds,
    )

    // Test authentication
    if err := axClient.TestAuthentication(ctx); err != nil {
        return err
    }

    if err := mpClient.TestAuthentication(ctx); err != nil {
        return err
    }

    return nil
}

func (c *Checker) checkBalances(ctx context.Context) error {
    // Create API clients
    axClient := ascendex.NewClient(
        c.secrets.AscendEXKey,
        c.secrets.AscendEXSecret,
        c.cfg.APITimeoutSeconds,
    )

    mpClient := mtpelerin.NewClient(
        c.secrets.MtPelerinKey,
        c.secrets.MtPelerinSecret,
        c.cfg.APITimeoutSeconds,
    )

    checker := exchanges.NewBalanceChecker(axClient, mpClient)
    statuses, err := checker.CheckAll(ctx)
    if err != nil {
        return err
    }

    // Log balance statuses to structured log
    for _, status := range statuses {
        log.Info().
            Str("exchange", status.Exchange).
            Str("asset", status.Asset).
            Float64("available", status.Available).
            Str("status", status.Status).
            Msg("Exchange balance checked")
    }

    return nil
}

func (c *Checker) passCheck(num int, name string) {
    // Success is logged inline, no action needed here
}

func (c *Checker) failCheck(num int, name string, err error) error {
    fmt.Println()
    fmt.Println("═══════════════════════════════════════════════════════")
    fmt.Printf("  ✗ Pre-flight check failed [%s]\n", name)
    fmt.Println("═══════════════════════════════════════════════════════")
    fmt.Println()
    fmt.Printf("Error: %v\n\n", err)

    log.Error().
        Err(err).
        Int("check_number", num).
        Str("check_name", name).
        Msg("Pre-flight check failed")

    // Return error with context
    return fmt.Errorf("pre-flight check failed [%s]: %w", name, err)
}
```

---

## 6. Integration with Bot Daemon Startup

**Implementation Location:** `cmd/bot/main.go`

**Startup Sequence:**

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"

    "github.com/rs/zerolog/log"

    "github.com/marcel/bot_Abritage/internal/config"
    "github.com/marcel/bot_Abritage/internal/preflight"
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

    // 4. Run pre-flight checks
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    checker := preflight.NewChecker(cfg, secrets)
    if err := checker.RunAll(ctx); err != nil {
        fmt.Fprintf(os.Stderr, "\nStartup aborted due to pre-flight check failure.\n")
        os.Exit(1)
    }

    // 5. Pre-flight checks passed - start daemon services
    log.Info().Msg("Starting bot_Abritage daemon...")

    // TODO: Story 2.1 - Initialize services
    // TODO: Story 2.2 - Start daemon lifecycle

    fmt.Println("Bot daemon started successfully")
    fmt.Printf("Dashboard: http://127.0.0.1:%d\n", cfg.DashboardPort)
    fmt.Println("Press Ctrl+C to stop")

    // Keep running
    select {}
}

func initLogger(cfg config.Config) {
    // TODO: Story 1.7 - Complete logger initialization
}
```

---

## 7. Error Handling & Exit Codes

### Exit Code Standards

```go
const (
    ExitSuccess           = 0  // All checks passed
    ExitConfigInvalid     = 1  // Configuration validation failed
    ExitSecretsInvalid    = 1  // Environment variables missing/invalid
    ExitConnectivityFail  = 1  // Cannot connect to APIs
    ExitAuthenticationFail = 1  // API authentication failed
    // Note: Balance checks do NOT cause exit (warnings only)
)
```

### Error Message Format

All error messages MUST follow this format for consistency:

```
Pre-flight check failed [Check Name]:
<Error description>

Possible causes:
1. <Cause 1>
2. <Cause 2>

Solution:
1. <Solution step 1>
2. <Solution step 2>
```

---

## 8. Testing Instructions

### Unit Tests

**Test File:** `internal/preflight/checker_test.go`

```go
package preflight_test

import (
    "context"
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"

    "github.com/marcel/bot_Abritage/internal/config"
    "github.com/marcel/bot_Abritage/internal/preflight"
)

func TestChecker_ConfigValidation_Success(t *testing.T) {
    cfg := config.Config{
        MaxTradesPerDay:      10,
        MaxAmountPerTradeUSD: 250,
        MaxTotalExposureUSD:  1000,
        Mode:                 "dry-run",
        APITimeoutSeconds:    5,
        DashboardPort:        8080,
        LogLevel:             "info",
    }

    err := config.Validate(cfg)
    assert.NoError(t, err)
}

func TestChecker_ConfigValidation_InvalidMode(t *testing.T) {
    cfg := config.Config{
        MaxTradesPerDay:      10,
        MaxAmountPerTradeUSD: 250,
        MaxTotalExposureUSD:  1000,
        Mode:                 "production", // Invalid!
        APITimeoutSeconds:    5,
    }

    err := config.Validate(cfg)
    require.Error(t, err)
    assert.Contains(t, err.Error(), "mode")
    assert.Contains(t, err.Error(), "must be one of")
}

func TestChecker_ConfigValidation_RangeError(t *testing.T) {
    cfg := config.Config{
        MaxTradesPerDay:      150, // > 100 max
        MaxAmountPerTradeUSD: 250,
        MaxTotalExposureUSD:  1000,
        Mode:                 "dry-run",
        APITimeoutSeconds:    5,
    }

    err := config.Validate(cfg)
    require.Error(t, err)
    assert.Contains(t, err.Error(), "max_trades_per_day")
    assert.Contains(t, err.Error(), "must be between 1 and 100")
}

func TestChecker_SecretsValidation_MissingKey(t *testing.T) {
    // Unset env vars for test
    t.Setenv("ASCENDEX_API_KEY", "")

    secrets, err := config.LoadSecrets()
    require.Error(t, err)
    assert.Nil(t, secrets)
    assert.Contains(t, err.Error(), "ASCENDEX_API_KEY")
}

func TestChecker_SecretsValidation_ShortToken(t *testing.T) {
    t.Setenv("ASCENDEX_API_KEY", "test_key")
    t.Setenv("ASCENDEX_API_SECRET", "test_secret")
    t.Setenv("MTPELERIN_API_KEY", "test_key")
    t.Setenv("MTPELERIN_API_SECRET", "test_secret")
    t.Setenv("BOT_AUTH_TOKEN", "short") // < 32 chars

    secrets, err := config.LoadSecrets()
    require.Error(t, err)
    assert.Nil(t, secrets)
    assert.Contains(t, err.Error(), "at least 32 characters")
}
```

### Integration Tests

**Test File:** `tests/integration/preflight_test.go`

```go
package integration_test

import (
    "context"
    "testing"
    "time"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"

    "github.com/marcel/bot_Abritage/internal/config"
    "github.com/marcel/bot_Abritage/internal/preflight"
)

func TestPreflightChecks_AllPass(t *testing.T) {
    // Requires real API credentials in .env.test
    if testing.Short() {
        t.Skip("Skipping integration test")
    }

    cfg := config.Default()
    secrets, err := config.LoadSecrets()
    require.NoError(t, err)

    checker := preflight.NewChecker(cfg, secrets)

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    err = checker.RunAll(ctx)
    assert.NoError(t, err)
}

func TestPreflightChecks_ConnectivityTimeout(t *testing.T) {
    cfg := config.Default()
    cfg.APITimeoutSeconds = 1 // Very short timeout

    secrets := &config.Secrets{
        AscendEXKey:     "test",
        AscendEXSecret:  "test",
        MtPelerinKey:    "test",
        MtPelerinSecret: "test",
        BotAuthToken:    "test_token_at_least_32_characters_long",
    }

    checker := preflight.NewChecker(cfg, secrets)

    // Use invalid API endpoint to force timeout
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    err := checker.RunAll(ctx)
    require.Error(t, err)
    assert.Contains(t, err.Error(), "connectivity")
}
```

### Manual Testing

**Test Scenario 1: All Checks Pass**

```bash
# 1. Create valid .env
cat > .env <<EOF
ASCENDEX_API_KEY=your_real_key
ASCENDEX_API_SECRET=your_real_secret
MTPELERIN_API_KEY=your_real_key
MTPELERIN_API_SECRET=your_real_secret
BOT_AUTH_TOKEN=test_token_at_least_32_characters_long
EOF

# 2. Create valid config
mkdir -p ~/.bot-abritage
cat > ~/.bot-abritage/config.yaml <<EOF
max_trades_per_day: 10
max_amount_per_trade_usd: 250
max_total_exposure_usd: 1000
mode: "dry-run"
api_timeout_seconds: 5
dashboard_port: 8080
log_level: "info"
EOF

# 3. Run bot
./bot

# Expected output:
# ═══════════════════════════════════════════════════════
#   bot_Abritage - Pre-flight Checks
# ═══════════════════════════════════════════════════════
#
# [1/5] Validating configuration...
#   ✓ Config file valid
#   ✓ Mode: dry-run
#   ✓ Max trades/day: 10
#   ✓ Max amount/trade: $250
#   ✓ Max total exposure: $1000
#
# [2/5] Validating environment variables...
#   ✓ ASCENDEX_API_KEY: abcd...xyz
#   ✓ ASCENDEX_API_SECRET: ****
#   ...
#
# [3/5] Testing API connectivity...
#   ✓ AscendEX API connectivity OK (latency: 125ms)
#   ✓ Mt Pelerin API connectivity OK (latency: 98ms)
#
# [4/5] Testing API authentication...
#   ✓ AscendEX authentication OK
#   ✓ Mt Pelerin authentication OK
#
# [5/5] Checking exchange balances...
#   ✓ AscendEX balance OK (500.00 USDT available)
#   ✓ Mt Pelerin balance OK (300.00 USDT available)
#
# ═══════════════════════════════════════════════════════
#   ✓ All pre-flight checks passed (2.34s)
# ═══════════════════════════════════════════════════════
```

**Test Scenario 2: Invalid Configuration**

```bash
# Create invalid config (mode = "production")
cat > ~/.bot-abritage/config.yaml <<EOF
max_trades_per_day: 10
mode: "production"
EOF

./bot

# Expected output:
# [1/5] Validating configuration...
#
# ═══════════════════════════════════════════════════════
#   ✗ Pre-flight check failed [Configuration Validation]
# ═══════════════════════════════════════════════════════
#
# Error: config validation failed [mode]: must be one of: dry-run, paper, live (value: production)
#
# Startup aborted due to pre-flight check failure.
# (exit code 1)
```

**Test Scenario 3: Missing Secrets**

```bash
# Remove API key
unset ASCENDEX_API_KEY

./bot

# Expected output:
# Error loading secrets: missing required environment variables: ASCENDEX_API_KEY
# (exit code 1)
```

**Test Scenario 4: Connectivity Failure**

```bash
# Disconnect internet or use firewall to block API requests

./bot

# Expected output:
# [3/5] Testing API connectivity...
#
# ═══════════════════════════════════════════════════════
#   ✗ Pre-flight check failed [API Connectivity]
# ═══════════════════════════════════════════════════════
#
# Error: cannot connect to AscendEX API (timeout 5s): context deadline exceeded
#
# Possible causes:
# 1. No internet connection
# 2. Exchange API is down
# ...
```

**Test Scenario 5: Low Balance Warning**

```bash
# Use test account with low balance

./bot

# Expected output:
# [5/5] Checking exchange balances...
#   ✓ AscendEX balance OK (500.00 USDT available)
#   ⚠ WARNING: Low balance on Mt Pelerin (50 USDT available, 200 USDT recommended)
#
# Note: Trading will continue, but consider depositing more funds for optimal operation.
#
# ═══════════════════════════════════════════════════════
#   ✓ All pre-flight checks passed (2.45s)
# ═══════════════════════════════════════════════════════
# (Bot starts normally)
```

---

## 9. Validation Checklist

Before marking Story 1.6 as COMPLETE, verify ALL of the following:

### Implementation Validation
- [ ] `internal/config/validator.go` exists with comprehensive validation
- [ ] `internal/config/secrets.go` exists with env var loading
- [ ] `internal/exchanges/connectivity.go` exists with connectivity tests
- [ ] `internal/exchanges/ascendex/client.go` exists with auth test
- [ ] `internal/exchanges/mtpelerin/client.go` exists with auth test
- [ ] `internal/preflight/checker.go` exists with complete orchestration
- [ ] `cmd/bot/main.go` calls pre-flight checks before starting daemon

### Configuration Validation Tests
- [ ] Valid config passes validation
- [ ] Invalid mode rejected (not in: dry-run, paper, live)
- [ ] Out-of-range values rejected (trades, amounts, timeouts)
- [ ] Business rule validated (max_amount <= max_exposure)
- [ ] Error messages are clear and actionable

### Secrets Validation Tests
- [ ] Missing ASCENDEX_API_KEY causes exit code 1
- [ ] Missing MTPELERIN_API_KEY causes exit code 1
- [ ] Missing BOT_AUTH_TOKEN causes exit code 1
- [ ] Short BOT_AUTH_TOKEN (<32 chars) rejected
- [ ] Secrets are masked in logs (show first 4 + last 4 only)
- [ ] Optional secrets (Telegram) don't block startup

### API Connectivity Tests
- [ ] AscendEX connectivity test succeeds with valid internet
- [ ] Mt Pelerin connectivity test succeeds with valid internet
- [ ] Timeout after 5 seconds (configurable)
- [ ] Clear error message on connectivity failure
- [ ] Latency logged in milliseconds

### API Authentication Tests
- [ ] Invalid API key causes exit code 1
- [ ] Invalid API secret causes exit code 1
- [ ] Valid credentials pass authentication
- [ ] Authentication uses read-only endpoints
- [ ] Clear error message distinguishes auth vs connectivity

### Balance Check Tests
- [ ] Balance >= 200 USDT shows "OK" status
- [ ] Balance 50-199 USDT shows "WARNING" (but continues)
- [ ] Balance < 50 USDT shows "CRITICAL" (but continues)
- [ ] Balance check errors logged but don't block startup
- [ ] Available balance used (not total or frozen)

### Error Handling Tests
- [ ] All errors exit with code 1 (except balance warnings)
- [ ] Error messages follow standardized format
- [ ] Errors include actionable solutions
- [ ] Structured logs created for all failures
- [ ] Startup aborts immediately on first failure

### Success Path Tests
- [ ] All 5 checks execute in correct order
- [ ] Success message printed: "✓ All pre-flight checks passed"
- [ ] Elapsed time displayed
- [ ] Bot transitions to RUNNING state
- [ ] Dashboard URL displayed

### Integration Tests
- [ ] Pre-flight checks run before daemon starts
- [ ] 30-second timeout for entire pre-flight sequence
- [ ] Context cancellation handled gracefully
- [ ] Manual testing scenarios all pass

---

## 10. Common Pitfalls & How to Avoid Them

### Pitfall 1: Forgetting to Validate Business Rules
**Problem:** Validating individual fields but not cross-field rules
**Impact:** Invalid configurations like max_amount > max_exposure pass validation
**Solution:** Add business rule checks after field validation

### Pitfall 2: Blocking Startup on Balance Warnings
**Problem:** Treating low balance as fatal error
**Impact:** Bot cannot start even in dry-run mode with low balance
**Solution:** Balance checks warn but never fail startup

### Pitfall 3: Exposing Secrets in Error Messages
**Problem:** Including full API keys in error messages
**Impact:** Secrets leak to logs and stdout
**Solution:** Always mask secrets - show first 4 + last 4 chars only

### Pitfall 4: No Timeout on API Calls
**Problem:** Pre-flight checks hang forever on network issues
**Impact:** Bot startup stuck indefinitely
**Solution:** Use context.WithTimeout for all API calls

### Pitfall 5: Using Modifying API Endpoints
**Problem:** Authentication test creates/deletes resources
**Impact:** Side effects during startup validation
**Solution:** Only use read-only GET endpoints for tests

### Pitfall 6: Unclear Error Messages
**Problem:** Error: "invalid config"
**Impact:** User doesn't know what to fix
**Solution:** Always include field name, current value, and expected range

### Pitfall 7: Not Testing Connectivity Before Auth
**Problem:** Authentication failure might be connectivity issue
**Impact:** Misleading error messages
**Solution:** Run connectivity check before authentication check

---

## 11. Success Criteria Summary

**Story 1.6 is COMPLETE when:**

1. ✅ All 5 pre-flight checks implemented in correct order
2. ✅ Configuration validation rejects invalid values with clear messages
3. ✅ Environment variable validation ensures all secrets present
4. ✅ API connectivity tests work for both exchanges
5. ✅ API authentication tests verify credentials
6. ✅ Balance checks warn on low funds but don't block startup
7. ✅ All checks exit with code 1 on failure (except balance warnings)
8. ✅ Success message printed when all checks pass
9. ✅ Secrets masked in all output and logs
10. ✅ Pre-flight checks integrated into bot daemon startup

**Developer has VALIDATED STARTUP READINESS before proceeding to Story 2.1 (Daemon Lifecycle).**

---

## 12. Next Steps

After completing Story 1.6, proceed to:

**Story 2.1: Daemon Lifecycle & State Management**
- Implement bot daemon with RUNNING/PAUSED/SAFE/ERROR states
- PID file management
- Heartbeat mechanism
- State persistence in PostgreSQL

---

## 13. References

**Epic & Story Source:**
- epics.md lines 644-683 (Story 1.6 definition)

**Architecture References:**
- ARCH-3: CLI Framework (Cobra + Viper for config)
- ARCH-9: Exchange API Clients (AscendEX, Mt Pelerin)
- ARCH-10: Secrets Management (godotenv, env vars)

**Functional Requirements:**
- FR6: Pre-flight checks validation

**Non-Functional Requirements:**
- NFR-INT-1: Respect rate limits (20 req/sec AscendEX, 5 req/sec Mt Pelerin)
- NFR-INT-2: Safe mode on API failures >20%
- NFR-INT-3: Validate API response schemas
- NFR-SEC-1: API keys in env vars ONLY
- NFR-PERF-4: API timeout 5s

**Project Context:**
- Error handling: Always wrap errors with context
- Context propagation: All I/O requires context.WithTimeout
- Secrets handling: Mask in logs, never expose

**External Documentation:**
- [AscendEX API Documentation](https://ascendex.github.io/ascendex-pro-api/#ascendex-pro-api-documentation)
- [Mt Pelerin API Documentation](https://developers.mtpelerin.com/)
- [godotenv Documentation](https://github.com/joho/godotenv)

---

**END OF STORY 1.6 DEVELOPER GUIDE**
