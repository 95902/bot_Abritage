# Story 5.4: Détection de Pertes & Pause Automatique

---
storyId: '5-4'
storyTitle: 'loss-detection-auto-pause'
epic: 'Epic 5: Trading Automation Engine (Route #1)'
status: 'ready-for-dev'
assignedTo: 'Developer'
createdDate: '2026-02-06'
language: 'French'
estimatedComplexity: 'HIGH'
priority: 'CRITICAL'
dependencies: ['5-3-trade-execution-balance-snapshots']
---

## Vue d'Ensemble de l'Epic

**Epic 5: Trading Automation Engine (Route #1)**

**Objectif Utilisateur:** L'utilisateur peut exécuter automatiquement des trades d'arbitrage xDai/USDT entre AscendEX et Mt Pelerin (Route #1) avec détection opportunités, application stricte des limites, snapshots balances, et détection pertes inexpliquées.

**FRs couvertes par l'Epic:** FR8, FR9, FR10, FR11, FR12, FR13 (6 FRs)

**NFRs:** NFR-PERF-1 (Latence ≤5s), NFR-PERF-4 (API timeout), NFR-INT-1 (Rate limits), NFR-INT-2 (Safe mode échecs), NFR-INT-3 (Validation schemas)

**Base de données:** Table `trades` (SQLite) créée via migrations/005_trades.up.sql - Immutable audit log

## Story 5.4: Détection de Pertes & Pause Automatique

### Énoncé de la Story

**En tant que** User #0,
**Je veux** que le bot détecte automatiquement les pertes inexpliquées et se mette en pause,
**Afin que** les problèmes soient identifiés avant qu'une perte de capital significative ne survienne.

### Contexte Business

La détection de pertes inexpliquées est un mécanisme de sécurité **CRITIQUE** pour bot_Abritage. Dans le trading automatisé d'arbitrage, chaque trade doit avoir un profit net prévisible basé sur le spread détecté. Si le profit réel diffère significativement du profit attendu (seuil: >0.1%), cela indique un problème potentiel:

- Slippage non anticipé
- Frais de transaction incorrectement calculés
- Erreurs API (montants incorrects, ordres partiellement remplis)
- Problèmes blockchain (transactions bloquées, frais de gas élevés)
- Manipulation de marché ou anomalies de prix

**Principe fondamental:** "Pause > Action". En cas de doute, le bot arrête le trading immédiatement et alerte l'utilisateur plutôt que de continuer à perdre du capital.

### Critères d'Acceptation

#### AC1: Calcul de Profit Attendu vs Réel

**Given** un trade complète son exécution
**When** la réconciliation des balances compare avant/après
**Then** le système calcule:
- Profit attendu = spread détecté × montant trade - frais estimés
- Profit réel = (balance_après - balance_avant) - montant investi
- Écart = |profit_réel - profit_attendu| / profit_attendu

**And** tous les calculs sont loggés avec précision décimale complète
**And** les snapshots de balances avant/après sont inclus dans le calcul
**And** les frais réels sont extraits des confirmations API
**And** le calcul gère les conversions de devises (xDai ↔ USDT)

#### AC2: Détection d'Écart Significatif (>0.1%)

**Given** le calcul de profit est terminé
**When** l'écart entre attendu et réel est calculé
**Then** si écart > 0.1%, une alerte "Loss Detected" est déclenchée
**And** si écart ≤ 0.1%, le trade est considéré "reconciled_ok"
**And** le seuil 0.1% est configurable via config.yaml (`loss_detection_threshold`)
**And** l'écart est exprimé en pourcentage ET en valeur absolue USD

#### AC3: Pause Automatique Immédiate

**Given** une perte est détectée (écart > 0.1%)
**When** l'alerte est déclenchée
**Then** le bot se met immédiatement en état PAUSED
**And** l'état système passe de RUNNING → PAUSED automatiquement
**And** aucun nouveau trade n'est exécuté tant que l'état est PAUSED
**And** le monitoring continue (heartbeat, health checks, dashboard)
**And** la pause est persistée dans `system_state` table (PostgreSQL)

#### AC4: Logging Détaillé de la Perte

**Given** une perte est détectée
**When** le système logue l'événement
**Then** le log JSON structuré contient:
```json
{
  "timestamp": "2026-02-06T14:23:45Z",
  "level": "ERROR",
  "event": "loss_detected",
  "trade_id": "abc123...",
  "expected_profit_usd": 5.20,
  "actual_profit_usd": 3.80,
  "difference_usd": -1.40,
  "difference_percent": -26.92,
  "threshold_percent": 0.1,
  "balance_before": {"ascendex_usdt": 1000.00, "mtpelerin_xdai": 500.00},
  "balance_after": {"ascendex_usdt": 995.00, "mtpelerin_xdai": 505.00},
  "fees_estimated_usd": 2.50,
  "fees_actual_usd": 3.90,
  "message": "Loss detected: expected $5.20, actual $3.80 (-$1.40, -26.92%)"
}
```

**And** le log est écrit dans `errors.log` (niveau ERROR)
**And** le log est également écrit dans `bot.log` pour traçabilité
**And** les balances complètes avant/après sont incluses
**And** tous les montants sont en USD pour cohérence

#### AC5: Création d'Incident Report

**Given** une perte est détectée
**When** la pause automatique est activée
**Then** un incident est créé dans la table `incidents` (PostgreSQL):
```sql
INSERT INTO incidents (
  incident_id,
  timestamp,
  type,
  severity,
  message,
  context_json,
  resolved
) VALUES (
  'uuid-v4',
  '2026-02-06T14:23:45Z',
  'LOSS_DETECTED',
  'CRITICAL',
  'Trade reconciliation failed: expected $5.20, actual $3.80 (-$1.40)',
  '{"trade_id": "abc123", "expected_profit": 5.20, "actual_profit": 3.80, ...}',
  false
)
```

**And** l'incident contient tous les détails de réconciliation dans `context_json`
**And** `resolved = false` par défaut (résolution manuelle requise)
**And** l'incident est visible dans le dashboard (onglet Alerts)

#### AC6: Notification Telegram

**Given** une perte est détectée et la pause activée
**When** le système envoie la notification
**Then** un message Telegram est envoyé:
```
🚨 TRADING PAUSED - Perte Inexpliquée Détectée

Trade: abc123...xyz
Profit Attendu: $5.20
Profit Réel: $3.80
Différence: -$1.40 (-26.92%)

Le trading a été automatiquement mis en pause.
Vérifiez les logs et la réconciliation des balances.

Commande reprise: botctl resume
```

**And** la notification inclut le trade_id (format abrégé: 6 premiers + 3 derniers chars)
**And** la différence est affichée en USD et pourcentage
**And** la notification contient des instructions de reprise
**And** si Telegram échoue, le système continue (log ERROR mais pas de crash)

#### AC7: Reprise Manuelle Requise

**Given** le bot est en pause après détection de perte
**When** l'utilisateur tente de reprendre avec `botctl resume`
**Then** le bot redemarre le trading normalement
**And** un log INFO confirme la reprise manuelle
**And** l'état passe de PAUSED → RUNNING
**And** l'incident reste `resolved = false` (résolution incident ≠ reprise trading)

**Given** l'utilisateur veut marquer l'incident comme résolu
**When** l'utilisateur exécute `botctl resolve-incident <incident_id> --reason "Frais de slippage normaux"`
**Then** l'incident est marqué `resolved = true` dans la DB
**And** la raison de résolution est ajoutée dans `context_json.resolution_reason`

#### AC8: Réconciliation Détaillée des Balances

**Given** un trade est terminé
**When** la réconciliation s'exécute
**Then** le système compare:
- Balance USDT AscendEX: avant vs après
- Balance xDai AscendEX: avant vs après
- Balance USDT Mt Pelerin: avant vs après
- Balance xDai Mt Pelerin: avant vs après

**And** les variations de balances sont loggées:
```json
{
  "reconciliation": {
    "ascendex_usdt_delta": -250.00,  // Montant acheté xDai
    "ascendex_xdai_delta": +245.00,  // xDai reçu (après frais)
    "mtpelerin_xdai_delta": -245.00, // xDai transféré et vendu
    "mtpelerin_usdt_delta": +255.20, // USDT reçu de la vente
    "net_profit_usd": +5.20,
    "expected_profit_usd": +5.20,
    "difference_usd": 0.00,
    "reconciliation_status": "OK"
  }
}
```

**And** chaque delta est vérifié pour cohérence
**And** les frais de withdrawal blockchain sont inclus
**And** si un delta est incohérent (ex: balance augmente alors qu'elle devrait baisser), alerte immédiate

#### AC9: Seuil Configurable

**Given** le fichier `config.yaml` contient:
```yaml
loss_detection:
  enabled: true
  threshold_percent: 0.1  # 0.1% = seuil par défaut
  auto_pause: true
  notify_telegram: true
```

**When** le système charge la configuration au démarrage
**Then** le seuil de détection est configuré à 0.1%
**And** si `enabled: false`, la détection est désactivée (NOT RECOMMENDED)
**And** si `auto_pause: false`, la perte est loggée mais pas de pause (NOT RECOMMENDED)
**And** si `notify_telegram: false`, pas de notification Telegram
**And** les valeurs par défaut sont `enabled: true`, `auto_pause: true`, `threshold: 0.1%`

#### AC10: Dashboard Affichage Perte

**Given** une perte a été détectée et le bot est en pause
**When** l'utilisateur ouvre le dashboard
**Then** un banner rouge s'affiche en haut:
```
🚨 TRADING PAUSED - Perte Inexpliquée Détectée

Trade abc123...xyz: Attendu $5.20, Réel $3.80 (-$1.40, -26.92%)
Vérifiez les logs et les balances. Reprise: botctl resume
```

**And** le status badge affiche "PAUSED" en gris
**And** l'onglet Alerts affiche l'incident en rouge
**And** le dernier trade affiche le status "reconciliation_failed"
**And** le banner reste visible jusqu'à reprise manuelle

#### AC11: Gestion Cas Limites

**Given** différents scénarios de réconciliation
**When** les cas limites sont testés
**Then** le système gère correctement:

**Cas 1: Profit légèrement inférieur (0.05% écart)**
- Attendu: $5.00, Réel: $4.9975 (-0.05%)
- Résultat: Pas de pause, log INFO "reconciliation_ok", continue trading

**Cas 2: Profit exactement au seuil (0.1% écart)**
- Attendu: $5.00, Réel: $4.995 (-0.1%)
- Résultat: Pas de pause (seuil exclusif >0.1%), log WARNING "near_threshold"

**Cas 3: Perte totale (trade entièrement perdu)**
- Attendu: $5.00, Réel: -$250.00 (perte complète du capital investi)
- Résultat: Pause immédiate, incident CRITICAL, notification Telegram, SAFE MODE activé

**Cas 4: Profit supérieur à l'attendu**
- Attendu: $5.00, Réel: $6.50 (+30%)
- Résultat: Log WARNING "unexpected_higher_profit", continue trading, investigate manuellement

**Cas 5: Frais réels > frais estimés**
- Frais estimés: $2.50, Frais réels: $3.90 (+56%)
- Résultat: Détection perte si écart profit >0.1%, log détaillé des frais

#### AC12: Intégration avec SAFE MODE

**Given** une perte est détectée
**When** le bot se met en pause
**Then** le compteur de "critical events" s'incrémente
**And** si 3 pertes détectées en 10 minutes, SAFE MODE activé automatiquement
**And** SAFE MODE nécessite `botctl resume --confirm-safe` (pas simple `resume`)
**And** SAFE MODE désactive trading ET opportunité detection
**And** SAFE MODE génère incident séparé type "SAFE_MODE_ACTIVATED"

#### AC13: Forensics et Audit Trail

**Given** une perte a été détectée
**When** l'utilisateur enquête
**Then** les données forensics disponibles incluent:
- Trade complet dans `trades` table (immutable)
- Snapshots balances avant/après dans `trades.snapshots_json`
- Incident dans `incidents` table avec contexte complet
- Logs JSON structurés dans `errors.log` et `trades.log`
- Timestamps précis (ISO 8601, millisecondes)
- API responses brutes (si `debug: true` dans config)

**And** l'audit trail permet de reconstituer:
1. Prix détectés initiaux (spread)
2. Décision d'exécution (limites validées)
3. Ordres passés (montants, prix, exchanges)
4. Confirmations API reçues
5. Balances avant exécution
6. Balances après exécution
7. Calcul profit attendu vs réel
8. Détection écart et pause

#### AC14: Tests de Réconciliation

**Given** le système de tests
**When** les tests de réconciliation sont exécutés
**Then** les scénarios suivants sont couverts:

**Test 1: Réconciliation OK (écart <0.1%)**
- Mock trade avec profit attendu = réel
- Vérifie: pas de pause, status "reconciliation_ok"

**Test 2: Réconciliation Failed (écart >0.1%)**
- Mock trade avec profit attendu $5, réel $3.80
- Vérifie: pause activée, incident créé, log ERROR

**Test 3: Frais Incorrects**
- Mock trade avec frais estimés $2, réels $4
- Vérifie: détection perte si écart total >0.1%

**Test 4: Balance Snapshot Missing**
- Mock trade sans snapshot avant ou après
- Vérifie: erreur immédiate, trade marqué "failed", pas d'exécution

**Test 5: API Response Malformed**
- Mock API retourne balances NULL ou négatives
- Vérifie: trade aborted, validation failed, log ERROR

**Test 6: Concurrent Loss Detection**
- 2 trades terminent simultanément, tous deux avec pertes
- Vérifie: race condition gérée, pause activée une fois, 2 incidents créés

#### AC15: Performance et Non-Blocage

**Given** la réconciliation s'exécute après un trade
**When** le système mesure la performance
**Then** la réconciliation complète en <500ms
**And** la réconciliation n'est jamais bloquante pour monitoring/dashboard
**And** si la réconciliation prend >2s, log WARNING "slow_reconciliation"
**And** la détection de perte n'impacte pas les trades en cours sur d'autres goroutines (isolation)

---

## Spécifications Techniques Détaillées

### Architecture des Composants

**Composants Impliqués:**

1. **Reconciliation Engine** (`internal/execution/reconciliation.go`)
   - Calcul profit attendu vs réel
   - Comparaison balances avant/après
   - Détection écarts >threshold
   - Trigger pause automatique

2. **Loss Detector** (`internal/execution/loss_detector.go`)
   - Analyse résultat réconciliation
   - Décision pause basée sur threshold
   - Création incident report
   - Trigger notification Telegram

3. **Balance Snapshot Manager** (`internal/execution/snapshots.go`)
   - Capture balances avant/après trade
   - Validation cohérence snapshots
   - Persistance dans `trades.snapshots_json`

4. **Incident Manager** (`internal/incidents/manager.go`)
   - Création incidents LOSS_DETECTED
   - Persistance dans `incidents` table
   - Résolution incidents
   - API query incidents actifs

5. **State Manager** (`internal/state/manager.go`)
   - Transition RUNNING → PAUSED
   - Persistance état dans `system_state`
   - Vérification état avant exécution trades

6. **Notification Service** (`internal/notifications/telegram.go`)
   - Formatage message Telegram
   - Envoi notification avec retry
   - Gestion échec Telegram (log ERROR, continue)

### Structure de Données

#### Type: TradeReconciliation

```go
// internal/execution/types.go
package execution

import (
	"time"
)

// TradeReconciliation représente le résultat de la réconciliation d'un trade.
type TradeReconciliation struct {
	TradeID           string                 `json:"trade_id"`
	Timestamp         time.Time              `json:"timestamp"`
	ExpectedProfitUSD float64                `json:"expected_profit_usd"`
	ActualProfitUSD   float64                `json:"actual_profit_usd"`
	DifferenceUSD     float64                `json:"difference_usd"`
	DifferencePercent float64                `json:"difference_percent"`
	ThresholdPercent  float64                `json:"threshold_percent"`
	Status            ReconciliationStatus   `json:"status"` // OK, FAILED, NEAR_THRESHOLD
	BalancesDetail    BalanceReconciliation  `json:"balances_detail"`
	FeesDetail        FeesReconciliation     `json:"fees_detail"`
}

// ReconciliationStatus représente le statut de réconciliation.
type ReconciliationStatus string

const (
	ReconciliationStatusOK            ReconciliationStatus = "OK"
	ReconciliationStatusFailed        ReconciliationStatus = "FAILED"
	ReconciliationStatusNearThreshold ReconciliationStatus = "NEAR_THRESHOLD"
	ReconciliationStatusMissingData   ReconciliationStatus = "MISSING_DATA"
)

// BalanceReconciliation détaille la réconciliation des balances.
type BalanceReconciliation struct {
	AscendexUSDTDelta    float64 `json:"ascendex_usdt_delta"`
	AscendexXDaiDelta    float64 `json:"ascendex_xdai_delta"`
	MtPelerinUSDTDelta   float64 `json:"mtpelerin_usdt_delta"`
	MtPelerinXDaiDelta   float64 `json:"mtpelerin_xdai_delta"`
	NetProfitUSD         float64 `json:"net_profit_usd"`
	BalancesBefore       Balances `json:"balances_before"`
	BalancesAfter        Balances `json:"balances_after"`
}

// FeesReconciliation détaille la réconciliation des frais.
type FeesReconciliation struct {
	EstimatedTotalUSD float64            `json:"estimated_total_usd"`
	ActualTotalUSD    float64            `json:"actual_total_usd"`
	DifferenceUSD     float64            `json:"difference_usd"`
	DifferencePercent float64            `json:"difference_percent"`
	Breakdown         map[string]float64 `json:"breakdown"` // "trading_fee", "withdrawal_fee", "network_fee"
}

// Balances représente les balances sur tous les exchanges.
type Balances struct {
	AscendexUSDT    float64   `json:"ascendex_usdt"`
	AscendexXDai    float64   `json:"ascendex_xdai"`
	MtPelerinUSDT   float64   `json:"mtpelerin_usdt"`
	MtPelerinXDai   float64   `json:"mtpelerin_xdai"`
	SnapshotTime    time.Time `json:"snapshot_time"`
}
```

#### Type: LossDetectionConfig

```go
// internal/config/types.go
package config

// LossDetectionConfig représente la configuration de détection de pertes.
type LossDetectionConfig struct {
	Enabled          bool    `yaml:"enabled" mapstructure:"enabled"`
	ThresholdPercent float64 `yaml:"threshold_percent" mapstructure:"threshold_percent"`
	AutoPause        bool    `yaml:"auto_pause" mapstructure:"auto_pause"`
	NotifyTelegram   bool    `yaml:"notify_telegram" mapstructure:"notify_telegram"`
	SafeModeAfterN   int     `yaml:"safe_mode_after_n" mapstructure:"safe_mode_after_n"` // Default: 3
}

// DefaultLossDetectionConfig retourne la configuration par défaut.
func DefaultLossDetectionConfig() LossDetectionConfig {
	return LossDetectionConfig{
		Enabled:          true,
		ThresholdPercent: 0.1,  // 0.1%
		AutoPause:        true,
		NotifyTelegram:   true,
		SafeModeAfterN:   3,    // 3 pertes en 10min = SAFE MODE
	}
}
```

### Implémentation: Reconciliation Engine

```go
// internal/execution/reconciliation.go
package execution

import (
	"context"
	"fmt"
	"math"
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/rs/zerolog/log"
)

// ReconciliationEngine gère la réconciliation des trades.
type ReconciliationEngine struct {
	config config.LossDetectionConfig
}

// NewReconciliationEngine crée une nouvelle instance.
func NewReconciliationEngine(cfg config.LossDetectionConfig) *ReconciliationEngine {
	return &ReconciliationEngine{
		config: cfg,
	}
}

// ReconcileTrade réconcilie un trade en comparant profit attendu vs réel.
// CRITICAL: Cette fonction détermine si le bot doit se mettre en pause.
func (r *ReconciliationEngine) ReconcileTrade(
	ctx context.Context,
	trade *CompletedTrade,
) (*TradeReconciliation, error) {
	// Validation: vérifier que les snapshots existent
	if trade.BalancesBefore == nil || trade.BalancesAfter == nil {
		return nil, fmt.Errorf("missing balance snapshots: %w", ErrMissingSnapshots)
	}

	// Calcul du profit réel basé sur les deltas de balances
	actualProfit := r.calculateActualProfit(trade.BalancesBefore, trade.BalancesAfter)

	// Calcul du profit attendu (spread détecté - frais estimés)
	expectedProfit := trade.ExpectedProfitUSD

	// Calcul de la différence
	differenceUSD := actualProfit - expectedProfit
	differencePercent := 0.0
	if expectedProfit != 0 {
		differencePercent = (differenceUSD / expectedProfit) * 100.0
	}

	// Détermination du statut de réconciliation
	status := r.determineStatus(differencePercent)

	// Réconciliation des frais
	feesDetail := r.reconcileFees(trade)

	// Construction du résultat
	reconciliation := &TradeReconciliation{
		TradeID:           trade.TradeID,
		Timestamp:         time.Now().UTC(),
		ExpectedProfitUSD: expectedProfit,
		ActualProfitUSD:   actualProfit,
		DifferenceUSD:     differenceUSD,
		DifferencePercent: differencePercent,
		ThresholdPercent:  r.config.ThresholdPercent,
		Status:            status,
		BalancesDetail: BalanceReconciliation{
			AscendexUSDTDelta:  trade.BalancesAfter.AscendexUSDT - trade.BalancesBefore.AscendexUSDT,
			AscendexXDaiDelta:  trade.BalancesAfter.AscendexXDai - trade.BalancesBefore.AscendexXDai,
			MtPelerinUSDTDelta: trade.BalancesAfter.MtPelerinUSDT - trade.BalancesBefore.MtPelerinUSDT,
			MtPelerinXDaiDelta: trade.BalancesAfter.MtPelerinXDai - trade.BalancesBefore.MtPelerinXDai,
			NetProfitUSD:       actualProfit,
			BalancesBefore:     *trade.BalancesBefore,
			BalancesAfter:      *trade.BalancesAfter,
		},
		FeesDetail: feesDetail,
	}

	// Logging structuré du résultat
	r.logReconciliation(reconciliation)

	return reconciliation, nil
}

// calculateActualProfit calcule le profit réel basé sur les balances avant/après.
// Formule: (balance_après_total_usd - balance_avant_total_usd) - montant_investi
func (r *ReconciliationEngine) calculateActualProfit(before, after *Balances) float64 {
	// Conversion xDai → USD (taux 1:1 approximatif, à ajuster selon prix réel)
	// CRITICAL: Utiliser le prix xDai/USD réel au moment du trade
	xDaiToUSD := 1.0 // Simplification MVP, à remplacer par prix réel

	beforeTotalUSD := before.AscendexUSDT + before.MtPelerinUSDT +
		(before.AscendexXDai+before.MtPelerinXDai)*xDaiToUSD

	afterTotalUSD := after.AscendexUSDT + after.MtPelerinUSDT +
		(after.AscendexXDai+after.MtPelerinXDai)*xDaiToUSD

	return afterTotalUSD - beforeTotalUSD
}

// determineStatus détermine le statut de réconciliation basé sur l'écart.
func (r *ReconciliationEngine) determineStatus(differencePercent float64) ReconciliationStatus {
	absDiff := math.Abs(differencePercent)

	if absDiff > r.config.ThresholdPercent {
		return ReconciliationStatusFailed
	}

	// Avertissement si proche du seuil (0.05% à 0.1%)
	if absDiff > r.config.ThresholdPercent*0.5 {
		return ReconciliationStatusNearThreshold
	}

	return ReconciliationStatusOK
}

// reconcileFees réconcilie les frais estimés vs réels.
func (r *ReconciliationEngine) reconcileFees(trade *CompletedTrade) FeesReconciliation {
	estimated := trade.FeesEstimatedUSD
	actual := trade.FeesActualUSD
	diff := actual - estimated
	diffPercent := 0.0
	if estimated != 0 {
		diffPercent = (diff / estimated) * 100.0
	}

	return FeesReconciliation{
		EstimatedTotalUSD: estimated,
		ActualTotalUSD:    actual,
		DifferenceUSD:     diff,
		DifferencePercent: diffPercent,
		Breakdown:         trade.FeesBreakdown,
	}
}

// logReconciliation logue le résultat de réconciliation en JSON structuré.
func (r *ReconciliationEngine) logReconciliation(rec *TradeReconciliation) {
	logEvent := log.Info()
	if rec.Status == ReconciliationStatusFailed {
		logEvent = log.Error()
	} else if rec.Status == ReconciliationStatusNearThreshold {
		logEvent = log.Warn()
	}

	logEvent.
		Str("event", "trade_reconciliation").
		Str("trade_id", rec.TradeID).
		Float64("expected_profit_usd", rec.ExpectedProfitUSD).
		Float64("actual_profit_usd", rec.ActualProfitUSD).
		Float64("difference_usd", rec.DifferenceUSD).
		Float64("difference_percent", rec.DifferencePercent).
		Float64("threshold_percent", rec.ThresholdPercent).
		Str("status", string(rec.Status)).
		Msg(fmt.Sprintf("Trade reconciliation %s: expected $%.2f, actual $%.2f",
			rec.Status, rec.ExpectedProfitUSD, rec.ActualProfitUSD))
}
```

### Implémentation: Loss Detector

```go
// internal/execution/loss_detector.go
package execution

import (
	"context"
	"fmt"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/incidents"
	"github.com/marcel/bot_Abritage/internal/notifications"
	"github.com/marcel/bot_Abritage/internal/state"
	"github.com/rs/zerolog/log"
)

// LossDetector détecte les pertes inexpliquées et déclenche les actions appropriées.
type LossDetector struct {
	config            config.LossDetectionConfig
	stateManager      *state.Manager
	incidentManager   *incidents.Manager
	notificationSvc   *notifications.Service
}

// NewLossDetector crée une nouvelle instance.
func NewLossDetector(
	cfg config.LossDetectionConfig,
	sm *state.Manager,
	im *incidents.Manager,
	ns *notifications.Service,
) *LossDetector {
	return &LossDetector{
		config:          cfg,
		stateManager:    sm,
		incidentManager: im,
		notificationSvc: ns,
	}
}

// ProcessReconciliation traite le résultat de réconciliation et prend des actions.
// CRITICAL: Cette fonction décide si le bot doit se mettre en pause.
func (ld *LossDetector) ProcessReconciliation(
	ctx context.Context,
	rec *TradeReconciliation,
) error {
	// Si détection désactivée, retour immédiat
	if !ld.config.Enabled {
		log.Warn().
			Str("event", "loss_detection_disabled").
			Msg("Loss detection is disabled in configuration")
		return nil
	}

	// Si réconciliation OK ou proche du seuil, pas d'action
	if rec.Status == ReconciliationStatusOK {
		log.Info().
			Str("trade_id", rec.TradeID).
			Str("event", "reconciliation_ok").
			Msg("Trade reconciliation successful")
		return nil
	}

	if rec.Status == ReconciliationStatusNearThreshold {
		log.Warn().
			Str("trade_id", rec.TradeID).
			Str("event", "reconciliation_near_threshold").
			Float64("difference_percent", rec.DifferencePercent).
			Msg("Trade reconciliation near threshold - monitor closely")
		return nil
	}

	// Réconciliation FAILED → Perte détectée
	if rec.Status == ReconciliationStatusFailed {
		return ld.handleLossDetected(ctx, rec)
	}

	return nil
}

// handleLossDetected gère la détection d'une perte inexpliquée.
func (ld *LossDetector) handleLossDetected(
	ctx context.Context,
	rec *TradeReconciliation,
) error {
	log.Error().
		Str("event", "loss_detected").
		Str("trade_id", rec.TradeID).
		Float64("expected_profit_usd", rec.ExpectedProfitUSD).
		Float64("actual_profit_usd", rec.ActualProfitUSD).
		Float64("difference_usd", rec.DifferenceUSD).
		Float64("difference_percent", rec.DifferencePercent).
		Msg(fmt.Sprintf("LOSS DETECTED: expected $%.2f, actual $%.2f (-$%.2f, %.2f%%)",
			rec.ExpectedProfitUSD, rec.ActualProfitUSD,
			-rec.DifferenceUSD, rec.DifferencePercent))

	// 1. Créer incident report
	if err := ld.createIncident(ctx, rec); err != nil {
		log.Error().Err(err).Msg("failed to create incident for loss detection")
		// Continue malgré l'erreur (pause reste prioritaire)
	}

	// 2. Pause automatique si configuré
	if ld.config.AutoPause {
		if err := ld.pauseTrading(ctx, rec); err != nil {
			return fmt.Errorf("pausing trading after loss detection: %w", err)
		}
	}

	// 3. Notification Telegram si configuré
	if ld.config.NotifyTelegram {
		if err := ld.sendNotification(ctx, rec); err != nil {
			log.Error().Err(err).Msg("failed to send Telegram notification for loss detection")
			// Continue (notification non-critique)
		}
	}

	return nil
}

// createIncident crée un incident LOSS_DETECTED dans la DB.
func (ld *LossDetector) createIncident(ctx context.Context, rec *TradeReconciliation) error {
	incident := &incidents.Incident{
		Type:     incidents.TypeLossDetected,
		Severity: incidents.SeverityCritical,
		Message: fmt.Sprintf(
			"Trade reconciliation failed: expected $%.2f, actual $%.2f (-$%.2f, %.2f%%)",
			rec.ExpectedProfitUSD, rec.ActualProfitUSD,
			-rec.DifferenceUSD, rec.DifferencePercent,
		),
		Context: map[string]interface{}{
			"trade_id":            rec.TradeID,
			"expected_profit_usd": rec.ExpectedProfitUSD,
			"actual_profit_usd":   rec.ActualProfitUSD,
			"difference_usd":      rec.DifferenceUSD,
			"difference_percent":  rec.DifferencePercent,
			"threshold_percent":   rec.ThresholdPercent,
			"balances_before":     rec.BalancesDetail.BalancesBefore,
			"balances_after":      rec.BalancesDetail.BalancesAfter,
			"fees_detail":         rec.FeesDetail,
		},
	}

	return ld.incidentManager.Create(ctx, incident)
}

// pauseTrading met le bot en pause immédiatement.
func (ld *LossDetector) pauseTrading(ctx context.Context, rec *TradeReconciliation) error {
	reason := fmt.Sprintf(
		"Loss detected on trade %s: expected $%.2f, actual $%.2f",
		rec.TradeID, rec.ExpectedProfitUSD, rec.ActualProfitUSD,
	)

	if err := ld.stateManager.Pause(ctx, reason); err != nil {
		return fmt.Errorf("pausing bot: %w", err)
	}

	log.Warn().
		Str("event", "auto_pause_activated").
		Str("reason", reason).
		Msg("Trading automatically paused due to loss detection")

	return nil
}

// sendNotification envoie une notification Telegram.
func (ld *LossDetector) sendNotification(ctx context.Context, rec *TradeReconciliation) error {
	message := fmt.Sprintf(
		"🚨 TRADING PAUSED - Perte Inexpliquée Détectée\n\n"+
			"Trade: %s\n"+
			"Profit Attendu: $%.2f\n"+
			"Profit Réel: $%.2f\n"+
			"Différence: -$%.2f (%.2f%%)\n\n"+
			"Le trading a été automatiquement mis en pause.\n"+
			"Vérifiez les logs et la réconciliation des balances.\n\n"+
			"Commande reprise: botctl resume",
		ld.formatTradeID(rec.TradeID),
		rec.ExpectedProfitUSD,
		rec.ActualProfitUSD,
		-rec.DifferenceUSD,
		rec.DifferencePercent,
	)

	return ld.notificationSvc.SendTelegram(ctx, message)
}

// formatTradeID formate le trade ID pour affichage (6 premiers + 3 derniers chars).
func (ld *LossDetector) formatTradeID(tradeID string) string {
	if len(tradeID) <= 12 {
		return tradeID
	}
	return tradeID[:6] + "..." + tradeID[len(tradeID)-3:]
}
```

### Implémentation: Balance Snapshot Manager

```go
// internal/execution/snapshots.go
package execution

import (
	"context"
	"fmt"
	"time"

	"github.com/marcel/bot_Abritage/internal/exchanges"
	"github.com/rs/zerolog/log"
)

// SnapshotManager gère les snapshots de balances avant/après trades.
type SnapshotManager struct {
	ascendexClient   exchanges.Client
	mtpelerinClient  exchanges.Client
}

// NewSnapshotManager crée une nouvelle instance.
func NewSnapshotManager(
	ascendex exchanges.Client,
	mtpelerin exchanges.Client,
) *SnapshotManager {
	return &SnapshotManager{
		ascendexClient:  ascendex,
		mtpelerinClient: mtpelerin,
	}
}

// CaptureBalances capture les balances actuelles sur tous les exchanges.
// CRITICAL: Cette fonction doit être appelée AVANT et APRÈS chaque trade.
func (sm *SnapshotManager) CaptureBalances(ctx context.Context) (*Balances, error) {
	// Timeout de 5 secondes pour éviter blocage
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	// Fetch balances AscendEX (USDT et xDai)
	ascendexUSDT, err := sm.ascendexClient.GetBalance(ctx, "USDT")
	if err != nil {
		return nil, fmt.Errorf("getting AscendEX USDT balance: %w", err)
	}

	ascendexXDai, err := sm.ascendexClient.GetBalance(ctx, "xDai")
	if err != nil {
		return nil, fmt.Errorf("getting AscendEX xDai balance: %w", err)
	}

	// Fetch balances Mt Pelerin (USDT et xDai)
	mtpelerinUSDT, err := sm.mtpelerinClient.GetBalance(ctx, "USDT")
	if err != nil {
		return nil, fmt.Errorf("getting Mt Pelerin USDT balance: %w", err)
	}

	mtpelerinXDai, err := sm.mtpelerinClient.GetBalance(ctx, "xDai")
	if err != nil {
		return nil, fmt.Errorf("getting Mt Pelerin xDai balance: %w", err)
	}

	balances := &Balances{
		AscendexUSDT:  ascendexUSDT,
		AscendexXDai:  ascendexXDai,
		MtPelerinUSDT: mtpelerinUSDT,
		MtPelerinXDai: mtpelerinXDai,
		SnapshotTime:  time.Now().UTC(),
	}

	// Validation: vérifier que les balances sont cohérentes (>= 0)
	if err := sm.validateBalances(balances); err != nil {
		return nil, fmt.Errorf("validating balances: %w", err)
	}

	log.Debug().
		Str("event", "balance_snapshot").
		Float64("ascendex_usdt", balances.AscendexUSDT).
		Float64("ascendex_xdai", balances.AscendexXDai).
		Float64("mtpelerin_usdt", balances.MtPelerinUSDT).
		Float64("mtpelerin_xdai", balances.MtPelerinXDai).
		Time("snapshot_time", balances.SnapshotTime).
		Msg("Balance snapshot captured")

	return balances, nil
}

// validateBalances valide que les balances sont cohérentes.
func (sm *SnapshotManager) validateBalances(b *Balances) error {
	if b.AscendexUSDT < 0 || b.AscendexXDai < 0 ||
		b.MtPelerinUSDT < 0 || b.MtPelerinXDai < 0 {
		return fmt.Errorf("negative balance detected: %+v", b)
	}

	// CRITICAL: Vérifier que les balances ne sont pas NULL (API malformed)
	// En Go, float64 zero value = 0.0, donc vérifier explicitement si toutes = 0
	if b.AscendexUSDT == 0 && b.AscendexXDai == 0 &&
		b.MtPelerinUSDT == 0 && b.MtPelerinXDai == 0 {
		log.Warn().Msg("All balances are zero - possible API issue or empty accounts")
	}

	return nil
}
```

### Configuration YAML

```yaml
# config.yaml - Section Loss Detection

loss_detection:
  # Activer/désactiver la détection de pertes inexpliquées
  # NOT RECOMMENDED: Mettre à false désactive une sécurité critique
  enabled: true

  # Seuil de détection en pourcentage (0.1% = 0.1)
  # Si |profit_réel - profit_attendu| / profit_attendu > threshold → perte détectée
  threshold_percent: 0.1

  # Pause automatique du trading en cas de perte détectée
  # NOT RECOMMENDED: Mettre à false permet au bot de continuer malgré les pertes
  auto_pause: true

  # Envoyer notification Telegram en cas de perte détectée
  notify_telegram: true

  # Nombre de pertes détectées en 10 minutes avant activation SAFE MODE
  # Default: 3 pertes en 10min → SAFE MODE
  safe_mode_after_n: 3

  # Logging verbeux de réconciliation (debug uniquement)
  verbose_logging: false
```

### Tests Unitaires

```go
// internal/execution/reconciliation_test.go
package execution

import (
	"context"
	"testing"
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestReconciliationEngine_ReconcileTrade_Success(t *testing.T) {
	tests := []struct {
		name               string
		expectedProfit     float64
		actualProfit       float64
		threshold          float64
		wantStatus         ReconciliationStatus
		wantDifferenceUSD  float64
		wantDifferencePerc float64
	}{
		{
			name:               "exact match",
			expectedProfit:     5.00,
			actualProfit:       5.00,
			threshold:          0.1,
			wantStatus:         ReconciliationStatusOK,
			wantDifferenceUSD:  0.00,
			wantDifferencePerc: 0.00,
		},
		{
			name:               "small positive difference (0.05%)",
			expectedProfit:     5.00,
			actualProfit:       5.0025,
			threshold:          0.1,
			wantStatus:         ReconciliationStatusOK,
			wantDifferenceUSD:  0.0025,
			wantDifferencePerc: 0.05,
		},
		{
			name:               "near threshold (0.08%)",
			expectedProfit:     5.00,
			actualProfit:       4.996,
			threshold:          0.1,
			wantStatus:         ReconciliationStatusNearThreshold,
			wantDifferenceUSD:  -0.004,
			wantDifferencePerc: -0.08,
		},
		{
			name:               "exceeds threshold (0.15%)",
			expectedProfit:     5.00,
			actualProfit:       4.9925,
			threshold:          0.1,
			wantStatus:         ReconciliationStatusFailed,
			wantDifferenceUSD:  -0.0075,
			wantDifferencePerc: -0.15,
		},
		{
			name:               "significant loss (26.92%)",
			expectedProfit:     5.20,
			actualProfit:       3.80,
			threshold:          0.1,
			wantStatus:         ReconciliationStatusFailed,
			wantDifferenceUSD:  -1.40,
			wantDifferencePerc: -26.92,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			cfg := config.LossDetectionConfig{
				Enabled:          true,
				ThresholdPercent: tt.threshold,
			}
			engine := NewReconciliationEngine(cfg)

			// Mock trade avec balances
			trade := &CompletedTrade{
				TradeID:           "test-trade-001",
				ExpectedProfitUSD: tt.expectedProfit,
				BalancesBefore: &Balances{
					AscendexUSDT:  1000.00,
					AscendexXDai:  0.00,
					MtPelerinUSDT: 0.00,
					MtPelerinXDai: 500.00,
					SnapshotTime:  time.Now().UTC(),
				},
				BalancesAfter: &Balances{
					AscendexUSDT:  750.00,
					AscendexXDai:  245.00,
					MtPelerinUSDT: 255.00 + tt.actualProfit, // Simulate actual profit
					MtPelerinXDai: 255.00,
					SnapshotTime:  time.Now().UTC(),
				},
			}

			ctx := context.Background()
			rec, err := engine.ReconcileTrade(ctx, trade)

			require.NoError(t, err)
			assert.Equal(t, tt.wantStatus, rec.Status)
			assert.InDelta(t, tt.wantDifferenceUSD, rec.DifferenceUSD, 0.01)
			assert.InDelta(t, tt.wantDifferencePerc, rec.DifferencePercent, 0.01)
		})
	}
}

func TestReconciliationEngine_ReconcileTrade_MissingSnapshots(t *testing.T) {
	cfg := config.DefaultLossDetectionConfig()
	engine := NewReconciliationEngine(cfg)

	trade := &CompletedTrade{
		TradeID:        "test-trade-002",
		BalancesBefore: nil, // Missing snapshot
		BalancesAfter:  &Balances{},
	}

	ctx := context.Background()
	_, err := engine.ReconcileTrade(ctx, trade)

	require.Error(t, err)
	assert.Contains(t, err.Error(), "missing balance snapshots")
}

func TestLossDetector_ProcessReconciliation_AutoPause(t *testing.T) {
	// Mock dependencies
	mockStateManager := &MockStateManager{}
	mockIncidentManager := &MockIncidentManager{}
	mockNotificationSvc := &MockNotificationService{}

	cfg := config.LossDetectionConfig{
		Enabled:        true,
		ThresholdPercent: 0.1,
		AutoPause:      true,
		NotifyTelegram: true,
	}

	detector := NewLossDetector(cfg, mockStateManager, mockIncidentManager, mockNotificationSvc)

	// Réconciliation avec perte détectée
	rec := &TradeReconciliation{
		TradeID:           "test-trade-003",
		ExpectedProfitUSD: 5.20,
		ActualProfitUSD:   3.80,
		DifferenceUSD:     -1.40,
		DifferencePercent: -26.92,
		Status:            ReconciliationStatusFailed,
	}

	ctx := context.Background()
	err := detector.ProcessReconciliation(ctx, rec)

	require.NoError(t, err)

	// Vérifier que Pause a été appelé
	assert.True(t, mockStateManager.PauseCalled)
	assert.Contains(t, mockStateManager.PauseReason, "Loss detected")

	// Vérifier que incident a été créé
	assert.True(t, mockIncidentManager.CreateCalled)

	// Vérifier que notification a été envoyée
	assert.True(t, mockNotificationSvc.SendTelegramCalled)
}
```

### Tests d'Intégration

```go
// tests/integration/loss_detection_test.go
// +build integration

package integration

import (
	"context"
	"testing"
	"time"

	"github.com/marcel/bot_Abritage/internal/config"
	"github.com/marcel/bot_Abritage/internal/execution"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestLossDetection_FullFlow(t *testing.T) {
	// Setup: Initialize test database, mock exchanges, etc.
	ctx := context.Background()
	testEnv := setupTestEnvironment(t)
	defer testEnv.Cleanup()

	// Configurer détection de pertes
	cfg := config.LossDetectionConfig{
		Enabled:          true,
		ThresholdPercent: 0.1,
		AutoPause:        true,
		NotifyTelegram:   false, // Disable pour tests
	}

	// Créer trade avec perte significative
	trade := &execution.CompletedTrade{
		TradeID:           "integration-test-001",
		ExpectedProfitUSD: 5.20,
		BalancesBefore:    testEnv.MockBalancesBefore(),
		BalancesAfter:     testEnv.MockBalancesAfter(3.80), // Perte de $1.40
	}

	// Exécuter réconciliation
	reconciliationEngine := execution.NewReconciliationEngine(cfg)
	rec, err := reconciliationEngine.ReconcileTrade(ctx, trade)
	require.NoError(t, err)

	// Vérifier détection perte
	assert.Equal(t, execution.ReconciliationStatusFailed, rec.Status)
	assert.InDelta(t, -1.40, rec.DifferenceUSD, 0.01)

	// Processus loss detection
	lossDetector := execution.NewLossDetector(
		cfg,
		testEnv.StateManager,
		testEnv.IncidentManager,
		testEnv.NotificationService,
	)

	err = lossDetector.ProcessReconciliation(ctx, rec)
	require.NoError(t, err)

	// Vérifier état système = PAUSED
	state, err := testEnv.StateManager.GetCurrentState(ctx)
	require.NoError(t, err)
	assert.Equal(t, "PAUSED", state.State)

	// Vérifier incident créé dans DB
	incidents, err := testEnv.IncidentManager.ListUnresolved(ctx)
	require.NoError(t, err)
	assert.Len(t, incidents, 1)
	assert.Equal(t, "LOSS_DETECTED", incidents[0].Type)

	// Vérifier log ERROR écrit
	logs := testEnv.ReadErrorLogs()
	assert.Contains(t, logs, "loss_detected")
	assert.Contains(t, logs, "integration-test-001")
}

func TestLossDetection_SafeModeActivation(t *testing.T) {
	ctx := context.Background()
	testEnv := setupTestEnvironment(t)
	defer testEnv.Cleanup()

	cfg := config.LossDetectionConfig{
		Enabled:          true,
		ThresholdPercent: 0.1,
		AutoPause:        true,
		SafeModeAfterN:   3,
	}

	lossDetector := execution.NewLossDetector(
		cfg,
		testEnv.StateManager,
		testEnv.IncidentManager,
		testEnv.NotificationService,
	)

	// Simuler 3 pertes consécutives en moins de 10 minutes
	for i := 0; i < 3; i++ {
		rec := &execution.TradeReconciliation{
			TradeID:           fmt.Sprintf("test-loss-%d", i+1),
			ExpectedProfitUSD: 5.00,
			ActualProfitUSD:   3.50,
			DifferenceUSD:     -1.50,
			DifferencePercent: -30.0,
			Status:            execution.ReconciliationStatusFailed,
		}

		err := lossDetector.ProcessReconciliation(ctx, rec)
		require.NoError(t, err)

		// Simuler délai entre pertes
		time.Sleep(100 * time.Millisecond)
	}

	// Vérifier SAFE MODE activé
	state, err := testEnv.StateManager.GetCurrentState(ctx)
	require.NoError(t, err)
	assert.Equal(t, "SAFE", state.State)

	// Vérifier incident SAFE_MODE_ACTIVATED créé
	incidents, err := testEnv.IncidentManager.ListUnresolved(ctx)
	require.NoError(t, err)

	safeModeIncident := false
	for _, inc := range incidents {
		if inc.Type == "SAFE_MODE_ACTIVATED" {
			safeModeIncident = true
			break
		}
	}
	assert.True(t, safeModeIncident, "SAFE MODE incident should be created")
}
```

---

## Dépendances et Intégration

### Dépendances Externes

**Story 5.3: Trade Execution with Balance Snapshots (BLOQUANTE)**
- Fournit les snapshots de balances avant/après
- Fournit la structure `CompletedTrade`
- Fournit les frais estimés et réels

**Story 2.6: SAFE MODE Implementation**
- Fournit le mécanisme SAFE MODE
- Gère les transitions RUNNING → PAUSED → SAFE
- Gère le compteur de critical events

**Story 6.1: Database Schema - Audit Tables**
- Fournit la table `incidents` (PostgreSQL)
- Permet la persistance des incidents LOSS_DETECTED

**Story 7.2: Critical Event Notifications**
- Fournit le service de notifications Telegram
- Gère l'envoi de messages avec retry et rate limiting

### Points d'Intégration

**1. Exécution de Trade (Story 5.3)**
```go
// Après exécution complète d'un trade
func (te *TradeExecutor) Execute(ctx context.Context, opportunity *Opportunity) error {
	// ... exécution trade ...

	// Snapshot balances APRÈS
	balancesAfter, err := te.snapshotManager.CaptureBalances(ctx)
	if err != nil {
		return fmt.Errorf("capturing post-trade balances: %w", err)
	}

	completedTrade := &CompletedTrade{
		TradeID:           tradeID,
		ExpectedProfitUSD: opportunity.ProfitEstimated,
		BalancesBefore:    balancesBefore,
		BalancesAfter:     balancesAfter,
		FeesEstimatedUSD:  feesEstimated,
		FeesActualUSD:     feesActual,
	}

	// Réconciliation
	rec, err := te.reconciliationEngine.ReconcileTrade(ctx, completedTrade)
	if err != nil {
		return fmt.Errorf("reconciling trade: %w", err)
	}

	// Détection perte
	if err := te.lossDetector.ProcessReconciliation(ctx, rec); err != nil {
		return fmt.Errorf("processing reconciliation: %w", err)
	}

	return nil
}
```

**2. State Manager (Story 2.1)**
```go
// internal/state/manager.go

// Pause met le bot en état PAUSED.
func (sm *Manager) Pause(ctx context.Context, reason string) error {
	sm.mu.Lock()
	defer sm.mu.Unlock()

	if sm.currentState == StatePaused {
		return ErrAlreadyPaused
	}

	previousState := sm.currentState
	sm.currentState = StatePaused

	// Persist dans DB
	if err := sm.repo.UpdateState(ctx, StatePaused, reason); err != nil {
		sm.currentState = previousState // Rollback
		return fmt.Errorf("updating state to paused: %w", err)
	}

	log.Warn().
		Str("previous_state", string(previousState)).
		Str("reason", reason).
		Msg("Bot paused")

	return nil
}
```

**3. Incident Manager (Story 6.4)**
```go
// internal/incidents/manager.go

// Create crée un nouvel incident dans la DB.
func (im *Manager) Create(ctx context.Context, incident *Incident) error {
	incident.ID = uuid.New().String()
	incident.Timestamp = time.Now().UTC()
	incident.Resolved = false

	if err := im.repo.InsertIncident(ctx, incident); err != nil {
		return fmt.Errorf("inserting incident: %w", err)
	}

	log.Error().
		Str("incident_id", incident.ID).
		Str("type", string(incident.Type)).
		Str("severity", string(incident.Severity)).
		Msg(incident.Message)

	return nil
}
```

---

## Considérations de Sécurité

### Protection Financière

**1. Tolérance Zéro sur les Snapshots Manquants**
- Si `BalancesBefore` ou `BalancesAfter` est `nil`, le trade est **immédiatement aborté**
- Pas de réconciliation possible sans snapshots complets
- Erreur critique loggée, incident créé

**2. Validation Balances Cohérentes**
- Toutes les balances doivent être ≥ 0
- Balances négatives = erreur critique, SAFE MODE activé
- Balances NULL/0 (toutes) = warning API potentielle

**3. Principe "Pause > Action"**
- En cas de doute sur la réconciliation, toujours pauser
- Meilleur perdre une opportunité que perdre du capital
- Reprise manuelle requise (pas de reprise automatique après perte)

### Sécurité des Données

**1. Masquage des Valeurs Sensibles**
- Balances complètes loggées uniquement en mode DEBUG
- Production: balances masquées dans logs publics
- Snapshots complets stockés uniquement en DB (accès restreint)

**2. Immutabilité de l'Audit Trail**
- Table `trades` = INSERT-only (pas de UPDATE/DELETE)
- Incidents `resolved` flag mais jamais supprimés
- Logs `trades.log` jamais rotatés (audit permanent)

**3. Authentification Dashboard**
- Visualisation incidents nécessite token auth
- Balances détaillées masquées par défaut
- Drill-down balances nécessite confirmation utilisateur

---

## Gestion des Erreurs

### Patterns de Gestion d'Erreurs

**1. Erreurs Réconciliation**
```go
var (
	ErrMissingSnapshots    = errors.New("missing balance snapshots")
	ErrNegativeBalance     = errors.New("negative balance detected")
	ErrInvalidBalanceData  = errors.New("invalid balance data")
	ErrReconciliationFailed = errors.New("trade reconciliation failed")
)

// Wrapping avec contexte
if trade.BalancesBefore == nil {
	return nil, fmt.Errorf("reconciling trade %s: %w", trade.TradeID, ErrMissingSnapshots)
}
```

**2. Erreurs Pause**
```go
if err := ld.stateManager.Pause(ctx, reason); err != nil {
	// CRITICAL: Si pause échoue, on ne peut pas protéger le capital
	log.Error().Err(err).Msg("CRITICAL: Failed to pause bot after loss detection")

	// Tentative SAFE MODE comme fallback
	if safeErr := ld.stateManager.ActivateSafeMode(ctx, "pause_failed"); safeErr != nil {
		log.Error().Err(safeErr).Msg("CRITICAL: Failed to activate SAFE MODE")
		// Dernier recours: panic (arrêt processus pour éviter pertes)
		panic("cannot pause or activate SAFE MODE - stopping to prevent capital loss")
	}
}
```

**3. Erreurs Notification**
```go
// Notification échec = non-critique, continue quand même
if err := ld.sendNotification(ctx, rec); err != nil {
	log.Error().Err(err).Msg("failed to send Telegram notification for loss detection")
	// Continue (pause + incident créés, notification secondaire)
}
```

### Récupération d'Erreurs

**1. Réconciliation Timeout**
- Si calcul réconciliation >2s, log WARNING mais continue
- Si >5s, abort et marquer trade "reconciliation_timeout"
- Pause automatique activée par sécurité

**2. Database Erreurs**
- Si incident création échoue, continue quand même avec pause
- Retry insertion incident 3x avec backoff exponentiel
- Si tous échouent, log ERROR mais pause reste active

**3. State Manager Indisponible**
- Si StateManager down, escalade vers SAFE MODE
- SAFE MODE persistent même après restart
- Requiert intervention manuelle explicite

---

## Instructions de Test

### Tests Unitaires (Go)

**1. Tests Réconciliation Engine**
```bash
# Exécuter tests réconciliation
go test -v ./internal/execution -run TestReconciliation

# Tests avec coverage
go test -coverprofile=coverage.out ./internal/execution
go tool cover -html=coverage.out

# Tests race conditions
go test -race ./internal/execution
```

**Scénarios à tester:**
- Réconciliation OK (écart <0.1%)
- Réconciliation Near Threshold (0.05% - 0.1%)
- Réconciliation Failed (écart >0.1%)
- Snapshots manquants
- Balances négatives
- Balances NULL/0
- Frais incorrects

**2. Tests Loss Detector**
```bash
# Tests détection de pertes
go test -v ./internal/execution -run TestLossDetector
```

**Scénarios:**
- Détection désactivée (config)
- Auto-pause désactivée (config)
- Notification Telegram désactivée
- Pause réussie après perte
- Incident créé correctement
- SAFE MODE après 3 pertes
- Concurrent loss detection (race)

**3. Tests Snapshot Manager**
```bash
# Tests snapshots balances
go test -v ./internal/execution -run TestSnapshotManager
```

**Scénarios:**
- Capture balances réussie
- Timeout API (>5s)
- API erreur (balances NULL)
- Validation balances négatives
- Snapshot timestamp précis

### Tests d'Intégration

**1. Flow Complet Loss Detection**
```bash
# Tests intégration complets
go test -tags=integration -v ./tests/integration -run TestLossDetection
```

**Setup:**
- Database PostgreSQL test
- Mock exchanges (AscendEX, Mt Pelerin)
- Mock Telegram API
- Configuration test

**Scénarios:**
- Trade complet avec réconciliation OK
- Trade avec perte détectée → pause
- 3 pertes consécutives → SAFE MODE
- Reprise manuelle après perte
- Résolution incident
- Dashboard affiche incident

**2. Tests End-to-End**
```bash
# E2E avec bot complet
./scripts/test-loss-detection-e2e.sh
```

**Flow:**
1. Démarrer bot en dry-run
2. Simuler trade avec perte (mock API)
3. Vérifier pause automatique
4. Vérifier incident dans DB
5. Vérifier log ERROR écrit
6. Vérifier dashboard affiche banner
7. Reprendre manuellement avec `botctl resume`
8. Vérifier état RUNNING restauré

### Tests Manuels

**Checklist Test Manuel:**

```markdown
## Test 1: Réconciliation OK
- [ ] Configurer threshold_percent: 0.1
- [ ] Exécuter trade avec profit attendu = réel (spread stable)
- [ ] Vérifier log INFO "reconciliation_ok"
- [ ] Vérifier bot reste RUNNING
- [ ] Vérifier aucun incident créé

## Test 2: Perte Détectée (>0.1%)
- [ ] Mock exchange API pour simuler perte (frais élevés)
- [ ] Exécuter trade
- [ ] Vérifier log ERROR "loss_detected"
- [ ] Vérifier bot passe en PAUSED (dashboard badge gris)
- [ ] Vérifier incident créé dans DB
- [ ] Vérifier notification Telegram reçue
- [ ] Vérifier dashboard banner rouge

## Test 3: Reprise Manuelle
- [ ] Après perte détectée, bot en PAUSED
- [ ] Exécuter `botctl resume`
- [ ] Vérifier état passe PAUSED → RUNNING
- [ ] Vérifier log INFO "manual_resume"
- [ ] Vérifier dashboard badge vert
- [ ] Vérifier incident reste `resolved: false`

## Test 4: SAFE MODE Activation
- [ ] Configurer safe_mode_after_n: 3
- [ ] Simuler 3 pertes consécutives (<10 min)
- [ ] Vérifier état passe PAUSED → SAFE
- [ ] Vérifier incident SAFE_MODE_ACTIVATED créé
- [ ] Vérifier `botctl resume` échoue (requires --confirm-safe)
- [ ] Vérifier `botctl resume --confirm-safe` réussit

## Test 5: Cas Limites
- [ ] Trade avec profit supérieur à attendu (+30%)
  - Vérifier log WARNING "unexpected_higher_profit"
  - Vérifier bot continue trading
- [ ] Trade exactement au seuil (0.1%)
  - Vérifier log WARNING "near_threshold"
  - Vérifier bot continue trading (pas de pause)
- [ ] Snapshot manquant
  - Vérifier trade aborted immédiatement
  - Vérifier log ERROR "missing_snapshots"
  - Vérifier pause activée

## Test 6: Dashboard
- [ ] Ouvrir dashboard après perte détectée
- [ ] Vérifier banner rouge visible
- [ ] Vérifier message contient trade_id, montants, %
- [ ] Vérifier onglet Alerts affiche incident
- [ ] Vérifier dernier trade status "reconciliation_failed"
- [ ] Reprendre bot, vérifier banner disparaît
```

---

## Notes d'Implémentation

### Ordre d'Implémentation Recommandé

**Phase 1: Structures de Données et Types (2h)**
1. Créer `internal/execution/types.go` avec types `TradeReconciliation`, `BalanceReconciliation`, `ReconciliationStatus`
2. Créer `internal/config/types.go` avec type `LossDetectionConfig`
3. Ajouter section `loss_detection` dans `config.yaml`
4. Créer tests unitaires pour validation types

**Phase 2: Snapshot Manager (3h)**
1. Implémenter `internal/execution/snapshots.go`
2. Fonction `CaptureBalances(ctx) (*Balances, error)`
3. Validation balances (≥0, non-NULL)
4. Tests unitaires snapshots (mock exchanges)
5. Tests timeout et erreurs API

**Phase 3: Reconciliation Engine (4h)**
1. Implémenter `internal/execution/reconciliation.go`
2. Fonction `ReconcileTrade(ctx, trade) (*TradeReconciliation, error)`
3. Calcul profit attendu vs réel
4. Détection écarts et détermination statut
5. Logging structuré (zerolog)
6. Tests unitaires table-driven (tous scénarios)

**Phase 4: Loss Detector (4h)**
1. Implémenter `internal/execution/loss_detector.go`
2. Fonction `ProcessReconciliation(ctx, rec) error`
3. Intégration State Manager (pause)
4. Intégration Incident Manager (création incident)
5. Intégration Notification Service (Telegram)
6. Tests unitaires avec mocks

**Phase 5: Intégration Trade Executor (2h)**
1. Modifier `internal/execution/executor.go`
2. Ajouter appels réconciliation après trade
3. Gérer erreurs réconciliation
4. Tests d'intégration flow complet

**Phase 6: Dashboard et CLI (3h)**
1. Ajouter banner rouge dashboard (loss detected)
2. Afficher incidents dans onglet Alerts
3. CLI `botctl resolve-incident <id> --reason "..."`
4. Tests E2E dashboard

**Phase 7: Tests et Documentation (2h)**
1. Tests intégration complets
2. Tests E2E avec bot complet
3. Documentation README
4. Checklist test manuel

**Durée Totale Estimée: 20h**

### Performance et Optimisations

**1. Réconciliation Asynchrone (Optionnel V2)**
- Réconciliation peut être exécutée dans goroutine séparée
- Trade continue immédiatement, réconciliation en background
- Pause déclenchée de manière asynchrone si perte détectée
- **Attention:** Nécessite synchronisation pour éviter race conditions

**2. Cache Réconciliation (Optionnel V2)**
- Cache résultats réconciliation en Redis (TTL 5min)
- Évite re-calcul si même trade_id demandé multiple fois
- Utile pour dashboard refresh fréquent

**3. Batch Reconciliation (Post-MVP)**
- Réconcilier plusieurs trades en batch (ex: 10 trades simultanés)
- Optimiser requêtes DB (bulk insert incidents)
- Améliorer performance pour haut volume

### Patterns de Code Importants

**1. Error Wrapping Systématique**
```go
if err != nil {
	return nil, fmt.Errorf("capturing balances for trade %s: %w", tradeID, err)
}
```

**2. Context Timeouts Partout**
```go
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()
```

**3. Logging Structuré (zerolog)**
```go
log.Error().
	Str("event", "loss_detected").
	Str("trade_id", rec.TradeID).
	Float64("expected_profit_usd", rec.ExpectedProfitUSD).
	Float64("actual_profit_usd", rec.ActualProfitUSD).
	Msg("Loss detected on trade")
```

**4. Table-Driven Tests**
```go
tests := []struct {
	name string
	input float64
	want ReconciliationStatus
}{
	{"exact match", 5.00, ReconciliationStatusOK},
	{"small diff", 4.996, ReconciliationStatusOK},
	{"threshold", 4.995, ReconciliationStatusNearThreshold},
	{"failed", 4.80, ReconciliationStatusFailed},
}

for _, tt := range tests {
	t.Run(tt.name, func(t *testing.T) {
		// ...
	})
}
```

---

## Références

**Documents de Référence:**
- Epic 5 Details: `_bmad-output/planning-artifacts/epics.md` lignes 1261-1416
- Architecture Decisions: `_bmad-output/planning-artifacts/architecture.md`
- Project Context: `_bmad-output/project-context.md` (règles Go, patterns)
- PRD: `_bmad-output/planning-artifacts/prd.md` (FR13, FR36, NFR-REL-3)

**FRs Couvertes par cette Story:**
- **FR13:** Détection auto pertes inexpliquées (écarts >0.1%) + pause auto
- **FR36:** Principe "Pause > Action" (doute → arrêter plutôt que continuer)

**NFRs Applicables:**
- **NFR-REL-3:** Tolérance ZÉRO perte données trades (snapshots obligatoires)
- **NFR-INT-2:** Safe mode si échecs répétés (3 pertes en 10min)
- **NFR-SEC-3:** Masquage données sensibles dans logs (balances complètes)
- **NFR-PERF-3:** Logging non-bloquant (réconciliation async si nécessaire)

**Architecture Components:**
- `internal/execution/reconciliation.go` - Reconciliation Engine
- `internal/execution/loss_detector.go` - Loss Detection Logic
- `internal/execution/snapshots.go` - Balance Snapshot Manager
- `internal/incidents/manager.go` - Incident Management
- `internal/state/manager.go` - State Transitions (RUNNING → PAUSED)
- `internal/notifications/telegram.go` - Telegram Notifications

**Database Tables:**
- `trades` (SQLite) - Trades immutables avec snapshots_json
- `incidents` (PostgreSQL) - Incidents LOSS_DETECTED
- `system_state` (PostgreSQL) - État système (PAUSED après perte)

**Configuration:**
```yaml
loss_detection:
  enabled: true
  threshold_percent: 0.1
  auto_pause: true
  notify_telegram: true
  safe_mode_after_n: 3
```

---

**FIN DE LA STORY 5.4**

*Cette story implémente un mécanisme de sécurité CRITIQUE pour bot_Abritage. La détection de pertes inexpliquées et la pause automatique protègent le capital de l'utilisateur contre les erreurs de calcul, les problèmes API, et les anomalies de marché. Le principe "Pause > Action" garantit qu'en cas de doute, le bot arrête le trading plutôt que de risquer des pertes supplémentaires.*

*Estimation de complexité: HIGH (20h) en raison de l'intégration avec multiples composants (State Manager, Incident Manager, Notification Service), de la criticité financière (zéro tolérance erreur), et de la nécessité de tests exhaustifs (réconciliation, cas limites, SAFE MODE).*
