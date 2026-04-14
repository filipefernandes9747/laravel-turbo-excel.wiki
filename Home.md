# Welcome to the Turbo-Excel Wiki

Turbo-Excel is a high-performance, developer-friendly Excel & CSV handling engine for Laravel. This wiki contains detailed documentation for every concern and trait available in the package.

## Basic Usage

The easiest way to use Turbo-Excel is via the `TurboExcel` facade.

### Exports
```php
use TurboExcel\Facades\TurboExcel;

// Download directly to the browser
return TurboExcel::download(new UsersExport(), 'users.xlsx');

// Stream for massive files (no temp file used)
return TurboExcel::stream(new UsersExport(), 'huge-report.csv');

// Save to a storage disk
TurboExcel::store(new UsersExport(), 'exports/may-2024.xlsx', disk: 's3');

// Run in the background via Queue
TurboExcel::queue(new UsersExport(), 'exports/large.xlsx');
```

### Imports
```php
use TurboExcel\Facades\TurboExcel;

// Regular synchronous import
$result = TurboExcel::import(new UsersImport(), storage_path('app/data.csv'));

// Simple Disk-to-Disk import (e.g. from S3)
$batch = TurboExcel::import(new RemoteImport(), 'uploads/data.csv', disk: 's3');

echo "Imported {$result->processed} rows!";
```
## General Concerns

- [WithEvents](wiki/General#withevents) - Hook into the lifecycle of an export or import by registering event listeners.


## Export Concerns
Fast, memory-efficient exports for any data source.

### Data Sources
- [FromQuery](wiki/Export#fromquery) - Best for large DB datasets (uses cursors/lazy reading).
- [FromCollection](wiki/Export#fromcollection) - For in-memory collections.
- [FromArray](wiki/Export#fromarray) - For simple array data.
- [FromGenerator](wiki/Export#fromgenerator) - Flexible streaming sources.

### Customization & Formatting
- [WithHeadings](wiki/Export#withheadings) - Define header labels.
- [WithMapping](wiki/Export#withmapping) - Transform models/rows before export.
- [WithTitle](wiki/Export#withtitle) - Set worksheet tab names.
- [WithColumnFormatting](wiki/Export#withcolumnformatting) - Excel number formats.
- [WithStyles](wiki/Export#withstyles) - Fonts, colors, and backgrounds.

### Advanced Features
- [WithMultipleSheets](wiki/Export#withmultiplesheets-xlsx-only) - Multi-sheet XLSX.
- [WithQuerySplitBySheet](wiki/Export#withquerysplitbysheet) - Fast query-to-multiple-sheets splitting.
- [WithAnonymization](wiki/Export#withanonymization) - PII/GDPR data masking.
- [WithChunkSize](wiki/Export#withchunksize) - Fine-tune memory vs speed.
- [WithDebug](wiki/Export#withdebug) - Performance logging for exports.
- [WithCsvOptions](wiki/Export#withcsvoptions) - Delimiters, enclosures, and BOM.
- [Exportable](wiki/Export#exportable-trait) - Fluent API trait.

---

## Import Concerns
Resilient, validator-backed imports that won't crash on large files.

### Core Processing
- [ToModel](wiki/Import#tomodel) - Persist rows directly to Eloquent.
- [ToCollection](wiki/Import#tocollection) - Collect processed rows in memory (Sync only).
- [ToArray](wiki/Import#toarray) - Collect processed rows in memory and return a array (Sync only).
- [OnEachRow](wiki/Import#oneachrow) - Per-row callback logic.
- [OnEachChunk](wiki/Import#oneachchunk) - Per-chunk callback logic.

### Structural Control
- [WithMultipleSheets](wiki/Import#withmultiplesheets) - Multi-sheet XLSX.
- [WithHeaderRow](wiki/Import#withheaderrow) - Access data by header labels.
- [WithNormalizedHeaders](wiki/Import#withnormalizedheaders) - Clean up messy spreadsheet titles.
- [WithHeaderValidation](wiki/Import#withheadervalidation) - Fail early on bad file structure.
- [WithStartRow](wiki/Import#withstartrow) - Skip banner/junk rows.
- [WithLimit](wiki/Import#withlimit) - Preview or cap imports.

### Logic & Performance
- [WithMapping](wiki/Import#withmapping) - Format data before validation.
- [WithValidation](wiki/Import#withvalidation) - Native Laravel validation rules.
- [WithBatchInserts](wiki/Import#withbatchinserts) - Speed up saves via bulk SQL inserts.
- [WithUpserts](wiki/Import#withupserts) - Update-or-Insert bulk operations.
- [WithUpsertColumns](wiki/Import#withupsertcolumns) - Control which fields update on collision.
- [WithChunkReading](wiki/Import#withchunkreading) - Performance tuning and queue splitting.
- [WithProgress](wiki/Import#withprogress) - Track real-time percentage completion.
- [ShouldQueue](wiki/Import#shouldqueue) - Background processing.
- [Storage & Disks](wiki/Import#storage--disks) - Import directly from S3, FTP, etc.

### Error Handling & Utilities
- [SkipsOnFailure](wiki/Import#skipsonfailure) - Catch errors and continue.
- [LogsFailuresToCsv](wiki/Import#logsfailurestocsv-trait) - Automated CSV logging of failed rows.
- [SkipsEmptyRows](wiki/Import#skipsemptyrows) - Silently ignore blank lines.
- [RemembersRowNumber](wiki/Import#remembersrownumber) - Track physical row index.
- [Importable](wiki/Import#importable-trait) - Fluent API trait.
- [WithMetrics](wiki/Import#withmetrics) - Detailed performance logs.
- [SkipsUnknownSheets](wiki/Import#skipsunknownsheets) - Silently ignore sheets unknown.
- [SkipsOnError](wiki/Import#skipsonerror) - Silently ignore erors.