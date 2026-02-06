# Story 6.5: CSV Export for Fiscal Compliance (Post-MVP)

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As a **User #0**,
I want to export trade history as CSV,
So that I can provide records to my accountant for tax filing.

## Acceptance Criteria

**Given** I run `botctl export-csv --output trades_2026.csv`
**When** the export runs
**Then** a CSV file is created with columns: Date, Pair, Amount, Price, Fees, Exchange_Buy, Exchange_Sell, Profit_Net

**Given** the CSV is created
**When** I open it in Excel
**Then** all trades are listed with proper formatting

**And** ISO 8601 timestamps are used
**And** Decimal precision preserved (2 decimals for USD)

## Tasks / Subtasks

- [ ] Design CSV export data model (AC: #1)
  - [ ] Create `internal/export/csv_exporter.go`
  - [ ] Define TradeExportRecord struct
  - [ ] Map database trade fields to CSV columns
  - [ ] Define CSV column headers
  - [ ] Define field ordering (Date first, Profit_Net last)
  - [ ] Document export format specification
  - [ ] Add support for custom field selection

- [ ] Implement trade data retrieval (AC: #1)
  - [ ] Create SQL query to fetch all trades
  - [ ] Add date range filtering (--from, --to flags)
  - [ ] Add exchange filtering (--exchange flag)
  - [ ] Add trading pair filtering (--pair flag)
  - [ ] Sort trades by timestamp (ascending)
  - [ ] Handle large result sets (batch processing)
  - [ ] Include both dry-run and live trades
  - [ ] Filter by dry_run flag if specified

- [ ] Implement CSV formatting (AC: #2)
  - [ ] Create CSV writer with proper encoding (UTF-8)
  - [ ] Write column headers
  - [ ] Format timestamp to ISO 8601
  - [ ] Format decimal numbers with 2 decimal places
  - [ ] Handle special characters in strings (escaping)
  - [ ] Use comma as delimiter
  - [ ] Use double quotes for text fields
  - [ ] Add proper line endings (CRLF for Windows compatibility)

- [ ] Implement CLI command `export-csv` (AC: #1)
  - [ ] Create `cmd/botctl/export_csv.go`
  - [ ] Add `export-csv` subcommand to botctl
  - [ ] Add --output flag (required, output file path)
  - [ ] Add --from flag (optional, start date)
  - [ ] Add --to flag (optional, end date)
  - [ ] Add --exchange flag (optional, filter by exchange)
  - [ ] Add --pair flag (optional, filter by trading pair)
  - [ ] Add --exclude-dry-run flag (optional, exclude simulated trades)
  - [ ] Add --format flag (optional, csv/json/xlsx for future)
  - [ ] Validate output file path (directory exists)
  - [ ] Confirm overwrite if file exists

- [ ] Implement date range parsing (AC: #1)
  - [ ] Parse --from date string (YYYY-MM-DD format)
  - [ ] Parse --to date string (YYYY-MM-DD format)
  - [ ] Validate date formats
  - [ ] Default --from to beginning of current fiscal year
  - [ ] Default --to to today
  - [ ] Handle invalid date inputs gracefully
  - [ ] Support relative dates (e.g., "30d", "1y")

- [ ] Implement CSV column mapping (AC: #1)
  - [ ] Map trade timestamp → Date column (ISO 8601)
  - [ ] Map trading pair → Pair column (e.g., "xDai/USDT")
  - [ ] Map amount USD → Amount column (2 decimals)
  - [ ] Map buy/sell prices → Price column (average)
  - [ ] Map total fees → Fees column (2 decimals)
  - [ ] Map buy exchange → Exchange_Buy column
  - [ ] Map sell exchange → Exchange_Sell column
  - [ ] Map net profit → Profit_Net column (2 decimals)
  - [ ] Add dry_run indicator column (Yes/No)

- [ ] Implement decimal precision formatting (AC: #2)
  - [ ] Format USD amounts to 2 decimal places
  - [ ] Format prices to 4 decimal places
  - [ ] Format percentages to 2 decimal places
  - [ ] Round using banker's rounding (round half to even)
  - [ ] Preserve trailing zeros (e.g., "100.00" not "100")
  - [ ] Format large numbers with thousands separators (optional)

- [ ] Implement Excel compatibility (AC: #2)
  - [ ] Test CSV opens in Microsoft Excel
  - [ ] Test CSV opens in Google Sheets
  - [ ] Test CSV opens in LibreOffice Calc
  - [ ] Ensure proper encoding (UTF-8 with BOM for Excel)
  - [ ] Ensure proper line endings (CRLF)
  - [ ] Ensure dates are recognized (ISO 8601)
  - [ ] Ensure numbers are recognized (not treated as text)
  - [ ] Handle special characters (accents, symbols)

- [ ] Implement export progress reporting
  - [ ] Display progress bar during export
  - [ ] Show number of trades processed
  - [ ] Show export file size
  - [ ] Display estimated time remaining
  - [ ] Show completion message with file path
  - [ ] Log export operation to bot.log
  - [ ] Display summary (total trades, date range)

- [ ] Implement error handling
  - [ ] Handle database connection errors
  - [ ] Handle file write permission errors
  - [ ] Handle disk space errors
  - [ ] Handle invalid date range errors
  - [ ] Handle no trades found (empty result)
  - [ ] Provide clear error messages
  - [ ] Clean up partial files on error
  - [ ] Log errors with full context

- [ ] Implement fiscal year detection
  - [ ] Detect user's fiscal year start (configurable)
  - [ ] Default to calendar year (January 1st)
  - [ ] Support custom fiscal year start (config file)
  - [ ] Calculate fiscal year boundaries
  - [ ] Add --fiscal-year flag (e.g., --fiscal-year 2026)
  - [ ] Display fiscal year in summary
  - [ ] Document fiscal year configuration

- [ ] Implement export validation
  - [ ] Verify all trades from database are exported
  - [ ] Verify CSV row count matches trade count
  - [ ] Verify no duplicate trades in export
  - [ ] Verify all required columns present
  - [ ] Verify no null values in required fields
  - [ ] Verify decimal precision correct
  - [ ] Verify date formatting correct
  - [ ] Log validation results

- [ ] Implement dry-run vs live trade filtering
  - [ ] Add dry_run column to CSV (boolean)
  - [ ] Default: include both dry-run and live trades
  - [ ] Flag --exclude-dry-run to filter out simulated trades
  - [ ] Flag --only-dry-run to export only simulated trades
  - [ ] Display count of dry-run vs live trades
  - [ ] Color-code in summary (optional)
  - [ ] Document filtering behavior

- [ ] Create comprehensive unit tests
  - [ ] Test TradeExportRecord struct mapping
  - [ ] Test CSV formatting functions
  - [ ] Test date range parsing
  - [ ] Test decimal precision formatting
  - [ ] Test column header generation
  - [ ] Test data escaping (commas, quotes)
  - [ ] Test empty result set handling
  - [ ] Test large dataset handling (10000+ trades)
  - [ ] Test special characters in data
  - [ ] Test fiscal year calculation

- [ ] Create integration tests
  - [ ] Test full export flow (database → CSV file)
  - [ ] Test export with date range filter
  - [ ] Test export with exchange filter
  - [ ] Test export with pair filter
  - [ ] Test export with dry-run filter
  - [ ] Test CSV file can be read back
  - [ ] Test Excel compatibility (if possible)
  - [ ] Test concurrent exports
  - [ ] Test export interruption and cleanup

- [ ] Create manual testing scripts
  - [ ] Script to generate test trades (various dates)
  - [ ] Script to export and verify CSV
  - [ ] Script to test Excel import
  - [ ] Script to test Google Sheets import
  - [ ] Script to test LibreOffice Calc import
  - [ ] Script to verify fiscal year filtering
  - [ ] Document manual testing procedure

- [ ] Implement export templates
  - [ ] Create default CSV template
  - [ ] Create French tax authority template (DGFiP)
  - [ ] Create accountant-friendly template
  - [ ] Add --template flag (default, dgfip, accountant)
  - [ ] Document template formats
  - [ ] Support custom templates (future)

- [ ] Implement summary statistics
  - [ ] Calculate total trades exported
  - [ ] Calculate total profit/loss
  - [ ] Calculate profit by exchange
  - [ ] Calculate profit by trading pair
  - [ ] Calculate total fees paid
  - [ ] Display summary after export
  - [ ] Add --summary-only flag (no CSV export)
  - [ ] Format summary for readability

- [ ] Add export metadata
  - [ ] Add export timestamp to CSV header
  - [ ] Add bot version to CSV header
  - [ ] Add filter criteria to CSV header
  - [ ] Add total trades count to footer
  - [ ] Add export command to CSV header (for audit)
  - [ ] Make metadata optional (--no-metadata flag)
  - [ ] Document metadata format

- [ ] Implement XLSX export support (future)
  - [ ] Add --format xlsx flag
  - [ ] Use excelize library for XLSX generation
  - [ ] Create formatted Excel file with headers
  - [ ] Add formulas for totals
  - [ ] Add conditional formatting (profit/loss colors)
  - [ ] Create separate sheets (trades, summary)
  - [ ] Document XLSX export format

- [ ] Update documentation
  - [ ] Document export-csv command usage
  - [ ] Document CSV file format specification
  - [ ] Document filtering options
  - [ ] Document fiscal year configuration
  - [ ] Provide example export commands
  - [ ] Provide example CSV output
  - [ ] Create troubleshooting guide for export issues
  - [ ] Document Excel import procedure

## Dev Notes

### Architecture Reference

**CRITICAL:** This story implements CSV export for fiscal compliance:
- **FR44:** User #0 peut exporter l'historique des trades au format CSV pour déclaration fiscale (Post-MVP)
- **NFR-COMP-2:** Rétention logs ≥90j, export CSV fiscal
- **FR37:** Persistence immutable trades SQLite
- **FR39:** Consultation directe SQLite forensics

See: `_bmad-output/planning-artifacts/epics.md` lines 1602-1621 for Epic 6 Story 6.5 details.

### CSV Export Data Model

**Trade Export Record Structure:**

```go
// internal/export/csv_exporter.go
package export

import (
	"encoding/csv"
	"fmt"
	"io"
	"time"

	"github.com/marcel/bot_Abritage/internal/storage"
)

// TradeExportRecord represents a trade record for CSV export.
type TradeExportRecord struct {
	Date         string  `csv:"Date"`           // ISO 8601 timestamp
	Pair         string  `csv:"Pair"`           // e.g., "xDai/USDT"
	Amount       string  `csv:"Amount"`         // USD amount (2 decimals)
	Price        string  `csv:"Price"`          // Average price (4 decimals)
	Fees         string  `csv:"Fees"`           // Total fees (2 decimals)
	ExchangeBuy  string  `csv:"Exchange_Buy"`   // Buy exchange name
	ExchangeSell string  `csv:"Exchange_Sell"`  // Sell exchange name
	ProfitNet    string  `csv:"Profit_Net"`     // Net profit (2 decimals)
	DryRun       string  `csv:"Dry_Run"`        // "Yes" or "No"
}

// CSVExporter exports trade data to CSV format.
type CSVExporter struct {
	store storage.Store
}

// NewCSVExporter creates a new CSV exporter.
func NewCSVExporter(store storage.Store) *CSVExporter {
	return &CSVExporter{
		store: store,
	}
}

// ExportOptions contains options for CSV export.
type ExportOptions struct {
	// File output
	OutputPath string // Required: output file path

	// Filtering
	FromDate       *time.Time // Optional: start date (inclusive)
	ToDate         *time.Time // Optional: end date (inclusive)
	Exchange       string     // Optional: filter by exchange
	TradingPair    string     // Optional: filter by trading pair
	ExcludeDryRun  bool       // Optional: exclude dry-run trades
	OnlyDryRun     bool       // Optional: only dry-run trades

	// Formatting
	IncludeMetadata bool   // Include export metadata in header
	Template        string // Template: "default", "dgfip", "accountant"

	// Progress callback
	OnProgress func(processed, total int)
}

// CSVHeaders returns the CSV column headers.
func CSVHeaders() []string {
	return []string{
		"Date",
		"Pair",
		"Amount",
		"Price",
		"Fees",
		"Exchange_Buy",
		"Exchange_Sell",
		"Profit_Net",
		"Dry_Run",
	}
}
```

### CSV Export Implementation

**Main Export Function:**

```go
// Export exports trades to CSV file.
func (e *CSVExporter) Export(ctx context.Context, opts ExportOptions) (*ExportResult, error) {
	// Validate options
	if err := e.validateOptions(opts); err != nil {
		return nil, fmt.Errorf("invalid export options: %w", err)
	}

	log.Info().
		Str("output_path", opts.OutputPath).
		Interface("from_date", opts.FromDate).
		Interface("to_date", opts.ToDate).
		Msg("starting CSV export")

	// Open output file
	file, err := os.Create(opts.OutputPath)
	if err != nil {
		return nil, fmt.Errorf("creating output file: %w", err)
	}
	defer file.Close()

	// Write UTF-8 BOM for Excel compatibility
	if _, err := file.Write([]byte{0xEF, 0xBB, 0xBF}); err != nil {
		return nil, fmt.Errorf("writing BOM: %w", err)
	}

	// Create CSV writer
	writer := csv.NewWriter(file)
	defer writer.Flush()

	// Write metadata (if enabled)
	if opts.IncludeMetadata {
		if err := e.writeMetadata(writer, opts); err != nil {
			return nil, fmt.Errorf("writing metadata: %w", err)
		}
	}

	// Write headers
	if err := writer.Write(CSVHeaders()); err != nil {
		return nil, fmt.Errorf("writing headers: %w", err)
	}

	// Fetch trades from database
	trades, err := e.fetchTrades(ctx, opts)
	if err != nil {
		return nil, fmt.Errorf("fetching trades: %w", err)
	}

	log.Info().
		Int("trade_count", len(trades)).
		Msg("fetched trades from database")

	// Export trades
	result := &ExportResult{
		TotalTrades: len(trades),
		StartDate:   opts.FromDate,
		EndDate:     opts.ToDate,
		FilePath:    opts.OutputPath,
	}

	for i, trade := range trades {
		// Convert trade to export record
		record := e.convertToExportRecord(trade)

		// Write CSV row
		row := []string{
			record.Date,
			record.Pair,
			record.Amount,
			record.Price,
			record.Fees,
			record.ExchangeBuy,
			record.ExchangeSell,
			record.ProfitNet,
			record.DryRun,
		}

		if err := writer.Write(row); err != nil {
			return nil, fmt.Errorf("writing row %d: %w", i, err)
		}

		// Update progress
		if opts.OnProgress != nil {
			opts.OnProgress(i+1, len(trades))
		}

		// Update result stats
		result.TotalProfit += trade.NetProfit
		result.TotalFees += trade.TotalFees
		if trade.DryRun {
			result.DryRunTrades++
		} else {
			result.LiveTrades++
		}
	}

	// Flush CSV writer
	writer.Flush()
	if err := writer.Error(); err != nil {
		return nil, fmt.Errorf("flushing CSV writer: %w", err)
	}

	log.Info().
		Str("file_path", opts.OutputPath).
		Int("total_trades", result.TotalTrades).
		Float64("total_profit", result.TotalProfit).
		Msg("CSV export completed successfully")

	return result, nil
}

// ExportResult contains the result of CSV export.
type ExportResult struct {
	TotalTrades  int        `json:"total_trades"`
	LiveTrades   int        `json:"live_trades"`
	DryRunTrades int        `json:"dry_run_trades"`
	TotalProfit  float64    `json:"total_profit"`
	TotalFees    float64    `json:"total_fees"`
	StartDate    *time.Time `json:"start_date,omitempty"`
	EndDate      *time.Time `json:"end_date,omitempty"`
	FilePath     string     `json:"file_path"`
	ExportedAt   time.Time  `json:"exported_at"`
}

// validateOptions validates export options.
func (e *CSVExporter) validateOptions(opts ExportOptions) error {
	// Output path required
	if opts.OutputPath == "" {
		return fmt.Errorf("output path is required")
	}

	// Validate date range
	if opts.FromDate != nil && opts.ToDate != nil {
		if opts.FromDate.After(*opts.ToDate) {
			return fmt.Errorf("from_date cannot be after to_date")
		}
	}

	// Validate mutually exclusive flags
	if opts.ExcludeDryRun && opts.OnlyDryRun {
		return fmt.Errorf("--exclude-dry-run and --only-dry-run are mutually exclusive")
	}

	// Validate output directory exists
	dir := filepath.Dir(opts.OutputPath)
	if _, err := os.Stat(dir); os.IsNotExist(err) {
		return fmt.Errorf("output directory does not exist: %s", dir)
	}

	return nil
}

// writeMetadata writes export metadata to CSV.
func (e *CSVExporter) writeMetadata(writer *csv.Writer, opts ExportOptions) error {
	// Write comment lines (Excel will ignore lines starting with #)
	metadata := [][]string{
		{"# bot_Abritage Trade Export"},
		{"# Export Date:", time.Now().Format(time.RFC3339)},
		{"# Bot Version:", version.Version},
	}

	if opts.FromDate != nil {
		metadata = append(metadata, []string{"# From Date:", opts.FromDate.Format("2006-01-02")})
	}
	if opts.ToDate != nil {
		metadata = append(metadata, []string{"# To Date:", opts.ToDate.Format("2006-01-02")})
	}
	if opts.Exchange != "" {
		metadata = append(metadata, []string{"# Exchange Filter:", opts.Exchange})
	}
	if opts.TradingPair != "" {
		metadata = append(metadata, []string{"# Trading Pair Filter:", opts.TradingPair})
	}

	// Write metadata rows
	for _, row := range metadata {
		if err := writer.Write(row); err != nil {
			return err
		}
	}

	// Write blank line separator
	if err := writer.Write([]string{""}); err != nil {
		return err
	}

	return nil
}

// fetchTrades fetches trades from database with filtering.
func (e *CSVExporter) fetchTrades(ctx context.Context, opts ExportOptions) ([]*storage.Trade, error) {
	// Build query filters
	filters := storage.TradeFilters{
		FromDate:    opts.FromDate,
		ToDate:      opts.ToDate,
		Exchange:    opts.Exchange,
		TradingPair: opts.TradingPair,
	}

	// Dry-run filtering
	if opts.ExcludeDryRun {
		dryRun := false
		filters.DryRun = &dryRun
	} else if opts.OnlyDryRun {
		dryRun := true
		filters.DryRun = &dryRun
	}

	// Fetch trades from database
	trades, err := e.store.ListTrades(ctx, filters)
	if err != nil {
		return nil, fmt.Errorf("querying trades: %w", err)
	}

	return trades, nil
}

// convertToExportRecord converts a database trade to export record.
func (e *CSVExporter) convertToExportRecord(trade *storage.Trade) *TradeExportRecord {
	// Format dry-run indicator
	dryRun := "No"
	if trade.DryRun {
		dryRun = "Yes"
	}

	// Calculate average price (buy + sell / 2)
	avgPrice := (trade.BuyPrice + trade.SellPrice) / 2.0

	return &TradeExportRecord{
		Date:         trade.Timestamp.Format(time.RFC3339), // ISO 8601
		Pair:         trade.TradingPair,
		Amount:       formatDecimal(trade.AmountUSD, 2),
		Price:        formatDecimal(avgPrice, 4),
		Fees:         formatDecimal(trade.TotalFees, 2),
		ExchangeBuy:  trade.BuyExchange,
		ExchangeSell: trade.SellExchange,
		ProfitNet:    formatDecimal(trade.NetProfit, 2),
		DryRun:       dryRun,
	}
}

// formatDecimal formats a float64 to string with specified decimal places.
func formatDecimal(value float64, decimals int) string {
	format := fmt.Sprintf("%%.%df", decimals)
	return fmt.Sprintf(format, value)
}
```

### CLI Command Implementation

**botctl export-csv Command:**

```go
// cmd/botctl/export_csv.go
package main

import (
	"context"
	"fmt"
	"os"
	"time"

	"github.com/spf13/cobra"
	"github.com/rs/zerolog/log"

	"github.com/marcel/bot_Abritage/internal/export"
	"github.com/marcel/bot_Abritage/internal/storage"
)

var (
	exportOutputPath    string
	exportFromDate      string
	exportToDate        string
	exportExchange      string
	exportPair          string
	exportExcludeDryRun bool
	exportOnlyDryRun    bool
	exportNoMetadata    bool
	exportTemplate      string
	exportFiscalYear    int
)

var exportCSVCmd = &cobra.Command{
	Use:   "export-csv",
	Short: "Exporter l'historique des trades au format CSV",
	Long: `Exporter l'historique des trades au format CSV pour déclaration fiscale.

Le fichier CSV généré contient les colonnes suivantes:
  - Date: Timestamp ISO 8601 du trade
  - Pair: Paire de trading (e.g., "xDai/USDT")
  - Amount: Montant en USD (2 décimales)
  - Price: Prix moyen (4 décimales)
  - Fees: Frais totaux en USD (2 décimales)
  - Exchange_Buy: Exchange d'achat
  - Exchange_Sell: Exchange de vente
  - Profit_Net: Profit net en USD (2 décimales)
  - Dry_Run: "Yes" pour simulation, "No" pour trades réels

Exemples:
  # Exporter tous les trades
  botctl export-csv --output trades_2026.csv

  # Exporter trades d'une période
  botctl export-csv --output trades_jan2026.csv --from 2026-01-01 --to 2026-01-31

  # Exporter uniquement les trades réels (exclure dry-run)
  botctl export-csv --output trades_live.csv --exclude-dry-run

  # Exporter trades d'un exchange spécifique
  botctl export-csv --output trades_ascendex.csv --exchange AscendEX

  # Exporter trades de l'année fiscale 2026
  botctl export-csv --output trades_fiscal_2026.csv --fiscal-year 2026
`,
	RunE: runExportCSV,
}

func init() {
	rootCmd.AddCommand(exportCSVCmd)

	exportCSVCmd.Flags().StringVarP(&exportOutputPath, "output", "o", "", "Chemin du fichier CSV de sortie (requis)")
	exportCSVCmd.MarkFlagRequired("output")

	exportCSVCmd.Flags().StringVar(&exportFromDate, "from", "", "Date de début (format YYYY-MM-DD)")
	exportCSVCmd.Flags().StringVar(&exportToDate, "to", "", "Date de fin (format YYYY-MM-DD)")
	exportCSVCmd.Flags().StringVar(&exportExchange, "exchange", "", "Filtrer par exchange (AscendEX, MtPelerin)")
	exportCSVCmd.Flags().StringVar(&exportPair, "pair", "", "Filtrer par paire de trading (e.g., xDai/USDT)")
	exportCSVCmd.Flags().BoolVar(&exportExcludeDryRun, "exclude-dry-run", false, "Exclure les trades dry-run")
	exportCSVCmd.Flags().BoolVar(&exportOnlyDryRun, "only-dry-run", false, "Exporter uniquement les trades dry-run")
	exportCSVCmd.Flags().BoolVar(&exportNoMetadata, "no-metadata", false, "Ne pas inclure les métadonnées dans le fichier")
	exportCSVCmd.Flags().StringVar(&exportTemplate, "template", "default", "Template CSV (default, dgfip, accountant)")
	exportCSVCmd.Flags().IntVar(&exportFiscalYear, "fiscal-year", 0, "Année fiscale (e.g., 2026)")
}

func runExportCSV(cmd *cobra.Command, args []string) error {
	ctx := context.Background()

	// Connect to database
	store, err := storage.NewSQLiteStore(getDatabasePath())
	if err != nil {
		return fmt.Errorf("connexion base de données: %w", err)
	}
	defer store.Close()

	// Parse date filters
	var fromDate, toDate *time.Time

	if exportFiscalYear > 0 {
		// Use fiscal year boundaries
		fiscalStart := getFiscalYearStart(exportFiscalYear)
		fiscalEnd := fiscalStart.AddDate(1, 0, 0).Add(-1 * time.Second)
		fromDate = &fiscalStart
		toDate = &fiscalEnd
	} else {
		// Parse explicit dates
		if exportFromDate != "" {
			d, err := time.Parse("2006-01-02", exportFromDate)
			if err != nil {
				return fmt.Errorf("format date invalide --from: %w", err)
			}
			fromDate = &d
		}

		if exportToDate != "" {
			d, err := time.Parse("2006-01-02", exportToDate)
			if err != nil {
				return fmt.Errorf("format date invalide --to: %w", err)
			}
			// Set to end of day
			d = d.Add(23*time.Hour + 59*time.Minute + 59*time.Second)
			toDate = &d
		}
	}

	// Check if output file exists
	if _, err := os.Stat(exportOutputPath); err == nil {
		// File exists - confirm overwrite
		fmt.Printf("Le fichier %s existe déjà. Écraser? (y/N): ", exportOutputPath)
		var response string
		fmt.Scanln(&response)
		if response != "y" && response != "Y" {
			fmt.Println("Export annulé.")
			return nil
		}
	}

	// Build export options
	opts := export.ExportOptions{
		OutputPath:      exportOutputPath,
		FromDate:        fromDate,
		ToDate:          toDate,
		Exchange:        exportExchange,
		TradingPair:     exportPair,
		ExcludeDryRun:   exportExcludeDryRun,
		OnlyDryRun:      exportOnlyDryRun,
		IncludeMetadata: !exportNoMetadata,
		Template:        exportTemplate,
		OnProgress: func(processed, total int) {
			// Display progress bar
			percent := float64(processed) / float64(total) * 100.0
			fmt.Printf("\rExport en cours: %d/%d trades (%.1f%%)   ", processed, total, percent)
		},
	}

	// Create exporter
	exporter := export.NewCSVExporter(store)

	// Execute export
	fmt.Println("Démarrage de l'export CSV...")
	result, err := exporter.Export(ctx, opts)
	if err != nil {
		return fmt.Errorf("échec de l'export: %w", err)
	}

	// Print results
	fmt.Printf("\n\n✓ Export CSV terminé avec succès!\n\n")
	fmt.Printf("Fichier de sortie: %s\n", result.FilePath)
	fmt.Printf("Trades exportés:   %d (dont %d live, %d dry-run)\n", result.TotalTrades, result.LiveTrades, result.DryRunTrades)
	fmt.Printf("Profit total:      %.2f USD\n", result.TotalProfit)
	fmt.Printf("Frais totaux:      %.2f USD\n", result.TotalFees)

	if result.StartDate != nil {
		fmt.Printf("Période:           %s → %s\n",
			result.StartDate.Format("2006-01-02"),
			result.EndDate.Format("2006-01-02"))
	}

	fmt.Printf("\nVous pouvez maintenant ouvrir le fichier dans Excel ou Google Sheets.\n")

	// Log export operation
	log.Info().
		Str("file_path", result.FilePath).
		Int("total_trades", result.TotalTrades).
		Float64("total_profit", result.TotalProfit).
		Msg("CSV export completed via CLI")

	return nil
}

// getFiscalYearStart returns the start of the fiscal year.
// Default: January 1st (can be configured in future).
func getFiscalYearStart(year int) time.Time {
	// TODO: Make fiscal year start configurable via config file
	// For now, default to calendar year (January 1st)
	return time.Date(year, time.January, 1, 0, 0, 0, 0, time.UTC)
}

// getDatabasePath returns the path to the SQLite database.
func getDatabasePath() string {
	homeDir, _ := os.UserHomeDir()
	return filepath.Join(homeDir, ".bot-abritage", "trades.db")
}
```

### Date Range Parsing

**Flexible Date Parsing:**

```go
// internal/export/date_parser.go
package export

import (
	"fmt"
	"strconv"
	"strings"
	"time"
)

// ParseDateRange parses date range strings with support for relative dates.
func ParseDateRange(fromStr, toStr string) (*time.Time, *time.Time, error) {
	var fromDate, toDate *time.Time

	// Parse from date
	if fromStr != "" {
		d, err := parseDate(fromStr)
		if err != nil {
			return nil, nil, fmt.Errorf("parsing from date: %w", err)
		}
		fromDate = &d
	}

	// Parse to date
	if toStr != "" {
		d, err := parseDate(toStr)
		if err != nil {
			return nil, nil, fmt.Errorf("parsing to date: %w", err)
		}
		// Set to end of day
		d = d.Add(23*time.Hour + 59*time.Minute + 59*time.Second)
		toDate = &d
	}

	// Validate range
	if fromDate != nil && toDate != nil {
		if fromDate.After(*toDate) {
			return nil, nil, fmt.Errorf("from date cannot be after to date")
		}
	}

	return fromDate, toDate, nil
}

// parseDate parses a date string (absolute or relative).
func parseDate(s string) (time.Time, error) {
	s = strings.TrimSpace(s)

	// Try absolute date formats
	formats := []string{
		"2006-01-02",                // YYYY-MM-DD
		"2006-01-02T15:04:05Z07:00", // ISO 8601
		"02/01/2006",                // DD/MM/YYYY (French format)
	}

	for _, format := range formats {
		if t, err := time.Parse(format, s); err == nil {
			return t, nil
		}
	}

	// Try relative date (e.g., "7d", "30d", "1y")
	if len(s) >= 2 {
		unit := s[len(s)-1:]
		valueStr := s[:len(s)-1]
		value, err := strconv.Atoi(valueStr)
		if err == nil {
			now := time.Now()
			switch unit {
			case "d":
				return now.AddDate(0, 0, -value), nil
			case "w":
				return now.AddDate(0, 0, -value*7), nil
			case "m":
				return now.AddDate(0, -value, 0), nil
			case "y":
				return now.AddDate(-value, 0, 0), nil
			}
		}
	}

	return time.Time{}, fmt.Errorf("invalid date format: %q (expected YYYY-MM-DD, or relative like '30d')", s)
}
```

### Excel Compatibility

**UTF-8 BOM and Formatting:**

```go
// internal/export/excel_compat.go
package export

import (
	"encoding/csv"
	"io"
)

// NewExcelCompatibleCSVWriter creates a CSV writer optimized for Excel.
func NewExcelCompatibleCSVWriter(w io.Writer) *csv.Writer {
	writer := csv.NewWriter(w)

	// Use comma as delimiter (default)
	writer.Comma = ','

	// Use CRLF line endings for Windows/Excel compatibility
	writer.UseCRLF = true

	return writer
}

// WriteUTF8BOM writes UTF-8 BOM (Byte Order Mark) for Excel recognition.
// Excel requires BOM to properly detect UTF-8 encoding.
func WriteUTF8BOM(w io.Writer) error {
	// UTF-8 BOM: EF BB BF
	bom := []byte{0xEF, 0xBB, 0xBF}
	_, err := w.Write(bom)
	return err
}
```

### Fiscal Year Support

**Fiscal Year Configuration:**

```go
// internal/export/fiscal_year.go
package export

import (
	"time"
)

// FiscalYearConfig contains fiscal year configuration.
type FiscalYearConfig struct {
	StartMonth int // 1-12 (1 = January, default for calendar year)
	StartDay   int // 1-31
}

// DefaultFiscalYearConfig returns default calendar year config.
func DefaultFiscalYearConfig() FiscalYearConfig {
	return FiscalYearConfig{
		StartMonth: 1,  // January
		StartDay:   1,  // 1st
	}
}

// GetFiscalYearBounds returns the start and end dates of a fiscal year.
func GetFiscalYearBounds(year int, config FiscalYearConfig) (start, end time.Time) {
	// Fiscal year starts on configured month/day
	start = time.Date(year, time.Month(config.StartMonth), config.StartDay, 0, 0, 0, 0, time.UTC)

	// Fiscal year ends on day before next fiscal year start
	end = start.AddDate(1, 0, 0).Add(-1 * time.Second)

	return start, end
}

// GetCurrentFiscalYear returns the current fiscal year number.
func GetCurrentFiscalYear(config FiscalYearConfig) int {
	now := time.Now()

	// If we're before the fiscal year start, we're in previous year's fiscal year
	fiscalStart := time.Date(now.Year(), time.Month(config.StartMonth), config.StartDay, 0, 0, 0, 0, time.UTC)

	if now.Before(fiscalStart) {
		return now.Year() - 1
	}

	return now.Year()
}
```

### Export Templates

**Template Support:**

```go
// internal/export/templates.go
package export

import (
	"fmt"
)

// ExportTemplate defines a CSV export template.
type ExportTemplate struct {
	Name        string
	Description string
	Headers     []string
	Converter   func(*storage.Trade) []string
}

// GetTemplate returns an export template by name.
func GetTemplate(name string) (*ExportTemplate, error) {
	templates := map[string]*ExportTemplate{
		"default":    DefaultTemplate(),
		"dgfip":      DGFiPTemplate(),
		"accountant": AccountantTemplate(),
	}

	template, ok := templates[name]
	if !ok {
		return nil, fmt.Errorf("unknown template: %q (available: default, dgfip, accountant)", name)
	}

	return template, nil
}

// DefaultTemplate returns the default export template.
func DefaultTemplate() *ExportTemplate {
	return &ExportTemplate{
		Name:        "default",
		Description: "Format CSV standard pour comptabilité",
		Headers: []string{
			"Date",
			"Pair",
			"Amount",
			"Price",
			"Fees",
			"Exchange_Buy",
			"Exchange_Sell",
			"Profit_Net",
			"Dry_Run",
		},
		Converter: func(trade *storage.Trade) []string {
			dryRun := "No"
			if trade.DryRun {
				dryRun = "Yes"
			}
			avgPrice := (trade.BuyPrice + trade.SellPrice) / 2.0

			return []string{
				trade.Timestamp.Format(time.RFC3339),
				trade.TradingPair,
				formatDecimal(trade.AmountUSD, 2),
				formatDecimal(avgPrice, 4),
				formatDecimal(trade.TotalFees, 2),
				trade.BuyExchange,
				trade.SellExchange,
				formatDecimal(trade.NetProfit, 2),
				dryRun,
			}
		},
	}
}

// DGFiPTemplate returns French tax authority compatible template.
func DGFiPTemplate() *ExportTemplate {
	return &ExportTemplate{
		Name:        "dgfip",
		Description: "Format compatible DGFiP (Direction Générale des Finances Publiques)",
		Headers: []string{
			"Date_Operation",        // Date opération
			"Nature_Operation",      // Nature opération (Achat/Vente)
			"Montant_EUR",           // Montant en EUR
			"Crypto_Actif",          // Actif numérique
			"Prix_Unitaire_EUR",     // Prix unitaire
			"Frais_EUR",             // Frais
			"Plus_Value_EUR",        // Plus-value
			"Plateforme_Achat",      // Plateforme achat
			"Plateforme_Vente",      // Plateforme vente
		},
		Converter: func(trade *storage.Trade) []string {
			avgPrice := (trade.BuyPrice + trade.SellPrice) / 2.0

			return []string{
				trade.Timestamp.Format("02/01/2006"),      // French date format
				"Arbitrage",                               // Nature: Arbitrage
				formatDecimal(trade.AmountUSD, 2),         // Montant (USD approximation)
				extractCrypto(trade.TradingPair),          // Crypto asset (xDai)
				formatDecimal(avgPrice, 4),                // Prix unitaire
				formatDecimal(trade.TotalFees, 2),         // Frais
				formatDecimal(trade.NetProfit, 2),         // Plus-value
				trade.BuyExchange,                         // Plateforme achat
				trade.SellExchange,                        // Plateforme vente
			}
		},
	}
}

// AccountantTemplate returns accountant-friendly template.
func AccountantTemplate() *ExportTemplate {
	return &ExportTemplate{
		Name:        "accountant",
		Description: "Format comptable détaillé",
		Headers: []string{
			"Date",
			"Heure",
			"Paire",
			"Type",                  // Achat/Vente
			"Montant_USD",
			"Prix_Achat",
			"Prix_Vente",
			"Frais_Achat",
			"Frais_Vente",
			"Frais_Total",
			"Profit_Brut",
			"Profit_Net",
			"Exchange_Achat",
			"Exchange_Vente",
			"Simulation",
		},
		Converter: func(trade *storage.Trade) []string {
			simulation := "Non"
			if trade.DryRun {
				simulation = "Oui"
			}

			// Calculate buy/sell fees (assume 50/50 split if not detailed)
			buyFee := trade.TotalFees / 2.0
			sellFee := trade.TotalFees / 2.0
			grossProfit := trade.NetProfit + trade.TotalFees

			return []string{
				trade.Timestamp.Format("2006-01-02"),      // Date
				trade.Timestamp.Format("15:04:05"),        // Heure
				trade.TradingPair,                         // Paire
				"Arbitrage",                               // Type
				formatDecimal(trade.AmountUSD, 2),         // Montant
				formatDecimal(trade.BuyPrice, 4),          // Prix achat
				formatDecimal(trade.SellPrice, 4),         // Prix vente
				formatDecimal(buyFee, 2),                  // Frais achat
				formatDecimal(sellFee, 2),                 // Frais vente
				formatDecimal(trade.TotalFees, 2),         // Frais total
				formatDecimal(grossProfit, 2),             // Profit brut
				formatDecimal(trade.NetProfit, 2),         // Profit net
				trade.BuyExchange,                         // Exchange achat
				trade.SellExchange,                        // Exchange vente
				simulation,                                // Simulation
			}
		},
	}
}

// extractCrypto extracts crypto asset from trading pair.
func extractCrypto(pair string) string {
	// Extract first part of pair (e.g., "xDai/USDT" → "xDai")
	parts := strings.Split(pair, "/")
	if len(parts) > 0 {
		return parts[0]
	}
	return pair
}
```

### Database Query Filters

**Trade Filtering in Storage Layer:**

```go
// Add to internal/storage/trades.go

// TradeFilters contains filters for trade queries.
type TradeFilters struct {
	FromDate    *time.Time
	ToDate      *time.Time
	Exchange    string
	TradingPair string
	DryRun      *bool // nil = all, true = dry-run only, false = live only
}

// ListTrades fetches trades from database with filters.
// SQL query with sqlc:
// -- name: ListTradesWithFilters :many
// SELECT * FROM trades
// WHERE
//   (@from_date::timestamp IS NULL OR timestamp >= @from_date)
//   AND (@to_date::timestamp IS NULL OR timestamp <= @to_date)
//   AND (@exchange::text IS NULL OR buy_exchange = @exchange OR sell_exchange = @exchange)
//   AND (@pair::text IS NULL OR trading_pair = @pair)
//   AND (@dry_run::boolean IS NULL OR dry_run = @dry_run)
// ORDER BY timestamp ASC;
```

### Unit Tests

**CSV Exporter Tests:**

```go
// internal/export/csv_exporter_test.go
package export

import (
	"context"
	"os"
	"path/filepath"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/storage"
)

func TestCSVExporter_Export_Success(t *testing.T) {
	// Create in-memory database
	store, err := storage.NewSQLiteStore(":memory:")
	require.NoError(t, err)
	defer store.Close()

	// Insert test trades
	ctx := context.Background()
	trades := createTestTrades()
	for _, trade := range trades {
		err := store.InsertTrade(ctx, trade)
		require.NoError(t, err)
	}

	// Create temp output file
	tmpDir := t.TempDir()
	outputPath := filepath.Join(tmpDir, "trades.csv")

	// Create exporter
	exporter := NewCSVExporter(store)

	// Execute export
	opts := ExportOptions{
		OutputPath:      outputPath,
		IncludeMetadata: false,
	}

	result, err := exporter.Export(ctx, opts)
	require.NoError(t, err)
	require.NotNil(t, result)

	// Verify result
	assert.Equal(t, len(trades), result.TotalTrades)
	assert.Equal(t, outputPath, result.FilePath)

	// Verify file exists
	_, err = os.Stat(outputPath)
	assert.NoError(t, err)

	// Verify file content
	content, err := os.ReadFile(outputPath)
	require.NoError(t, err)

	// Check headers present
	assert.Contains(t, string(content), "Date,Pair,Amount,Price,Fees")

	// Check at least one data row
	assert.Contains(t, string(content), "xDai/USDT")
}

func TestCSVExporter_Export_WithDateFilter(t *testing.T) {
	store, err := storage.NewSQLiteStore(":memory:")
	require.NoError(t, err)
	defer store.Close()

	ctx := context.Background()

	// Insert trades with different dates
	trade1 := createTestTrade(time.Date(2026, 1, 1, 12, 0, 0, 0, time.UTC))
	trade2 := createTestTrade(time.Date(2026, 2, 1, 12, 0, 0, 0, time.UTC))
	trade3 := createTestTrade(time.Date(2026, 3, 1, 12, 0, 0, 0, time.UTC))

	store.InsertTrade(ctx, trade1)
	store.InsertTrade(ctx, trade2)
	store.InsertTrade(ctx, trade3)

	// Export only February trades
	tmpDir := t.TempDir()
	outputPath := filepath.Join(tmpDir, "trades_feb.csv")

	fromDate := time.Date(2026, 2, 1, 0, 0, 0, 0, time.UTC)
	toDate := time.Date(2026, 2, 28, 23, 59, 59, 0, time.UTC)

	exporter := NewCSVExporter(store)
	opts := ExportOptions{
		OutputPath: outputPath,
		FromDate:   &fromDate,
		ToDate:     &toDate,
	}

	result, err := exporter.Export(ctx, opts)
	require.NoError(t, err)

	// Should only export 1 trade (February)
	assert.Equal(t, 1, result.TotalTrades)
}

func TestCSVExporter_Export_ExcludeDryRun(t *testing.T) {
	store, err := storage.NewSQLiteStore(":memory:")
	require.NoError(t, err)
	defer store.Close()

	ctx := context.Background()

	// Insert mix of dry-run and live trades
	tradeLive1 := createTestTrade(time.Now())
	tradeLive1.DryRun = false

	tradeDryRun := createTestTrade(time.Now())
	tradeDryRun.DryRun = true

	tradeLive2 := createTestTrade(time.Now())
	tradeLive2.DryRun = false

	store.InsertTrade(ctx, tradeLive1)
	store.InsertTrade(ctx, tradeDryRun)
	store.InsertTrade(ctx, tradeLive2)

	// Export excluding dry-run
	tmpDir := t.TempDir()
	outputPath := filepath.Join(tmpDir, "trades_live.csv")

	exporter := NewCSVExporter(store)
	opts := ExportOptions{
		OutputPath:    outputPath,
		ExcludeDryRun: true,
	}

	result, err := exporter.Export(ctx, opts)
	require.NoError(t, err)

	// Should only export 2 live trades
	assert.Equal(t, 2, result.TotalTrades)
	assert.Equal(t, 2, result.LiveTrades)
	assert.Equal(t, 0, result.DryRunTrades)
}

func TestFormatDecimal(t *testing.T) {
	tests := []struct {
		name     string
		value    float64
		decimals int
		want     string
	}{
		{
			name:     "2 decimals",
			value:    100.123,
			decimals: 2,
			want:     "100.12",
		},
		{
			name:     "preserve trailing zeros",
			value:    100.0,
			decimals: 2,
			want:     "100.00",
		},
		{
			name:     "4 decimals for price",
			value:    0.9999,
			decimals: 4,
			want:     "0.9999",
		},
		{
			name:     "rounding",
			value:    100.125,
			decimals: 2,
			want:     "100.12", // Banker's rounding (round half to even)
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := formatDecimal(tt.value, tt.decimals)
			assert.Equal(t, tt.want, got)
		})
	}
}

func createTestTrades() []*storage.Trade {
	return []*storage.Trade{
		createTestTrade(time.Date(2026, 1, 15, 10, 30, 0, 0, time.UTC)),
		createTestTrade(time.Date(2026, 1, 20, 14, 45, 0, 0, time.UTC)),
		createTestTrade(time.Date(2026, 2, 5, 9, 15, 0, 0, time.UTC)),
	}
}

func createTestTrade(timestamp time.Time) *storage.Trade {
	return &storage.Trade{
		TradeID:      uuid.New().String(),
		Timestamp:    timestamp,
		TradingPair:  "xDai/USDT",
		BuyExchange:  "AscendEX",
		SellExchange: "MtPelerin",
		AmountUSD:    100.00,
		BuyPrice:     0.9900,
		SellPrice:    1.0100,
		TotalFees:    0.20,
		NetProfit:    1.80,
		Status:       "completed",
		DryRun:       false,
	}
}
```

### Integration Tests

**Full Export Flow Tests:**

```go
//go:build integration
// +build integration

// tests/integration/csv_export_test.go
package integration

import (
	"context"
	"encoding/csv"
	"os"
	"path/filepath"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"github.com/marcel/bot_Abritage/internal/export"
	"github.com/marcel/bot_Abritage/internal/storage"
)

func TestCSVExport_FullFlow(t *testing.T) {
	// Create test database
	dbPath := filepath.Join(t.TempDir(), "test_trades.db")
	store, err := storage.NewSQLiteStore(dbPath)
	require.NoError(t, err)
	defer store.Close()

	// Insert test data
	ctx := context.Background()
	insertTestTrades(t, store, 100) // 100 test trades

	// Export to CSV
	outputPath := filepath.Join(t.TempDir(), "export.csv")
	exporter := export.NewCSVExporter(store)

	result, err := exporter.Export(ctx, export.ExportOptions{
		OutputPath:      outputPath,
		IncludeMetadata: true,
	})
	require.NoError(t, err)

	// Verify export result
	assert.Equal(t, 100, result.TotalTrades)
	assert.FileExists(t, outputPath)

	// Read and verify CSV
	file, err := os.Open(outputPath)
	require.NoError(t, err)
	defer file.Close()

	reader := csv.NewReader(file)
	records, err := reader.ReadAll()
	require.NoError(t, err)

	// Skip metadata lines (start with #)
	dataStart := 0
	for i, record := range records {
		if len(record) > 0 && record[0][0] != '#' && record[0] != "" {
			dataStart = i
			break
		}
	}

	// Header row
	headers := records[dataStart]
	assert.Contains(t, headers, "Date")
	assert.Contains(t, headers, "Pair")
	assert.Contains(t, headers, "Profit_Net")

	// Data rows (100 trades + 1 header)
	dataRows := records[dataStart+1:]
	assert.Len(t, dataRows, 100)

	// Verify first trade data
	firstTrade := dataRows[0]
	assert.NotEmpty(t, firstTrade[0]) // Date
	assert.Equal(t, "xDai/USDT", firstTrade[1]) // Pair
}

func TestCSVExport_ExcelCompatibility(t *testing.T) {
	// Create minimal CSV
	tmpDir := t.TempDir()
	csvPath := filepath.Join(tmpDir, "test_excel.csv")

	file, err := os.Create(csvPath)
	require.NoError(t, err)

	// Write UTF-8 BOM
	_, err = file.Write([]byte{0xEF, 0xBB, 0xBF})
	require.NoError(t, err)

	// Write CSV data
	writer := export.NewExcelCompatibleCSVWriter(file)
	writer.Write([]string{"Date", "Amount", "Profit"})
	writer.Write([]string{"2026-02-06T10:30:00Z", "100.00", "5.50"})
	writer.Flush()
	file.Close()

	// Verify file can be read as CSV
	readFile, err := os.Open(csvPath)
	require.NoError(t, err)
	defer readFile.Close()

	// Skip BOM
	bom := make([]byte, 3)
	readFile.Read(bom)
	assert.Equal(t, []byte{0xEF, 0xBB, 0xBF}, bom)

	// Read CSV
	reader := csv.NewReader(readFile)
	records, err := reader.ReadAll()
	require.NoError(t, err)

	assert.Len(t, records, 2) // Header + 1 data row
	assert.Equal(t, "Date", records[0][0])
}

func insertTestTrades(t *testing.T, store storage.Store, count int) {
	ctx := context.Background()
	baseTime := time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)

	for i := 0; i < count; i++ {
		trade := &storage.Trade{
			TradeID:      uuid.New().String(),
			Timestamp:    baseTime.Add(time.Duration(i) * 24 * time.Hour),
			TradingPair:  "xDai/USDT",
			BuyExchange:  "AscendEX",
			SellExchange: "MtPelerin",
			AmountUSD:    100.00,
			BuyPrice:     0.9900,
			SellPrice:    1.0100,
			TotalFees:    0.20,
			NetProfit:    1.80,
			Status:       "completed",
			DryRun:       i%5 == 0, // Every 5th trade is dry-run
		}

		err := store.InsertTrade(ctx, trade)
		require.NoError(t, err)
	}
}
```

### Critical Go Patterns

**🚨 CSV EXPORT GOLDEN RULES:**

1. **ALWAYS use UTF-8 BOM** → Excel requires BOM to detect UTF-8 encoding
2. **ALWAYS use CRLF line endings** → Windows/Excel compatibility (not just LF)
3. **ALWAYS preserve decimal precision** → Use fmt.Sprintf with fixed decimals
4. **ALWAYS validate output path** → Check directory exists before creating file
5. **ALWAYS handle large datasets** → Use batch processing for 10000+ trades
6. **ALWAYS escape special characters** → CSV writer handles this automatically
7. **ALWAYS use ISO 8601 timestamps** → Universal format for date/time
8. **NEVER modify database during export** → Read-only operation

**Anti-Patterns (NEVER DO THIS):**

```go
// ❌ WRONG - No BOM for Excel
file.Write(csvData) // Excel won't detect UTF-8

// ❌ WRONG - Inconsistent decimal places
fmt.Sprintf("%.2f", value) // Sometimes 2, sometimes 4

// ❌ WRONG - Load all trades into memory
trades := store.GetAllTrades() // Out of memory with 100k trades

// ❌ WRONG - Use custom date format
timestamp.Format("01/02/2006") // Ambiguous, not ISO 8601

// ❌ WRONG - Don't validate output path
file, _ := os.Create(outputPath) // May fail silently
```

**Correct Patterns:**

```go
// ✅ CORRECT - UTF-8 BOM for Excel
file.Write([]byte{0xEF, 0xBB, 0xBF})
writer := csv.NewWriter(file)

// ✅ CORRECT - Consistent decimal precision
formatDecimal := func(v float64, decimals int) string {
	return fmt.Sprintf(fmt.Sprintf("%%.%df", decimals), v)
}

// ✅ CORRECT - Batch processing for large datasets
const batchSize = 1000
for offset := 0; offset < totalTrades; offset += batchSize {
	batch := store.GetTrades(offset, batchSize)
	writeBatch(batch)
}

// ✅ CORRECT - ISO 8601 timestamp
timestamp.Format(time.RFC3339) // 2026-02-06T10:30:00Z

// ✅ CORRECT - Validate before writing
dir := filepath.Dir(outputPath)
if _, err := os.Stat(dir); os.IsNotExist(err) {
	return fmt.Errorf("directory does not exist: %s", dir)
}
```

### References

**Story Source:**
- Epic 6, Story 6.5: `_bmad-output/planning-artifacts/epics.md` lines 1602-1621

**Functional Requirements:**
- **FR44:** User #0 peut exporter l'historique des trades au format CSV pour déclaration fiscale (Post-MVP)
- **FR37:** Persistence immutable trades SQLite
- **FR39:** Consultation directe SQLite forensics
- **FR45:** Traçabilité complète chaque euro

**Non-Functional Requirements:**
- **NFR-COMP-2:** CRITIQUE - Rétention logs ≥90j, export CSV fiscal
- **NFR-REL-3:** CRITIQUE - Tolérance ZÉRO perte données trades
- **NFR-MAINT-2:** Documentation minimum (README, docstrings critiques)

**Architecture Requirements:**
- **ARCH-5:** Databases (SQLite immutable trades)
- **ARCH-6:** sqlc v1.27+ (type-safe SQL code generation)
- **ARCH-15:** Structured Logging (zerolog)

**Dependencies:**
- Story 5.3: Trade execution with balance snapshots (trades table)
- Story 6.1: Database schema & migrations (trades table exists)
- Story 6.2: Immutable trade persistence (trade data available)

**Project Context:**
- Go patterns: `_bmad-output/project-context.md`
- Error handling (context wrapping)
- Database queries (sqlc type-safe)
- CLI commands (Cobra framework)

**External Documentation:**
- [Go encoding/csv package](https://pkg.go.dev/encoding/csv)
- [Go time package](https://pkg.go.dev/time)
- [UTF-8 BOM specification](https://en.wikipedia.org/wiki/Byte_order_mark)
- [ISO 8601 date format](https://en.wikipedia.org/wiki/ISO_8601)

## Dev Agent Record

### Agent Model Used

_To be filled by Dev agent during implementation_

### Debug Log References

_To be filled by Dev agent during implementation_

### Completion Notes List

_To be filled by Dev agent during implementation_

### File List

_To be filled by Dev agent during implementation. Expected files:_
- internal/export/csv_exporter.go (CSV export implementation)
- internal/export/csv_exporter_test.go (exporter tests)
- internal/export/date_parser.go (date parsing utilities)
- internal/export/excel_compat.go (Excel compatibility utilities)
- internal/export/fiscal_year.go (fiscal year calculation)
- internal/export/templates.go (export templates)
- cmd/botctl/export_csv.go (CLI command)
- internal/storage/trades.go (updated with TradeFilters)
- tests/integration/csv_export_test.go (integration tests)
