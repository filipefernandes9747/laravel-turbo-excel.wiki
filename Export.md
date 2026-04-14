# Exportable (Trait)

## Purpose
Adds a fluent, developer-friendly API to your export classes.

## Detailed Documentation
By using this trait, you can trigger downloads, streams, and storage directly from the export object itself without needing to use the `TurboExcel` facade in your controller.

## Available Methods
- `download(string $filename, ?Format $format = null)`
- `stream(string $filename, ?Format $format = null)`
- `store(string $path, ?string $disk = null, ?Format $format = null)`
- `export(string $path, ?Format $format = null)`
- `queue(string $path, ?string $disk = null, ?Format $format = null)`

## Example
```php
use TurboExcel\Concerns\Exportable;

class UsersExport implements FromQuery
{
    use Exportable;
    // ...
}

// Then in your controller:
return (new UsersExport())->download('users.xlsx');
```
# FromArray

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface FromArray
{
    public function array(): array;
}
```

## Purpose
Simple and direct. Use `FromArray` when your data is already stored in a standard PHP array.

## Detailed Documentation
This is the most "raw" way to provide data. Turbo-Excel will iterate over the returned array and write every child item as a row.

## Example
```php
namespace App\Exports;

use TurboExcel\Concerns\FromArray;

class StatsExport implements FromArray
{
    public function array(): array
    {
        return [
            ['Metric', 'Value'],
            ['Signups', 1500],
            ['Revenue', '$5,000'],
        ];
    }
}
```
# FromCollection

## Interface / Signature
```php
namespace TurboExcel\Concerns;

use Illuminate\Support\Collection;

interface FromCollection
{
    public function collection(): Collection;
}
```

## Purpose
`FromCollection` is ideal for exporting small to medium datasets that you have already loaded or manipulated as an Illuminate Collection.

## Detailed Documentation
Use this concern when your data isn't a direct database query—for example, when you've performed complex calculations or merged multiple data sources into a single Collection in memory.

> [!WARNING]
> Because the entire Collection must reside in memory before the export starts, this concern is **not recommended** for very large datasets (e.g., > 50,000 rows), as it may lead to Out of Memory (OOM) errors. For large datasets, use `FromQuery` or `FromGenerator`.
## Example
```php
namespace App\Exports;

use TurboExcel\Concerns\FromCollection;

class ActiveUsersExport implements FromCollection
{
    public function collection(): Collection
    {
        return collect([
            ['name' => 'Alice', 'email' => 'alice@example.com'],
            ['name' => 'Bob', 'email' => 'bob@example.com'],
        ]);
    }
}
```
# FromGenerator

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface FromGenerator
{
    public function generator(): \Generator;
}
```

## Purpose
`FromGenerator` provides ultimate flexibility for custom streaming sources. 

## Detailed Documentation
If your data comes from a non-Laravel source—like a third-party API that uses pagination or a large text file—you can use a PHP Generator to `yield` rows one-by-one. This keeps memory usage low because only one row is ever loaded at a time.

## Example
```php
namespace App\Exports;

use TurboExcel\Concerns\FromGenerator;

class ApiExport implements FromGenerator
{
    public function generator(): \Generator
    {
        $page = 1;
        while ($results = MyApiService::fetchPage($page)) {
            foreach ($results as $item) {
                yield $item;
            }
            $page++;
        }
    }
}
```
# FromQuery

## Interface / Signature
```php
namespace TurboExcel\Concerns;

use Illuminate\Database\Eloquent\Builder as EloquentBuilder;
use Illuminate\Database\Eloquent\Relations\Relation;
use Illuminate\Database\Query\Builder;

interface FromQuery
{
    /**
     * @return Builder|EloquentBuilder|Relation
     */
    public function query();
}
```

## Purpose
The `FromQuery` concern is the best choice for exporting massive datasets from your database. It uses Laravel's `lazy()` chunking under the hood to ensure that memory usage remains perfectly flat, regardless of how many millions of rows you are exporting.

## Detailed Documentation
When you implement `FromQuery`, Turbo-Excel will:
1.  Execute the query.
2.  Stream results using a database cursor or chunked queries (defaulting to 1000 rows per chunk).
3.  Write each row directly to the spreadsheet stream without loading the entire result set into memory.

> [!TIP]
> Always ensure your query includes an `orderBy` if you are using it in conjunction with background `Queue` jobs or specialized multi-sheet splitting, to ensure consistent row delivery.
## Example
```php
namespace App\Exports;

use App\Models\User;
use TurboExcel\Concerns\FromQuery;

class UsersExport implements FromQuery
{
    public function query()
    {
        return User::query()->where('active', true);
    }
}
```
# WithAnonymization

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithAnonymization
{
    public function anonymizeColumns(): array;
    public function anonymizeReplacement(): string;
}
```

## Purpose
Declaratively mask sensitive data (PII/GDPR) across your **Exports** and **Imports** without cluttering your logic. 

## Detailed Documentation
### Exports
This concern runs at the very end of the row pipeline. It performs an in-place replacement of the values in the specified columns with your replacement string.

### Imports
The transformation happens after mapping but **before** validation and persistence. This ensures sensitive data is masked before it ever hits your database or satisfies validation rules (like unique constraints on sensitive fields).

You can also implement `isAnonymizationEnabled(): bool` if you want to conditionally toggle this for Exports based on the current user's permissions.

## Example
```php
class UsersExport implements FromQuery, WithMapping, WithAnonymization
{
    public function query() { return User::query(); }

    public function anonymizeColumns(): array
    {
        return ['email', 'phone', 'address'];
    }

    public function anonymizeReplacement(): string
    {
        return '****';
    }
}
```
# WithChunkSize

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithChunkSize
{
    public function chunkSize(): int;
}
```

## Purpose
Controls the internal database chunk size when using `FromQuery`.

## Detailed Documentation
By default, Turbo-Excel reads 1,000 rows at a time from your database. You can increase this for faster performance (fewer DB hits) or decrease it if each row contains a massive amount of data (to save memory).

## Example
```php
class HugeExport implements FromQuery, WithChunkSize
{
    public function chunkSize(): int
    {
        return 5000;
    }

    public function query() { ... }
}
```
# WithColumnFormatting

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithColumnFormatting
{
    /**
     * Define column formats (for XLSX only).
     *
     * Keys can be:
     * - Column index (0, 1, 2)
     * - Column letter (A, B, C)
     *
     * @return array<int|string, string>
     */
    public function columnFormats(): array;
}
```

## Purpose
Native Excel number formatting. Use this to ensure dates, currencies, and percentages look correct and maintain precision when opened in Excel.

## Detailed Documentation
OpenSpout allows you to set number formats for entire columns without loading the sheet into memory. This concern is **XLSX only**.

Available formats include common Excel strings like:
- `#,##0.00 €` (Currency)
- `dd/mm/yyyy` (Date)
- `0.00%` (Percentage)
- `@` (Force Text)

## Example
```php
class FinancialExport implements FromArray, WithColumnFormatting
{
    public function columnFormats(): array
    {
        return [
            'B' => '#,##0.00 €', // Using column letter
            2   => 'dd/mm/yyyy', // Using 0-based index
        ];
    }

    public function array(): array { ... }
}
```
# WithCsvOptions

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithCsvOptions
{
    public function delimiter(): string;
    public function enclosure(): string;
    public function addBom(): bool;
}
```

## Purpose
Fine-tune how your CSV files are generated.

## Detailed Documentation
- **`delimiter()`**: Sets the separator character (default is `,`).
- **`enclosure()`**: Sets the character used for wrapping fields (default is `"`).
- **`addBom()`**: Adds a UTF-8 Byte Order Mark (`EF BB BF`) to the start of the file. This is highly recommended if your data contains special characters (like € or non-Latin alphabets) and will be opened in Microsoft Excel.

## Example
```php
class EuropeanCsvExport implements FromQuery, WithCsvOptions
{
    public function delimiter(): string { return ';'; }
    public function enclosure(): string { return '"'; }
    public function addBom(): bool      { return true; }

    public function query() { ... }
}
```
# WithDebug

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithDebug
{
}
```

## Purpose
Marker interface to enable verbose performance logging for Exports.

## Detailed Documentation
When an Export class implements `WithDebug`, Turbo-Excel will automatically emit detailed logs to your default Laravel Log (`storage/logs/laravel.log`).

Logs include:
- Start and end timestamps.
- Memory usage peaks.
- Row processing speed.
- Database chunking metrics.

Excellent for profiling "Enormous" datasets.

## Example
```php
class HugeExport implements FromQuery, WithDebug
{
    // ...
}
```
# WithHeadings

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithHeadings
{
    public function headings(): array;
}
```

## Purpose
Allows you to define a specific first row of headers for your spreadsheet.

## Detailed Documentation
If you do **not** implement `WithHeadings`, Turbo-Excel will attempt to auto-generate headers from the keys of the first row of data (if it is an associative array). Implementing this interface gives you explicit control over the labels.

## Example
```php
class UsersExport implements FromArray, WithHeadings
{
    public function headings(): array
    {
        return ['User Name', 'Electronic Mail', 'Account Created'];
    }

    public function array(): array { ... }
}
```
# WithMapping

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithMapping
{
    public function map($row): array;
}
```

## Purpose
Transform your data models or raw objects into a clean array format before they are written to the file.

## Detailed Documentation
`WithMapping` is essential when you are exporting Eloquent models. Instead of the spreadsheet containing the entire model state (including hidden fields), you can select and format exactly what you want.

## Example
```php
class UsersExport implements FromQuery, WithMapping
{
    public function query() { return User::query(); }

    public function map($user): array
    {
        return [
            $user->id,
            $user->name,
            $user->created_at->format('Y-m-d'),
        ];
    }
}
```
# WithMultipleSheets (XLSX only)

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithMultipleSheets
{
    /**
     * @return array<object>
     */
    public function sheets(): array;
}
```

## Purpose
Exports multiple worksheets into a single XLSX workbook.

## Detailed Documentation
The `sheets()` method should return an array of export objects. Each individual object can implement its own data source (Query, Collection, etc.) and its own formatting concerns (Styles, Mapping, etc.).

## Example
```php
class MonthlyReport implements WithMultipleSheets
{
    public function sheets(): array
    {
        return [
            new UsersSheetExport(),
            new OrdersSheetExport(),
            new AnalyticsSheetExport(),
        ];
    }
}
```
# WithQuerySplitBySheet

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithQuerySplitBySheet
{
    public function query();
    public function splitByColumn(): string;
    public function sheet(mixed $row): object;
}
```

## Purpose
The fastest way to split a massive flat table into multiple logical worksheets.

## Detailed Documentation
Instead of running separate queries for every sheet (which is slow), this concern runs **exactly one query**.
It monitors the value of `splitByColumn()`. Every time that value changes, it automatically closes the current sheet and opens a new one.

> [!IMPORTANT]
> Your query **must be ordered** by the split column for this to work correctly.
The `sheet(mixed $row)` method is called at the start of every new segment. You can return different handler classes to apply different headers or styles to different sheets.

## Example
```php
class SalesByRegionExport implements WithQuerySplitBySheet
{
    public function query() {
        return DB::table('sales')->orderBy('region');
    }

    public function splitByColumn(): string {
        return 'region';
    }

    public function sheet($row): object {
        return new RegionSalesHandler($row->region);
    }
}
```
# WithStyles

## Interface / Signature
```php
namespace TurboExcel\Concerns;

use OpenSpout\Common\Entity\Style\Style;

interface WithStyles
{
    /**
     * @return array<int|string, Style>
     */
    public function styles(): array;
}
```

## Purpose
Apply fonts, colors, borders, and alignment to your rows and columns.

## Detailed Documentation
Turbo-Excel makes styling extremely efficient. Styles are applied as the stream is written, so there is zero memory overhead for large sheets.

You can target:
- **'header'**: Styles just the first row.
- **Integers (0, 1, 2)**: Styles a specific column by index.
- **Letters (A, B, C)**: Styles a specific column by letter.

## Example
```php
use OpenSpout\Common\Entity\Style\Style;
use OpenSpout\Common\Entity\Style\Color;

class StyledExport implements FromArray, WithStyles
{
    public function styles(): array
    {
        return [
            // Style the header row
            'header' => (new Style())
                 ->setFontBold()
                 ->setBackgroundColor(Color::rgb(230, 230, 230)),

            // Style an entire column
            'A' => (new Style())->setFontItalic(),
        ];
    }
}
```
# WithTitle

## Interface / Signature
```php
namespace TurboExcel\Concerns;

interface WithTitle
{
    public function title(): string;
}
```

## Purpose
Sets the name of the worksheet tab.

## Detailed Documentation
Only applicable to **XLSX** exports. If not implemented, Excel defaults to "Sheet1". Note that Excel has a characters limit (31) and certain restricted characters for sheet names.

## Example
```php
class MonthlyReport implements FromArray, WithTitle
{
    public function title(): string
    {
        return 'April 2024 Report';
    }
}
```

# WithProperties

The `WithProperties` concern allows you to set the document properties (metadata) of the exported XLSX file.

## Why use it?
Document properties provide professional metadata such as the author, title, and keywords, which are visible in file explorers and spreadsheet software (like Excel).

## Usage

```php
use TurboExcel\Concerns\WithProperties;
use TurboExcel\Concerns\FromCollection;

class UsersExport implements FromCollection, WithProperties
{
    public function collection()
    {
        return User::all();
    }

    public function properties(): array
    {
        return [
            'title'       => 'User List Export',
            'description' => 'A list of all registered users as of ' . now(),
            'subject'     => 'User Management',
            'creator'     => 'Your Application Name',
            'keywords'    => 'users, export, admin',
            'category'    => 'Reports',
        ];
    }
}
```

## Supported Properties
| Key | Description |
| :--- | :--- |
| `title` | The title of the document. |
| `subject` | The topic of the document. |
| `creator` | The author/application that created the file. |
| `keywords` | Tags for searching. |
| `description` | A brief summary of the content. |
| `category` | The classification of the document. |


# WithStrictNullComparison

The `WithStrictNullComparison` concern ensures that `null` values in your data are handled strictly during the export process.

## Why use it?
By default, PHP might loosely compare `null` to empty strings in some contexts, or you might want to ensure that a `null` value in a database column is explicitly distinguishable from an empty string in the generated spreadsheet.

## Usage

```php
use TurboExcel\Concerns\WithStrictNullComparison;
use TurboExcel\Concerns\FromArray;

class StrictExport implements FromArray, WithStrictNullComparison
{
    public function array(): array
    {
        return [
            ['id' => 1, 'note' => 'Has note'],
            ['id' => 2, 'note' => ''],   // Empty string
            ['id' => 3, 'note' => null], // Null value
        ];
    }
}
```

## Benefits
- **Data Integrity:** Ensures that blank cells in Excel accurately represent `null` values from your database or data source.
- **Precision:** Critical for financial or statistical data where `0`, `""` (empty string), and `null` have different mathematical or logical meanings.


# WithColumnWidths

The `WithColumnWidths` concern allows you to manually set the widths for specific columns in your XLSX exports.

## Why use it?
While automatic column sizing sounds convenient, it requires counting the characters in every single cell of every row, which significantly degrades performance during large streaming exports. `WithColumnWidths` provides a high-performance alternative by allowing you to define static widths.

## Usage

Implement the `WithColumnWidths` interface in your export class:

```php
namespace App\Exports;

use TurboExcel\Concerns\FromArray;
use TurboExcel\Concerns\WithColumnWidths;

class UsersExport implements FromArray, WithColumnWidths
{
    public function array(): array
    {
        return [
            ['Name', 'Email', 'Biography'],
            ['Alice', 'alice@example.com', 'A very long biography that would benefit from a wider column.'],
        ];
    }

    public function columnWidths(): array
    {
        return [
            'A' => 20,
            'B' => 30,
            'C' => 50,
        ];
    }
}
```

## Key features
- **Column Indices:** You can use column letters (e.g., `'A'`, `'B'`) or 1-based numerical indices (e.g., `1`, `2`).
- **Performance:** Column widths are set once in the sheet metadata, keeping the row-streaming loop incredibly fast.
- **Precision:** Units are based on the standard Excel character width.

> [!NOTE]
> This concern is currently only supported for **XLSX** exports. CSV exports will ignore these settings.
