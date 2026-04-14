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

# WithErrorHandling concern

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
