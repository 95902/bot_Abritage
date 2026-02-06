# Story 6.2: Immutable Trade Persistence

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want all trades persisted immutably,
So that audit trail is tamper-proof.

## Acceptance Criteria

**Given** a trade completes (dry-run or live)
**When** the trade is recorded
**Then** a row is inserted into trades table with all details

**Given** a trade record exists
**When** any attempt is made to modify it
**Then** the operation is rejected (INSERT-only table)

**Given** I query trades directly
**When** I run: sqlite3 ~/.bot-abritage/trades.db "SELECT * FROM trades"
**Then** I see all trades with complete details

**And** Trade records include: trade_id, timestamp, pair, buy_exchange, sell_exchange, amount, fees, profit_net, status, dry_run, balance_snapshots_json

## Epic Context

**Epic 6: Audit Trail & Compliance**

L'utilisateur peut tracer tous les trades de manière immutable, consulter l'historique complet pour forensics, maintenir des logs structurés avec rétention ≥90j pour compliance fiscale, et exporter au format CSV si nécessaire.

**Epic Goal:** Garantir une traçabilité complète et immutable de tous les trades pour conformité fiscale et audit forensic.

**Epic Dependencies:**
- Epic 2: Safety & Control Foundation (system_state, heartbeats tables créées)
- Epic 5: Trading Automation Engine (trades table créée par Story 5.3)

**⚠️ Note Importante:** La table `trades` est créée par Story 5.3 (Trade Execution with Balance Snapshots). Story 6.2 se concentre sur l'implémentation de la logique d'immutabilité et la garantie que les opérations UPDATE/DELETE sont strictement interdites.

## Story Overview

Cette story implémente la persistence immutable des trades dans SQLite, garantissant que chaque trade exécuté (dry-run ou live) est enregistré de manière permanente et non-modifiable. Le système doit rejeter toute tentative de modification ou suppression de trades existants, créant ainsi un audit trail tamper-proof pour la conformité fiscale et les analyses forensiques.

**Principe CRITIQUE:** "Write once, read many" - Les trades sont APPEND-ONLY, jamais modifiés.

**Fonctionnalités clés:**
1. Persistence INSERT-only des trades (aucun UPDATE/DELETE autorisé)
2. Stockage complet des détails de trade (montants, fees, profit, snapshots balances)
3. Support dry-run vs live mode (flag `dry_run`)
4. Stockage JSON des snapshots balances (before/after)
5. Requêtes SQL type-safe via sqlc
6. Accès direct SQLite pour forensics

## Acceptance Criteria (Exhaustive)

### AC1: Trade Record Insertion

**Given** un trade est exécuté et complété (statut COMPLETED ou FAILED)
**When** la méthode `SaveTrade()` est appelée
**Then** un nouvel enregistrement est inséré dans la table `trades`
**And** le `trade_id` est un UUID v4 unique
**And** le `timestamp` est au format ISO 8601 (RFC3339)
**And** tous les champs obligatoires sont renseignés (pair, amount_usd, status)
**And** le flag `dry_run` reflète le mode d'exécution (true/false)
**And** la fonction retourne le `trade_id` généré
**And** l'opération est transactionnelle (ACID)

### AC2: Balance Snapshots Storage

**Given** un trade a capturé les balances before/after
**When** le trade est persisté
**Then** les snapshots sont sérialisés en JSON
**And** le JSON est stocké dans la colonne `snapshots_json` (JSONB)
**And** le JSON contient `balances_before` (map exchange → currency → amount)
**And** le JSON contient `balances_after` (map exchange → currency → amount)
**And** le JSON est valide et parsable
**And** les montants sont stockés avec précision décimale (6 décimales minimum)
**And** les timestamps sont inclus dans les snapshots

### AC3: INSERT-Only Enforcement

**Given** un trade existe dans la base de données
**When** une opération UPDATE est tentée (via SQL direct ou code)
**Then** l'opération est rejetée avec une erreur
**And** le message d'erreur indique "trades table is INSERT-only"
**And** aucune modification n'est appliquée
**And** l'incident est loggé (WARNING level)

**Given** un trade existe dans la base de données
**When** une opération DELETE est tentée
**Then** l'opération est rejetée avec une erreur
**And** le message d'erreur indique "trades table is INSERT-only"
**And** aucune suppression n'est effectuée
**And** l'incident est loggé (WARNING level)

### AC4: Dry-Run vs Live Differentiation

**Given** un trade en mode dry-run est exécuté
**When** le trade est persisté
**Then** le flag `dry_run` est défini à `true`
**And** le trade est stocké dans la même table que les trades LIVE
**And** le format d'enregistrement est identique aux trades LIVE
**And** les logs incluent "dry_run: true"

**Given** un trade en mode LIVE est exécuté
**When** le trade est persisté
**Then** le flag `dry_run` est défini à `false`
**And** le trade est marqué comme trade réel
**And** les logs incluent "dry_run: false"

### AC5: Trade Query Operations

**Given** plusieurs trades sont enregistrés dans la base
**When** je requête `GetTradeByID(trade_id)`
**Then** le trade correspondant est retourné avec tous ses détails
**And** l'opération est type-safe (via sqlc)
**And** une erreur est retournée si le trade n'existe pas

**Given** plusieurs trades sont enregistrés
**When** je requête `ListTrades(limit, offset)`
**Then** une liste paginée de trades est retournée
**And** les trades sont triés par timestamp DESC (plus récent en premier)
**And** le `limit` et `offset` sont respectés
**And** l'opération est performante (<100ms pour 1000 trades)

**Given** des trades existent avec différents statuts
**When** je requête `ListTradesByStatus(status)`
**Then** seuls les trades avec le statut demandé sont retournés
**And** les statuts valides sont: COMPLETED, FAILED, PARTIAL

**Given** des trades existent sur plusieurs jours
**When** je requête `ListTradesByDate(date)`
**Then** seuls les trades de la date spécifiée sont retournés
**And** la date est au format ISO 8601 (YYYY-MM-DD)

**Given** des trades ont été exécutés aujourd'hui
**When** je requête `CountTradesToday()`
**Then** le nombre total de trades aujourd'hui est retourné
**And** la distinction dry-run vs live est possible via paramètre optionnel

**Given** des trades profitables ont été exécutés
**When** je requête `SumProfitToday()`
**Then** la somme des profits nets aujourd'hui est retournée
**And** les trades FAILED (profit négatif) sont inclus dans le calcul
**And** le résultat est en USD avec 2 décimales

### AC6: Direct SQLite Access

**Given** je veux inspecter les trades pour forensics
**When** je me connecte directement à SQLite: `sqlite3 ~/.bot-abritage/trades.db`
**Then** je peux exécuter des requêtes SQL standard
**And** je peux voir tous les trades avec `SELECT * FROM trades`
**And** je peux filtrer par date, statut, dry_run
**And** je peux analyser les snapshots JSON avec `json_extract()`
**And** la base de données est accessible en lecture seule

### AC7: Trade Details Completeness

**Given** un trade est enregistré
**When** je consulte l'enregistrement complet
**Then** les champs suivants sont obligatoires et présents:
- `trade_id` (UUID, primary key)
- `timestamp` (ISO 8601)
- `pair` (ex: "xDai/USDT")
- `buy_exchange` (ex: "AscendEX")
- `sell_exchange` (ex: "Mt Pelerin")
- `amount_usd` (decimal, >0)
- `buy_price` (decimal, >0)
- `sell_price` (decimal, >0)
- `spread_percent` (decimal, peut être négatif si perte)
- `actual_buy_price` (decimal, prix réel exécuté)
- `actual_sell_price` (decimal, prix réel exécuté)
- `total_fees` (decimal, ≥0)
- `profit_gross` (decimal, profit avant fees)
- `profit_net` (decimal, profit après fees)
- `status` (COMPLETED/FAILED/PARTIAL)
- `dry_run` (boolean)
- `duration_ms` (integer, temps d'exécution en ms)
- `snapshots_json` (JSONB, balances before/after)
- `error_message` (text, nullable, rempli si FAILED)
- `created_at` (timestamp, insertion dans DB)

### AC8: Error Handling and Logging

**Given** une insertion de trade échoue (DB error)
**When** l'erreur est détectée
**Then** l'erreur est retournée au caller avec contexte
**And** l'erreur est loggée avec niveau ERROR
**And** le stack trace complet est inclus dans les logs
**And** l'incident est enregistré dans la table `incidents`
**And** aucun trade partiel n'est persisté (transaction rollback)

**Given** une insertion de trade réussit
**When** le trade est persisté
**Then** un log de niveau INFO est émis
**And** le log inclut: trade_id, pair, amount, profit, status, dry_run
**And** les données sensibles (API keys) sont masquées
**And** le log est au format JSON structuré (zerolog)

### AC9: Database Integrity Constraints

**Given** la table `trades` est créée via migration
**When** j'inspecte le schéma
**Then** les contraintes suivantes sont présentes:
- PRIMARY KEY sur `trade_id`
- CHECK constraint: `amount_usd > 0`
- CHECK constraint: `buy_price > 0`
- CHECK constraint: `sell_price > 0`
- CHECK constraint: `total_fees >= 0`
- CHECK constraint: `duration_ms >= 0`
- CHECK constraint: `status IN ('COMPLETED', 'FAILED', 'PARTIAL')`
- NOT NULL sur tous les champs obligatoires
- Index sur `timestamp` pour requêtes temporelles rapides
- Index sur `status` pour filtrage par statut
- Index sur `dry_run` pour séparation dry-run/live

### AC10: Concurrent Insert Safety

**Given** plusieurs trades sont exécutés simultanément (concurrence)
**When** les trades sont persistés en parallèle
**Then** chaque insertion génère un UUID unique
**And** aucune collision de `trade_id` ne se produit
**And** les transactions SQLite sont isolées (SERIALIZABLE)
**And** les performances restent acceptables (<50ms par insert)
**And** aucun deadlock ne se produit

### AC11: Storage Performance

**Given** 10,000 trades sont stockés dans la base
**When** une nouvelle insertion est exécutée
**Then** l'insertion complète en <50ms (P95)
**And** les requêtes `GetTradeByID` complètent en <10ms (P95)
**And** les requêtes `ListTrades` (limit 100) complètent en <100ms (P95)
**And** la taille de la base de données reste raisonnable (<100MB pour 10k trades)
**And** les indexes sont utilisés efficacement (EXPLAIN QUERY PLAN)

### AC12: Backup and Recovery

**Given** la base de données SQLite contient des trades critiques
**When** je souhaite faire une sauvegarde
**Then** je peux copier le fichier `trades.db` pendant que le bot fonctionne
**And** SQLite utilise le mode WAL (Write-Ahead Logging) pour la sécurité
**And** les sauvegardes sont consistantes (ACID)
**And** je peux restaurer une sauvegarde en remplaçant le fichier

### AC13: Forensics and Audit

**Given** je dois investiguer un trade suspect
**When** je consulte la base de données
**Then** je peux tracer le flow complet:
- Balance avant trade (snapshot)
- Prix buy/sell demandés vs réels (slippage)
- Fees appliqués (détaillés)
- Profit calculé vs réel
- Balance après trade (snapshot)
- Timing d'exécution complet (duration_ms)
- Statut final (COMPLETED/FAILED)
**And** les snapshots JSON contiennent TOUTES les balances (xDai + USDT, AscendEX + Mt Pelerin)
**And** les timestamps permettent de corréler avec les logs externes

### AC14: Compliance et Rétention

**Given** des trades ont été exécutés
**When** je dois respecter les obligations fiscales
**Then** les trades sont conservés minimum 90 jours (NFR-COMP-2)
**And** la base SQLite est locale (pas de télémétrie externe)
**And** les trades peuvent être exportés en CSV (Story 6.5, Post-MVP)
**And** les snapshots JSON fournissent la preuve de reconciliation
**And** le flag `dry_run` permet d'exclure les trades simulés des rapports fiscaux

### AC15: Integration with Trading Engine

**Given** le trading engine (Story 5.3) exécute un trade
**When** le trade est complété
**Then** le trading engine appelle `SaveTrade()` automatiquement
**And** la persistence ne bloque PAS l'exécution (async si possible)
**And** une erreur de persistence ne cause PAS de crash du bot
**And** une erreur de persistence déclenche une alerte Telegram
**And** le trade est marqué comme "persistence_pending" si échec

## Technical Implementation Details

### Database Schema (SQLite)

**Migration: `migrations/005_trades.up.sql`**

⚠️ Cette migration est créée par Story 5.3. Story 6.2 utilise le schéma existant et implémente la logique d'immutabilité.

```sql
-- migrations/005_trades.up.sql
-- Created by Story 5.3: Trade Execution with Balance Snapshots
-- Story 6.2 enforces INSERT-only logic on this table

CREATE TABLE IF NOT EXISTS trades (
    -- Primary key
    trade_id TEXT PRIMARY KEY NOT NULL,  -- UUID v4

    -- Temporal data
    timestamp TEXT NOT NULL,  -- ISO 8601 (RFC3339)
    created_at TEXT NOT NULL DEFAULT (datetime('now')),  -- DB insertion time

    -- Trade identification
    pair TEXT NOT NULL,  -- e.g., "xDai/USDT"
    buy_exchange TEXT NOT NULL,  -- e.g., "AscendEX"
    sell_exchange TEXT NOT NULL,  -- e.g., "Mt Pelerin"

    -- Trade parameters (requested)
    amount_usd REAL NOT NULL CHECK (amount_usd > 0),
    buy_price REAL NOT NULL CHECK (buy_price > 0),
    sell_price REAL NOT NULL CHECK (sell_price > 0),
    spread_percent REAL NOT NULL,  -- Can be negative if loss

    -- Trade execution (actual)
    actual_buy_price REAL NOT NULL CHECK (actual_buy_price > 0),
    actual_sell_price REAL NOT NULL CHECK (actual_sell_price > 0),
    total_fees REAL NOT NULL CHECK (total_fees >= 0),
    profit_gross REAL NOT NULL,  -- Before fees
    profit_net REAL NOT NULL,    -- After fees (can be negative)

    -- Trade outcome
    status TEXT NOT NULL CHECK (status IN ('COMPLETED', 'FAILED', 'PARTIAL')),
    dry_run INTEGER NOT NULL DEFAULT 0,  -- 0=LIVE, 1=DRY-RUN (boolean in SQLite)
    duration_ms INTEGER NOT NULL CHECK (duration_ms >= 0),

    -- Balance snapshots (JSONB)
    snapshots_json TEXT NOT NULL,  -- JSON: {balances_before: {...}, balances_after: {...}}

    -- Error details (if FAILED)
    error_message TEXT,  -- Nullable, populated only if status=FAILED
    error_code TEXT,     -- Nullable, error code for categorization

    -- Order IDs (for exchange reconciliation)
    buy_order_id TEXT,   -- Exchange buy order ID
    sell_order_id TEXT,  -- Exchange sell order ID

    -- Execution state tracking
    state TEXT,  -- Final state: SOLD, FAILED, etc.
    state_history TEXT   -- JSON array of state transitions
);

-- Indexes for efficient queries
CREATE INDEX IF NOT EXISTS idx_trades_timestamp ON trades(timestamp DESC);
CREATE INDEX IF NOT EXISTS idx_trades_status ON trades(status);
CREATE INDEX IF NOT EXISTS idx_trades_dry_run ON trades(dry_run);
CREATE INDEX IF NOT EXISTS idx_trades_created_at ON trades(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_trades_pair ON trades(pair);

-- Composite index for daily profit queries
CREATE INDEX IF NOT EXISTS idx_trades_date_dry_run ON trades(
    date(timestamp),
    dry_run
);
```

**Migration: `migrations/005_trades.down.sql`**

```sql
-- migrations/005_trades.down.sql
-- Rollback: drop trades table and all indexes

DROP INDEX IF EXISTS idx_trades_date_dry_run;
DROP INDEX IF EXISTS idx_trades_pair;
DROP INDEX IF EXISTS idx_trades_created_at;
DROP INDEX IF EXISTS idx_trades_dry_run;
DROP INDEX IF EXISTS idx_trades_status;
DROP INDEX IF EXISTS idx_trades_timestamp;

DROP TABLE IF EXISTS trades;
```

### sqlc Queries

**File: `queries/trades.sql`**

```sql
-- name: InsertTrade :one
-- Insert a new trade record (IMMUTABLE - no UPDATE allowed)
INSERT INTO trades (
    trade_id,
    timestamp,
    pair,
    buy_exchange,
    sell_exchange,
    amount_usd,
    buy_price,
    sell_price,
    spread_percent,
    actual_buy_price,
    actual_sell_price,
    total_fees,
    profit_gross,
    profit_net,
    status,
    dry_run,
    duration_ms,
    snapshots_json,
    error_message,
    error_code,
    buy_order_id,
    sell_order_id,
    state,
    state_history
) VALUES (
    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
)
RETURNING *;

-- name: GetTradeByID :one
-- Retrieve a single trade by ID
SELECT * FROM trades
WHERE trade_id = ?
LIMIT 1;

-- name: ListTrades :many
-- List trades with pagination (newest first)
SELECT * FROM trades
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: ListTradesByStatus :many
-- List trades filtered by status
SELECT * FROM trades
WHERE status = ?
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: ListTradesByDateRange :many
-- List trades within a date range
SELECT * FROM trades
WHERE timestamp >= ? AND timestamp < ?
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;

-- name: CountTradesToday :one
-- Count trades executed today
SELECT COUNT(*) as total
FROM trades
WHERE date(timestamp) = date('now')
  AND (? = -1 OR dry_run = ?);  -- Filter by dry_run if specified

-- name: SumProfitToday :one
-- Sum profit for today's trades
SELECT COALESCE(SUM(profit_net), 0.0) as total_profit
FROM trades
WHERE date(timestamp) = date('now')
  AND status = 'COMPLETED'
  AND (? = -1 OR dry_run = ?);  -- Filter by dry_run if specified

-- name: SumProfitLast7Days :one
-- Sum profit for last 7 days
SELECT COALESCE(SUM(profit_net), 0.0) as total_profit
FROM trades
WHERE timestamp >= datetime('now', '-7 days')
  AND status = 'COMPLETED'
  AND (? = -1 OR dry_run = ?);

-- name: SumProfitLast30Days :one
-- Sum profit for last 30 days
SELECT COALESCE(SUM(profit_net), 0.0) as total_profit
FROM trades
WHERE timestamp >= datetime('now', '-30 days')
  AND status = 'COMPLETED'
  AND (? = -1 OR dry_run = ?);

-- name: GetTradeStats :one
-- Get aggregate statistics for all trades
SELECT
    COUNT(*) as total_trades,
    COUNT(CASE WHEN status = 'COMPLETED' THEN 1 END) as completed_trades,
    COUNT(CASE WHEN status = 'FAILED' THEN 1 END) as failed_trades,
    COUNT(CASE WHEN dry_run = 1 THEN 1 END) as dry_run_trades,
    COALESCE(SUM(profit_net), 0.0) as total_profit,
    COALESCE(AVG(profit_net), 0.0) as avg_profit,
    COALESCE(MAX(profit_net), 0.0) as max_profit,
    COALESCE(MIN(profit_net), 0.0) as min_profit
FROM trades
WHERE status = 'COMPLETED';

-- name: GetRecentTrades :many
-- Get N most recent trades
SELECT * FROM trades
ORDER BY timestamp DESC
LIMIT ?;

-- name: GetTradesByPair :many
-- Get trades for a specific trading pair
SELECT * FROM trades
WHERE pair = ?
ORDER BY timestamp DESC
LIMIT ? OFFSET ?;
```

### Go Data Structures

**File: `internal/storage/trades/types.go`**

```go
// internal/storage/trades/types.go
package trades

import (
	"time"
)

// TradeStatus represents the outcome of a trade.
type TradeStatus string

const (
	TradeStatusCompleted TradeStatus = "COMPLETED"
	TradeStatusFailed    TradeStatus = "FAILED"
	TradeStatusPartial   TradeStatus = "PARTIAL"
)

// String returns the string representation of the status.
func (s TradeStatus) String() string {
	return string(s)
}

// IsValid returns true if status is valid.
func (s TradeStatus) IsValid() bool {
	switch s {
	case TradeStatusCompleted, TradeStatusFailed, TradeStatusPartial:
		return true
	default:
		return false
	}
}

// TradeRecord represents a complete trade record for persistence.
type TradeRecord struct {
	// Primary key
	TradeID string `json:"trade_id" db:"trade_id"`

	// Temporal data
	Timestamp time.Time `json:"timestamp" db:"timestamp"`
	CreatedAt time.Time `json:"created_at" db:"created_at"`

	// Trade identification
	Pair         string `json:"pair" db:"pair"`
	BuyExchange  string `json:"buy_exchange" db:"buy_exchange"`
	SellExchange string `json:"sell_exchange" db:"sell_exchange"`

	// Trade parameters (requested)
	AmountUSD     float64 `json:"amount_usd" db:"amount_usd"`
	BuyPrice      float64 `json:"buy_price" db:"buy_price"`
	SellPrice     float64 `json:"sell_price" db:"sell_price"`
	SpreadPercent float64 `json:"spread_percent" db:"spread_percent"`

	// Trade execution (actual)
	ActualBuyPrice  float64 `json:"actual_buy_price" db:"actual_buy_price"`
	ActualSellPrice float64 `json:"actual_sell_price" db:"actual_sell_price"`
	TotalFees       float64 `json:"total_fees" db:"total_fees"`
	ProfitGross     float64 `json:"profit_gross" db:"profit_gross"`
	ProfitNet       float64 `json:"profit_net" db:"profit_net"`

	// Trade outcome
	Status     TradeStatus `json:"status" db:"status"`
	DryRun     bool        `json:"dry_run" db:"dry_run"`
	DurationMs int64       `json:"duration_ms" db:"duration_ms"`

	// Balance snapshots
	SnapshotsJSON string `json:"snapshots_json" db:"snapshots_json"` // Marshalled BalanceSnapshots

	// Error details (if FAILED)
	ErrorMessage *string `json:"error_message,omitempty" db:"error_message"`
	ErrorCode    *string `json:"error_code,omitempty" db:"error_code"`

	// Order IDs
	BuyOrderID  *string `json:"buy_order_id,omitempty" db:"buy_order_id"`
	SellOrderID *string `json:"sell_order_id,omitempty" db:"sell_order_id"`

	// State tracking
	State        *string `json:"state,omitempty" db:"state"`
	StateHistory *string `json:"state_history,omitempty" db:"state_history"`
}

// BalanceSnapshots contains before/after balance snapshots.
type BalanceSnapshots struct {
	BalancesBefore map[string]map[string]float64 `json:"balances_before"` // exchange → currency → amount
	BalancesAfter  map[string]map[string]float64 `json:"balances_after"`  // exchange → currency → amount
	Timestamp      time.Time                     `json:"timestamp"`
}

// ExchangeBalance represents balances for a single exchange.
type ExchangeBalance struct {
	Exchange  string             `json:"exchange"`
	Balances  map[string]float64 `json:"balances"` // currency → amount
	Timestamp time.Time          `json:"timestamp"`
}

// NewBalanceSnapshots creates a new balance snapshots container.
func NewBalanceSnapshots() *BalanceSnapshots {
	return &BalanceSnapshots{
		BalancesBefore: make(map[string]map[string]float64),
		BalancesAfter:  make(map[string]map[string]float64),
		Timestamp:      time.Now().UTC(),
	}
}

// SetBalanceBefore sets balance for an exchange and currency (before trade).
func (bs *BalanceSnapshots) SetBalanceBefore(exchange, currency string, amount float64) {
	if bs.BalancesBefore[exchange] == nil {
		bs.BalancesBefore[exchange] = make(map[string]float64)
	}
	bs.BalancesBefore[exchange][currency] = amount
}

// SetBalanceAfter sets balance for an exchange and currency (after trade).
func (bs *BalanceSnapshots) SetBalanceAfter(exchange, currency string, amount float64) {
	if bs.BalancesAfter[exchange] == nil {
		bs.BalancesAfter[exchange] = make(map[string]float64)
	}
	bs.BalancesAfter[exchange][currency] = amount
}

// GetBalanceBefore gets balance for an exchange and currency (before trade).
func (bs *BalanceSnapshots) GetBalanceBefore(exchange, currency string) (float64, bool) {
	if bs.BalancesBefore[exchange] == nil {
		return 0, false
	}
	amount, ok := bs.BalancesBefore[exchange][currency]
	return amount, ok
}

// GetBalanceAfter gets balance for an exchange and currency (after trade).
func (bs *BalanceSnapshots) GetBalanceAfter(exchange, currency string) (float64, bool) {
	if bs.BalancesAfter[exchange] == nil {
		return 0, false
	}
	amount, ok := bs.BalancesAfter[exchange][currency]
	return amount, ok
}

// Validate checks if balance snapshots are valid.
func (bs *BalanceSnapshots) Validate() error {
	if len(bs.BalancesBefore) == 0 {
		return fmt.Errorf("balances_before is empty")
	}
	if len(bs.BalancesAfter) == 0 {
		return fmt.Errorf("balances_after is empty")
	}

	// Check that all balances are non-negative
	for exchange, currencies := range bs.BalancesBefore {
		for currency, amount := range currencies {
			if amount < 0 {
				return fmt.Errorf("negative balance_before: %s.%s = %.6f", exchange, currency, amount)
			}
		}
	}

	for exchange, currencies := range bs.BalancesAfter {
		for currency, amount := range currencies {
			if amount < 0 {
				return fmt.Errorf("negative balance_after: %s.%s = %.6f", exchange, currency, amount)
			}
		}
	}

	return nil
}
```

### Trade Repository Implementation

**File: `internal/storage/trades/repository.go`**

```go
// internal/storage/trades/repository.go
package trades

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
	"time"

	"github.com/google/uuid"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/storage/sqlc"
)

// Repository manages trade persistence (IMMUTABLE - INSERT-only).
type Repository struct {
	db      *sql.DB
	queries *sqlc.Queries
}

// NewRepository creates a new trade repository.
func NewRepository(db *sql.DB) *Repository {
	return &Repository{
		db:      db,
		queries: sqlc.New(db),
	}
}

// SaveTrade persists a trade record to the database (IMMUTABLE - INSERT-only).
// CRITICAL: This operation is INSERT-only. Trades can NEVER be updated or deleted.
func (r *Repository) SaveTrade(ctx context.Context, trade *TradeRecord) (string, error) {
	// Generate UUID if not provided
	if trade.TradeID == "" {
		trade.TradeID = uuid.New().String()
	}

	// Validate trade record
	if err := r.validateTradeRecord(trade); err != nil {
		return "", fmt.Errorf("invalid trade record: %w", err)
	}

	// Marshal balance snapshots to JSON
	snapshotsJSON, err := r.marshalSnapshots(trade)
	if err != nil {
		return "", fmt.Errorf("marshalling balance snapshots: %w", err)
	}

	trade.SnapshotsJSON = snapshotsJSON

	// Ensure timestamp is UTC
	if trade.Timestamp.IsZero() {
		trade.Timestamp = time.Now().UTC()
	} else {
		trade.Timestamp = trade.Timestamp.UTC()
	}

	// Convert boolean to integer for SQLite (0=false, 1=true)
	dryRunInt := 0
	if trade.DryRun {
		dryRunInt = 1
	}

	// Insert trade record via sqlc
	params := sqlc.InsertTradeParams{
		TradeID:         trade.TradeID,
		Timestamp:       trade.Timestamp.Format(time.RFC3339),
		Pair:            trade.Pair,
		BuyExchange:     trade.BuyExchange,
		SellExchange:    trade.SellExchange,
		AmountUsd:       trade.AmountUSD,
		BuyPrice:        trade.BuyPrice,
		SellPrice:       trade.SellPrice,
		SpreadPercent:   trade.SpreadPercent,
		ActualBuyPrice:  trade.ActualBuyPrice,
		ActualSellPrice: trade.ActualSellPrice,
		TotalFees:       trade.TotalFees,
		ProfitGross:     trade.ProfitGross,
		ProfitNet:       trade.ProfitNet,
		Status:          trade.Status.String(),
		DryRun:          int64(dryRunInt),
		DurationMs:      trade.DurationMs,
		SnapshotsJson:   snapshotsJSON,
		ErrorMessage:    sqlNullString(trade.ErrorMessage),
		ErrorCode:       sqlNullString(trade.ErrorCode),
		BuyOrderID:      sqlNullString(trade.BuyOrderID),
		SellOrderID:     sqlNullString(trade.SellOrderID),
		State:           sqlNullString(trade.State),
		StateHistory:    sqlNullString(trade.StateHistory),
	}

	result, err := r.queries.InsertTrade(ctx, params)
	if err != nil {
		log.Error().
			Err(err).
			Str("trade_id", trade.TradeID).
			Str("pair", trade.Pair).
			Float64("amount_usd", trade.AmountUSD).
			Msg("failed to insert trade record")

		return "", fmt.Errorf("inserting trade record: %w", err)
	}

	log.Info().
		Str("trade_id", result.TradeID).
		Str("pair", result.Pair).
		Float64("amount_usd", result.AmountUsd).
		Float64("profit_net", result.ProfitNet).
		Str("status", result.Status).
		Bool("dry_run", result.DryRun > 0).
		Int64("duration_ms", result.DurationMs).
		Msg("trade persisted successfully (IMMUTABLE)")

	return result.TradeID, nil
}

// GetTradeByID retrieves a trade by ID.
func (r *Repository) GetTradeByID(ctx context.Context, tradeID string) (*TradeRecord, error) {
	row, err := r.queries.GetTradeByID(ctx, tradeID)
	if err != nil {
		if err == sql.ErrNoRows {
			return nil, fmt.Errorf("trade not found: %s", tradeID)
		}
		return nil, fmt.Errorf("querying trade: %w", err)
	}

	return r.rowToTradeRecord(row), nil
}

// ListTrades lists trades with pagination.
func (r *Repository) ListTrades(ctx context.Context, limit, offset int32) ([]*TradeRecord, error) {
	params := sqlc.ListTradesParams{
		Limit:  limit,
		Offset: offset,
	}

	rows, err := r.queries.ListTrades(ctx, params)
	if err != nil {
		return nil, fmt.Errorf("listing trades: %w", err)
	}

	trades := make([]*TradeRecord, len(rows))
	for i, row := range rows {
		trades[i] = r.rowToTradeRecord(row)
	}

	return trades, nil
}

// ListTradesByStatus lists trades filtered by status.
func (r *Repository) ListTradesByStatus(ctx context.Context, status TradeStatus, limit, offset int32) ([]*TradeRecord, error) {
	params := sqlc.ListTradesByStatusParams{
		Status: status.String(),
		Limit:  limit,
		Offset: offset,
	}

	rows, err := r.queries.ListTradesByStatus(ctx, params)
	if err != nil {
		return nil, fmt.Errorf("listing trades by status: %w", err)
	}

	trades := make([]*TradeRecord, len(rows))
	for i, row := range rows {
		trades[i] = r.rowToTradeRecord(row)
	}

	return trades, nil
}

// CountTradesToday counts trades executed today.
// dryRun: -1 = all trades, 0 = LIVE only, 1 = dry-run only
func (r *Repository) CountTradesToday(ctx context.Context, dryRun int32) (int64, error) {
	params := sqlc.CountTradesTodayParams{
		Column1: dryRun,
		DryRun:  dryRun,
	}

	count, err := r.queries.CountTradesToday(ctx, params)
	if err != nil {
		return 0, fmt.Errorf("counting trades today: %w", err)
	}

	return count, nil
}

// SumProfitToday sums profit for today's trades.
// dryRun: -1 = all trades, 0 = LIVE only, 1 = dry-run only
func (r *Repository) SumProfitToday(ctx context.Context, dryRun int32) (float64, error) {
	params := sqlc.SumProfitTodayParams{
		Column1: dryRun,
		DryRun:  dryRun,
	}

	profit, err := r.queries.SumProfitToday(ctx, params)
	if err != nil {
		return 0, fmt.Errorf("summing profit today: %w", err)
	}

	return profit, nil
}

// GetTradeStats returns aggregate statistics for all trades.
func (r *Repository) GetTradeStats(ctx context.Context) (*sqlc.GetTradeStatsRow, error) {
	stats, err := r.queries.GetTradeStats(ctx)
	if err != nil {
		return nil, fmt.Errorf("getting trade stats: %w", err)
	}

	return &stats, nil
}

// GetRecentTrades gets N most recent trades.
func (r *Repository) GetRecentTrades(ctx context.Context, limit int32) ([]*TradeRecord, error) {
	rows, err := r.queries.GetRecentTrades(ctx, limit)
	if err != nil {
		return nil, fmt.Errorf("getting recent trades: %w", err)
	}

	trades := make([]*TradeRecord, len(rows))
	for i, row := range rows {
		trades[i] = r.rowToTradeRecord(row)
	}

	return trades, nil
}

// validateTradeRecord validates a trade record before insertion.
func (r *Repository) validateTradeRecord(trade *TradeRecord) error {
	if trade.Pair == "" {
		return fmt.Errorf("pair is required")
	}

	if trade.BuyExchange == "" {
		return fmt.Errorf("buy_exchange is required")
	}

	if trade.SellExchange == "" {
		return fmt.Errorf("sell_exchange is required")
	}

	if trade.AmountUSD <= 0 {
		return fmt.Errorf("amount_usd must be positive: %.2f", trade.AmountUSD)
	}

	if trade.BuyPrice <= 0 {
		return fmt.Errorf("buy_price must be positive: %.6f", trade.BuyPrice)
	}

	if trade.SellPrice <= 0 {
		return fmt.Errorf("sell_price must be positive: %.6f", trade.SellPrice)
	}

	if trade.ActualBuyPrice <= 0 {
		return fmt.Errorf("actual_buy_price must be positive: %.6f", trade.ActualBuyPrice)
	}

	if trade.ActualSellPrice <= 0 {
		return fmt.Errorf("actual_sell_price must be positive: %.6f", trade.ActualSellPrice)
	}

	if trade.TotalFees < 0 {
		return fmt.Errorf("total_fees cannot be negative: %.6f", trade.TotalFees)
	}

	if trade.DurationMs < 0 {
		return fmt.Errorf("duration_ms cannot be negative: %d", trade.DurationMs)
	}

	if !trade.Status.IsValid() {
		return fmt.Errorf("invalid status: %s", trade.Status)
	}

	return nil
}

// marshalSnapshots marshals balance snapshots to JSON string.
func (r *Repository) marshalSnapshots(trade *TradeRecord) (string, error) {
	// Note: The snapshots should be set externally before calling SaveTrade.
	// This function expects SnapshotsJSON to be populated or parses from a BalanceSnapshots object.

	// If SnapshotsJSON is already set, validate it
	if trade.SnapshotsJSON != "" {
		var snapshots BalanceSnapshots
		if err := json.Unmarshal([]byte(trade.SnapshotsJSON), &snapshots); err != nil {
			return "", fmt.Errorf("invalid snapshots JSON: %w", err)
		}

		if err := snapshots.Validate(); err != nil {
			return "", fmt.Errorf("invalid balance snapshots: %w", err)
		}

		return trade.SnapshotsJSON, nil
	}

	// If not set, return error (caller must provide snapshots)
	return "", fmt.Errorf("snapshots_json is required but empty")
}

// rowToTradeRecord converts a sqlc row to TradeRecord.
func (r *Repository) rowToTradeRecord(row sqlc.Trade) *TradeRecord {
	// Parse timestamp
	timestamp, _ := time.Parse(time.RFC3339, row.Timestamp)
	createdAt, _ := time.Parse(time.RFC3339, row.CreatedAt)

	return &TradeRecord{
		TradeID:         row.TradeID,
		Timestamp:       timestamp,
		CreatedAt:       createdAt,
		Pair:            row.Pair,
		BuyExchange:     row.BuyExchange,
		SellExchange:    row.SellExchange,
		AmountUSD:       row.AmountUsd,
		BuyPrice:        row.BuyPrice,
		SellPrice:       row.SellPrice,
		SpreadPercent:   row.SpreadPercent,
		ActualBuyPrice:  row.ActualBuyPrice,
		ActualSellPrice: row.ActualSellPrice,
		TotalFees:       row.TotalFees,
		ProfitGross:     row.ProfitGross,
		ProfitNet:       row.ProfitNet,
		Status:          TradeStatus(row.Status),
		DryRun:          row.DryRun > 0,
		DurationMs:      row.DurationMs,
		SnapshotsJSON:   row.SnapshotsJson,
		ErrorMessage:    nullStringToPtr(row.ErrorMessage),
		ErrorCode:       nullStringToPtr(row.ErrorCode),
		BuyOrderID:      nullStringToPtr(row.BuyOrderID),
		SellOrderID:     nullStringToPtr(row.SellOrderID),
		State:           nullStringToPtr(row.State),
		StateHistory:    nullStringToPtr(row.StateHistory),
	}
}

// sqlNullString converts *string to sql.NullString.
func sqlNullString(s *string) sql.NullString {
	if s == nil {
		return sql.NullString{Valid: false}
	}
	return sql.NullString{String: *s, Valid: true}
}

// nullStringToPtr converts sql.NullString to *string.
func nullStringToPtr(ns sql.NullString) *string {
	if !ns.Valid {
		return nil
	}
	return &ns.String
}
```

### Immutability Guard Implementation

**File: `internal/storage/trades/immutability_guard.go`**

```go
// internal/storage/trades/immutability_guard.go
package trades

import (
	"context"
	"database/sql"
	"fmt"

	"github.com/rs/zerolog/log"
)

// ImmutabilityGuard enforces INSERT-only operations on trades table.
// CRITICAL: Prevents UPDATE and DELETE operations on trade records.
type ImmutabilityGuard struct {
	db *sql.DB
}

// NewImmutabilityGuard creates a new immutability guard.
func NewImmutabilityGuard(db *sql.DB) *ImmutabilityGuard {
	return &ImmutabilityGuard{db: db}
}

// PreventUpdate prevents UPDATE operations on trades table.
// This function should be called during application initialization to set up triggers.
func (g *ImmutabilityGuard) PreventUpdate(ctx context.Context) error {
	// SQLite trigger to prevent UPDATE on trades table
	triggerSQL := `
	CREATE TRIGGER IF NOT EXISTS prevent_trade_update
	BEFORE UPDATE ON trades
	FOR EACH ROW
	BEGIN
		SELECT RAISE(ABORT, 'trades table is INSERT-only: UPDATE operations are forbidden');
	END;
	`

	_, err := g.db.ExecContext(ctx, triggerSQL)
	if err != nil {
		return fmt.Errorf("creating UPDATE prevention trigger: %w", err)
	}

	log.Info().Msg("immutability guard: UPDATE prevention trigger created")
	return nil
}

// PreventDelete prevents DELETE operations on trades table.
// This function should be called during application initialization to set up triggers.
func (g *ImmutabilityGuard) PreventDelete(ctx context.Context) error {
	// SQLite trigger to prevent DELETE on trades table
	triggerSQL := `
	CREATE TRIGGER IF NOT EXISTS prevent_trade_delete
	BEFORE DELETE ON trades
	FOR EACH ROW
	BEGIN
		SELECT RAISE(ABORT, 'trades table is INSERT-only: DELETE operations are forbidden');
	END;
	`

	_, err := g.db.ExecContext(ctx, triggerSQL)
	if err != nil {
		return fmt.Errorf("creating DELETE prevention trigger: %w", err)
	}

	log.Info().Msg("immutability guard: DELETE prevention trigger created")
	return nil
}

// EnableImmutability enables all immutability guards.
// This must be called during application startup after database migrations.
func (g *ImmutabilityGuard) EnableImmutability(ctx context.Context) error {
	log.Info().Msg("enabling immutability guards for trades table")

	if err := g.PreventUpdate(ctx); err != nil {
		return fmt.Errorf("enabling UPDATE prevention: %w", err)
	}

	if err := g.PreventDelete(ctx); err != nil {
		return fmt.Errorf("enabling DELETE prevention: %w", err)
	}

	log.Info().Msg("immutability guards enabled successfully: trades table is now INSERT-only")
	return nil
}

// VerifyImmutability verifies that immutability triggers are in place.
func (g *ImmutabilityGuard) VerifyImmutability(ctx context.Context) error {
	// Check if triggers exist
	query := `
	SELECT name FROM sqlite_master
	WHERE type = 'trigger'
	AND (name = 'prevent_trade_update' OR name = 'prevent_trade_delete')
	ORDER BY name;
	`

	rows, err := g.db.QueryContext(ctx, query)
	if err != nil {
		return fmt.Errorf("querying triggers: %w", err)
	}
	defer rows.Close()

	triggers := make([]string, 0, 2)
	for rows.Next() {
		var name string
		if err := rows.Scan(&name); err != nil {
			return fmt.Errorf("scanning trigger name: %w", err)
		}
		triggers = append(triggers, name)
	}

	// Verify both triggers exist
	if len(triggers) != 2 {
		return fmt.Errorf("immutability triggers missing: found %d, expected 2", len(triggers))
	}

	log.Info().
		Strs("triggers", triggers).
		Msg("immutability verification passed: all triggers in place")

	return nil
}
```

### Initialization and Setup

**File: `internal/storage/trades/init.go`**

```go
// internal/storage/trades/init.go
package trades

import (
	"context"
	"database/sql"
	"fmt"

	"github.com/rs/zerolog/log"
)

// InitializeTradeStorage initializes trade storage with immutability guards.
// This function must be called during application startup after database migrations.
func InitializeTradeStorage(ctx context.Context, db *sql.DB) error {
	log.Info().Msg("initializing trade storage with immutability guards")

	// Create immutability guard
	guard := NewImmutabilityGuard(db)

	// Enable immutability (create triggers)
	if err := guard.EnableImmutability(ctx); err != nil {
		return fmt.Errorf("enabling immutability: %w", err)
	}

	// Verify immutability is active
	if err := guard.VerifyImmutability(ctx); err != nil {
		return fmt.Errorf("verifying immutability: %w", err)
	}

	log.Info().Msg("trade storage initialized successfully: trades table is IMMUTABLE (INSERT-only)")
	return nil
}
```

### Balance Snapshots Utility

**File: `internal/storage/trades/snapshots.go`**

```go
// internal/storage/trades/snapshots.go
package trades

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/exchanges"
)

// SnapshotManager manages balance snapshots for trades.
type SnapshotManager struct {
	ascendexClient  exchanges.Client
	mtpelerinClient exchanges.Client
}

// NewSnapshotManager creates a new snapshot manager.
func NewSnapshotManager(ascendex, mtpelerin exchanges.Client) *SnapshotManager {
	return &SnapshotManager{
		ascendexClient:  ascendex,
		mtpelerinClient: mtpelerin,
	}
}

// CaptureBalances captures current balances from all exchanges.
func (sm *SnapshotManager) CaptureBalances(ctx context.Context) (*BalanceSnapshots, error) {
	snapshots := NewBalanceSnapshots()

	log.Debug().Msg("capturing balances from exchanges")

	// Capture AscendEX balances
	ascendexBalances, err := sm.captureAscendEXBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("capturing AscendEX balances: %w", err)
	}

	for currency, amount := range ascendexBalances {
		snapshots.BalancesBefore["AscendEX"][currency] = amount
	}

	// Capture Mt Pelerin balances
	mtpelerinBalances, err := sm.captureMtPelerinBalances(ctx)
	if err != nil {
		return nil, fmt.Errorf("capturing Mt Pelerin balances: %w", err)
	}

	for currency, amount := range mtpelerinBalances {
		snapshots.BalancesBefore["MtPelerin"][currency] = amount
	}

	log.Info().
		Interface("ascendex", ascendexBalances).
		Interface("mtpelerin", mtpelerinBalances).
		Msg("balances captured successfully")

	return snapshots, nil
}

// captureAscendEXBalances captures balances from AscendEX.
func (sm *SnapshotManager) captureAscendEXBalances(ctx context.Context) (map[string]float64, error) {
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	balances := make(map[string]float64)

	// Get USDT balance
	usdtBalance, err := sm.ascendexClient.GetBalance(ctx, "USDT")
	if err != nil {
		return nil, fmt.Errorf("getting USDT balance: %w", err)
	}
	balances["USDT"] = usdtBalance

	// Get xDai balance
	xDaiBalance, err := sm.ascendexClient.GetBalance(ctx, "xDai")
	if err != nil {
		return nil, fmt.Errorf("getting xDai balance: %w", err)
	}
	balances["xDai"] = xDaiBalance

	return balances, nil
}

// captureMtPelerinBalances captures balances from Mt Pelerin.
func (sm *SnapshotManager) captureMtPelerinBalances(ctx context.Context) (map[string]float64, error) {
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	balances := make(map[string]float64)

	// Get USDT balance
	usdtBalance, err := sm.mtpelerinClient.GetBalance(ctx, "USDT")
	if err != nil {
		return nil, fmt.Errorf("getting USDT balance: %w", err)
	}
	balances["USDT"] = usdtBalance

	// Get xDai balance
	xDaiBalance, err := sm.mtpelerinClient.GetBalance(ctx, "xDai")
	if err != nil {
		return nil, fmt.Errorf("getting xDai balance: %w", err)
	}
	balances["xDai"] = xDaiBalance

	return balances, nil
}

// MarshalSnapshots marshals balance snapshots to JSON string.
func MarshalSnapshots(snapshots *BalanceSnapshots) (string, error) {
	if err := snapshots.Validate(); err != nil {
		return "", fmt.Errorf("invalid snapshots: %w", err)
	}

	jsonBytes, err := json.Marshal(snapshots)
	if err != nil {
		return "", fmt.Errorf("marshalling snapshots: %w", err)
	}

	return string(jsonBytes), nil
}

// UnmarshalSnapshots unmarshals JSON string to balance snapshots.
func UnmarshalSnapshots(jsonStr string) (*BalanceSnapshots, error) {
	var snapshots BalanceSnapshots
	if err := json.Unmarshal([]byte(jsonStr), &snapshots); err != nil {
		return nil, fmt.Errorf("unmarshalling snapshots: %w", err)
	}

	if err := snapshots.Validate(); err != nil {
		return nil, fmt.Errorf("invalid snapshots after unmarshal: %w", err)
	}

	return &snapshots, nil
}
```

## Testing Instructions

### Unit Tests

**File: `internal/storage/trades/repository_test.go`**

```go
// internal/storage/trades/repository_test.go
package trades

import (
	"context"
	"database/sql"
	"testing"
	"time"

	_ "github.com/mattn/go-sqlite3"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func setupTestDB(t *testing.T) (*sql.DB, func()) {
	db, err := sql.Open("sqlite3", ":memory:")
	require.NoError(t, err)

	// Create trades table
	_, err = db.Exec(`
	CREATE TABLE trades (
		trade_id TEXT PRIMARY KEY,
		timestamp TEXT NOT NULL,
		created_at TEXT NOT NULL DEFAULT (datetime('now')),
		pair TEXT NOT NULL,
		buy_exchange TEXT NOT NULL,
		sell_exchange TEXT NOT NULL,
		amount_usd REAL NOT NULL CHECK (amount_usd > 0),
		buy_price REAL NOT NULL CHECK (buy_price > 0),
		sell_price REAL NOT NULL CHECK (sell_price > 0),
		spread_percent REAL NOT NULL,
		actual_buy_price REAL NOT NULL CHECK (actual_buy_price > 0),
		actual_sell_price REAL NOT NULL CHECK (actual_sell_price > 0),
		total_fees REAL NOT NULL CHECK (total_fees >= 0),
		profit_gross REAL NOT NULL,
		profit_net REAL NOT NULL,
		status TEXT NOT NULL CHECK (status IN ('COMPLETED', 'FAILED', 'PARTIAL')),
		dry_run INTEGER NOT NULL DEFAULT 0,
		duration_ms INTEGER NOT NULL CHECK (duration_ms >= 0),
		snapshots_json TEXT NOT NULL,
		error_message TEXT,
		error_code TEXT,
		buy_order_id TEXT,
		sell_order_id TEXT,
		state TEXT,
		state_history TEXT
	);
	`)
	require.NoError(t, err)

	cleanup := func() {
		db.Close()
	}

	return db, cleanup
}

func TestRepository_SaveTrade(t *testing.T) {
	db, cleanup := setupTestDB(t)
	defer cleanup()

	repo := NewRepository(db)
	ctx := context.Background()

	// Create test snapshots
	snapshots := NewBalanceSnapshots()
	snapshots.SetBalanceBefore("AscendEX", "USDT", 1000.0)
	snapshots.SetBalanceBefore("AscendEX", "xDai", 0.0)
	snapshots.SetBalanceBefore("MtPelerin", "USDT", 1000.0)
	snapshots.SetBalanceBefore("MtPelerin", "xDai", 0.0)

	snapshots.SetBalanceAfter("AscendEX", "USDT", 900.0)
	snapshots.SetBalanceAfter("AscendEX", "xDai", 0.0)
	snapshots.SetBalanceAfter("MtPelerin", "USDT", 1105.0)
	snapshots.SetBalanceAfter("MtPelerin", "xDai", 0.0)

	snapshotsJSON, err := MarshalSnapshots(snapshots)
	require.NoError(t, err)

	trade := &TradeRecord{
		Timestamp:       time.Now().UTC(),
		Pair:            "xDai/USDT",
		BuyExchange:     "AscendEX",
		SellExchange:    "MtPelerin",
		AmountUSD:       100.0,
		BuyPrice:        0.99,
		SellPrice:       1.01,
		SpreadPercent:   2.0,
		ActualBuyPrice:  0.991,
		ActualSellPrice: 1.009,
		TotalFees:       0.20,
		ProfitGross:     1.80,
		ProfitNet:       1.60,
		Status:          TradeStatusCompleted,
		DryRun:          false,
		DurationMs:      5000,
		SnapshotsJSON:   snapshotsJSON,
	}

	tradeID, err := repo.SaveTrade(ctx, trade)
	require.NoError(t, err)
	assert.NotEmpty(t, tradeID)
}

func TestRepository_GetTradeByID(t *testing.T) {
	db, cleanup := setupTestDB(t)
	defer cleanup()

	repo := NewRepository(db)
	ctx := context.Background()

	// Save a trade first
	snapshots := NewBalanceSnapshots()
	snapshots.SetBalanceBefore("AscendEX", "USDT", 1000.0)
	snapshots.SetBalanceAfter("AscendEX", "USDT", 900.0)

	snapshotsJSON, _ := MarshalSnapshots(snapshots)

	trade := &TradeRecord{
		Timestamp:       time.Now().UTC(),
		Pair:            "xDai/USDT",
		BuyExchange:     "AscendEX",
		SellExchange:    "MtPelerin",
		AmountUSD:       100.0,
		BuyPrice:        0.99,
		SellPrice:       1.01,
		SpreadPercent:   2.0,
		ActualBuyPrice:  0.99,
		ActualSellPrice: 1.01,
		TotalFees:       0.20,
		ProfitGross:     2.00,
		ProfitNet:       1.80,
		Status:          TradeStatusCompleted,
		DryRun:          false,
		DurationMs:      3000,
		SnapshotsJSON:   snapshotsJSON,
	}

	tradeID, err := repo.SaveTrade(ctx, trade)
	require.NoError(t, err)

	// Retrieve the trade
	retrieved, err := repo.GetTradeByID(ctx, tradeID)
	require.NoError(t, err)
	assert.Equal(t, tradeID, retrieved.TradeID)
	assert.Equal(t, "xDai/USDT", retrieved.Pair)
	assert.Equal(t, TradeStatusCompleted, retrieved.Status)
	assert.False(t, retrieved.DryRun)
}

func TestRepository_CountTradesToday(t *testing.T) {
	db, cleanup := setupTestDB(t)
	defer cleanup()

	repo := NewRepository(db)
	ctx := context.Background()

	// Save multiple trades
	for i := 0; i < 5; i++ {
		snapshots := NewBalanceSnapshots()
		snapshots.SetBalanceBefore("AscendEX", "USDT", 1000.0)
		snapshots.SetBalanceAfter("AscendEX", "USDT", 950.0)
		snapshotsJSON, _ := MarshalSnapshots(snapshots)

		trade := &TradeRecord{
			Timestamp:       time.Now().UTC(),
			Pair:            "xDai/USDT",
			BuyExchange:     "AscendEX",
			SellExchange:    "MtPelerin",
			AmountUSD:       50.0,
			BuyPrice:        0.99,
			SellPrice:       1.01,
			SpreadPercent:   2.0,
			ActualBuyPrice:  0.99,
			ActualSellPrice: 1.01,
			TotalFees:       0.10,
			ProfitGross:     1.00,
			ProfitNet:       0.90,
			Status:          TradeStatusCompleted,
			DryRun:          i%2 == 0, // Alternate dry-run and LIVE
			DurationMs:      2000,
			SnapshotsJSON:   snapshotsJSON,
		}

		_, err := repo.SaveTrade(ctx, trade)
		require.NoError(t, err)
	}

	// Count all trades today
	countAll, err := repo.CountTradesToday(ctx, -1)
	require.NoError(t, err)
	assert.Equal(t, int64(5), countAll)

	// Count LIVE trades only
	countLive, err := repo.CountTradesToday(ctx, 0)
	require.NoError(t, err)
	assert.Equal(t, int64(2), countLive)

	// Count dry-run trades only
	countDryRun, err := repo.CountTradesToday(ctx, 1)
	require.NoError(t, err)
	assert.Equal(t, int64(3), countDryRun)
}
```

**File: `internal/storage/trades/immutability_guard_test.go`**

```go
// internal/storage/trades/immutability_guard_test.go
package trades

import (
	"context"
	"database/sql"
	"testing"

	_ "github.com/mattn/go-sqlite3"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestImmutabilityGuard_PreventUpdate(t *testing.T) {
	db, cleanup := setupTestDB(t)
	defer cleanup()

	guard := NewImmutabilityGuard(db)
	ctx := context.Background()

	// Enable immutability
	err := guard.EnableImmutability(ctx)
	require.NoError(t, err)

	// Insert a trade
	repo := NewRepository(db)
	snapshots := NewBalanceSnapshots()
	snapshots.SetBalanceBefore("AscendEX", "USDT", 1000.0)
	snapshots.SetBalanceAfter("AscendEX", "USDT", 950.0)
	snapshotsJSON, _ := MarshalSnapshots(snapshots)

	trade := &TradeRecord{
		Timestamp:       time.Now().UTC(),
		Pair:            "xDai/USDT",
		BuyExchange:     "AscendEX",
		SellExchange:    "MtPelerin",
		AmountUSD:       50.0,
		BuyPrice:        0.99,
		SellPrice:       1.01,
		SpreadPercent:   2.0,
		ActualBuyPrice:  0.99,
		ActualSellPrice: 1.01,
		TotalFees:       0.10,
		ProfitGross:     1.00,
		ProfitNet:       0.90,
		Status:          TradeStatusCompleted,
		DryRun:          false,
		DurationMs:      2000,
		SnapshotsJSON:   snapshotsJSON,
	}

	tradeID, err := repo.SaveTrade(ctx, trade)
	require.NoError(t, err)

	// Attempt UPDATE (should fail)
	_, err = db.ExecContext(ctx, "UPDATE trades SET profit_net = 999.99 WHERE trade_id = ?", tradeID)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "INSERT-only")
}

func TestImmutabilityGuard_PreventDelete(t *testing.T) {
	db, cleanup := setupTestDB(t)
	defer cleanup()

	guard := NewImmutabilityGuard(db)
	ctx := context.Background()

	// Enable immutability
	err := guard.EnableImmutability(ctx)
	require.NoError(t, err)

	// Insert a trade
	repo := NewRepository(db)
	snapshots := NewBalanceSnapshots()
	snapshots.SetBalanceBefore("AscendEX", "USDT", 1000.0)
	snapshots.SetBalanceAfter("AscendEX", "USDT", 950.0)
	snapshotsJSON, _ := MarshalSnapshots(snapshots)

	trade := &TradeRecord{
		Timestamp:       time.Now().UTC(),
		Pair:            "xDai/USDT",
		BuyExchange:     "AscendEX",
		SellExchange:    "MtPelerin",
		AmountUSD:       50.0,
		BuyPrice:        0.99,
		SellPrice:       1.01,
		SpreadPercent:   2.0,
		ActualBuyPrice:  0.99,
		ActualSellPrice: 1.01,
		TotalFees:       0.10,
		ProfitGross:     1.00,
		ProfitNet:       0.90,
		Status:          TradeStatusCompleted,
		DryRun:          false,
		DurationMs:      2000,
		SnapshotsJSON:   snapshotsJSON,
	}

	tradeID, err := repo.SaveTrade(ctx, trade)
	require.NoError(t, err)

	// Attempt DELETE (should fail)
	_, err = db.ExecContext(ctx, "DELETE FROM trades WHERE trade_id = ?", tradeID)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "INSERT-only")
}

func TestImmutabilityGuard_VerifyImmutability(t *testing.T) {
	db, cleanup := setupTestDB(t)
	defer cleanup()

	guard := NewImmutabilityGuard(db)
	ctx := context.Background()

	// Before enabling, verification should fail
	err := guard.VerifyImmutability(ctx)
	assert.Error(t, err)

	// Enable immutability
	err = guard.EnableImmutability(ctx)
	require.NoError(t, err)

	// After enabling, verification should pass
	err = guard.VerifyImmutability(ctx)
	assert.NoError(t, err)
}
```

### Integration Tests

**File: `tests/integration/trade_persistence_test.go`**

```go
//go:build integration
// +build integration

package integration

import (
	"context"
	"database/sql"
	"testing"
	"time"

	_ "github.com/mattn/go-sqlite3"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/storage/trades"
)

func TestTradePersistence_FullFlow(t *testing.T) {
	// Setup test database
	db, err := sql.Open("sqlite3", ":memory:")
	require.NoError(t, err)
	defer db.Close()

	// Run migrations (simplified for test)
	_, err = db.Exec(`
	CREATE TABLE trades (
		trade_id TEXT PRIMARY KEY,
		timestamp TEXT NOT NULL,
		created_at TEXT NOT NULL DEFAULT (datetime('now')),
		pair TEXT NOT NULL,
		buy_exchange TEXT NOT NULL,
		sell_exchange TEXT NOT NULL,
		amount_usd REAL NOT NULL CHECK (amount_usd > 0),
		buy_price REAL NOT NULL CHECK (buy_price > 0),
		sell_price REAL NOT NULL CHECK (sell_price > 0),
		spread_percent REAL NOT NULL,
		actual_buy_price REAL NOT NULL CHECK (actual_buy_price > 0),
		actual_sell_price REAL NOT NULL CHECK (actual_sell_price > 0),
		total_fees REAL NOT NULL CHECK (total_fees >= 0),
		profit_gross REAL NOT NULL,
		profit_net REAL NOT NULL,
		status TEXT NOT NULL CHECK (status IN ('COMPLETED', 'FAILED', 'PARTIAL')),
		dry_run INTEGER NOT NULL DEFAULT 0,
		duration_ms INTEGER NOT NULL CHECK (duration_ms >= 0),
		snapshots_json TEXT NOT NULL,
		error_message TEXT,
		error_code TEXT,
		buy_order_id TEXT,
		sell_order_id TEXT,
		state TEXT,
		state_history TEXT
	);
	`)
	require.NoError(t, err)

	ctx := context.Background()

	// Initialize immutability guards
	err = trades.InitializeTradeStorage(ctx, db)
	require.NoError(t, err)

	// Create repository
	repo := trades.NewRepository(db)

	// Create balance snapshots
	snapshots := trades.NewBalanceSnapshots()
	snapshots.SetBalanceBefore("AscendEX", "USDT", 1000.0)
	snapshots.SetBalanceBefore("AscendEX", "xDai", 0.0)
	snapshots.SetBalanceBefore("MtPelerin", "USDT", 1000.0)
	snapshots.SetBalanceBefore("MtPelerin", "xDai", 0.0)

	snapshots.SetBalanceAfter("AscendEX", "USDT", 900.0)
	snapshots.SetBalanceAfter("AscendEX", "xDai", 0.0)
	snapshots.SetBalanceAfter("MtPelerin", "USDT", 1103.50)
	snapshots.SetBalanceAfter("MtPelerin", "xDai", 0.0)

	snapshotsJSON, err := trades.MarshalSnapshots(snapshots)
	require.NoError(t, err)

	// Create trade record
	trade := &trades.TradeRecord{
		Timestamp:       time.Now().UTC(),
		Pair:            "xDai/USDT",
		BuyExchange:     "AscendEX",
		SellExchange:    "MtPelerin",
		AmountUSD:       100.0,
		BuyPrice:        0.99,
		SellPrice:       1.01,
		SpreadPercent:   2.0,
		ActualBuyPrice:  0.991,
		ActualSellPrice: 1.009,
		TotalFees:       0.50,
		ProfitGross:     4.00,
		ProfitNet:       3.50,
		Status:          trades.TradeStatusCompleted,
		DryRun:          false,
		DurationMs:      5230,
		SnapshotsJSON:   snapshotsJSON,
	}

	// Save trade
	tradeID, err := repo.SaveTrade(ctx, trade)
	require.NoError(t, err)
	assert.NotEmpty(t, tradeID)

	// Retrieve trade
	retrieved, err := repo.GetTradeByID(ctx, tradeID)
	require.NoError(t, err)
	assert.Equal(t, trade.Pair, retrieved.Pair)
	assert.Equal(t, trade.ProfitNet, retrieved.ProfitNet)
	assert.Equal(t, trade.Status, retrieved.Status)

	// Attempt UPDATE (should fail)
	_, err = db.ExecContext(ctx, "UPDATE trades SET profit_net = 999.99 WHERE trade_id = ?", tradeID)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "INSERT-only")

	// Attempt DELETE (should fail)
	_, err = db.ExecContext(ctx, "DELETE FROM trades WHERE trade_id = ?", tradeID)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "INSERT-only")

	// Verify trade still exists and unchanged
	final, err := repo.GetTradeByID(ctx, tradeID)
	require.NoError(t, err)
	assert.Equal(t, 3.50, final.ProfitNet) // Original value, not 999.99
}
```

## Dependencies and Integration Points

### Internal Dependencies

1. **Story 5.3: Trade Execution with Balance Snapshots**
   - Crée la table `trades` via migration `005_trades.up.sql`
   - Définit le schéma de base pour les trades
   - Story 6.2 étend avec immutabilité et queries sqlc

2. **Story 2.4: Heartbeat & Health Monitoring**
   - Fournit la table `system_state` (PostgreSQL)
   - Story 6.2 complète l'audit trail avec trades immutables (SQLite)

3. **Epic 5: Trading Automation Engine**
   - Trading engine appelle `SaveTrade()` après exécution
   - Balance snapshots capturés avant/après chaque trade

### External Dependencies

1. **SQLite Database**
   - Version: 3.35+ (support JSONB functions)
   - Mode: WAL (Write-Ahead Logging) pour performance et sécurité
   - Location: `~/.bot-abritage/trades.db`

2. **sqlc Code Generation**
   - Version: v1.27+
   - Génère code type-safe depuis `queries/trades.sql`
   - Configuration: `sqlc.yaml`

3. **golang-migrate**
   - Version: v4.17+
   - Gestion migrations `005_trades.up.sql` / `005_trades.down.sql`

4. **UUID Generation**
   - Package: `github.com/google/uuid`
   - Génération UUIDv4 pour `trade_id`

5. **JSON Marshalling**
   - Package: `encoding/json` (stdlib)
   - Sérialisation balance snapshots vers JSONB

### Integration Flow

```
┌─────────────────────┐
│  Trading Engine     │
│  (Story 5.3)        │
└──────┬──────────────┘
       │
       │ 1. ExecuteTrade()
       ▼
┌─────────────────────┐
│  Snapshot Manager   │
│  CaptureBalances()  │
└──────┬──────────────┘
       │
       │ 2. Balances Before/After
       ▼
┌─────────────────────┐
│  Trade Repository   │
│  SaveTrade()        │ ◄────── Story 6.2 Implementation
└──────┬──────────────┘
       │
       │ 3. INSERT-only (via sqlc)
       ▼
┌─────────────────────┐
│  SQLite Database    │
│  trades.db          │
│  + Triggers         │
│  (Immutability)     │
└──────┬──────────────┘
       │
       │ 4. Verification
       ▼
┌─────────────────────┐
│ Immutability Guard  │
│ VerifyImmutability()│
└─────────────────────┘
```

## Security Considerations

### 1. Data Immutability (CRITIQUE)

**Risque:** Modification ou suppression de trades après exécution → perte d'audit trail.

**Mitigation:**
- SQLite triggers (`BEFORE UPDATE`, `BEFORE DELETE`) rejetant toutes modifications
- Triggers activés automatiquement au démarrage (`InitializeTradeStorage`)
- Vérification périodique des triggers (`VerifyImmutability`)
- Logs d'alerte si tentative UPDATE/DELETE détectée

**Implementation:**
```sql
CREATE TRIGGER prevent_trade_update
BEFORE UPDATE ON trades
FOR EACH ROW
BEGIN
    SELECT RAISE(ABORT, 'trades table is INSERT-only');
END;
```

### 2. Balance Snapshots Integrity

**Risque:** Snapshots JSON corrompus → reconciliation impossible.

**Mitigation:**
- Validation stricte des snapshots avant insertion (`Validate()`)
- Vérification que tous les montants sont non-négatifs
- Parsing JSON au moment de l'insertion (erreur si malformé)
- Stockage JSONB (validation SQLite automatique)

**Implementation:**
```go
func (bs *BalanceSnapshots) Validate() error {
    for exchange, currencies := range bs.BalancesBefore {
        for currency, amount := range currencies {
            if amount < 0 {
                return fmt.Errorf("negative balance: %s.%s", exchange, currency)
            }
        }
    }
    return nil
}
```

### 3. Sensitive Data Exposure

**Risque:** API keys, secrets exposés dans snapshots JSON.

**Mitigation:**
- Snapshots contiennent UNIQUEMENT balances (amounts)
- PAS d'API keys, tokens, ou identifiants secrets
- Logs masquent données sensibles (zerolog configuré)
- Accès SQLite restreint à user bot uniquement (file permissions)

**File Permissions:**
```bash
chmod 600 ~/.bot-abritage/trades.db  # Read/write owner only
```

### 4. SQL Injection Prevention

**Risque:** Injection SQL via paramètres non-validés.

**Mitigation:**
- sqlc génère queries type-safe (pas de string concatenation)
- Tous les paramètres sont bindés via placeholders (`?`)
- Aucune construction dynamique de SQL dans le code
- Validation des inputs avant insertion (contraintes CHECK)

**Example (sqlc generated code):**
```go
// SAFE - parameterized query
const insertTrade = `INSERT INTO trades (...) VALUES (?, ?, ?, ...)`
db.ExecContext(ctx, insertTrade, tradeID, timestamp, pair, ...)
```

### 5. Concurrent Write Safety

**Risque:** Race conditions lors d'insertions concurrentes.

**Mitigation:**
- SQLite en mode WAL (Write-Ahead Logging)
- Transactions SERIALIZABLE (isolation complète)
- UUID garantit unicité `trade_id` (pas de collisions)
- Repository thread-safe (sqlc queries sont thread-safe)

**SQLite Configuration:**
```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;
```

### 6. Forensics Access Control

**Risque:** Accès non-autorisé à la base SQLite locale.

**Mitigation:**
- Base de données stockée dans `~/.bot-abritage/` (user-specific)
- Permissions fichier: 600 (read/write owner only)
- Pas d'accès réseau (SQLite local uniquement)
- Logs d'accès pour forensics (qui, quand, quoi)

## Error Handling Patterns

### 1. Insertion Errors

**Scénarios:**
- Database connection lost
- Disk full
- Schema constraint violation
- JSON marshalling failure

**Handling:**
```go
func (r *Repository) SaveTrade(ctx context.Context, trade *TradeRecord) (string, error) {
    // Validate before insertion
    if err := r.validateTradeRecord(trade); err != nil {
        log.Error().Err(err).Msg("trade validation failed")
        return "", fmt.Errorf("invalid trade: %w", err)
    }

    // Attempt insertion
    result, err := r.queries.InsertTrade(ctx, params)
    if err != nil {
        // Log error with full context
        log.Error().
            Err(err).
            Str("trade_id", trade.TradeID).
            Interface("trade", trade).
            Msg("CRITICAL: failed to persist trade")

        // Create incident record
        incident := &Incident{
            Type:     IncidentTypePersistenceFailure,
            Severity: SeverityCritical,
            Message:  fmt.Sprintf("Trade persistence failed: %v", err),
            Context:  map[string]interface{}{"trade_id": trade.TradeID},
        }
        incidentRepo.CreateIncident(ctx, incident)

        // Send Telegram alert
        notifier.SendAlert(ctx, "🚨 Trade persistence failure - manual intervention required")

        return "", fmt.Errorf("persisting trade: %w", err)
    }

    return result.TradeID, nil
}
```

### 2. Immutability Violation Attempts

**Scénarios:**
- External tool attempts UPDATE
- Bug in code attempts DELETE
- Admin error modifying DB

**Handling:**
```go
// Triggers automatically reject attempts
CREATE TRIGGER prevent_trade_update
BEFORE UPDATE ON trades
FOR EACH ROW
BEGIN
    SELECT RAISE(ABORT, 'trades table is INSERT-only: UPDATE forbidden');
END;

// Log attempts in application
log.Warn().
    Str("operation", "UPDATE_ATTEMPT").
    Str("table", "trades").
    Msg("IMMUTABILITY VIOLATION DETECTED")
```

### 3. Balance Snapshot Validation Errors

**Scénarios:**
- Missing balances (incomplete snapshot)
- Negative balances (API corruption)
- Invalid JSON format

**Handling:**
```go
func (bs *BalanceSnapshots) Validate() error {
    if len(bs.BalancesBefore) == 0 {
        return &ValidationError{
            Field:   "balances_before",
            Message: "balances_before cannot be empty",
        }
    }

    for exchange, currencies := range bs.BalancesBefore {
        for currency, amount := range currencies {
            if amount < 0 {
                return &ValidationError{
                    Field:   fmt.Sprintf("balances_before.%s.%s", exchange, currency),
                    Message: fmt.Sprintf("negative balance: %.6f", amount),
                }
            }
        }
    }

    return nil
}
```

### 4. Query Errors

**Scénarios:**
- Trade not found (invalid ID)
- Database timeout
- Corrupt database file

**Handling:**
```go
func (r *Repository) GetTradeByID(ctx context.Context, tradeID string) (*TradeRecord, error) {
    row, err := r.queries.GetTradeByID(ctx, tradeID)
    if err != nil {
        if err == sql.ErrNoRows {
            // Not found - return specific error
            return nil, &NotFoundError{
                Resource: "trade",
                ID:       tradeID,
            }
        }

        // Database error - log and return
        log.Error().
            Err(err).
            Str("trade_id", tradeID).
            Msg("database query failed")

        return nil, fmt.Errorf("querying trade %s: %w", tradeID, err)
    }

    return r.rowToTradeRecord(row), nil
}
```

## Critical Go Patterns

### 🚨 IMMUTABILITY GOLDEN RULES

1. **TOUJOURS INSERT-only** → Aucun UPDATE/DELETE autorisé sur trades
2. **JAMAIS modifier trades existants** → Create new record si correction nécessaire
3. **TOUJOURS valider snapshots** → Validate() avant persistence
4. **JAMAIS stocker secrets** → Balances uniquement, pas de keys
5. **TOUJOURS UUID pour trade_id** → Garantit unicité globale
6. **TOUJOURS timestamp UTC** → ISO 8601 (RFC3339) uniquement
7. **TOUJOURS JSON valide** → Marshal/unmarshal vérifié
8. **JAMAIS concaténation SQL** → sqlc parameterized queries uniquement

### Anti-Patterns (JAMAIS FAIRE)

```go
// ❌ WRONG - Direct SQL UPDATE
db.Exec("UPDATE trades SET profit_net = ? WHERE trade_id = ?", newProfit, id)

// ❌ WRONG - DELETE trade
db.Exec("DELETE FROM trades WHERE trade_id = ?", id)

// ❌ WRONG - Storing API keys in snapshots
snapshots["api_key"] = "secret_key_12345"

// ❌ WRONG - Non-UTC timestamp
trade.Timestamp = time.Now() // Local timezone!

// ❌ WRONG - Skipping validation
repo.SaveTrade(ctx, trade) // No Validate() call

// ❌ WRONG - Dynamic SQL construction
query := fmt.Sprintf("SELECT * FROM trades WHERE pair = '%s'", pair) // SQL injection risk!
```

### Correct Patterns

```go
// ✅ CORRECT - INSERT-only via sqlc
params := sqlc.InsertTradeParams{...}
result, err := queries.InsertTrade(ctx, params)

// ✅ CORRECT - UTC timestamp
trade.Timestamp = time.Now().UTC()

// ✅ CORRECT - Validate before save
if err := trade.Validate(); err != nil {
    return fmt.Errorf("invalid trade: %w", err)
}

// ✅ CORRECT - Type-safe queries (sqlc)
trades, err := queries.ListTrades(ctx, sqlc.ListTradesParams{Limit: 100})

// ✅ CORRECT - Error wrapping with context
if err := repo.SaveTrade(ctx, trade); err != nil {
    return fmt.Errorf("persisting trade %s: %w", trade.TradeID, err)
}
```

## References

**Story Source:**
- Epic 6, Story 6.2: `_bmad-output/planning-artifacts/epics.md` lines 1546-1575

**Functional Requirements:**
- **FR37:** Persistence immutable trades SQLite
- **FR38:** Persistence état, snapshots, checkpoints, incidents
- **FR39:** Consultation directe SQLite forensics
- **FR45:** Traçabilité complète chaque euro (audit trail)

**Non-Functional Requirements:**
- **NFR-REL-3:** CRITIQUE - Tolérance ZÉRO perte données trades
- **NFR-COMP-2:** CRITIQUE - Rétention logs ≥90j, export CSV fiscal
- **NFR-PERF-3:** Logging non-bloquant (jamais bloquer trade)
- **NFR-SEC-3:** Masquage données sensibles dans logs

**Architecture Requirements:**
- **ARCH-5:** Database Layer (sqlc type-safe code generation)
- **ARCH-6:** Databases (SQLite trades immutables, PostgreSQL état système)
- **ARCH-7:** Database Migrations (golang-migrate versionnées rigoureuses)
- **ARCH-15:** Structured Logging (zerolog)
- **ARCH-19:** Code Organization (Dependency Injection, Error wrapping)

**Dependencies:**
- Story 2.4: Heartbeat & health monitoring (system_state, heartbeats tables)
- Story 5.3: Trade execution with balance snapshots (trades table créée)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Database gotchas (migrations, NULL handling, transactions)
- Error handling (context wrapping, sentinel errors)
- Logging (zerolog structured logs, masquage secrets)

**External Documentation:**
- [SQLite WAL Mode](https://www.sqlite.org/wal.html)
- [sqlc Documentation](https://docs.sqlc.dev/)
- [golang-migrate](https://github.com/golang-migrate/migrate)
- [Go UUID Package](https://github.com/google/uuid)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_

**Database Migrations:**
- migrations/005_trades.up.sql (trades table schema - créée par Story 5.3)
- migrations/005_trades.down.sql (rollback migration - créée par Story 5.3)

**sqlc Queries:**
- queries/trades.sql (all trade queries)
- internal/storage/sqlc/trades.sql.go (generated by sqlc)

**Go Implementation:**
- internal/storage/trades/types.go (data structures)
- internal/storage/trades/repository.go (trade persistence)
- internal/storage/trades/immutability_guard.go (INSERT-only enforcement)
- internal/storage/trades/snapshots.go (balance snapshot utilities)
- internal/storage/trades/init.go (initialization)

**Tests:**
- internal/storage/trades/repository_test.go (unit tests)
- internal/storage/trades/immutability_guard_test.go (immutability tests)
- internal/storage/trades/snapshots_test.go (snapshot tests)
- tests/integration/trade_persistence_test.go (integration tests)

**Configuration:**
- sqlc.yaml (sqlc configuration)
