# Story 1.1: Project Structure & Go Module Initialization

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **Developer (User #0)**,
I want to initialize the complete Go project structure with all necessary directories and dependencies,
So that I have a solid foundation following Go best practices to build bot_Abritage.

## Acceptance Criteria

**Given** I have Go 1.23+ installed on my machine
**When** I execute the project initialization commands
**Then** the following structure is created:
```
bot_Abritage/
├── cmd/bot/        # Main daemon
├── cmd/botctl/     # CLI tool
├── internal/       # Private application code
├── pkg/            # Reusable libraries
├── web/static/     # Dashboard assets
├── configs/        # Configuration files
├── scripts/        # Deployment scripts
└── go.mod          # Go module definition
```
**And** `go.mod` is initialized with `module github.com/marcel/bot_Abritage`
**And** core dependencies are installed: `github.com/spf13/cobra`, `github.com/spf13/viper`, `github.com/go-chi/chi/v5`, `github.com/rs/zerolog`
**And** the project compiles successfully with `go build ./...`
**And** `golangci-lint` validation passes with zero errors

## Tasks / Subtasks

- [ ] Initialize Go module (AC: #1, #2)
  - [ ] Create project directory
  - [ ] Run `go mod init github.com/marcel/bot_Abritage`
  - [ ] Verify go.mod created with correct module path

- [ ] Create directory structure (AC: #1)
  - [ ] Create cmd/ directories (bot, botctl)
  - [ ] Create internal/ directories (12 packages)
  - [ ] Create pkg/ directories (config, health, logger)
  - [ ] Create web/static/ directory
  - [ ] Create configs/ directory
  - [ ] Create scripts/ directory
  - [ ] Create migrations/ directory
  - [ ] Create tests/ directory

- [ ] Create main entry points (AC: #1)
  - [ ] Create cmd/bot/main.go (daemon service)
  - [ ] Create cmd/botctl/main.go (CLI tool)

- [ ] Create configuration files (AC: #1)
  - [ ] Create configs/config.yaml (template)
  - [ ] Create .env.example (API keys template)
  - [ ] Create .gitignore (exclude .env, binaries)

- [ ] Install core dependencies (AC: #3)
  - [ ] Install Cobra v1.8+ for CLI
  - [ ] Install Viper for configuration
  - [ ] Install Chi v5.1+ for HTTP router
  - [ ] Install zerolog for logging
  - [ ] Install other required dependencies (see Dev Notes)

- [ ] Validate build (AC: #4)
  - [ ] Run `go build ./...` successfully
  - [ ] Verify no compilation errors
  - [ ] Test import paths resolve correctly

- [ ] Configure linting (AC: #5)
  - [ ] Install golangci-lint
  - [ ] Create .golangci.yml configuration
  - [ ] Run `golangci-lint run` successfully
  - [ ] Verify zero errors/warnings

- [ ] Create documentation (AC: #1)
  - [ ] Create README.md with setup instructions
  - [ ] Create Makefile for common commands
  - [ ] Document dependencies and versions

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements the foundational architecture decisions documented in:
- **ARCH-1:** Go (Golang) language selection
- **ARCH-2:** golang-standards/project-layout structure
- **ARCH-3:** CLI Framework (Cobra + Viper)
- **ARCH-20:** Project initialization commands

See: `_bmad-output/planning-artifacts/architecture.md` for complete rationale.

### Project Structure (golang-standards/project-layout)

**Complete Directory Tree:**
```
bot_Abritage/
├── cmd/                           # Binaries exécutables
│   ├── bot/                      # Main daemon service
│   │   └── main.go              # Entry point daemon
│   └── botctl/                   # CLI control tool
│       └── main.go              # Entry point CLI
│
├── internal/                      # Code privé application (12 packages)
│   ├── price/                    # Price Monitor Service
│   ├── decision/                 # Decision Engine
│   ├── execution/                # Execution Service
│   ├── wallet/                   # Wallet Manager
│   ├── circuitbreaker/           # Circuit Breaker System
│   ├── notification/             # Notification Service
│   ├── storage/                  # Database layer (sqlc generated)
│   ├── api/                      # Dashboard API (Chi router)
│   ├── config/                   # Configuration management
│   ├── health/                   # Health monitoring
│   ├── logger/                   # Logging setup
│   └── state/                    # State machine
│
├── pkg/                          # Code réutilisable (si nécessaire)
│   ├── daemon/                   # Daemon utilities
│   └── logger/                   # Reusable logger
│
├── web/                          # Dashboard assets
│   └── static/                   # HTML/CSS/JS files
│
├── configs/                      # Configuration files
│   └── config.yaml              # Default configuration
│
├── migrations/                   # Database migrations
│   ├── 001_create_tables.up.sql
│   └── 001_create_tables.down.sql
│
├── scripts/                      # Deployment scripts
│   ├── bot_abritage.service     # systemd service file
│   └── deploy.sh                # Deployment script
│
├── tests/                        # Integration tests + mocks
│   ├── integration/             # Integration tests
│   └── mocks/                   # Generated mocks
│
├── .env.example                  # Environment variables template
├── .gitignore                    # Git ignore file
├── go.mod                        # Go module definition
├── go.sum                        # Dependency checksums
├── Makefile                      # Build commands
├── README.md                     # Project documentation
└── .golangci.yml                 # Linter configuration
```

**Critical Structure Rules (from project-context.md):**

✅ **DO:**
- Use `cmd/` for executable entry points ONLY
- Put all application code in `internal/` (private to this project)
- Use `pkg/` ONLY for truly reusable libraries
- Keep `internal/` packages focused (single responsibility)
- Co-locate tests: `service.go` + `service_test.go`

❌ **DON'T:**
- Put code in project root
- Mix business logic with cmd/ main files
- Create packages in pkg/ prematurely
- Use PascalCase for directory names
- Create nested internal/ subdirectories without clear purpose

### Dependencies Matrix

**CLI & Configuration:**
```bash
go get -u github.com/spf13/cobra@latest        # v1.8+ (CLI framework)
go get -u github.com/spf13/viper@latest        # (YAML + env vars config)
go get -u github.com/joho/godotenv@latest      # (Load .env secrets)
```

**HTTP & API:**
```bash
go get -u github.com/go-chi/chi/v5             # v5.1+ (HTTP router)
```
⚠️ **CRITICAL:** Chi v5 uses `{id}` syntax, NOT Express.js `:id` syntax!

**Database & Persistence:**
```bash
go get -u github.com/mattn/go-sqlite3          # (SQLite driver)
go get -u github.com/jackc/pgx/v5              # (PostgreSQL driver)
go get -u github.com/redis/go-redis/v9         # (Redis client)
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest  # v1.27+ (SQL code gen)
```
⚠️ **CRITICAL:** sqlc provides type-safe SQL. NEVER write raw SQL strings in Go code.

**Database Migrations:**
```bash
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest  # v4.17+
```
⚠️ **CRITICAL:** Migrations must be paired (up/down) and sequentially numbered.

**Logging & Monitoring:**
```bash
go get -u github.com/rs/zerolog/log            # (Structured JSON logging)
```
⚠️ **CRITICAL:** ONLY structured logging allowed. NEVER use `log.Printf`.

**Testing:**
```bash
go get -u github.com/stretchr/testify          # (Assertions)
go install go.uber.org/mock/mockgen@latest     # (Mock generation)
```

**System Management:**
```bash
go get -u github.com/coreos/go-systemd/v22     # (systemd integration)
```

**Development Tools:**
```bash
go install github.com/cosmtrek/air@latest                         # (Hot reload)
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest  # (Linting)
go install golang.org/x/tools/cmd/goimports@latest                # (Import formatting)
go install github.com/go-delve/delve/cmd/dlv@latest              # (Debugger)
```

**Why These Specific Versions:**
- Go 1.23+: Latest stable, generics mature, improved performance
- Cobra v1.8+: Modern CLI with auto-completion support
- Chi v5.1+: Chi v5 syntax (`{id}` not `:id`), 100% net/http compatible
- sqlc v1.27+: Latest type-safe features, PostgreSQL support improved
- golang-migrate v4.17+: Critical bug fixes for up/down sequencing

### Initialization Commands (Step-by-Step)

**Step 1: Create project directory**
```bash
mkdir -p ~/projects/bot_Abritage
cd ~/projects/bot_Abritage
```

**Step 2: Initialize Go module**
```bash
go mod init github.com/marcel/bot_Abritage
```
⚠️ **CRITICAL:** Use YOUR GitHub username, not literally "marcel".

**Step 3: Create directory structure**
```bash
# Entry points
mkdir -p cmd/bot cmd/botctl

# Internal packages (application code)
mkdir -p internal/{price,decision,execution,wallet,circuitbreaker,notification,storage,api,config,health,logger,state}

# Reusable packages
mkdir -p pkg/{daemon,logger}

# Web assets
mkdir -p web/static

# Configuration
mkdir -p configs

# Database migrations
mkdir -p migrations

# Scripts
mkdir -p scripts

# Tests
mkdir -p tests/{integration,mocks}
```

**Step 4: Create main entry points**
```bash
# Daemon service
cat > cmd/bot/main.go <<'EOF'
package main

import (
	"fmt"
	"os"
)

func main() {
	fmt.Println("bot_Abritage Daemon - Starting...")
	// TODO: Initialize daemon service
	os.Exit(0)
}
EOF

# CLI tool
cat > cmd/botctl/main.go <<'EOF'
package main

import (
	"fmt"
	"os"
)

func main() {
	fmt.Println("bot_Abritage CLI Tool")
	// TODO: Initialize CLI with Cobra
	os.Exit(0)
}
EOF
```

**Step 5: Create configuration files**
```bash
# Default configuration template
cat > configs/config.yaml <<'EOF'
# bot_Abritage Configuration
# See README.md for detailed configuration guide

# Trading Limits
max_trades_per_day: 10
max_amount_per_trade_usd: 250
max_total_exposure_usd: 1000

# Operating Mode (dry-run / paper / live)
mode: "dry-run"

# API Timeouts (seconds)
api_timeout_seconds: 5

# Dashboard
dashboard_port: 8080
EOF

# Environment variables template (secrets)
cat > .env.example <<'EOF'
# Exchange API Credentials
ASCENDEX_API_KEY=your_ascendex_api_key_here
ASCENDEX_API_SECRET=your_ascendex_api_secret_here
MTPELERIN_API_KEY=your_mtpelerin_api_key_here
MTPELERIN_API_SECRET=your_mtpelerin_api_secret_here

# Telegram Bot
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TELEGRAM_CHAT_ID=your_telegram_chat_id_here

# Backend Authentication
BOT_AUTH_TOKEN=generate_random_32_char_token_here
EOF
```

**Step 6: Create .gitignore**
```bash
cat > .gitignore <<'EOF'
# Binaries
bot
botctl
*.exe
*.dll
*.so
*.dylib

# Go
*.test
*.out
go.work

# Environment variables (CRITICAL - NEVER COMMIT)
.env

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Database files
*.db
*.db-journal

# Build artifacts
dist/
build/

# Coverage
coverage.out
coverage.html
EOF
```

**Step 7: Install core dependencies**
```bash
# CLI & Config
go get -u github.com/spf13/cobra@latest
go get -u github.com/spf13/viper@latest
go get -u github.com/joho/godotenv@latest

# HTTP
go get -u github.com/go-chi/chi/v5

# Database
go get -u github.com/mattn/go-sqlite3
go get -u github.com/jackc/pgx/v5
go get -u github.com/redis/go-redis/v9

# Logging
go get -u github.com/rs/zerolog/log

# Testing
go get -u github.com/stretchr/testify

# System
go get -u github.com/coreos/go-systemd/v22

# Tidy dependencies
go mod tidy
```

**Step 8: Create README.md**
```bash
cat > README.md <<'EOF'
# bot_Abritage

**Automated cryptocurrency arbitrage bot for xDai/USDT trading.**

## ⚠️ Disclaimer

This software is for educational and personal use only. It is NOT financial advice. You are responsible for any financial losses incurred. Use at your own risk.

## Requirements

- Go 1.23+
- PostgreSQL 14+
- Redis 7+
- SQLite 3+

## Quick Start

1. Clone the repository
2. Copy `.env.example` to `.env` and configure API keys
3. Run `make install` to install dependencies
4. Run `make build` to compile binaries
5. Run `./botctl init` to initialize configuration
6. Run `./botctl start` to start the daemon

## Configuration

See `configs/config.yaml` for configuration options.

⚠️ **NEVER commit `.env` to Git. API keys must remain secret.**

## Development

- `make build` - Build binaries
- `make test` - Run tests
- `make lint` - Run linters
- `make run-daemon` - Run daemon in foreground
- `make run-cli` - Run CLI tool

## Architecture

See `docs/architecture.md` for detailed architecture documentation.

## License

MIT License - See LICENSE file
EOF
```

**Step 9: Create Makefile**
```bash
cat > Makefile <<'EOF'
.PHONY: build test lint run-daemon run-cli install clean

# Build binaries
build:
	CGO_ENABLED=1 go build -o bot ./cmd/bot
	CGO_ENABLED=0 go build -o botctl ./cmd/botctl

# Run tests
test:
	go test -v -race ./...

# Run tests with coverage
test-coverage:
	go test -v -race -coverprofile=coverage.out ./...
	go tool cover -html=coverage.out -o coverage.html

# Run linters
lint:
	golangci-lint run ./...

# Format code
fmt:
	gofmt -w .
	goimports -w .

# Install dependencies
install:
	go mod download
	go mod tidy

# Run daemon in foreground
run-daemon:
	go run ./cmd/bot

# Run CLI tool
run-cli:
	go run ./cmd/botctl

# Clean build artifacts
clean:
	rm -f bot botctl
	rm -f coverage.out coverage.html
	rm -rf dist/

# Install dev tools
install-tools:
	go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
	go install golang.org/x/tools/cmd/goimports@latest
	go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
	go install github.com/golang-migrate/migrate/v4/cmd/migrate@latest
EOF
```

**Step 10: Verify build**
```bash
# Verify project compiles
go build ./...

# Verify binaries can be built
make build

# Test binaries
./bot
./botctl
```

### Validation & Linting

**Install golangci-lint:**
```bash
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

**Create .golangci.yml configuration:**
```yaml
# .golangci.yml
run:
  timeout: 5m
  tests: true
  skip-dirs:
    - tests/mocks

linters:
  enable:
    - gofmt          # Formatting
    - goimports      # Import formatting
    - govet          # Go vet
    - errcheck       # Unchecked errors
    - staticcheck    # Static analysis
    - unused         # Unused code
    - gosimple       # Simplifications
    - structcheck    # Unused struct fields
    - varcheck       # Unused variables
    - ineffassign    # Ineffectual assignments
    - deadcode       # Dead code
    - typecheck      # Type checking
    - gosec          # Security issues
    - gocyclo        # Cyclomatic complexity
    - dupl           # Duplicate code
    - goconst        # Repeated strings as constants
    - misspell       # Spelling errors
    - lll            # Line length
    - unparam        # Unused function parameters
    - nakedret       # Naked returns
    - prealloc       # Preallocate slices

linters-settings:
  gocyclo:
    min-complexity: 10  # Maximum cyclomatic complexity
  lll:
    line-length: 120    # Maximum line length
  errcheck:
    check-type-assertions: true
    check-blank: true

issues:
  exclude-rules:
    - path: _test\.go
      linters:
        - dupl        # Allow duplicate code in tests
        - gosec       # Allow security issues in tests
```

**Run validation:**
```bash
golangci-lint run ./...
```

**Common linting issues and fixes:**

1. **Unused imports:** `goimports -w .`
2. **Formatting issues:** `gofmt -w .`
3. **Cyclomatic complexity >10:** Refactor function into smaller functions
4. **Unchecked errors:** Always check `err != nil`
5. **Unused variables:** Remove or use `_ = variable` if intentional

### Project Structure Notes

**Why This Structure:**
- **Separation of Concerns:** cmd/ (binaries) vs internal/ (business logic) vs pkg/ (reusable)
- **Private by Default:** internal/ code cannot be imported by other projects
- **Testability:** Co-located tests (`service_test.go` next to `service.go`)
- **Security:** .env excluded from Git, secrets never in code
- **Maintainability:** Clear package boundaries, single responsibility

**Alignment with golang-standards/project-layout:**
This structure follows the community-standard project layout documented at:
https://github.com/golang-standards/project-layout

**Detected Conflicts/Variances:** None - this is the canonical Go structure.

### Critical Go Patterns (from project-context.md)

**🚨 THE 10 GOLDEN RULES (MUST FOLLOW):**

1. **NEVER camelCase JSON/DB** → Always `snake_case` (sqlc type-safe)
2. **NEVER channels `interface{}`** → Always typed channels (event bus)
3. **NEVER errors without wrapping** → Always `fmt.Errorf("context: %w", err)`
4. **NEVER I/O without context timeout** → Always `context.WithTimeout`
5. **NEVER tests in separate packages** → Always `*_test.go` co-located
6. **NEVER unstructured logs** → Always zerolog structured
7. **NEVER wrapper `{data, meta}`** → Always direct JSON responses
8. **NEVER custom timestamps** → Always ISO 8601 `time.RFC3339`
9. **NEVER singular table names** → Always plural (`trades` not `trade`)
10. **NEVER Redis Pub/Sub in MVP** → Always Go channels (defer V2)

**Error Handling:**
```go
// ✅ CORRECT - Wrapped error with context
func GetTrade(ctx context.Context, id string) (*Trade, error) {
    trade, err := store.GetTrade(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("getting trade %s: %w", id, err)
    }
    return trade, nil
}

// ❌ WRONG - No context
func GetTrade(id string) (*Trade, error) {
    trade, err := store.GetTrade(id)
    if err != nil {
        return nil, err  // Lost context!
    }
    return trade, nil
}
```

**Context Propagation:**
```go
// ✅ CORRECT - Context with timeout
func FetchPrices(ctx context.Context) error {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()

    resp, err := httpClient.Do(req.WithContext(ctx))
    if err != nil {
        return fmt.Errorf("fetching prices: %w", err)
    }
    defer resp.Body.Close()
    // ...
}

// ❌ WRONG - No timeout
func FetchPrices() error {
    resp, err := httpClient.Get(url)  // Can hang forever!
    // ...
}
```

**Concurrency - Typed Channels:**
```go
// ✅ CORRECT - Typed channel
type TradeEvent struct {
    TradeID   string
    EventType string
    Timestamp time.Time
}
tradeCh := make(chan TradeEvent, 50)

// ❌ WRONG - Untyped channel
eventCh := make(chan interface{}, 10)  // Type unsafe!
```

**Naming Conventions:**
```go
// ✅ CORRECT
type Trade struct {
    TradeID    string          `json:"trade_id" db:"trade_id"`      // snake_case JSON/DB
    AmountXDai decimal.Decimal `json:"amount_xdai" db:"amount_xdai"`
    CreatedAt  time.Time       `json:"created_at" db:"created_at"`
}

// ❌ WRONG
type Trade struct {
    TradeID    string  `json:"tradeId" db:"tradeId"`  // camelCase breaks sqlc!
    AmountXDai decimal `json:"amountXDai"`            // Inconsistent
}
```

**File Naming:**
```go
// ✅ CORRECT
trade_repository.go
price_monitor.go
service_test.go

// ❌ WRONG
TradeRepository.go   // PascalCase files not allowed
priceMonitor.go      // camelCase files not allowed
service-test.go      // Hyphens not allowed
```

### Security Anti-Patterns (CRITICAL - Financial Bot)

**🔒 API Keys Management:**
```bash
# ✅ CORRECT - .env file (never committed)
ASCENDEX_API_KEY=abc123
ASCENDEX_API_SECRET=xyz789

# ❌ WRONG - In config.yaml (committed to Git)
ascendex:
  api_key: "abc123"      # NEVER DO THIS!
  api_secret: "xyz789"   # SECURITY BREACH!
```

**Localhost Binding:**
```go
// ✅ CORRECT - Localhost only
http.ListenAndServe("127.0.0.1:8080", router)

// ❌ WRONG - Exposed to network
http.ListenAndServe("0.0.0.0:8080", router)  // SECURITY BREACH!
http.ListenAndServe(":8080", router)          // Also binds 0.0.0.0!
```

**Logging Secrets:**
```go
// ✅ CORRECT - Masked secrets
log.Info().Str("api_key", "abc***xyz").Msg("authenticating")

// ❌ WRONG - Plaintext secrets
log.Info().Str("api_key", apiKey).Msg("authenticating")  // LEAKED!
```

### Financial Trading Gotchas ($ LOSS RISK)

**⚠️ CRITICAL RULES:**

1. **NEVER modify trades after creation** → SQLite trades = append-only
2. **NEVER skip balance snapshots** → Before/after REQUIRED for reconciliation
3. **NEVER ignore Safe Mode** → After 3 crashes = STOP trading
4. **NEVER skip limits check** → `internal/execution/limits.go` MANDATORY
5. **ALWAYS "Pause > Action"** → Doubt = pause, never guess

**Example - Trade Immutability:**
```go
// ✅ CORRECT - Append-only
func CreateTrade(trade Trade) error {
    // INSERT only, never UPDATE or DELETE
    _, err := db.Exec("INSERT INTO trades (...) VALUES (...)")
    return err
}

// ❌ WRONG - Modifying trades
func UpdateTrade(id string, profit decimal.Decimal) error {
    // NEVER DO THIS - trades are immutable!
    _, err := db.Exec("UPDATE trades SET profit = ? WHERE id = ?", profit, id)
    return err
}
```

### References

**Story Source:**
- Epic 1, Story 1.1: `_bmad-output/planning-artifacts/epics.md` lines 484-512

**Architecture Requirements:**
- **ARCH-1:** Go language selection (performance, concurrency, type safety)
- **ARCH-2:** golang-standards/project-layout structure
- **ARCH-3:** CLI Framework (Cobra + Viper)
- **ARCH-13:** CI/CD Pipeline (GitHub Actions)
- **ARCH-18:** Testing Framework (testing + testify)
- **ARCH-19:** Code Organization (DI, interfaces, error wrapping)
- **ARCH-20:** Project initialization commands

**Functional Requirements:**
- **FR1:** Installation via git clone + venv + pip (adapted for Go: git + go mod)

**Non-Functional Requirements:**
- **NFR-SEC-1:** API keys in env vars ONLY
- **NFR-SEC-4:** Bind 127.0.0.1 only
- **NFR-COMP-1:** ZERO telemetry, 100% local
- **NFR-MAINT-1:** Complexity ≤50 lines/function, cyclomatic ≤10

**Project Context:**
- Critical rules: `_bmad-output/project-context.md`
- Go patterns, naming conventions, security anti-patterns

**External Documentation:**
- [golang-standards/project-layout](https://github.com/golang-standards/project-layout)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Cobra Documentation](https://github.com/spf13/cobra)
- [Chi Router Documentation](https://github.com/go-chi/chi)
- [sqlc Documentation](https://docs.sqlc.dev/)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- go.mod
- go.sum
- cmd/bot/main.go
- cmd/botctl/main.go
- configs/config.yaml
- .env.example
- .gitignore
- README.md
- Makefile
- .golangci.yml
