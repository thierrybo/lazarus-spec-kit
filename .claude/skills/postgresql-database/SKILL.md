---
name: "PostgreSQL Database"
description: "Development patterns for PostgreSQL via SQLdb (or ZeosLib) — connection, PL/pgSQL, sequences, JSONB, UPSERT, full-text search, migrations"
---

# PostgreSQL Database — Skill

Use this skill when working with a PostgreSQL database in FreePascal/Lazarus projects via SQLdb (`TPQConnection`, unit `pqconnection`). ZeosLib (`TZConnection`, protocol `postgresql`) is an alternative with a similar approach.

## When to Use

- When configuring a SQLdb/Zeos connection to PostgreSQL
- When creating tables, sequences, functions, triggers and views
- When implementing Repositories with SQLdb/Zeos + PostgreSQL
- When working with advanced types (JSONB, Arrays, UUID, ENUM)
- When implementing UPSERT, CTEs, Full-Text Search or Window Functions
- When planning schema migrations (versioned scripts)

## PostgreSQL Versions

| Version | Relevant New Features |
|--------|----------------------|
| **12** | Generated Columns, CTE inlining, Partitioning improvements |
| **13** | Incremental sorting, Parallel vacuum, B-tree deduplication |
| **14** | Multirange types, `SEARCH`/`CYCLE` in recursive CTEs |
| **15** | `MERGE` statement, JSON logging, `UNIQUE NULL NOT DISTINCT` |
| **16** | Logical replication from standby, `ANY_VALUE()`, ICU collations by default |
| **17** | `RETURNING OLD/NEW` in `MERGE`, `JSON_TABLE`, Identity columns improvements |

> **Recommendation:** Use PostgreSQL 14+ for new projects. Take advantage of `MERGE`, JSONB and partitioning.

## SQLdb Connection to PostgreSQL

### Minimal Configuration

```pascal
unit MyApp.Infra.Database.PostgreSQL.Connection;

{$mode objfpc}{$H+}

interface

uses
  sqldb,
  pqconnection;   // TPQConnection (libpq)

type
  /// <summary>
  ///   PostgreSQL connection factory via SQLdb.
  /// </summary>
  TPostgreSQLConnectionFactory = class
  public
    /// <summary>
    ///   Creates and configures a PostgreSQL connection.
    /// </summary>
    /// <param name="AServer">Server address</param>
    /// <param name="ADatabase">Database name</param>
    /// <param name="AUserName">User (default: postgres)</param>
    /// <param name="APassword">Database password</param>
    /// <param name="APort">Port (default: 5432)</param>
    /// <returns>Configured and open SQLdb connection (owns its transaction)</returns>
    class function CreateConnection(
      const AServer: string;
      const ADatabase: string;
      const AUserName: string = 'postgres';
      const APassword: string = '';
      APort: Integer = 5432
    ): TPQConnection;

    /// <summary>
    ///   Creates a connection from libpq keywords
    ///   (e.g. 'host=localhost port=5432 dbname=mydb user=app password=secret').
    /// </summary>
    class function CreateFromConnInfo(
      const AConnInfo: string
    ): TPQConnection;
  end;

implementation

uses
  SysUtils;

class function TPostgreSQLConnectionFactory.CreateConnection(
  const AServer, ADatabase, AUserName, APassword: string;
  APort: Integer): TPQConnection;
begin
  if Trim(ADatabase) = '' then
    raise EArgumentException.Create('ADatabase cannot be empty');

  Result := TPQConnection.Create(nil);
  try
    Result.HostName := AServer;
    Result.DatabaseName := ADatabase;
    Result.UserName := AUserName;
    Result.Password := APassword;
    { Params are added to the libpq connection string (lowercase keywords) }
    Result.Params.Add('port=' + IntToStr(APort));

    { Recommended settings }
    Result.CharSet := 'UTF8';

    { Default schema — 'public' by default, change it if needed }
    // Result.Params.Add('options=''-c search_path=app,public''');

    { Every SQLdb connection needs a transaction }
    Result.Transaction := TSQLTransaction.Create(Result); // freed with the connection

    Result.Open;
  except
    Result.Free;
    raise;
  end;
end;

class function TPostgreSQLConnectionFactory.CreateFromConnInfo(
  const AConnInfo: string): TPQConnection;
begin
  Result := TPQConnection.Create(nil);
  try
    Result.Params.Text := AConnInfo;
    Result.CharSet := 'UTF8';
    Result.Transaction := TSQLTransaction.Create(Result);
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
  pqconnection;

var
  LLoader: TSQLDBLibraryLoader;
begin
  LLoader := TSQLDBLibraryLoader.Create(nil);
  { Create it before the first connection opens — usually in the DataModule }
  LLoader.ConnectionType := 'PostgreSQL';
  { Point to a custom libpq.dll (32/64-bit) }
  LLoader.LibraryName := 'C:\PostgreSQL\bin\libpq.dll';
  { Windows: the DLLs libpq depends on (libssl, libcrypto, libintl…) must be in the PATH }
  LLoader.Enabled := True;
end;
```

### Connection Pooling

SQLdb has no built-in connection pool. Note that `TPQConnection` opens one libpq connection **per active transaction**. Use one connection (with its transaction) per thread or per session — never share it between threads without a lock — or put a pooler such as PgBouncer in front of the server.

### SSL/TLS

```pascal
{ Secure connection with SSL (libpq keywords) }
Result.Params.Add('sslmode=require');
{ For a client certificate: }
// Result.Params.Add('sslmode=verify-full');
// Result.Params.Add('sslcert=client-cert.pem');
// Result.Params.Add('sslkey=client-key.pem');
// Result.Params.Add('sslrootcert=ca.pem');
```

## Data Types — PostgreSQL ↔ FreePascal/Lazarus Mapping

| PostgreSQL | FreePascal/Lazarus (SQLdb) | Note |
|------------|------------------|------------|
| `INTEGER` / `INT4` | `ftInteger` / `AsInteger` | 32-bit |
| `BIGINT` / `INT8` | `ftLargeint` / `AsLargeInt` | 64-bit |
| `SMALLINT` / `INT2` | `ftSmallint` / `AsSmallInt` | 16-bit |
| `SERIAL` | `ftAutoInc` / `AsInteger` | Auto-increment 32-bit |
| `BIGSERIAL` | `ftAutoInc` / `AsLargeInt` | Auto-increment 64-bit |
| `VARCHAR(N)` | `ftString` / `AsString` | Bounded text |
| `TEXT` | `ftMemo` / `AsString` | Unbounded text |
| `NUMERIC(P,S)` | `ftBCD` / `AsCurrency` | Monetary values |
| `DOUBLE PRECISION` | `ftFloat` / `AsFloat` | Floating point |
| `REAL` / `FLOAT4` | `ftSingle` / `AsSingle` | 32-bit float |
| `DATE` | `ftDate` / `AsDateTime` | Date only |
| `TIME` | `ftTime` / `AsDateTime` | Time only |
| `TIMESTAMP` | `ftDateTime` / `AsDateTime` | Date + Time (no timezone) |
| `TIMESTAMPTZ` | `ftDateTime` / `AsDateTime` | Date + Time (with timezone) |
| `BOOLEAN` | `ftBoolean` / `AsBoolean` | Native `TRUE`/`FALSE` |
| `UUID` | `ftGuid` / `AsString` | Use `gen_random_uuid()` (PG 13+) |
| `JSON` | `ftMemo` / `AsString` | Text JSON (validated) |
| `JSONB` | `ftMemo` / `AsString` | Binary JSON (indexable) |
| `BYTEA` | `ftBlob` / `AsBytes` | Binary data |
| `ARRAY` | `ftMemo` / `AsString` | PostgreSQL array as text |
| `INET` / `CIDR` | `ftString` / `AsString` | Network addresses |

## Sequences and Auto-Increment

### SERIAL / BIGSERIAL (Legacy)

```sql
-- Automatically creates an auto-increment column + sequence
CREATE TABLE customers (
  id    SERIAL PRIMARY KEY,
  name  VARCHAR(100) NOT NULL
);
-- Equivalent to creating a SEQUENCE + DEFAULT nextval('customers_id_seq')
```

### IDENTITY Columns (Modern — SQL Standard)

```sql
-- Prefer over SERIAL in new projects (PG 10+)
CREATE TABLE customers (
  id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name  VARCHAR(100) NOT NULL
);

-- GENERATED BY DEFAULT: allows manual ID override
CREATE TABLE products (
  id    INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  name  VARCHAR(100) NOT NULL
);
```

### Manual Sequences

```sql
CREATE SEQUENCE seq_order_number START WITH 1000 INCREMENT BY 1;

-- Use it in the INSERT
INSERT INTO orders (order_number) VALUES (nextval('seq_order_number'));
```

### RETURNING in FreePascal/Lazarus

```pascal
/// <summary>
///   Inserts a customer and gets the id and created_at generated by the database.
///   RETURNING works with Open (same as Firebird).
/// </summary>
procedure TPostgreSQLCustomerRepository.Insert(ACustomer: TCustomer);
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection;
    LQuery.SQL.Text :=
      'INSERT INTO customers (name, cpf, email, status) ' +
      'VALUES (:name, :cpf, :email, :status) ' +
      'RETURNING id, created_at';
    LQuery.ParamByName('name').AsString := ACustomer.Name;
    LQuery.ParamByName('cpf').AsString := ACustomer.Cpf;
    LQuery.ParamByName('email').AsString := ACustomer.Email;
    LQuery.ParamByName('status').AsSmallInt := Ord(ACustomer.Status);

    { RETURNING: use Open to receive the result }
    LQuery.Open;
    ACustomer.Id := LQuery.FieldByName('id').AsInteger;
    ACustomer.CreatedAt := LQuery.FieldByName('created_at').AsDateTime;
  finally
    LQuery.Free;
  end;
end;
```

## UPSERT — INSERT ... ON CONFLICT

```sql
-- Insert, or update if it already exists (via the unique constraint)
INSERT INTO customers (cpf, name, email, status)
VALUES (:cpf, :name, :email, :status)
ON CONFLICT (cpf) DO UPDATE SET
  name = EXCLUDED.name,
  email = EXCLUDED.email,
  status = EXCLUDED.status;

-- Ignore if it already exists (no update)
INSERT INTO customer_tags (customer_id, tag)
VALUES (:customer_id, :tag)
ON CONFLICT DO NOTHING;
```

**In FreePascal/Lazarus:**

```pascal
procedure TPostgreSQLCustomerRepository.Upsert(ACustomer: TCustomer);
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection;
    LQuery.SQL.Text :=
      'INSERT INTO customers (cpf, name, email, status) ' +
      'VALUES (:cpf, :name, :email, :status) ' +
      'ON CONFLICT (cpf) DO UPDATE SET ' +
      '  name = EXCLUDED.name, ' +
      '  email = EXCLUDED.email, ' +
      '  status = EXCLUDED.status ' +
      'RETURNING id';
    LQuery.ParamByName('cpf').AsString := ACustomer.Cpf;
    LQuery.ParamByName('name').AsString := ACustomer.Name;
    LQuery.ParamByName('email').AsString := ACustomer.Email;
    LQuery.ParamByName('status').AsSmallInt := Ord(ACustomer.Status);
    LQuery.Open;
    ACustomer.Id := LQuery.FieldByName('id').AsInteger;
  finally
    LQuery.Free;
  end;
end;
```

## JSONB — Semi-Structured Data

### Storage and Querying

```sql
-- Table with a JSONB column
CREATE TABLE customer_settings (
  customer_id  INTEGER REFERENCES customers(id),
  settings     JSONB NOT NULL DEFAULT '{}',
  PRIMARY KEY (customer_id)
);

-- Insert JSON
INSERT INTO customer_settings (customer_id, settings)
VALUES (1, '{"theme": "dark", "language": "pt-BR", "notifications": true}');

-- Query a specific field
SELECT settings->>'theme' AS theme FROM customer_settings WHERE customer_id = 1;

-- Filter by JSON value
SELECT * FROM customer_settings WHERE settings @> '{"theme": "dark"}';

-- GIN index for fast JSONB searches
CREATE INDEX idx_settings_gin ON customer_settings USING GIN (settings);
```

**In FreePascal/Lazarus:**

```pascal
{ Insert JSONB }
LQuery.SQL.Text :=
  'INSERT INTO customer_settings (customer_id, settings) ' +
  'VALUES (:customer_id, :settings::jsonb)';
LQuery.ParamByName('customer_id').AsInteger := ACustomerId;
LQuery.ParamByName('settings').AsString := AJsonString;
LQuery.ExecSQL;

{ Read a JSONB field }
LQuery.SQL.Text :=
  'SELECT settings->>''theme'' AS theme ' +
  'FROM customer_settings WHERE customer_id = :id';
LQuery.ParamByName('id').AsInteger := ACustomerId;
LQuery.Open;
LTheme := LQuery.FieldByName('theme').AsString;
```

## Full-Text Search (FTS)

```sql
-- tsvector column for text search
ALTER TABLE products ADD COLUMN search_vector TSVECTOR;

-- Trigger to update it automatically
CREATE OR REPLACE FUNCTION update_search_vector() RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_product_search BEFORE INSERT OR UPDATE
  ON products FOR EACH ROW EXECUTE FUNCTION update_search_vector();

-- GIN index for FTS
CREATE INDEX idx_product_search ON products USING GIN (search_vector);

-- Search
SELECT * FROM products
WHERE search_vector @@ plainto_tsquery('english', 'blue shirt')
ORDER BY ts_rank(search_vector, plainto_tsquery('english', 'blue shirt')) DESC;
```

**In FreePascal/Lazarus:**

```pascal
{ TProductList = specialize TFPGObjectList<TProduct>; (unit fgl) }
function TProductRepository.Search(const ASearchTerm: string): TProductList;
var
  LQuery: TSQLQuery;
begin
  Result := TProductList.Create(True);
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection;
    LQuery.SQL.Text :=
      'SELECT id, name, price, description ' +
      'FROM products ' +
      'WHERE search_vector @@ plainto_tsquery(''english'', :term) ' +
      'ORDER BY ts_rank(search_vector, plainto_tsquery(''english'', :term)) DESC ' +
      'LIMIT :limit';
    LQuery.ParamByName('term').AsString := ASearchTerm;
    LQuery.ParamByName('limit').AsInteger := 50;
    LQuery.Open;

    while not LQuery.Eof do
    begin
      Result.Add(MapToProduct(LQuery));
      LQuery.Next;
    end;
  finally
    LQuery.Free;
  end;
end;
```

## CTEs (Common Table Expressions)

```sql
-- CTE for complex, readable queries
WITH active_customers AS (
  SELECT id, name, email
  FROM customers
  WHERE status = 0
),
customer_orders AS (
  SELECT customer_id, COUNT(*) AS total_orders, SUM(total_amount) AS total_spent
  FROM orders
  GROUP BY customer_id
)
SELECT ac.name, ac.email, co.total_orders, co.total_spent
FROM active_customers ac
LEFT JOIN customer_orders co ON co.customer_id = ac.id
ORDER BY co.total_spent DESC NULLS LAST;
```

### Recursive CTE

```sql
-- Category hierarchy
WITH RECURSIVE category_tree AS (
  SELECT id, name, parent_id, 0 AS level
  FROM categories
  WHERE parent_id IS NULL

  UNION ALL

  SELECT c.id, c.name, c.parent_id, ct.level + 1
  FROM categories c
  JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT * FROM category_tree ORDER BY level, name;
```

## Window Functions

```sql
-- Ranking customers by amount spent
SELECT
  c.name,
  SUM(o.total_amount) AS total_spent,
  RANK() OVER (ORDER BY SUM(o.total_amount) DESC) AS ranking,
  ROW_NUMBER() OVER (ORDER BY SUM(o.total_amount) DESC) AS row_num,
  SUM(o.total_amount) / SUM(SUM(o.total_amount)) OVER () * 100 AS percent_total
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name;

-- Moving average of sales per day
SELECT
  order_date::DATE AS day,
  SUM(total_amount) AS daily_total,
  AVG(SUM(total_amount)) OVER (ORDER BY order_date::DATE ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS moving_avg_7d
FROM orders
GROUP BY order_date::DATE
ORDER BY day;
```

## Functions (PL/pgSQL)

```sql
-- Function that returns a value (equivalent to a function in FreePascal/Lazarus)
CREATE OR REPLACE FUNCTION fn_customer_full_name(p_id INTEGER)
RETURNS VARCHAR AS $$
DECLARE
  v_name VARCHAR;
BEGIN
  SELECT name INTO v_name FROM customers WHERE id = p_id;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'Customer % not found', p_id;
  END IF;
  RETURN v_name;
END;
$$ LANGUAGE plpgsql;

-- Function that returns a table (equivalent to a Selectable Procedure in Firebird)
CREATE OR REPLACE FUNCTION fn_customers_by_status(p_status SMALLINT)
RETURNS TABLE (
  o_id     INTEGER,
  o_name   VARCHAR,
  o_email  VARCHAR,
  o_status SMALLINT
) AS $$
BEGIN
  RETURN QUERY
    SELECT id, name, email, status
    FROM customers
    WHERE status = p_status
    ORDER BY name;
END;
$$ LANGUAGE plpgsql;

-- Procedure (PG 11+ — no return value, action only)
CREATE OR REPLACE PROCEDURE sp_deactivate_customer(p_id INTEGER)
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE customers SET status = 1, updated_at = NOW() WHERE id = p_id;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'Customer % not found', p_id;
  END IF;
END;
$$;
```

**Calling it from FreePascal/Lazarus:**

```pascal
{ Scalar function }
LQuery.SQL.Text := 'SELECT fn_customer_full_name(:id)';
LQuery.ParamByName('id').AsInteger := ACustomerId;
LQuery.Open;
LFullName := LQuery.Fields[0].AsString;

{ Function that returns a table (like a SELECT) }
LQuery.SQL.Text := 'SELECT * FROM fn_customers_by_status(:status)';
LQuery.ParamByName('status').AsSmallInt := Ord(csActive);
LQuery.Open;

{ Procedure (PG 11+) }
LQuery.SQL.Text := 'CALL sp_deactivate_customer(:id)';
LQuery.ParamByName('id').AsInteger := ACustomerId;
LQuery.ExecSQL;
```

## ENUM Types

```sql
-- Native PostgreSQL enum type
CREATE TYPE order_status AS ENUM ('pending', 'processing', 'shipped', 'delivered', 'cancelled');

CREATE TABLE orders (
  id          SERIAL PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id),
  status      order_status NOT NULL DEFAULT 'pending',
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Insert
INSERT INTO orders (customer_id, status) VALUES (1, 'processing');
```

**In FreePascal/Lazarus (map to a Pascal enum):**

```pascal
type
  TOrderStatus = (osPending, osProcessing, osShipped, osDelivered, osCancelled);

const
  ORDER_STATUS_NAMES: array[TOrderStatus] of string = (
    'pending', 'processing', 'shipped', 'delivered', 'cancelled'
  );

function StringToOrderStatus(const AValue: string): TOrderStatus;
var
  LStatus: TOrderStatus;
begin
  for LStatus := Low(TOrderStatus) to High(TOrderStatus) do
    if SameText(ORDER_STATUS_NAMES[LStatus], AValue) then
      Exit(LStatus);
  raise EArgumentException.CreateFmt('Invalid status: "%s"', [AValue]);
end;

{ Read from the database }
LOrder.Status := StringToOrderStatus(LQuery.FieldByName('status').AsString);

{ Write to the database }
LQuery.ParamByName('status').AsString := ORDER_STATUS_NAMES[AOrder.Status];
```

## UUID as Primary Key

```sql
-- Use the native gen_random_uuid() (PG 13+)
CREATE TABLE sessions (
  id         UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id    INTEGER NOT NULL,
  token      VARCHAR(255),
  expires_at TIMESTAMPTZ
);

-- For PG < 13: CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
-- Then: DEFAULT uuid_generate_v4()
```

**In FreePascal/Lazarus:**

```pascal
LQuery.SQL.Text :=
  'INSERT INTO sessions (user_id, token, expires_at) ' +
  'VALUES (:user_id, :token, :expires_at) RETURNING id';
LQuery.ParamByName('user_id').AsInteger := AUserId;
LQuery.ParamByName('token').AsString := AToken;
LQuery.ParamByName('expires_at').AsDateTime := AExpiresAt;
LQuery.Open;
LSessionId := LQuery.FieldByName('id').AsString; { UUID as a string }
```

## Transactions and Isolation Levels

### Isolation Levels in PostgreSQL

With SQLdb, run `SET TRANSACTION ISOLATION LEVEL ...` as the **first statement** of the transaction:

| Level | SQL | Use |
|-------|---------|-----|
| **Read Committed** | `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` | ✅ Default — sees committed data |
| **Repeatable Read** | `... REPEATABLE READ` | Reports — snapshot at the start of the transaction |
| **Serializable** | `... SERIALIZABLE` | Maximum consistency (may raise serialization failures) |

```pascal
{ SQLdb starts transactions implicitly on the first query: end the current one first }
if FTransaction.Active then
  FTransaction.Commit;
FTransaction.StartTransaction;
FConnection.ExecuteDirect('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ', FTransaction);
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

### SAVEPOINT (Partial Transaction)

```pascal
{ PostgreSQL supports SAVEPOINT for partial rollback }
if FTransaction.Active then
  FTransaction.Commit; { SQLdb may have started it implicitly }
FTransaction.StartTransaction;
try
  FCustomerRepo.Insert(LCustomer);

  FConnection.ExecuteDirect('SAVEPOINT before_order', FTransaction);
  try
    FOrderRepo.Insert(LOrder);
  except
    FConnection.ExecuteDirect('ROLLBACK TO SAVEPOINT before_order', FTransaction);
    { The customer was saved, the order was not }
  end;

  FTransaction.Commit;
except
  FTransaction.Rollback;
  raise;
end;
```

## LISTEN / NOTIFY (Database Events)

```sql
-- In PostgreSQL: asynchronous notifications
-- In a trigger:
CREATE OR REPLACE FUNCTION notify_new_order() RETURNS TRIGGER AS $$
BEGIN
  PERFORM pg_notify('new_order', json_build_object('id', NEW.id, 'customer_id', NEW.customer_id)::TEXT);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_order_notify AFTER INSERT ON orders
  FOR EACH ROW EXECUTE FUNCTION notify_new_order();
```

```pascal
{ In FreePascal/Lazarus: listen to events with TPQEventMonitor (unit pqeventmonitor).
  It does not run a thread: call Poll regularly, e.g. from a TTimer. }
uses
  pqeventmonitor;

procedure TMyService.StartListening;
begin
  FEventMonitor := TPQEventMonitor.Create(nil);  { freed in Destroy }
  FEventMonitor.Connection := FConnection;       { a TPQConnection }
  FEventMonitor.Events.Add('new_order');
  FEventMonitor.OnEventAlertPayload := @HandleNewOrderEvent;
  FEventMonitor.Registered := True;              { sends LISTEN new_order }
end;

procedure TMyService.tmrPollTimer(Sender: TObject);
begin
  FEventMonitor.Poll;                            { fires OnEventAlertPayload }
end;

procedure TMyService.HandleNewOrderEvent(Sender: TObject; EventName, Payload: string;
  EventCount: Longint; var CancelAlerts: Boolean);
begin
  { Payload contains the JSON sent by pg_notify }
  if EventName = 'new_order' then
    ProcessNewOrderNotification(Payload);
end;
```

## Schemas

```sql
-- Schemas to organize database objects
CREATE SCHEMA IF NOT EXISTS app;
CREATE SCHEMA IF NOT EXISTS audit;

-- Tables in different schemas
CREATE TABLE app.customers (...);
CREATE TABLE audit.log (...);

-- Search path: defines the schemas visible by default
SET search_path TO app, public;
```

**In FreePascal/Lazarus:**

```pascal
{ Set the default schema in the connection string (before Open).
  TPQConnection opens one libpq connection per transaction, so a
  session-level SET would not apply to the other transactions. }
FConnection.Params.Add('options=''-c search_path=app,public''');

{ Or for the current transaction only }
FConnection.ExecuteDirect('SET LOCAL search_path TO app, public', FTransaction);
```

## Partitioning (PG 10+)

```sql
-- Partitioning by date range
CREATE TABLE orders (
  id          SERIAL,
  customer_id INTEGER NOT NULL,
  order_date  DATE NOT NULL,
  total       NUMERIC(15,2),
  status      SMALLINT DEFAULT 0
) PARTITION BY RANGE (order_date);

-- Yearly partitions
CREATE TABLE orders_2024 PARTITION OF orders
  FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
CREATE TABLE orders_2025 PARTITION OF orders
  FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_2026 PARTITION OF orders
  FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

-- Index on the partitioned table (created on all partitions)
CREATE INDEX idx_orders_customer ON orders (customer_id);
```

## Schema Creation — Migration Script

```sql
/* migration_001_initial_schema.sql */

/* ===== Extensions ===== */
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

/* ===== ENUM Types ===== */
CREATE TYPE customer_status AS ENUM ('active', 'inactive', 'suspended');
CREATE TYPE order_status AS ENUM ('pending', 'processing', 'shipped', 'delivered', 'cancelled');

/* ===== Tables ===== */
CREATE TABLE IF NOT EXISTS customers (
  id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  cpf        VARCHAR(14) UNIQUE,
  email      VARCHAR(150),
  status     customer_status NOT NULL DEFAULT 'active',
  notes      TEXT,
  metadata   JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS products (
  id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name        VARCHAR(100) NOT NULL,
  price       NUMERIC(15, 2) NOT NULL DEFAULT 0,
  stock_qty   INTEGER NOT NULL DEFAULT 0 CHECK (stock_qty >= 0),
  description TEXT,
  tags        TEXT[] DEFAULT '{}',
  status      customer_status NOT NULL DEFAULT 'active',
  search_vector TSVECTOR,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS orders (
  id            INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id   INTEGER NOT NULL REFERENCES customers(id) ON DELETE RESTRICT,
  order_date    TIMESTAMPTZ DEFAULT NOW() NOT NULL,
  total_amount  NUMERIC(15, 2) NOT NULL DEFAULT 0,
  status        order_status NOT NULL DEFAULT 'pending',
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS order_items (
  id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id    INTEGER NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id  INTEGER NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity    INTEGER NOT NULL CHECK (quantity > 0),
  unit_price  NUMERIC(15, 2) NOT NULL,
  total_price NUMERIC(15, 2) GENERATED ALWAYS AS (quantity * unit_price) STORED
);

/* ===== Indices ===== */
CREATE INDEX idx_customer_name     ON customers (name);
CREATE INDEX idx_customer_cpf      ON customers (cpf);
CREATE INDEX idx_order_date        ON orders (order_date);
CREATE INDEX idx_order_customer    ON orders (customer_id);
CREATE INDEX idx_item_order        ON order_items (order_id);
CREATE INDEX idx_product_search    ON products USING GIN (search_vector);

/* ===== Functions ===== */
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_customer_updated BEFORE UPDATE ON customers
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

## Schema Migration in FreePascal/Lazarus

```pascal
/// <summary>
///   Checks whether a table exists in PostgreSQL.
/// </summary>
function TableExists(AConnection: TSQLConnection; const ATableName: string;
  const ASchema: string = 'public'): Boolean;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text :=
      'SELECT COUNT(*) FROM information_schema.tables ' +
      'WHERE table_schema = :schema AND table_name = :name';
    LQuery.ParamByName('schema').AsString := ASchema;
    LQuery.ParamByName('name').AsString := LowerCase(ATableName);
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
  const ATableName, AColumnName: string;
  const ASchema: string = 'public'): Boolean;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text :=
      'SELECT COUNT(*) FROM information_schema.columns ' +
      'WHERE table_schema = :schema AND table_name = :table AND column_name = :col';
    LQuery.ParamByName('schema').AsString := ASchema;
    LQuery.ParamByName('table').AsString := LowerCase(ATableName);
    LQuery.ParamByName('col').AsString := LowerCase(AColumnName);
    LQuery.Open;
    Result := LQuery.Fields[0].AsInteger > 0;
  finally
    LQuery.Free;
  end;
end;
```

## PostgreSQL Error Handling

With SQLdb, PostgreSQL errors are raised as `EPQDatabaseError` (unit `pqconnection`), whose `SQLSTATE` field holds the PostgreSQL error code:

```pascal
const
  { PostgreSQL SQLSTATE codes }
  PG_UNIQUE_VIOLATION      = '23505';
  PG_FOREIGN_KEY_VIOLATION = '23503';
  PG_NOT_NULL_VIOLATION    = '23502';
  PG_SERIALIZATION_FAILURE = '40001';
  PG_DEADLOCK_DETECTED     = '40P01';

try
  LQuery.ExecSQL;
except
  on E: EPQDatabaseError do
  begin
    if E.SQLSTATE = PG_UNIQUE_VIOLATION then
      raise EDuplicateException.Create('Duplicate record: ' + E.MESSAGE_DETAIL)
    else if E.SQLSTATE = PG_FOREIGN_KEY_VIOLATION then
      raise EDependencyException.Create('FK violation: ' + E.MESSAGE_DETAIL)
    else if (E.SQLSTATE = PG_DEADLOCK_DETECTED) or
            (E.SQLSTATE = PG_SERIALIZATION_FAILURE) then
      raise EConflictException.Create('Conflict with another transaction — retry')
    else if Copy(E.SQLSTATE, 1, 2) = '08' then { connection exception class }
      raise EConnectionLostException.Create('Connection to PostgreSQL lost')
    else
      raise;
  end;
end;
```

## Useful Extensions

```sql
-- pgcrypto: cryptography
CREATE EXTENSION IF NOT EXISTS pgcrypto;
SELECT crypt('password123', gen_salt('bf'));  -- bcrypt hash

-- pg_trgm: similarity search (optimized LIKE)
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_customer_name_trgm ON customers USING GIN (name gin_trgm_ops);
SELECT * FROM customers WHERE name % 'John';  -- fuzzy search

-- uuid-ossp: UUID generation (PG < 13, if gen_random_uuid is not available)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

## PostgreSQL Anti-Patterns to Avoid

```pascal
// ❌ Concatenating SQL — SQL Injection
LQuery.SQL.Text := 'SELECT * FROM customers WHERE name = ''' + AName + '''';

// ✅ Parameterized queries
LQuery.SQL.Text := 'SELECT * FROM customers WHERE name = :name';
LQuery.ParamByName('name').AsString := AName;

// ❌ ExecSQL with RETURNING — loses the result
LQuery.SQL.Text := 'INSERT INTO ... RETURNING id';
LQuery.ExecSQL;

// ✅ Open with RETURNING
LQuery.SQL.Text := 'INSERT INTO ... RETURNING id';
LQuery.Open;

// ❌ SELECT * on large tables
LQuery.SQL.Text := 'SELECT * FROM orders';

// ✅ Select only the needed columns + LIMIT
LQuery.SQL.Text := 'SELECT id, customer_id, total FROM orders LIMIT :limit';

// ❌ N+1 queries (loop with a query inside)
for I := 0 to LCustomers.Count - 1 do
begin
  LQuery.SQL.Text := 'SELECT COUNT(*) FROM orders WHERE customer_id = :id';
  // ...
end;

// ✅ JOIN or subquery
LQuery.SQL.Text :=
  'SELECT c.*, (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS order_count ' +
  'FROM customers c';

// ❌ Using SERIAL when IDENTITY is better
CREATE TABLE t (id SERIAL PRIMARY KEY);

// ✅ Use IDENTITY (SQL Standard)
CREATE TABLE t (id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY);

// ❌ Ignoring indexes on filtered columns
SELECT * FROM orders WHERE customer_id = 1;  -- no index = full scan

// ✅ Create indexes for columns used in WHERE, JOIN, ORDER BY
CREATE INDEX idx_order_customer ON orders (customer_id);
```

## Key Differences: PostgreSQL vs Firebird

| Feature | PostgreSQL | Firebird |
|---------|-----------|----------|
| Auto-increment | `SERIAL`, `IDENTITY` | Generator + BI Trigger |
| UPSERT | `ON CONFLICT` | Not native (partial MERGE in FB5) |
| JSON | `JSONB` (indexable) | Not native |
| Full-Text Search | Native `tsvector` | Not native |
| Arrays | Native `TEXT[]`, `INT[]` | Not native |
| ENUM | `CREATE TYPE ... AS ENUM` | Domain + CHECK |
| Embedded | No (requires a server) | Yes (fbclient.dll) |
| Schemas | Yes (schema separation) | No (single namespace) |
| IF EXISTS | `CREATE TABLE IF NOT EXISTS` | ✅ Does not exist (use `RDB$RELATIONS`) |
| Partitioning | Native (PG 10+) | Not native |
| Procedures | `CREATE PROCEDURE` (PG 11+) | `CREATE PROCEDURE` (with `SUSPEND`) |
| Window Functions | Extensive support | FB 3+ (basic support) |
| SQLdb connection | `TPQConnection` | `TIBConnection` |
| Client Library | `libpq.dll` | `fbclient.dll` |

## PostgreSQL Checklist

- [ ] `TPQConnection` configured with a `TSQLTransaction`?
- [ ] `HostName`, `DatabaseName`, `UserName`, `Password` and `port=` in `Params`?
- [ ] `CharSet := 'UTF8'` set?
- [ ] Parameterized queries (no string concatenation)?
- [ ] `RETURNING` with `Open` (not `ExecSQL`)?
- [ ] `IDENTITY` instead of `SERIAL` for new projects?
- [ ] Explicit transactions for compound operations?
- [ ] Errors handled via `EPQDatabaseError.SQLSTATE`?
- [ ] libpq.dll (32/64-bit) in the PATH or loaded via `TSQLDBLibraryLoader`?
- [ ] Indexes created for columns used in WHERE and JOIN?
- [ ] Foreign Keys with appropriate `ON DELETE`/`ON UPDATE`?
- [ ] JSONB for semi-structured data (instead of TEXT)?
- [ ] `information_schema` to check metadata (not `RDB$`)?
