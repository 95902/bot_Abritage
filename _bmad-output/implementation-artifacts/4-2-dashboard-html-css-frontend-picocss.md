# Story 4.2: Dashboard HTML/CSS Frontend (PicoCSS)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want a web dashboard accessible at localhost,
So that I can visually monitor the bot without CLI commands.

## Acceptance Criteria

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

## Tasks / Subtasks

- [ ] Setup PicoCSS framework (AC: #1, #6)
  - [ ] Download PicoCSS v2.0+ (CDN or local)
  - [ ] Create web/static/ directory structure
  - [ ] Configure Chi router to serve static files
  - [ ] Create base HTML template structure
  - [ ] Verify PicoCSS loads correctly
  - [ ] Test responsive design basics

- [ ] Create dashboard HTML structure (AC: #2)
  - [ ] Create web/static/index.html
  - [ ] Design semantic HTML structure
  - [ ] Add header with title and mode badge
  - [ ] Create status section (bot state)
  - [ ] Create trades table section
  - [ ] Create P&L summary section
  - [ ] Create alerts banner section
  - [ ] Create control buttons section (Pause/Resume)
  - [ ] Add footer with version info

- [ ] Implement CSS semantic colors (AC: #6)
  - [ ] Define CSS variables for state colors
  - [ ] Green (#2ecc71): Bot actif, tout OK
  - [ ] Orange (#f39c12): Attention (API lente, warnings)
  - [ ] Rouge (#e74c3c): SAFE MODE, erreurs critiques
  - [ ] Gris (#95a5a6): Pause volontaire
  - [ ] Apply colors to status badge
  - [ ] Apply colors to alerts banner
  - [ ] Apply colors to buttons (semantic states)

- [ ] Create status badge component (AC: #2)
  - [ ] Design badge with dynamic color
  - [ ] Display bot state text (RUNNING/PAUSED/SAFE/ERROR)
  - [ ] Display uptime
  - [ ] Display last heartbeat timestamp
  - [ ] Add pulsing animation for RUNNING state
  - [ ] Add static styling for PAUSED/SAFE states

- [ ] Create mode badge component (AC: #5)
  - [ ] Design mode badge (dry-run/paper/live)
  - [ ] Color code: grey (dry-run), orange (paper), red (LIVE)
  - [ ] Add pulsing animation for LIVE mode
  - [ ] Position badge prominently in header
  - [ ] Update badge dynamically via JavaScript

- [ ] Create trades table component (AC: #2, #5)
  - [ ] Design responsive table (5 columns)
  - [ ] Columns: Timestamp, Pair, Amount, Profit, Status
  - [ ] Style table header
  - [ ] Style table rows (alternating colors)
  - [ ] Highlight positive/negative profits (green/red)
  - [ ] Add empty state message
  - [ ] Make table scrollable if >5 trades

- [ ] Create P&L summary component (AC: #2, #5)
  - [ ] Design three-column summary layout
  - [ ] Display: Today | 7 Days | 30 Days
  - [ ] Format values as currency ($X.XX)
  - [ ] Color positive profits green, negative red
  - [ ] Add empty state message ($0.00)
  - [ ] Add tooltips for clarity

- [ ] Create alerts banner component (AC: #2)
  - [ ] Design prominent alert banner (top of page)
  - [ ] Display active alerts with severity colors
  - [ ] Show incident type, message, timestamp
  - [ ] Add dismiss button (if applicable)
  - [ ] Hide banner when no active alerts
  - [ ] Support multiple alert types (error/warning/info)

- [ ] Create control buttons (AC: #4)
  - [ ] Create PAUSE button (orange)
  - [ ] Create RESUME button (green)
  - [ ] Create EMERGENCY STOP button (red, confirmation required)
  - [ ] Disable buttons based on current state
  - [ ] Add loading state during API calls
  - [ ] Show success/error feedback after action

- [ ] Implement JavaScript auto-refresh (AC: #3)
  - [ ] Create fetchStatus() function
  - [ ] Fetch /api/status every 10 seconds
  - [ ] Update status badge dynamically
  - [ ] Update uptime and heartbeat
  - [ ] Handle fetch errors gracefully
  - [ ] Show "Connection lost" banner if API unreachable

- [ ] Implement JavaScript trades fetching (AC: #3)
  - [ ] Create fetchTrades() function
  - [ ] Fetch /api/trades?limit=5 every 10 seconds
  - [ ] Update trades table dynamically
  - [ ] Handle empty trades array gracefully
  - [ ] Preserve table scroll position
  - [ ] Animate new trade additions

- [ ] Implement JavaScript P&L fetching (AC: #3)
  - [ ] Create fetchPnL() function
  - [ ] Fetch /api/pnl?period=all
  - [ ] Update P&L summary dynamically
  - [ ] Handle zero P&L gracefully
  - [ ] Format currency values correctly
  - [ ] Animate profit value changes

- [ ] Implement JavaScript alerts fetching (AC: #3)
  - [ ] Create fetchAlerts() function
  - [ ] Fetch /api/alerts every 10 seconds
  - [ ] Update alerts banner dynamically
  - [ ] Handle no alerts gracefully (hide banner)
  - [ ] Show/hide banner based on alert presence
  - [ ] Support alert dismissal (if applicable)

- [ ] Implement control button actions (AC: #4)
  - [ ] Create pauseBot() function
  - [ ] Send POST /api/pause with auth token
  - [ ] Create resumeBot() function
  - [ ] Send POST /api/resume with auth token
  - [ ] Create emergencyStop() function
  - [ ] Show confirmation modal before emergency stop
  - [ ] Handle API errors (show error message)
  - [ ] Update UI immediately after successful action

- [ ] Implement authentication token handling
  - [ ] Load auth token from localStorage
  - [ ] Include X-Bot-Auth-Token header in all API requests
  - [ ] Handle 401 Unauthorized errors
  - [ ] Redirect to login page if token invalid (future)
  - [ ] Show "Authentication required" message

- [ ] Create empty state handling (AC: #5)
  - [ ] Design empty state for trades table
  - [ ] Message: "No trades yet - bot ready to execute when opportunities detected"
  - [ ] Design empty state for P&L summary
  - [ ] Message: "Start trading to see profit/loss"
  - [ ] Design empty state for alerts banner
  - [ ] Hide alerts banner when no alerts
  - [ ] Test empty states with no data

- [ ] Implement LIVE mode warning banner (AC: #5)
  - [ ] Create warning banner component
  - [ ] Message: "LIVE MODE Active - Real Trading Enabled"
  - [ ] Red background, prominent position
  - [ ] Show only when mode === "live"
  - [ ] Hide when mode !== "live"
  - [ ] Add emergency stop button in banner

- [ ] Implement accessibility features (AC: #7)
  - [ ] Add ARIA labels to all interactive elements
  - [ ] Ensure keyboard navigation works (Tab, Enter, Escape)
  - [ ] Test with screen reader (NVDA/JAWS)
  - [ ] Verify color contrast ≥4.5:1 (WCAG AA)
  - [ ] Add focus indicators for keyboard navigation
  - [ ] Test with keyboard-only navigation

- [ ] Implement progressive disclosure (AC: #8)
  - [ ] Use <details>/<summary> for trade details
  - [ ] Expand trade to show full JSON on click
  - [ ] Use <details>/<summary> for config display
  - [ ] Expand config to show all parameters
  - [ ] Collapse by default (minimize clutter)

- [ ] Create CSS layout and responsive design (AC: #7)
  - [ ] Desktop-first layout (1280x720+ optimal)
  - [ ] Grid layout for main sections
  - [ ] Flexbox for button groups
  - [ ] Mobile optional (basic responsive)
  - [ ] Test on 1920x1080, 1366x768, 1280x720
  - [ ] Ensure readability on all resolutions

- [ ] Implement performance optimizations (AC: #1)
  - [ ] Minimize HTTP requests (bundle CSS/JS)
  - [ ] Use efficient DOM updates (only changed elements)
  - [ ] Debounce auto-refresh if tab not visible
  - [ ] Lazy load non-critical content
  - [ ] Target <2s initial load time
  - [ ] Target <1s refresh latency

- [ ] Create comprehensive unit tests (JavaScript)
  - [ ] Test fetchStatus() function
  - [ ] Test fetchTrades() function
  - [ ] Test fetchPnL() function
  - [ ] Test fetchAlerts() function
  - [ ] Test pauseBot() action
  - [ ] Test resumeBot() action
  - [ ] Test emergencyStop() action
  - [ ] Test empty state rendering
  - [ ] Test error handling

- [ ] Create integration tests (full dashboard)
  - [ ] Test dashboard loads in <2s
  - [ ] Test auto-refresh every 10s
  - [ ] Test control button actions (pause/resume)
  - [ ] Test empty state display
  - [ ] Test LIVE mode warning banner
  - [ ] Test authentication token handling
  - [ ] Test error states (API unreachable)

- [ ] Create Chi HTTP routes for dashboard
  - [ ] GET / → serve index.html
  - [ ] GET /static/* → serve static assets (CSS/JS)
  - [ ] Add authentication middleware
  - [ ] Verify localhost-only binding (127.0.0.1)
  - [ ] Test routes with curl/Postman

- [ ] Update documentation
  - [ ] Document dashboard features
  - [ ] Document color coding system
  - [ ] Document keyboard shortcuts
  - [ ] Document empty state handling
  - [ ] Add screenshots to README
  - [ ] Create troubleshooting guide

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements the dashboard frontend:
- **FR17:** Visualiser status global système via dashboard web
- **FR18:** Consulter 5-10 derniers trades via dashboard
- **FR19:** Visualiser P&L agrégé (aujourd'hui, 7j, 30j)
- **FR20:** Visualiser alertes actives et incidents
- **FR21:** Consulter configuration active (read-only)
- **FR22:** Dashboard localhost uniquement (http://127.0.0.1:PORT)
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s
- **UX-1 to UX-12:** Dashboard design philosophy and components

See: `_bmad-output/planning-artifacts/epics.md` lines 1039-1130 for Epic 4 Story 4.2 details.
See: `_bmad-output/planning-artifacts/ux-design-specification.md` for detailed UX requirements.

### PicoCSS Integration

**Why PicoCSS:**
- Minimal, classless CSS framework (~10KB)
- Semantic HTML with automatic styling
- No class pollution (`class="btn btn-primary btn-lg"`)
- Clean, modern design out-of-the-box
- Excellent typography and spacing

**Setup:**

```html
<!-- web/static/index.html -->
<!DOCTYPE html>
<html lang="fr" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bot_Abritage Dashboard</title>

    <!-- PicoCSS v2.0+ via CDN -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">

    <!-- Custom CSS for semantic colors and components -->
    <link rel="stylesheet" href="/static/dashboard.css">
</head>
<body>
    <!-- Dashboard content -->
</body>
</html>
```

### CSS Semantic Colors

**Define CSS Variables (web/static/dashboard.css):**

```css
/* web/static/dashboard.css */

/* Semantic Colors - UX Design Specification */
:root {
    /* Bot State Colors */
    --color-running: #2ecc71;     /* Vert: Bot actif, tout OK */
    --color-warning: #f39c12;     /* Orange: Attention (API lente) */
    --color-safe-mode: #e74c3c;   /* Rouge: SAFE MODE, erreurs critiques */
    --color-paused: #95a5a6;      /* Gris: Pause volontaire */

    /* Mode Colors */
    --color-dry-run: #95a5a6;     /* Gris: Mode simulation */
    --color-paper: #f39c12;       /* Orange: Mode paper trading */
    --color-live: #e74c3c;        /* Rouge: Mode LIVE (real trades) */

    /* Profit/Loss Colors */
    --color-profit: #27ae60;      /* Vert foncé: Profit positif */
    --color-loss: #c0392b;        /* Rouge foncé: Perte */

    /* Neutral Colors */
    --color-neutral: #ecf0f1;     /* Gris clair: Background */
    --color-text: #2c3e50;        /* Gris très foncé: Text */
    --color-border: #bdc3c7;      /* Gris moyen: Borders */

    /* Spacing */
    --spacing-xs: 0.25rem;
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --spacing-xl: 2rem;

    /* Typography */
    --font-mono: 'Monaco', 'Courier New', monospace;
}

/* Dark mode support (optional) */
[data-theme="dark"] {
    --color-neutral: #34495e;
    --color-text: #ecf0f1;
    --color-border: #7f8c8d;
}
```

### Dashboard HTML Structure

**Complete HTML Template:**

```html
<!-- web/static/index.html -->
<!DOCTYPE html>
<html lang="fr" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>bot_Abritage Dashboard</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
    <link rel="stylesheet" href="/static/dashboard.css">
</head>
<body>
    <main class="container">
        <!-- Header -->
        <header>
            <hgroup>
                <h1>
                    bot_Abritage Dashboard
                    <span id="modeBadge" class="badge badge-mode dry-run">DRY-RUN</span>
                </h1>
                <p>Arbitrage automatisé xDai/USDT - Route #1</p>
            </hgroup>
        </header>

        <!-- LIVE Mode Warning Banner -->
        <div id="liveWarningBanner" class="alert alert-critical" style="display: none;">
            <h4>⚠️ LIVE MODE Active - Real Trading Enabled</h4>
            <p>
                <strong>Real funds are at risk.</strong> All trades are executed on exchanges.
                Monitor closely and use emergency stop if needed.
            </p>
            <button id="emergencyStopBtn" class="btn btn-danger">🚨 Emergency Stop</button>
        </div>

        <!-- Active Alerts Banner -->
        <div id="alertsBanner" style="display: none;">
            <!-- Alerts populated dynamically -->
        </div>

        <!-- Status Section -->
        <section class="status-section">
            <h2>Status Global</h2>
            <div class="status-grid">
                <div class="status-card">
                    <div class="status-badge-container">
                        <span id="statusBadge" class="badge badge-status running">RUNNING</span>
                    </div>
                    <div class="status-info">
                        <p><strong>Uptime:</strong> <span id="uptime">--</span></p>
                        <p><strong>Last Heartbeat:</strong> <span id="lastHeartbeat">--</span></p>
                        <p><strong>Trades Today:</strong> <span id="tradesToday">0</span></p>
                    </div>
                </div>

                <!-- Control Buttons -->
                <div class="control-buttons">
                    <button id="pauseBtn" class="btn btn-warning">⏸ Pause Trading</button>
                    <button id="resumeBtn" class="btn btn-success" disabled>▶️ Resume Trading</button>
                </div>
            </div>
        </section>

        <!-- P&L Summary Section -->
        <section class="pnl-section">
            <h2>Profit & Loss Summary</h2>
            <div id="pnlSummary" class="pnl-grid">
                <div class="pnl-card">
                    <h3>Aujourd'hui</h3>
                    <p class="pnl-value" id="pnlToday">$0.00</p>
                </div>
                <div class="pnl-card">
                    <h3>7 Derniers Jours</h3>
                    <p class="pnl-value" id="pnl7days">$0.00</p>
                </div>
                <div class="pnl-card">
                    <h3>30 Derniers Jours</h3>
                    <p class="pnl-value" id="pnl30days">$0.00</p>
                </div>
            </div>
            <div id="pnlEmptyState" class="empty-state" style="display: none;">
                <p>Start trading to see profit/loss</p>
            </div>
        </section>

        <!-- Recent Trades Section -->
        <section class="trades-section">
            <h2>Recent Trades (Last 5)</h2>
            <div id="tradesTable">
                <table>
                    <thead>
                        <tr>
                            <th>Timestamp</th>
                            <th>Pair</th>
                            <th>Amount</th>
                            <th>Profit Net</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody id="tradesTableBody">
                        <!-- Trades populated dynamically -->
                    </tbody>
                </table>
            </div>
            <div id="tradesEmptyState" class="empty-state" style="display: none;">
                <p>No trades yet - bot ready to execute when opportunities detected</p>
            </div>
        </section>

        <!-- Configuration Section (Progressive Disclosure) -->
        <section class="config-section">
            <details>
                <summary>Configuration Active (Read-Only)</summary>
                <div id="configDisplay">
                    <pre id="configContent">Loading configuration...</pre>
                </div>
            </details>
        </section>

        <!-- Footer -->
        <footer>
            <p>
                bot_Abritage v1.0.0 |
                <a href="https://github.com/marcel/bot_Abritage" target="_blank">GitHub</a> |
                Dashboard refresh: <span id="lastRefresh">--</span>
            </p>
        </footer>
    </main>

    <!-- JavaScript -->
    <script src="/static/dashboard.js"></script>
</body>
</html>
```

### CSS Styling

**Complete CSS (web/static/dashboard.css):**

```css
/* web/static/dashboard.css */

/* ========================================
   CSS Variables - Semantic Colors
   ======================================== */
:root {
    --color-running: #2ecc71;
    --color-warning: #f39c12;
    --color-safe-mode: #e74c3c;
    --color-paused: #95a5a6;
    --color-dry-run: #95a5a6;
    --color-paper: #f39c12;
    --color-live: #e74c3c;
    --color-profit: #27ae60;
    --color-loss: #c0392b;
    --color-neutral: #ecf0f1;
    --color-text: #2c3e50;
    --color-border: #bdc3c7;
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --font-mono: 'Monaco', 'Courier New', monospace;
}

/* ========================================
   Global Styles
   ======================================== */
body {
    font-family: system-ui, -apple-system, sans-serif;
    background-color: var(--color-neutral);
    color: var(--color-text);
    line-height: 1.6;
}

main.container {
    max-width: 1280px;
    margin: 0 auto;
    padding: var(--spacing-lg);
}

/* ========================================
   Header
   ======================================== */
header hgroup h1 {
    display: flex;
    align-items: center;
    gap: var(--spacing-md);
}

/* ========================================
   Badges
   ======================================== */
.badge {
    display: inline-block;
    padding: 0.4rem 0.8rem;
    border-radius: 4px;
    font-size: 0.85rem;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

/* Mode Badges */
.badge-mode.dry-run {
    background-color: var(--color-dry-run);
    color: white;
}

.badge-mode.paper {
    background-color: var(--color-paper);
    color: white;
}

.badge-mode.live {
    background-color: var(--color-live);
    color: white;
    animation: pulse-live 2s infinite;
}

@keyframes pulse-live {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.7; }
}

/* Status Badges */
.badge-status.running {
    background-color: var(--color-running);
    color: white;
    animation: pulse-running 3s infinite;
}

.badge-status.paused {
    background-color: var(--color-paused);
    color: white;
}

.badge-status.safe {
    background-color: var(--color-safe-mode);
    color: white;
}

.badge-status.error {
    background-color: var(--color-safe-mode);
    color: white;
    animation: pulse-error 1s infinite;
}

@keyframes pulse-running {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

@keyframes pulse-error {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

/* ========================================
   Alerts & Warnings
   ======================================== */
.alert {
    padding: var(--spacing-md);
    border-radius: 4px;
    margin-bottom: var(--spacing-lg);
    border-left: 4px solid;
}

.alert-critical {
    background-color: #fdecea;
    border-left-color: var(--color-safe-mode);
    color: var(--color-text);
}

.alert-warning {
    background-color: #fef9e7;
    border-left-color: var(--color-warning);
}

.alert-info {
    background-color: #ebf5fb;
    border-left-color: #3498db;
}

.alert h4 {
    margin-top: 0;
    color: var(--color-safe-mode);
}

/* ========================================
   Status Section
   ======================================== */
.status-section {
    margin-bottom: var(--spacing-lg);
}

.status-grid {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: var(--spacing-md);
}

.status-card {
    background: white;
    padding: var(--spacing-md);
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.status-badge-container {
    margin-bottom: var(--spacing-md);
}

.status-info p {
    margin: var(--spacing-sm) 0;
}

/* ========================================
   Control Buttons
   ======================================== */
.control-buttons {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-sm);
}

.btn {
    padding: 0.75rem 1.25rem;
    border: none;
    border-radius: 4px;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.btn-success {
    background-color: var(--color-running);
    color: white;
}

.btn-success:hover:not(:disabled) {
    background-color: #27ae60;
}

.btn-warning {
    background-color: var(--color-warning);
    color: white;
}

.btn-warning:hover:not(:disabled) {
    background-color: #e67e22;
}

.btn-danger {
    background-color: var(--color-safe-mode);
    color: white;
}

.btn-danger:hover:not(:disabled) {
    background-color: #c0392b;
}

/* ========================================
   P&L Summary Section
   ======================================== */
.pnl-section {
    margin-bottom: var(--spacing-lg);
}

.pnl-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--spacing-md);
}

.pnl-card {
    background: white;
    padding: var(--spacing-md);
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    text-align: center;
}

.pnl-card h3 {
    font-size: 1rem;
    margin-bottom: var(--spacing-sm);
    color: #7f8c8d;
}

.pnl-value {
    font-size: 2rem;
    font-weight: bold;
    font-family: var(--font-mono);
    margin: 0;
}

.pnl-value.positive {
    color: var(--color-profit);
}

.pnl-value.negative {
    color: var(--color-loss);
}

.pnl-value.neutral {
    color: var(--color-text);
}

/* ========================================
   Trades Section
   ======================================== */
.trades-section {
    margin-bottom: var(--spacing-lg);
}

#tradesTable table {
    width: 100%;
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

#tradesTable thead {
    background-color: var(--color-neutral);
}

#tradesTable th {
    padding: var(--spacing-md);
    text-align: left;
    font-weight: bold;
}

#tradesTable td {
    padding: var(--spacing-md);
    border-top: 1px solid var(--color-border);
}

#tradesTable tbody tr:hover {
    background-color: #f8f9fa;
}

.trade-profit.positive {
    color: var(--color-profit);
    font-weight: bold;
}

.trade-profit.negative {
    color: var(--color-loss);
    font-weight: bold;
}

.trade-status {
    padding: 0.25rem 0.5rem;
    border-radius: 3px;
    font-size: 0.75rem;
    font-weight: bold;
    text-transform: uppercase;
}

.trade-status.completed {
    background-color: #d5f4e6;
    color: #27ae60;
}

.trade-status.failed {
    background-color: #fadbd8;
    color: #c0392b;
}

.trade-status.simulated {
    background-color: #e8eaed;
    color: #7f8c8d;
}

/* ========================================
   Empty States
   ======================================== */
.empty-state {
    background: white;
    padding: var(--spacing-xl);
    border-radius: 8px;
    text-align: center;
    color: #7f8c8d;
    font-style: italic;
}

/* ========================================
   Configuration Section
   ======================================== */
.config-section details {
    background: white;
    padding: var(--spacing-md);
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    margin-bottom: var(--spacing-lg);
}

.config-section summary {
    cursor: pointer;
    font-weight: bold;
    padding: var(--spacing-sm);
}

.config-section summary:hover {
    color: var(--color-warning);
}

#configContent {
    background-color: #f8f9fa;
    padding: var(--spacing-md);
    border-radius: 4px;
    overflow-x: auto;
    font-family: var(--font-mono);
    font-size: 0.875rem;
}

/* ========================================
   Footer
   ======================================== */
footer {
    text-align: center;
    padding: var(--spacing-lg) 0;
    color: #7f8c8d;
    font-size: 0.875rem;
}

footer a {
    color: var(--color-warning);
    text-decoration: none;
}

footer a:hover {
    text-decoration: underline;
}

/* ========================================
   Responsive Design
   ======================================== */
@media (max-width: 1024px) {
    .status-grid {
        grid-template-columns: 1fr;
    }

    .pnl-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 768px) {
    main.container {
        padding: var(--spacing-md);
    }

    #tradesTable {
        overflow-x: auto;
    }

    .badge-mode {
        display: block;
        margin-top: var(--spacing-sm);
    }
}

/* ========================================
   Accessibility
   ======================================== */
/* Focus indicators for keyboard navigation */
button:focus,
a:focus,
summary:focus {
    outline: 3px solid var(--color-warning);
    outline-offset: 2px;
}

/* Screen reader only content */
.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}
```

### JavaScript Implementation

**Complete JavaScript (web/static/dashboard.js):**

```javascript
// web/static/dashboard.js

// ========================================
// Global Configuration
// ========================================
const API_BASE_URL = 'http://127.0.0.1:8080';
const REFRESH_INTERVAL_MS = 10000; // 10 seconds
const AUTH_TOKEN_KEY = 'bot_auth_token';

// ========================================
// Authentication
// ========================================
function getAuthToken() {
    // Try localStorage first
    let token = localStorage.getItem(AUTH_TOKEN_KEY);

    // If not found, try to read from cookie (fallback)
    if (!token) {
        const cookies = document.cookie.split(';');
        for (let cookie of cookies) {
            const [key, value] = cookie.trim().split('=');
            if (key === AUTH_TOKEN_KEY) {
                token = value;
                break;
            }
        }
    }

    return token;
}

function setAuthToken(token) {
    localStorage.setItem(AUTH_TOKEN_KEY, token);
}

// ========================================
// API Fetch Helper
// ========================================
async function apiFetch(endpoint, options = {}) {
    const token = getAuthToken();

    const headers = {
        'Content-Type': 'application/json',
        ...(options.headers || {}),
    };

    if (token) {
        headers['X-Bot-Auth-Token'] = token;
    }

    try {
        const response = await fetch(`${API_BASE_URL}${endpoint}`, {
            ...options,
            headers,
        });

        if (response.status === 401) {
            console.error('Authentication failed - invalid token');
            showError('Authentication required. Please restart the bot.');
            return null;
        }

        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }

        return await response.json();
    } catch (error) {
        console.error(`API fetch error (${endpoint}):`, error);
        showError(`Connection error: ${error.message}`);
        return null;
    }
}

// ========================================
// Status Fetching
// ========================================
async function fetchStatus() {
    const data = await apiFetch('/api/status');

    if (!data) {
        updateStatusBadge('error', 'ERROR');
        return;
    }

    // Update status badge
    updateStatusBadge(data.state.toLowerCase(), data.state);

    // Update mode badge
    updateModeBadge(data.mode);

    // Update status info
    document.getElementById('uptime').textContent = formatUptime(data.uptime_seconds);
    document.getElementById('lastHeartbeat').textContent = formatTimestamp(data.last_heartbeat);
    document.getElementById('tradesToday').textContent = data.trades_today || 0;

    // Update control buttons
    updateControlButtons(data.state);

    // Update LIVE warning banner
    updateLiveWarningBanner(data.mode);

    // Update last refresh timestamp
    document.getElementById('lastRefresh').textContent = new Date().toLocaleTimeString('fr-FR');
}

function updateStatusBadge(state, text) {
    const badge = document.getElementById('statusBadge');
    badge.className = `badge badge-status ${state}`;
    badge.textContent = text;
}

function updateModeBadge(mode) {
    const badge = document.getElementById('modeBadge');
    const modeText = mode.toUpperCase().replace('-', '-');
    badge.className = `badge badge-mode ${mode}`;
    badge.textContent = modeText;
}

function updateControlButtons(state) {
    const pauseBtn = document.getElementById('pauseBtn');
    const resumeBtn = document.getElementById('resumeBtn');

    if (state === 'RUNNING') {
        pauseBtn.disabled = false;
        resumeBtn.disabled = true;
    } else if (state === 'PAUSED') {
        pauseBtn.disabled = true;
        resumeBtn.disabled = false;
    } else {
        // SAFE or ERROR state - disable both
        pauseBtn.disabled = true;
        resumeBtn.disabled = true;
    }
}

function updateLiveWarningBanner(mode) {
    const banner = document.getElementById('liveWarningBanner');
    if (mode === 'live') {
        banner.style.display = 'block';
    } else {
        banner.style.display = 'none';
    }
}

// ========================================
// Trades Fetching
// ========================================
async function fetchTrades() {
    const data = await apiFetch('/api/trades?limit=5');

    if (!data) {
        return;
    }

    const tbody = document.getElementById('tradesTableBody');
    const emptyState = document.getElementById('tradesEmptyState');
    const tradesTable = document.getElementById('tradesTable');

    // Handle empty state
    if (!data.trades || data.trades.length === 0) {
        tradesTable.style.display = 'none';
        emptyState.style.display = 'block';
        return;
    }

    // Show table, hide empty state
    tradesTable.style.display = 'block';
    emptyState.style.display = 'none';

    // Clear existing rows
    tbody.innerHTML = '';

    // Populate trades
    data.trades.forEach(trade => {
        const row = document.createElement('tr');

        // Timestamp
        const tdTimestamp = document.createElement('td');
        tdTimestamp.textContent = formatTimestamp(trade.timestamp);
        row.appendChild(tdTimestamp);

        // Pair
        const tdPair = document.createElement('td');
        tdPair.textContent = trade.pair || '--';
        row.appendChild(tdPair);

        // Amount
        const tdAmount = document.createElement('td');
        tdAmount.textContent = formatCurrency(trade.amount_usd || 0);
        row.appendChild(tdAmount);

        // Profit (colored)
        const tdProfit = document.createElement('td');
        const profit = trade.profit_net || 0;
        tdProfit.textContent = formatCurrency(profit);
        tdProfit.className = profit > 0 ? 'trade-profit positive' : profit < 0 ? 'trade-profit negative' : '';
        row.appendChild(tdProfit);

        // Status
        const tdStatus = document.createElement('td');
        const statusSpan = document.createElement('span');
        statusSpan.className = `trade-status ${trade.status?.toLowerCase() || 'unknown'}`;
        statusSpan.textContent = trade.status || 'UNKNOWN';
        tdStatus.appendChild(statusSpan);
        row.appendChild(tdStatus);

        tbody.appendChild(row);
    });
}

// ========================================
// P&L Fetching
// ========================================
async function fetchPnL() {
    const data = await apiFetch('/api/pnl?period=all');

    if (!data) {
        return;
    }

    const pnlToday = data.today || 0;
    const pnl7days = data['7days'] || 0;
    const pnl30days = data['30days'] || 0;

    // Update P&L values
    updatePnLValue('pnlToday', pnlToday);
    updatePnLValue('pnl7days', pnl7days);
    updatePnLValue('pnl30days', pnl30days);

    // Handle empty state
    const emptyState = document.getElementById('pnlEmptyState');
    const pnlSummary = document.getElementById('pnlSummary');

    if (pnlToday === 0 && pnl7days === 0 && pnl30days === 0) {
        pnlSummary.style.display = 'none';
        emptyState.style.display = 'block';
    } else {
        pnlSummary.style.display = 'grid';
        emptyState.style.display = 'none';
    }
}

function updatePnLValue(elementId, value) {
    const element = document.getElementById(elementId);
    element.textContent = formatCurrency(value);

    // Apply color class
    if (value > 0) {
        element.className = 'pnl-value positive';
    } else if (value < 0) {
        element.className = 'pnl-value negative';
    } else {
        element.className = 'pnl-value neutral';
    }
}

// ========================================
// Alerts Fetching
// ========================================
async function fetchAlerts() {
    const data = await apiFetch('/api/alerts');

    if (!data) {
        return;
    }

    const banner = document.getElementById('alertsBanner');

    // Handle no alerts
    if (!data.alerts || data.alerts.length === 0) {
        banner.style.display = 'none';
        return;
    }

    // Show alerts
    banner.style.display = 'block';
    banner.innerHTML = '';

    data.alerts.forEach(alert => {
        const alertDiv = document.createElement('div');
        alertDiv.className = `alert alert-${alert.severity || 'warning'}`;

        const title = document.createElement('h4');
        title.textContent = `⚠️ ${alert.type || 'Alert'}`;
        alertDiv.appendChild(title);

        const message = document.createElement('p');
        message.textContent = alert.message || 'No details available';
        alertDiv.appendChild(message);

        const timestamp = document.createElement('small');
        timestamp.textContent = `Occurred: ${formatTimestamp(alert.timestamp)}`;
        alertDiv.appendChild(timestamp);

        banner.appendChild(alertDiv);
    });
}

// ========================================
// Control Actions
// ========================================
async function pauseBot() {
    const pauseBtn = document.getElementById('pauseBtn');
    pauseBtn.disabled = true;
    pauseBtn.textContent = '⏸ Pausing...';

    const result = await apiFetch('/api/pause', {
        method: 'POST',
    });

    if (result) {
        showSuccess('Bot paused successfully');
        await fetchStatus(); // Refresh status
    } else {
        showError('Failed to pause bot');
        pauseBtn.disabled = false;
        pauseBtn.textContent = '⏸ Pause Trading';
    }
}

async function resumeBot() {
    const resumeBtn = document.getElementById('resumeBtn');
    resumeBtn.disabled = true;
    resumeBtn.textContent = '▶️ Resuming...';

    const result = await apiFetch('/api/resume', {
        method: 'POST',
    });

    if (result) {
        showSuccess('Bot resumed successfully');
        await fetchStatus(); // Refresh status
    } else {
        showError('Failed to resume bot');
        resumeBtn.disabled = false;
        resumeBtn.textContent = '▶️ Resume Trading';
    }
}

async function emergencyStop() {
    const confirmed = confirm(
        'EMERGENCY STOP\n\n' +
        'This will immediately stop all trading and enter SAFE MODE.\n' +
        'Are you sure you want to proceed?\n\n' +
        'Type "CONFIRM" in the next dialog to proceed.'
    );

    if (!confirmed) {
        return;
    }

    const confirmation = prompt('Type "CONFIRM" to emergency stop:');
    if (confirmation !== 'CONFIRM') {
        showError('Emergency stop cancelled - incorrect confirmation');
        return;
    }

    const result = await apiFetch('/api/emergency-stop', {
        method: 'POST',
    });

    if (result) {
        showSuccess('Emergency stop executed - bot in SAFE MODE');
        await fetchStatus(); // Refresh status
    } else {
        showError('Failed to execute emergency stop');
    }
}

// ========================================
// Formatting Helpers
// ========================================
function formatCurrency(value) {
    return new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: 'USD',
        minimumFractionDigits: 2,
        maximumFractionDigits: 2,
    }).format(value);
}

function formatTimestamp(timestamp) {
    if (!timestamp) return '--';

    try {
        const date = new Date(timestamp);
        return date.toLocaleString('fr-FR', {
            year: 'numeric',
            month: '2-digit',
            day: '2-digit',
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit',
        });
    } catch (error) {
        return '--';
    }
}

function formatUptime(seconds) {
    if (!seconds || seconds < 0) return '--';

    const hours = Math.floor(seconds / 3600);
    const minutes = Math.floor((seconds % 3600) / 60);
    const secs = Math.floor(seconds % 60);

    if (hours > 0) {
        return `${hours}h ${minutes}m ${secs}s`;
    } else if (minutes > 0) {
        return `${minutes}m ${secs}s`;
    } else {
        return `${secs}s`;
    }
}

// ========================================
// Error/Success Messages
// ========================================
function showError(message) {
    console.error('Dashboard error:', message);
    // Could add toast notification here
    alert(`Error: ${message}`);
}

function showSuccess(message) {
    console.log('Dashboard success:', message);
    // Could add toast notification here
    alert(`Success: ${message}`);
}

// ========================================
// Initialization
// ========================================
function initializeDashboard() {
    // Initial data fetch
    fetchStatus();
    fetchTrades();
    fetchPnL();
    fetchAlerts();

    // Setup auto-refresh
    setInterval(() => {
        fetchStatus();
        fetchTrades();
        fetchPnL();
        fetchAlerts();
    }, REFRESH_INTERVAL_MS);

    // Setup event listeners
    document.getElementById('pauseBtn').addEventListener('click', pauseBot);
    document.getElementById('resumeBtn').addEventListener('click', resumeBot);
    document.getElementById('emergencyStopBtn').addEventListener('click', emergencyStop);

    console.log('Dashboard initialized - auto-refresh enabled');
}

// Start dashboard when DOM is ready
if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initializeDashboard);
} else {
    initializeDashboard();
}
```

### Chi Router Integration

**Setup Static File Serving (internal/api/routes.go):**

```go
// internal/api/routes.go
package api

import (
	"net/http"
	"path/filepath"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/auth"
)

// SetupRoutes configures all HTTP routes for the dashboard and API.
func SetupRoutes(authMiddleware *auth.Middleware) *chi.Mux {
	r := chi.NewRouter()

	// Middleware
	r.Use(middleware.Logger)
	r.Use(middleware.Recoverer)
	r.Use(middleware.RequestID)

	// Static files (dashboard assets)
	// IMPORTANT: Serve dashboard without auth for initial access
	workDir, _ := filepath.Abs(".")
	staticDir := filepath.Join(workDir, "web", "static")

	// Serve dashboard HTML
	r.Get("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, filepath.Join(staticDir, "index.html"))
	})

	// Serve static assets (CSS, JS)
	r.Handle("/static/*", http.StripPrefix("/static/", http.FileServer(http.Dir(staticDir))))

	// API routes (protected with auth)
	r.Route("/api", func(r chi.Router) {
		// Apply authentication middleware
		r.Use(authMiddleware.Authenticate)

		// Status endpoints
		r.Get("/status", handleGetStatus)
		r.Get("/health", handleGetHealth)

		// Trades endpoints
		r.Get("/trades", handleGetTrades)
		r.Get("/pnl", handleGetPnL)

		// Alerts endpoints
		r.Get("/alerts", handleGetAlerts)

		// Control endpoints
		r.Post("/pause", handlePause)
		r.Post("/resume", handleResume)
		r.Post("/emergency-stop", handleEmergencyStop)

		// Config endpoint
		r.Get("/config", handleGetConfig)
	})

	log.Info().Msg("HTTP routes configured")

	return r
}
```

**Authentication Middleware (internal/auth/middleware.go):**

```go
// internal/auth/middleware.go
package auth

import (
	"net/http"
	"os"
	"strings"

	"github.com/rs/zerolog/log"
)

// Middleware provides authentication for API requests.
type Middleware struct {
	authToken string
}

// NewMiddleware creates a new authentication middleware.
func NewMiddleware() *Middleware {
	authToken := os.Getenv("BOT_AUTH_TOKEN")
	if authToken == "" {
		log.Warn().Msg("BOT_AUTH_TOKEN not set - API will be unauthenticated")
	}

	return &Middleware{
		authToken: authToken,
	}
}

// Authenticate middleware checks for valid auth token.
func (m *Middleware) Authenticate(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Extract token from header
		authHeader := r.Header.Get("X-Bot-Auth-Token")
		token := strings.TrimSpace(authHeader)

		// Validate token
		if token == "" || token != m.authToken {
			log.Warn().
				Str("remote_addr", r.RemoteAddr).
				Str("path", r.URL.Path).
				Msg("authentication failed - invalid or missing token")

			http.Error(w, `{"error": "unauthorized", "message": "Invalid or missing auth token"}`, http.StatusUnauthorized)
			return
		}

		// Token valid - proceed
		next.ServeHTTP(w, r)
	})
}
```

### Unit Tests (JavaScript)

**Create tests/frontend/dashboard_test.js:**

```javascript
// tests/frontend/dashboard_test.js
// Note: These tests would use a JavaScript testing framework like Jest or Mocha

describe('Dashboard Functions', () => {
    describe('formatCurrency', () => {
        it('formats positive values', () => {
            expect(formatCurrency(123.45)).toBe('$123.45');
        });

        it('formats negative values', () => {
            expect(formatCurrency(-50.00)).toBe('-$50.00');
        });

        it('formats zero', () => {
            expect(formatCurrency(0)).toBe('$0.00');
        });

        it('rounds to 2 decimal places', () => {
            expect(formatCurrency(123.456)).toBe('$123.46');
        });
    });

    describe('formatTimestamp', () => {
        it('formats valid ISO timestamp', () => {
            const timestamp = '2026-02-06T10:30:00Z';
            const result = formatTimestamp(timestamp);
            expect(result).toContain('06/02/2026');
        });

        it('handles null timestamp', () => {
            expect(formatTimestamp(null)).toBe('--');
        });

        it('handles invalid timestamp', () => {
            expect(formatTimestamp('invalid')).toBe('--');
        });
    });

    describe('formatUptime', () => {
        it('formats hours, minutes, seconds', () => {
            expect(formatUptime(3661)).toBe('1h 1m 1s');
        });

        it('formats minutes and seconds only', () => {
            expect(formatUptime(125)).toBe('2m 5s');
        });

        it('formats seconds only', () => {
            expect(formatUptime(45)).toBe('45s');
        });

        it('handles zero uptime', () => {
            expect(formatUptime(0)).toBe('0s');
        });

        it('handles negative uptime', () => {
            expect(formatUptime(-100)).toBe('--');
        });
    });

    describe('updatePnLValue', () => {
        beforeEach(() => {
            document.body.innerHTML = '<p id="testPnL" class="pnl-value"></p>';
        });

        it('applies positive class for profit', () => {
            updatePnLValue('testPnL', 50.00);
            const element = document.getElementById('testPnL');
            expect(element.textContent).toBe('$50.00');
            expect(element.className).toContain('positive');
        });

        it('applies negative class for loss', () => {
            updatePnLValue('testPnL', -25.50);
            const element = document.getElementById('testPnL');
            expect(element.textContent).toBe('-$25.50');
            expect(element.className).toContain('negative');
        });

        it('applies neutral class for zero', () => {
            updatePnLValue('testPnL', 0);
            const element = document.getElementById('testPnL');
            expect(element.textContent).toBe('$0.00');
            expect(element.className).toContain('neutral');
        });
    });
});
```

### Integration Tests

**Create tests/integration/dashboard_test.go:**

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

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/api"
)

func TestDashboard_LoadsInUnder2Seconds(t *testing.T) {
	// Setup test server
	server := setupTestServer(t)
	defer server.Shutdown()

	// Measure load time
	start := time.Now()
	resp, err := http.Get(server.URL + "/")
	elapsed := time.Since(start)

	require.NoError(t, err)
	defer resp.Body.Close()

	// Verify load time
	assert.Less(t, elapsed, 2*time.Second, "Dashboard should load in <2 seconds")
	assert.Equal(t, http.StatusOK, resp.StatusCode)
}

func TestDashboard_StatusEndpoint(t *testing.T) {
	server := setupTestServer(t)
	defer server.Shutdown()

	// Setup test system with known state
	system := setupTestSystem(t)
	system.SetState("RUNNING")
	system.SetMode("dry-run")

	// Fetch status
	client := newAuthenticatedClient(t)
	resp, err := client.Get(server.URL + "/api/status")
	require.NoError(t, err)
	defer resp.Body.Close()

	// Verify response
	var status api.StatusResponse
	err = decodeJSON(resp, &status)
	require.NoError(t, err)

	assert.Equal(t, "RUNNING", status.State)
	assert.Equal(t, "dry-run", status.Mode)
	assert.GreaterOrEqual(t, status.UptimeSeconds, int64(0))
}

func TestDashboard_EmptyStateTrades(t *testing.T) {
	server := setupTestServer(t)
	defer server.Shutdown()

	// Empty database (no trades)
	client := newAuthenticatedClient(t)
	resp, err := client.Get(server.URL + "/api/trades?limit=5")
	require.NoError(t, err)
	defer resp.Body.Close()

	// Verify empty array (not error)
	var trades api.TradesResponse
	err = decodeJSON(resp, &trades)
	require.NoError(t, err)

	assert.Empty(t, trades.Trades)
	assert.Equal(t, 0, trades.Total)
}

func TestDashboard_PauseResumeActions(t *testing.T) {
	server := setupTestServer(t)
	defer server.Shutdown()

	client := newAuthenticatedClient(t)

	// Pause bot
	pauseResp, err := client.Post(server.URL+"/api/pause", "application/json", nil)
	require.NoError(t, err)
	defer pauseResp.Body.Close()
	assert.Equal(t, http.StatusOK, pauseResp.StatusCode)

	// Verify state changed to PAUSED
	status := getStatus(t, client, server.URL)
	assert.Equal(t, "PAUSED", status.State)

	// Resume bot
	resumeResp, err := client.Post(server.URL+"/api/resume", "application/json", nil)
	require.NoError(t, err)
	defer resumeResp.Body.Close()
	assert.Equal(t, http.StatusOK, resumeResp.StatusCode)

	// Verify state changed to RUNNING
	status = getStatus(t, client, server.URL)
	assert.Equal(t, "RUNNING", status.State)
}

func TestDashboard_AuthenticationRequired(t *testing.T) {
	server := setupTestServer(t)
	defer server.Shutdown()

	// Request without auth token
	resp, err := http.Get(server.URL + "/api/status")
	require.NoError(t, err)
	defer resp.Body.Close()

	// Should return 401 Unauthorized
	assert.Equal(t, http.StatusUnauthorized, resp.StatusCode)
}
```

### Performance Testing

**Target Performance Metrics:**

1. **Initial Load Time: <2 seconds**
   - HTML download: <500ms
   - CSS/JS download: <500ms
   - Initial API calls (status, trades, P&L): <1s total

2. **Refresh Latency: <1 second**
   - Each API endpoint: <200ms
   - Total refresh cycle: <1s

3. **API Response Times:**
   - GET /api/status: <100ms
   - GET /api/trades?limit=5: <150ms
   - GET /api/pnl: <100ms
   - GET /api/alerts: <100ms
   - POST /api/pause: <200ms
   - POST /api/resume: <200ms

**Performance Test Script:**

```bash
#!/bin/bash
# tests/performance/dashboard_load_test.sh

echo "=== Dashboard Performance Test ==="
echo ""

# Test 1: Initial load time
echo "Test 1: Initial load time (target: <2s)"
time curl -s http://127.0.0.1:8080/ > /dev/null

# Test 2: API status response time
echo ""
echo "Test 2: API status response time (target: <100ms)"
time curl -s -H "X-Bot-Auth-Token: $BOT_AUTH_TOKEN" http://127.0.0.1:8080/api/status > /dev/null

# Test 3: API trades response time
echo ""
echo "Test 3: API trades response time (target: <150ms)"
time curl -s -H "X-Bot-Auth-Token: $BOT_AUTH_TOKEN" "http://127.0.0.1:8080/api/trades?limit=5" > /dev/null

# Test 4: Full refresh cycle (all endpoints)
echo ""
echo "Test 4: Full refresh cycle (target: <1s)"
time (
    curl -s -H "X-Bot-Auth-Token: $BOT_AUTH_TOKEN" http://127.0.0.1:8080/api/status > /dev/null &
    curl -s -H "X-Bot-Auth-Token: $BOT_AUTH_TOKEN" "http://127.0.0.1:8080/api/trades?limit=5" > /dev/null &
    curl -s -H "X-Bot-Auth-Token: $BOT_AUTH_TOKEN" http://127.0.0.1:8080/api/pnl > /dev/null &
    curl -s -H "X-Bot-Auth-Token: $BOT_AUTH_TOKEN" http://127.0.0.1:8080/api/alerts > /dev/null &
    wait
)

echo ""
echo "=== Performance Test Complete ==="
```

### Security Considerations

**CRITICAL Security Requirements:**

1. **Localhost-Only Binding:**
   - ALWAYS bind to 127.0.0.1:8080 (NEVER 0.0.0.0)
   - Verify in server startup: `http.ListenAndServe("127.0.0.1:8080", handler)`

2. **Authentication Token:**
   - ALWAYS require X-Bot-Auth-Token header for API requests
   - Token stored in localStorage (client-side)
   - Token ≥32 characters random (generated at installation)
   - Return 401 Unauthorized for invalid/missing token

3. **No Sensitive Data in Responses:**
   - NEVER return API keys in /api/config
   - NEVER return full balances (mask with `***`)
   - NEVER return secrets in error messages

4. **XSS Protection:**
   - Sanitize all user inputs (if any forms added)
   - Use textContent (not innerHTML) for dynamic content
   - Set Content-Security-Policy header

5. **CSRF Protection:**
   - Not strictly required (localhost-only + token auth)
   - Consider CSRF token for POST actions (future enhancement)

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - Bind to all interfaces (security risk)
http.ListenAndServe("0.0.0.0:8080", handler)

// ❌ WRONG - No authentication
r.Get("/api/status", handleGetStatus) // Anyone can access

// ❌ WRONG - Expose secrets
config := map[string]string{
    "ascendex_api_key": os.Getenv("ASCENDEX_API_KEY"), // LEAKED!
}
json.NewEncoder(w).Encode(config)
```

**Correct Patterns:**

```go
// ✅ CORRECT - Localhost-only binding
http.ListenAndServe("127.0.0.1:8080", handler)

// ✅ CORRECT - Authentication required
r.Use(authMiddleware.Authenticate)
r.Get("/api/status", handleGetStatus)

// ✅ CORRECT - Mask secrets
config := map[string]string{
    "ascendex_api_key": "***", // Masked
    "mode": cfg.Mode.String(),
    "max_trades_per_day": strconv.Itoa(cfg.MaxTradesPerDay),
}
json.NewEncoder(w).Encode(config)
```

### Critical Go Patterns

**🚨 DASHBOARD GOLDEN RULES:**

1. **ALWAYS bind localhost only** → 127.0.0.1:8080, NEVER 0.0.0.0
2. **ALWAYS require auth token** → X-Bot-Auth-Token header mandatory
3. **ALWAYS handle empty states** → Return empty array/zero, not 404
4. **ALWAYS mask secrets** → No API keys in responses
5. **NEVER block on logging** → Dashboard performance critical
6. **ALWAYS use structured JSON** → No wrapper objects
7. **ALWAYS CORS localhost only** → No external access
8. **ALWAYS timeout API calls** → 5s max response time

### Accessibility Requirements

**WCAG AA Compliance:**

1. **Color Contrast:**
   - Text on background: ≥4.5:1 ratio
   - Test with Chrome DevTools Lighthouse

2. **Keyboard Navigation:**
   - All interactive elements accessible via Tab
   - Enter to activate buttons
   - Escape to close modals
   - Focus indicators visible

3. **Screen Reader Support:**
   - ARIA labels on all buttons
   - ARIA live regions for dynamic updates
   - Semantic HTML (nav, main, section, article)

4. **Alternative Text:**
   - Alt text for any images/icons
   - Status conveyed via text, not color alone

**Testing:**

```bash
# Lighthouse accessibility audit
npm install -g lighthouse
lighthouse http://127.0.0.1:8080 --only-categories=accessibility

# Expected score: ≥90/100
```

### Testing Instructions

**Manual Testing:**

```bash
# Test 1: Dashboard loads
# Open: http://127.0.0.1:8080
# Expected: Dashboard loads in <2s
# Expected: Status badge shows current state
# Expected: Mode badge shows current mode

# Test 2: Empty state (no trades)
# Setup: Clean database (no trades)
# Open: http://127.0.0.1:8080
# Expected: Trades table shows "No trades yet..." message
# Expected: P&L shows $0.00 with empty state message
# Expected: No error messages or broken UI

# Test 3: Auto-refresh
# Open: http://127.0.0.1:8080
# Watch: Console shows fetch logs every 10 seconds
# Expected: Status updates automatically
# Expected: No user interaction required

# Test 4: Pause/Resume
# Open: http://127.0.0.1:8080
# Click: PAUSE button
# Expected: Bot pauses, button becomes disabled
# Expected: RESUME button becomes enabled
# Click: RESUME button
# Expected: Bot resumes, PAUSE button enabled again

# Test 5: LIVE mode warning
# Setup: Start bot in LIVE mode
# Open: http://127.0.0.1:8080
# Expected: Red warning banner visible at top
# Expected: Mode badge shows "LIVE" with pulse animation
# Expected: Warning text: "LIVE MODE Active - Real Trading Enabled"

# Test 6: Authentication
# Open: http://127.0.0.1:8080/api/status (no auth token)
# Expected: 401 Unauthorized error
# Add: X-Bot-Auth-Token header with valid token
# Expected: 200 OK with status JSON

# Test 7: Keyboard navigation
# Open: http://127.0.0.1:8080
# Press: Tab repeatedly
# Expected: Focus moves through all interactive elements
# Expected: Focus indicators visible
# Press: Enter on PAUSE button
# Expected: Bot pauses

# Test 8: Responsive design
# Open: http://127.0.0.1:8080
# Resize: Window to 1024px width
# Expected: Layout adjusts (status grid becomes single column)
# Resize: Window to 768px width
# Expected: Mode badge moves below title
# Expected: Tables become scrollable

# Test 9: Performance
# Open: Chrome DevTools → Network tab
# Reload: http://127.0.0.1:8080
# Expected: Initial load <2s
# Expected: All resources loaded
# Wait: 10 seconds
# Expected: Auto-refresh requests complete in <1s

# Test 10: Empty state to populated transition
# Setup: Start with no trades
# Open: http://127.0.0.1:8080
# Expected: Empty state message visible
# Trigger: Execute a trade (dry-run or LIVE)
# Wait: 10 seconds (auto-refresh)
# Expected: Empty state disappears
# Expected: Trade appears in table
# Expected: P&L updates with profit value
```

**Unit Tests:**

```bash
# Run Go tests
go test -v ./internal/api/...

# Run JavaScript tests (if using Jest)
npm test

# Run with coverage
go test -coverprofile=coverage.out ./internal/api/...
go tool cover -html=coverage.out

# Expected coverage: >85%
```

**Integration Tests:**

```bash
# Run integration tests
go test -tags=integration -v ./tests/integration/...

# Test dashboard load performance
./tests/performance/dashboard_load_test.sh

# Expected: All tests pass
# Expected: Load time <2s
```

### References

**Story Source:**
- Epic 4, Story 4.2: `_bmad-output/planning-artifacts/epics.md` lines 1086-1130

**Functional Requirements:**
- **FR17:** Visualiser status global système via dashboard web
- **FR18:** Consulter 5-10 derniers trades via dashboard
- **FR19:** Visualiser P&L agrégé (aujourd'hui, 7j, 30j)
- **FR20:** Visualiser alertes actives et incidents
- **FR21:** Consulter configuration active (read-only)
- **FR22:** Dashboard localhost uniquement (http://127.0.0.1:PORT)

**Non-Functional Requirements:**
- **NFR-PERF-2:** Dashboard chargement <2s, refresh ≤1s
- **NFR-SEC-2:** Token auth ≥32 chars random
- **NFR-SEC-4:** Bind 127.0.0.1 uniquement (jamais 0.0.0.0)

**Architecture Requirements:**
- **ARCH-4:** API Framework Chi v5.1+ (router minimaliste)
- **ARCH-11:** API Error Handling (HTTP Status + JSON Error Body)

**UX Requirements:**
- **UX-1:** Dashboard HTML/CSS Pur + PicoCSS (micro-framework léger)
- **UX-2:** JavaScript vanilla minimal (refresh dashboard, interactions)
- **UX-3:** CSS Variables (états sémantiques: vert/orange/rouge/gris)
- **UX-4:** Performance Dashboard (chargement <2s, refresh ≤1s)
- **UX-5:** Progressive Disclosure (<details>/<summary> drill-down)
- **UX-6:** Responsive Strategy (Desktop-first 1280x720+, mobile optionnel)
- **UX-7:** Accessibilité (contraste ≥4.5:1, keyboard navigation, screen readers)
- **UX-8:** Composants UI (Status Badge, Trade Card, P&L Summary, Control Buttons, Alert Banner)
- **UX-9:** Couleurs sémantiques (vert/orange/rouge/gris)
- **UX-10:** Notifications intelligentes (critiques + trades symboliques)
- **UX-11:** Dashboard "Silence Rassurant" (pas métriques anxiogènes)
- **UX-12:** Philosophie UX "Set & forget conscient"

**Dependencies:**
- Story 4.1: Dashboard API Endpoints (Chi Router) - REQUIRED
- Story 2.7: CLI-Backend Authentication - REQUIRED
- Story 3.1: Dry-Run Mode Implementation (mode badge)
- Story 6.2: Immutable Trade Persistence (trades display)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Chi router syntax: `{id}` (NOT Express `:id`)
- JSON snake_case tags (NOT camelCase)
- Localhost-only binding (security critical)

**External Documentation:**
- [PicoCSS Documentation](https://picocss.com/)
- [Chi Router Documentation](https://github.com/go-chi/chi)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [MDN Web Docs - Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- web/static/index.html (dashboard HTML)
- web/static/dashboard.css (CSS styling with semantic colors)
- web/static/dashboard.js (JavaScript auto-refresh and interactions)
- internal/api/routes.go (Chi router setup with static file serving)
- internal/api/handlers.go (API endpoint handlers)
- internal/auth/middleware.go (authentication middleware)
- tests/frontend/dashboard_test.js (JavaScript unit tests)
- tests/integration/dashboard_test.go (Go integration tests)
- tests/performance/dashboard_load_test.sh (performance testing script)
