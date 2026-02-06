---
project_name: 'bot_Abritage'
user_name: 'Marcel'
date: '2026-02-06'
sections_completed: ['technology_stack', 'language_rules', 'framework_rules', 'testing_rules', 'code_quality_rules', 'workflow_rules', 'critical_rules']
status: 'complete'
rule_count: 150
optimized_for_llm: true
last_updated: '2026-02-06'
---

# Project Context for AI Agents

_This file contains critical rules and patterns that AI agents must follow when implementing code in this project. Focus on unobvious details that agents might otherwise miss._

---

## Technology Stack & Versions

**Langage & Runtime:**
- Go 1.23+ (minimum requis)

**CLI & Configuration:**
- Cobra v1.8+ (CLI framework)
- Viper (configuration YAML)
- godotenv (secrets `.env`)

**HTTP & API:**
- Chi v5.1+ (HTTP router)
- PicoCSS (CSS framework minimal)

**Database & Persistence:**
- PostgreSQL (état mutable système)
- SQLite (trades immutables audit trail)
- Redis (cache + distributed locks)
- sqlc v1.27+ (type-safe SQL generation)
- golang-migrate/migrate v4.17+ (migrations)

**Logging & Monitoring:**
- zerolog (structured JSON logging)
- Prometheus client (metrics - optionnel)

**Testing:**
- testing (Go stdlib)
- testify (assertions)
- gomock (mock generation)

**Development:**
- golangci-lint (linting)
- GitHub Actions (CI/CD)

**System:**
- systemd (daemon management)
- coreos/go-systemd (Go systemd integration)

**External APIs:**
- AscendEX REST API, Mt Pelerin REST API, Telegram Bot API

**Contraintes Version Critiques:**
- Go 1.23+ OBLIGATOIRE (error wrapping, generics patterns)
- Chi v5.1+ OBLIGATOIRE (syntaxe `{id}`, pas Express `:id`)
- sqlc v1.27+ OBLIGATOIRE (features type-safe)
- golang-migrate v4.17+ OBLIGATOIRE (up/down strict)

---


# Project Context

Before implementing any code, read these files:

1. _bmad-output/project-context.md - Critical rules for agents
2. _bmad-output/planning-artifacts/architecture.md - Architecture decisions
3. _bmad-output/planning-artifacts/epics.md - Epics and stories
4. _bmad-output/planning-artifacts/implementation-readiness-report-2026-02-06.md - Readiness report


## Critical Implementation Rules

### Language-Specific Rules (Go)

**Error Handling (Go 1.13+):**
- ✅ TOUJOURS wrapper errors : `fmt.Errorf("context: %w", err)`
- ✅ Sentinel errors nommés : `var ErrNotFound = errors.New("not found")`
- ✅ Vérifier types : `errors.Is(err, ErrNotFound)`, `errors.As(err, &targetErr)`
- ❌ JAMAIS retourner `err` sans contexte

**Context Propagation:**
- ✅ `context.Context` TOUJOURS premier paramètre : `func Do(ctx context.Context, id string)`
- ✅ Timeout obligatoire pour TOUTES I/O : `ctx, cancel := context.WithTimeout(ctx, 5*time.Second); defer cancel()`
- ✅ Vérifier `ctx.Err()` après opérations : `if ctx.Err() == context.DeadlineExceeded { ... }`
- ❌ JAMAIS I/O sans context timeout

**Concurrency (Goroutines & Channels):**
- ✅ Channels typés : `chan PriceUpdate` (PAS `chan interface{}`)
- ✅ Buffer sizes fixes documentés : `priceCh := make(chan PriceUpdate, 100)`
- ✅ Select avec timeout obligatoire : `select { case ch <- msg: case <-ctx.Done(): return ctx.Err() }`
- ✅ `defer close(ch)` si propriétaire du channel
- ❌ JAMAIS channels sans types (`interface{}`)
- ❌ JAMAIS goroutine sans gestion erreurs/timeouts

**Naming Conventions:**
- ✅ Exported : `PascalCase` (ex: `ExecuteTrade`)
- ✅ Unexported : `camelCase` (ex: `validateInput`)
- ✅ JSON tags : `snake_case` (ex: `json:"trade_id"`)
- ✅ DB tags : `snake_case` (ex: `db:"created_at"`)
- ❌ JAMAIS `camelCase` dans JSON/DB tags

**Struct & Interface Design:**
- ✅ Small interfaces (1-3 methods max) : `type Executor interface { Execute(ctx context.Context) error }`
- ✅ Composition over inheritance : embed structs/interfaces
- ✅ Struct tags complètes : `Trade struct { ID string \`json:"trade_id" db:"trade_id"\` }`
- ❌ JAMAIS interfaces larges (>5 methods)

**Imports:**
- ✅ Stdlib puis external puis internal : groupés avec ligne vide entre
- ✅ Alias si conflit : `mongoClient "go.mongodb.org/mongo-driver/mongo"`

**Time Handling:**
- ✅ ISO 8601 : `time.Now().Format(time.RFC3339)`
- ✅ UTC par défaut : `time.Now().UTC()`
- ❌ JAMAIS custom format timestamps

**Defer Usage:**
- ✅ Resource cleanup : `defer file.Close()`, `defer cancel()`
- ✅ Lock unlock : `mu.Lock(); defer mu.Unlock()`
- ❌ Attention defer dans loops (leak risk)

**Nil Checks:**
- ✅ Toujours check nil pour pointers/interfaces/maps/slices/channels avant usage
- ✅ Return early : `if obj == nil { return ErrInvalidInput }`

### Framework-Specific Rules

**Cobra (CLI):**
- ✅ Commands dans `cmd/botctl/main.go`, pas `cmd/botd/`
- ✅ Flags persistent pour config globale
- ✅ Validation args avant `Run` : `Args: cobra.ExactArgs(1)`
- ❌ JAMAIS logique métier dans command handlers

**Chi (HTTP Router):**
- ✅ Route params syntax : `{id}` (PAS Express `:id`)
- ✅ Middleware order : auth → logging → business logic
- ✅ Grouping routes : `r.Route("/trades", func(r chi.Router) { ... })`
- ❌ JAMAIS Express.js syntax (`:id`, `req.params`)

**sqlc (Type-Safe SQL):**
- ✅ Queries dans `queries.sql`, schémas dans `migrations/*.sql`
- ✅ Naming queries : `-- name: GetTrade :one`, `-- name: ListTrades :many`
- ✅ Nullable types : `sql.NullString`, `sql.NullTime` pour colonnes NULL
- ❌ JAMAIS écrire SQL dans code Go (utiliser sqlc)
- ❌ JAMAIS ignorer errors sqlc generate (compile-time safety)

**golang-migrate/migrate:**
- ✅ Migrations paired : `001_create_table.up.sql` + `001_create_table.down.sql`
- ✅ Séquence stricte : 001, 002, 003... (pas de gaps)
- ✅ Idempotent up/down : support re-run
- ❌ JAMAIS skip down migrations (data loss risk)

**zerolog (Logging):**
- ✅ Structured logging : `log.Info().Str("trade_id", id).Msg("trade executed")`
- ✅ Fields snake_case : `.Str("trade_id", ...)` PAS `.Str("tradeId", ...)`
- ✅ Error logging : `log.Error().Err(err).Str("context", "detail").Msg("operation failed")`
- ❌ JAMAIS logs unstructured (`log.Printf`)
- ❌ JAMAIS Fatal/Panic sauf vraiment critique

**Viper (Configuration):**
- ✅ Config file YAML : `config.yaml` dans working dir
- ✅ Env vars override : `viper.AutomaticEnv()`, prefix `BOT_`
- ✅ Secrets séparés : `.env` file avec godotenv (git ignore)
- ❌ JAMAIS secrets dans `config.yaml`

**testify (Testing):**
- ✅ `require` si test doit stop : `require.NoError(t, err)`
- ✅ `assert` si test peut continue : `assert.Equal(t, want, got)`

**gomock (Mocking):**
- ✅ Generate mocks : `//go:generate mockgen -destination=mocks/mock_store.go`
- ✅ Controller finish : `defer ctrl.Finish()` pour valider expectations

**systemd + coreos/go-systemd:**
- ✅ Type=notify : `daemon.SdNotify(false, daemon.SdNotifyReady)` quand prêt
- ✅ Watchdog : `daemon.SdWatchdogEnabled(false)` puis notify périodiquement
- ❌ JAMAIS ignorer systemd readiness

### Testing Rules

**Test Organization:**
- ✅ Tests co-localisés : `service.go` + `service_test.go` (même package)
- ✅ Integration tests : `tests/integration/execution_test.go`
- ✅ Mocks générés : `tests/mocks/exchanges/mock_client.go`
- ❌ JAMAIS tests dans package séparé (sauf black-box `package_test`)

**Table-Driven Tests (Obligatoire):**
- ✅ Struct `{name, inputs, want/wantErr}` pour chaque test case
- ✅ `t.Run(tt.name, ...)` pour subtests isolés
- ✅ Naming : `TestFunctionName_Scenario` (ex: `TestExecuteTrade_InvalidInput`)
- ❌ JAMAIS tests individuels répétitifs (toujours table-driven)

**Assertions (testify):**
- ✅ `require.NoError(t, err)` si erreur bloque test (stop immédiat)
- ✅ `assert.Equal(t, expected, actual)` si test peut continuer
- ✅ Message descriptif : `assert.Equal(t, want, got, "trade status should be completed")`

**Mocking (gomock):**
- ✅ Generate directive : `//go:generate mockgen -destination=mocks/mock_store.go -package=mocks . Store`
- ✅ Setup mock : `ctrl := gomock.NewController(t); defer ctrl.Finish()`
- ✅ Expectations : `mockStore.EXPECT().GetTrade(gomock.Any(), "id").Return(trade, nil).Times(1)`
- ❌ JAMAIS oublier `ctrl.Finish()` (vérification expectations)

**Context dans Tests:**
- ✅ Context timeout : `ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second); defer cancel()`
- ✅ Tests race conditions : `go test -race ./...` (obligatoire CI/CD)

**Test Database:**
- ✅ In-memory SQLite pour tests : `:memory:` ou fichier temp
- ✅ Migrations up avant tests : `migrate.Up()` dans setup
- ✅ Cleanup après tests : `defer db.Close()`, `defer os.Remove(dbFile)`
- ❌ JAMAIS tests sur DB production/développement

**Test Coverage:**
- ✅ Minimum coverage : **80%** pour `internal/` packages critiques
- ✅ Run coverage : `go test -coverprofile=coverage.out ./...`
- ✅ CI/CD check : coverage doit passer seuil 80%

**Integration Tests:**
- ✅ Localisation : `tests/integration/` (séparés des unit tests)
- ✅ Tags build : `// +build integration` en-tête fichier
- ✅ Run : `go test -tags=integration ./tests/integration/...`
- ❌ JAMAIS integration tests dans CI/CD si trop lents (>30s)

**Test Cleanup:**
- ✅ `defer` cleanup : `defer cleanup()` après setup
- ✅ `t.Cleanup(func() { ... })` pour cleanup automatique
- ✅ Isolation tests : chaque test indépendant (pas de state partagé)

### Code Quality & Style Rules

**Project Structure (golang-standards/project-layout):**
- ✅ `cmd/` : Entry points (`botd/main.go`, `botctl/main.go`)
- ✅ `internal/` : Private application code (12 packages)
- ✅ `pkg/` : Reusable libraries (daemon, logger)
- ✅ `migrations/` : SQL migrations paired (up/down)
- ✅ `web/` : Dashboard static assets
- ✅ `tests/` : Integration tests + mocks
- ❌ JAMAIS code dans root

**File Naming:**
- ✅ Lowercase snake_case : `trade_repository.go`, `price_monitor.go`
- ✅ Tests co-localisés : `service.go` + `service_test.go`
- ❌ JAMAIS PascalCase fichiers (`TradeRepository.go`)

**Function/Method Size:**
- ✅ Maximum **50 lignes** par fonction (règle stricte)
- ✅ Cyclomatic complexity ≤10 (golangci-lint check)
- ❌ JAMAIS fonctions >50 lignes (refactor en sous-fonctions)

**golangci-lint:**
- ✅ Run avant commit : `golangci-lint run ./...`
- ✅ CI/CD fail si erreurs linting
- ❌ JAMAIS ignorer warnings lint sans justification

**Code Formatting:**
- ✅ `gofmt` automatique : `gofmt -w .`
- ✅ `goimports` pour imports : `goimports -w .`
- ✅ Line length : **120 caractères max** (soft limit)
- ✅ Tabs pour indentation (pas espaces - Go convention)

**Documentation:**
- ✅ Package godoc : `// Package config provides...`
- ✅ Exported functions : `// ExecuteTrade executes...`
- ✅ Complexité : documenter logique non-évidente uniquement
- ❌ JAMAIS documenter code évident
- ❌ JAMAIS comments français (anglais obligatoire pour godoc)

**Naming Conventions:**
- ✅ Variables courtes OK scopes courts : `i`, `err`, `ctx`
- ✅ Variables descriptives scopes larges : `tradeRepository`
- ✅ Acronymes uppercase : `ID`, `HTTP`, `API` (pas `Id`, `Http`)
- ✅ Getters sans `Get` : `trade.Status()` (pas `trade.GetStatus()`)

**Error Messages:**
- ✅ Lowercase sans ponctuation : `"failed to connect"`
- ✅ Context riche : `fmt.Errorf("getting trade %s: %w", id, err)`
- ❌ JAMAIS majuscule/ponctuation finale

**Constants & Enums:**
- ✅ Typed constants avec iota : `type TradeStatus string; const TradeStatusPending TradeStatus = "pending"`
- ❌ JAMAIS string literals partout (typo risk)

**Magic Numbers:**
- ✅ Constants nommées : `const MaxRetries = 3`, `const TimeoutSeconds = 5`
- ❌ JAMAIS magic numbers inline

**Code Comments:**
- ✅ Pourquoi, pas quoi : `// Use exponential backoff to avoid overwhelming API`
- ✅ TODOs avec ticket : `// TODO(#123): Implement retry logic`
- ❌ JAMAIS code commenté (supprimer, git history conserve)

### Development Workflow Rules

**Git Branch Naming:**
- ✅ `feature/description` : Nouvelles features
- ✅ `fix/description` : Bug fixes
- ✅ `refactor/description` : Refactoring
- ✅ `docs/description` : Documentation
- ✅ `test/description` : Tests uniquement
- ❌ JAMAIS branches sans préfixe

**Commit Messages:**
- ✅ Format : `type(scope): short description`
- ✅ Types : `feat`, `fix`, `refactor`, `test`, `docs`, `chore`
- ✅ Impératif : "add" pas "added"
- ✅ Lowercase description, pas de point final
- ❌ JAMAIS commits vagues (`update`, `fix bug`, `WIP`)

**Commit Frequency:**
- ✅ Commits atomiques : une logique = un commit
- ✅ Tests passent à chaque commit
- ❌ JAMAIS commits cassés (`go test` échoue)
- ❌ JAMAIS commits géants (>500 lignes, sauf generated)

**Pull Request Requirements:**
- ✅ PR title : même format que commit
- ✅ Self-review avant submit
- ✅ Small PRs : <300 lignes idéal, <500 max
- ✅ Tests included : PR sans tests = PR rejeté (sauf docs)
- ❌ JAMAIS force push après review
- ❌ JAMAIS merge sans CI/CD green

**GitHub Actions CI/CD:**
- ✅ Tests + lint + build sur chaque push
- ✅ Fail fast : stop si tests échouent
- ❌ JAMAIS bypass CI/CD

**Deployment Workflow:**
- ✅ Migrations AVANT déploiement code
- ✅ Health check après déploiement
- ✅ Rollback plan : migrations down + binary précédent
- ❌ JAMAIS déploiement direct production sans validation

**Git Safety:**
- ✅ TOUJOURS créer commits, PAS amend (sauf dernier commit local)
- ✅ JAMAIS `git push --force` sur `main`
- ✅ JAMAIS `git reset --hard` avec uncommitted changes

### Critical Don't-Miss Rules

**🚨 LES 10 RÈGLES D'OR (Violations = Bugs Critiques):**

1. **JAMAIS camelCase JSON/DB** → Toujours `snake_case` (sqlc type-safe)
2. **JAMAIS channels `interface{}`** → Toujours types explicites (event bus)
3. **JAMAIS errors sans wrapping** → Toujours `fmt.Errorf("context: %w", err)`
4. **JAMAIS I/O sans context timeout** → Toujours `context.WithTimeout`
5. **JAMAIS tests séparés** → Toujours `*_test.go` co-localisés
6. **JAMAIS logs unstructured** → Toujours zerolog structured
7. **JAMAIS wrapper `{data, meta}`** → Toujours JSON direct
8. **JAMAIS timestamps custom** → Toujours ISO 8601 `time.RFC3339`
9. **JAMAIS tables singulières** → Toujours plurielles (`trades`)
10. **JAMAIS Redis Pub/Sub MVP** → Toujours Go channels (defer V2)

**🔒 Security Anti-Patterns (CRITIQUE - Financier):**
- ❌ **JAMAIS API keys en code** : Toujours `.env` + `godotenv`
- ❌ **JAMAIS bind `0.0.0.0`** : Dashboard UNIQUEMENT `127.0.0.1:8080`
- ❌ **JAMAIS secrets dans logs** : Masquer API keys/tokens
- ❌ **JAMAIS skip validation inputs** : Valider avant exécution trade
- ❌ **JAMAIS transactions sans snapshots** : Balance avant/après OBLIGATOIRE
- ✅ **TOUJOURS auth token ≥32 chars**

**💰 Financial Trading Gotchas (CRITIQUE - Perte $ Risk):**
- ❌ **JAMAIS trade sans limites check** : `internal/execution/limits.go` OBLIGATOIRE
- ❌ **JAMAIS ignorer Safe Mode** : Après 3 crashes = STOP trading auto
- ❌ **JAMAIS skip circuit breaker** : >20% échecs API = pause obligatoire
- ❌ **JAMAIS trades immutables modifiables** : SQLite trades = append-only
- ❌ **JAMAIS pertes inexpliquées ignorées** : Détection perte → pause auto
- ✅ **TOUJOURS principe "Pause > Action"** : Doute = pause
- ✅ **TOUJOURS immutable audit trail** : Aucune suppression trades

**⚡ Performance Gotchas:**
- ❌ **JAMAIS blocking logging** : zerolog async mode obligatoire
- ❌ **JAMAIS cache sans TTL** : Redis cache = 5s TTL strict
- ❌ **JAMAIS goroutines sans limit** : Buffer sizes fixes (priceCh=100)
- ❌ **JAMAIS defer dans hot loops** : Risk memory leak
- ✅ **TOUJOURS pooling connections** : PostgreSQL + Redis pools

**🐛 Concurrency Gotchas (Race Conditions):**
- ❌ **JAMAIS shared state sans mutex** : `sync.Mutex` ou channels
- ❌ **JAMAIS close channel twice** : Panic assuré
- ❌ **JAMAIS write closed channel** : Panic assuré
- ❌ **JAMAIS range channel sans close** : Goroutine leak
- ✅ **TOUJOURS `defer close(ch)`** si propriétaire
- ✅ **TOUJOURS `select` avec timeout** : Deadlock prevention
- ✅ **TOUJOURS `go test -race`** : CI/CD obligatoire

**💾 Database Gotchas:**
- ❌ **JAMAIS skip migrations down** : Data loss risk rollback
- ❌ **JAMAIS migrations non-idempotent** : Re-run doit être safe
- ❌ **JAMAIS gap numérotation** : 001, 002, 003 séquence stricte
- ❌ **JAMAIS NULL sans `sql.Null*`** : Scan panic si NULL
- ❌ **JAMAIS raw SQL strings** : Toujours sqlc queries
- ✅ **TOUJOURS transactions wrapping** : BEGIN/COMMIT migrations

**🔧 Chi Router Gotchas:**
- ❌ **JAMAIS Express syntax `:id`** : Chi utilise `{id}` UNIQUEMENT
- ❌ **JAMAIS middleware après routes** : Order matters (auth first)
- ✅ **TOUJOURS validation route params** : ID format checks

**📊 sqlc Gotchas:**
- ❌ **JAMAIS ignorer `sqlc generate` errors** : Compile-time safety
- ❌ **JAMAIS SQL dans code Go** : Toujours queries.sql + sqlc
- ✅ **TOUJOURS `:one` vs `:many`** : Explicit return type

**🎯 Context Gotchas:**
- ❌ **JAMAIS ignorer `ctx.Err()`** : Timeout/cancel détection
- ❌ **JAMAIS context.Background() I/O** : Toujours timeout context
- ✅ **TOUJOURS propagate context** : Fonction → sous-fonction

**🔔 Specific bot_Abritage Gotchas:**
- ❌ **JAMAIS oublier heartbeat** : 10s heartbeat DB obligatoire
- ❌ **JAMAIS ignorer PID file** : Éviter double-démarrage daemon
- ❌ **JAMAIS skip systemd notify** : `SdNotify(SdNotifyReady)` obligatoire
- ❌ **JAMAIS dry-run logging différent** : IDENTIQUE au LIVE mode
- ❌ **JAMAIS Telegram spam** : Rate limiter (max 1/min critical)
- ✅ **TOUJOURS vérifier mode** : dry_run / paper / live distinct paths

---

## Usage Guidelines

**For AI Agents:**

- ✅ Read this file BEFORE implementing any code
- ✅ Follow ALL rules exactly as documented
- ✅ When in doubt, prefer the more restrictive option
- ✅ Refer to architecture.md for comprehensive technical decisions
- ✅ Update this file if new patterns emerge during implementation

**For Humans:**

- ✅ Keep this file lean and focused on agent needs
- ✅ Update when technology stack changes (versions, frameworks)
- ✅ Review quarterly for outdated rules (remove obvious rules over time)
- ✅ Add new rules discovered during implementation that prevent bugs
- ❌ Do not duplicate information from architecture.md (this is the concise agent guide)

**Context Usage Priority:**

1. **project-context.md** (this file) : Critical rules agents must follow
2. **architecture.md** : Comprehensive architectural decisions and rationale
3. **PRD/UX docs** : Business requirements and user experience specifications

**Last Updated:** 2026-02-06
