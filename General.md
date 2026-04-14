# WithEvents

The `WithEvents` concern allows you to hook into the lifecycle of an export or import by registering event listeners directly within your class.

## Interface

`TurboExcel\Concerns\WithEvents`

## Usage

Implement the `registerEvents()` method and return an array where keys are event class names and values are callables.

### Available Events
- `TurboExcel\Events\BeforeExport`
- `TurboExcel\Events\AfterExport`
- `TurboExcel\Events\BeforeImport`
- `TurboExcel\Events\AfterImport`

### Example

```php
use TurboExcel\Concerns\WithEvents;
use TurboExcel\Events\AfterExport;

class UsersExport implements WithEvents
{
    public function registerEvents(): array
    {
        return [
            AfterExport::class => function(AfterExport $event) {
                // Log performance or send notification
                Log::info("Export finished in {$event->getDuration()} seconds");
            },
        ];
    }
}
```

# WithErrorHandling

The `WithErrorHandling` concern provides a unified interface for catching and handling exceptions that occur during both the **Export** and **Import** processes.

## Usage

```php
use TurboExcel\Concerns\WithErrorHandling;
use Throwable;

class RobustProcess implements WithErrorHandling
{
    public function handleError(Throwable $e): void
    {
        // Log the error
        \Log::error('Turbo-Excel error: ' . $e->getMessage());

        // Notify an external service
        \Sentry::captureException($e);

        // Or handle specific exceptions
        if ($e instanceof \TurboExcel\Exceptions\TurboExcelException) {
            // ...
        }
    }
}
```

## How it works
If an exception is thrown during the pipeline:
1. Turbo-Excel checks if your class implements `WithErrorHandling`.
2. If it does, `handleError($e)` is called.
3. If it does **not**, the exception is thrown normally (to be caught by your controller or the global exception handler).

## Difference from SkipsOnError
- **SkipsOnError (Import Only):** Designed specifically for row-level processing errors. It allows the import to *continue* for subsequent rows.
- **WithErrorHandling (Import & Export):** A more global handler for the entire process. Use it for fatal errors or when you want a single place to log all failures.

# WithLimit

The `WithLimit` concern allows you to cap the number of rows processed during either an **Export** or an **Import**.

## Usage (Export)
When exporting, `WithLimit` ensures that the resulting file contains no more than the specified number of data rows.

```php
use TurboExcel\Concerns\WithLimit;
use TurboExcel\Concerns\FromQuery;

class TopSalesExport implements FromQuery, WithLimit
{
    public function query()
    {
        return Sale::orderByDesc('amount');
    }

    public function limit(): int
    {
        return 1000; // Only export the top 1000 sales
    }
}
```

## Usage (Import)
When importing, `WithLimit` stops the import process once the limit is reached. This is useful for testing or processing partial datasets.

```php
use TurboExcel\Import\Concerns\ToModel;
use TurboExcel\Import\Concerns\WithLimit;

class UsersImport implements ToModel, WithLimit
{
    public function model(array $row)
    {
        return new User([...]);
    }

    public function limit(): int
    {
        return 100; // Only import the first 100 users from the file
    }
}
```

## Difference from WithChunkSize
- **WithLimit:** Controls the **Total** number of rows processed.
- **WithChunkSize:** Controls how many rows are kept in memory at once during processing.
- You can (and often should) use both together for maximum performance.

# WithTranslation

The `WithTranslation` concern enables automatic localization of headings (Export) and header keys (Import) using Laravel's translation system.

## Usage (Export)
When implemented, Turbo-Excel will pass every heading string through the `trans()` helper.

```php
use TurboExcel\Concerns\WithTranslation;
use TurboExcel\Concerns\WithHeadings;

class OrdersExport implements WithHeadings, WithTranslation
{
    public function headings(): array
    {
        return [
            'orders.id',
            'orders.customer_name',
            'orders.total_amount',
        ];
    }
}
```
*If `orders.id` is translated to "Order ID" in your `lang/en/orders.php`, that is what will appear in the spreadsheet.*

## Usage (Import)
When importing with `WithHeaderRow`, the dictionary keys will be translated before mapping. This allows you to use localized spreadsheets while keeping your mapping keys consistent.

```php
use TurboExcel\Import\Concerns\WithHeaderRow;
use TurboExcel\Concerns\WithTranslation;

class FastImport implements WithHeaderRow, WithTranslation
{
    // If the Excel column is "Nome do Usuário", it matches "users.name" 
    // if your translations are set up that way.
}
```

## Benefits
- **Multi-language support:** Easily export files in the user's preferred language.
- **Clean Code:** Keep your concern classes clean of `__()` or `trans()` calls.
- **Decoupling:** Change labels in your language files without touching your export logic.

# WithAnonymization

The `WithAnonymization` concern allows you to declaratively mask sensitive data (PII/GDPR) across your processing pipeline.

## Feature Overview
- **Shared Concern:** Works for both Exports and Imports.
- **In-place replacement:** Uses a high-performance loop to replace sensitive values before they are written (export) or persisted (import).
- **Conditional:** Can be toggled dynamically based on environment or user permissions.

## Usage

Implement the interface and define which columns should be masked.

```php
namespace App\Exports;

use TurboExcel\Concerns\FromArray;
use TurboExcel\Concerns\WithAnonymization;

class UsersExport implements FromArray, WithAnonymization
{
    public function array(): array
    {
        return [
            ['id' => 1, 'name' => 'John Doe', 'email' => 'john@example.com'],
        ];
    }

    /**
     * Optional: Determine if anonymization should run. 
     * Defaults to true if this method is not present.
     */
    public function isAnonymizationEnabled(): bool
    {
        return app()->environment('production');
    }

    /**
     * Column keys to mask.
     */
    public function anonymizeColumns(): array
    {
        return ['name', 'email'];
    }

    /**
     * Replacement string (default is empty string).
     */
    public function anonymizeReplacement(): string
    {
        return '[HIDDEN]';
    }
}
```

## How it works

### For Exports
The masking occurs after results are mapped but before they are passed to the spreadsheet writer. This ensures that sensitive data never enters the generated file.

### For Imports
The masking occurs after the row has been mapped to its associative keys but **before** it is passed to `RowValidator` or `model()`. This allows you to "scrub" data before it touches your database or is validated.

> [!CAUTION]
> If you perform validation on anonymized fields, ensure your validation rules allow for the replacement string (e.g., if you replace an email with `[HIDDEN]`, a standard `email` validation rule will fail).
