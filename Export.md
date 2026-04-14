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
