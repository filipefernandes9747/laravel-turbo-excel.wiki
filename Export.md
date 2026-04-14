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


# WithStrictNullComparison concen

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
