# Insert

**Function executeInsert()**:

The executeInsert method can be used to insert Databases and Tables.

The function requieres the full SQL-Query without the `INSERT` keyword.

> This method is SQL-Injection save by default. To disable SQL-Injection-Prevention in order to use escapecharacters like `'`, you need to supply a `true` boolean value.

Structure:

1. SQL-Query

Example:

```php
// Example with escapecharacters denyed
$msql->executeInsert('INTO Users (name, email) VALUES ("AtjonTV", "admin.atjontv@atvg-studios.at"');
$msql->executeInsert('INTO Users (name, email) VALUES ("AtjonTV", "admin.atjontv@atvg-studios.at"', false);

// Example with escapecharacters allowed
$msql->executeInsert('INTO Users (name, email) VALUES ("AtjonTV", "admin.atjontv@atvg-studios.at"', true);
```

SQL-Query:

```SQL
INSERT INTO Users (name, email) VALUES ("AtjonTV", "admin.atjontv@atvg-studios.at";
```