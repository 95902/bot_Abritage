---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-03-success', 'step-04-journeys', 'step-05-domain', 'step-06-innovation', 'step-07-project-type', 'step-08-scoping', 'step-09-functional', 'step-10-nonfunctional', 'step-11-polish']
inputDocuments:
  - 'C:\Users\Marcel\Documents\Abritage\bot_Abritage\_bmad-output\planning-artifacts\product-brief-bot_Abritage-2026-01-18.md'
  - 'C:\Users\Marcel\Documents\Abritage\bot_Abritage\_bmad-output\analysis\brainstorming-session-2026-01-17.md'
briefCount: 1
researchCount: 0
brainstormingCount: 1
projectDocsCount: 0
classification:
  projectType: 'Self-hosted automation tool for fragmented markets'
  primaryCategory: 'Developer / Power-user Automation Tool'
  applicationDomain: 'Crypto arbitrage'
  architecture:
    - 'CLI-first (configuration, explicit control)'
    - 'Backend service (local, 24/7, single-user, single-tenant)'
    - 'Dashboard web (minimal, read-only, monitoring & audit)'
  distribution: 'Manual installation, scriptable, non-SaaS'
  functionalPositioning:
    - 'Deterministic automation'
    - 'No opaque decision intelligence'
    - 'No financial advice'
    - 'No custody'
    - 'No multi-user'
  domain: 'Fragmented crypto markets (xDai/USDT)'
  complexity: 'High'
  keyCompliance:
    - 'KYC/AML (Mt Pelerin, AscendEX)'
    - 'MiCA EU'
    - 'GDPR privacy (local-only)'
  designConstraints:
    - 'Explicit user control (emergency stop, clear parameters)'
    - 'Total observability (logs, states, history)'
    - 'Strict separation: detection / decision / execution'
    - 'Privacy by default (local-only, no telemetry)'
  targetAudience: 'Technically competent users, personal capital, individual use'
  projectContext: 'greenfield'
  empiricalValidation: 'Manual tests completed, profit observed 1.2-2%'
workflowType: 'prd'
author: Marcel
project_name: bot_Abritage
date: 2026-01-18
---

# Product Requirements Document - bot_Abritage

**Author:** Marcel
**Date:** 2026-01-18

## Critères de Succès

### Succès Utilisateur (Thomas - Persona Primaire)

**Performance Minimale Acceptable :**

Le système est considéré comme un succès utilisateur si :

- **ROI mensuel net :**
  - 🟡 Zone de doute : <5%/mois
  - 🟢 Zone acceptable : 8-10%/mois
  - 🟢🟢 Zone "je garde" : 10-15%/mois
- **Fiabilité opérationnelle :**
  - Taux de trades réussis ≥90% minimum (95-98% idéal)
  - Incidents critiques ≤1/mois nécessitant intervention urgente
  - Uptime bot ≥99%
- **Temps mental économisé :**
  - Avant : 1-2h/jour surveillance manuelle
  - Après : 5-15 min/jour maximum
  - Interruptions : 0-1 alertes critiques/semaine maximum

**Moments "AHA!" Mesurables :**

1. **AHA Principal (émotionnel) :**
   - Premier trade automatique réussi pendant sommeil (timestamp ∈ [00:00-07:00])
   - Profit net positif, zéro intervention humaine
   - Déclic : *"Ça fonctionne VRAIMENT sans moi"*

2. **AHA Secondaire (rationnel) :**
   - 1 semaine complète sans intervention humaine
   - ≥3-5 trades exécutés, 0 erreur critique, P&L positif
   - Réalisation : *"Ce n'est plus un script, c'est un système"*

3. **AHA Tertiaire (engagement) :**
   - Premier mois >10% ROI avec <30 minutes attention/semaine
   - Installation de la confiance profonde

**Signal Ultime de Confiance (KPI #1) :**
- **Augmentation volontaire du capital alloué** sans push marketing
- Passage : $500 → $1,000 ou $1,000 → $2,000
- Preuve absolue de confiance établie

**Philosophie de Succès :**
> *"Pour Thomas, le succès n'est pas maximiser le profit. Le vrai succès est transformer une activité stressante et chronophage en un système fiable qu'il peut oublier. Le ROI est la preuve, la sérénité est la valeur réelle."*

---

### Succès Business

**Vision 3 Mois - "Preuve Personnelle + Crédibilité Externe" :**

À 3 mois, le succès est la **validation profonde**, pas la croissance.

**Succès personnel (utilisateur #0 - Marcel) :**
- ✅ bot_Abritage tourne en LIVE avec capital réel ($1k-$3k)
- ✅ Profit positif et régulier sur plusieurs semaines
- ✅ Zéro incident majeur non anticipé
- ✅ Bot tourne plusieurs semaines sans intervention émotionnelle
- ✅ Cockpit clair, logs propres, playbooks écrits et testés
- ✅ Traversé au moins 1 situation stressante réelle (API down, spread fantôme, volatilité)

**État à 3 mois :** bot_Abritage est un **système de production personnel**, pas une expérimentation.

**Validation externe (beta limitée) :**
- **Utilisateurs beta :** 5-10 maximum, profils Thomas-like uniquement (tech-friendly, conscients risque)
- **Objectif beta :** Observer comportements, identifier points de panique, comprendre incompréhensions
- **Open-source :** Oui, mais README très clair, pas de promesse marketing, disclaimer assumé

**Métriques utiles (pas vanity) :**
- 5-10 utilisateurs actifs
- 2-3 retours qualitatifs profonds
- 0 drama, 0 bug critique non anticipé

**❌ Ce qui n'est PAS un objectif à 3 mois :**
- Revenus, Stars GitHub, Popularité, Scaling

---

**Vision 12 Mois - "Produit de Niche Respecté" :**

**État idéal du produit :**
- Bot stable, modulaire, bien documenté
- Supporte 2-3 routes d'arbitrage de niche
- Modes DRY/PAPER/LIVE robustes
- Architecture claire → facile à auditer
- Sécurité et circuit breakers exemplaires

**Communauté :**
- **Taille :** 20-50 utilisateurs actifs experts maximum
- **Nature :** Communauté silencieuse mais compétente
- **Culture :** Partage de routes, incidents, post-mortems - PAS "wen moon"

**Modèle Économique (optionnel, sobre) :**
- 🟢 Open-source + support payant / consulting / audits de stratégies
- 🟢 Donations / sponsorship GitHub
- ❌ SaaS grand public, gestion d'argent pour tiers

**Métrique Ultime :**
> *"Si bot_Abritage devient un système que tu respectes et auquel tu fais confiance, alors c'est un succès, même à 10 utilisateurs."*

**Win Condition :**
> *"$150/mois sans stress > $1,500/mois avec attention"*

---

### Succès Technique

**Gate #1 — Validation Personnelle (OBLIGATOIRE avant beta users) :**

**Critères MINIMAUX (non-négociables) :**

1. **Exécution LIVE Réelle**
   - ≥30 trades automatiques LIVE
   - Sans intervention humaine
   - Sur plusieurs jours (pas la même journée)
   - Pourquoi 30 ? Suffisant pour exposer bugs d'état, edge cases, timing

2. **Robustesse Temporelle**
   - ≥14 jours consécutifs
   - Bot actif ≥90% du temps
   - **ZÉRO bug critique**
     - Bug critique = Trade exécuté hors conditions, fonds bloqués, désynchronisation capital/réalité

3. **Intégrité Financière**
   - **Aucune perte inexpliquée** (même petite, même unique)
   - Chaque trade : loggé, traçable, réconciliable manuellement
   - Perdre de l'argent volontairement = OK
   - Perdre de l'argent inexpliqué = NO-GO absolu

4. **Rentabilité Réaliste**
   - ROI positif sur ≥30 jours
   - Même faible (ex: +2-5%)
   - SANS ajustement constant
   - But : Preuve d'arbitrage automatisé réel, pas perf exceptionnelle

**Blocages Immédiats (STOP même si ROI bon) :**
- ❌ Perte financière inexpliquée
- ❌ Bug silencieux (état incohérent sans alerte, divergence bot vs réalité)
- ❌ Malaise viscéral persistant (checker compulsivement, ne pas dormir tranquille)
  - *Ton intuition est un signal d'ingénieur expérimenté, pas une faiblesse*

**Signal Clé Personnel (LE PLUS IMPORTANT) :**
> **Tu augmentes ton capital sans te forcer.**
> Pas par calcul Excel. Pas par ego. Mais parce que : *"Je fais confiance au système."*
> **Si ce signal n'est pas là → pas de V2, même si tout le reste est vert.**

---

**Gate #2 — Validation Beta Users (APRÈS GO personnel) :**

**Objectif :** Valider que ce n'est pas un projet "Marcel-only"

**Taille idéale :** 3 à 5 utilisateurs max, profil Thomas-like, capital réel (même petit)

**Critères BETA :**
1. **Activation Réelle** - ≥80% passent : DRY → PAPER → LIVE en <14 jours
2. **Rétention** - ≥3/5 toujours actifs après 30 jours sans relance insistante
3. **Signal de Confiance** - Au moins 1 de ces signaux :
   - Augmente son capital
   - Laisse tourner sans surveiller
   - Propose une amélioration pertinente (pas gadget)
4. **Absence de Panique** - ZÉRO message "Je ne comprends pas ce qu'il fait"

**Décision Finale :**
- ✅ **GO V2 si :** Tous critères perso verts + au moins 2 signaux beta forts
- ❌ **NO-GO si :** Bugs critiques récurrents, surveillance compulsive, n'oserais pas recommander à un ami

---

### Résultats Mesurables

**KPIs Utilisateur (Thomas) :**

| KPI | Cible | Mesure | Fréquence |
|-----|-------|--------|-----------|
| ROI mensuel net | ≥10% | P&L dashboard | Mensuel |
| Taux succès trades | ≥90% | Logs exécution | Hebdomadaire |
| Incidents critiques | ≤1/mois | Alertes système | Mensuel |
| Temps supervision quotidien | ≤15 min | Auto-déclaré | Hebdomadaire |
| Progression modes | DRY→PAPER→LIVE ≤30j | Tracking système | Continu |
| Augmentation capital | Tout mouvement volontaire ↑ | Dashboard | Ad hoc |

**KPIs Produit (3 mois) :**

| KPI | Cible | Mesure | Fréquence |
|-----|-------|--------|-----------|
| Uptime personnel LIVE | >90 jours consécutifs | Logs personnel | Quotidien |
| Profit positif personnel | Zéro mois rouge | P&L personnel | Mensuel |
| Incidents majeurs | 0 non anticipés | Post-mortems | Continu |
| Utilisateurs beta actifs | 5-10 | Tracking activité | Mensuel |
| Retours qualitatifs profonds | 2-3 minimum | Interviews | Ad hoc |

**KPIs Produit (12 mois) :**

| KPI | Cible | Mesure | Fréquence |
|-----|-------|--------|-----------|
| Utilisateurs actifs | 20-50 | Analytics | Mensuel |
| Routes arbitrage supportées | ≥3 niches | Architecture | Trimestriel |
| Contributions communauté | Post-mortems partagés | GitHub/forum | Trimestriel |

---

## User Journeys

### Journey 1 : User #0 (Marcel) - Le Créateur Responsable

**Persona : Marcel, l'architecte qui met son argent où est son code**

Marcel n'est pas un utilisateur comme les autres. Il est le créateur de bot_Abritage, et il va être le premier à lui faire confiance avec de l'argent réel. Son rapport au produit est unique : il comprend chaque ligne de code, mais doute de son exhaustivité face aux cas limites du monde réel.

**État émotionnel de départ :**
> "Excité intellectuellement, nerveux viscéralement. Je ne doute pas de l'idée. Je doute de l'exhaustivité de ma compréhension des cas limites."

---

#### 🎬 Acte I : Pré-LIVE - La Préparation Anxieuse

**Le dilemme :**
Le code est prêt. Les tests manuels ont prouvé le profit (1.2-2%). Mais lancer signifie lâcher prise et laisser le bot toucher l'argent réel automatiquement.

**Ce qui le retient :**
1. Le bug invisible (race condition, edge case API, désynchronisation)
2. La perte inexpliquée (perdre de l'argent est acceptable, ne pas comprendre pourquoi est inacceptable)
3. Le "encore une vérification" infini (relire logs, refaire dry-run, ajouter conditions)

**Le danger réel :** Ne jamais lancer sous prétexte de prudence.

**Le déclencheur :**
> "Si je ne lance pas maintenant, je ne testerai jamais ce qui compte vraiment."

**La checklist qui débloque :**
- X jours de dry-run sans divergence
- Réconciliation manuelle parfaite
- Circuit breaker testé volontairement
- Logs lisibles et explicables

**Moment clé :** Marcel décide que le prochain apprentissage ne peut se faire qu'en LIVE.

**Exigences révélées :**
- Mode dry-run exhaustif avec comparaison manuelle
- Circuit breakers testables avant production
- Logs structurés et explicables
- Checklist de validation pré-LIVE

---

#### 🎬 Acte II : Premiers Trades - La Surveillance Compulsive

**La réalité :**
Le bot tourne en LIVE. Les premiers trades s'exécutent. Marcel n'est pas sorti de la phase de surveillance intense.

**Comment il surveille (sans illusion) :**
- Logs ouverts en continu
- Dashboard refresh compulsif
- Comparaison manuelle après chaque trade
- Vérification des balances avant et après

> "Ce n'est pas de la confiance. C'est de la vérification active."

**Ce qui déclenche l'angoisse :** Pas les pertes. Les **silences**.
- Trade détecté mais non exécuté
- API lente sans erreur explicite
- Spread qui disparaît mid-exécution
- Latence non expliquée

> "Pourquoi il n'a rien fait ?" est plus angoissant que "Il a perdu 0.2% et je comprends pourquoi."

**Durée de cette phase :**
Jusqu'à ce que le nombre de trades réussis dépasse son attention. Pas en heures ou jours, mais en **volume cognitif**.

Typiquement : ~20-30 trades exécutés, sur plusieurs jours, avec des conditions variées.

**Exigences révélées :**
- Dashboard de vérification avec historique trades
- Réconciliation manuelle post-trade
- Alertes sur silences/timeouts (trade détecté mais non exécuté)
- Logs avec timeline complète et latence mesurée

---

#### 🎬 Acte III : Premières Angoisses - Les Moments de Doute

**Le premier incident :**
Ce ne sera pas un crash spectaculaire. Ce sera quelque chose dans la **zone grise** :
- API timeout
- Trade partiellement exécuté
- Profit plus faible que prévu
- Log "bizarre mais pas alarmant"

> "Le doute naît dans la zone grise, pas dans le rouge vif."

**Sa réaction (jamais "STOP panique") :**
1. PAUSE
2. INVESTIGATION
3. RECONCILIATION
4. Si l'état final est inexplicable → STOP prolongé

**Ce qui le rassure :**
Une seule chose : **Chaque euro est explicable a posteriori.**
- Balances qui matchent
- Logs cohérents
- Timeline compréhensible

> "Même avec un profit faible. Même avec une opportunité ratée."

**Exigences révélées :**
- Mode PAUSE (distinct de STOP)
- Outils d'investigation post-incident
- Réconciliation manuelle obligatoire
- Trail d'audit complet (chaque euro traçable)

---

#### 🎬 Acte IV : Le Moment Pivot - "Je Fais Confiance au Système"

**La convergence (pas un seul critère) :**
- ≥30 trades LIVE
- ≥14 jours
- Aucun incident inexpliqué
- **Au moins 1 trade réussi pendant son sommeil**
- ROI positif (mais pas forcément élevé)

**Le trade nocturne est symbolique :** Le système agit sans lui.

**Ce qui change émotionnellement :**
> "Je ferme les logs. Je ne refresh plus compulsivement. Je passe d'observer à vérifier périodiquement."

**La pensée clé :**
> "Ce n'est plus un script. C'est un système."

**La preuve concrète de confiance (geste irréversible) :**
- Augmentation du capital (même modeste)
- Laisser tourner un weekend sans checker
- Penser "comment quelqu'un d'autre l'utiliserait"

**À partir de là : le produit existe vraiment.**

**Exigences révélées :**
- Notifications pour trades critiques (pas tous les trades)
- Dashboard de vérification périodique (pas temps réel)
- Historique avec patterns de succès visibles
- Mode "confiance" (moins de bruit, plus de signal)

---

#### 🎬 Acte V : Décision de Partager - Le Go Beta

**Le critère ultime :**
> "Je recommanderais ça à un ami en lui expliquant honnêtement les risques."

Pas "ça gagne", mais : **"C'est sain, traçable, explicable."**

**Ce qui bloquerait malgré des métriques vertes :**
Un malaise diffus. La pensée :
> "Si quelqu'un perd de l'argent, est-ce que je saurais exactement lui expliquer pourquoi ?"

**Si la réponse est non → pas de beta.**

**L'état émotionnel au moment de partager :**
- Excité intellectuellement
- Anxieux moralement
- Soulagé de ne plus être seul juge

> "Le beta n'est pas une validation marketing. C'est une validation de réalité."

**Exigences révélées :**
- Documentation d'incidents et post-mortems
- README avec disclaimer honnête
- Guide de troubleshooting complet
- Explainability totale pour chaque décision du bot

---

**Transformation complète de Marcel :**

**Avant :** "Je comprends le code mais pas tous les cas limites du réel"
**Après :** "Le système fonctionne sans moi, et je peux l'expliquer à quelqu'un d'autre"

**La vraie victoire :** Pas le ROI. Pas les trades. **La confiance construite méthodiquement.**

---

### Journey 2 : Thomas Dupont - Le Trader Retail Tech-Friendly

**Persona : Thomas, 32 ans, développeur web freelance, Lyon**

Thomas est passionné de crypto et DeFi, tech-savvy, et frustré par la surveillance manuelle constante des opportunités d'arbitrage. Il perd 1-2h/jour à surveiller les spreads xDai/USDT, calcule manuellement les profits, et vit un FOMO permanent quand il rate des opportunités pendant qu'il travaille.

**Vision de succès :** Bot travaille pour lui, $100-150/mois sur $1k capital, ROI 10-15%/mois, dormir tranquille.

---

#### 🎬 Discovery - Comment Thomas trouve bot_Abritage

**Source :** Reddit crypto (r/ethtrader) → article Medium décrivant bot simple arbitrage stablecoins

**Ce qui attire son attention :**
- Titre : "Automatisez vos opportunités xDai/USDT sans rester devant l'écran"
- Démo montrant trades capturés automatiquement
- Promesse anti-bullshit : pas de "get rich quick", juste automatisation intelligente

**Trigger émotionnel :**
Semaine précédente : manqué 3 opportunités >1.5% en réunion → frustration intense. FOMO + volonté de coder son propre bot le poussent à explorer.

---

#### 🎬 Onboarding - Première expérience

**Première action :**
- Clone repo GitHub
- Lit README (clair, pas de marketing bullshit)
- Regarde dashboard démo

**Setup API keys :**
- Configure AscendEX et Mt Pelerin en 20-30 minutes
- Guide étape par étape fourni
- Checks automatiques de permissions

**Premier test en DRY RUN :**
- Observe bot détectant spreads
- Logs tout ce qu'il ferait sans exécuter
- Vérifie calculs manuellement

**Doutes/peurs :**
- "Et si je fais une erreur et perds mon capital?"
- "Est-ce que le bot va vraiment se comporter comme prévu en live?"

**Ce qui le rassure :**
- Dry-run permet validation sans risque
- Logs explicables
- Peut vérifier manuellement chaque détection

**Exigences révélées :**
- Installation guidée étape par étape
- Validation automatique des API keys
- Mode dry-run obligatoire avant LIVE
- Dashboard démo pour comprendre l'interface

---

#### 🎬 Core Usage - Journée typique avec le bot

**Matin :**
- Ouvre dashboard → digest de la nuit
- 2 opportunités détectées, 0 erreur, P&L affiché
- Rapidement satisfait que tout est sous contrôle

**Pendant la journée :**
- Silence, pas d'interruptions
- Notifications seulement si problème critique
- Thomas peut coder, travailler, sortir sans stress

**Soir :**
- Vérifie dashboard : capital total, P&L quotidien, dernier trade
- Aucun stress, juste confirmation que tout roule

**Temps économisé :** De 1-2h/jour surveillance → 10-15 min/jour vérification

**Exigences révélées :**
- Dashboard digest quotidien
- Notifications intelligentes (critiques seulement)
- Historique P&L clair
- Interface rapide de vérification

---

#### 🎬 Success Moment - Le "AHA!" de Thomas

**Premier trade automatique pendant qu'il dort :**
- Il dort, bot détecte spread 1.6%, exécute ordres automatiquement
- Logs complets disponibles
- Réveil : notification → "Trade exécuté, +$3.50"

**Premier profit réel capturé sans intervention → sensation d'autonomie totale**

> "Ça fonctionne exactement comme je l'avais imaginé"

**Validation complète après 1 semaine :**
- Dashboard montre 5 trades réussis
- Capital intact
- Confiance établie

**Exigences révélées :**
- Notifications de succès (pas seulement erreurs)
- Historique complet avec détails
- Dashboard montrant capital sécurisé

---

#### 🎬 Long-term - Comment bot_Abritage devient routine

**Après 1 mois :**
- Passe de 1-2h/jour → 10-15 min/jour
- Finies les surveillances stressantes
- Bot tourne 24/7

**Routine intégrée :**
- Bot tourne, notifications intelligentes
- Thomas peut partir en weekend
- Ajuste seuils, teste nouvelle paire

**Facteurs de rétention :**
- Confiance dans sécurité et fiabilité
- ROI constant et visible
- Dashboard clair + contrôle d'urgence

**Signal ultime :** Thomas augmente son capital de $1k → $2k

**Transformation émotionnelle :**
> De stressé et fatigué par trading manuel à confident et serein, profitant d'arbitrage automatisé fiable tout en gardant contrôle.

**Exigences révélées :**
- Configuration ajustable (seuils, capital)
- Extensibilité pour nouvelles paires
- Emergency stop accessible
- Dashboard clair avec contrôle total

---

### Journey 3 : Beta Tester (Julien) - L'Early Adopter Prudent

**Persona : Julien, 35 ans, ingénieur DevOps, Paris**

Julien a découvert bot_Abritage via un post Reddit de Marcel. Il est tech-savvy, comprend les concepts d'arbitrage, mais c'est sa première fois avec ce bot spécifique. Capital modeste ($500-1k), prudent, veut valider avant de risquer gros.

---

#### 🎬 Discovery & Decision

**Comment il trouve le projet :**
- Reddit → lien GitHub
- Lit README (disclaimer honnête, pas de promesses)
- Analyse le code (open-source)

**Ce qui le convainc d'essayer :**
- Disclaimer honnête : "pas de magie, juste automatisation"
- Architecture claire (peut auditer le code)
- Dry-run obligatoire
- Marcel utilise son propre argent

**Première friction :** Installation

**Questions qui émergent :**
- Quelles API keys exactement ?
- Permissions minimales nécessaires ?
- Comment tester sans risque ?

**Exigences révélées :**
- README avec prérequis clairs
- Guide installation pas-à-pas
- Checklist de validation
- FAQ troubleshooting

---

#### 🎬 Setup & Configuration

**Étapes :**
1. Clone repo
2. Configure APIs (AscendEX, Mt Pelerin)
3. Vérifie permissions
4. Lance dry-run

**Frictions rencontrées :**
- "Quelle est la bonne permission API?"
- "Comment je sais que dry-run fonctionne correctement?"
- "Combien de temps de dry-run avant LIVE?"

**Ce qui le rassure :**
- Validation automatique des API keys
- Dry-run logs explicites
- Comparaison manuelle possible

**Temps de setup :** 30-60 min (objectif)

**Exigences révélées :**
- Validation automatique des configs
- Dry-run avec durée recommandée
- Logs de validation clairs
- Troubleshooting inline

---

#### 🎬 Dry-Run & Validation

**Phase d'observation :**
- Laisse tourner dry-run 3-5 jours
- Observe détections
- Vérifie calculs manuellement
- Lit tous les logs

**Moments de doute :**
- "Pourquoi il n'a pas pris cette opportunité ?" (spread trop faible)
- "Est-ce que les frais sont bien calculés ?" (vérification manuelle)

**Ce qui le convainc de passer en LIVE :**
- Dry-run cohérent sur X jours
- Aucune divergence dans les calculs
- Logs explicables

**Exigences révélées :**
- Dry-run logs avec explications des décisions
- "Pourquoi cette opportunité n'a pas été prise"
- Dashboard dry-run avec métriques

---

#### 🎬 Premier Passage LIVE

**Décision :**
Julien passe en LIVE avec capital minimal ($200-300)

**Surveillance initiale :**
- Logs ouverts
- Vérification manuelle après chaque trade
- Comparaison avec dry-run

**Premier trade LIVE :**
- Angoisse : "C'est de l'argent réel"
- Trade exécuté correctement
- Profit +$2.80
- Logs matchent parfaitement

**Soulagement :** "Ça fonctionne comme en dry-run"

**Exigences révélées :**
- Transition dry-run → LIVE simple
- Capital minimal configurable
- Vérification post-trade facile

---

#### 🎬 Retention ou Abandon

**Julien reste si :**
- ✅ Setup <1h
- ✅ Dry-run rassurant
- ✅ Premier trade LIVE sans surprise
- ✅ Logs explicables
- ✅ Peut poser questions (README/community)

**Julien part si :**
- ❌ Setup trop complexe (>2h)
- ❌ Erreurs cryptiques
- ❌ Premier trade LIVE diverge du dry-run
- ❌ "Je ne comprends pas ce qu'il fait"

**Signal de confiance :**
Après 7-10 jours : Julien augmente capital de $300 → $800

**Exigences révélées :**
- Onboarding fluide (<1h)
- Pas de surprises dry-run vs LIVE
- Documentation troubleshooting
- Community support (forum/Discord)

---

### Journey 4 : Claire Martin - Mention (Contrainte UX)

**Persona : Claire, 45 ans, enseignante, Lyon**

Claire n'est pas la cible MVP, mais elle représente une contrainte importante : **si le système est trop complexe pour Claire, il découragera même des utilisateurs tech-friendly.**

**Rôle dans le design :**
- Garde-fou de simplicité
- Boussole pour README clair
- Rappel : "Si une fonctionnalité nécessite un doctorat, elle est mal conçue"

**Pas de journey détaillé pour MVP**, mais Claire influence :
- Dashboard lisible sans jargon technique
- Alertes claires (pas de codes d'erreur cryptiques)
- Emergency stop évident
- README pédagogique

---

## Journey Requirements Summary

### Exigences Fonctionnelles Révélées par les Journeys

**De User #0 (Marcel) :**
- Mode dry-run exhaustif avec comparaison manuelle
- Circuit breakers testables avant production
- Logs structurés, explicables, avec timeline complète
- Réconciliation manuelle post-trade obligatoire
- Mode PAUSE (distinct de STOP)
- Outils d'investigation post-incident
- Trail d'audit complet (chaque euro traçable)
- Alertes sur silences/timeouts (trade détecté mais non exécuté)
- Dashboard de vérification périodique (pas temps réel compulsif)
- Documentation d'incidents et post-mortems
- README avec disclaimer honnête
- Guide troubleshooting complet

**De Thomas :**
- Installation guidée étape par étape
- Validation automatique des API keys
- Dashboard digest quotidien avec P&L
- Notifications intelligentes (critiques seulement, pas spam)
- Historique complet avec détails de chaque trade
- Configuration ajustable (seuils, capital, paires)
- Emergency stop accessible
- Dashboard montrant capital sécurisé

**De Beta Tester (Julien) :**
- README avec prérequis clairs et FAQ
- Validation automatique des configurations
- Dry-run avec durée recommandée
- Logs de dry-run avec explications des décisions ("pourquoi opportunité non prise")
- Transition dry-run → LIVE simple
- Capital minimal configurable
- Pas de surprises dry-run vs LIVE
- Documentation troubleshooting inline
- Community support (forum/Discord potentiel)

**De Claire (Contrainte UX) :**
- Dashboard lisible sans jargon
- Alertes claires en langage naturel (pas codes d'erreur cryptiques)
- Emergency stop visuellement évident
- README pédagogique

### Capacités Systèmes Prioritaires

1. **Observabilité & Traçabilité** (User #0 + Thomas + Julien)
   - Logs structurés avec timeline
   - Trail d'audit complet
   - Réconciliation manuelle possible
   - Historique trades détaillé

2. **Modes d'Exécution** (User #0 + Julien)
   - Dry-run avec validation
   - Paper trading (post-MVP)
   - LIVE avec capital configurable
   - PAUSE et STOP distincts

3. **Sécurité & Contrôle** (User #0 + Thomas + Claire)
   - Circuit breakers testables
   - Emergency stop accessible
   - Limites configurables
   - Alertes intelligentes (signal, pas bruit)

4. **Onboarding & Configuration** (Julien + Thomas)
   - Installation guidée
   - Validation automatique configs
   - README clair avec troubleshooting
   - Transition fluide dry-run → LIVE

5. **Monitoring & Notifications** (Thomas + User #0)
   - Dashboard digest (pas temps réel compulsif)
   - Notifications critiques uniquement
   - Alertes sur silences/anomalies
   - P&L clair et capital sécurisé visible

---

## Exigences Spécifiques au Domaine Fintech/Crypto

### Principes Fondateurs

bot_Abritage opère dans un domaine fintech/crypto de haute complexité, avec des exigences réglementaires, sécuritaires et éthiques strictes. Le produit repose sur 5 principes fondateurs :

1. **Pas de service financier déguisé**
2. **Traçabilité > performance**
3. **Pause > action en cas de doute**
4. **L'utilisateur reste responsable, mais jamais aveugle**
5. **Si je ne peux pas expliquer, je n'exécute pas**

---

### Compliance & Positionnement Réglementaire

#### MiCA (Markets in Crypto-Assets) - EU

**Applicabilité :** MiCA ne s'applique **pas** directement à bot_Abritage V1.

**Justification :**
- MiCA cible les CASP (Crypto Asset Service Providers) fournissant services à des tiers
- bot_Abritage V1 est :
  - Self-hosted (local, non-centralisé)
  - Non-custodial (jamais de garde de fonds)
  - Sans service rendu à autrui
  - Sans recommandation personnalisée

**Usage personnel = hors périmètre MiCA.**

**⚠️ MiCA deviendrait applicable si :**
- Hébergement centralisé pour d'autres
- Exécution pour compte de tiers
- Interface "clé en main" pour non-tech
- Discours assimilable à du conseil en investissement

**Exigences PRD :**

**Positionnement Légal Explicite :**
- Disclaimer clair dans README et documentation :
  - "Outil d'automatisation personnelle, sans service fourni"
  - Pas un service financier
  - Pas un conseil en investissement
  - Pas de promesse de rendement
- Architecture self-hosted, non-custodiale
- Aucun onboarding KYC interne
- Aucun tracking utilisateur

**Objectif :** Ne pas glisser involontairement dans le périmètre MiCA lors de l'évolution du produit.

---

#### Fiscalité Crypto (France/EU)

**Position :** La fiscalité n'est pas calculée par le bot, mais **le bot ne doit jamais bloquer la déclaration fiscale de l'utilisateur.**

**Exigences Concrètes (V1) :**

**✅ À inclure :**
- **Export CSV fiscal** avec :
  - Timestamp (timezone explicite)
  - Asset pair (xDai/USDT)
  - Prix d'achat / prix de vente
  - Fees (trading + gas + deposit)
  - P&L brut
- **Historique complet et non agrégé**
- **Format lisible** (CSV/JSON)
- **Traçabilité complète** de chaque trade

**❌ À exclure V1 :**
- Calcul fiscal automatique
- Intégration outil fiscal tiers

**Philosophie :** Le bot fournit la matière première, l'utilisateur (ou son comptable) interprète la loi fiscale.

---

#### Cross-Border (AscendEX ↔ Mt Pelerin)

**Applicabilité :** Pour un utilisateur particulier, pas de reporting réglementaire spécifique ni de seuil déclaratif automatique côté bot.

**Responsabilité :** Reste chez l'utilisateur.

**Exigence PRD :**
- **Traçabilité claire des flux inter-plateformes**
- **Mapping complet :** trade → transfert → settlement
- **Objectif :** Reconstitution a posteriori, pas conformité active

---

### Sécurité & Standards Techniques

#### Standards de Sécurité Financière

**Position :** PCI DSS n'est pas formellement applicable (pas de traitement carte), mais **les principes de sécurité financière sont appliqués par bon sens.**

**Principes PCI-like appliqués :**
- Chiffrement at rest (API keys, données sensibles)
- Secrets hors code (jamais dans Git, environnement, configuration publique)
- Least privilege (permissions API minimales)
- Logs d'accès et audit trail

**Disclaimer PRD :**
> "Inspiré des bonnes pratiques de sécurité financière, sans prétendre à une certification formelle."

---

#### Audit Trails (CRITIQUE - Cœur Philosophique du Produit)

**Position :** La traçabilité est **non-négociable**. Chaque euro doit être explicable a posteriori.

**Exigences Non-Négociables :**

**Structure de chaque trade :**
- **ID unique** (UUID ou équivalent)
- **Timeline complète** : détection → décision → exécution → confirmation
- **Justification** : spread détecté, seuils appliqués, calcul profitabilité
- **État final** : balances avant/après, profit/perte, fees

**Gestion des logs :**
- **Append-only** : Pas de mutation silencieuse de l'historique
- **Format lisible humain** : Pas de binaire opaque
- **Explicabilité** : Chaque décision doit pouvoir être reconstituée manuellement

**Rétention :**
- **Par défaut :** 1 an
- **Configurable** par l'utilisateur
- **Exportable** avant purge

**Non-Exigence :**
- Pas besoin d'immutabilité blockchain
- Besoin de **lisibilité humaine et explicabilité**

**Philosophie :**
> "Chaque euro est explicable a posteriori. Même avec un profit faible. Même avec une opportunité ratée."

---

#### API Security

**Gestion des API Keys :**
- **Permissions minimales** : Trading only, jamais withdrawal si possible
- **Stockage chiffré local** : Jamais en clair
- **Pas de transmission** : Aucun envoi vers serveur externe

**Revocation & Kill-Switch :**
- **Procédure documentée** : Comment révoquer en urgence
- **Testable** : Kill-switch testé avant LIVE
- **Accessible** : Contrôle d'urgence simple

**Rate Limiting :**
- **Respect strict** des quotas exchange (AscendEX 20 req/sec, Mt Pelerin 5 req/sec)
- **Backoff automatique** si approche limite

**Détection de Compromission :**
- **Comportement anormal** : Trades hors patterns attendus
- **Mismatch expected vs executed** : Divergence entre prévision et réalité
- **Réaction :** Si doute → **PAUSE automatique**

---

### Prévention de la Fraude & Détection d'Anomalies

#### Détection d'Anomalies Marché (V1 Scope Réaliste)

**✅ À inclure V1 :**
- **Spread hors distribution historique** : Opportunité >3x médiane = suspect
- **"Too Good To Be True Filter"** : Profit anormal (>5% arbitrage stablecoin = alerte)
- **Volume insuffisant** : Profondeur de marché inadéquate pour taille trade
- **Profondeur carnet incohérente** : Bid/ask anormalement déséquilibré

**❌ À exclure V1 :**
- Machine Learning / détection ML
- Détection manipulation sophistiquée (wash trading, spoofing)

**Règle Fondatrice :**
> "Mieux vaut rater une opportunité que trader sur une illusion."

---

#### Gestion de Compromission Exchange

**Réactions Automatiques Attendues :**

| Événement | Réaction Système |
|-----------|------------------|
| API down | → PAUSE |
| Withdrawals gelés | → PAUSE |
| Status exchange dégradé | → PAUSE |
| Divergence balances | → PAUSE immédiate + investigation |

**Philosophie :**
> "bot_Abritage ne brave jamais l'incertitude."

---

### Protection des Données (RGPD)

#### Données Personnelles & Sensibles

**Position Explicite :**
- **API keys** = données sensibles
- **Logs de trades** = données financières personnelles
- **Adresses blockchain** = potentiellement PII (approche prudente)

**Exigences RGPD (même en local) :**
- **Données locales uniquement** : Aucun envoi externe, aucune télémétrie
- **Chiffrement** : API keys et données sensibles chiffrées at rest
- **Accès explicite utilisateur** : Aucun accès tiers sans consentement

---

#### Droits RGPD Appliqués Localement

**Même si légalement flou pour usage local, éthiquement clair :**

**Droit à l'effacement :**
- Purge logs via commande CLI
- Confirmation explicite avant suppression
- Exportable avant purge

**Portabilité des données :**
- Export CSV / JSON complet
- Format standard, lisible

**Durée de conservation :**
- Paramétrable par l'utilisateur
- Documentée clairement
- Alerte avant suppression automatique

---

### Intégrations & Dépendances Critiques

#### APIs Exchanges

**Dépendances Critiques :**
- AscendEX (achat)
- Mt Pelerin (vente)

**Exigences V1 :**
- **Pas de SLA garanti** : Le bot ne contrôle pas l'uptime des exchanges
- **Détection downtime** : Timeout, erreurs HTTP, réponses incohérentes
- **Backoff + Pause** : Retry exponentiel puis pause si échecs répétés
- **Logs clairs** : "Exchange unavailable - paused until manual intervention"

**Pas de Fallback Automatique V1 :**
- Pas de switch automatique vers exchange alternatif
- Intervention humaine requise pour diagnostic

---

#### Blockchain (Gnosis Chain / xDai)

**Dépendances :**
- Confirmations blockchain (6-12 confirmations requises)
- Latence inhérente (2-5 min transfert observé)

**Exigences PRD :**
- **Attente confirmations configurable** : Utilisateur peut ajuster seuil sécurité vs vitesse
- **Monitoring congestion simple** : Détection temps confirmation anormal
- **Gestion forks** : Très rares, mais si détectés → log + pause
- **Réaction latence excessive** : Alerte si >10 min (3x normal)

**Pas de Gestion Avancée V1 :**
- Pas de monitoring chain sophistiqué
- Pas de fallback multi-chain

---

### Sections Spéciales Requises (Fintech)

En plus des sections standard PRD, les sections suivantes sont **obligatoires** pour un produit fintech/crypto :

1. **Compliance Matrix** : Tableau récapitulatif MiCA/RGPD/Fiscalité
2. **Security Architecture** : Diagramme flux secrets, chiffrement, audit
3. **Audit Requirements** : Format logs, rétention, exportabilité
4. **Fraud Prevention** : Filtres TGTB, détection anomalies, réactions

---

## Philosophie de Design & Principes Non-Négociables

bot_Abritage n'est pas un bot de trading traditionnel. C'est un système d'automatisation disciplinée construit sur des principes philosophiques qui expliquent **pourquoi certaines choses n'existent pas** dans le produit.

---

### Principe #1 : Edge d'Ignorance > Edge de Vitesse

**Axiome Fondamental :**
> "L'ignorance est la seule source d'edge durable dans l'arbitrage, parce qu'elle est renouvelable."

**Formule de l'Edge :**
```
Edge restant = Friction − (Attention × Capital × Coordination)
```

**Les 5 Lois Immuables de l'Arbitrage :**
1. **Les marchés sont fragmentés** - Tant qu'il y a frontières (techniques/légales/culturelles), il y a écarts
2. **L'information ne circule jamais uniformément** - Attention humaine finie
3. **Les acteurs rationnels ignorent volontairement** - Choix économique, pas ignorance
4. **Les frictions ne disparaissent jamais, elles se déplacent** - Friction technique → légale → sociale
5. **Toute opportunité locale finit par mourir** - Mais système global reste inefficace

**Conséquence Design :**
- bot_Abritage optimise pour **IGNORANCE**, pas vitesse ou volume
- Focus délibéré sur niches marginales (xDai/USDT)
- Acceptation des contraintes comme avantage compétitif
- Routes hybrides CEX↔réglementé, frictions KYC, volumes "trop petits pour pros"

**Positionnement Unique :**
> "Ton edge réel = 'personne d'important n'a envie de faire ça'. Et c'est un COMPLIMENT."

**Philosophie :**
> "L'arbitrage par ignorance n'est pas un business de position. C'est un business de mouvement."

---

### Principe #2 : Set & Forget Conscient (Pas "Fire & Forget")

**Axiome Fondamental :**
> "Automatisation intelligente AVEC limites strictes et monitoring transparent"

**Refus du Faux Dilemme :**
- ❌ Manuel stressant
- ❌ Automation aveugle
- ✅ **Automatisation disciplinée**

**Architecture de Responsabilité :**
- **Humain = stratégie** (seuils, capital, routes)
- **Machine = tactique** (détection, exécution, monitoring)
- Seuil acceptable : **<5h/semaine temps humain**

**Règles Opérationnelles :**
- "Le bot ne devine jamais" - **Hiérarchie de vérité : On-Chain > Exchange > Bot**
- **"Pause > action en cas de doute"**
- **"Si je ne peux pas expliquer, je n'exécute pas"**
- L'inaction est une action valide

**Win Condition Révolutionnaire :**
> "$150/mois sans stress > $1,500/mois avec attention"

**Métrique de Succès :**
> "Le succès n'est pas maximiser le profit. Le vrai succès est transformer une activité stressante et chronophage en un système fiable qu'on peut oublier. Le ROI est la preuve, la sérénité est la valeur réelle."

---

### Principe #3 : Traçabilité > Performance

**Axiome Fondamental :**
> "Chaque euro doit être explicable a posteriori."

**Conséquence Design :**
- Logs structurés, lisibles, explicables (pas binaire opaque)
- Timeline complète pour chaque trade (détection → décision → exécution → confirmation)
- Append-only (pas de mutation silencieuse)
- Export fiscal complet (CSV/JSON)
- Rétention 1 an par défaut, configurable

**Philosophie :**
> "Même avec un profit faible. Même avec une opportunité ratée. Chaque euro est explicable."

**Trade-off Accepté :**
- Latence augmentée pour logging complet
- Stockage augmenté pour historique exhaustif
- Complexité code pour traçabilité

**Pourquoi :**
- User #0 (Marcel) refuse de passer en beta si une perte est inexpliquée
- Confiance > vitesse
- Audit > optimisation

---

### Principe #4 : Compliance as Constraint, Not Feature

**Axiome Fondamental :**
> "Intégrer la régulation dans le design dès V1, pas la subir plus tard."

**Positionnement Stratégique :**
- "Developer / Power-user Automation Tool" plutôt que "Produit Fintech"
- Architecture self-hosted pour éviter périmètre MiCA
- Non-custodial par design
- Aucun conseil financier encodé

**Contraintes Créatives :**
- Disclaimer honnête > promesses marketing
- "Outil d'automatisation personnelle, sans service fourni"
- Pas de seuils "magiques" par défaut
- Privacy by default (local-only, aucune télémétrie)

**Philosophie :**
> "Pas de service financier déguisé. L'utilisateur reste responsable, mais jamais aveugle."

---

### Principe #5 : Anti-Optimisation Délibérée

**Axiome Fondamental :**
> "Un système trop optimisé est un système fragile."

**Innovation par Refus :**
La plupart des systèmes cherchent à maximiser ROI, réduire latence, augmenter fréquence.

bot_Abritage fait **l'inverse** :
- Limite volontaire du capital (cap intentionnel $10k-$30k max)
- Refuse opportunités "limite" (protection anti-FOMO : passer 70% opportunités)
- Plafonne fréquence trades
- Accepte latence (2-5 min transferts blockchain)

**Design Intentionnel :**
- **Lent** (accepte minutes, pas millisecondes)
- **Explicable** (zéro heuristique opaque, zéro ML V1)
- **Ennuyeux** (prévisible, pas de magie)

**Pourquoi c'est viable :**
> "bot_Abritage est conçu pour être lent, explicable, ennuyeux. C'est exactement ce qui le rend viable."

---

### Principe #6 : Responsabilité Asymétrique comme Design Driver

**Axiome Fondamental :**
> "Le créateur assume moralement le pire scénario."

**Architecture de Responsabilité :**
- **Le bot n'est jamais responsable** (il exécute, il ne décide)
- **L'utilisateur n'est jamais dépossédé** (contrôle total, emergency stop)
- **Le créateur (Marcel) assume le pire** (influence tous les choix de design)

**Conséquence Design :**
- Circuit breakers multiples (code + externe)
- Refus d'automatisation totale
- Refus passage en SaaS (responsabilité envers tiers inacceptable)
- Gate beta ultra-strict (pas de partage tant que confiance pas établie)

**Philosophie :**
> "Si quelqu'un perd de l'argent, est-ce que je saurais exactement lui expliquer pourquoi ? Si la réponse est non → pas de beta."

**Trade-off Accepté :**
- Croissance plus lente
- Adoption plus difficile
- Scalabilité limitée

**Pourquoi :**
> "Peu de produits sont designés à partir de la culpabilité potentielle du créateur. bot_Abritage l'est."

---

### Principe #7 : Le Bot comme Système de Discipline Humaine

**Axiome Fondamental :**
> "Le bot ne remplace pas l'humain. Il corrige ses biais."

**Rôle du Bot :**
- **Garde-fou contre la FOMO** (filtre opportunités "trop belles")
- **Filtre contre l'overtrading** (limites strictes)
- **Outil de réduction cognitive** (automatise tactique, libère stratégie)

**Inspiré de l'Aviation, Pas du Trading :**
- Pilote automatique ne remplace pas le pilote
- Système d'alerte corrige erreurs humaines
- Checklist prévient oublis fatals

**Philosophie :**
> "bot_Abritage est un copilote, pas un pilote. Il te protège de toi-même sans te retirer le contrôle."

---

## Justifications de Design Issues des Principes

Ces 7 principes expliquent **pourquoi certaines choses n'existent pas** dans bot_Abritage :

| Choix de Design | Justification par Principe |
|-----------------|----------------------------|
| **Pas de ML/AI** | #3 Traçabilité > Performance (ML = boîte noire inexplicable) |
| **Pas de SaaS** | #6 Responsabilité Asymétrique (pas de responsabilité envers tiers) |
| **Pas de multi-paires V1** | #2 Set & Forget Conscient (complexité = stress) |
| **Logs exhaustifs** | #3 Traçabilité > Performance (chaque euro explicable) |
| **Cap capital $10k-$30k** | #5 Anti-Optimisation Délibérée (fragile si trop gros) |
| **Pas de promesses ROI** | #4 Compliance as Constraint (pas de conseil financier) |
| **Dry-run obligatoire** | #6 Responsabilité Asymétrique (validation avant risque) |
| **Mode PAUSE distinct** | #2 Set & Forget Conscient + #7 Discipline (inaction valide) |
| **README disclaimer honnête** | #4 Compliance + #6 Responsabilité (honnêteté radicale) |
| **Python V1 (pas Go/Rust)** | #3 Traçabilité ("je veux dormir la nuit" - lisibilité > perf) |

---

## Validation de l'Innovation

### Comment Prouver que "Edge d'Ignorance" Fonctionne

**Approche : Validation Empirique par Persistance**

**Métriques Pertinentes :**
- **Durée de survie de la route** : Mois de rentabilité stable (pas jours)
- **Stabilité du ROI** : Variance faible (ROI modeste mais prévisible)
- **Nombre d'incidents critiques** : <1/mois
- **Temps humain requis** : <5h/semaine constant

**Critère de Succès :**
> Si ROI modeste mais stable + faible drawdown + peu d'interventions humaines → Edge réel par **persistance**, pas performance.

**Fallback si Échec :**
- Route meurt (accepté, prévu)
- Migration vers nouvelle route d'ignorance
- Le bot est conçu pour "mourir dignement"

---

### Comment Mesurer "Set & Forget Conscient"

**Approche : Métriques Comportementales, Pas Financières**

**Indicateurs Clés :**
- **Temps humain** : <5h/semaine maintenu
- **Checks compulsifs** : Diminution mesurable (dashboard ouvert combien de fois/jour)
- **Augmentation volontaire capital** : Signal ultime de confiance
- **Capacité à partir sans regarder** : 3+ jours sans intervention

**Critère de Succès :**
> "Moins il check, plus le produit a réussi." (Paradoxe clé)

---

### Risques si Cette Approche Ne Fonctionne Pas

**Risque #1 : ROI Trop Faible → Désengagement**
- **Mitigation :** Honnêteté radicale sur les attentes (disclaimer clair)
- **Accepté :** Produit pour niche, pas mass market

**Risque #2 : Marché Devient Trop Efficient Localement**
- **Accepté :** Le bot est conçu pour mourir dignement, pas survivre à tout prix
- **Mitigation :** Migration vers nouvelles routes d'ignorance

**Risque #3 : Innovation Incomprise**
- **Probable :** Ce produit n'est pas pour tout le monde
- **Accepté et Volontaire :** Cible = 20-50 utilisateurs experts max, pas mass adoption


## Exigences Spécifiques au Type de Projet : CLI + Backend Service + Dashboard

### Vue d'Ensemble Architecture

bot_Abritage est un système **hybride à trois composants**, organisé autour du principe **CLI-first** :

1. **CLI Tool** (composant primaire) - Configuration, contrôle explicite, commandes scriptables
2. **Backend Service** - Daemon local 24/7, single-tenant, exécution automation
3. **Web Dashboard** - Cockpit read-only minimal, monitoring non-critique

**Principe Architectural Central :**
> *"Le CLI est la source de vérité. Le Backend exécute. Le Dashboard observe."*

Chaque composant respecte les 7 principes de design établis (Edge d'Ignorance, Set & Forget Conscient, Traçabilité > Performance, etc.) et contribue à la ligne rouge MVP : **Exécution sécurisée + Détection déterministe + Dry-Run obligatoire**.

---

### Composant 1 : CLI Tool — Configuration & Contrôle

#### Mode d'Interaction

**Approche : Scriptable-First Hybride**

- **Par défaut : 100% non-interactif** (commandes scriptables, exit codes clairs, pas de prompts bloquants)
- **Mode interactif optionnel** uniquement pour :
  - `bot init` (première installation)
  - `bot config --interactive` (configuration guidée)
  - Confirmations destructives (`reset`, `wipe`, `emergency-stop`)

**Principe de Design :**
> *"Tout ce qui peut être automatisé doit l'être. L'interactif sert uniquement à réduire les erreurs humaines critiques."*

**Exemples Commandes :**
```bash
# Scriptable (défaut)
bot status --json
bot start --dry-run
bot config set limits.max_trades 5

# Interactif (opt-in)
bot init
bot config --interactive
bot emergency-stop  # prompt confirmation
```

#### Formats de Sortie

**Formats Supportés :**

| Format | Usage | Commande |
|--------|-------|----------|
| **Plain text / Table** | Lecture humaine (défaut CLI) | `bot status` |
| **JSON** | Scripting, parsing, intégration | `bot status --json` |

**Formats Exclus :**
- ❌ YAML en sortie (trop ambigu, réservé aux fichiers de config)

**Logging CLI vs Backend :**
- **Backend logs** → JSON structuré (auditabilité)
- **CLI stdout** → Plain text humain par défaut, `--json` optionnel

#### Gestion de Configuration

**Méthode : Hiérarchie à 4 Niveaux (Non-Négociable)**

Ordre de priorité (du plus fort au plus faible) :

1. **Arguments CLI** → Override ponctuel (`bot start --max-trades 3`)
2. **Variables d'environnement** → Secrets, CI (`BOT_API_KEY=...`)
3. **Fichier YAML local** → Source de vérité (`~/.bot-abritage/config.yaml`)
4. **Defaults internes** → Fallback sûr (hard-coded)

**Principe :**
> *"Le fichier YAML est la référence mentale de l'utilisateur. CLI args et env vars ne font qu'override temporairement."*

**Exemple Configuration YAML :**
```yaml
# ~/.bot-abritage/config.yaml
limits:
  max_trades_per_day: 10
  max_amount_per_trade_usd: 100
  max_total_exposure_usd: 500

exchanges:
  ascendex:
    api_key: ${ASCENDEX_API_KEY}  # env var injection
  mtpelerin:
    api_key: ${MTPELERIN_API_KEY}

execution:
  dry_run: false  # NON-NÉGOCIABLE: doit être explicitement désactivé
  auto_restart: true
```

#### Shell Completion & Ergonomie

**Statut : Nice-to-Have (Pas MVP-Blocking)**

- Support Bash + Zsh suffisant
- Génération via : `bot completion bash > /etc/bash_completion.d/bot`
- Fish/PowerShell : post-MVP

**Priorité :** Utile pour Thomas (utilisateur quotidien), mais pas critique V1.

---

### Composant 2 : Backend Service — Automation 24/7

#### Architecture du Service

**Choix : Daemon Local Long-Running**

- **Processus unique** (single tenant, single user)
- **Pas de clustering** (over-engineering pour use case)
- **Pas de cron/scheduled tasks** (polling continu requis pour arbitrage)

**Gestion Processus :**
- **Linux** : systemd service
- **Fallback** : nohup / screen
- **Windows** : Python service (pywin32) ou background process

**Principe :**
> *"Simplicité > sophistication. Un processus fiable vaut mieux que 10 microservices fragiles."*

#### Persistance & Gestion d'État

**Choix : SQLite Local (Fichier DB Unique)**

**Données Persistées (Survit Redémarrage) :**

| Table | Contenu | Justification |
|-------|---------|---------------|
| `trades` | Tous les trades exécutés | Auditabilité fiscale |
| `state` | État courant (RUNNING/PAUSED/SAFE) | Continuité après restart |
| `balances` | Snapshots balances connues | Détection pertes inexpliquées |
| `checkpoints` | Derniers états validés | Rollback en cas d'anomalie |
| `incidents` | Alertes, erreurs critiques | Forensics |

**Formats Exclus :**
- ❌ JSON/YAML dispersés dans filesystem (fragile, non-transactionnel)
- ❌ État volatile en RAM uniquement (perte de données au crash)

**Principe de Traçabilité :**
> *"Chaque euro doit être traçable. SQLite = auditabilité + robustesse + single-file backup."*

#### Communication CLI ↔ Backend

**Choix : HTTP Local (localhost uniquement)**

**Spécifications :**
- **Endpoint** : `http://127.0.0.1:PORT` (port configurable, défaut 8765)
- **Exposition** : Localhost UNIQUEMENT (pas de bind 0.0.0.0)
- **Authentification** : Token local généré à l'installation (`~/.bot-abritage/token`)
- **Transport** : REST JSON simple

**Pourquoi HTTP et non IPC/Filesystem ?**
- ✅ **Debuggable** : curl/Postman pour tests
- ✅ **Lisible** : logs HTTP standards
- ✅ **Testable** : mocks faciles
- ✅ **Dashboard gratuit** : même endpoint pour UI
- ❌ IPC Unix sockets : trop opaque, debug difficile
- ❌ Filesystem signaling : race conditions, fragile

**Exemple API :**
```bash
# CLI → Backend
curl -H "Authorization: Bearer $(cat ~/.bot-abritage/token)" \
  http://127.0.0.1:8765/api/status

# Response
{
  "state": "RUNNING",
  "last_trade": "2026-01-18T14:23:45Z",
  "uptime_seconds": 86400,
  "health": "OK"
}
```

#### Monitoring & Health Checks

**Endpoints Health (Non-Négociable) :**

| Endpoint | Données | Action si Échec |
|----------|---------|-----------------|
| `GET /health` | `{status, last_heartbeat, last_trade_ts}` | Pause automatique trading |
| `GET /status` | État complet système | - |

**Mécanismes Additionnels :**
- **PID file** : `~/.bot-abritage/service.pid` (détection crash)
- **Heartbeat DB** : Timestamp mise à jour toutes les 10s
- **Auto-pause** : Si `last_heartbeat > 60s` → PAUSE automatique

**Règle de Sécurité :**
> *"Si health != OK → pause automatique. Principe de précaution > optimisation uptime."*

---

### Composant 3 : Web Dashboard — Monitoring Read-Only

#### Technologies & Frameworks

**Choix : Ultra-Minimal (Anti-Over-Engineering)**

**Stack :**
- ❌ React / Vue / Svelte (overkill)
- ✅ **HTML statique + JavaScript vanilla**
- ✅ **Chart.js** (ou équivalent léger type Plotly.js)
- ✅ **CSS minimal** (Bootstrap CDN ou Tailwind CDN acceptable)

**Principe :**
> *"Le dashboard n'est pas un produit. C'est un cockpit. La valeur est dans le backend, pas dans l'UI."*

**Justification :**
- Pas de state management complexe (read-only)
- Pas de routing (single page)
- Maintenance minimale (vanilla JS = 0 dépendances)

#### Accès & Sécurité

**Configuration Accès :**
- **Par défaut** : `http://localhost:3000` uniquement
- **Option LAN** : Désactivée par défaut (flag `--allow-lan` requis)
- **Authentification** : Token local simple (même token que CLI API)

**Pas de :**
- ❌ Login/password complexe
- ❌ Exposition Internet (jamais)
- ❌ HTTPS (localhost only, over-engineering)

**Use Case Principal :**
> *"Marcel ouvre le dashboard sur son laptop le matin pendant son café. Thomas le check sur son tablet en LAN si besoin. Aucun accès externe."*

#### Données Temps Réel

**Choix : Polling HTTP Simple**

**Spécifications :**
- **Méthode** : Polling HTTP vers backend API
- **Fréquence** : Auto-refresh toutes les 5-10 secondes
- **Pas de** : WebSockets, SSE (over-engineering)

**Justification :**
> *"La latence dashboard n'est pas critique. L'arbitrage se joue en millisecondes, le monitoring humain en minutes. Polling suffit amplement."*

#### Niveau de Détail Dashboard

**Design : One-Page Cockpit (Single Screen)**

**Sections Affichées :**

1. **Status Global**
   - État : RUNNING / PAUSED / SAFE MODE / ERROR
   - Uptime
   - Dernier heartbeat

2. **Derniers Trades** (5-10 lignes)
   - Timestamp
   - Pair
   - Montant
   - Profit net
   - Statut (SUCCESS / FAILED)

3. **P&L Agrégé**
   - Aujourd'hui
   - 7 derniers jours
   - 30 derniers jours
   - Graphique simple (Chart.js)

4. **Alertes Actives**
   - Incidents non-résolus
   - Warnings

5. **Config Active** (Read-Only)
   - Limites en cours
   - Mode dry-run ON/OFF
   - Balances maximales

**Pas de :**
- ❌ Pages multiples (tout sur un écran)
- ❌ Édition via UI (CLI only pour config)
- ❌ Logs streaming live (trop complexe, use `tail -f` pour debug)

---

### Considérations Transversales

#### Installation & Déploiement

**V1 (MVP) : Installation Manuelle**

```bash
# Installation V1
git clone https://github.com/user/bot-abritage.git
cd bot-abritage
python -m venv venv
source venv/bin/activate  # ou venv\Scripts\activate sur Windows
pip install -r requirements.txt
bot init
```

**V2 (Post-MVP) : Binary Standalone**
- PyInstaller (binary unique)
- Distribution : GitHub Releases

**Formats Exclus V1 :**
- ❌ Docker (trop opaque pour utilisateur débutant)
- ❌ npm/yarn (hors stack Python)
- ❌ pip install global (complexité gestion versions)

**Principe :**
> *"L'installation doit rester mentalement simple. Git clone + venv est transparent et debuggable."*

#### Dépendances Système

**Requirements Minimaux :**
- **Python** ≥ 3.11 (strict)
- **SQLite** (bundled avec Python, aucune install séparée)
- **Aucune dépendance native lourde** (pas de compilation C/C++)

**Bibliothèques Python Anticipées :**
- `requests` (API exchanges)
- `sqlite3` (standard library)
- `pyyaml` (config)
- `click` ou `typer` (CLI framework)
- Léger framework web (`flask` ou `fastapi` minimal)

**Contrainte Installation :**
> *"Si ça nécessite apt-get / brew / choco, c'est hors scope MVP. Pure Python only."*

#### Logs & Observabilité

**Architecture Logging (Non-Négociable) :**

**Format :**
- **Logs structurés JSON** (backend)
- **Logs plain text** (CLI output humain)

**Destinations :**
- **stdout/stderr** : Logs live
- **Fichiers locaux** : `~/.bot-abritage/logs/`
  - `bot.log` (rotation quotidienne)
  - `trades.log` (jamais rotation, archive fiscale)
  - `errors.log` (incidents uniquement)

**Niveaux :**
| Niveau | Usage |
|--------|-------|
| DEBUG | Détails internes (disabled par défaut) |
| INFO | Trades, état changes |
| WARN | Anomalies non-bloquantes |
| ERROR | Erreurs récupérables |
| CRITICAL | Erreurs nécessitant arrêt |

**Rotation :**
- Taille max : 100MB par fichier
- Rétention : 90 jours minimum (compliance fiscale)
- Compression : gzip après 7 jours

**Principe de Traçabilité :**
> *"Chaque euro doit être traçable. Logs = preuves forensics + conformité fiscale."*

**Exemples Logs Structurés :**
```json
{
  "timestamp": "2026-01-18T14:23:45.123Z",
  "level": "INFO",
  "event": "trade.executed",
  "trade_id": "abc123",
  "pair": "xDAI/USDT",
  "amount_usd": 95.50,
  "profit_net": 1.85,
  "exchange_src": "ascendex",
  "exchange_dst": "mtpelerin"
}
```

#### Récupération d'Erreurs & Restart

**Stratégie Auto-Restart (Stricte) :**

1. **Crash détecté** → Auto-restart
2. **Max N crashes consécutifs** (N=3 en 10 minutes) → **SAFE MODE**
3. **SAFE MODE** = Pause trading + Alerte utilisateur

**Définition SAFE MODE :**
- État : `PAUSED`
- Flag : `safe_mode: true` en DB
- Trading : **DÉSACTIVÉ** (aucune exécution)
- Monitoring : ACTIF (heartbeat, health checks)
- Sortie : Manuelle uniquement (`bot resume --confirm-safe`)

**Notifications (Événements Critiques Uniquement) :**

| Événement | Canal | Contenu |
|-----------|-------|---------|
| Crash | Telegram + Email | PID, timestamp, traceback |
| SAFE MODE activé | Telegram + Email | Raison, dernier trade, état balances |
| Incident critique | Telegram + Email | Type incident, montant impacté |

**Pas de :**
- ❌ Retry aveugle infini (dangereux financièrement)
- ❌ Auto-resume après SAFE MODE (intervention humaine requise)
- ❌ Notifications spam (uniquement événements critiques)

**Principe de Responsabilité Asymétrique :**
> *"En cas de doute, arrêter. L'humain décide, jamais le bot. Safe mode est un principe de précaution, pas un bug à contourner."*

---

### Conformité aux Principes de Design

Cette architecture technique respecte les 7 principes établis :

| Principe | Application Technique |
|----------|----------------------|
| **Edge d'Ignorance** | Logs exhaustifs, pas d'optimisation prématurée backend |
| **Set & Forget Conscient** | Limites hard-coded, SAFE MODE auto, notifications critiques only |
| **Traçabilité > Performance** | SQLite transactionnel, logs JSON structurés, aucune optimisation cache prématurée |
| **Compliance-Driven Design** | Logs fiscaux 90j, rotation préservation, exports CSV ready |
| **Anti-Optimisation Délibérée** | Polling simple (pas WebSockets), vanilla JS (pas React), SQLite (pas Postgres) |
| **Responsabilité Asymétrique** | SAFE MODE sans auto-resume, dry-run par défaut, confirmations destructives |
| **Bot comme Système de Discipline** | Config YAML = contrat, CLI = seule interface de contrôle, dashboard read-only |

---

### Validation Technique

**Critères de Validation Architecture :**

✅ **Testabilité :**
- CLI scriptable → tests automatisés faciles
- API HTTP → mocks et stubs triviaux
- SQLite → fixtures reproductibles

✅ **Debuggabilité :**
- Logs JSON parsables
- HTTP API curl-testable
- État persiste en DB queryable

✅ **Maintenabilité :**
- Vanilla JS (pas de framework churn)
- Python standard (pas de dépendances exotiques)
- Architecture simple (3 composants clairs)

✅ **Sécurité :**
- Localhost-only par défaut
- Token auth simple
- Pas d'exposition réseau

✅ **Scalabilité User #0 → Thomas :**
- Même architecture pour 1 ou 10 utilisateurs
- Pas de refonte requise
- Single-tenant assumé


## Project Scoping & Développement Phasé

### Philosophie MVP & Stratégie

**Approche MVP : Problem-Solving MVP (Séquentiel)**

**Principe Fondateur :**
> *"bot_Abritage ne peut pas être 'vendu' avant d'être 'cru'. La croyance ne peut venir que de User #0 (Marcel). Toute approche 'experience-first' avant validation viscérale est une fuite en avant."*

**Target MVP :**
- **User #0 uniquement** (Marcel, créateur)
- **Thomas n'est PAS un MVP target** → Thomas est un bénéficiaire post-validation
- **Beta ouverte** uniquement après validation User #0 complète

**Évaluation Complexité :**
- **Complexité technique** : Moyenne (stack simple, architecture claire)
- **Complexité cognitive & responsabilité** : Élevée (erreur = perte argent + confiance)
- **Justification** : Ce n'est pas difficile parce que la techno est dure, c'est difficile parce que l'erreur coûte de l'argent réel et de la confiance.

**Ressources Requises MVP :**
- 1 développeur (Marcel) en mode solo-founder
- Temps validation incompressible : **4-6 semaines calendaires** (inertie humaine de confiance)
- Budget capital test : ~$500-$1,000 pour validation réelle

---

### Phase 1 : MVP — Validation User #0

**Objectif Stratégique :**
Établir la confiance viscérale de User #0 (Marcel) dans le système d'automatisation.

**Définition de Succès MVP (Non-Négociable) :**

Critère absolu de sortie MVP :
> *"Marcel part 48h sans checker (ni logs, ni dashboard, ni exchange) et ne ressent pas d'anxiété active. Le P&L est secondaire. C'est LE rite de passage MVP → Beta."*

**Métriques Quantitatives Minimales :**
- **25-40 trades exécutés** avec succès
  - Dont **≥5 trades nocturnes** (00:00-07:00)
  - Dont **≥3 trades pendant indisponibilité humaine >6h**
- **4-6 semaines calendaires** (durée non-compressible, confiance humaine a une inertie)
- **Zéro perte inexpliquée** (Gate #1 respecté)
- **Zéro bug silencieux détecté** (Gate #2 respecté)

**Ce n'est pas le volume qui compte, c'est la répétition sans surprise.**

---

#### User Journey Supportée (MVP)

**User #0 uniquement** :
- Acte 1 : Pré-LIVE (installation, config manuelle YAML, dry-run extensif)
- Acte 2 : Premiers Trades (surveillance compulsive, validation technique)
- Acte 3 : Premières Angoisses (gestion silences, forensics logs)
- Acte 4 : Moment Pivot (~20-30 trades, confiance émerge)
- Acte 5 : **Décision de Partager** (événement 48h sans anxiété)

**Journeys Exclus MVP :**
- ❌ Thomas (utilisateur final) → Post-MVP
- ❌ Julien (beta tester) → Post-MVP
- ❌ Claire (observateur non-technique) → Hors scope V1

---

#### Capacités Must-Have MVP

**Pilier 1 : Exécution Automatique Sécurisée**

| Capacité | Scope MVP | Justification |
|----------|-----------|---------------|
| Détection opportunités arbitrage | Route #1 uniquement (xDai/USDT AscendEX↔Mt Pelerin) | Validation concept sur 1 route suffit |
| Exécution trades automatiques | CLI start + backend daemon | Core automation |
| Limites hard-coded | max_trades_per_day, max_amount, max_exposure | Sécurité financière |
| Emergency stop | CLI command + confirmation interactive | Contrôle humain ultime |
| Dry-run mode obligatoire | Flag explicite à désactiver manuellement | Principe de précaution |

**Pilier 2 : Détection Déterministe**

| Capacité | Scope MVP | Justification |
|----------|-----------|---------------|
| Logs JSON structurés | stdout + fichiers locaux | Audit trail complet |
| Persistance SQLite | Trades, state, balances, incidents | Traçabilité non-négociable |
| Balance tracking | Snapshot avant/après chaque trade | Détection pertes inexpliquées |
| Health checks | HTTP /health endpoint | Auto-pause si anomalie |
| Safe mode auto | Activation après N crashes (N=3) | Pause > action aveugle |

**Pilier 3 : Dry-Run Obligatoire**

| Capacité | Scope MVP | Justification |
|----------|-----------|---------------|
| Mode dry-run | Simulation complète sans exécution réelle | Validation avant LIVE |
| Validation pre-flight | Config checks, API connectivity, balances | Prévention erreurs config |
| Logs dry-run identiques | Même format que LIVE (flag dry_run: true) | Répétition mentale |

---

#### Features Manuelles Acceptables MVP

**Règle d'Or :**
> *"Tout ce qui est inconfortable mais compréhensible est acceptable. Tout ce qui est 'magique' est interdit."*

**Installation & Setup :**
- ✅ `git clone` + `venv` + `pip install` (souhaitable pour User #0)
- ✅ Édition manuelle YAML (le YAML est un outil de réflexion, pas un obstacle)
- ❌ Wizard interactif (over-engineering)
- ❌ Binary standalone (post-MVP)

**Configuration :**
- ✅ Édition fichier `~/.bot-abritage/config.yaml`
- ✅ Injection secrets via variables d'environnement
- ❌ UI web pour édition config (read-only dashboard uniquement)

**Monitoring :**
- ✅ Dashboard ultra-basique (1 page : status + derniers trades + P&L simple)
- ✅ `tail -f ~/.bot-abritage/logs/bot.log` pour live debugging
- ❌ Historique avancé avec filtres
- ❌ Multi-pages dashboard
- ❌ Alertes push sophistiquées

**Forensics & Debugging :**
- ✅ Logs JSON lisibles + `grep` / `jq` pour analyse
- ✅ Query SQLite direct (`sqlite3 ~/.bot-abritage/bot.db`)
- ❌ UI logs searchable
- ❌ Dashboards analytics complexes

**Notifications :**
- ✅ **Telegram uniquement** (événements critiques : crash, safe mode, incident)
- ❌ Email (post-MVP)
- ❌ Multi-canaux

---

#### Simplifications Techniques Autorisées MVP

Par rapport aux exigences définies à l'étape 7, voici les simplifications acceptables **sans violer les 3 piliers** :

| Composant | Specification Étape 7 | Simplification MVP | Rationale |
|-----------|------------------------|---------------------|-----------|
| **Dashboard** | 5 sections détaillées | 1 page simple (status + 5-10 derniers trades + P&L basique) | User #0 confortable CLI, dashboard = confort visuel |
| **Logs Rotation** | Rotation + compression gzip | Rotation simple par taille (100MB), pas de compression | Compression = nice-to-have |
| **Health Checks** | PID + DB heartbeat + HTTP | HTTP /health principal, PID/DB = bonus | Un mécanisme robuste suffit MVP |
| **Notifications** | Telegram + Email | Telegram uniquement | Un canal critique suffit |
| **Shell Completion** | Bash + Zsh | Pas MVP | Nice-to-have, User #0 peut vivre sans |

---

#### Non-Négociables MVP (LIGNE ROUGE)

Ces éléments **ne peuvent PAS être simplifiés** même pour MVP :

| Exigence | Justification | Conséquence si Absent |
|----------|---------------|----------------------|
| **Audit trail complet** | Compliance fiscale + forensics | Incapacité justifier trades, risque légal |
| **Safe mode** | Protection contre bugs récursifs | Pertes financières en boucle |
| **Pause > action** | Principe de précaution | Retry aveugle dangereux financièrement |
| **Configuration explicite** | Transparence décisions | "Magie noire" = confiance impossible |
| **Dry-run obligatoire** | Validation avant risque réel | Déploiement LIVE sans répétition = suicide |
| **Limites hard-coded** | Garde-fous financiers | Exposition illimitée = catastrophe |

---

### Phase 2 : Post-MVP — Généralisation & Beta Ouverte

**Timing :** Après validation User #0 (événement 48h sans anxiété + 25-40 trades)

**Objectif Stratégique :**
Prouver que bot_Abritage est un **framework mental & technique**, pas un script chanceux pour une route spécifique.

---

#### Priorité #1 Post-MVP : Architectural Proof (Route #2)

**Scope Précis :**
- **Abstraction du RouteEngine** (interface générique)
- **Route #1 refactorée** pour utiliser l'interface abstraite
- **Route #2 = stub/sandbox** (dummy, dry-run uniquement, pas de profit réel requis)

**Exemple Structure :**
```python
# Architecture cible Post-MVP
RouteEngine (abstraction)
 ├── RouteInterface
 ├── Route_xDAI_USDT (production, prouvée)
 └── Route_MATIC_USDC (stub, dry-run, preuve structurelle)
```

**Définition de Succès Route #2 :**
- ✅ Route #1 fonctionne via interface abstraite (refactoring réussi)
- ✅ Route #2 peut être instanciée et run en dry-run sans erreur
- ❌ Route #2 n'a PAS besoin d'être rentable
- ❌ Route #2 n'a PAS besoin d'être déployée en production

**Principe :**
> *"La preuve est structurelle, pas financière. On démontre l'extensibilité, pas la rentabilité multi-routes."*

---

#### User Journey Phase 2 : Thomas (Beta Tester)

**Transition MVP → Beta :**
- User #0 validation complète → Ouverture beta fermée
- **Thomas** (persona primaire) = premier beta tester
- Objectif : Valider expérience utilisateur end-to-end

**Nouvelles Capacités Requises :**

| Capacité | Justification | Différence vs MVP |
|----------|---------------|-------------------|
| **Onboarding guidé** | Thomas moins technique que Marcel | Wizard interactif optionnel |
| **Documentation utilisateur** | Thomas ne lit pas le code | README + guides step-by-step |
| **Support multi-config** | Thomas peut vouloir tester params différents | Profils config multiples |
| **Alertes intelligentes** | Thomas veut être notifié uniquement si critique | Filtrage niveau alertes |

---

#### Features Post-MVP (Phase 2)

**User Experience :**
- Wizard interactif `bot init --interactive`
- Documentation utilisateur (installation, configuration, troubleshooting)
- Dashboard amélioré (historique trades, filtres basiques)
- Email notifications (backup Telegram)

**Architecture :**
- Route #2 architectural proof (comme défini ci-dessus)
- Abstraction RouteEngine
- Configuration multi-profils (dev, staging, prod)

**Tooling :**
- Shell completion (Bash + Zsh)
- Export CSV automatique (conformité fiscale facilitée)
- Logs rotation avec compression

**Monitoring :**
- Health checks multiples (PID + DB heartbeat + HTTP)
- Dashboard : page historique avec filtres
- Métriques agrégées (ROI quotidien, hebdo, mensuel)

---

### Phase 3 : Expansion — Scalabilité & Nouvelles Routes

**Timing :** Après beta Thomas réussie (3+ mois post-MVP, ROI 10%+ confirmé)

**Objectif Stratégique :**
Transformer bot_Abritage en **plateforme multi-routes** avec communauté contributrice potentielle.

---

#### Features Expansion (Phase 3)

**Routes Additionnelles (Production) :**
- Route #2 : MATIC/USDC (ou autre pair) → **production ready**
- Route #3+ : Nouvelles opportunités arbitrage identifiées

**Multi-User (Optionnel) :**
- Support multi-utilisateurs sur même machine (isolation configs)
- Permissions filesystem strictes
- ⚠️ **Attention réglementaire** : reste usage personnel, pas SaaS

**Optimisations Avancées :**
- Performance monitoring (latency, slippage tracking)
- Backtesting framework (simulation historique)
- Strategy plugins (algorithmes détection custom)

**Distributions Alternatives :**
- Binary standalone (PyInstaller)
- Docker container (isolation environnement)
- Package PyPI (installation `pip install bot-abritage`)

**Compliance Avancée :**
- Export fiscal multi-juridictions
- Audit logs archivage long-terme (>90 jours)
- Reporting automatique P&L

---

### Stratégie de Mitigation des Risques

#### Risques Techniques

**Risque #1 : Intégrations API Exchanges Fragiles**
- **Impact** : Haute (blocage exécution trades)
- **Probabilité** : Moyenne (APIs externes, rate limits, breaking changes)
- **Mitigation MVP** :
  - Retry logic avec backoff exponentiel
  - Logs exhaustifs erreurs API
  - Safe mode auto si taux échec >20%
  - Circuit breaker pattern
- **Validation** : Dry-run extensif (>100 simulations) avant LIVE

**Risque #2 : Race Conditions État Distribué (CLI ↔ Backend)**
- **Impact** : Haute (corruption état, trades dupliqués)
- **Probabilité** : Moyenne (communication HTTP, concurrence)
- **Mitigation MVP** :
  - SQLite transactions ACID strictes
  - Locks exclusifs sur opérations critiques
  - Idempotence endpoints API
  - État backend = single source of truth
- **Validation** : Tests d'intégration avec commandes CLI concurrentes

**Risque #3 : Pertes Financières Inexpliquées (Gate #1)**
- **Impact** : Critique (confiance détruite)
- **Probabilité** : Faible (si audit trail complet)
- **Mitigation MVP** :
  - Balance snapshots avant/après chaque trade
  - Détection écarts >0.1% → pause auto
  - Logs immutables (append-only)
  - Reconciliation quotidienne balances
- **Validation** : Dry-run comparaison balances prévues vs observées

---

#### Risques Marché

**Risque #4 : Fenêtre Arbitrage Disparaît**
- **Impact** : Haute (produit inutile si pas d'opportunités)
- **Probabilité** : Faible court-terme, Moyenne long-terme (efficience marchés)
- **Mitigation** :
  - Diversification routes (Phase 2 : Route #2, Phase 3 : Routes multiples)
  - Monitoring spread temps réel
  - Alertes si opportunités <X/jour
- **Validation** : Données empiriques Marcel (tests manuels 1.2-2% profit observé)

**Risque #5 : Changements Réglementaires (MiCA EU)**
- **Impact** : Critique (blocage usage légal)
- **Probabilité** : Moyenne (MiCA adoption progressive 2025-2027)
- **Mitigation** :
  - Positionnement "outil automation", pas "produit fintech"
  - Pas de custody, pas de conseil financier
  - Export CSV compliance-ready dès MVP
  - Veille réglementaire continue
- **Validation** : Consultation juriste spécialisé crypto avant beta ouverte

---

#### Risques Ressources

**Risque #6 : Temps Validation User #0 Plus Long que Prévu**
- **Impact** : Moyenne (retard beta)
- **Probabilité** : Haute (confiance humaine = variable psychologique)
- **Mitigation** :
  - Accepter timeline 4-6 semaines incompressible
  - Ne pas "forcer" la confiance (contre-productif)
  - Metrics claires (25-40 trades minimum)
- **Plan B** : Si 6 semaines → toujours anxiété, analyser pourquoi (bug réel vs biais psychologique)

**Risque #7 : Solo-Founder Burnout**
- **Impact** : Critique (projet abandonné)
- **Probabilité** : Moyenne (complexité cognitive élevée)
- **Mitigation** :
  - Scope MVP minimal strict (pas de feature creep)
  - Accepter features manuelles (pas de perfectionnisme UI)
  - Pauses régulières (ne pas trader sa santé mentale)
- **Plan B** : Si burnout détecté, pause projet 2-4 semaines (capital test en pause)

---

### Périmètre Explicitement Exclu

**Hors Scope V1 (MVP + Post-MVP) :**

| Feature | Raison Exclusion | Peut Revenir Phase |
|---------|------------------|-------------------|
| **Multi-user / Multi-tenant** | Complexité architecture + risque réglementaire | Phase 3 (optionnel) |
| **SaaS / Cloud hosting** | Risques compliance (custody, data privacy) | Jamais (philosophie self-hosted) |
| **Mobile app native** | Over-engineering, dashboard web suffit | Phase 3 (optionnel) |
| **Stratégies AI/ML** | Violation principe "Edge d'Ignorance" | Jamais (anti-philosophie) |
| **Trading haute fréquence** | Hors positionnement (arbitrage lent OK) | Jamais (pas le métier) |
| **Conseil financier automatisé** | Réglementation prohibitive (AMF, MiCA) | Jamais (hors scope légal) |
| **Custody fonds utilisateurs** | Risque juridique majeur | Jamais (non-négociable) |
| **Optimisation algorithmes détection** | Anti-optimisation délibérée (principe #5) | Jamais (philosophie design) |

**Principe d'Exclusion :**
> *"Ce qui n'est pas dans le scope explicite est exclu par défaut. Toute addition doit justifier sa valeur vs son risque."*

---

### Roadmap Temporelle Indicative

**⚠️ Disclaimer :** Pas d'estimations temps figées (variables psychologiques User #0), mais séquence logique :

**Phase 1 : MVP — Validation User #0**
- Développement : ~4-8 semaines (solo-founder)
- Validation User #0 : **4-6 semaines incompressibles** (25-40 trades, confiance viscérale)
- **Milestone sortie** : Événement 48h sans anxiété

**Phase 2 : Post-MVP — Beta Ouverte**
- Architectural proof Route #2 : ~2-3 semaines
- Onboarding Thomas + améliorations UX : ~3-4 semaines
- Validation Thomas : ~3 mois (ROI 10%+ confirmé)
- **Milestone sortie** : Thomas augmente capital volontairement

**Phase 3 : Expansion — Plateforme Multi-Routes**
- Routes additionnelles production : variable (dépend opportunités marché)
- Features avancées : à prioriser selon feedback beta
- **Milestone sortie** : ≥3 routes production actives


## Exigences Fonctionnelles (Functional Requirements)

### 1. Configuration & Setup

**FR1:** User #0 peut installer bot_Abritage via git clone + venv + pip install sans dépendances système externes (hors Python ≥3.11)

**FR2:** User #0 peut initialiser la configuration via commande `bot init` générant fichier YAML de configuration

**FR3:** User #0 peut éditer manuellement le fichier de configuration YAML (`~/.bot-abritage/config.yaml`)

**FR4:** User #0 peut définir des limites de trading (max_trades_per_day, max_amount_per_trade_usd, max_total_exposure_usd)

**FR5:** User #0 peut injecter secrets API (clés exchanges) via variables d'environnement

**FR6:** Le système peut valider la configuration au démarrage (pre-flight checks : config valide, connectivité API, balances suffisantes)

**FR7:** User #0 peut override ponctuellement des paramètres config via arguments CLI

---

### 2. Trading Automation & Execution

**FR8:** Le système peut détecter automatiquement les opportunités d'arbitrage sur Route #1 (xDai/USDT entre AscendEX et Mt Pelerin)

**FR9:** Le système peut exécuter automatiquement des trades d'arbitrage lorsqu'une opportunité est détectée et que les limites ne sont pas atteintes

**FR10:** Le système peut appliquer strictement les limites configurées (quotidiennes, par trade, exposition totale)

**FR11:** Le système peut refuser automatiquement toute exécution qui violerait une limite configurée

**FR12:** Le système peut capturer les snapshots de balances avant et après chaque trade

**FR13:** Le système peut détecter automatiquement les pertes inexpliquées (écarts balances >0.1%) et se mettre en pause

**FR14:** User #0 peut lancer le système en mode dry-run (simulation complète sans exécution réelle)

**FR15:** Le système peut logger les trades dry-run avec le même format que les trades réels (flag `dry_run: true`)

**FR16:** User #0 peut désactiver explicitement le mode dry-run pour passer en LIVE

---

### 3. Monitoring & Observability

**FR17:** User #0 peut visualiser le status global du système via dashboard web (état RUNNING/PAUSED/SAFE/ERROR, uptime, dernier heartbeat)

**FR18:** User #0 peut consulter les 5-10 derniers trades via dashboard (timestamp, pair, montant, profit net, statut)

**FR19:** User #0 peut visualiser le P&L agrégé (aujourd'hui, 7 derniers jours, 30 derniers jours) via dashboard

**FR20:** User #0 peut visualiser les alertes actives et incidents non-résolus via dashboard

**FR21:** User #0 peut consulter la configuration active en mode read-only via dashboard

**FR22:** User #0 peut accéder au dashboard uniquement en localhost (http://127.0.0.1:PORT)

**FR23:** User #0 peut consulter les logs JSON structurés en temps réel via fichiers locaux (`~/.bot-abritage/logs/`)

**FR24:** User #0 peut analyser les logs avec outils standard (grep, jq, tail -f)

**FR25:** User #0 peut vérifier la santé du service via endpoint HTTP `/health`

**FR26:** User #0 peut consulter le statut complet du système via commande CLI `bot status`

**FR27:** User #0 peut consulter le statut au format JSON pour scripting via `bot status --json`

---

### 4. Control & Safety

**FR28:** User #0 peut démarrer le service backend via commande CLI `bot start`

**FR29:** User #0 peut arrêter immédiatement le trading via commande `bot emergency-stop` avec confirmation interactive

**FR30:** User #0 peut mettre en pause le trading (stop trades, monitoring actif) via commande `bot pause`

**FR31:** User #0 peut reprendre le trading après pause via commande `bot resume`

**FR32:** Le système peut se mettre automatiquement en SAFE MODE après N crashes consécutifs (N=3 en 10 minutes)

**FR33:** Le système en SAFE MODE peut désactiver complètement le trading tout en maintenant le monitoring actif

**FR34:** User #0 peut sortir manuellement du SAFE MODE uniquement via commande explicite `bot resume --confirm-safe`

**FR35:** Le système peut se mettre automatiquement en pause si health check échoue (last_heartbeat >60s)

**FR36:** Le système peut appliquer le principe "Pause > Action" (en cas de doute, arrêter plutôt que continuer)

---

### 5. Audit & Compliance

**FR37:** Le système peut persister de manière immutable tous les trades exécutés dans base de données SQLite locale

**FR38:** Le système peut persister l'état courant (RUNNING/PAUSED/SAFE), snapshots balances, checkpoints validés, incidents dans SQLite

**FR39:** User #0 peut consulter directement la base de données SQLite pour forensics (`sqlite3 ~/.bot-abritage/bot.db`)

**FR40:** Le système peut logger chaque événement significatif au format JSON structuré (timestamp, level, event, données contextuelles)

**FR41:** Le système peut séparer les logs par type (bot.log général, trades.log jamais rotation, errors.log incidents uniquement)

**FR42:** Le système peut appliquer rotation simple des logs par taille (100MB max, pas de compression MVP)

**FR43:** Le système peut conserver les logs minimum 90 jours (compliance fiscale)

**FR44:** User #0 peut exporter l'historique des trades au format CSV pour déclaration fiscale (Post-MVP)

**FR45:** Le système peut garantir la traçabilité complète de chaque euro (audit trail : balance avant → trade → balance après → reconciliation)

---

### 6. Notifications & Alerts

**FR46:** Le système peut notifier User #0 via Telegram en cas de crash du service (PID, timestamp, traceback)

**FR47:** Le système peut notifier User #0 via Telegram lorsque SAFE MODE est activé (raison, dernier trade, état balances)

**FR48:** Le système peut notifier User #0 via Telegram en cas d'incident critique (type incident, montant impacté si applicable)

**FR49:** Le système peut limiter les notifications aux événements critiques uniquement (pas de spam)

---

### 7. System Management

**FR50:** Le système peut tourner comme daemon local long-running (processus unique, non-distribué)

**FR51:** Le système peut redémarrer automatiquement après crash (max N=3 tentatives en 10 minutes avant SAFE MODE)

**FR52:** Le système peut persister son PID dans fichier local pour détection de crash

**FR53:** Le système peut mettre à jour un heartbeat toutes les 10 secondes en base de données

**FR54:** Le système peut communiquer avec le CLI via API HTTP local (localhost:PORT, authentification par token local)

**FR55:** Le système peut refuser toute connexion non-localhost (bind 127.0.0.1 uniquement, jamais 0.0.0.0)

**FR56:** User #0 peut authentifier ses requêtes CLI→Backend via token généré à l'installation (`~/.bot-abritage/token`)

---

### Post-MVP : Route Abstraction (Phase 2)

**FR57:** Le système peut supporter une abstraction générique RouteEngine permettant plusieurs routes d'arbitrage (Post-MVP)

**FR58:** Le système peut exécuter Route #1 (xDai/USDT) via interface abstraite RouteEngine (Post-MVP)

**FR59:** User #0 peut instancier Route #2 (stub/sandbox) en dry-run pour preuve structurelle (Post-MVP)

---

### Post-MVP : User Experience Thomas (Phase 2)

**FR60:** Thomas peut installer bot_Abritage via wizard interactif `bot init --interactive` (Post-MVP)

**FR61:** Thomas peut consulter la documentation utilisateur (installation, configuration, troubleshooting) (Post-MVP)

**FR62:** Thomas peut gérer plusieurs profils de configuration (dev, staging, prod) (Post-MVP)

**FR63:** Thomas peut consulter l'historique complet des trades avec filtres basiques via dashboard (Post-MVP)

**FR64:** Thomas peut recevoir des notifications Email en backup de Telegram (Post-MVP)

---

**Total : 64 Functional Requirements**
- **MVP (Phase 1) : FR1-FR56** (56 FRs)
- **Post-MVP (Phase 2) : FR57-FR64** (8 FRs)


## Exigences Non-Fonctionnelles (Non-Functional Requirements)

### Principe Directeur des NFRs

> *"bot_Abritage ne gagne PAS par la vitesse absolue, mais par la constance et la lisibilité. Les NFRs reflètent des seuils réalistes, pas du HFT."*

---

### 1. Performance

**Principe :** Suffisamment rapide, jamais pressé.

**NFR-PERF-1 : Latence Détection Opportunités**
- **Exigence** : Le système doit détecter une opportunité valide ≤5 secondes après apparition du spread mesuré
- **Cible idéale** : <2 secondes
- **Justification** : Les opportunités visées vivent des dizaines de secondes à plusieurs minutes. En dessous de 5s → aucune perte d'edge réelle.
- **Test** : Mesure timestamp spread vs timestamp détection système

**NFR-PERF-2 : Dashboard Response Time**
- **Chargement initial** : <2 secondes
- **Refresh auto** (5-10s interval) : Données visibles ≤1 seconde après fetch
- **Note** : Le dashboard est informatif, pas décisionnel. Aucune exigence temps réel strict.
- **Test** : Mesure time-to-interactive + latency refresh

**NFR-PERF-3 : Logging Non-Bloquant**
- **Exigence** : Le logging ne doit JAMAIS bloquer un trade
- **Implémentation requise** : Écriture logs async/bufferisée
- **Comportement en saturation disque** : Safe mode activé (pas de drop silencieux de logs)
- **Ordre de priorité absolue** :
  1. Trade correctness
  2. Logs completeness
  3. Performance
- **Test** : Vérifier qu'un trade s'exécute même si logs I/O lent (mock I/O lent)

**NFR-PERF-4 : API Exchanges Timeout**
- **Timeout par appel API** : 5 secondes maximum
- **Comportement si >5s** :
  - Abort call
  - Log WARN
- **Comportement si latence moyenne >3s sur N appels** : Pause route concernée
- **Principe** : Pas d'attente infinie, jamais.
- **Test** : Mock API avec délai >5s, vérifier timeout + abort

---

### 2. Security

**Principe :** Zéro fuite, zéro ambiguïté.

**NFR-SEC-1 : Stockage API Keys**
- **Méthode autorisée** : Variables d'environnement UNIQUEMENT
- **Interdit** :
  - ❌ Stockage en fichier config
  - ❌ Stockage en base de données
  - ❌ Apparition en logs
- **Chiffrement au repos** : Non requis si env vars utilisées
- **Isolation process** : Process user isolé obligatoire
- **Principe** : Simplicité > cryptographie maison.
- **Test** : Grep logs/DB/config files pour patterns API keys → aucun résultat

**NFR-SEC-2 : Authentification Dashboard**
- **Token** : Random ≥32 caractères, non prédictable
- **Génération** : À l'installation, stocké `~/.bot-abritage/token`
- **Expiration** : Pas d'expiration en MVP (rotation manuelle via CLI)
- **Note** : MVP = pas d'OAuth, pas de multi-users
- **Test** : Tester accès dashboard sans token → refusé (401)

**NFR-SEC-3 : Masquage Données Sensibles Logs**
- **Interdit en clair dans logs** :
  - ❌ API keys
  - ❌ Secrets/tokens
  - ❌ Balances complètes (ordres de grandeur acceptables)
- **IDs partiels** : Acceptés (ex: `trade_abc***xyz`)
- **Principe** : Logs = audit, pas exfiltration.
- **Test** : Audit logs pour patterns secrets → masqués

**NFR-SEC-4 : Isolation Réseau**
- **Bind** : Explicitement sur `127.0.0.1` uniquement
- **Comportement si tentative bind 0.0.0.0** : Refuser démarrage + log ERROR
- **Documentation** : Firewall local recommandé, aucun port public
- **Principe** : Sécurité par refus par défaut.
- **Test** : Tenter bind 0.0.0.0 → erreur + arrêt

---

### 3. Integration (APIs Exchanges & Notifications)

**Principe :** Tolérance aux systèmes imparfaits.

**NFR-INT-1 : Respect Rate Limits**
- **Exigence** : Respect strict des limites rate officielles (AscendEX, Mt Pelerin)
- **Comportement si rate limit hit** :
  - Pause 60 secondes
  - Log WARN
  - Reprise progressive
- **Principe** : Aucun contournement agressif.
- **Test** : Mock API returning 429 → vérifier pause 60s

**NFR-INT-2 : Gestion Échecs API**
- **Seuil safe mode** : >20% d'échecs sur fenêtre glissante
- **Retry policy** :
  - Max 2 retries
  - Backoff exponentiel : 1s → 3s → abandon
- **Principe** : Fail fast, fail visible.
- **Test** : Simuler taux échec 25% → safe mode activé

**NFR-INT-3 : Validation Schemas API**
- **Exigence** : Champs critiques responses vérifiés (schema validation)
- **Comportement champ manquant/inconnu** :
  - Abort trade
  - Log ERROR
  - Safe mode si répété
- **Principe** : Le bot ne devine jamais.
- **Test** : Mock API avec response malformée → trade aborté

**NFR-INT-4 : Fiabilité Notifications Telegram**
- **Usage** : Notifications critiques uniquement
- **Taux échec acceptable silencieux** : 0%
- **Comportement si Telegram down** :
  - Log ERROR
  - Aucune autre action MVP (pas de fallback email en MVP)
- **Note** : Telegram = confort, pas sécurité primaire.
- **Test** : Mock Telegram erreur → log ERROR, système continue

---

### 4. Reliability (Disponibilité & Uptime)

**Principe :** Toujours prévisible.

**NFR-REL-1 : Uptime Cible MVP**
- **Cible** : 99.0% uptime
- **Équivalent** : ~7 heures downtime/mois acceptable
- **Justification** :
  - Self-hosted (pas de SLA marketing)
  - Dépendant d'APIs tierces (hors contrôle)
- **Objectif** : Stabilité perçue, pas 5-nines enterprise
- **Test** : Mesure uptime sur période 30j → ≥99%

**NFR-REL-2 : MTTR (Mean Time To Recovery)**
- **Auto-restart après crash** : ≤30 secondes
- **Intervention humaine si safe mode** : ≤24 heures acceptable (pas de pager duty)
- **Principe** : Le bot sait s'arrêter proprement.
- **Test** : Kill process → mesure temps jusqu'à restart automatique

**NFR-REL-3 : Tolérance Perte Données**
- **Trades** : Tolérance zéro perte
- **Snapshots balances** : Avant/après chaque trade obligatoire
- **Persistance** : SQLite local, transactions ACID
- **Test** : Kill brutal process pendant trade → vérifier aucune perte données (recovery from DB)

---

### 5. Maintainability

**Principe :** Code qui survit à son auteur.

**NFR-MAINT-1 : Complexité Code**
- **Fonction** : ≤50 lignes cible (guideline, pas hard limit)
- **Cyclomatic complexity** : ≤10 par fonction critique
- **Principe** : Lisibilité > cleverness.
- **Test** : Analyse statique code (pylint, radon) → vérifier métriques

**NFR-MAINT-2 : Documentation Minimum MVP**
- **README** : Clair (installation, config, usage basique)
- **Docstrings** : Sur modules critiques (trading engine, API clients)
- **Commentaires inline** : Sur décisions non-évidentes uniquement
- **Principe** : Pas de documentation exhaustive, mais aucun "WTF?".
- **Test** : Code review checklist → docstrings présents sur modules critiques

**NFR-MAINT-3 : Debugging & Observabilité**
- **Outil principal** : Logs structurés JSON
- **Stack traces** : Complètes dans logs ERROR/CRITICAL
- **REPL live** : Pas requis MVP
- **Principe** : Logs suffisent pour forensics post-mortem.
- **Test** : Provoquer exception → vérifier stack trace complète en logs

---

### 6. Compliance (Réglementaire & Fiscal)

**Principe :** Être propre sans se mentir.

**NFR-COMP-1 : RGPD (Privacy by Default)**
- **Télémétrie** : ZÉRO télémétrie externe (confirmé)
- **Stockage données** : 100% local
- **Transmission externe** : Aucune donnée envoyée hors machine (sauf APIs trading nécessaires)
- **Principe** : Local-only par design.
- **Test** : Network monitoring → aucun call analytics/telemetry services

**NFR-COMP-2 : Audit Trail Fiscal**
- **Rétention logs** : ≥90 jours minimum
- **Export CSV** : Format requis avec champs :
  - Date/heure (ISO 8601)
  - Pair traded
  - Montant
  - Prix
  - Fees
  - Exchange source/destination
- **Justification** : Suffisant pour comptable humain + déclaration fiscale
- **Test** : Générer export CSV après 100 trades → vérifier tous champs présents

**NFR-COMP-3 : Positionnement MiCA EU**
- **Classification** : Outil d'automation (pas produit fintech)
- **Documentation requise** :
  - Disclaimer "Pas de conseil financier"
  - Disclaimer "Pas de custody fonds"
- **Obligations MiCA** : Aucune tant que :
  - Self-hosted (pas cloud service)
  - Non commercialisé comme service
- **Principe** : Compliance préventive par positionnement clair.
- **Test** : README contient disclaimers légaux clairs

---

### Résumé NFRs par Catégorie

| Catégorie | Nombre NFRs | Priorité Critique |
|-----------|-------------|-------------------|
| Performance | 4 | NFR-PERF-3 (logging non-bloquant) |
| Security | 4 | NFR-SEC-1 (API keys), NFR-SEC-4 (network isolation) |
| Integration | 4 | NFR-INT-2 (échecs API), NFR-INT-3 (validation schemas) |
| Reliability | 3 | NFR-REL-3 (zéro perte données trades) |
| Maintainability | 3 | NFR-MAINT-1 (complexité code) |
| Compliance | 3 | NFR-COMP-2 (audit fiscal) |

**Total : 21 NFRs mesurables**

---

### Catégories NFR Intentionnellement Exclues

Les catégories suivantes ne s'appliquent **pas** à bot_Abritage et sont donc exclues pour éviter le requirement bloat :

- **❌ Scalability** : Single-user, single-tenant, aucune croissance utilisateurs prévue
- **❌ Accessibility** : User #0 = dev technique, CLI-first, pas de public broad nécessitant WCAG
- **❌ Internationalization (i18n)** : Français uniquement, utilisateur unique
- **❌ Mobile Responsiveness** : Dashboard desktop localhost, pas de mobile app

**Principe d'Exclusion :**
> *"Documenter uniquement ce qui importe pour CE produit. Scalability et accessibility ne sont pas des axes de qualité pertinents pour un outil self-hosted single-user."*
