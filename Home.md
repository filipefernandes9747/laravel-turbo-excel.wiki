# Welcome to the Turbo-Excel Wiki

Turbo-Excel is a high-performance, developer-friendly Excel & CSV handling engine for Laravel. This wiki contains detailed documentation for every concern and trait available in the package.

## 🚀 Basic Usage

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

## 📤 Export Concerns
Fast, memory-efficient exports for any data source.

### Data Sources
- [FromQuery](export/FromQuery.md) - Best for large DB datasets (uses cursors/lazy reading).
- [FromCollection](export/FromCollection.md) - For in-memory collections.
- [FromArray](export/FromArray.md) - For simple array data.
- [FromGenerator](export/FromGenerator.md) - Flexible streaming sources.

### Customization & Formatting
- [WithHeadings](export/WithHeadings.md) - Define header labels.
- [WithMapping](export/WithMapping.md) - Transform models/rows before export.
- [WithTitle](export/WithTitle.md) - Set worksheet tab names.
- [WithColumnFormatting](export/WithColumnFormatting.md) - Excel number formats.
- [WithStyles](export/WithStyles.md) - Fonts, colors, and backgrounds.

### Advanced Features
- [WithMultipleSheets](export/WithMultipleSheets.md) - Multi-sheet XLSX.
- [WithQuerySplitBySheet](export/WithQuerySplitBySheet.md) - Fast query-to-multiple-sheets splitting.
- [WithAnonymization](export/WithAnonymization.md) - PII/GDPR data masking.
- [WithChunkSize](export/WithChunkSize.md) - Fine-tune memory vs speed.
- [WithDebug](export/WithDebug.md) - Performance logging for exports.
- [WithCsvOptions](export/WithCsvOptions.md) - Delimiters, enclosures, and BOM.
- [Exportable](export/Exportable.md) - Fluent API trait.

---

## 📥 Import Concerns
Resilient, validator-backed imports that won't crash on large files.

### Core Processing
- [ToModel](import/ToModel.md) - Persist rows directly to Eloquent.
- [ToCollection](import/ToCollection.md) - Collect processed rows in memory (Sync only).
- [OnEachRow](import/OnEachRow.md) - Per-row callback logic.
- [OnEachChunk](import/OnEachChunk.md) - Per-chunk callback logic.

### Structural Control
- [WithHeaderRow](import/WithHeaderRow.md) - Access data by header labels.
- [WithNormalizedHeaders](import/WithNormalizedHeaders.md) - Clean up messy spreadsheet titles.
- [WithHeaderValidation](import/WithHeaderValidation.md) - Fail early on bad file structure.
- [WithStartRow](import/WithStartRow.md) - Skip banner/junk rows.
- [WithLimit](import/WithLimit.md) - Preview or cap imports.

### Logic & Performance
- [WithMapping](import/WithMapping.md) - Format data before validation.
- [WithValidation](import/WithValidation.md) - Native Laravel validation rules.
- [WithBatchInserts](import/WithBatchInserts.md) - Speed up saves via bulk SQL inserts.
- [WithUpserts](import/WithUpserts.md) - Update-or-Insert bulk operations.
- [WithUpsertColumns](import/WithUpsertColumns.md) - Control which fields update on collision.
- [WithChunkReading](import/WithChunkReading.md) - Performance tuning and queue splitting.
- [WithProgress](import/WithProgress.md) - Track real-time percentage completion.
- [ShouldQueue](import/ShouldQueue.md) - Background processing.
- [Storage & Disks](import/StorageImport.md) - Import directly from S3, FTP, etc.

### Error Handling & Utilities
- [SkipsOnFailure](import/SkipsOnFailure.md) - Catch errors and continue.
- [LogsFailuresToCsv](import/LogsFailuresToCsv.md) - Automated CSV logging of failed rows.
- [SkipsEmptyRows](import/SkipsEmptyRows.md) - Silently ignore blank lines.
- [RemembersRowNumber](import/RemembersRowNumber.md) - Track physical row index.
- [Importable](import/Importable.md) - Fluent API trait.
- [WithMetrics](import/WithMetrics.md) - Detailed performance logs.