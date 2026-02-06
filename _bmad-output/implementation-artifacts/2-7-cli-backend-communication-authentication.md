# Story 2.7: CLI-Backend Communication & Authentication

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want secure communication between CLI and backend daemon,
So that only authorized commands can control the bot.

## Acceptance Criteria

**Given** bot is installed
**When** I run `botctl init`
**Then** a 32-character auth token is generated and saved

**Given** daemon is running
**When** CLI sends command
**Then** auth token is included in HTTP header

**Given** invalid token is sent
**When** daemon receives request
**Then** returns 401 Unauthorized

**Given** daemon starts
**When** it binds to HTTP port
**Then** ONLY binds to 127.0.0.1:8080

## Tasks / Subtasks

- [ ] Generate secure authentication token (AC: #1)
  - [ ] Create token generation utility (32-char random hex)
  - [ ] Use Go crypto/rand for cryptographic randomness
  - [ ] Implement fallback token generation if crypto fails
  - [ ] Validate token length (minimum 32 characters)
  - [ ] Create token verification utility

- [ ] Implement token storage and retrieval (AC: #1)
  - [ ] Create ~/.bot-abritage directory if not exists
  - [ ] Save token to ~/.bot-abritage/token file
  - [ ] Set file permissions to 0600 (read/write owner only)
  - [ ] Implement token loading from file
  - [ ] Handle missing token file gracefully
  - [ ] Validate token format on load

- [ ] Integrate token generation in `botctl init` (AC: #1)
  - [ ] Add token generation to init command
  - [ ] Check if token already exists (skip if present)
  - [ ] Display masked token on generation (first 6 + last 6 chars)
  - [ ] Log token generation event
  - [ ] Provide token regeneration option (--force flag)

- [ ] Create HTTP client with authentication (AC: #2)
  - [ ] Create internal/api/client.go package
  - [ ] Implement NewClient(baseURL, token) constructor
  - [ ] Add X-Bot-Auth-Token header to all requests
  - [ ] Implement request retry logic (max 3 attempts)
  - [ ] Add 5-second timeout for all requests
  - [ ] Handle connection refused errors gracefully

- [ ] Implement authentication middleware (AC: #3)
  - [ ] Create internal/api/middleware/auth.go
  - [ ] Implement AuthMiddleware(expectedToken) function
  - [ ] Validate X-Bot-Auth-Token header presence
  - [ ] Compare token with stored token (constant-time comparison)
  - [ ] Return 401 Unauthorized for invalid/missing tokens
  - [ ] Log authentication failures with masked token
  - [ ] Add rate limiting for failed auth attempts (10/minute)

- [ ] Implement localhost-only binding (AC: #4)
  - [ ] Create internal/api/server.go package
  - [ ] Implement NewServer(addr) constructor with validation
  - [ ] Validate bind address is 127.0.0.1 or localhost
  - [ ] Reject startup if bind address is 0.0.0.0 or :8080
  - [ ] Return error if invalid bind address detected
  - [ ] Log bind address on startup (security audit)
  - [ ] Add integration test for bind address validation

- [ ] Integrate authentication in API router (AC: #2, #3)
  - [ ] Update internal/api/router.go
  - [ ] Load auth token from ~/.bot-abritage/token
  - [ ] Apply AuthMiddleware to all protected routes
  - [ ] Exclude /health endpoint from authentication
  - [ ] Add authentication test endpoints
  - [ ] Document authenticated vs public routes

- [ ] Create CLI commands with authenticated requests (AC: #2)
  - [ ] Update cmd/botctl commands to use authenticated client
  - [ ] Load token in PersistentPreRun (once per command)
  - [ ] Handle 401 errors with helpful error messages
  - [ ] Suggest `botctl init` if token missing
  - [ ] Add --token flag for manual token override
  - [ ] Test all commands require valid token

- [ ] Implement token rotation mechanism
  - [ ] Create `botctl token rotate` command
  - [ ] Generate new token
  - [ ] Save to ~/.bot-abritage/token
  - [ ] Send SIGHUP to daemon for reload
  - [ ] Verify new token works
  - [ ] Log token rotation event (timestamp only, no values)

- [ ] Add comprehensive error handling
  - [ ] Handle missing token file (suggest init)
  - [ ] Handle invalid token format (suggest regenerate)
  - [ ] Handle 401 Unauthorized (suggest token check)
  - [ ] Handle connection refused (suggest daemon status)
  - [ ] Handle timeout errors (suggest network check)
  - [ ] Provide actionable error messages for users

- [ ] Create unit tests for authentication
  - [ ] Test token generation (length, randomness, uniqueness)
  - [ ] Test token storage and retrieval
  - [ ] Test token validation (valid/invalid/malformed)
  - [ ] Test constant-time comparison
  - [ ] Test AuthMiddleware with various tokens
  - [ ] Test 401 responses for invalid tokens
  - [ ] Test rate limiting for failed attempts

- [ ] Create integration tests for CLI-Backend communication
  - [ ] Test full init flow (token generation + storage)
  - [ ] Test authenticated CLI command execution
  - [ ] Test rejection of unauthenticated requests
  - [ ] Test localhost-only binding enforcement
  - [ ] Test bind address validation (reject 0.0.0.0)
  - [ ] Test token rotation flow
  - [ ] Test concurrent authenticated requests

- [ ] Update documentation
  - [ ] Document authentication architecture
  - [ ] Add security considerations section
  - [ ] Document token storage location and permissions
  - [ ] Add troubleshooting guide for auth issues
  - [ ] Document token rotation procedure
  - [ ] Add examples of authenticated API calls

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements CLI-Backend authentication architecture:
- **FR54:** System communicates via HTTP API (localhost:PORT, token auth)
- **FR55:** System refuses non-localhost connections (bind 127.0.0.1 only)
- **FR56:** User authenticates CLI→Backend via generated token
- **NFR-SEC-2:** Token auth ≥32 chars random for CLI-Backend
- **NFR-SEC-4:** Bind 127.0.0.1 only (NEVER 0.0.0.0)
- **ARCH-9:** Token Static Auth (≥32 chars random, .env, HTTP Header validation)

See: `_bmad-output/planning-artifacts/epics.md` lines 917-943 for complete requirements.

### Authentication Token Generation

**Token Requirements (NFR-SEC-2, ARCH-9):**

- **Length:** Minimum 32 characters (64 hex chars = 256 bits entropy)
- **Randomness:** Cryptographically secure (crypto/rand)
- **Format:** Hexadecimal encoding (no special chars for CLI compatibility)
- **Storage:** `~/.bot-abritage/token` with permissions 0600
- **Scope:** Single-purpose token (CLI-Backend auth only)
- **Lifetime:** No expiration in MVP (manual rotation via CLI)

**Token Generation Implementation:**

```go
// pkg/auth/token.go

package auth

import (
	"crypto/rand"
	"encoding/hex"
	"fmt"
	"os"
	"path/filepath"
)

const (
	// TokenLength is the minimum required token length in bytes.
	// 32 bytes = 64 hex characters = 256 bits of entropy.
	TokenLength = 32

	// TokenFileName is the name of the token file.
	TokenFileName = "token"

	// TokenFilePermissions are the file permissions for the token file.
	// 0600 = read/write for owner only (security requirement).
	TokenFilePermissions = 0600
)

// GenerateToken generates a cryptographically secure random token.
// Returns a 64-character hexadecimal string (32 bytes of randomness).
func GenerateToken() (string, error) {
	// Allocate buffer for random bytes
	bytes := make([]byte, TokenLength)

	// Read cryptographically secure random bytes
	if _, err := rand.Read(bytes); err != nil {
		return "", fmt.Errorf("generating random token: %w", err)
	}

	// Encode as hexadecimal string (64 chars)
	token := hex.EncodeToString(bytes)

	return token, nil
}

// ValidateToken checks if a token meets security requirements.
func ValidateToken(token string) error {
	if len(token) < TokenLength*2 { // *2 because hex encoding
		return fmt.Errorf("token too short: %d chars (minimum: %d)", len(token), TokenLength*2)
	}

	// Verify token is valid hexadecimal
	if _, err := hex.DecodeString(token); err != nil {
		return fmt.Errorf("token must be hexadecimal: %w", err)
	}

	return nil
}

// SaveToken saves a token to the specified file path with secure permissions.
func SaveToken(token, filePath string) error {
	// Validate token before saving
	if err := ValidateToken(token); err != nil {
		return fmt.Errorf("invalid token: %w", err)
	}

	// Create parent directory if not exists
	dir := filepath.Dir(filePath)
	if err := os.MkdirAll(dir, 0700); err != nil {
		return fmt.Errorf("creating token directory: %w", err)
	}

	// Write token to file with secure permissions (0600)
	if err := os.WriteFile(filePath, []byte(token), TokenFilePermissions); err != nil {
		return fmt.Errorf("writing token file: %w", err)
	}

	return nil
}

// LoadToken loads a token from the specified file path.
func LoadToken(filePath string) (string, error) {
	// Read token file
	data, err := os.ReadFile(filePath)
	if err != nil {
		if os.IsNotExist(err) {
			return "", fmt.Errorf("token file not found: %s (run 'botctl init' to generate)", filePath)
		}
		return "", fmt.Errorf("reading token file: %w", err)
	}

	// Convert to string and trim whitespace
	token := string(data)
	token = filepath.Clean(token) // Remove any newlines/spaces

	// Validate token format
	if err := ValidateToken(token); err != nil {
		return "", fmt.Errorf("invalid token format: %w", err)
	}

	return token, nil
}

// GetTokenPath returns the default token file path.
// Default: ~/.bot-abritage/token
func GetTokenPath() (string, error) {
	homeDir, err := os.UserHomeDir()
	if err != nil {
		return "", fmt.Errorf("getting home directory: %w", err)
	}

	return filepath.Join(homeDir, ".bot-abritage", TokenFileName), nil
}

// MaskToken masks a token for safe logging.
// Shows first 6 and last 6 characters: "abc123***xyz789"
func MaskToken(token string) string {
	if token == "" {
		return "[empty]"
	}
	if len(token) <= 12 {
		return "***"
	}
	return token[:6] + "***" + token[len(token)-6:]
}
```

**Unit Tests: pkg/auth/token_test.go**

```go
package auth

import (
	"os"
	"path/filepath"
	"strings"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestGenerateToken(t *testing.T) {
	// Generate multiple tokens
	tokens := make(map[string]bool)
	for i := 0; i < 100; i++ {
		token, err := GenerateToken()
		require.NoError(t, err)

		// Verify length (64 hex chars = 32 bytes)
		assert.Equal(t, 64, len(token))

		// Verify hexadecimal format
		assert.Regexp(t, "^[0-9a-f]{64}$", token)

		// Verify uniqueness (no duplicates)
		assert.False(t, tokens[token], "duplicate token generated")
		tokens[token] = true
	}
}

func TestValidateToken(t *testing.T) {
	tests := []struct {
		name    string
		token   string
		wantErr bool
		errMsg  string
	}{
		{
			name:    "valid token",
			token:   strings.Repeat("a", 64),
			wantErr: false,
		},
		{
			name:    "too short",
			token:   "short",
			wantErr: true,
			errMsg:  "token too short",
		},
		{
			name:    "invalid hex",
			token:   strings.Repeat("z", 64),
			wantErr: true,
			errMsg:  "token must be hexadecimal",
		},
		{
			name:    "empty token",
			token:   "",
			wantErr: true,
			errMsg:  "token too short",
		},
		{
			name:    "exactly 64 chars",
			token:   "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
			wantErr: false,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := ValidateToken(tt.token)
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), tt.errMsg)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestSaveAndLoadToken(t *testing.T) {
	// Create temp directory
	tmpDir := t.TempDir()
	tokenPath := filepath.Join(tmpDir, "token")

	// Generate token
	token, err := GenerateToken()
	require.NoError(t, err)

	// Save token
	err = SaveToken(token, tokenPath)
	require.NoError(t, err)

	// Verify file exists with correct permissions
	info, err := os.Stat(tokenPath)
	require.NoError(t, err)
	assert.Equal(t, os.FileMode(0600), info.Mode().Perm())

	// Load token
	loadedToken, err := LoadToken(tokenPath)
	require.NoError(t, err)
	assert.Equal(t, token, loadedToken)
}

func TestLoadToken_NotFound(t *testing.T) {
	_, err := LoadToken("/nonexistent/path/token")
	require.Error(t, err)
	assert.Contains(t, err.Error(), "token file not found")
	assert.Contains(t, err.Error(), "run 'botctl init'")
}

func TestMaskToken(t *testing.T) {
	tests := []struct {
		name   string
		token  string
		want   string
	}{
		{
			name:  "normal token",
			token: "abcdef123456789012345678901234567890123456789012345678901234",
			want:  "abcdef***901234",
		},
		{
			name:  "short token",
			token: "short",
			want:  "***",
		},
		{
			name:  "empty token",
			token: "",
			want:  "[empty]",
		},
		{
			name:  "exactly 12 chars",
			token: "abcdef123456",
			want:  "***",
		},
		{
			name:  "13 chars",
			token: "abcdef1234567",
			want:  "abcdef***234567",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := MaskToken(tt.token)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestGetTokenPath(t *testing.T) {
	path, err := GetTokenPath()
	require.NoError(t, err)

	// Verify path format
	assert.Contains(t, path, ".bot-abritage")
	assert.Contains(t, path, "token")

	// Verify path is absolute
	assert.True(t, filepath.IsAbs(path))
}
```

### CLI Token Integration (botctl init)

**Update cmd/botctl/commands/init.go:**

```go
package commands

import (
	"fmt"
	"os"

	"github.com/rs/zerolog/log"
	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/pkg/auth"
	"github.com/marcel/bot_Abritage/internal/config"
)

var (
	forceTokenRegeneration bool
)

var InitCmd = &cobra.Command{
	Use:   "init",
	Short: "Initialize bot_Abritage configuration and authentication",
	Long: `Initialize bot_Abritage configuration files and generate authentication token.

This command:
1. Creates ~/.bot-abritage directory
2. Generates authentication token (if not exists)
3. Creates default configuration file (if not exists)
4. Validates environment variables

Run this command once after installation.`,
	RunE: runInit,
}

func init() {
	InitCmd.Flags().BoolVar(&forceTokenRegeneration, "force", false, "Force token regeneration (overwrites existing)")
}

func runInit(cmd *cobra.Command, args []string) error {
	log.Info().Msg("initializing bot_Abritage...")

	// Step 1: Get token path
	tokenPath, err := auth.GetTokenPath()
	if err != nil {
		return fmt.Errorf("getting token path: %w", err)
	}

	// Step 2: Check if token exists
	tokenExists := false
	if _, err := os.Stat(tokenPath); err == nil {
		tokenExists = true
	}

	// Step 3: Generate or skip token
	if tokenExists && !forceTokenRegeneration {
		log.Info().Str("token_path", tokenPath).Msg("authentication token already exists (use --force to regenerate)")
	} else {
		// Generate new token
		token, err := auth.GenerateToken()
		if err != nil {
			return fmt.Errorf("generating token: %w", err)
		}

		// Save token to file
		if err := auth.SaveToken(token, tokenPath); err != nil {
			return fmt.Errorf("saving token: %w", err)
		}

		// Log success with masked token
		log.Info().
			Str("token_path", tokenPath).
			Str("token_preview", auth.MaskToken(token)).
			Msg("authentication token generated successfully")

		if forceTokenRegeneration {
			fmt.Println("⚠️  Token regenerated. Restart daemon for changes to take effect:")
			fmt.Println("   botctl stop && botctl start")
		}
	}

	// Step 4: Create default configuration if not exists
	configPath := config.GetDefaultConfigPath()
	if _, err := os.Stat(configPath); os.IsNotExist(err) {
		if err := config.CreateDefaultConfig(configPath); err != nil {
			return fmt.Errorf("creating default config: %w", err)
		}
		log.Info().Str("config_path", configPath).Msg("default configuration created")
	} else {
		log.Info().Str("config_path", configPath).Msg("configuration file already exists")
	}

	// Step 5: Validate environment variables
	log.Info().Msg("validating environment variables...")
	if err := config.ValidateEnvironment(); err != nil {
		log.Warn().Err(err).Msg("environment validation failed")
		fmt.Println("\n⚠️  Warning: Some environment variables are missing.")
		fmt.Println("   Create .env file and configure API credentials:")
		fmt.Println("   cp .env.example .env && vim .env")
		fmt.Println()
		fmt.Println("   Required variables:")
		fmt.Println("   - ASCENDEX_API_KEY")
		fmt.Println("   - ASCENDEX_API_SECRET")
		fmt.Println("   - MTPELERIN_API_KEY")
		fmt.Println("   - MTPELERIN_API_SECRET")
		fmt.Println("   - TELEGRAM_BOT_TOKEN")
		fmt.Println()
	} else {
		log.Info().Msg("environment variables validated successfully")
	}

	// Success message
	fmt.Println()
	fmt.Println("✅ bot_Abritage initialized successfully!")
	fmt.Println()
	fmt.Println("Next steps:")
	fmt.Println("1. Configure API credentials in .env file")
	fmt.Println("2. Review configuration: cat ~/.bot-abritage/config.yaml")
	fmt.Println("3. Start daemon: botctl start")
	fmt.Println()

	return nil
}
```

### HTTP Client with Authentication

**Create internal/api/client.go:**

```go
package api

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"time"

	"github.com/rs/zerolog/log"
	"github.com/marcel/bot_Abritage/pkg/auth"
)

const (
	// DefaultTimeout is the default HTTP client timeout.
	DefaultTimeout = 5 * time.Second

	// MaxRetries is the maximum number of retry attempts.
	MaxRetries = 3

	// AuthHeaderName is the HTTP header name for authentication token.
	AuthHeaderName = "X-Bot-Auth-Token"
)

// Client is an authenticated HTTP client for CLI-Backend communication.
type Client struct {
	baseURL    string
	token      string
	httpClient *http.Client
}

// NewClient creates a new authenticated HTTP client.
func NewClient(baseURL, token string) (*Client, error) {
	// Validate token
	if err := auth.ValidateToken(token); err != nil {
		return nil, fmt.Errorf("invalid authentication token: %w", err)
	}

	return &Client{
		baseURL: baseURL,
		token:   token,
		httpClient: &http.Client{
			Timeout: DefaultTimeout,
		},
	}, nil
}

// NewClientFromFile creates a client with token loaded from file.
func NewClientFromFile(baseURL string) (*Client, error) {
	// Load token from default path
	tokenPath, err := auth.GetTokenPath()
	if err != nil {
		return nil, fmt.Errorf("getting token path: %w", err)
	}

	token, err := auth.LoadToken(tokenPath)
	if err != nil {
		return nil, fmt.Errorf("loading token: %w", err)
	}

	return NewClient(baseURL, token)
}

// Do executes an HTTP request with authentication and retry logic.
func (c *Client) Do(ctx context.Context, method, path string, body interface{}) (*http.Response, error) {
	var lastErr error

	for attempt := 1; attempt <= MaxRetries; attempt++ {
		resp, err := c.doRequest(ctx, method, path, body)
		if err == nil {
			return resp, nil
		}

		lastErr = err
		log.Warn().
			Err(err).
			Int("attempt", attempt).
			Int("max_retries", MaxRetries).
			Msg("request failed, retrying")

		// Exponential backoff: 100ms, 200ms, 400ms
		backoff := time.Duration(100*attempt) * time.Millisecond
		time.Sleep(backoff)
	}

	return nil, fmt.Errorf("request failed after %d attempts: %w", MaxRetries, lastErr)
}

// doRequest executes a single HTTP request with authentication.
func (c *Client) doRequest(ctx context.Context, method, path string, body interface{}) (*http.Response, error) {
	// Build full URL
	url := c.baseURL + path

	// Serialize body if present
	var bodyReader io.Reader
	if body != nil {
		jsonBody, err := json.Marshal(body)
		if err != nil {
			return nil, fmt.Errorf("serializing request body: %w", err)
		}
		bodyReader = bytes.NewReader(jsonBody)
	}

	// Create request
	req, err := http.NewRequestWithContext(ctx, method, url, bodyReader)
	if err != nil {
		return nil, fmt.Errorf("creating request: %w", err)
	}

	// Add authentication header
	req.Header.Set(AuthHeaderName, c.token)

	// Add content type if body present
	if body != nil {
		req.Header.Set("Content-Type", "application/json")
	}

	// Execute request
	resp, err := c.httpClient.Do(req)
	if err != nil {
		return nil, fmt.Errorf("executing request: %w", err)
	}

	// Check for authentication error
	if resp.StatusCode == http.StatusUnauthorized {
		resp.Body.Close()
		return nil, fmt.Errorf("authentication failed (401 Unauthorized): check token with 'botctl init --force'")
	}

	return resp, nil
}

// Get executes a GET request.
func (c *Client) Get(ctx context.Context, path string) (*http.Response, error) {
	return c.Do(ctx, http.MethodGet, path, nil)
}

// Post executes a POST request.
func (c *Client) Post(ctx context.Context, path string, body interface{}) (*http.Response, error) {
	return c.Do(ctx, http.MethodPost, path, body)
}

// DecodeJSON decodes JSON response body into target struct.
func DecodeJSON(resp *http.Response, target interface{}) error {
	defer resp.Body.Close()

	if err := json.NewDecoder(resp.Body).Decode(target); err != nil {
		return fmt.Errorf("decoding JSON response: %w", err)
	}

	return nil
}
```

### Authentication Middleware

**Create internal/api/middleware/auth.go:**

```go
package middleware

import (
	"crypto/subtle"
	"net/http"
	"sync"
	"time"

	"github.com/rs/zerolog/log"
	"github.com/marcel/bot_Abritage/pkg/auth"
)

const (
	// AuthHeaderName is the HTTP header name for authentication token.
	AuthHeaderName = "X-Bot-Auth-Token"

	// MaxFailedAttemptsPerMinute is the rate limit for failed auth attempts.
	MaxFailedAttemptsPerMinute = 10
)

// rateLimiter tracks failed authentication attempts per IP.
type rateLimiter struct {
	mu       sync.Mutex
	attempts map[string][]time.Time
}

var limiter = &rateLimiter{
	attempts: make(map[string][]time.Time),
}

// AuthMiddleware creates an authentication middleware handler.
// Returns 401 Unauthorized if token is invalid or missing.
func AuthMiddleware(expectedToken string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			// Extract token from header
			providedToken := r.Header.Get(AuthHeaderName)

			// Check if token is present
			if providedToken == "" {
				log.Warn().
					Str("remote_addr", r.RemoteAddr).
					Str("path", r.URL.Path).
					Msg("authentication failed: missing token")

				http.Error(w, `{"error":"missing authentication token"}`, http.StatusUnauthorized)
				return
			}

			// Constant-time comparison (prevents timing attacks)
			if !constantTimeEqual(providedToken, expectedToken) {
				// Rate limiting for failed attempts
				if limiter.isRateLimited(r.RemoteAddr) {
					log.Warn().
						Str("remote_addr", r.RemoteAddr).
						Str("token", auth.MaskToken(providedToken)).
						Msg("authentication failed: rate limited")

					http.Error(w, `{"error":"too many failed authentication attempts"}`, http.StatusTooManyRequests)
					return
				}

				// Record failed attempt
				limiter.recordAttempt(r.RemoteAddr)

				log.Warn().
					Str("remote_addr", r.RemoteAddr).
					Str("path", r.URL.Path).
					Str("token", auth.MaskToken(providedToken)).
					Msg("authentication failed: invalid token")

				http.Error(w, `{"error":"invalid authentication token"}`, http.StatusUnauthorized)
				return
			}

			// Authentication successful
			log.Debug().
				Str("remote_addr", r.RemoteAddr).
				Str("path", r.URL.Path).
				Msg("authentication successful")

			next.ServeHTTP(w, r)
		})
	}
}

// constantTimeEqual performs constant-time string comparison.
// Prevents timing attacks that could leak token information.
func constantTimeEqual(a, b string) bool {
	return subtle.ConstantTimeCompare([]byte(a), []byte(b)) == 1
}

// isRateLimited checks if an IP has exceeded the rate limit.
func (rl *rateLimiter) isRateLimited(ip string) bool {
	rl.mu.Lock()
	defer rl.mu.Unlock()

	attempts, exists := rl.attempts[ip]
	if !exists {
		return false
	}

	// Clean up old attempts (older than 1 minute)
	now := time.Now()
	cutoff := now.Add(-1 * time.Minute)
	var recentAttempts []time.Time
	for _, t := range attempts {
		if t.After(cutoff) {
			recentAttempts = append(recentAttempts, t)
		}
	}
	rl.attempts[ip] = recentAttempts

	// Check if rate limit exceeded
	return len(recentAttempts) >= MaxFailedAttemptsPerMinute
}

// recordAttempt records a failed authentication attempt.
func (rl *rateLimiter) recordAttempt(ip string) {
	rl.mu.Lock()
	defer rl.mu.Unlock()

	rl.attempts[ip] = append(rl.attempts[ip], time.Now())
}
```

**Unit Tests: internal/api/middleware/auth_test.go**

```go
package middleware

import (
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
)

func TestAuthMiddleware_ValidToken(t *testing.T) {
	expectedToken := strings.Repeat("a", 64)

	// Create middleware
	handler := AuthMiddleware(expectedToken)(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		w.Write([]byte("success"))
	}))

	// Create request with valid token
	req := httptest.NewRequest(http.MethodGet, "/test", nil)
	req.Header.Set(AuthHeaderName, expectedToken)

	rec := httptest.NewRecorder()
	handler.ServeHTTP(rec, req)

	// Verify success
	assert.Equal(t, http.StatusOK, rec.Code)
	assert.Equal(t, "success", rec.Body.String())
}

func TestAuthMiddleware_MissingToken(t *testing.T) {
	expectedToken := strings.Repeat("a", 64)

	handler := AuthMiddleware(expectedToken)(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		t.Fatal("handler should not be called")
	}))

	// Create request without token
	req := httptest.NewRequest(http.MethodGet, "/test", nil)
	rec := httptest.NewRecorder()
	handler.ServeHTTP(rec, req)

	// Verify 401
	assert.Equal(t, http.StatusUnauthorized, rec.Code)
	assert.Contains(t, rec.Body.String(), "missing authentication token")
}

func TestAuthMiddleware_InvalidToken(t *testing.T) {
	expectedToken := strings.Repeat("a", 64)
	invalidToken := strings.Repeat("b", 64)

	handler := AuthMiddleware(expectedToken)(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		t.Fatal("handler should not be called")
	}))

	// Create request with invalid token
	req := httptest.NewRequest(http.MethodGet, "/test", nil)
	req.Header.Set(AuthHeaderName, invalidToken)
	rec := httptest.NewRecorder()
	handler.ServeHTTP(rec, req)

	// Verify 401
	assert.Equal(t, http.StatusUnauthorized, rec.Code)
	assert.Contains(t, rec.Body.String(), "invalid authentication token")
}

func TestAuthMiddleware_RateLimit(t *testing.T) {
	expectedToken := strings.Repeat("a", 64)
	invalidToken := strings.Repeat("b", 64)

	handler := AuthMiddleware(expectedToken)(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		t.Fatal("handler should not be called")
	}))

	// Send MaxFailedAttemptsPerMinute failed requests
	for i := 0; i < MaxFailedAttemptsPerMinute; i++ {
		req := httptest.NewRequest(http.MethodGet, "/test", nil)
		req.Header.Set(AuthHeaderName, invalidToken)
		req.RemoteAddr = "192.168.1.1:12345"
		rec := httptest.NewRecorder()
		handler.ServeHTTP(rec, req)
		assert.Equal(t, http.StatusUnauthorized, rec.Code)
	}

	// Next request should be rate limited
	req := httptest.NewRequest(http.MethodGet, "/test", nil)
	req.Header.Set(AuthHeaderName, invalidToken)
	req.RemoteAddr = "192.168.1.1:12345"
	rec := httptest.NewRecorder()
	handler.ServeHTTP(rec, req)

	assert.Equal(t, http.StatusTooManyRequests, rec.Code)
	assert.Contains(t, rec.Body.String(), "too many failed authentication attempts")
}

func TestConstantTimeEqual(t *testing.T) {
	tests := []struct {
		name string
		a    string
		b    string
		want bool
	}{
		{"equal strings", "abc123", "abc123", true},
		{"different strings", "abc123", "xyz789", false},
		{"different lengths", "abc", "abcdef", false},
		{"empty strings", "", "", true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := constantTimeEqual(tt.a, tt.b)
			assert.Equal(t, tt.want, got)
		})
	}
}

func TestRateLimiter_Cleanup(t *testing.T) {
	rl := &rateLimiter{
		attempts: make(map[string][]time.Time),
	}

	// Add old attempts (older than 1 minute)
	ip := "192.168.1.1"
	rl.attempts[ip] = []time.Time{
		time.Now().Add(-2 * time.Minute),
		time.Now().Add(-90 * time.Second),
	}

	// Check rate limit (should clean up old attempts)
	assert.False(t, rl.isRateLimited(ip))

	// Verify old attempts were removed
	assert.Equal(t, 0, len(rl.attempts[ip]))
}
```

### Localhost-Only Binding (CRITICAL Security)

**Create internal/api/server.go:**

```go
package api

import (
	"fmt"
	"net"
	"strings"

	"github.com/rs/zerolog/log"
)

const (
	// DefaultPort is the default HTTP server port.
	DefaultPort = 8080
)

// ValidateBindAddress validates that the bind address is localhost-only.
// Returns error if address is 0.0.0.0 or empty (binds all interfaces).
//
// CRITICAL SECURITY REQUIREMENT (NFR-SEC-4):
// - MUST bind 127.0.0.1 or localhost ONLY
// - MUST NEVER bind 0.0.0.0 or :: (all interfaces)
// - MUST refuse to start if invalid bind address detected
func ValidateBindAddress(addr string) error {
	// Parse address
	host, _, err := net.SplitHostPort(addr)
	if err != nil {
		// If no port, assume entire string is host
		host = addr
	}

	// Normalize address
	host = strings.TrimSpace(host)
	host = strings.ToLower(host)

	// CRITICAL: Reject empty host (binds 0.0.0.0)
	if host == "" || host == ":" {
		return fmt.Errorf("SECURITY VIOLATION: empty bind address not allowed (would bind 0.0.0.0) - use 127.0.0.1:%d", DefaultPort)
	}

	// CRITICAL: Reject 0.0.0.0 (all IPv4 interfaces)
	if host == "0.0.0.0" {
		return fmt.Errorf("SECURITY VIOLATION: bind address 0.0.0.0 not allowed (exposes to network) - use 127.0.0.1:%d", DefaultPort)
	}

	// CRITICAL: Reject :: (all IPv6 interfaces)
	if host == "::" {
		return fmt.Errorf("SECURITY VIOLATION: bind address :: not allowed (exposes to network) - use 127.0.0.1:%d", DefaultPort)
	}

	// Allow localhost aliases
	validLocalhost := []string{
		"127.0.0.1",
		"localhost",
		"::1", // IPv6 localhost
	}

	for _, valid := range validLocalhost {
		if host == valid {
			log.Info().
				Str("bind_address", addr).
				Msg("bind address validation passed (localhost-only)")
			return nil
		}
	}

	// Reject any other address
	return fmt.Errorf("SECURITY VIOLATION: bind address %s not allowed (only localhost/127.0.0.1 permitted)", host)
}

// GetDefaultBindAddress returns the default localhost bind address.
func GetDefaultBindAddress() string {
	return fmt.Sprintf("127.0.0.1:%d", DefaultPort)
}
```

**Unit Tests: internal/api/server_test.go**

```go
package api

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestValidateBindAddress(t *testing.T) {
	tests := []struct {
		name    string
		addr    string
		wantErr bool
		errMsg  string
	}{
		{
			name:    "valid 127.0.0.1 with port",
			addr:    "127.0.0.1:8080",
			wantErr: false,
		},
		{
			name:    "valid localhost with port",
			addr:    "localhost:8080",
			wantErr: false,
		},
		{
			name:    "valid IPv6 localhost",
			addr:    "::1",
			wantErr: false,
		},
		{
			name:    "valid 127.0.0.1 without port",
			addr:    "127.0.0.1",
			wantErr: false,
		},
		{
			name:    "CRITICAL: reject 0.0.0.0",
			addr:    "0.0.0.0:8080",
			wantErr: true,
			errMsg:  "SECURITY VIOLATION: bind address 0.0.0.0 not allowed",
		},
		{
			name:    "CRITICAL: reject empty host (binds 0.0.0.0)",
			addr:    ":8080",
			wantErr: true,
			errMsg:  "SECURITY VIOLATION: empty bind address not allowed",
		},
		{
			name:    "CRITICAL: reject :: (IPv6 all)",
			addr:    "[::]:8080",
			wantErr: true,
			errMsg:  "SECURITY VIOLATION: bind address :: not allowed",
		},
		{
			name:    "CRITICAL: reject external IP",
			addr:    "192.168.1.100:8080",
			wantErr: true,
			errMsg:  "SECURITY VIOLATION: bind address 192.168.1.100 not allowed",
		},
		{
			name:    "CRITICAL: reject public IP",
			addr:    "8.8.8.8:8080",
			wantErr: true,
			errMsg:  "SECURITY VIOLATION: bind address 8.8.8.8 not allowed",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := ValidateBindAddress(tt.addr)
			if tt.wantErr {
				assert.Error(t, err)
				assert.Contains(t, err.Error(), tt.errMsg)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}

func TestGetDefaultBindAddress(t *testing.T) {
	addr := GetDefaultBindAddress()
	assert.Equal(t, "127.0.0.1:8080", addr)

	// Verify default address is valid
	err := ValidateBindAddress(addr)
	assert.NoError(t, err)
}
```

### Daemon Server Integration

**Update cmd/bot/main.go:**

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/go-chi/chi/v5"
	"github.com/joho/godotenv"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/middleware"
	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/pkg/auth"
)

func main() {
	// Step 1: Load .env file
	if err := godotenv.Load(); err != nil {
		log.Info().Msg(".env file not found, using existing environment variables")
	} else {
		log.Info().Msg(".env file loaded successfully")
	}

	// Step 2: Load secrets (fail-fast if missing)
	secrets, err := config.LoadSecrets()
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load API credentials")
		os.Exit(1)
	}
	log.Info().Interface("secrets_loaded", secrets.MaskSecrets()).Msg("secrets loaded successfully")

	// Step 3: Load configuration
	cfg, err := config.Load()
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load configuration")
		os.Exit(1)
	}

	// Step 4: Load authentication token
	tokenPath, err := auth.GetTokenPath()
	if err != nil {
		log.Fatal().Err(err).Msg("failed to get token path")
		os.Exit(1)
	}

	token, err := auth.LoadToken(tokenPath)
	if err != nil {
		log.Fatal().Err(err).Msg("failed to load authentication token (run 'botctl init' first)")
		os.Exit(1)
	}
	log.Info().Str("token", auth.MaskToken(token)).Msg("authentication token loaded")

	// Step 5: Validate bind address (CRITICAL SECURITY CHECK)
	bindAddr := api.GetDefaultBindAddress()
	if err := api.ValidateBindAddress(bindAddr); err != nil {
		log.Fatal().Err(err).Msg("CRITICAL: bind address validation failed")
		os.Exit(1)
	}

	// Step 6: Setup HTTP router with authentication
	router := chi.NewRouter()

	// Public routes (no authentication)
	router.Get("/health", handleHealth)

	// Protected routes (authentication required)
	router.Group(func(r chi.Router) {
		r.Use(middleware.AuthMiddleware(token))

		r.Get("/api/status", handleStatus)
		r.Post("/api/pause", handlePause)
		r.Post("/api/resume", handleResume)
		r.Post("/api/emergency-stop", handleEmergencyStop)
	})

	// Step 7: Create HTTP server
	server := &http.Server{
		Addr:         bindAddr,
		Handler:      router,
		ReadTimeout:  5 * time.Second,
		WriteTimeout: 10 * time.Second,
		IdleTimeout:  60 * time.Second,
	}

	// Step 8: Start server in goroutine
	go func() {
		log.Info().Str("bind_address", bindAddr).Msg("starting HTTP server (localhost-only)")
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatal().Err(err).Msg("HTTP server failed")
		}
	}()

	// Step 9: Setup graceful shutdown
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM, syscall.SIGHUP)

	sig := <-sigChan
	log.Info().Str("signal", sig.String()).Msg("received shutdown signal")

	// Graceful shutdown with timeout
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := server.Shutdown(ctx); err != nil {
		log.Error().Err(err).Msg("server shutdown failed")
	}

	log.Info().Msg("daemon stopped gracefully")
}

// Placeholder handlers (implement in later stories)
func handleHealth(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"status":"healthy"}`))
}

func handleStatus(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"state":"RUNNING","uptime_seconds":123}`))
}

func handlePause(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"message":"trading paused"}`))
}

func handleResume(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"message":"trading resumed"}`))
}

func handleEmergencyStop(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"message":"emergency stop activated"}`))
}
```

### CLI Command Integration

**Update cmd/botctl/commands/start.go:**

```go
package commands

import (
	"context"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"
	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/api"
)

var StartCmd = &cobra.Command{
	Use:   "start",
	Short: "Start the bot_Abritage daemon",
	Long: `Start the bot_Abritage daemon in the background.

The daemon will:
- Load configuration and secrets
- Start price monitoring
- Enable trading (if not in dry-run mode)
- Start HTTP API server (localhost-only)

Authentication is required for this command.`,
	RunE: runStart,
}

func runStart(cmd *cobra.Command, args []string) error {
	// Create authenticated HTTP client
	client, err := api.NewClientFromFile("http://127.0.0.1:8080")
	if err != nil {
		return fmt.Errorf("creating authenticated client: %w", err)
	}

	// Send start command (this is a placeholder - actual daemon start uses systemd)
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	resp, err := client.Post(ctx, "/api/start", nil)
	if err != nil {
		return fmt.Errorf("starting daemon: %w", err)
	}
	defer resp.Body.Close()

	log.Info().Msg("daemon started successfully")
	fmt.Println("✅ bot_Abritage daemon started")

	return nil
}
```

**Update cmd/botctl/commands/status.go:**

```go
package commands

import (
	"context"
	"fmt"
	"time"

	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/internal/api"
)

var StatusCmd = &cobra.Command{
	Use:   "status",
	Short: "Display bot_Abritage status",
	Long: `Display the current status of bot_Abritage daemon.

Shows:
- System state (RUNNING/PAUSED/SAFE_MODE)
- Uptime
- Recent trades count
- Balance snapshots

Authentication is required for this command.`,
	RunE: runStatus,
}

func runStatus(cmd *cobra.Command, args []string) error {
	// Create authenticated HTTP client
	client, err := api.NewClientFromFile("http://127.0.0.1:8080")
	if err != nil {
		return fmt.Errorf("creating authenticated client: %w", err)
	}

	// Send status request
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	resp, err := client.Get(ctx, "/api/status")
	if err != nil {
		return fmt.Errorf("fetching status: %w", err)
	}
	defer resp.Body.Close()

	// Decode response
	var status struct {
		State         string `json:"state"`
		UptimeSeconds int    `json:"uptime_seconds"`
	}

	if err := api.DecodeJSON(resp, &status); err != nil {
		return fmt.Errorf("decoding status: %w", err)
	}

	// Display status
	fmt.Printf("State: %s\n", status.State)
	fmt.Printf("Uptime: %d seconds\n", status.UptimeSeconds)

	return nil
}
```

### Token Rotation Command

**Create cmd/botctl/commands/token.go:**

```go
package commands

import (
	"fmt"
	"os"
	"os/exec"
	"strconv"
	"strings"

	"github.com/rs/zerolog/log"
	"github.com/spf13/cobra"
	"github.com/marcel/bot_Abritage/pkg/auth"
)

var TokenCmd = &cobra.Command{
	Use:   "token",
	Short: "Manage authentication token",
	Long: `Manage authentication token for CLI-Backend communication.

Subcommands:
- show: Display masked token
- rotate: Generate new token and reload daemon`,
}

var tokenShowCmd = &cobra.Command{
	Use:   "show",
	Short: "Display masked authentication token",
	RunE:  runTokenShow,
}

var tokenRotateCmd = &cobra.Command{
	Use:   "rotate",
	Short: "Rotate authentication token",
	Long: `Generate new authentication token and reload daemon.

This command:
1. Generates new cryptographically secure token
2. Saves to ~/.bot-abritage/token
3. Sends SIGHUP to daemon (reload config)
4. Verifies new token works

WARNING: This will invalidate the old token immediately.`,
	RunE: runTokenRotate,
}

func init() {
	TokenCmd.AddCommand(tokenShowCmd)
	TokenCmd.AddCommand(tokenRotateCmd)
}

func runTokenShow(cmd *cobra.Command, args []string) error {
	// Load token
	tokenPath, err := auth.GetTokenPath()
	if err != nil {
		return fmt.Errorf("getting token path: %w", err)
	}

	token, err := auth.LoadToken(tokenPath)
	if err != nil {
		return fmt.Errorf("loading token: %w", err)
	}

	// Display masked token
	fmt.Printf("Token Path: %s\n", tokenPath)
	fmt.Printf("Token: %s\n", auth.MaskToken(token))
	fmt.Println()
	fmt.Println("⚠️  Never share your full token. It grants full access to bot_Abritage.")

	return nil
}

func runTokenRotate(cmd *cobra.Command, args []string) error {
	log.Info().Msg("rotating authentication token...")

	// Step 1: Generate new token
	newToken, err := auth.GenerateToken()
	if err != nil {
		return fmt.Errorf("generating new token: %w", err)
	}

	// Step 2: Save new token
	tokenPath, err := auth.GetTokenPath()
	if err != nil {
		return fmt.Errorf("getting token path: %w", err)
	}

	if err := auth.SaveToken(newToken, tokenPath); err != nil {
		return fmt.Errorf("saving new token: %w", err)
	}

	log.Info().
		Str("token", auth.MaskToken(newToken)).
		Msg("new token generated and saved")

	// Step 3: Send SIGHUP to daemon (reload config)
	if err := sendSIGHUPToDaemon(); err != nil {
		log.Warn().Err(err).Msg("failed to reload daemon (you may need to restart manually)")
		fmt.Println("⚠️  Failed to reload daemon automatically.")
		fmt.Println("   Restart daemon manually: botctl stop && botctl start")
	} else {
		log.Info().Msg("daemon reloaded successfully")
		fmt.Println("✅ Token rotated and daemon reloaded successfully")
	}

	return nil
}

// sendSIGHUPToDaemon sends SIGHUP signal to running daemon.
func sendSIGHUPToDaemon() error {
	// Read PID from file (placeholder - implement in later story)
	pidFile := "/var/run/bot_abritage.pid"
	pidData, err := os.ReadFile(pidFile)
	if err != nil {
		return fmt.Errorf("reading PID file: %w", err)
	}

	pidStr := strings.TrimSpace(string(pidData))
	pid, err := strconv.Atoi(pidStr)
	if err != nil {
		return fmt.Errorf("parsing PID: %w", err)
	}

	// Send SIGHUP signal
	cmd := exec.Command("kill", "-SIGHUP", strconv.Itoa(pid))
	if err := cmd.Run(); err != nil {
		return fmt.Errorf("sending SIGHUP: %w", err)
	}

	return nil
}
```

### Integration Tests

**Create tests/integration/auth_test.go:**

```go
//go:build integration
// +build integration

package integration

import (
	"context"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"

	"github.com/go-chi/chi/v5"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/api"
	"github.com/marcel/bot_Abritage/internal/api/middleware"
	"github.com/marcel/bot_Abritage/pkg/auth"
)

func TestAuthenticationFlow(t *testing.T) {
	// Step 1: Generate token
	token, err := auth.GenerateToken()
	require.NoError(t, err)

	// Step 2: Create authenticated server
	router := chi.NewRouter()
	router.Use(middleware.AuthMiddleware(token))
	router.Get("/test", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		w.Write([]byte("authenticated"))
	})

	server := httptest.NewServer(router)
	defer server.Close()

	// Step 3: Create authenticated client
	client, err := api.NewClient(server.URL, token)
	require.NoError(t, err)

	// Step 4: Test authenticated request
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	resp, err := client.Get(ctx, "/test")
	require.NoError(t, err)
	defer resp.Body.Close()

	assert.Equal(t, http.StatusOK, resp.StatusCode)
}

func TestUnauthenticatedRequest(t *testing.T) {
	token, err := auth.GenerateToken()
	require.NoError(t, err)

	router := chi.NewRouter()
	router.Use(middleware.AuthMiddleware(token))
	router.Get("/test", func(w http.ResponseWriter, r *http.Request) {
		t.Fatal("handler should not be called")
	})

	server := httptest.NewServer(router)
	defer server.Close()

	// Send request without authentication
	resp, err := http.Get(server.URL + "/test")
	require.NoError(t, err)
	defer resp.Body.Close()

	assert.Equal(t, http.StatusUnauthorized, resp.StatusCode)
}

func TestLocalhostBinding(t *testing.T) {
	tests := []struct {
		name    string
		addr    string
		wantErr bool
	}{
		{"valid localhost", "127.0.0.1:8080", false},
		{"invalid 0.0.0.0", "0.0.0.0:8080", true},
		{"invalid empty", ":8080", true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			err := api.ValidateBindAddress(tt.addr)
			if tt.wantErr {
				assert.Error(t, err)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}
```

### Security Considerations

**CRITICAL Security Requirements (NFR-SEC-2, NFR-SEC-4, ARCH-9):**

1. **Token Strength:**
   - Minimum 32 bytes (64 hex chars) = 256 bits entropy
   - Cryptographically secure random generation (crypto/rand)
   - Never hardcoded or predictable

2. **Token Storage:**
   - File permissions 0600 (owner read/write only)
   - Never in config.yaml, database, or logs
   - Never transmitted except in HTTP headers

3. **Constant-Time Comparison:**
   - Use subtle.ConstantTimeCompare to prevent timing attacks
   - Never use string equality (==) for token validation

4. **Localhost-Only Binding:**
   - MUST bind 127.0.0.1:8080 (localhost)
   - MUST NEVER bind 0.0.0.0 or :: (all interfaces)
   - Fail daemon startup if invalid bind address

5. **Rate Limiting:**
   - Max 10 failed auth attempts per minute per IP
   - Temporary 429 Too Many Requests response

6. **Logging Security:**
   - ALWAYS mask tokens in logs (show first 6 + last 6)
   - Log authentication failures (audit trail)
   - Never log full tokens or request headers

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Weak token
token := "abc123"  // Predictable, too short

// ❌ WRONG - String equality (timing attack)
if providedToken == expectedToken {  // Vulnerable!

// ❌ WRONG - Exposed binding
http.ListenAndServe(":8080", router)  // Binds 0.0.0.0!

// ❌ WRONG - Plaintext token logging
log.Info().Str("token", token).Msg("auth")  // LEAKED!

// ❌ WRONG - Insecure file permissions
os.WriteFile(path, token, 0644)  // World-readable!
```

**Correct Patterns:**

```go
// ✅ CORRECT - Strong token
token, _ := auth.GenerateToken()  // 64 hex chars

// ✅ CORRECT - Constant-time comparison
subtle.ConstantTimeCompare([]byte(a), []byte(b)) == 1

// ✅ CORRECT - Localhost-only binding
http.ListenAndServe("127.0.0.1:8080", router)

// ✅ CORRECT - Masked token logging
log.Info().Str("token", auth.MaskToken(token)).Msg("auth")

// ✅ CORRECT - Secure file permissions
os.WriteFile(path, token, 0600)  // Owner-only
```

### Testing Instructions

**Manual Testing:**

```bash
# Test 1: Token generation
botctl init
# Expected: Token generated and saved to ~/.bot-abritage/token
# Expected: File permissions 0600

# Verify token file
ls -la ~/.bot-abritage/token
# Expected: -rw------- (0600 permissions)

# Test 2: Token display
botctl token show
# Expected: Masked token displayed (first 6 + last 6 chars)

# Test 3: Start daemon with authentication
./bot &
# Expected: "authentication token loaded" with masked value
# Expected: "starting HTTP server (localhost-only)"

# Test 4: Authenticated CLI command
botctl status
# Expected: Status displayed successfully

# Test 5: Unauthenticated request (should fail)
curl http://127.0.0.1:8080/api/status
# Expected: 401 Unauthorized
# Expected: {"error":"missing authentication token"}

# Test 6: Invalid token (should fail)
curl -H "X-Bot-Auth-Token: invalid" http://127.0.0.1:8080/api/status
# Expected: 401 Unauthorized
# Expected: {"error":"invalid authentication token"}

# Test 7: Valid token (should succeed)
TOKEN=$(cat ~/.bot-abritage/token)
curl -H "X-Bot-Auth-Token: $TOKEN" http://127.0.0.1:8080/api/status
# Expected: 200 OK
# Expected: {"state":"RUNNING",...}

# Test 8: Public endpoint (no auth required)
curl http://127.0.0.1:8080/health
# Expected: 200 OK
# Expected: {"status":"healthy"}

# Test 9: Token rotation
botctl token rotate
# Expected: New token generated
# Expected: Daemon reloaded (SIGHUP sent)

# Test 10: Localhost-only binding (negative test)
# Manually edit code to bind 0.0.0.0 (for testing only!)
# Expected: Daemon startup FAILS with security violation error

# Test 11: Rate limiting
# Send 10+ invalid token requests rapidly
for i in {1..15}; do
  curl -H "X-Bot-Auth-Token: invalid" http://127.0.0.1:8080/api/status
done
# Expected: First 10 return 401, remaining return 429
```

**Unit Tests:**

```bash
# Run all authentication tests
go test -v ./pkg/auth/...
go test -v ./internal/api/middleware/...

# Run with coverage
go test -coverprofile=coverage.out ./pkg/auth/... ./internal/api/middleware/...
go tool cover -html=coverage.out

# Expected coverage: >95%
```

**Integration Tests:**

```bash
# Run integration tests
go test -v -tags=integration ./tests/integration/...

# Test with real daemon
./scripts/test-auth.sh
```

### Documentation Updates

**Add to README.md:**

```markdown
## Authentication

bot_Abritage uses token-based authentication for CLI-Backend communication.

### Token Generation

During initialization, a cryptographically secure 32-byte token is generated:

\`\`\`bash
botctl init
\`\`\`

Token is saved to `~/.bot-abritage/token` with permissions 0600 (owner-only).

### Token Usage

CLI commands automatically load the token and include it in HTTP requests:

\`\`\`bash
botctl status    # Uses token from ~/.bot-abritage/token
\`\`\`

### Token Rotation

To rotate the authentication token:

\`\`\`bash
botctl token rotate
\`\`\`

This generates a new token and reloads the daemon automatically.

### Security Notes

- Token has 256 bits of entropy (cryptographically secure)
- Token is stored with 0600 permissions (owner read/write only)
- Daemon binds localhost-only (127.0.0.1:8080, NEVER 0.0.0.0)
- Failed authentication attempts are rate-limited (10/minute)
- Tokens are masked in all log outputs

### Troubleshooting

**"token file not found" error:**

\`\`\`bash
botctl init    # Generate token
\`\`\`

**"authentication failed (401 Unauthorized)" error:**

\`\`\`bash
botctl token rotate    # Regenerate token
\`\`\`

**"too many failed authentication attempts" error:**

Wait 60 seconds for rate limit to reset.
```

### References

**Story Source:**
- Epic 2, Story 2.7: `_bmad-output/planning-artifacts/epics.md` lines 917-943

**Functional Requirements:**
- **FR54:** System communicates via HTTP API (localhost:PORT, token auth)
- **FR55:** System refuses non-localhost connections (bind 127.0.0.1 only)
- **FR56:** User authenticates CLI→Backend via generated token

**Non-Functional Requirements:**
- **NFR-SEC-2:** Token auth ≥32 chars random for CLI-Backend
- **NFR-SEC-4:** Bind 127.0.0.1 only (NEVER 0.0.0.0)

**Architecture Requirements:**
- **ARCH-9:** Token Static Auth (≥32 chars random, .env, HTTP Header validation)

**Project Context:**
- Security anti-patterns: `_bmad-output/project-context.md`
- Go patterns and conventions
- Localhost binding rules

**External Documentation:**
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Go crypto/rand Documentation](https://pkg.go.dev/crypto/rand)
- [Go crypto/subtle Documentation](https://pkg.go.dev/crypto/subtle)
- [Chi Router Middleware](https://github.com/go-chi/chi#middleware-handlers)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- pkg/auth/token.go (token generation, validation, storage)
- pkg/auth/token_test.go (comprehensive unit tests)
- internal/api/client.go (authenticated HTTP client)
- internal/api/middleware/auth.go (authentication middleware)
- internal/api/middleware/auth_test.go (middleware tests)
- internal/api/server.go (bind address validation)
- internal/api/server_test.go (bind validation tests)
- cmd/bot/main.go (updated with auth + localhost binding)
- cmd/botctl/commands/init.go (updated with token generation)
- cmd/botctl/commands/start.go (updated with authenticated client)
- cmd/botctl/commands/status.go (updated with authenticated client)
- cmd/botctl/commands/token.go (token management commands)
- tests/integration/auth_test.go (integration tests)
- README.md (updated with authentication documentation)
