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
