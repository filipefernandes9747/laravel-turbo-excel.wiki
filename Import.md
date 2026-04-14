# Importable (Trait)

## Purpose
Adds a fluent, developer-friendly API to your import classes, mirroring the behavior of the `Exportable` trait.

## Detailed Documentation
By using this trait, you can trigger imports directly on the object.

## Available Methods
- `import(string $path, ?Format $format = null)`
- `queue(string $path, ?Format $format = null)`
- `withMetrics()` (sets high-verbosity logging fluently)

## Example
```php
use TurboExcel\Import\Traits\Importable;

class UsersImport implements ToModel {
    use Importable;
}

// controller usage:
$import = new UsersImport();
$import->withMetrics()->import($path);
```
# LogsFailuresToCsv (Trait)

## Purpose
Automatically capture and store failed rows along with their error messages into a local CSV file.

## Detailed Documentation
Implementing `SkipsOnFailure` manually can be tedious. This trait provides a read-to-go `onFailure()` method that:
1.  Safely appends the row data to a local file.
2.  Extracts detailed Laravel validation messages.
3.  Uses `flock()` to ensure multiple Queue workers don't corrupt the file.

By default, the file is saved to `storage/app/import-failures.csv`. You can customize this by overriding `failuresExportPath()`.

## Example
```php
use TurboExcel\Import\Concerns\SkipsOnFailure;
use TurboExcel\Import\Traits\LogsFailuresToCsv;

class ResilientImport implements ToModel, SkipsOnFailure
{
    use LogsFailuresToCsv;

    public function failuresExportPath(): string
    {
        return storage_path('app/custom-error-log.csv');
    }
}
```
# OnEachChunk

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

use Illuminate\Support\Collection;

interface OnEachChunk
{
    public function onChunk(Collection $chunk): void;
}
```

## Purpose
Fires a callback for batches of mapped and validated rows.

## Detailed Documentation
`OnEachChunk` allows you to process data in segments. This is often more efficient than processing row-by-row. 

The size of the `$chunk` Collection is controlled by the `chunkSize()` method if you also implement `WithChunkReading`. If not implemented, it defaults to **1000** rows.

## Example
```php
class ManualBatchImport implements OnEachChunk, WithChunkReading
{
    public function chunkSize(): int { return 500; }

    public function onChunk(Collection $chunk): void
    {
        // Perform a bulk operation with 500 rows at a time
        DB::table('logs')->insert($chunk->toArray());
    }
}
```
# OnEachRow

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface OnEachRow
{
    /**
     * @param  array<string, mixed>  $row
     */
    public function onRow(array $row): void;
}
```

## Purpose
A flexible callback fired for every single row successfully parsed, mapped, and validated.

## Detailed Documentation
Use `OnEachRow` when you need to perform custom logic for every row without necessarily creating an Eloquent model. It is perfect for:
- Dispatching individual jobs per row.
- Calling external API endpoints.
- Building custom complex indexes.

The `$row` array passed to this method is already associative (if using headers) and has already been through your `WithMapping` logic.

## Example
```php
class NotificationImport implements OnEachRow, WithMapping
{
    public function map(array $row): array { ... }

    public function onRow(array $row): void
    {
        // Custom logic for every row
        User::find($row['id'])->notify(new WelcomeNotification());
    }
}
```
# RemembersRowNumber

## Purpose
Easily track the exact physical spreadsheet row number currently being processed.

## Detailed Documentation
This consists of an **Interface** (`TurboExcel\Import\Concerns\RemembersRowNumber`) and a **Trait** (`TurboExcel\Import\Traits\RemembersRowNumber`).

Your class must implement the interface and use the trait. The engine will automatically call `setRowNumber()` for every row. 

## Example
```php
use TurboExcel\Import\Concerns\RemembersRowNumber;
use TurboExcel\Import\Traits\RemembersRowNumber as RemembersRowNumberTrait;

class LoggingImport implements OnEachRow, RemembersRowNumber
{
    use RemembersRowNumberTrait;

    public function onRow(array $row): void
    {
        $current = $this->getRowNumber(); // e.g. "Processing row 452"
    }
}
```
# ShouldQueue

### Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface ShouldQueue
{
}
```

### Purpose
Marker interface that tells Turbo-Excel to process the import in the background using your application's Queue workers.

### Detailed Documentation
When an import implements `ShouldQueue`, calling `TurboExcel::import(...)` will not block the request. Instead:

1.  The file is scanned (headers validated).
2.  The file is logically split into segments (chunks) based on your `chunkSize`.
3.  A Laravel **Batch** of jobs is dispatched to the queue.
4.  The method returns a `Batch` object immediately, which you can use to track progress.

### Customizing the Queue
By default, jobs are dispatched to your default queue connection and name. You can customize the target queue directly in your import class using either a property or a method.

#### Via Property
Define a `public $queue` property to set a static queue name:
```php
public $queue = 'imports-large';
```

#### Via Method
Define a `queue()` method for dynamic logic:
```php
public function queue(): string
{
    return 'imports-priority-' . $this->user->plan;
}
```

### Important
> [!WARNING]
> Because workers process chunks in parallel, you cannot use **ToCollection** with queued imports. Use **ToModel** or other persistence-based callbacks instead.

### Example
```php
use TurboExcel\Import\Concerns\ShouldQueue;
use TurboExcel\Import\Concerns\ToModel;
use TurboExcel\Import\Concerns\WithChunkReading;

class BackgroundImport implements ToModel, ShouldQueue, WithChunkReading
{
    // Optional: Specify a custom queue
    public $queue = 'imports';

    public function model(array $row)
    {
        return new User(['name' => $row['name']]);
    }

    public function chunkSize(): int
    {
        return 5000;
    }
}
```
# SkipsEmptyRows

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface SkipsEmptyRows
{
}
```

## Purpose
Marker interface to automatically ignore rows consisting entirely of empty/blank cells.

## Detailed Documentation
CSV and Excel files often contain "trailing" empty rows at the bottom or accidental blank lines in the middle. Without this concern, these rows might trigger validation errors (e.g., "The email field is required").

By implementing `SkipsEmptyRows`, the engine silently discards these rows before they ever hit your `map()`, `rules()`, or `model()` logic.

## Example
```php
class CleanImport implements ToModel, SkipsEmptyRows
{
    // ...
}
```
# SkipsOnFailure

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface SkipsOnFailure
{
    public function onFailure(array $row, \Throwable $e): void;
}
```

## Purpose
Gracefully handle errors (like validation failures or database constraints) instead of crashing the entire import process.

## Detailed Documentation
If a row fails:
1.  The Exception is caught.
2.  The invalid data and the error are passed to `onFailure()`.
3.  The import **continues** to the next row.

You can use this to log errors to a database, send notifications, or collect them in an array to show the user at the end.

## Example
```php
class ResilientImport implements ToModel, WithValidation, SkipsOnFailure
{
    public function rules(): array { ... }

    public function onFailure(array $row, \Throwable $e): void
    {
        Log::error("Failed to import row: " . json_encode($row) . ". Error: " . $e->getMessage());
    }
}
```
# Storage & Disks

## Purpose
Import files directly from any Laravel Storage disk (S3, Dropbox, FTP, etc.) without manually downloading them first.

## Usage
Simply pass the name of the disk as the third parameter to `TurboExcel::import()`.

```php
use TurboExcel\Facades\TurboExcel;

TurboExcel::import(new UsersImport(), 'uploads/users.csv', disk: 's3');
```

## How it works
1.  **Localization**: Turbo-Excel automatically "localizes" (downloads) the remote file to a temporary directory in your local `storage/app/turbo-excel-tmp`.
2.  **Processing**: The scan and import logic run against this local copy for maximum speed and compatibility.
3.  **Queuing**: If the import uses `ShouldQueue`, the background workers will also automatically download their assigned file from the remote disk before processing.
4.  **Cleanup**: Temporary local copies are automatically deleted as soon as the synchronous import or the background job finishes.

## Important Note
For very large files (GBs), ensure your worker nodes have enough local disk space to hold a temporary copy of the file during processing.

# ToCollection

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface ToCollection
{
}
```

## Purpose
Collects imported rows into a standard Illuminate Collection instead of (or in addition to) persisting them to a database.

## Detailed Documentation
`ToCollection` is a marker interface. When used during a **synchronous** import (`TurboExcel::import(...)`), the return `Result` object will contain a `$rows` property which is a Collection of all processed data.

> [!CAUTION]
> **Not compatible with `ShouldQueue`.** Because background workers process data in isolated jobs, they cannot assemble a single shared Collection variable. If you need to process large amounts of data in the background, use `ToModel`, `OnEachRow`, or `OnEachChunk` instead.

## Example
```php
class SimpleImport implements ToCollection, WithHeaderRow
{
    public function headerRow(): int { return 1; }
}

// In your controller:
$result = TurboExcel::import(new SimpleImport(), $path);
$allRows = $result->rows; // This is a Collection!
```
# ToModel

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

use Illuminate\Database\Eloquent\Model;

interface ToModel
{
    /**
     * @param  array<int|string, mixed>  $row
     */
    public function model(array $row): ?Model;
}
```

## Purpose
The primary way to import data directly into your Eloquent database.

## Detailed Documentation
The `model()` method is called for every row in the spreadsheet (after mapping and validation). You should return a new Model instance.

- **Return a Model:** Turbo-Excel will handle saving it to the database.
- **Return `null`:** The row will be ignored. This is useful for conditional imports.

> [!TIP]
> Combine this with `WithBatchInserts` to significantly speed up imports by grouping `save()` operations into bulk `insert` queries.

## Example
```php
class UsersImport implements ToModel, WithHeaderRow
{
    public function model(array $row): ?User
    {
        return new User([
            'name'  => $row['name'],
            'email' => $row['email'],
        ]);
    }

    public function headerRow(): int { return 1; }
}
```
# WithBatchInserts

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithBatchInserts
{
    public function batchSize(): int;
}
```

## Purpose
Massively increases database performance by grouping multiple model `save()` operations into single bulk `insert` queries.

## Detailed Documentation
Instead of calling `$model->save()` for every row (which creates a separate SQL trip), Turbo-Excel buffers your models and runs a single `insert([row1, row2, ...])` when the `batchSize()` is reached.

> [!WARNING]
> Because this uses raw database `insert`, model events (like `creating`, `created`) and Eloquent property casts/mutators are **not fired** during the bulk save. Use this for speed when events are not required.

## Example
```php
class PerformanceImport implements ToModel, WithBatchInserts
{
    public function batchSize(): int
    {
        return 1000;
    }

    public function model(array $row) {
        return new User($row);
    }
}
```
# WithChunkReading

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithChunkReading
{
    public function chunkSize(): int;
}
```

## Purpose
Enables memory-efficient reading of large files and controls the size of jobs dispatched to the queue.

## Detailed Documentation
- **Synchronous Imports:** It controls the buffer size when using `OnEachChunk`.
- **Queued Imports:** It determines how many rows are packed into each background `ProcessChunkJob`.

> [!TIP]
> A common chunk size is **1000**. If your rows are very simple (e.g., just one column), you can increase this to **5000+** for speed. If your rows are very "wide" and your server has low memory, decrease it to **100-500**.

## Example
```php
class LargeImport implements WithChunkReading, ShouldQueue
{
    public function chunkSize(): int
    {
        return 2000;
    }
}
```
# WithHeaderRow

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithHeaderRow
{
    public function headerRow(): int;
}
```

## Purpose
Tells Turbo-Excel which row contains the column titles, allowing you to work with associative arrays instead of numeric indices.

## Detailed Documentation
The `headerRow()` method returns a **1-based** index. For most files, this is simply `1`.

Once defined:
- Row `1` is read as the keys for all subsequent rows.
- The pipeline begins processing data from row **`headerRow() + 1`**.
- All callbacks (`map`, `rules`, `model`) will receive associative arrays where the keys match the text in that header row.

## Example
```php
class AssociativeImport implements WithHeaderRow
{
    public function headerRow(): int
    {
        return 1; // Header is at the very top
    }
}
```
# WithHeaderValidation

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithHeaderValidation
{
    public function headers(): array;
}
```

## Purpose
Fail the import early if the uploaded file does not contain the required columns or if the structure is incorrect.

## Detailed Documentation
The `headers()` method returns a Laravel validation rules array. These rules are applied against the **normalized** header row.

If the header row fails validation, a `ValidationException` is thrown immediately, and no data rows are processed. This saves processing time and prevents half-imported garbage data.

## Example
```php
class StrictStructureImport implements WithHeaderRow, WithNormalizedHeaders, WithHeaderValidation
{
    public function headerRow(): int { return 1; }

    public function headerNormalization(): array {
        return ['User Email' => 'email'];
    }

    public function headers(): array
    {
        return [
            'email' => 'required|string',
            'name'  => 'required|string',
        ];
    }
}
```
# WithLimit

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithLimit
{
    public function limit(): int;
}
```

## Purpose
Cap the number of rows processed by the import.

## Detailed Documentation
Useful for:
- "Quick Previews" in your UI (reading only the first 10 rows).
- Testing large files without waiting for a full import.
- Enforcing plan limits (e.g., "Free users can only import 50 items").

## Example
```php
class PreviewImport implements ToCollection, WithLimit
{
    public function limit(): int
    {
        return 10; // Only read first 10 rows
    }
}
```
# WithMapping

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithMapping
{
    /**
     * @param  array<int|string, mixed>  $row
     */
    public function map(array $row): array;
}
```

## Purpose
Clean up, format, and prepare raw spreadsheet data before it hits your validation or persistence layer.

## Detailed Documentation
Standard spreadsheets are often messy. `WithMapping` allows you to:
- Trim whitespace.
- Cast strings to lowercase/uppercase.
- Rename keys from the spreadsheet header to your database column names.
- Combine multiple columns into one (e.g., `first_name` + `last_name` -> `full_name`).

## Example
```php
class CleanImport implements WithMapping, WithHeaderRow
{
    public function headerRow(): int { return 1; }

    public function map(array $row): array
    {
        return [
            'sku'   => strtoupper(trim($row['sku'])),
            'price' => (float) $row['price'],
            'is_active' => $row['status'] === 'active',
        ];
    }
}
```
# WithMetrics

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithMetrics
{
}
```

## Purpose
Enables automatic performance tracking and logging for your imports.

## Detailed Documentation
When an import implementing `WithMetrics` starts, Turbo-Excel will begin logging to your default Laravel Log:
- The exact time processing started.
- Memory consumption and timing every 1000 rows (or your `chunkSize`).
- Final statistics (Total rows, skipped rows, total execution time).

> [!TIP]
> This is great for debugging slow imports in local development!

## Example
```php
class HighVolumeImport implements ToModel, WithMetrics
{
    // ...
}
```
# WithNormalizedHeaders

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithNormalizedHeaders
{
    /**
     * @return array<string, string>|callable
     */
    public function headerNormalization(): array|callable;
}
```

## Purpose
Standardize messy, human-readable CSV headers into clean, machine-friendly associative keys.

## Detailed Documentation
Spreadsheets often have headers like `"Email Address"` or `"Total Cost (USD)"`. `WithNormalizedHeaders` allows you to map these strings to cleaner keys like `"email"` or `"cost"`.

You can return:
1.  **An associative array:** `['Full Name' => 'name', 'E-mail' => 'email']`.
2.  **A callable:** `fn($header) => Str::snake($header)`.

Turbo-Excel automatically handles:
- **Trimming:** Leading/trailing whitespace is removed before normalization.
- **Duplicates:** If two columns normalize to the same key, they become `key` and `key_1`.
- **Empty Headers:** Missing headers become `column_1`, `column_2`, etc.

## Example
```php
class CleanHeadersImport implements WithNormalizedHeaders, WithHeaderRow
{
    public function headerRow(): int { return 1; }

    public function headerNormalization(): array
    {
        return [
            'Email Address' => 'email',
            'Full Name'     => 'name',
        ];
    }
}
```
# WithProgress

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithProgress
{
    /**
     * Provide a unique key to store the import progress percentage (0-100) in the Cache.
     */
    public function progressKey(): string;
}
```

## Purpose
Track the real-time percentage of an import's completion. 

## Detailed Documentation
Turbo-Excel automatically calculates the total row count during its initial file scan. When `WithProgress` is implemented:
1.  The engine calculates the percentage after every chunk is processed.
2.  The percentage (0-100) is stored in the Laravel Cache under the key you provide.

This works for both **Synchronous** and **Queued** imports. For queued imports, the progress reflects the overall completion of all chunks across all workers.

## Example
```php
class UsersImport implements ToModel, WithProgress, ShouldQueue
{
    public function progressKey(): string
    {
        return 'import-progress-' . auth()->id();
    }

    public function model(array $row) { ... }
}

// In your Livewire component or Controller:
public function getProgress()
{
    return Cache::get('import-progress-' . auth()->id(), 0);
}
```
# WithStartRow

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithStartRow
{
    public function startRow(): int;
}
```

## Purpose
Skip arbitrary rows at the beginning of a file that don't belong to your data or headers (e.g., banners, instructions, or disclaimer text).

## Detailed Documentation
The `startRow()` method returns a **1-based** index. If your data actually starts on row 5, return `5`. 

> [!NOTE]
> If you are also using `WithHeaderRow`, the `headerRow()` must be equal to or greater than `startRow()`.

## Example
```php
class InstrucionSheetImport implements ToCollection, WithStartRow, WithHeaderRow
{
    public function startRow(): int { return 3; } // Skip first 2 rows of junk
    public function headerRow(): int { return 3; } // Header is on row 3
}
```
# WithUpsertColumns

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithUpsertColumns
{
    /**
     * @return array<string>|null
     */
    public function upsertColumns(): ?array;
}
```

## Purpose
Explicitly defines which columns should be updated when an `upsert` collision occurs.

## Detailed Documentation
By default, some database drivers might update every column. `WithUpsertColumns` allows you to be specific—for example, you might want to update the `price` and `stock`, but keep the original `created_at` timestamp of the record.

## Example
```php
class InventorySync implements ToModel, WithBatchInserts, WithUpserts, WithUpsertColumns
{
    public function uniqueBy(): string { return 'sku'; }

    public function upsertColumns(): ?array
    {
        return ['price', 'stock_count', 'updated_at'];
    }

    public function model(array $row) { ... }
}
```
# WithUpserts

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithUpserts
{
    /**
     * @return array<string>|string
     */
    public function uniqueBy(): array|string;
}
```

## Purpose
Enables high-performance "Update or Insert" (Upsert) operations for your imports.

## Detailed Documentation
When combined with `WithBatchInserts`, implementing `WithUpserts` tells Turbo-Excel to use the database's native `upsert()` command instead of a standard `insert()`. 

This is incredibly useful for synchronization tasks where you want to update existing records (matching on a unique key like `email` or `sku`) and only insert them if they don't exist yet.

## Example
```php
class SyncUsersImport implements ToModel, WithBatchInserts, WithUpserts
{
    public function uniqueBy(): array|string
    {
        return 'email'; // Match existing users by their email
    }

    public function model(array $row) {
        return new User($row);
    }
}
```
# WithValidation

## Interface / Signature
```php
namespace TurboExcel\Import\Concerns;

interface WithValidation
{
    public function rules(): array;
}
```

## Purpose
Ensure every row of your import meets your application's data integrity requirements before it is saved.

## Detailed Documentation
Turbo-Excel integrates natively with the **Laravel Validator**. For every row, it will run your rules and:
- **Success:** Continue the pipeline to `ToModel` / `onRow`.
- **Failure:** Stop processing that row and (optionally) call `onFailure()` if you implement `SkipsOnFailure`.

The keys in your `rules()` array should match the keys in your row **after** it has been through your `WithMapping` logic.

## Example
```php
class StrictImport implements WithMapping, WithValidation
{
    public function map(array $row): array { ... }

    public function rules(): array
    {
        return [
            'email' => 'required|email|unique:users,email',
            'age'   => 'integer|min:18',
        ];
    }
}
```

# WithProgressBar

The `WithProgressBar` concern allows you to display a real-time progress bar in your Laravel console commands during a synchronous import.

## Usage

1.  Implement the `TurboExcel\Import\Concerns\WithProgressBar` interface in your import class.
2.  Use the `TurboExcel\Import\Traits\Importable` trait to enable fluent progress bar binding.

```php
namespace App\Imports;

use App\Models\User;
use TurboExcel\Import\Concerns\ToModel;
use TurboExcel\Import\Concerns\WithProgressBar;
use TurboExcel\Import\Traits\Importable;

class UsersImport implements ToModel, WithProgressBar
{
    use Importable;

    public function model(array $row)
    {
        return new User([
            'name'  => $row[0],
            'email' => $row[1],
        ]);
    }
}
```

## Implementation in Command

In your console command, you can use the `withProgressBar()` method to bind the output to the import.

```php
public function handle()
{
    $import = (new UsersImport)->withProgressBar($this);

    TurboExcel::import($import, 'users.csv');
}
```

## How it Works

When `WithProgressBar` is implemented:
-   **Automatic Scanning**: TurboExcel will perform a fast pre-scan of the file to determine the total number of rows.
-   **Initialization**: The progress bar is automatically initialized with the correct total steps and started.
-   **Progression**: The bar advances automatically after each row is successfully processed.
-   **Completion**: The bar is automatically finished when the import completes.

## Supported Output Types

The `withProgressBar()` method is flexible and accepts:
-   A `Command` instance (`$this`)
-   An `OutputInterface`
-   An existing `ProgressBar` instance

```php
// Using a specific output
$import->withProgressBar($this->output);

// Using a custom ProgressBar instance
$bar = $this->output->createProgressBar();
$bar->setFormat('verbose');
$import->withProgressBar($bar);
```

> [!NOTE]
> Progress bars are only supported for **synchronous** imports. For queued imports, use the `WithProgress` concern (Cache-based) instead.


# WithMultipleSheets

The `WithMultipleSheets` concern allows you to import multiple worksheets from a single XLSX file. Each sheet can have its own import logic, headers, and validation.

## Interface

`TurboExcel\Import\Concerns\WithMultipleSheets`

## Usage

Implement the `sheets()` method and return an array of import objects. The keys can be sheet names or indices (starting from 0).

### Example

```php
use TurboExcel\Import\Concerns\WithMultipleSheets;

class MultiSheetImport implements WithMultipleSheets
{
    public function sheets(): array
    {
        return [
            'Monthly Sales' => new SalesImport(),
            'Inventory'     => new InventoryImport(),
            // Or by index
            // 0 => new SalesImport(),
        ];
    }
}
```

> [!IMPORTANT]
> This is specifically for **XLSX** files. CSV files do not support multiple sheets.

# ToArray

The `ToArray` concern is a performance optimization for imports. When implemented, each row that completes the pipeline is appended to the result as a plain PHP array instead of a Laravel Collection.

## Interface

`TurboExcel\Import\Concerns\ToArray`

## Usage

This is a marker interface. It is best used when you don't need the extra functionality of Laravel Collections and want to minimize memory usage during large imports.

> [!NOTE]
> Cannot be used with `ShouldQueue`.
> Combine with `WithMapping` to shape each entry before it is added to the array.

### Example

```php
use TurboExcel\Import\Concerns\ToArray;
use TurboExcel\Import\Concerns\WithMapping;

class StatisticsImport implements ToArray, WithMapping
{
    public function map($row): array
    {
        return [
            'id'    => (int) $row[0],
            'value' => (float) $row[1],
        ];
    }
}
```

# SkipsUnknownSheets

The `SkipsUnknownSheets` concern allows the importer to gracefully skip sheets that are requested but do not exist in the file, instead of throwing an `UnknownSheetException`.

## Interface

`TurboExcel\Import\Concerns\SkipsUnknownSheets`

## Usage

This is a marker interface. Simply implement it in your import class to enable the graceful skipping behavior.

### Example

```php
use TurboExcel\Import\Concerns\WithMultipleSheets;
use TurboExcel\Import\Concerns\SkipsUnknownSheets;

class FastImport implements WithMultipleSheets, SkipsUnknownSheets
{
    public function sheets(): array
    {
        return [
            // If 'Data' sheet is not found, it will be skipped
            'Data' => new DataSheetImport(),
            'Metadata' => new MetadataSheetImport(),
        ];
    }
}
```


# SkipsOnError

The `SkipsOnError` concern allows you to handle general exceptions that occur during the import process without stopping the entire operation.

## Interface

`TurboExcel\Import\Concerns\SkipsOnError`

## Usage

Implement the `onError()` method to define the logic for handling exceptions. This is useful for logging specific errors or notifying external systems when a row or chunk fails unexpectedly.

### Example

```php
use TurboExcel\Import\Concerns\SkipsOnError;
use Throwable;

class UsersImport implements SkipsOnError
{
    public function onError(Throwable $e): void
    {
        // Log the exception to your preferred channel
        Log::channel('import_errors')->error($e->getMessage(), [
            'trace' => $e->getTraceAsString(),
        ]);
    }
}
```

# RemembersFullRow

The `RemembersFullRow` concern provides access to the raw, unmapped, and unformatted input data of the current row being imported.

## Usage
This is particularly useful when you need to access a column that wasn't included in your `WithMapping` or `model()` logic, or for logging purposes.

```php
use TurboExcel\Import\Concerns\RemembersFullRow;
use TurboExcel\Import\Concerns\ToModel;

class UsersImport implements ToModel, RemembersFullRow
{
    private array $currentRowData;

    public function setFullRow(array $row): void
    {
        $this->currentRowData = $row;
    }

    public function model(array $row)
    {
        // $row contains mapped/processed data
        // $this->currentRowData contains the raw array from the file

        \Log::debug('Processing raw row', $this->currentRowData);

        return new User([...]);
    }
}
```

## Difference from RemembersRowNumber
- **RemembersRowNumber:** Gives you the numeric index of the current row (e.g., `5`).
- **RemembersFullRow:** Gives you the actual data array of the entire current row.

## Use Cases
- Debugging complex spreadsheets.
- Accessing "hidden" columns that shouldn't be persisted but are needed for logic.
- Correlation logging during large imports.

# SkipsOnValidation concern

The `SkipsOnValidation` concern allows you to gracefully handle rows that fail validation during the import process without stopping the entire import.

## How it works
This concern specifically catches `Illuminate\Validation\ValidationException`. If a row fails the rules defined in `WithValidation`, the `onValidationFailed()` method is triggered.

## Usage

```php
use TurboExcel\Import\Concerns\ToModel;
use TurboExcel\Import\Concerns\WithValidation;
use TurboExcel\Import\Concerns\SkipsOnValidation;
use Illuminate\Validation\ValidationException;

class UsersImport implements ToModel, WithValidation, SkipsOnValidation
{
    public function rules(): array
    {
        return [
            'email' => 'required|email|unique:users,email',
            'name'  => 'required|min:3',
        ];
    }

    public function onValidationFailed(ValidationException $e): void
    {
        $failures = $e->validator->errors()->all();
        
        \Log::warning('Row failed validation: ' . implode(', ', $failures));
        
        // You could also collect these to show the user later
    }

    public function model(array $row)
    {
        return new User($row);
    }
}
```

## Difference from SkipsOnFailure
- **SkipsOnFailure:** Catches *any* exception during row processing (DB errors, logic errors, validation).
- **SkipsOnValidation:** Specifically targets validation errors. Use this if you want to handle bad user data differently from system failures.

*Note: If both are implemented, `SkipsOnValidation` takes precedence for validation errors.*

# WithBatchSize concern

The `WithBatchSize` concern allows you to define how many models should be buffered in memory before being inserted into the database in a single query.

## Why use it?
For large imports, inserting one record at a time is slow and creates heavy database load. Batching reduces the number of queries significantly.

*Note: This is a standardized alias for `WithBatchInserts` to provide better API consistency.*

## Usage

```php
use TurboExcel\Import\Concerns\ToModel;
use TurboExcel\Import\Concerns\WithBatchSize;

class LargeImport implements ToModel, WithBatchSize
{
    public function batchSize(): int
    {
        return 1000; // Insert in batches of 1000 records
    }

    public function model(array $row)
    {
        return new User($row);
    }
}
```

## Best Practice
A batch size between `500` and `2000` is generally optimal for most databases. Sizes that are too large might hit packet size limits or memory constraints.


# WithColumnWidths

The `WithColumnWidths` concern allows you to manually set the widths of specific columns in your exported XLSX file.

## Why use it?
Turbo-Excel focuses on streaming performance, which means it doesn't automatically calculate column widths (as this requires expensive font-width analysis). `WithColumnWidths` gives you a high-performance way to ensure your file data is readable from the start.

## Usage

You can use either column letters (A, B, C...) or 0-based numeric indices.

```php
use TurboExcel\Concerns\WithColumnWidths;
use TurboExcel\Concerns\FromCollection;

class UsersExport implements FromCollection, WithColumnWidths
{
    public function collection()
    {
        return User::all();
    }

    public function columnWidths(): array
    {
        return [
            'A' => 15, // UUID/Short string
            'B' => 45, // Email address
            'C' => 20, // Full Name
            'D' => 10, // Status
        ];
    }
}
```

## Tips
- Standard Excel width for a clear readability of emails is usually around `40` to `50`.
- Dates usually look best around `15` to `20`.
- If you don't define a width for a column, it will use the default Excel width (usually around `9.14`).

# WithInsertStrategy concern

The `WithInsertStrategy` concern allows you to explicitly define how your models should be persisted to the database.

## Usage
You must return one of the cases from the `InsertStrategy` Enum.

```php
use TurboExcel\Import\Concerns\WithInsertStrategy;
use TurboExcel\Enums\InsertStrategy;
use TurboExcel\Import\Concerns\ToModel;

class SyncedImport implements ToModel, WithInsertStrategy
{
    public function insertStrategy(): InsertStrategy
    {
        // Choose between INSERT, UPDATE, or UPSERT
        return InsertStrategy::UPSERT;
    }

    public function model(array $row)
    {
        return new User($row);
    }
}
```

## Strategies

| Strategy | Description |
| :--- | :--- |
| `InsertStrategy::INSERT` | (Default) Uses batch or single inserts. Fails if duplicates exist based on DB constraints. |
| `InsertStrategy::UPDATE` | Attempts to update records based on their primary key. |
| `InsertStrategy::UPSERT` | Uses Eloquent's `upsert()` method to either insert new records or update existing ones based on unique constraints. |

## Notes on Performance
`UPSERT` is generally the most efficient strategy for synchronizing large datasets as it performs both operations in a single optimized database call.

# WithRowFilter concern

The `WithRowFilter` concern allow you to filter out specific rows *before* they enter the processing pipeline (mapping, validation, or persistence).

## Why use it?
It is more efficient than returning `null` in `model()` because it prevents Turbo-Excel from even attempting to map or validate the row data.

## Usage

```php
use TurboExcel\Import\Concerns\WithRowFilter;
use TurboExcel\Import\Concerns\ToModel;

class CleanImport implements ToModel, WithRowFilter
{
    public function filterRow(array $row): bool
    {
        // $row contains the raw cells from the file (e.g. ['A' => 'value'])
        
        // Skip rows where the first column is empty
        return !empty($row[0]);
    }

    public function model(array $row)
    {
        return new User($row);
    }
}
```

## How it works
The `filterRow` check happens as the very first step when reading from the stream. If it returns `false`, Turbo-Excel immediately skips to the next row.

