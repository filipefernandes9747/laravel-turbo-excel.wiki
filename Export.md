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
