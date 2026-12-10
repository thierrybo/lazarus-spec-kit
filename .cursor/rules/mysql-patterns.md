---
description: "MySQL/MariaDB Database patterns — SQLdb/Zeos connection, AUTO_INCREMENT, LAST_INSERT_ID(), UPSERT, JSON, stored procedures, transactions"
globs: ["**/*.pas", "**/*.pp", "**/*.sql"]
alwaysApply: false
---

# MySQL / MariaDB Database — Cursor Rules

Use these rules when developing with a MySQL or MariaDB database via SQLdb or ZeosLib in Lazarus.

## Mandatory Connection

```pascal
{ Base configuration }
FConnection.ConnectorType := 'MySQL 8.0'; // Or the matching mariadb one
FConnection.HostName := 'localhost';
FConnection.DatabaseName := 'mydb';
FConnection.UserName := 'root';
FConnection.Password := 'password';
FConnection.CharSet := 'utf8mb4';  // NEVER 'utf8' (only 3 bytes!)
FConnection.Transaction := FTransaction;
```

## AUTO_INCREMENT and LAST_INSERT_ID()

```pascal
// ⚠️ MySQL does NOT support RETURNING!
// Use LAST_INSERT_ID() after INSERT

LQuery.SQL.Text := 'INSERT INTO customers (name) VALUES (:name)';
LQuery.ParamByName('name').AsString := ACustomer.Name;
LQuery.ExecSQL;

// Get the generated ID
LQuery.SQL.Text := 'SELECT LAST_INSERT_ID() AS new_id';
LQuery.Open;
ACustomer.Id := LQuery.FieldByName('new_id').AsInteger;
```

## UPSERT — INSERT ... ON DUPLICATE KEY UPDATE

```pascal
LQuery.SQL.Text :=
  'INSERT INTO customers (cpf, name, email) ' +
  'VALUES (:cpf, :name, :email) ' +
  'ON DUPLICATE KEY UPDATE ' +
  '  name = VALUES(name), email = VALUES(email)';
LQuery.ExecSQL;
```

## Native JSON (MySQL 5.7+)

```pascal
{ Write JSON }
LQuery.ParamByName('settings').AsString := '{"theme":"dark"}';

{ Read a JSON field — ->> operator }
LQuery.SQL.Text := 'SELECT settings->>''$.theme'' FROM ... WHERE id = :id';
```

## Stored Procedures and Functions

| Type | Call |
|------|---------|
| **Procedure** | `CALL sp_name(:param)` + `ExecSQL` |
| **Scalar function** | `SELECT fn_name(:param)` + `Open` |
| **Procedure with result set** | `CALL sp_name(:param)` + `Open` |

## Transactions

```pascal
FTransaction.StartTransaction;
try
  FRepoA.Insert(LObjA);
  FRepoB.Insert(LObjB);
  FTransaction.Commit;
except
  FTransaction.Rollback;
  raise;
end;
```

## MySQL Error Handling

```pascal
except
  on E: EDatabaseError do
  begin
    raise EConflictException.Create('DB failure: ' + E.Message);
  end;
end;
```

## Important Caveats

| Topic | Rule |
|--------|-------|
| **Charset** | `utf8mb4` ALWAYS (never `utf8` — only 3 bytes in MySQL!) |
| **Engine** | `InnoDB` ALWAYS (never MyISAM in new projects) |
| **RETURNING** | ❌ Does NOT exist in MySQL — use `LAST_INSERT_ID()` |
| **COLLATE** | `utf8mb4_unicode_ci` for correct case-insensitive comparison |
| **Boolean** | `TINYINT(1)` — MySQL convention, map as `AsBoolean` |
| **Timestamps** | `ON UPDATE CURRENT_TIMESTAMP` for auto-update |

## Metadata — Checking Existence

```sql
-- Does the table exist?
SELECT COUNT(*) FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'customers';

-- Does the column exist?
SELECT COUNT(*) FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'customers' AND column_name = 'email';
```

## Prohibitions in MySQL

- ❌ Concatenating SQL — use parameters
- ❌ `utf8` as charset — use `utf8mb4`
- ❌ `RETURNING` (does not exist) — use `LAST_INSERT_ID()`
- ❌ `MyISAM` for new tables — use `InnoDB`
- ❌ `SELECT *` without `LIMIT` — paginate with `LIMIT/OFFSET`
- ❌ N+1 queries — use JOIN/subquery
- ❌ `RDB$` for metadata — use `information_schema`
