# Update

**Function executeUpdate()**:

The executeUpdate method can be used to update in Tables.

The function requieres the full SQL-Query without the `UPDATE` keyword.

> This method is SQL-Injection save by default. To disable SQL-Injection-Prevention in order to use escapecharacters like `'`, you need to supply a `true` boolean value.

Structure:

1. SQL-Query

Example:

```php
// Example with escapecharacters denyed
$msql->executeUpdate('Users SET email="admin.atjontv@atvg-studios.at" WHERE email="adm1n.atjontv@atvg-studios.at"');
$msql->executeUpdate('Users SET email="admin.atjontv@atvg-studios.at" WHERE email="adm1n.atjontv@atvg-studios.at"', false);

// Example with escapecharacters allowed
$msql->executeUpdate('Users SET email="admin.atjontv@atvg-studios.at" WHERE email="adm1n.atjontv@atvg-studios.at"', true);
```

SQL-Query:

```SQL
UPDATE Users SET email="admin.atjontv@atvg-studios.at" WHERE email="adm1n.atjontv@atvg-studios.at";
```