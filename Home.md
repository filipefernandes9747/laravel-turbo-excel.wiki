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
- [FromArray](wiki/Export#fromarray) / [FromCollection](wiki/Export#fromcollection) / [FromGenerator](wiki/Export#fromgenerator) / [FromQuery](wiki/Export#fromquery)
- [Exportable](wiki/Export#exportable-trait) Trait

**Structure & Layout:**
- [WithHeadings](wiki/Export#withheadings) / [WithMapping](wiki/Export#withmapping) / [WithTitle](WithTitle)
- **New:** [WithColumnWidths](wiki/Export#withcolumnwidths) - Fine-tune column presentation without a performance hit.

**Styling & Formatting:**
- [WithStyles](wiki/Export#withstyles) - Professional cell and row styling.
- [WithColumnFormatting](wiki/Export#withcolumnformatting) - Data types and masks.

**Advanced Export:**
- [WithMultipleSheets](wiki/Export#withmultiplesheets-xlsx-only)
- **New:** [WithProperties](wiki/Export#withproperties) - Add professional metadata (Title, Author, Subject).
- **New:** [WithStrictNullComparison](wiki/Export#withstrictnullcomparison) - Precise control over empty data.
- **New:** [WithLimit](wiki/General#withlimit) - Cap your output rows.

---

### Importing Data
High-speed data ingestion designed for reliability.

**Core Processing:**
- [ToModel](wiki/Import#tomodel) / [ToCollection](wiki/Import#tocollection) / [ToArray](wiki/Import#toarray)
- [OnEachRow](wiki/Import#oneachrow) / [OnEachChunk](wiki/Import#oneachchunk)
- [WithHeaderRow](wiki/Import#withheaderrow) / [WithStartRow](wiki/Import#withstartrow)
- [WithChunkReading](wiki/Import#withchunkreading)
- [Importable](wiki/Import#importable-trait) Trait

**Logic & Control:**
- [SkipsEmptyRows](wiki/Import#skipsemptyrows) / [RemembersRowNumber](wiki/Import#remembersrownumber) / [SkipsUnknownSheets](wiki/Import#skipsunknownsheets)
- [WithMetrics](wiki/Import#withmetrics) - Detailed performance logging.
- [WithProgress](wiki/Import#withprogress) / [WithProgressBar](wiki/Import#withprogressbar)
- **New:** [WithRowFilter](wiki/Import#withrowfilter) - Skip garbage data before it hits your pipeline.
- **New:** [RemembersFullRow](wiki/Import#remembersfullrow) - Access raw row data for complex logic.

**Persistence & Performance:**
- [ShouldQueue](wiki/Import#shouldqueue) - Background processing.
- [WithBatchInserts](wiki/Import#withbatchinserts)
- **New:** [WithBatchSize](wiki/Import#withbatchsize) - Standardized alias for batch control.
- **New:** [WithInsertStrategy](wiki/Import#withinsertstrategy) - Choose between `INSERT`, `UPDATE`, or `UPSERT`.
- [WithLimit](wiki/Import#withlimit) - Cap your imported rows.

**Error & Validation:**
- [SkipsOnFailure](wiki/Import#skipsonfailure) / [SkipsOnError](wiki/Import#skipsonerror)
- [WithValidation](wiki/Import#withvalidation) / [WithHeaderValidation](wiki/Import#withheadervalidation)
- **New:** [SkipsOnValidation](wiki/Import#skipsonvalidation) - Gracefully handle data errors.

---

### Global Concerns
Features that apply to both Import and Export.

- **New:** [WithTranslation](wiki/General#withtranslation) - Painless localization of headings and keys.
- **New:** [WithErrorHandling](wiki/General#witherrorhandling) - Unified error management pipeline.
- [WithEvents](wiki/General#withevents) - Lifecycle hooks for custom logic.
- [WithAnonymization](wiki/General#withanonymization) - Secure your data during processing.

## Why Turbo-Excel?
Unlike traditional libraries that load the entire file into memory, Turbo-Excel uses a **Forward-only Streaming** approach. This allows you to process files with millions of rows using only a few megabytes of RAM.
