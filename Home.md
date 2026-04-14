# Welcome to Turbo-Excel Wiki

Turbo-Excel is a high-performance, memory-efficient alternative for Excel processing in Laravel, powered by [OpenSpout](https://github.com/openspout/openspout). It aim to provide a familiar API for developers coming from the `maatwebsite/excel` ecosystem while prioritizing streaming performance.

## Quick Navigation

### Facade Reference
Master the core methods available via the `TurboExcel` facade:
- [download()](Download) - Generate and download files directly in the browser.
- [stream()](Stream) - Efficiently stream data without hitting the disk.
- [store()](Store) - Save files to any Laravel disk (S3, Local, etc.).
- [queue()](Queue) - Process massive datasets in the background.
- [import()](Import) - Fast, chunked reading of large files.

---

### Exporting Data
Learn how to define your export classes and customize the output.

**Data Sources:**
- [FromArray](FromArray) / [FromCollection](FromCollection) / [FromGenerator](FromGenerator) / [FromQuery](FromQuery)
- [Exportable](Exportable) Trait

**Structure & Layout:**
- [WithHeadings](WithHeadings) / [WithMapping](WithMapping) / [WithTitle](WithTitle)
- **New:** [WithColumnWidths](WithColumnWidths) - Fine-tune column presentation without a performance hit.

**Styling & Formatting:**
- [WithStyles](WithStyles) - Professional cell and row styling.
- [WithColumnFormatting](WithColumnFormatting) - Data types and masks.

**Advanced Export:**
- [WithMultipleSheets](WithMultipleSheets)
- **New:** [WithProperties](WithProperties) - Add professional metadata (Title, Author, Subject).
- **New:** [WithStrictNullComparison](WithStrictNullComparison) - Precise control over empty data.
- **New:** [WithLimit (Export)](WithLimit) - Cap your output rows.

---

### Importing Data
High-speed data ingestion designed for reliability.

**Core Processing:**
- [ToModel](ToModel) / [ToCollection](ToCollection) / [ToArray](ToArray)
- [OnEachRow](OnEachRow) / [OnEachChunk](OnEachChunk)
- [WithHeaderRow](WithHeaderRow) / [WithStartRow](WithStartRow)
- [WithChunkReading](WithChunkReading)
- [Importable](Importable) Trait

**Logic & Control:**
- [SkipsEmptyRows](SkipsEmptyRows) / [RemembersRowNumber](RemembersRowNumber) / [SkipsUnknownSheets](SkipsUnknownSheets)
- [WithMetrics](WithMetrics) - Detailed performance logging.
- [WithProgress](WithProgress) / [WithProgressBar](WithProgressBar)
- **New:** [WithRowFilter](WithRowFilter) - Skip garbage data before it hits your pipeline.
- **New:** [RemembersFullRow](RemembersFullRow) - Access raw row data for complex logic.

**Persistence & Performance:**
- [ShouldQueue](ShouldQueue) - Background processing.
- [WithBatchInserts](WithBatchInserts)
- **New:** [WithBatchSize](WithBatchSize) - Standardized alias for batch control.
- **New:** [WithInsertStrategy](WithInsertStrategy) - Choose between `INSERT`, `UPDATE`, or `UPSERT`.
- [WithLimit](WithLimit) - Cap your imported rows.

**Error & Validation:**
- [SkipsOnFailure](SkipsOnFailure) / [SkipsOnError](SkipsOnError)
- [WithValidation](WithValidation) / [WithHeaderValidation](WithHeaderValidation)
- **New:** [SkipsOnValidation](SkipsOnValidation) - Gracefully handle data errors.

---

### Global Concerns
Features that apply to both Import and Export.

- **New:** [WithTranslation](WithTranslation) - Painless localization of headings and keys.
- **New:** [WithErrorHandling](WithErrorHandling) - Unified error management pipeline.
- [WithEvents](WithEvents) - Lifecycle hooks for custom logic.
- [WithAnonymization](WithAnonymization) - Secure your data during processing.

## Why Turbo-Excel?
Unlike traditional libraries that load the entire file into memory, Turbo-Excel uses a **Forward-only Streaming** approach. This allows you to process files with millions of rows using only a few megabytes of RAM.
