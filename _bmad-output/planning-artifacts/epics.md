---
stepsCompleted: ['step-01-validate-prerequisites', 'step-02-design-epics', 'step-03-create-stories', 'step-04-final-validation']
inputDocuments:
  - 'C:\Users\Marcel\Documents\Abritage\bot_Abritage\_bmad-output\planning-artifacts\prd.md'
  - 'C:\Users\Marcel\Documents\Abritage\bot_Abritage\_bmad-output\planning-artifacts\architecture.md'
  - 'C:\Users\Marcel\Documents\Abritage\bot_Abritage\_bmad-output\planning-artifacts\ux-design-specification.md'
---

# bot_Abritage - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for bot_Abritage, decomposing the requirements from the PRD, UX Design if it exists, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

**1. Configuration & Setup (7 FRs)**

- **FR1:** User #0 peut installer bot_Abritage via git clone + venv + pip install sans dépendances système externes (hors Python ≥3.11)
- **FR2:** User #0 peut initialiser la configuration via commande `bot init` générant fichier YAML de configuration
- **FR3:** User #0 peut éditer manuellement le fichier de configuration YAML (`~/.bot-abritage/config.yaml`)
- **FR4:** User #0 peut définir des limites de trading (max_trades_per_day, max_amount_per_trade_usd, max_total_exposure_usd)
- **FR5:** User #0 peut injecter secrets API (clés exchanges) via variables d'environnement
- **FR6:** Le système peut valider la configuration au démarrage (pre-flight checks : config valide, connectivité API, balances suffisantes)
- **FR7:** User #0 peut override ponctuellement des paramètres config via arguments CLI

**2. Trading Automation & Execution (9 FRs)**

- **FR8:** Le système peut détecter automatiquement les opportunités d'arbitrage sur Route #1 (xDai/USDT entre AscendEX et Mt Pelerin)
- **FR9:** Le système peut exécuter automatiquement des trades d'arbitrage lorsqu'une opportunité est détectée et que les limites ne sont pas atteintes
- **FR10:** Le système peut appliquer strictement les limites configurées (quotidiennes, par trade, exposition totale)
- **FR11:** Le système peut refuser automatiquement toute exécution qui violerait une limite configurée
- **FR12:** Le système peut capturer les snapshots de balances avant et après chaque trade
- **FR13:** Le système peut détecter automatiquement les pertes inexpliquées (écarts balances >0.1%) et se mettre en pause
- **FR14:** User #0 peut lancer le système en mode dry-run (simulation complète sans exécution réelle)
- **FR15:** Le système peut logger les trades dry-run avec le même format que les trades réels (flag `dry_run: true`)
- **FR16:** User #0 peut désactiver explicitement le mode dry-run pour passer en LIVE

**3. Monitoring & Observability (11 FRs)**

- **FR17:** User #0 peut visualiser le status global du système via dashboard web (état RUNNING/PAUSED/SAFE/ERROR, uptime, dernier heartbeat)
- **FR18:** User #0 peut consulter les 5-10 derniers trades via dashboard (timestamp, pair, montant, profit net, statut)
- **FR19:** User #0 peut visualiser le P&L agrégé (aujourd'hui, 7 derniers jours, 30 derniers jours) via dashboard
- **FR20:** User #0 peut visualiser les alertes actives et incidents non-résolus via dashboard
- **FR21:** User #0 peut consulter la configuration active en mode read-only via dashboard
- **FR22:** User #0 peut accéder au dashboard uniquement en localhost (http://127.0.0.1:PORT)
- **FR23:** User #0 peut consulter les logs JSON structurés en temps réel via fichiers locaux (`~/.bot-abritage/logs/`)
- **FR24:** User #0 peut analyser les logs avec outils standard (grep, jq, tail -f)
- **FR25:** User #0 peut vérifier la santé du service via endpoint HTTP `/health`
- **FR26:** User #0 peut consulter le statut complet du système via commande CLI `bot status`
- **FR27:** User #0 peut consulter le statut au format JSON pour scripting via `bot status --json`

**4. Control & Safety (9 FRs)**

- **FR28:** User #0 peut démarrer le service backend via commande CLI `bot start`
- **FR29:** User #0 peut arrêter immédiatement le trading via commande `bot emergency-stop` avec confirmation interactive
- **FR30:** User #0 peut mettre en pause le trading (stop trades, monitoring actif) via commande `bot pause`
- **FR31:** User #0 peut reprendre le trading après pause via commande `bot resume`
- **FR32:** Le système peut se mettre automatiquement en SAFE MODE après N crashes consécutifs (N=3 en 10 minutes)
- **FR33:** Le système en SAFE MODE peut désactiver complètement le trading tout en maintenant le monitoring actif
- **FR34:** User #0 peut sortir manuellement du SAFE MODE uniquement via commande explicite `bot resume --confirm-safe`
- **FR35:** Le système peut se mettre automatiquement en pause si health check échoue (last_heartbeat >60s)
- **FR36:** Le système peut appliquer le principe "Pause > Action" (en cas de doute, arrêter plutôt que continuer)

**5. Audit & Compliance (9 FRs)**

- **FR37:** Le système peut persister de manière immutable tous les trades exécutés dans base de données SQLite locale
- **FR38:** Le système peut persister l'état courant (RUNNING/PAUSED/SAFE), snapshots balances, checkpoints validés, incidents dans SQLite
- **FR39:** User #0 peut consulter directement la base de données SQLite pour forensics (`sqlite3 ~/.bot-abritage/bot.db`)
- **FR40:** Le système peut logger chaque événement significatif au format JSON structuré (timestamp, level, event, données contextuelles)
- **FR41:** Le système peut séparer les logs par type (bot.log général, trades.log jamais rotation, errors.log incidents uniquement)
- **FR42:** Le système peut appliquer rotation simple des logs par taille (100MB max, pas de compression MVP)
- **FR43:** Le système peut conserver les logs minimum 90 jours (compliance fiscale)
- **FR44:** User #0 peut exporter l'historique des trades au format CSV pour déclaration fiscale (Post-MVP)
- **FR45:** Le système peut garantir la traçabilité complète de chaque euro (audit trail : balance avant → trade → balance après → reconciliation)

**6. Notifications & Alerts (4 FRs)**

- **FR46:** Le système peut notifier User #0 via Telegram en cas de crash du service (PID, timestamp, traceback)
- **FR47:** Le système peut notifier User #0 via Telegram lorsque SAFE MODE est activé (raison, dernier trade, état balances)
- **FR48:** Le système peut notifier User #0 via Telegram en cas d'incident critique (type incident, montant impacté si applicable)
- **FR49:** Le système peut limiter les notifications aux événements critiques uniquement (pas de spam)

**7. System Management (7 FRs)**

- **FR50:** Le système peut tourner comme daemon local long-running (processus unique, non-distribué)
- **FR51:** Le système peut redémarrer automatiquement après crash (max N=3 tentatives en 10 minutes avant SAFE MODE)
- **FR52:** Le système peut persister son PID dans fichier local pour détection de crash
- **FR53:** Le système peut mettre à jour un heartbeat toutes les 10 secondes en base de données
- **FR54:** Le système peut communiquer avec le CLI via API HTTP local (localhost:PORT, authentification par token local)
- **FR55:** Le système peut refuser toute connexion non-localhost (bind 127.0.0.1 uniquement, jamais 0.0.0.0)
- **FR56:** User #0 peut authentifier ses requêtes CLI→Backend via token généré à l'installation (`~/.bot-abritage/token`)

**Post-MVP Functional Requirements (8 FRs)**

- **FR57:** Le système peut supporter une abstraction générique RouteEngine permettant plusieurs routes d'arbitrage
- **FR58:** Le système peut exécuter Route #1 (xDai/USDT) via interface abstraite RouteEngine
- **FR59:** User #0 peut instancier Route #2 (stub/sandbox) en dry-run pour preuve structurelle
- **FR60:** Thomas peut installer bot_Abritage via wizard interactif `bot init --interactive`
- **FR61:** Thomas peut consulter la documentation utilisateur (installation, configuration, troubleshooting)
- **FR62:** Thomas peut gérer plusieurs profils de configuration (dev, staging, prod)
- **FR63:** Thomas peut consulter l'historique complet des trades avec filtres basiques via dashboard
- **FR64:** Thomas peut recevoir des notifications Email en backup de Telegram

**Total MVP FRs: 56 (FR1-FR56)**

### NonFunctional Requirements

**1. Performance (4 NFRs)**

- **NFR-PERF-1:** Latence détection opportunités ≤5s (cible <2s)
  - Justification: Les opportunités visées vivent des dizaines de secondes à plusieurs minutes
  - Test: Mesure timestamp spread vs timestamp détection système

- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s
  - Le dashboard est informatif, pas décisionnel
  - Test: Mesure time-to-interactive + latency refresh

- **NFR-PERF-3:** **CRITIQUE** - Logging non-bloquant (jamais bloquer trade)
  - Implémentation: Écriture logs async/bufferisée
  - Comportement saturation: Safe mode activé (pas de drop silencieux)
  - Ordre priorité: 1. Trade correctness, 2. Logs completeness, 3. Performance
  - Test: Vérifier trade s'exécute même si logs I/O lent

- **NFR-PERF-4:** API timeout 5s max, pause si latence moyenne >3s
  - Comportement: Abort call, log WARN
  - Principe: Pas d'attente infinie, jamais
  - Test: Mock API avec délai >5s, vérifier timeout + abort

**2. Security (4 NFRs)**

- **NFR-SEC-1:** **CRITIQUE** - API keys en env vars UNIQUEMENT (jamais dans code/DB)
  - Interdit: Stockage fichier config, DB, apparition logs
  - Principe: Simplicité > cryptographie maison
  - Test: Grep logs/DB/config files pour patterns API keys → aucun résultat

- **NFR-SEC-2:** Token auth ≥32 chars random pour CLI-Backend
  - Génération: À l'installation, stocké `~/.bot-abritage/token`
  - Pas d'expiration MVP (rotation manuelle via CLI)
  - Test: Accès dashboard sans token → refusé (401)

- **NFR-SEC-3:** Masquage données sensibles dans logs
  - Interdit: API keys, secrets/tokens, balances complètes en clair
  - IDs partiels acceptés: `trade_abc***xyz`
  - Test: Audit logs pour patterns secrets → masqués

- **NFR-SEC-4:** **CRITIQUE** - Bind 127.0.0.1 uniquement (jamais expose externe)
  - Comportement tentative bind 0.0.0.0: Refuser démarrage + log ERROR
  - Principe: Sécurité par refus par défaut
  - Test: Tenter bind 0.0.0.0 → erreur + arrêt

**3. Integration (4 NFRs)**

- **NFR-INT-1:** Respect strict rate limits API (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)
  - Comportement si rate limit hit: Pause 60s, log WARN, reprise progressive
  - Principe: Aucun contournement agressif
  - Test: Mock API returning 429 → vérifier pause 60s

- **NFR-INT-2:** **CRITIQUE** - Safe mode si échecs API >20%
  - Retry policy: Max 2 retries, backoff exponentiel (1s → 3s → abandon)
  - Principe: Fail fast, fail visible
  - Test: Simuler taux échec 25% → safe mode activé

- **NFR-INT-3:** **CRITIQUE** - Validation schemas API responses (éviter données corrompues)
  - Comportement champ manquant/inconnu: Abort trade, log ERROR, safe mode si répété
  - Principe: Le bot ne devine jamais
  - Test: Mock API avec response malformée → trade aborté

- **NFR-INT-4:** Fiabilité Telegram 0% échec silencieux
  - Comportement si Telegram down: Log ERROR, système continue
  - Note: Telegram = confort, pas sécurité primaire
  - Test: Mock Telegram erreur → log ERROR, système continue

**4. Reliability (3 NFRs)**

- **NFR-REL-1:** Uptime cible 99.0% (~7h downtime/mois acceptable)
  - Justification: Self-hosted, dépendant APIs tierces hors contrôle
  - Objectif: Stabilité perçue, pas 5-nines enterprise
  - Test: Mesure uptime période 30j → ≥99%

- **NFR-REL-2:** Auto-restart ≤30s, intervention humaine ≤24h
  - Auto-restart après crash: ≤30 secondes
  - Principe: Le bot sait s'arrêter proprement
  - Test: Kill process → mesure temps jusqu'à restart automatique

- **NFR-REL-3:** **CRITIQUE** - Tolérance ZÉRO perte données trades
  - Snapshots balances: Avant/après chaque trade obligatoire
  - Persistance: SQLite local, transactions ACID
  - Test: Kill brutal process pendant trade → vérifier aucune perte données

**5. Maintainability (3 NFRs)**

- **NFR-MAINT-1:** **CRITIQUE** - Complexité code ≤50 lignes/fonction, cyclomatic ≤10
  - Principe: Lisibilité > cleverness
  - Test: Analyse statique code (pylint, radon) → vérifier métriques

- **NFR-MAINT-2:** Documentation minimum (README, docstrings critiques)
  - README: Clair (installation, config, usage basique)
  - Docstrings: Sur modules critiques (trading engine, API clients)
  - Test: Code review checklist → docstrings présents modules critiques

- **NFR-MAINT-3:** Stack traces complètes en logs ERROR/CRITICAL
  - Outil principal: Logs structurés JSON
  - Principe: Logs suffisent pour forensics post-mortem
  - Test: Provoquer exception → vérifier stack trace complète logs

**6. Compliance (3 NFRs)**

- **NFR-COMP-1:** ZÉRO télémétrie, 100% local (RGPD)
  - Télémétrie: ZÉRO externe
  - Stockage données: 100% local
  - Principe: Local-only par design
  - Test: Network monitoring → aucun call analytics/telemetry services

- **NFR-COMP-2:** **CRITIQUE** - Rétention logs ≥90j, export CSV fiscal
  - Export CSV format requis: Date/heure (ISO 8601), Pair, Montant, Prix, Fees, Exchange
  - Justification: Suffisant comptable humain + déclaration fiscale
  - Test: Générer export CSV après 100 trades → tous champs présents

- **NFR-COMP-3:** Disclaimers MiCA (pas conseil financier, pas custody)
  - Classification: Outil d'automation (pas produit fintech)
  - Documentation: Disclaimer "Pas de conseil financier", "Pas de custody fonds"
  - Principe: Compliance préventive par positionnement clair
  - Test: README contient disclaimers légaux clairs

**Total MVP NFRs: 21**

### Additional Requirements

**From Architecture Document:**

- **ARCH-1:** Langage Go (Golang) sélectionné pour performance, concurrency native (goroutines), type safety, déploiement trivial
- **ARCH-2:** Structure projet golang-standards/project-layout (cmd/, internal/, pkg/, web/, configs/)
- **ARCH-3:** CLI Framework: Cobra v1.8+ avec Viper pour configuration (YAML + env vars)
- **ARCH-4:** API Framework: Chi v5.1+ (router minimaliste, 100% compatible net/http)
- **ARCH-5:** Database Layer: sqlc v1.27+ pour type-safe code generation from SQL
- **ARCH-6:** Databases: SQLite (trades immutables), PostgreSQL (état système), Redis (cache prix, locks)
- **ARCH-7:** Database Migrations: golang-migrate v4.17+ (versionnées rigoureuses)
- **ARCH-8:** Redis Usage Patterns: Cache + Distributed Locks (pas Pub/Sub MVP, Channels Go pour events)
- **ARCH-9:** Authentication CLI-Backend: Token Statique (≥32 chars random, .env, HTTP Header validation)
- **ARCH-10:** Secrets Management: godotenv + Fail-Fast Validation + SIGHUP Reload
- **ARCH-11:** API Error Handling: HTTP Status Codes + JSON Error Body Simple
- **ARCH-12:** Inter-Service Communication: Channels Go (Type-Safe, In-Memory, Fast) - pas Redis Pub/Sub MVP
- **ARCH-13:** CI/CD Pipeline: GitHub Actions (Test + Lint + Build automatisés)
- **ARCH-14:** Monitoring Strategy: zerolog Logs + Optionnel Prometheus Metrics + Telegram Alerts Uniquement
- **ARCH-15:** Structured Logging: zerolog (performance maximale, alloc zéro, async, JSON)
- **ARCH-16:** Daemon Management: systemd Type=notify avec coreos/go-systemd pour readiness signaling
- **ARCH-17:** Concurrency: Goroutines natives, Channels pour communication, Context pour cancellation/timeouts
- **ARCH-18:** Testing Framework: Built-in testing + testify/assert + httptest + gomock
- **ARCH-19:** Code Organization: Dependency Injection, Interface-based design, Error wrapping avec context
- **ARCH-20:** Project Initialization Commands détaillés (go mod init, structure directories, fichiers main)

**Starter Template Note (ARCH - Story 1):**
```bash
# Setup complet environnement Go
1. go mod init github.com/marcel/bot_Abritage
2. Créer structure directories (cmd, internal, pkg, web, configs)
3. go get dependencies core (cobra, chi, sqlc, zerolog, viper)
4. Setup sqlc configuration
5. Créer systemd service file
6. Tester compilation bot + botctl binaires
7. Valider structure avec golangci-lint
```

**From UX Design Document:**

- **UX-1:** Dashboard Design: HTML/CSS Pur + PicoCSS ou Water.css (micro-framework léger)
- **UX-2:** JavaScript vanilla minimal pour refresh dashboard et interactions critiques
- **UX-3:** CSS Variables pour états sémantiques (vert/orange/rouge/gris)
- **UX-4:** Performance Dashboard: Chargement <2s, refresh ≤1s
- **UX-5:** Progressive Disclosure: `<details>`/`<summary>` HTML natif pour drill-down logs
- **UX-6:** Responsive Strategy: Desktop-first (viewport optimal 1280x720+), mobile optionnel futur
- **UX-7:** Accessibilité: Contraste couleurs ≥4.5:1 (WCAG AA), keyboard navigation, screen readers
- **UX-8:** Composants UI essentiels: Status Badge, Trade Card, P&L Summary, Control Buttons, Alert Banner
- **UX-9:** Couleurs sémantiques système:
  - Vert (#2ecc71): Bot actif, tout OK
  - Orange (#f39c12): Attention (API lente)
  - Rouge (#e74c3c): SAFE MODE
  - Gris (#95a5a6): Pause volontaire
- **UX-10:** Notifications intelligentes: Critiques + trades symboliques uniquement (premier LIVE, premier nocturne)
- **UX-11:** Dashboard "Silence Rassurant": Pas de métriques anxiogènes, refresh auto sans bruit visuel
- **UX-12:** Philosophie UX: "Set & forget conscient" - Sécurité > Profit, Transparence totale, Utilisateur garde contrôle

### FR Coverage Map

**Epic 1: Project Initialization & Configuration**
- FR1: Installation via git clone + venv + pip
- FR2: Initialisation config via `bot init`
- FR3: Édition manuelle fichier YAML
- FR4: Définition limites trading
- FR5: Injection secrets API via env vars
- FR6: Validation configuration au démarrage
- FR7: Override paramètres CLI

**Epic 2: Safety & Control Foundation**
- FR28: Démarrage service via `bot start`
- FR29: Arrêt immédiat via `bot emergency-stop`
- FR30: Pause trading via `bot pause`
- FR31: Reprise trading via `bot resume`
- FR32: SAFE MODE auto après N crashes
- FR33: SAFE MODE désactive trading, maintient monitoring
- FR34: Sortie manuelle SAFE MODE via `bot resume --confirm-safe`
- FR35: Pause auto si health check échoue
- FR36: Principe "Pause > Action"
- FR50: Daemon local long-running
- FR51: Auto-restart après crash (max 3 tentatives)
- FR52: Persistence PID fichier local
- FR53: Heartbeat 10s en base de données
- FR54: Communication CLI↔Backend via API HTTP local
- FR55: Refus connexions non-localhost (bind 127.0.0.1)
- FR56: Authentification requêtes CLI via token

**Epic 3: Dry-Run Mode & Validation**
- FR14: Mode dry-run (simulation complète)
- FR15: Logging trades dry-run identique LIVE
- FR16: Désactivation explicite dry-run pour LIVE

**Epic 4: Monitoring & Observability**
- FR17: Dashboard web status global
- FR18: Consultation 5-10 derniers trades via dashboard
- FR19: P&L agrégé (aujourd'hui, 7j, 30j)
- FR20: Alertes actives et incidents via dashboard
- FR21: Configuration read-only via dashboard
- FR22: Dashboard localhost uniquement
- FR23: Logs JSON structurés temps réel
- FR24: Analyse logs avec outils standard (grep, jq, tail)
- FR25: Health check endpoint `/health`
- FR26: Statut complet via `bot status`
- FR27: Statut JSON pour scripting via `bot status --json`

**Epic 5: Trading Automation Engine (Route #1)**
- FR8: Détection auto opportunités Route #1 (xDai/USDT)
- FR9: Exécution auto trades avec limites
- FR10: Application stricte limites configurées
- FR11: Refus auto exécution violant limites
- FR12: Snapshots balances avant/après trades
- FR13: Détection pertes inexpliquées + pause auto

**Epic 6: Audit Trail & Compliance**
- FR37: Persistence immutable trades SQLite
- FR38: Persistence état, snapshots, checkpoints, incidents
- FR39: Consultation directe SQLite forensics
- FR40: Logging JSON structuré événements significatifs
- FR41: Séparation logs par type (bot.log, trades.log, errors.log)
- FR42: Rotation logs 100MB max
- FR43: Rétention logs ≥90j (compliance fiscale)
- FR44: Export CSV fiscal (Post-MVP)
- FR45: Traçabilité complète chaque euro

**Epic 7: Notifications & Alerts**
- FR46: Notification Telegram crash service
- FR47: Notification Telegram SAFE MODE activé
- FR48: Notification Telegram incident critique
- FR49: Limitation notifications critiques uniquement

**NFRs Coverage:**
- Epic 1: NFR-SEC-1, NFR-SEC-4, NFR-COMP-1
- Epic 2: NFR-SEC-2, NFR-REL-1, NFR-REL-2, NFR-COMP-3
- Epic 4: NFR-PERF-2, NFR-MAINT-2, NFR-MAINT-3
- Epic 5: NFR-PERF-1, NFR-PERF-4, NFR-INT-1, NFR-INT-2, NFR-INT-3
- Epic 6: NFR-PERF-3, NFR-SEC-3, NFR-REL-3, NFR-MAINT-1, NFR-COMP-2
- Epic 7: NFR-INT-4

**Architecture & UX Coverage:**
- Epic 1: ARCH-1 to ARCH-3, ARCH-10, ARCH-13, ARCH-18 to ARCH-20
- Epic 2: ARCH-9, ARCH-16, ARCH-17
- Epic 4: ARCH-4, ARCH-11, ARCH-14, ARCH-15, UX-1 to UX-12
- Epic 5: ARCH-8, ARCH-12
- Epic 6: ARCH-5 to ARCH-7

## Epic List

### Epic 1: Project Initialization & Configuration
**User Outcome:** L'utilisateur (User #0) peut installer bot_Abritage, configurer tous les paramètres nécessaires (limites trading, secrets API), et valider que le système est prêt à fonctionner avant de commencer le trading.

**FRs covered:** FR1, FR2, FR3, FR4, FR5, FR6, FR7 (7 FRs)

**Architecture Requirements:** ARCH-1 (Go language), ARCH-2 (project structure), ARCH-3 (CLI Framework Cobra+Viper), ARCH-10 (Secrets Management), ARCH-13 (CI/CD), ARCH-18 (Testing), ARCH-19 (Code Organization), ARCH-20 (Initialization Commands)

**NFRs:** NFR-SEC-1 (API keys env vars), NFR-SEC-4 (Bind localhost), NFR-COMP-1 (RGPD local-only)

**Implementation Note:** Inclut le "Starter Template" complet avec setup environnement Go, structure directories, dependencies core, et validation golangci-lint.

---

### Epic 2: Safety & Control Foundation
**User Outcome:** L'utilisateur peut démarrer, arrêter, mettre en pause et reprendre le bot avec des mécanismes de sécurité robustes (SAFE MODE auto, heartbeat, auto-restart) garantissant un contrôle total du système.

**FRs covered:** FR28, FR29, FR30, FR31, FR32, FR33, FR34, FR35, FR36, FR50, FR51, FR52, FR53, FR54, FR55, FR56 (16 FRs)

**Architecture Requirements:** ARCH-9 (Token Auth), ARCH-16 (Daemon systemd), ARCH-17 (Concurrency)

**NFRs:** NFR-SEC-2 (Token auth), NFR-REL-1 (Uptime 99%), NFR-REL-2 (Auto-restart), NFR-COMP-3 (Disclaimers MiCA)

**Database:** Crée tables `system_state` et `heartbeats` (PostgreSQL) via migrations/002_*.up.sql

**Implementation Note:** Fondation de contrôle et sécurité. Daemon long-running avec communication CLI↔Backend sécurisée. SAFE MODE comme filet de sécurité automatique. Inclut création des tables de runtime state.

---

### Epic 3: Dry-Run Mode & Validation
**User Outcome:** L'utilisateur peut tester le bot en mode simulation (dry-run) sans risquer de capital réel, observer toutes les décisions que le bot prendrait, et valider le comportement avant de passer en mode LIVE.

**FRs covered:** FR14, FR15, FR16 (3 FRs)

**Dependencies:** Epic 1 (Configuration) + Epic 2 (Control), mais autonome pour simulation

**Implementation Note:** Mode obligatoire avant LIVE. Logging identique au LIVE pour valider comportement. Désactivation explicite requise pour passer en production.

---

### Epic 4: Monitoring & Observability
**User Outcome:** L'utilisateur peut observer en temps réel ce que le bot fait via un dashboard web localhost, consulter les derniers trades, visualiser le P&L, voir les alertes actives, et analyser les logs structurés JSON pour audit et debugging.

**FRs covered:** FR17, FR18, FR19, FR20, FR21, FR22, FR23, FR24, FR25, FR26, FR27 (11 FRs)

**Architecture Requirements:** ARCH-4 (API Chi), ARCH-11 (Error Handling), ARCH-14 (Monitoring Strategy), ARCH-15 (zerolog)

**UX Requirements:** UX-1 to UX-12 (Dashboard HTML/CSS + PicoCSS, JavaScript vanilla, composants UI, couleurs sémantiques, philosophie "Set & forget conscient")

**NFRs:** NFR-PERF-2 (Dashboard <2s), NFR-MAINT-2 (Documentation), NFR-MAINT-3 (Stack traces)

**Dependencies:** Epic 1 (Configuration) + Epic 2 (Control Backend)

**Implementation Note:** Dashboard "at-a-glance" avec philosophy "Silence Rassurant". Progressive disclosure pour drill-down logs. Desktop-first, mobile optionnel.

**⚠️ Note Importante:** Le dashboard est fonctionnel standalone (affichage vide acceptable), mais l'affichage complet des données nécessite Epic 2 (system_state), Epic 5 (trades exécutés), et Epic 6 (database tables). Les stories Epic 4 doivent gérer gracefully le cas "no trades yet" et "empty database".

---

### Epic 5: Trading Automation Engine (Route #1)
**User Outcome:** L'utilisateur peut exécuter automatiquement des trades d'arbitrage xDai/USDT entre AscendEX et Mt Pelerin (Route #1) avec détection opportunités, application stricte des limites, snapshots balances, et détection pertes inexpliquées.

**FRs covered:** FR8, FR9, FR10, FR11, FR12, FR13 (6 FRs)

**Architecture Requirements:** ARCH-8 (Redis cache+locks), ARCH-12 (Channels Go communication), ARCH-17 (Concurrency)

**NFRs:** NFR-PERF-1 (Latence ≤5s), NFR-PERF-4 (API timeout), NFR-INT-1 (Rate limits), NFR-INT-2 (Safe mode échecs), NFR-INT-3 (Validation schemas)

**Database:** Crée table `trades` (SQLite) via migrations/005_trades.up.sql - Immutable audit log

**Implementation Note:** Cœur du trading automation. Détection opportunités temps réel, exécution avec sécurité multi-couches, principe "Le bot ne devine jamais". Inclut création table trades immutable.

---

### Epic 6: Audit Trail & Compliance
**User Outcome:** L'utilisateur peut tracer tous les trades de manière immutable, consulter l'historique complet pour forensics, maintenir des logs structurés avec rétention ≥90j pour compliance fiscale, et exporter au format CSV si nécessaire.

**FRs covered:** FR37, FR38, FR39, FR40, FR41, FR42, FR43, FR44 (Post-MVP), FR45 (9 FRs)

**Architecture Requirements:** ARCH-5 (Databases SQLite+PostgreSQL+Redis), ARCH-6 (sqlc), ARCH-7 (golang-migrate), ARCH-15 (zerolog)

**NFRs:** NFR-PERF-3 (Logging non-bloquant), NFR-SEC-3 (Masquage secrets), NFR-REL-3 (Zéro perte données), NFR-MAINT-1 (Complexité code), NFR-COMP-2 (Rétention logs, CSV fiscal)

**Database:** Crée table `incidents` (PostgreSQL) via migrations/006_incidents.up.sql - Audit additionnel

**Dependencies:** Requiert Epic 2 (system_state, heartbeats) et Epic 5 (trades) déjà implémentés

**Implementation Note:** Système d'audit immutable complété. Tables trades/system_state/heartbeats créées par Epics précédents. Epic 6 ajoute incidents et forensics. Logs JSON séparés. Traçabilité totale "balance avant → trade → balance après".

---

### Epic 7: Notifications & Alerts
**User Outcome:** L'utilisateur reçoit des alertes critiques via Telegram (crash service, SAFE MODE, incidents) avec limitation anti-spam garantissant que chaque notification est légitime et actionnée consciemment.

**FRs covered:** FR46, FR47, FR48, FR49 (4 FRs)

**NFRs:** NFR-INT-4 (Fiabilité Telegram 0% échec silencieux)

**Dependencies:** Epic 2 (Control) + Epic 5 (Trading), mais autonome pour notifications

**Implementation Note:** Notifications intelligentes: critiques + trades symboliques uniquement (premier LIVE, premier nocturne). Philosophy "Silence = Success".

---

## Epic 1: Project Initialization & Configuration

**Epic Goal:** L'utilisateur (User #0) peut installer bot_Abritage, configurer tous les paramètres nécessaires (limites trading, secrets API), et valider que le système est prêt à fonctionner avant de commencer le trading.

---

### Story 1.1: Project Structure & Go Module Initialization

As a **Developer (User #0)**,
I want to initialize the complete Go project structure with all necessary directories and dependencies,
So that I have a solid foundation following Go best practices to build bot_Abritage.

**Acceptance Criteria:**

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

**References:** FR1, ARCH-1, ARCH-2, ARCH-20

---

### Story 1.2: CLI Framework Setup (Cobra + Viper)

As a **User #0**,
I want a functional CLI interface with basic commands,
So that I can interact with bot_Abritage via terminal commands.

**Acceptance Criteria:**

**Given** the project structure from Story 1.1 exists
**When** I run `botctl --version`
**Then** the CLI displays the version number and build information

**Given** the CLI framework is set up
**When** I run `botctl --help`
**Then** I see a list of all available commands with descriptions

**Given** I want to initialize configuration
**When** I run `botctl init`
**Then** a configuration wizard starts and prompts for required parameters

**And** Cobra command structure is in place for future commands (`start`, `stop`, `status`, `pause`, `resume`)
**And** Viper is integrated for configuration management (YAML + env vars)
**And** All commands have `--help` flags that display usage information

**References:** FR2, ARCH-3

---

### Story 1.3: Configuration File Generation & Validation

As a **User #0**,
I want to generate and validate a configuration file,
So that I can define trading limits and bot behavior.

**Acceptance Criteria:**

**Given** I run `botctl init`
**When** the configuration wizard completes
**Then** a YAML file is created at `~/.bot-abritage/config.yaml`

**Given** the config file exists
**When** I open `~/.bot-abritage/config.yaml`
**Then** I see all required fields with default values:
- `max_trades_per_day` (default: 10)
- `max_amount_per_trade_usd` (default: 250)
- `max_total_exposure_usd` (default: 1000)
- `mode` (default: "dry-run")
- `api_timeout_seconds` (default: 5)

**Given** I manually edit the config file with invalid values (e.g., negative numbers)
**When** I start the bot with `botctl start`
**Then** the bot refuses to start and displays clear validation error messages

**Given** I edit the config with valid values
**When** I start the bot
**Then** the bot starts successfully using the configured values

**And** Config validation checks include: positive numbers for limits, valid mode enum (dry-run/paper/live), timeout within range (1-30s)

**References:** FR2, FR3, FR4, FR6

---

### Story 1.4: Secrets Management (Environment Variables)

As a **User #0**,
I want to securely manage API keys via environment variables,
So that my secrets are never stored in config files or databases.

**Acceptance Criteria:**

**Given** I have AscendEX and Mt Pelerin API credentials
**When** I create a `.env` file with:
```
ASCENDEX_API_KEY=my_key
ASCENDEX_API_SECRET=my_secret
MTPELERIN_API_KEY=my_key
MTPELERIN_API_SECRET=my_secret
TELEGRAM_BOT_TOKEN=my_token
BOT_AUTH_TOKEN=generated_token
```
**Then** the bot loads these secrets at startup using `godotenv`

**Given** API keys are missing from environment
**When** I try to start the bot
**Then** the bot fails fast with error: "Missing required API credentials: ASCENDEX_API_KEY"

**Given** the bot is running
**When** I check logs and database
**Then** API keys are NEVER visible in plain text (masked as `***`)

**Given** I send SIGHUP signal to the bot process
**When** the signal is received
**Then** the bot reloads configuration and secrets without restarting

**And** `.env.example` template is provided in the repository
**And** `.gitignore` includes `.env` to prevent accidental commits

**References:** FR5, FR6, NFR-SEC-1, ARCH-10

---

### Story 1.5: CLI Configuration Overrides

As a **User #0**,
I want to override configuration parameters via CLI arguments,
So that I can test different settings without editing the config file.

**Acceptance Criteria:**

**Given** my config file has `max_trades_per_day: 10`
**When** I run `botctl start --max-trades 5`
**Then** the bot runs with `max_trades_per_day` set to 5 (overriding the config file)

**Given** I want to force dry-run mode
**When** I run `botctl start --dry-run`
**Then** the bot starts in dry-run mode regardless of config file setting

**Given** I use multiple overrides
**When** I run `botctl start --max-trades 20 --max-amount 500`
**Then** both parameters are overridden correctly

**And** CLI arguments have higher priority than config file values
**And** Override values are validated with the same rules as config file values
**And** The bot logs which parameters were overridden at startup
**And** Available override flags include: `--max-trades`, `--max-amount`, `--max-exposure`, `--dry-run`, `--api-timeout`

**References:** FR7

---

### Story 1.6: Pre-flight Checks & Connectivity Validation

As a **User #0**,
I want comprehensive startup validation checks,
So that I know immediately if something is misconfigured before trading starts.

**Acceptance Criteria:**

**Given** I start the bot with valid configuration
**When** the startup sequence runs
**Then** the following pre-flight checks are executed in order:
1. Configuration file validation (structure, types, ranges)
2. Environment variables validation (all required secrets present)
3. API connectivity test (ping AscendEX and Mt Pelerin APIs)
4. API authentication test (verify credentials are valid)
5. Balance checks (verify sufficient funds on exchanges)

**Given** configuration is invalid
**When** pre-flight checks run
**Then** the bot exits with error code 1 and clear error message

**Given** API connectivity fails
**When** pre-flight checks run
**Then** the bot displays: "Cannot connect to AscendEX API (timeout 5s)" and exits

**Given** API credentials are invalid
**When** authentication test runs
**Then** the bot displays: "Authentication failed for AscendEX: invalid API key" and exits

**Given** exchange balances are insufficient
**When** balance check runs
**Then** the bot warns: "Warning: Low balance on Mt Pelerin (50 USDT available, 200 USDT recommended)" but continues

**Given** all pre-flight checks pass
**When** startup completes
**Then** the bot logs: "✓ All pre-flight checks passed" and transitions to RUNNING state

**References:** FR6, NFR-INT-1, NFR-INT-2

---

### Story 1.7: CI/CD Pipeline Setup (GitHub Actions)

As a **Developer (User #0)**,
I want automated testing and build validation on every commit,
So that code quality is maintained and bugs are caught early.

**Acceptance Criteria:**

**Given** the repository has a `.github/workflows/ci.yml` file
**When** I push code to the main branch
**Then** GitHub Actions automatically runs the CI pipeline

**Given** the CI pipeline runs
**When** it executes
**Then** the following steps complete successfully:
1. Go 1.23+ setup
2. Dependency installation (`go mod download`)
3. Unit tests with race detection (`go test -v -race ./...`)
4. Code linting (`golangci-lint run`)
5. Build validation (`go build ./cmd/bot` and `go build ./cmd/botctl`)

**Given** tests fail
**When** the pipeline runs
**Then** the build is marked as failed and I receive a notification

**Given** linting finds issues
**When** `golangci-lint` runs
**Then** the pipeline fails and displays the linting errors

**Given** all checks pass
**When** the pipeline completes
**Then** the build is marked as successful with a green checkmark

**And** Test coverage report is generated and uploaded (optional: Codecov integration)
**And** Build artifacts (bot and botctl binaries) are saved for download

**References:** ARCH-13, ARCH-18, NFR-MAINT-1


---

## Epic 2: Safety & Control Foundation

**Epic Goal:** L'utilisateur peut démarrer, arrêter, mettre en pause et reprendre le bot avec des mécanismes de sécurité robustes (SAFE MODE auto, heartbeat, auto-restart) garantissant un contrôle total du système.

---

### Story 2.1: Daemon Service Architecture & Process Management

As a **User #0**,
I want the bot to run as a long-running daemon service,
So that it can operate continuously without manual intervention.

**Acceptance Criteria:**

**Given** the bot daemon is implemented
**When** I run `botctl start`
**Then** a daemon process starts in the background
**And** the daemon PID is written to `~/.bot-abritage/bot.pid`
**And** the daemon continues running even after I close the terminal

**Given** the daemon is running
**When** I check the process
**Then** I see the bot process with the correct PID

**Given** I want to check if the daemon is running
**When** I run `botctl status`
**Then** the CLI reads the PID file and confirms the daemon status

**And** systemd integration is prepared (service file created)
**And** Daemon listens on localhost:8080 for CLI communication

**References:** FR50, FR52, ARCH-16

---

### Story 2.2: CLI Control Commands (Start/Stop/Pause/Resume)

As a **User #0**,
I want CLI commands to control the bot lifecycle,
So that I can start, stop, pause, and resume trading easily.

**Acceptance Criteria:**

**Given** the daemon is not running
**When** I run `botctl start`
**Then** the daemon starts and displays success message with PID

**Given** the daemon is running
**When** I run `botctl stop`
**Then** the daemon shuts down gracefully within 5 seconds
**And** all in-flight operations complete before shutdown
**And** the PID file is removed

**Given** the bot is trading
**When** I run `botctl pause`
**Then** trading stops immediately but monitoring continues
**And** the bot state changes to PAUSED

**Given** the bot is paused
**When** I run `botctl resume`
**Then** trading resumes and state changes to RUNNING

**And** All commands provide immediate feedback
**And** Commands communicate via HTTP API on localhost:8080

**References:** FR28, FR30, FR31

---

### Story 2.3: Emergency Stop with Confirmation

As a **User #0**,
I want an emergency stop command that immediately halts all trading,
So that I can react quickly to critical situations.

**Acceptance Criteria:**

**Given** the bot is running
**When** I run `botctl emergency-stop`
**Then** the CLI prompts for CONFIRM confirmation

**Given** I type CONFIRM
**When** I press Enter
**Then** the bot stops all trading immediately
**And** the bot enters SAFE MODE automatically

**Given** I type anything else
**When** I press Enter
**Then** the emergency stop is cancelled

**And** Emergency stop event is logged
**And** Telegram notification is sent

**References:** FR29, FR36

---

### Story 2.4: Heartbeat & Health Monitoring

As a **User #0**,
I want the bot to maintain a heartbeat indicating it's alive,
So that I can detect if the bot has crashed or frozen.

**Acceptance Criteria:**

**Given** the bot daemon is running
**When** the heartbeat system is active
**Then** a heartbeat timestamp is updated every 10 seconds

**Given** the bot is functioning normally
**When** I run `botctl status`
**Then** the CLI displays last heartbeat time

**Given** more than 60 seconds pass without heartbeat
**When** the timeout is detected
**Then** the system triggers SAFE MODE automatically

**Given** I query the /health HTTP endpoint
**When** the request is made
**Then** returns JSON with status and last heartbeat

**Given** the bot starts for the first time
**When** the heartbeat system initializes
**Then** database migrations create the following tables:
- `system_state` (current bot state: RUNNING/PAUSED/SAFE, mode, capital_status)
- `heartbeats` (timestamp, version, uptime, state)

**And** Heartbeat includes timestamp, version, uptime, state
**And** Database migrations use golang-migrate for version control
**And** Tables created: migrations/002_system_state.up.sql and 002_heartbeats.up.sql
**And** PostgreSQL used for system_state and heartbeats (runtime state data)

**References:** FR53, FR35, FR38, ARCH-5, ARCH-7

---

### Story 2.5: Auto-Restart After Crash

As a **User #0**,
I want the bot to automatically restart after a crash,
So that temporary failures don't require manual intervention.

**Acceptance Criteria:**

**Given** the bot crashes unexpectedly
**When** the watchdog detects the crash
**Then** the bot automatically restarts within 30 seconds

**Given** the bot crashes 3 times within 10 minutes
**When** the 3rd crash occurs
**Then** the bot enters SAFE MODE permanently
**And** requires manual intervention to restart

**Given** the bot runs successfully for 10 minutes
**When** the stable period passes
**Then** the crash counter resets to 0

**And** Crash details are logged with stack traces

**References:** FR51, FR32

---

### Story 2.6: SAFE MODE Implementation

As a **User #0**,
I want the bot to enter SAFE MODE automatically when critical issues occur,
So that my capital is protected.

**Acceptance Criteria:**

**Given** a critical condition occurs
**When** detected
**Then** bot automatically enters SAFE MODE

**Given** bot is in SAFE MODE
**When** I check the state
**Then** trading is disabled and monitoring continues

**Given** I try to resume from SAFE MODE
**When** I run `botctl resume`
**Then** command is rejected unless --confirm-safe flag is used

**And** SAFE MODE entry creates incident log

**References:** FR32, FR33, FR34, FR36

---

### Story 2.7: CLI-Backend Communication & Authentication

As a **User #0**,
I want secure communication between CLI and backend daemon,
So that only authorized commands can control the bot.

**Acceptance Criteria:**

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

**References:** FR54, FR55, FR56, NFR-SEC-2, NFR-SEC-4, ARCH-9


---

## Epic 3: Dry-Run Mode & Validation

**Epic Goal:** L'utilisateur peut tester le bot en mode simulation (dry-run) sans risquer de capital réel, observer toutes les décisions que le bot prendrait, et valider le comportement avant de passer en mode LIVE.

---

### Story 3.1: Dry-Run Mode Implementation

As a **User #0**,
I want to run the bot in dry-run simulation mode,
So that I can validate its behavior without executing real trades.

**Acceptance Criteria:**

**Given** I configure mode: "dry-run" in config.yaml
**When** I start the bot with `botctl start`
**Then** the bot operates in simulation mode without executing real trades

**Given** the bot detects an arbitrage opportunity in dry-run
**When** the decision is made
**Then** the bot logs what it WOULD do but does not execute
**And** the log includes: "DRY-RUN: Would execute trade..."

**Given** the bot is in dry-run mode
**When** I check the dashboard
**Then** a prominent banner displays: "DRY-RUN MODE - No real trades"

**And** All trading logic executes identically to LIVE mode
**And** Balances are simulated and tracked
**And** API calls to exchanges are read-only (no order placement)

**References:** FR14

---

### Story 3.2: Dry-Run Trade Logging & Validation

As a **User #0**,
I want dry-run trades logged identically to real trades,
So that I can validate the system will work correctly in LIVE mode.

**Acceptance Criteria:**

**Given** the bot executes a dry-run trade
**When** the trade is logged
**Then** the log format is identical to LIVE trades with flag: dry_run: true

**Given** I review dry-run trade logs
**When** I compare them to expected outcomes
**Then** all calculations match manual verification (spread, fees, net profit)

**Given** multiple dry-run trades have executed
**When** I analyze the logs
**Then** I can verify decision logic, timing, and opportunity detection

**And** Trade logs include: timestamp, pair, spread_detected, would_buy_amount, would_sell_amount, simulated_profit, dry_run: true

**References:** FR15

---

### Story 3.3: Transition from Dry-Run to LIVE Mode

As a **User #0**,
I want to explicitly disable dry-run mode to go LIVE,
So that I have conscious control over when real trading starts.

**Acceptance Criteria:**

**Given** the bot is running in dry-run mode
**When** I edit config.yaml and set mode: "live"
**Then** the change does NOT take effect until bot restart

**Given** I restart the bot with mode: "live"
**When** the bot starts
**Then** it displays a WARNING: "LIVE MODE - Real trades will be executed"
**And** requires 5-second countdown before proceeding

**Given** I want to force dry-run from CLI
**When** I run `botctl start --dry-run`
**Then** the bot starts in dry-run mode regardless of config file

**And** Mode transitions are logged with timestamp and user action
**And** Telegram notification sent when transitioning to LIVE mode

**References:** FR16

---

## Epic 4: Monitoring & Observability

**Epic Goal:** L'utilisateur peut observer en temps réel ce que le bot fait via un dashboard web localhost, consulter les derniers trades, visualiser le P&L, voir les alertes actives, et analyser les logs structurés JSON pour audit et debugging.

---

### Story 4.1: Dashboard API Endpoints (Chi Router)

As a **User #0**,
I want HTTP API endpoints to retrieve bot status and data,
So that the dashboard can display real-time information.

**Acceptance Criteria:**

**Given** the bot daemon is running
**When** I query GET /health
**Then** returns JSON: {"status": "healthy", "uptime_seconds": 3600, "last_heartbeat": "2026-02-06T10:30:00Z"}

**Given** I want bot status
**When** I query GET /status
**Then** returns JSON with: state (RUNNING/PAUSED/SAFE), mode (dry-run/live), trades_today, capital_status

**Given** I want recent trades
**When** I query GET /trades?limit=10
**Then** returns JSON array of last 10 trades with: trade_id, timestamp, pair, profit_net, status

**Given** I want P&L summary
**When** I query GET /pnl?period=today
**Then** returns JSON: {"today": 45.50, "7days": 310.20, "30days": 1250.00}

**Given** I want active alerts
**When** I query GET /alerts
**Then** returns JSON array of unresolved incidents

**Given** no trades have been executed yet (empty database)
**When** I query GET /trades?limit=10
**Then** returns JSON: {"trades": [], "total": 0} (not an error, empty array OK)

**Given** no trades today
**When** I query GET /pnl?period=today
**Then** returns JSON: {"today": 0.00, "7days": 0.00, "30days": 0.00} (zeros acceptable)

**And** All endpoints require X-Bot-Auth-Token header
**And** All endpoints bind to 127.0.0.1:8080 only
**And** Error responses follow standard format: {"error": "message", "code": "ERROR_CODE"}
**And** Empty state responses (zero trades) are valid and non-error conditions

**References:** FR17-FR21, FR25-FR27, ARCH-4, ARCH-11

---

### Story 4.2: Dashboard HTML/CSS Frontend (PicoCSS)

As a **User #0**,
I want a web dashboard accessible at localhost,
So that I can visually monitor the bot without CLI commands.

**Acceptance Criteria:**

**Given** the bot is running
**When** I navigate to http://127.0.0.1:8080
**Then** the dashboard loads in <2 seconds

**Given** the dashboard loads
**When** I view the page
**Then** I see:
- Status badge (green/orange/red/grey) with bot state
- Last 5 trades in a table
- P&L summary (today/7days/30days)
- Active alerts banner (if any)
- Pause/Resume buttons

**Given** the dashboard is open
**When** 10 seconds pass
**Then** the dashboard auto-refreshes data via JavaScript fetch

**Given** I click the PAUSE button
**When** the request is sent
**Then** the bot pauses and dashboard updates immediately

**Given** no trades have been executed yet (empty state)
**When** I view the dashboard
**Then** I see:
- Status badge showing current bot state (normal display)
- Trade table displays "No trades yet - bot ready to execute when opportunities detected"
- P&L shows: $0.00 (all periods) with message "Start trading to see profit/loss"
- No error messages or broken UI elements

**And** Dashboard uses PicoCSS for styling
**And** CSS variables define semantic colors (green/orange/red/grey)
**And** Dashboard is desktop-first, mobile optional
**And** Accessible via keyboard navigation
**And** Empty states are handled gracefully with user-friendly messages

**References:** FR17-FR22, UX-1 to UX-12, NFR-PERF-2

---

### Story 4.3: Structured JSON Logging (zerolog)

As a **User #0**,
I want all bot events logged in structured JSON format,
So that I can analyze logs with standard tools.

**Acceptance Criteria:**

**Given** the bot is running
**When** events occur
**Then** logs are written to ~/.bot-abritage/logs/ in JSON format

**Given** I check the logs directory
**When** I list files
**Then** I see separate log files:
- bot.log (general events)
- trades.log (trade execution, never rotated)
- errors.log (errors and warnings only)

**Given** I want to find all trades today
**When** I run: cat trades.log | jq '.timestamp | select(startswith("2026-02-06"))'
**Then** I get all trades from today

**Given** I want to monitor logs in real-time
**When** I run: tail -f bot.log | jq .
**Then** I see formatted JSON logs as they're written

**And** Log entries include: timestamp, level, event_type, message, contextual_data
**And** Sensitive data (API keys) are masked in logs
**And** Logs are written asynchronously (non-blocking)

**References:** FR23, FR24, FR40, FR41, ARCH-15, NFR-PERF-3

---

### Story 4.4: Log Rotation & Retention

As a **User #0**,
I want automatic log rotation to prevent disk space issues,
So that logs don't grow unbounded.

**Acceptance Criteria:**

**Given** bot.log reaches 100MB size
**When** the size threshold is exceeded
**Then** the log file is rotated to bot.log.1
**And** a new bot.log is created

**Given** multiple rotations occur
**When** 5 rotated files exist (bot.log.1 through bot.log.5)
**Then** the oldest file (bot.log.5) is deleted

**Given** trades.log contains trade records
**When** checking file size
**Then** trades.log is NEVER rotated (immutable audit trail)

**Given** 90 days have passed
**When** I check log retention
**Then** all logs from the last 90 days are still present

**And** Log rotation does not interrupt logging
**And** errors.log also rotates at 100MB

**References:** FR42, FR43, NFR-COMP-2

---

### Story 4.5: CLI Status Command & JSON Output

As a **User #0**,
I want to check bot status via CLI,
So that I can quickly verify the system state.

**Acceptance Criteria:**

**Given** the bot is running
**When** I run `botctl status`
**Then** the CLI displays human-readable status:
```
Bot Status: RUNNING
Mode: dry-run
Uptime: 2h 35m
Trades Today: 8
Last Heartbeat: 3 seconds ago
```

**Given** I want machine-readable output
**When** I run `botctl status --json`
**Then** the CLI outputs JSON format suitable for scripting

**Given** the bot is in SAFE MODE
**When** I run `botctl status`
**Then** the status prominently displays: "⚠️ SAFE MODE ACTIVE - Trading disabled"

**And** Status command queries the daemon via /status API endpoint
**And** Displays error if daemon is not running

**References:** FR26, FR27

---

### Story 4.6: Configuration View in Dashboard

As a **User #0**,
I want to view the active configuration via dashboard,
So that I can verify settings without opening config files.

**Acceptance Criteria:**

**Given** the dashboard is open
**When** I navigate to the Config tab
**Then** I see all active configuration parameters in read-only format

**Given** I view the config
**When** displayed
**Then** sensitive values (API keys) are masked as "***"

**Given** configuration was overridden via CLI
**When** I view the config
**Then** overridden values are marked: "max_trades: 5 (overridden from 10)"

**And** Config is read-only in dashboard (no editing)
**And** Displays both config file values and CLI overrides

**References:** FR21

---

## Epic 5: Trading Automation Engine (Route #1)

**Epic Goal:** L'utilisateur peut exécuter automatiquement des trades d'arbitrage xDai/USDT entre AscendEX et Mt Pelerin (Route #1) avec détection opportunités, application stricte des limites, snapshots balances, et détection pertes inexpliquées.

---

### Story 5.1: Price Monitoring & Opportunity Detection

As a **User #0**,
I want the bot to continuously monitor prices and detect arbitrage opportunities,
So that profitable trades are identified automatically.

**Acceptance Criteria:**

**Given** the bot is running in monitoring mode
**When** the price monitor polls exchanges
**Then** AscendEX and Mt Pelerin prices are fetched every 5-10 seconds

**Given** prices are fetched
**When** the spread calculation runs
**Then** spread is calculated as: (Mt Pelerin sell price - AscendEX buy price) / AscendEX buy price

**Given** the spread exceeds the profitability threshold (1.5%)
**When** opportunity is detected
**Then** the bot logs: "Opportunity detected: xDai/USDT spread 1.8%"
**And** publishes opportunity event to internal event bus

**Given** API timeout occurs
**When** fetching prices takes >5 seconds
**Then** the API call is aborted and logged as WARNING

**And** Prices are cached in Redis with 10s TTL
**And** Rate limits are respected (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)

**References:** FR8, NFR-PERF-1, NFR-PERF-4, NFR-INT-1, ARCH-8

---

### Story 5.2: Trade Decision Engine with Limits

As a **User #0**,
I want the bot to validate opportunities against configured limits,
So that trades are only executed when safe and within constraints.

**Acceptance Criteria:**

**Given** an opportunity is detected
**When** the decision engine evaluates it
**Then** the following checks are performed:
1. Daily trade limit not exceeded (max_trades_per_day)
2. Trade amount within limit (max_amount_per_trade_usd)
3. Total exposure within limit (max_total_exposure_usd)
4. Spread still valid (re-fetch prices)

**Given** daily trade limit is reached
**When** a new opportunity is detected
**Then** the trade is rejected and logged: "Trade rejected: daily limit reached (10/10)"

**Given** trade amount would exceed limits
**When** evaluation occurs
**Then** the trade is rejected: "Trade rejected: amount $300 exceeds limit $250"

**Given** all limits are satisfied
**When** final decision is made
**Then** the trade is approved for execution

**And** Decision rationale is logged for every opportunity
**And** Circuit breakers are checked before approval

**References:** FR9, FR10, FR11

---

### Story 5.3: Trade Execution with Balance Snapshots

As a **User #0**,
I want trades executed automatically with balance verification,
So that I can track capital flow accurately.

**Acceptance Criteria:**

**Given** a trade is approved
**When** execution begins
**Then** balances are snapshot BEFORE execution:
- AscendEX: xDai balance, USDT balance
- Mt Pelerin: xDai balance, USDT balance

**Given** balances are captured
**When** trade executes
**Then** the following sequence occurs:
1. Buy xDai on AscendEX with USDT
2. Wait for order confirmation
3. Withdraw xDai from AscendEX to Mt Pelerin
4. Wait for blockchain confirmation (6-12 blocks)
5. Sell xDai on Mt Pelerin for USDT

**Given** trade completes
**When** execution ends
**Then** balances are snapshot AFTER execution

**Given** snapshots are captured
**When** reconciliation runs
**Then** balance changes match expected trade amounts (within 0.1% tolerance)

**Given** the first trade is about to be executed
**When** the trade persistence system initializes
**Then** database migration creates the `trades` table:
- trade_id (UUID, primary key)
- timestamp (ISO 8601)
- pair (e.g., "xDai/USDT")
- amount_usd (decimal)
- profit_net (decimal)
- status (COMPLETED/FAILED/PARTIAL)
- dry_run (boolean)
- snapshots_json (JSONB: before/after balances)

**And** Each step is logged with timestamp and status
**And** State machine tracks: DETECTED → VALIDATED → BUYING → BOUGHT → TRANSFERRING → SELLING → SOLD
**And** Database migration: migrations/005_trades.up.sql
**And** SQLite used for trades table (immutable audit log)
**And** Trade records are INSERT-only (no UPDATE/DELETE operations)

**References:** FR12, FR37, ARCH-5, ARCH-6, ARCH-7, ARCH-12, ARCH-17

---

### Story 5.4: Loss Detection & Auto-Pause

As a **User #0**,
I want the bot to detect unexplained losses and pause automatically,
So that issues are caught before significant capital loss.

**Acceptance Criteria:**

**Given** a trade completes
**When** reconciliation compares before/after balances
**Then** expected vs actual profit is calculated

**Given** actual profit differs from expected by >0.1%
**When** the discrepancy is detected
**Then** the bot immediately pauses trading
**And** logs: "Loss detected: expected $5.20, actual $3.80 (-$1.40)"
**And** creates incident report with balance snapshots

**Given** a loss is detected
**When** the pause occurs
**Then** Telegram notification is sent: "Trading paused - unexplained loss detected"

**Given** I investigate the loss
**When** I determine the cause (e.g., slippage, fee miscalculation)
**Then** I can manually resume after fixing the issue

**And** Balance discrepancies are flagged for forensic review

**References:** FR13, FR36

---

### Story 5.5: Trading Modes (Dry-Run, Paper, LIVE)

As a **User #0**,
I want the bot to support multiple trading modes,
So that I can test thoroughly before risking capital.

**Acceptance Criteria:**

**Given** mode is "dry-run"
**When** opportunity is detected
**Then** trade logic executes but no API calls to place orders

**Given** mode is "paper"
**When** opportunity is detected
**Then** orders are simulated with realistic delays and slippage

**Given** mode is "live"
**When** opportunity is detected
**Then** real orders are placed on exchanges

**Given** transitioning between modes
**When** mode changes
**Then** prominent logging and notification occur

**And** Mode is displayed in dashboard and CLI status

**References:** FR14, FR15, FR16

---

### Story 5.6: API Schema Validation & Error Handling

As a **User #0**,
I want API responses validated for correctness,
So that corrupted data doesn't cause incorrect trades.

**Acceptance Criteria:**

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

**References:** NFR-INT-2, NFR-INT-3

---

## Epic 6: Audit Trail & Compliance

**Epic Goal:** L'utilisateur peut tracer tous les trades de manière immutable, consulter l'historique complet pour forensics, maintenir des logs structurés avec rétention ≥90j pour compliance fiscale, et exporter au format CSV si nécessaire.

---

### Story 6.1: Database Schema & Migrations - Audit Tables (sqlc + golang-migrate)

As a **Developer (User #0)**,
I want additional audit-specific database tables for comprehensive compliance,
So that incident tracking and forensic analysis are complete.

**Acceptance Criteria:**

**Given** the project uses sqlc and golang-migrate
**When** I create a migration file
**Then** migrations are versioned: 006_incidents.up.sql and 006_incidents.down.sql

**⚠️ Note:** Les tables `trades` (Epic 5), `system_state` (Epic 2), et `heartbeats` (Epic 2) sont créées par leurs epics respectifs. Epic 6 ajoute uniquement les tables d'audit additionnelles.

**Given** Epic 6 migrations run
**When** the bot starts
**Then** the following audit table is created:
- incidents (critical events: crash, safe_mode, unexplained_loss, api_failures)

**Given** incidents table is created
**When** I inspect the schema
**Then** it includes:
- incident_id (UUID PK)
- timestamp (ISO 8601)
- type (CRASH/SAFE_MODE/LOSS/API_FAILURE)
- severity (CRITICAL/WARNING/INFO)
- message (text description)
- context_json (JSONB: additional data)
- resolved (boolean)

**Given** I write SQL queries in queries/ directory
**When** I run sqlc generate
**Then** type-safe Go code is generated in internal/storage

**And** PostgreSQL is used for incidents table (operational data)
**And** incidents table supports forensics and post-mortem analysis
**And** Migration dependencies: requires Epic 2 (system_state, heartbeats) and Epic 5 (trades) migrations to exist

**References:** FR38, FR40, ARCH-5, ARCH-6, ARCH-7

---

### Story 6.2: Immutable Trade Persistence

As a **User #0**,
I want all trades persisted immutably,
So that audit trail is tamper-proof.

**Acceptance Criteria:**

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

**References:** FR37, FR39, NFR-REL-3

---

### Story 6.3: System State & Checkpoint Persistence

As a **User #0**,
I want current system state persisted,
So that the bot can recover correctly after restart.

**Acceptance Criteria:**

**Given** the bot is running
**When** state changes occur
**Then** system_state table is updated with: state (RUNNING/PAUSED/SAFE), mode (dry-run/live), trades_today, last_state_change

**Given** the bot crashes
**When** it restarts
**Then** state is loaded from database
**And** if state was RUNNING, bot resumes in PAUSED mode for safety

**Given** checkpoints are created
**When** critical operations complete
**Then** checkpoint records include: checkpoint_id, timestamp, state_snapshot_json

**References:** FR38

---

### Story 6.4: Incident Logging & Forensics

As a **User #0**,
I want critical incidents logged persistently,
So that I can investigate issues after they occur.

**Acceptance Criteria:**

**Given** a critical event occurs (crash, SAFE MODE, loss detected)
**When** the incident is recorded
**Then** incidents table is populated with: incident_id, timestamp, type, severity, description, system_state_snapshot_json

**Given** I want to review incidents
**When** I query incidents table
**Then** I see all historical incidents with full context

**Given** I run `botctl status --incidents`
**When** the command executes
**Then** CLI displays recent incidents in human-readable format

**References:** FR38, FR40

---

### Story 6.5: CSV Export for Fiscal Compliance (Post-MVP)

As a **User #0**,
I want to export trade history as CSV,
So that I can provide records to my accountant for tax filing.

**Acceptance Criteria:**

**Given** I run `botctl export-csv --output trades_2026.csv`
**When** the export runs
**Then** a CSV file is created with columns: Date, Pair, Amount, Price, Fees, Exchange_Buy, Exchange_Sell, Profit_Net

**Given** the CSV is created
**When** I open it in Excel
**Then** all trades are listed with proper formatting

**And** ISO 8601 timestamps are used
**And** Decimal precision preserved (2 decimals for USD)

**References:** FR44, NFR-COMP-2

---

### Story 6.6: Complete Audit Trail with Reconciliation

As a **User #0**,
I want every trade traceable from balance before to balance after,
So that I can prove accounting correctness.

**Acceptance Criteria:**

**Given** a trade executes
**When** I review the audit trail
**Then** I can trace: balance_before → trade_executed → balance_after → reconciliation_result

**Given** I select any trade
**When** I query the full details
**Then** balance snapshots show exact amounts on each exchange before and after

**Given** reconciliation runs
**When** comparing expected vs actual
**Then** discrepancies >0.1% are flagged and investigated

**References:** FR45

---

## Epic 7: Notifications & Alerts

**Epic Goal:** L'utilisateur reçoit des alertes critiques via Telegram (crash service, SAFE MODE, incidents) avec limitation anti-spam garantissant que chaque notification est légitime et actionnée consciemment.

---

### Story 7.1: Telegram Bot Integration

As a **User #0**,
I want Telegram notifications for critical events,
So that I'm alerted even when not at my computer.

**Acceptance Criteria:**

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

**References:** FR46, NFR-INT-4

---

### Story 7.2: Critical Event Notifications

As a **User #0**,
I want to receive Telegram notifications for critical events only,
So that I'm alerted without being spammed.

**Acceptance Criteria:**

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

**References:** FR46, FR47, FR48

---

### Story 7.3: Symbolic Trade Notifications

As a **User #0**,
I want notifications for milestone trades,
So that I'm aware of important moments without constant updates.

**Acceptance Criteria:**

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

**References:** FR49, UX-10

---

### Story 7.4: Notification Anti-Spam & Rate Limiting

As a **User #0**,
I want notification rate limiting to prevent spam,
So that critical alerts remain meaningful.

**Acceptance Criteria:**

**Given** multiple incidents occur rapidly
**When** notifications would exceed rate limit
**Then** messages are queued and sent at controlled rate (max 5/minute)

**Given** the same incident repeats
**When** duplicate detection runs
**Then** subsequent identical notifications are suppressed for 10 minutes

**Given** I receive a notification
**When** I read it
**Then** the message contains: timestamp, severity, summary, and optional action

**And** Notification history is logged for audit

**References:** FR49

---

**FIN DES EPICS 3-7**
