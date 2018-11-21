# Delete

**Function executeDelete()**:

The executeDelete method can be used to delete from Databases or Tables.

The function requieres the full SQL-Query without the `DELETE` keyword.

> This method is SQL-Injection save by default. To disable SQL-Injection-Prevention in order to use escapecharacters like `'`, you need to supply a `true` boolean value.

Structure:

1. SQL-Query

Example:

```php
// Example with escapecharacters denyed
$msql->executeDelete('Users WHERE email="adm1n.atjontv@atvg-studios.at"');
$msql->executeDelete('Users WHERE email="adm1n.atjontv@atvg-studios.at"', false);

// Example with escapecharacters allowed
$msql->executeDelete('Users WHERE email="adm1n.atjontv@atvg-studios.at"', true);
```

SQL-Query:

```SQL
DELETE Users WHERE email="adm1n.atjontv@atvg-studios.at";
```