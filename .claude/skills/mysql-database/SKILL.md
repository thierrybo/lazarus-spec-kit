---
name: "MySQL Database"
description: "Development patterns for MySQL/MariaDB via SQLdb (or ZeosLib) — connection, stored procedures, AUTO_INCREMENT, JSON, triggers, replication, migrations"
---

# MySQL Database — Skill

Use this skill when working with a MySQL or MariaDB database in FreePascal/Lazarus projects via SQLdb (`TMySQL80Connection`, unit `mysql80conn`; `mysql57conn`, `mysql56conn`… for older client libraries). ZeosLib (`TZConnection`, protocol `mysql`/`mariadb`) is an alternative with a similar approach.

## When to Use

- When configuring a SQLdb/Zeos connection to MySQL or MariaDB
- When creating tables, stored procedures, functions, triggers and views
- When implementing Repositories with SQLdb/Zeos + MySQL
- When working with native JSON (MySQL 5.7+), Full-Text Search, Partitioning
- When planning schema migrations (versioned scripts)
- When developing web applications with a MySQL backend

## MySQL Versions

| Version | Relevant New Features |
|--------|----------------------|
| **5.7** | Native JSON, Generated Columns, `sys` schema, Group Replication |
| **8.0** | Recursive CTEs, Window Functions, `DEFAULT (expr)`, Roles, `INVISIBLE` indexes, `NOWAIT`/`SKIP LOCKED` |
| **8.4 LTS** | LTS release, Firewall improvements, Plugin improvements |
| **9.0+** | Vector type, JavaScript stored programs (preview) |

### MariaDB

| Version | Relevant New Features |
|--------|----------------------|
| **10.2** | Recursive CTEs, Window Functions, `DEFAULT (expr)` |
| **10.3** | `INVISIBLE` columns, `INTERSECT`/`EXCEPT`, Sequences |
| **10.5** | `INET6` type, `JSON_TABLE`, S3 storage engine |
| **11.0+** | Release calendar, UUID v7, `VECTOR` type |

> **Recommendation:** Use MySQL 8.0+ or MariaDB 10.5+ for new projects.

## SQLdb Connection to MySQL

### Minimal Configuration

```pascal
unit MyApp.Infra.Database.MySQL.Connection;

{$mode objfpc}{$H+}

interface

uses
  sqldb,
  mysql80conn;   // TMySQL80Connection (libmysqlclient 8.x)

type
  /// <summary>
  ///   MySQL connection factory via SQLdb.
  /// </summary>
  TMySQLConnectionFactory = class
  public
    class function CreateConnection(
      const AServer: string;
      const ADatabase: string;
      const AUserName: string = 'root';
      const APassword: string = '';
      APort: Integer = 3306
    ): TMySQL80Connection;
  end;

implementation

uses
  SysUtils;

class function TMySQLConnectionFactory.CreateConnection(
  const AServer, ADatabase, AUserName, APassword: string;
  APort: Integer): TMySQL80Connection;
begin
  if Trim(ADatabase) = '' then
    raise EArgumentException.Create('ADatabase cannot be empty');

  Result := TMySQL80Connection.Create(nil);
  try
    Result.HostName := AServer;
    Result.Port := APort;
    Result.DatabaseName := ADatabase;
    Result.UserName := AUserName;
    Result.Password := APassword;

    { Recommended settings }
    Result.CharSet := 'utf8mb4';  // ALWAYS utf8mb4 (supports emoji/4-byte)

    { Every SQLdb connection needs a transaction }
    Result.Transaction := TSQLTransaction.Create(Result); // freed with the connection

    Result.Open;
  except
    Result.Free;
    raise;
  end;
end;

end.
```

### TSQLDBLibraryLoader — Configuring the Client Library

```pascal
uses
  sqldb,
  sqldblib,
  mysql80conn;

var
  LLoader: TSQLDBLibraryLoader;
begin
  LLoader := TSQLDBLibraryLoader.Create(nil);
  { Create it before the first connection opens — usually in the DataModule }
  LLoader.ConnectionType := 'MySQL 8.0';
  { For MySQL 8.x: libmysql.dll }
  LLoader.LibraryName := 'C:\MySQL\lib\libmysql.dll';
  { For MariaDB: libmariadb.dll (compatible with the MySQL client API) }
  // LLoader.LibraryName := 'C:\MariaDB\lib\libmariadb.dll';
  LLoader.Enabled := True;
end;
```

> **WARNING:** `utf8` in MySQL has only 3 bytes (it does not support emoji 🎉). **Always use `utf8mb4`** for the full charset. MySQL's `utf8` is an alias for `utf8mb3`.

### Connection Pooling

SQLdb has no built-in connection pool. Use one connection (with its transaction) per thread or per session — a `TMySQL80Connection` must **never** be shared between threads without a lock — or keep a small pool of your own (e.g. a `TThreadList` of open connections).

### SSL/TLS

```pascal
{ SQLdb passes MYSQL_OPT_* names in Params to mysql_options() }
Result.Params.Values['MYSQL_OPT_SSL_CA'] := '/path/to/ca-cert.pem';
Result.Params.Values['MYSQL_OPT_SSL_CERT'] := '/path/to/client-cert.pem';
Result.Params.Values['MYSQL_OPT_SSL_KEY'] := '/path/to/client-key.pem';
```

## Data Types — MySQL ↔ FreePascal/Lazarus Mapping

| MySQL | FreePascal/Lazarus (SQLdb) | Note |
|-------|------------------|------------|
| `INT` / `INTEGER` | `ftInteger` / `AsInteger` | 32-bit signed |
| `BIGINT` | `ftLargeint` / `AsLargeInt` | 64-bit |
| `SMALLINT` | `ftSmallint` / `AsSmallInt` | 16-bit |
| `TINYINT` | `ftSmallint` / `AsSmallInt` | 8-bit (there is no `ftByte`) |
| `TINYINT(1)` | `ftBoolean` / `AsBoolean` | MySQL convention for Boolean |
| `VARCHAR(N)` | `ftString` / `AsString` | Bounded text |
| `TEXT` | `ftMemo` / `AsString` | Long text (up to 64KB) |
| `LONGTEXT` | `ftMemo` / `AsString` | Very long text (up to 4GB) |
| `DECIMAL(P,S)` | `ftBCD` / `AsCurrency` | Monetary values |
| `DOUBLE` | `ftFloat` / `AsFloat` | Floating point |
| `FLOAT` | `ftSingle` / `AsSingle` | 32-bit float |
| `DATE` | `ftDate` / `AsDateTime` | Date only |
| `TIME` | `ftTime` / `AsDateTime` | Time only |
| `DATETIME` | `ftDateTime` / `AsDateTime` | Date + Time (no timezone) |
| `TIMESTAMP` | `ftDateTime` / `AsDateTime` | Date + Time (auto-update, UTC) |
| `BOOLEAN` / `BOOL` | `ftBoolean` / `AsBoolean` | Alias for `TINYINT(1)` |
| `JSON` | `ftMemo` / `AsString` | Native JSON (MySQL 5.7+) |
| `BLOB` | `ftBlob` / `AsBytes` | Binary data |
| `LONGBLOB` | `ftBlob` / `AsBytes` | Large binary (up to 4GB) |
| `ENUM(...)` | `ftString` / `AsString` | Up to 65535 values |
| `SET(...)` | `ftString` / `AsString` | Combination of values |
| `CHAR(36)` | `ftString` / `AsString` | UUID as a string |

## AUTO_INCREMENT

### Table with AUTO_INCREMENT

```sql
CREATE TABLE customers (
  id    INT AUTO_INCREMENT PRIMARY KEY,
  name  VARCHAR(100) NOT NULL,
  email VARCHAR(150)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Getting the Generated ID in FreePascal/Lazarus

```pascal
/// <summary>
///   Inserts a customer and gets the id generated by AUTO_INCREMENT.
///   MySQL does NOT support RETURNING — use LAST_INSERT_ID().
/// </summary>
procedure TMySQLCustomerRepository.Insert(ACustomer: TCustomer);
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection;

    { Method 1: Two queries (safer and more portable) }
    LQuery.SQL.Text :=
      'INSERT INTO customers (name, cpf, email, status) ' +
      'VALUES (:name, :cpf, :email, :status)';
    LQuery.ParamByName('name').AsString := ACustomer.Name;
    LQuery.ParamByName('cpf').AsString := ACustomer.Cpf;
    LQuery.ParamByName('email').AsString := ACustomer.Email;
    LQuery.ParamByName('status').AsSmallInt := Ord(ACustomer.Status);
    LQuery.ExecSQL;

    { Get LAST_INSERT_ID() }
    LQuery.SQL.Text := 'SELECT LAST_INSERT_ID() AS new_id';
    LQuery.Open;
    ACustomer.Id := LQuery.FieldByName('new_id').AsInteger;

    { Method 2: Via TMySQL80Connection.GetInsertID (same session, more direct) }
    // ACustomer.Id := (FConnection as TMySQL80Connection).GetInsertID;
  finally
    LQuery.Free;
  end;
end;
```

> **⚠️ WARNING:** MySQL does **NOT** support `RETURNING`. Use `LAST_INSERT_ID()` or `TMySQL80Connection.GetInsertID`. This is a **critical difference** compared to Firebird and PostgreSQL.

## UPSERT — INSERT ... ON DUPLICATE KEY UPDATE

```sql
-- Insert, or update if the PK/UNIQUE already exists
INSERT INTO customers (cpf, name, email, status)
VALUES (:cpf, :name, :email, :status)
ON DUPLICATE KEY UPDATE
  name = VALUES(name),
  email = VALUES(email),
  status = VALUES(status);

-- MySQL 8.0.19+: Alias with AS
INSERT INTO customers (cpf, name, email, status)
VALUES (:cpf, :name, :email, :status) AS new_data
ON DUPLICATE KEY UPDATE
  name = new_data.name,
  email = new_data.email,
  status = new_data.status;
```

**In FreePascal/Lazarus:**

```pascal
procedure TMySQLCustomerRepository.Upsert(ACustomer: TCustomer);
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection;
    LQuery.SQL.Text :=
      'INSERT INTO customers (cpf, name, email, status) ' +
      'VALUES (:cpf, :name, :email, :status) ' +
      'ON DUPLICATE KEY UPDATE ' +
      '  name = VALUES(name), email = VALUES(email), status = VALUES(status)';
    LQuery.ParamByName('cpf').AsString := ACustomer.Cpf;
    LQuery.ParamByName('name').AsString := ACustomer.Name;
    LQuery.ParamByName('email').AsString := ACustomer.Email;
    LQuery.ParamByName('status').AsSmallInt := Ord(ACustomer.Status);
    LQuery.ExecSQL;

    { Get the ID (whether insert or update) }
    LQuery.SQL.Text := 'SELECT LAST_INSERT_ID() AS new_id';
    LQuery.Open;
    ACustomer.Id := LQuery.FieldByName('new_id').AsInteger;
  finally
    LQuery.Free;
  end;
end;
```

## Native JSON (MySQL 5.7+)

### Storage and Querying

```sql
-- Table with a JSON column
CREATE TABLE customer_settings (
  customer_id  INT NOT NULL REFERENCES customers(id),
  settings     JSON NOT NULL,
  PRIMARY KEY (customer_id)
);

-- Insert JSON
INSERT INTO customer_settings (customer_id, settings)
VALUES (1, '{"theme": "dark", "language": "pt-BR", "notifications": true}');

-- Query a specific field (->> operator)
SELECT JSON_UNQUOTE(JSON_EXTRACT(settings, '$.theme')) AS theme
FROM customer_settings WHERE customer_id = 1;

-- Short syntax with ->>
SELECT settings->>'$.theme' AS theme FROM customer_settings WHERE customer_id = 1;

-- Filter by JSON value
SELECT * FROM customer_settings
WHERE JSON_CONTAINS(settings, '"dark"', '$.theme');

-- Virtual index for searching JSON (Generated Column + Index)
ALTER TABLE customer_settings
  ADD COLUMN theme VARCHAR(50) GENERATED ALWAYS AS (settings->>'$.theme') VIRTUAL,
  ADD INDEX idx_theme (theme);
```

**In FreePascal/Lazarus:**

```pascal
{ Insert JSON }
LQuery.SQL.Text :=
  'INSERT INTO customer_settings (customer_id, settings) ' +
  'VALUES (:customer_id, :settings)';
LQuery.ParamByName('customer_id').AsInteger := ACustomerId;
LQuery.ParamByName('settings').AsString := AJsonString;
LQuery.ExecSQL;

{ Read a JSON field }
LQuery.SQL.Text :=
  'SELECT settings->>''$.theme'' AS theme ' +
  'FROM customer_settings WHERE customer_id = :id';
LQuery.ParamByName('id').AsInteger := ACustomerId;
LQuery.Open;
LTheme := LQuery.FieldByName('theme').AsString;
```

## Full-Text Search (InnoDB)

```sql
-- FULLTEXT index (InnoDB, MyISAM)
ALTER TABLE products ADD FULLTEXT INDEX ft_product_search (name, description);

-- Natural Language search
SELECT *, MATCH(name, description) AGAINST('blue shirt' IN NATURAL LANGUAGE MODE) AS relevance
FROM products
WHERE MATCH(name, description) AGAINST('blue shirt' IN NATURAL LANGUAGE MODE)
ORDER BY relevance DESC;

-- Boolean Mode search (more control)
SELECT * FROM products
WHERE MATCH(name, description) AGAINST('+shirt +blue -kids' IN BOOLEAN MODE);
```

## Stored Procedures and Functions

```sql
-- Procedure (equivalent to Executable in Firebird)
DELIMITER //
CREATE PROCEDURE sp_deactivate_customer(IN p_id INT)
BEGIN
  UPDATE customers SET status = 1, updated_at = NOW() WHERE id = p_id;
  IF ROW_COUNT() = 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Customer not found';
  END IF;
END //
DELIMITER ;

-- Scalar function
DELIMITER //
CREATE FUNCTION fn_customer_full_name(p_id INT) RETURNS VARCHAR(200)
  READS SQL DATA
BEGIN
  DECLARE v_name VARCHAR(200);
  SELECT name INTO v_name FROM customers WHERE id = p_id;
  IF v_name IS NULL THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Customer not found';
  END IF;
  RETURN v_name;
END //
DELIMITER ;
```

**Calling it from FreePascal/Lazarus:**

```pascal
{ Procedure }
LQuery.SQL.Text := 'CALL sp_deactivate_customer(:p_id)';
LQuery.ParamByName('p_id').AsInteger := ACustomerId;
LQuery.ExecSQL;

{ Scalar function }
LQuery.SQL.Text := 'SELECT fn_customer_full_name(:p_id) AS full_name';
LQuery.ParamByName('p_id').AsInteger := ACustomerId;
LQuery.Open;
LFullName := LQuery.FieldByName('full_name').AsString;
```

> **Note:** MySQL Procedures are called with `CALL`, Functions with `SELECT`. Procedures can return result sets via a `SELECT` inside the body.

## ENUM and SET

```sql
-- ENUM: single value from a list
CREATE TABLE orders (
  id        INT AUTO_INCREMENT PRIMARY KEY,
  status    ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled')
              NOT NULL DEFAULT 'pending',
  priority  ENUM('low', 'medium', 'high') NOT NULL DEFAULT 'medium'
);

-- SET: multiple values from a list
CREATE TABLE products (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  name    VARCHAR(100),
  tags    SET('new', 'sale', 'featured', 'limited') NOT NULL DEFAULT ''
);

-- Insert SET
INSERT INTO products (name, tags) VALUES ('Shirt', 'new,featured');
```

**In FreePascal/Lazarus (map to a Pascal enum):**

```pascal
type
  TOrderStatus = (osPending, osProcessing, osShipped, osDelivered, osCancelled);

const
  ORDER_STATUS_NAMES: array[TOrderStatus] of string = (
    'pending', 'processing', 'shipped', 'delivered', 'cancelled'
  );

{ Read from the database }
LOrder.Status := StringToOrderStatus(LQuery.FieldByName('status').AsString);

{ Write to the database }
LQuery.ParamByName('status').AsString := ORDER_STATUS_NAMES[AOrder.Status];
```

## Triggers

```sql
DELIMITER //

-- BEFORE INSERT trigger for validation
CREATE TRIGGER trg_customer_before_insert BEFORE INSERT ON customers
FOR EACH ROW
BEGIN
  SET NEW.created_at = NOW();
  SET NEW.updated_at = NOW();
  IF NEW.name = '' OR NEW.name IS NULL THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Customer name cannot be empty';
  END IF;
END //

-- BEFORE UPDATE trigger to refresh the timestamp
CREATE TRIGGER trg_customer_before_update BEFORE UPDATE ON customers
FOR EACH ROW
BEGIN
  SET NEW.updated_at = NOW();
END //

DELIMITER ;
```

## Transactions and Isolation Levels

### Isolation Levels in MySQL

With SQLdb, set the isolation level with SQL before starting the transaction (`TSQLTransaction.Params` is not used by the MySQL driver):

| Level | SQL | Use |
|-------|---------|-----|
| **Read Uncommitted** | `SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` | Almost never — reads uncommitted data |
| **Read Committed** | `... READ COMMITTED` | ✅ Recommended default |
| **Repeatable Read** | `... REPEATABLE READ` | InnoDB default — snapshot at the start of the tx |
| **Serializable** | `... SERIALIZABLE` | Maximum consistency (implicit locks) |

> **Note:** InnoDB's default isolation is `REPEATABLE READ`, unlike Firebird/PostgreSQL which use `READ COMMITTED`.

```pascal
FConnection.ExecuteDirect('SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED');
```

### Explicit Transaction

```pascal
type
  { FPC 3.2 has no anonymous methods: the work is a method }
  TTransactionWork = procedure of object;

procedure ExecuteInTransaction(ATransaction: TSQLTransaction; AWork: TTransactionWork);
begin
  if not ATransaction.Active then
    ATransaction.StartTransaction;
  try
    AWork();
    ATransaction.Commit;
  except
    ATransaction.Rollback;
    raise;
  end;
end;
```

### SAVEPOINT

```pascal
if FTransaction.Active then
  FTransaction.Commit; { SQLdb may have started it implicitly }
FTransaction.StartTransaction;
try
  FCustomerRepo.Insert(LCustomer);

  FConnection.ExecuteDirect('SAVEPOINT before_order');
  try
    FOrderRepo.Insert(LOrder);
  except
    FConnection.ExecuteDirect('ROLLBACK TO SAVEPOINT before_order');
  end;

  FTransaction.Commit;
except
  FTransaction.Rollback;
  raise;
end;
```

## InnoDB vs MyISAM

| Feature | InnoDB | MyISAM |
|---------|--------|--------|
| Transactions | ✅ Yes | ❌ No |
| Foreign Keys | ✅ Yes | ❌ No |
| Row-level Locking | ✅ Yes | ❌ Table-level |
| Full-Text Search | ✅ Yes (5.6+) | ✅ Yes |
| Crash Recovery | ✅ Yes | ❌ No |

> **Rule:** **Always use InnoDB** (`ENGINE=InnoDB`). Never MyISAM in new projects.

## Schema Creation — Migration Script

```sql
/* migration_001_initial_schema.sql */

/* ===== Tables ===== */
CREATE TABLE IF NOT EXISTS customers (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  cpf        VARCHAR(14) UNIQUE,
  email      VARCHAR(150),
  status     TINYINT NOT NULL DEFAULT 0 COMMENT '0=active, 1=inactive, 2=suspended',
  notes      TEXT,
  metadata   JSON,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_customer_name (name),
  INDEX idx_customer_cpf (cpf)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS products (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(100) NOT NULL,
  price       DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
  stock_qty   INT NOT NULL DEFAULT 0,
  description TEXT,
  status      TINYINT NOT NULL DEFAULT 0,
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FULLTEXT INDEX ft_product (name, description)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS orders (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  customer_id   INT NOT NULL,
  order_date    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  total_amount  DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
  status        ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled')
                  NOT NULL DEFAULT 'pending',
  created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_order_customer (customer_id),
  INDEX idx_order_date (order_date),
  FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS order_items (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  order_id    INT NOT NULL,
  product_id  INT NOT NULL,
  quantity    INT NOT NULL,
  unit_price  DECIMAL(15, 2) NOT NULL,
  total_price DECIMAL(15, 2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

/* ===== Triggers ===== */
DELIMITER //
CREATE TRIGGER trg_customer_validate BEFORE INSERT ON customers
FOR EACH ROW
BEGIN
  IF NEW.name = '' OR NEW.name IS NULL THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Name cannot be empty';
  END IF;
END //
DELIMITER ;

/* ===== Procedures ===== */
DELIMITER //
CREATE PROCEDURE sp_deactivate_customer(IN p_id INT)
BEGIN
  UPDATE customers SET status = 1 WHERE id = p_id;
  IF ROW_COUNT() = 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Customer not found';
  END IF;
END //
DELIMITER ;
```

## Schema Migration in FreePascal/Lazarus

```pascal
/// <summary>
///   Checks whether a table exists in MySQL.
/// </summary>
function TableExists(AConnection: TSQLConnection;
  const ATableName: string): Boolean;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text :=
      'SELECT COUNT(*) FROM information_schema.tables ' +
      'WHERE table_schema = DATABASE() AND table_name = :name';
    LQuery.ParamByName('name').AsString := ATableName;
    LQuery.Open;
    Result := LQuery.Fields[0].AsInteger > 0;
  finally
    LQuery.Free;
  end;
end;

/// <summary>
///   Checks whether a column exists in a table.
/// </summary>
function ColumnExists(AConnection: TSQLConnection;
  const ATableName, AColumnName: string): Boolean;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text :=
      'SELECT COUNT(*) FROM information_schema.columns ' +
      'WHERE table_schema = DATABASE() AND table_name = :table AND column_name = :col';
    LQuery.ParamByName('table').AsString := ATableName;
    LQuery.ParamByName('col').AsString := AColumnName;
    LQuery.Open;
    Result := LQuery.Fields[0].AsInteger > 0;
  finally
    LQuery.Free;
  end;
end;
```

## MySQL Error Handling

SQLdb raises `ESQLDatabaseError` (unit `sqldb`) with the MySQL error number in `ErrorCode` and the SQLSTATE in `SQLState`:

```pascal
const
  { Common MySQL error codes }
  ER_DUP_ENTRY            = 1062; { duplicate key }
  ER_ROW_IS_REFERENCED_2  = 1451; { FK restrict }
  ER_NO_REFERENCED_ROW_2  = 1452; { FK no parent }
  ER_LOCK_WAIT_TIMEOUT    = 1205;
  ER_LOCK_DEADLOCK        = 1213;
  CR_SERVER_GONE_ERROR    = 2006;
  CR_SERVER_LOST          = 2013;

try
  LQuery.ExecSQL;
except
  on E: ESQLDatabaseError do
  begin
    case E.ErrorCode of
      ER_DUP_ENTRY:
        raise EDuplicateException.Create('Duplicate record: ' + E.Message);
      ER_ROW_IS_REFERENCED_2, ER_NO_REFERENCED_ROW_2:
        raise EDependencyException.Create('FK violation: ' + E.Message);
      ER_LOCK_DEADLOCK, ER_LOCK_WAIT_TIMEOUT:
        raise EConflictException.Create('Record locked — deadlock');
      CR_SERVER_GONE_ERROR, CR_SERVER_LOST:
        raise EConnectionLostException.Create('Connection to MySQL lost');
    else
      raise;
    end;
  end;
end;
```

## CTEs and Window Functions (MySQL 8.0+)

```sql
-- CTE (MySQL 8.0+)
WITH active_customers AS (
  SELECT id, name, email FROM customers WHERE status = 0
)
SELECT ac.name, COUNT(o.id) AS total_orders
FROM active_customers ac
LEFT JOIN orders o ON o.customer_id = ac.id
GROUP BY ac.id, ac.name;

-- Recursive CTE (hierarchy)
WITH RECURSIVE category_tree AS (
  SELECT id, name, parent_id, 0 AS level
  FROM categories WHERE parent_id IS NULL
  UNION ALL
  SELECT c.id, c.name, c.parent_id, ct.level + 1
  FROM categories c JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT * FROM category_tree ORDER BY level, name;

-- Window Functions (MySQL 8.0+)
SELECT name, total_spent,
  RANK() OVER (ORDER BY total_spent DESC) AS ranking,
  ROW_NUMBER() OVER (ORDER BY total_spent DESC) AS row_num
FROM (
  SELECT c.name, SUM(o.total_amount) AS total_spent
  FROM customers c JOIN orders o ON o.customer_id = c.id
  GROUP BY c.id, c.name
) ranked;
```

## UUID as Primary Key

```sql
-- Generate a UUID in MySQL
CREATE TABLE sessions (
  id        CHAR(36) NOT NULL DEFAULT (UUID()) PRIMARY KEY,
  user_id   INT NOT NULL,
  token     VARCHAR(255),
  INDEX idx_session_user (user_id)
) ENGINE=InnoDB;

-- MySQL 8.0+: UUID() as DEFAULT
-- MySQL < 8.0: generate it in FreePascal/Lazarus and send it as a parameter
```

**In FreePascal/Lazarus:**

```pascal
uses
  SysUtils;

{ Generate a UUID in FreePascal/Lazarus for MySQL < 8.0 }
var
  LGuid: TGUID;
begin
  CreateGUID(LGuid);
  // GUIDToString returns the GUID in braces: remove them for CHAR(36)
  LQuery.ParamByName('id').AsString := Copy(GUIDToString(LGuid), 2, 36);
end;
```

## Partitioning

```sql
-- RANGE partitioning
CREATE TABLE orders (
  id          INT AUTO_INCREMENT,
  customer_id INT NOT NULL,
  order_date  DATE NOT NULL,
  total       DECIMAL(15,2),
  PRIMARY KEY (id, order_date)
) ENGINE=InnoDB
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);
```

## Key Differences: MySQL vs Firebird vs PostgreSQL

| Feature | MySQL | Firebird | PostgreSQL |
|---------|-------|----------|------------|
| Auto-increment | `AUTO_INCREMENT` | Generator + BI Trigger | `SERIAL` / `IDENTITY` |
| Get the generated ID | `LAST_INSERT_ID()` | `RETURNING id` | `RETURNING id` |
| UPSERT | `ON DUPLICATE KEY UPDATE` | Not native (partial in FB5) | `ON CONFLICT` |
| JSON | `JSON` (5.7+) | Not native | `JSONB` (indexable) |
| Full-Text Search | `FULLTEXT` index | Not native | `tsvector` |
| ENUM | Native `ENUM(...)` | Domain + CHECK | `CREATE TYPE` |
| Embedded | No | Yes (fbclient.dll) | No |
| Engine Choice | InnoDB, MyISAM, etc. | Single engine | Single engine |
| Recommended charset | `utf8mb4` | `UTF8` | `UTF8` |
| SQLdb connection | `TMySQL80Connection` | `TIBConnection` | `TPQConnection` |
| Client Library | `libmysql.dll` | `fbclient.dll` | `libpq.dll` |
| Default Isolation | Repeatable Read | Read Committed | Read Committed |
| Stored Procs | `CALL sp()` | `EXECUTE PROCEDURE` | `CALL sp()` (PG 11+) |
| Windows Functions | 8.0+ | 3.0+ (basic) | Extensive |
| CTEs | 8.0+ | 3.0+ | All versions |

## MySQL Anti-Patterns to Avoid

```pascal
// ❌ Concatenating SQL
LQuery.SQL.Text := 'SELECT * FROM customers WHERE name = ''' + AName + '''';

// ✅ Parameterized queries
LQuery.SQL.Text := 'SELECT * FROM customers WHERE name = :name';
LQuery.ParamByName('name').AsString := AName;

// ❌ Using utf8 (3 bytes, no emoji support)
Result.CharSet := 'utf8';

// ✅ Using utf8mb4 (4 bytes, full support)
Result.CharSet := 'utf8mb4';

// ❌ Trying to use RETURNING (it does not exist in MySQL!)
LQuery.SQL.Text := 'INSERT INTO ... RETURNING id';

// ✅ Use LAST_INSERT_ID()
LQuery.ExecSQL;
LQuery.SQL.Text := 'SELECT LAST_INSERT_ID()';
LQuery.Open;

// ❌ Using MyISAM for new tables
CREATE TABLE t (...) ENGINE=MyISAM;

// ✅ Always use InnoDB
CREATE TABLE t (...) ENGINE=InnoDB;

// ❌ SELECT * without LIMIT
LQuery.SQL.Text := 'SELECT * FROM orders';

// ✅ LIMIT for pagination
LQuery.SQL.Text := 'SELECT id, customer_id, total FROM orders LIMIT :limit OFFSET :offset';

// ❌ Ignoring indexes on WHERE/JOIN columns
// ✅ Create indexes for columns used in filters
```

## MySQL Checklist

- [ ] `TMySQL80Connection` (or the version matching the client library) with a `TSQLTransaction`?
- [ ] `CharSet := 'utf8mb4'` (NOT `utf8`)?
- [ ] `libmysql.dll` (32/64-bit) in the PATH or loaded via `TSQLDBLibraryLoader`?
- [ ] Tables created with `ENGINE=InnoDB`?
- [ ] `AUTO_INCREMENT` on PKs with `LAST_INSERT_ID()` in FreePascal/Lazarus?
- [ ] Parameterized queries (no concatenation)?
- [ ] Explicit transactions for compound operations?
- [ ] Errors handled via `ESQLDatabaseError.ErrorCode`?
- [ ] Indexes created for columns in WHERE and JOIN?
- [ ] Foreign Keys with appropriate `ON DELETE`/`ON UPDATE`?
- [ ] `COLLATE utf8mb4_unicode_ci` on tables for correct comparison?
- [ ] `information_schema` to check metadata?
