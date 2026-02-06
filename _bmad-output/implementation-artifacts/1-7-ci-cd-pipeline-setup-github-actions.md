# Story 1.7: CI/CD Pipeline Setup (GitHub Actions)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **Developer (User #0)**,
I want automated testing and build validation on every commit,
So that code quality is maintained and bugs are caught early.

## Acceptance Criteria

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

## Tasks / Subtasks

- [ ] Create GitHub Actions workflow directory structure (AC: #1)
  - [ ] Create `.github/workflows/` directory
  - [ ] Create `.github/workflows/ci.yml` file
  - [ ] Verify directory structure is correct

- [ ] Configure workflow triggers (AC: #1)
  - [ ] Configure push trigger for main branch
  - [ ] Configure pull request trigger for main branch
  - [ ] Add workflow_dispatch for manual triggers
  - [ ] Test trigger configuration

- [ ] Setup Go environment in workflow (AC: #2.1)
  - [ ] Use actions/setup-go@v5
  - [ ] Configure Go version 1.23+
  - [ ] Enable Go caching for dependencies
  - [ ] Verify Go installation in workflow

- [ ] Configure dependency installation (AC: #2.2)
  - [ ] Run `go mod download` to cache dependencies
  - [ ] Run `go mod verify` to validate checksums
  - [ ] Add dependency caching strategy
  - [ ] Handle dependency download failures

- [ ] Setup unit testing with race detection (AC: #2.3)
  - [ ] Run `go test -v -race ./...`
  - [ ] Configure test timeout (10 minutes)
  - [ ] Enable verbose output for debugging
  - [ ] Collect test results

- [ ] Configure golangci-lint (AC: #2.4)
  - [ ] Use golangci/golangci-lint-action@v6
  - [ ] Configure linter version (latest)
  - [ ] Reference existing .golangci.yml from Story 1.1
  - [ ] Display lint errors in workflow output
  - [ ] Fail build on lint errors

- [ ] Setup build validation (AC: #2.5)
  - [ ] Build bot binary: `go build ./cmd/bot`
  - [ ] Build botctl binary: `go build ./cmd/botctl`
  - [ ] Verify binaries are created
  - [ ] Test binary execution (--version flag)

- [ ] Configure test coverage reporting (AC: #8)
  - [ ] Generate coverage profile: `go test -coverprofile=coverage.out`
  - [ ] Calculate coverage percentage
  - [ ] Upload coverage to GitHub (comment on PR)
  - [ ] Optional: Integrate with Codecov

- [ ] Setup build artifacts upload (AC: #8)
  - [ ] Use actions/upload-artifact@v4
  - [ ] Upload bot binary as artifact
  - [ ] Upload botctl binary as artifact
  - [ ] Set artifact retention period (7 days)

- [ ] Configure failure notifications (AC: #3)
  - [ ] Verify GitHub sends email notifications on failure
  - [ ] Test failure notification with intentional error
  - [ ] Document notification settings

- [ ] Add status badges to README (AC: #6)
  - [ ] Add CI status badge
  - [ ] Add coverage badge (if using Codecov)
  - [ ] Update README with badge links
  - [ ] Verify badges display correctly

- [ ] Test complete CI/CD pipeline
  - [ ] Create test PR to trigger workflow
  - [ ] Verify all steps execute successfully
  - [ ] Test failure scenarios (failing test, lint error)
  - [ ] Verify artifacts are downloadable
  - [ ] Document pipeline execution time

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements CI/CD architecture:
- **ARCH-13:** CI/CD Pipeline (GitHub Actions for automated testing)
- **ARCH-18:** Testing Framework (Go testing + testify)
- **NFR-MAINT-1:** Code quality standards (linting, testing)

See: `_bmad-output/planning-artifacts/architecture.md` for complete CI/CD rationale.

### GitHub Actions Workflow Structure

**File Location:**
```
.github/
└── workflows/
    └── ci.yml    # Main CI/CD pipeline
```

**Workflow Components:**
1. **Triggers:** Push to main, PRs to main, manual dispatch
2. **Environment:** Ubuntu latest, Go 1.23+
3. **Jobs:** Test, Lint, Build
4. **Caching:** Go modules, build cache
5. **Artifacts:** Compiled binaries
6. **Notifications:** GitHub native (email/web)

### Complete CI/CD Workflow: .github/workflows/ci.yml

**COMPLETE GITHUB ACTIONS CONFIGURATION:**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:  # Allow manual trigger

env:
  GO_VERSION: '1.23'

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: true

      - name: Verify dependencies
        run: |
          go mod download
          go mod verify

      - name: Run tests with race detection
        run: go test -v -race -timeout 10m ./...

      - name: Generate coverage report
        run: |
          go test -v -race -coverprofile=coverage.out -covermode=atomic ./...
          go tool cover -func=coverage.out -o=coverage.txt

      - name: Calculate coverage percentage
        id: coverage
        run: |
          coverage=$(go tool cover -func=coverage.out | grep total: | awk '{print $3}' | sed 's/%//')
          echo "coverage=$coverage" >> $GITHUB_OUTPUT
          echo "Coverage: $coverage%"

      - name: Upload coverage to GitHub
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: |
            coverage.out
            coverage.txt
          retention-days: 7

      - name: Comment coverage on PR
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const coverage = '${{ steps.coverage.outputs.coverage }}';
            const coverageReport = fs.readFileSync('coverage.txt', 'utf8');

            const comment = `## Test Coverage Report

            **Total Coverage:** ${coverage}%

            <details>
            <summary>Coverage by Package</summary>

            \`\`\`
            ${coverageReport}
            \`\`\`
            </details>`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: comment
            });

  lint:
    name: Lint
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: true

      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: latest
          args: --timeout=5m --config=.golangci.yml

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: [test, lint]  # Only build if tests and linting pass

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: true

      - name: Build bot binary
        run: |
          CGO_ENABLED=1 go build -v -o bot ./cmd/bot
          ./bot --version || echo "Bot version check (expected to work after Story 1.2)"

      - name: Build botctl binary
        run: |
          CGO_ENABLED=0 go build -v -o botctl ./cmd/botctl
          ./botctl --version

      - name: Upload bot binary
        uses: actions/upload-artifact@v4
        with:
          name: bot-binary-${{ github.sha }}
          path: bot
          retention-days: 7

      - name: Upload botctl binary
        uses: actions/upload-artifact@v4
        with:
          name: botctl-binary-${{ github.sha }}
          path: botctl
          retention-days: 7

      - name: Build info
        run: |
          echo "=== Build Information ==="
          echo "Go Version: $(go version)"
          echo "Commit SHA: ${{ github.sha }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "Bot Binary Size: $(du -h bot)"
          echo "Botctl Binary Size: $(du -h botctl)"
```

### Advanced Features (Optional Enhancements)

**1. Matrix Testing (Multiple Go Versions)**

```yaml
jobs:
  test:
    name: Test
    runs-on: ubuntu-latest
    strategy:
      matrix:
        go-version: ['1.23', '1.24']

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ matrix.go-version }}
          cache: true

      - name: Run tests
        run: go test -v -race ./...
```

**2. Codecov Integration (Enhanced Coverage Reporting)**

```yaml
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage.out
          flags: unittests
          name: codecov-bot-abritage
          token: ${{ secrets.CODECOV_TOKEN }}
```

**Setup Codecov:**
```bash
# 1. Sign up at https://codecov.io with GitHub account
# 2. Add bot_Abritage repository
# 3. Copy CODECOV_TOKEN
# 4. Add to GitHub Secrets: Settings > Secrets > Actions > New secret
# Name: CODECOV_TOKEN
# Value: <paste token>
```

**3. Cross-Platform Builds (Linux, macOS, Windows)**

```yaml
  build:
    name: Build
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'

      - name: Build binaries
        run: |
          go build -o bot${{ matrix.os == 'windows-latest' && '.exe' || '' }} ./cmd/bot
          go build -o botctl${{ matrix.os == 'windows-latest' && '.exe' || '' }} ./cmd/botctl
```

**4. Dependency Security Scanning**

```yaml
  security:
    name: Security Scan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Gosec Security Scanner
        uses: securego/gosec@master
        with:
          args: '-no-fail -fmt sarif -out results.sarif ./...'

      - name: Upload SARIF file
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: results.sarif
```

**5. Caching Strategy (Faster Builds)**

```yaml
      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'
          cache: true
          cache-dependency-path: go.sum

      - name: Cache golangci-lint
        uses: actions/cache@v4
        with:
          path: ~/.cache/golangci-lint
          key: ${{ runner.os }}-golangci-lint-${{ hashFiles('**/go.sum') }}
          restore-keys: |
            ${{ runner.os }}-golangci-lint-
```

### Status Badges Configuration

**Add to README.md (after "# bot_Abritage"):**

```markdown
# bot_Abritage

[![CI/CD Pipeline](https://github.com/marcel/bot_Abritage/actions/workflows/ci.yml/badge.svg)](https://github.com/marcel/bot_Abritage/actions/workflows/ci.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/marcel/bot_Abritage)](https://goreportcard.com/report/github.com/marcel/bot_Abritage)
[![codecov](https://codecov.io/gh/marcel/bot_Abritage/branch/main/graph/badge.svg)](https://codecov.io/gh/marcel/bot_Abritage)

**Automated cryptocurrency arbitrage bot for xDai/USDT trading.**
```

**Badge Types:**
1. **CI/CD Status:** Shows workflow pass/fail status
2. **Go Report Card:** Automated code quality assessment
3. **Codecov:** Test coverage percentage (requires Codecov setup)

**Customize Badge URLs:**
- Replace `marcel` with your GitHub username
- Replace `bot_Abritage` with your repository name

### Pipeline Execution Flow

**Trigger: Push to Main or Create PR**

```
1. Checkout Code
   └─> actions/checkout@v4

2. Setup Go 1.23+
   └─> actions/setup-go@v5
   └─> Cache dependencies (go.sum)

3. Test Job (Parallel)
   ├─> go mod download & verify
   ├─> go test -v -race ./...
   ├─> Generate coverage report
   ├─> Upload coverage artifact
   └─> Comment coverage on PR

4. Lint Job (Parallel)
   ├─> Setup Go
   └─> golangci-lint run

5. Build Job (Sequential - after test & lint)
   ├─> Build bot binary (CGO_ENABLED=1)
   ├─> Build botctl binary (CGO_ENABLED=0)
   ├─> Test binary execution
   ├─> Upload bot artifact
   └─> Upload botctl artifact

6. Success/Failure Notification
   └─> GitHub sends email + web notification
```

**Estimated Execution Time:**
- **Cold run (no cache):** 3-5 minutes
- **Cached run:** 1-2 minutes
- **Test job:** 30-60 seconds
- **Lint job:** 20-30 seconds
- **Build job:** 30-45 seconds

### Testing Instructions

**Test 1: Create Test Branch and PR**

```bash
# Create feature branch
git checkout -b test-ci-pipeline

# Make trivial change
echo "# Testing CI/CD Pipeline" >> docs/ci-test.md
git add docs/ci-test.md
git commit -m "test: verify CI/CD pipeline execution"

# Push to GitHub
git push origin test-ci-pipeline

# Create PR via GitHub UI or gh CLI
gh pr create --title "Test: CI/CD Pipeline Validation" --body "Testing automated workflow"
```

**Expected Result:**
- Workflow triggers automatically
- Test job runs and passes
- Lint job runs and passes
- Build job runs and passes
- Coverage comment appears on PR
- Green checkmark on PR

**Test 2: Test Failure Scenario**

```bash
# Add failing test
cat > internal/config/config_test.go <<'EOF'
package config

import "testing"

func TestFailure(t *testing.T) {
    t.Fatal("intentional failure for CI testing")
}
EOF

git add internal/config/config_test.go
git commit -m "test: add failing test"
git push origin test-ci-pipeline
```

**Expected Result:**
- Test job fails
- Build job is skipped (depends on test)
- PR shows red X
- GitHub sends failure notification

**Test 3: Test Lint Failure**

```bash
# Add code with lint issues
cat > internal/test/bad_code.go <<'EOF'
package test

import "fmt"

func BadFunction() {
    x := 10  // unused variable
    fmt.Println("bad code")
}
EOF

git add internal/test/bad_code.go
git commit -m "test: add code with lint issues"
git push origin test-ci-pipeline
```

**Expected Result:**
- Lint job fails with error: "x declared but not used"
- Build job is skipped
- PR blocked from merging

**Test 4: Download Artifacts**

```bash
# After successful build, download artifacts via GitHub UI:
# 1. Go to Actions tab
# 2. Click on workflow run
# 3. Scroll to Artifacts section
# 4. Download bot-binary-<sha> and botctl-binary-<sha>

# Or use gh CLI:
gh run list --workflow=ci.yml
gh run download <run-id>

# Test downloaded binaries
chmod +x bot botctl
./botctl --version
```

### Error Handling & Troubleshooting

**Common Issues:**

**1. "go.sum: no such file"**
```yaml
# Solution: Ensure go.sum exists
- name: Verify dependencies
  run: |
    go mod download
    go mod tidy  # Creates go.sum if missing
```

**2. "CGO_ENABLED=1 but C compiler not found"**
```yaml
# Solution: Install build-essential for SQLite support
- name: Install dependencies
  run: sudo apt-get update && sudo apt-get install -y build-essential

- name: Build bot binary
  run: CGO_ENABLED=1 go build ./cmd/bot
```

**3. "Tests timeout after 10 minutes"**
```yaml
# Solution: Increase timeout or investigate slow tests
- name: Run tests
  run: go test -v -race -timeout 15m ./...
```

**4. "golangci-lint: File .golangci.yml not found"**
```yaml
# Solution: Ensure .golangci.yml exists (created in Story 1.1)
- name: Verify lint config
  run: |
    if [ ! -f .golangci.yml ]; then
      echo "Error: .golangci.yml not found"
      exit 1
    fi
```

**5. "Artifact upload failed"**
```yaml
# Solution: Verify artifact exists before upload
- name: Verify binaries exist
  run: |
    ls -lh bot botctl
    file bot botctl

- name: Upload artifacts
  uses: actions/upload-artifact@v4
  with:
    name: binaries
    path: |
      bot
      botctl
    if-no-files-found: error
```

**6. "Coverage comment fails on PR"**
```yaml
# Solution: Ensure proper permissions for GITHUB_TOKEN
permissions:
  contents: read
  pull-requests: write

jobs:
  test:
    permissions:
      pull-requests: write
```

### GitHub Actions Best Practices

**✅ DO:**
- Use specific action versions (`@v4`, not `@latest`)
- Cache dependencies for faster builds
- Run tests and linting in parallel
- Use `needs:` to create job dependencies
- Set reasonable timeouts for all steps
- Upload artifacts for debugging
- Use secrets for sensitive data (API tokens)

**❌ DON'T:**
- Hardcode secrets in workflow files
- Use `@latest` for action versions (breaks reproducibility)
- Run expensive operations on every commit (use caching)
- Ignore workflow failures
- Upload large artifacts (>100MB)
- Run CI on every branch (limit to main + PRs)

### Security Considerations

**1. Secrets Management:**
```yaml
# NEVER do this:
env:
  API_KEY: "abc123"  # SECURITY BREACH!

# DO this instead:
env:
  API_KEY: ${{ secrets.API_KEY }}
```

**2. Limit Workflow Permissions:**
```yaml
permissions:
  contents: read      # Read-only access to repository
  pull-requests: write # Write comments on PRs
  actions: read       # Read workflow artifacts
```

**3. Restrict Workflow Triggers:**
```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  # DON'T allow workflow_dispatch without branch restrictions
```

**4. Validate External Inputs:**
```yaml
# If using workflow_dispatch with inputs
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options:
          - dry-run
          - paper
        required: true
```

### Integration with Other Stories

**Story 1.1 (Project Structure):**
- References `.golangci.yml` configuration
- Uses `go.mod` and `go.sum` for dependencies
- Builds `cmd/bot/main.go` and `cmd/botctl/main.go`

**Story 1.2 (CLI Framework):**
- Tests `botctl --version` command
- Validates Cobra CLI integration

**Story 1.3-1.6 (Configuration & Validation):**
- Tests configuration loading
- Validates environment variable parsing
- Tests limit enforcement logic

**Story 2.x (Core Services):**
- Unit tests for all services run in CI
- Race detection catches concurrency issues
- Linting enforces Go best practices

**Story 3.x (API Integration):**
- Integration tests with mocked APIs
- Validates HTTP client timeout handling

**Story 4.x (Dashboard):**
- Tests API endpoints
- Validates HTTP router configuration

### Continuous Improvement

**Future Enhancements (Post-MVP):**

1. **Integration Tests:**
```yaml
  integration:
    name: Integration Tests
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s

    steps:
      - name: Run integration tests
        run: go test -v -tags=integration ./tests/integration/...
```

2. **Performance Benchmarks:**
```yaml
  benchmark:
    name: Benchmarks
    runs-on: ubuntu-latest

    steps:
      - name: Run benchmarks
        run: go test -bench=. -benchmem ./...

      - name: Compare with baseline
        run: |
          go test -bench=. -benchmem ./... | tee new.txt
          benchstat baseline.txt new.txt
```

3. **Automated Releases:**
```yaml
  release:
    name: Release
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/tags/v')

    steps:
      - name: Build release binaries
        run: |
          GOOS=linux GOARCH=amd64 go build -o bot-linux-amd64 ./cmd/bot
          GOOS=darwin GOARCH=amd64 go build -o bot-darwin-amd64 ./cmd/bot
          GOOS=windows GOARCH=amd64 go build -o bot-windows-amd64.exe ./cmd/bot

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v1
        with:
          files: |
            bot-*
```

4. **Dependency Updates (Dependabot):**

Create `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "gomod"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

### Makefile Integration

**Update Makefile (from Story 1.1) to match CI commands:**

```makefile
# CI/CD Targets
.PHONY: ci-test ci-lint ci-build ci-all

# Run tests as CI does
ci-test:
	go test -v -race -timeout 10m -coverprofile=coverage.out -covermode=atomic ./...
	go tool cover -func=coverage.out

# Run linting as CI does
ci-lint:
	golangci-lint run --timeout=5m --config=.golangci.yml

# Build binaries as CI does
ci-build:
	CGO_ENABLED=1 go build -v -o bot ./cmd/bot
	CGO_ENABLED=0 go build -v -o botctl ./cmd/botctl
	./botctl --version

# Run all CI checks locally
ci-all: ci-test ci-lint ci-build
	@echo "All CI checks passed!"
```

**Test locally before pushing:**
```bash
# Run full CI pipeline locally
make ci-all

# Or individual steps
make ci-test
make ci-lint
make ci-build
```

### Monitoring & Observability

**Workflow Insights:**
- GitHub Actions provides metrics: execution time, success rate, artifact storage
- Navigate to: `Insights > Actions` in repository

**Key Metrics to Monitor:**
1. **Build Duration:** Should stay under 5 minutes
2. **Test Flakiness:** Tests failing intermittently
3. **Artifact Size:** Should stay under 50MB
4. **Success Rate:** Target 95%+ success rate

**Set Up Workflow Notifications:**
```yaml
# .github/workflows/notify.yml (optional)
name: Workflow Notifications

on:
  workflow_run:
    workflows: ["CI/CD Pipeline"]
    types: [completed]

jobs:
  notify:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}

    steps:
      - name: Send Slack notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ github.event.workflow_run.conclusion }}
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Critical CI/CD Rules (from project-context.md)

**🚨 GOLDEN RULES:**

1. **ALWAYS run tests before pushing** → `make ci-all` locally
2. **NEVER commit broken code** → CI should always pass on main
3. **ALWAYS fix failing tests immediately** → Don't let them linger
4. **NEVER disable tests to make CI pass** → Fix the root cause
5. **ALWAYS keep CI fast** → Target <5 min execution time
6. **NEVER ignore lint warnings** → Fix or add suppression comment
7. **ALWAYS use semantic versioning** → v1.0.0, not 1.0
8. **NEVER commit directly to main** → Use PRs + CI validation

**Test Writing Best Practices:**
```go
// ✅ CORRECT - Fast, isolated test
func TestConfigLoad(t *testing.T) {
    cfg, err := config.Load("testdata/config.yaml")
    assert.NoError(t, err)
    assert.Equal(t, "dry-run", cfg.Mode)
}

// ❌ WRONG - Slow, external dependency
func TestConfigLoad(t *testing.T) {
    time.Sleep(5 * time.Second)  // WHY?!
    cfg, err := http.Get("http://example.com/config")  // Network call in unit test!
    // ...
}
```

### References

**Story Source:**
- Epic 1, Story 1.7: `_bmad-output/planning-artifacts/epics.md` lines 685-723

**Architecture Requirements:**
- **ARCH-13:** CI/CD Pipeline (GitHub Actions)
- **ARCH-18:** Testing Framework (testing + testify)
- **NFR-MAINT-1:** Code quality (complexity ≤10, coverage ≥80%)

**Functional Requirements:**
- Automated testing on every commit
- Build validation before merge
- Code quality enforcement

**Non-Functional Requirements:**
- **NFR-MAINT-1:** Cyclomatic complexity ≤10, test coverage ≥80%
- **NFR-MAINT-2:** Linting enforced via CI

**Project Context:**
- Go testing patterns: `_bmad-output/project-context.md`
- Error handling: Always check `err != nil`
- Concurrency: Use race detector (`-race` flag)

**External Documentation:**
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [actions/setup-go](https://github.com/actions/setup-go)
- [golangci-lint-action](https://github.com/golangci/golangci-lint-action)
- [actions/upload-artifact](https://github.com/actions/upload-artifact)
- [Codecov Documentation](https://docs.codecov.com/)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- .github/workflows/ci.yml (complete CI/CD pipeline)
- README.md (updated with status badges)
- Makefile (updated with ci-* targets)
