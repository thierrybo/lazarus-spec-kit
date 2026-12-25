---
name: "Firebird Database"
description: "Development patterns for the Firebird database via SQLdb (or ZeosLib) — connection, PSQL, generators, transactions, migrations"
---

# Firebird Database — Skill

Use this skill when working with a Firebird database in FreePascal/Lazarus projects via SQLdb (`TIBConnection`, unit `ibconnection`). ZeosLib (`TZConnection`, protocol `firebird`) is an alternative with a similar approach.

## When to Use

- When configuring a SQLdb/Zeos connection to Firebird
- When creating tables, generators, stored procedures, triggers, domains and views
- When implementing Repositories with SQLdb/Zeos + Firebird
- When working with transactions, isolation levels and concurrency
- When planning schema migrations (versioned scripts)
- When optimizing queries and indexes for Firebird

## Firebird Versions

| Version | Relevant New Features |
|--------|----------------------|
| **2.5** | Trace API, `LIST()` aggregate, Windows Trusted Auth |
| **3.0** | Native `BOOLEAN`, `IDENTITY` columns, Packages, UDR (replaces UDF), Window Functions (`OVER`), Encryption |
| **4.0** | `DECFLOAT`, `INT128`, `TIME/TIMESTAMP WITH TIME ZONE`, Replication, Batch API, `LATERAL` join |
| **5.0** | `WHEN NOT MATCHED BY SOURCE`, Parallel Backup, SQL Security hardening, Profiler |

> **Recommendation:** Use Firebird 3.0+ for new projects. Avoid deprecated features such as UDFs.

## SQLdb Connection to Firebird

### Minimal Configuration

```pascal
unit MyApp.Infra.Database.Connection;

{$mode objfpc}{$H+}

interface

uses
  sqldb,
  ibconnection;   // TIBConnection (Firebird/InterBase driver)

type
  /// <summary>
  ///   Firebird connection factory via SQLdb.
  /// </summary>
  TFirebirdConnectionFactory = class
  public
    /// <summary>
    ///   Creates and configures a Firebird connection with its default transaction.
    /// </summary>
    /// <param name="ADatabasePath">Full path of the .fdb file (on the server)</param>
    /// <param name="AUserName">User (default: SYSDBA)</param>
    /// <param name="APassword">Database password</param>
    /// <returns>Configured and open SQLdb connection (owns its transaction)</returns>
    class function CreateConnection(
      const ADatabasePath: string;
      const AUserName: string = 'SYSDBA';
      const APassword: string = 'masterkey'
    ): TIBConnection;

    /// <summary>
    ///   Creates a connection via the Embedded Server (no fbserver).
    /// </summary>
    class function CreateEmbeddedConnection(
      const ADatabasePath: string
    ): TIBConnection;
  end;

implementation

uses
  SysUtils;

class function TFirebirdConnectionFactory.CreateConnection(
  const ADatabasePath: string;
  const AUserName: string;
  const APassword: string): TIBConnection;
var
  LTransaction: TSQLTransaction;
begin
  if Trim(ADatabasePath) = '' then
    raise EArgumentException.Create('ADatabasePath cannot be empty');

  Result := TIBConnection.Create(nil);
  try
    Result.HostName := 'localhost';
    Result.Port := 3050;
    Result.DatabaseName := ADatabasePath;
    Result.UserName := AUserName;
    Result.Password := APassword;

    { Recommended settings }
    Result.CharSet := 'UTF8';
    Result.Dialect := 3;                               // ALWAYS Dialect 3

    { Every SQLdb connection needs a transaction }
    LTransaction := TSQLTransaction.Create(Result);    // freed with the connection
    LTransaction.Params.Add('isc_tpb_read_committed'); // default isolation
    LTransaction.Params.Add('isc_tpb_rec_version');
    LTransaction.Params.Add('isc_tpb_nowait');
    Result.Transaction := LTransaction;

    Result.Open;
  except
    Result.Free;
    raise;
  end;
end;

class function TFirebirdConnectionFactory.CreateEmbeddedConnection(
  const ADatabasePath: string): TIBConnection;
begin
  Result := TIBConnection.Create(nil);
  try
    { Embedded: no HostName, the client library opens the file directly }
    Result.HostName := '';
    Result.DatabaseName := ADatabasePath;
    Result.UserName := 'SYSDBA';          // required by FB3+ embedded, not checked
    Result.CharSet := 'UTF8';
    Result.Dialect := 3;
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
  sqldblib;

var
  LLoader: TSQLDBLibraryLoader;
begin
  LLoader := TSQLDBLibraryLoader.Create(nil);
  { Create it before the first connection opens; it usually lives for the
    whole application — create it in the DataModule }
  LLoader.ConnectionType := 'Firebird';
  { Point to a custom fbclient.dll (32/64-bit, same bitness as the .exe) }
  LLoader.LibraryName := 'C:\Firebird\fbclient.dll';
  { Embedded: use the fbclient.dll next to the .exe }
  // LLoader.LibraryName := ExtractFilePath(ParamStr(0)) + 'fbclient.dll';
  LLoader.Enabled := True;
end;
```

### Connection Pooling

SQLdb has no built-in connection pool. Common approaches:

- **Desktop (LCL):** one connection + transaction in a DataModule for the whole application.
- **Servers / threads (Horse, IntraWeb):** one connection per thread or per session — a `TIBConnection` must **never** be shared between threads without a lock.
- **Many short requests:** keep a small pool of your own (e.g. a `TThreadList` of open connections) or use the pooling of your server framework.

## Dialects — ALWAYS Dialect 3

| Feature | Dialect 1 | Dialect 3 |
|---------|-----------|-----------|
| `DATE` | Includes time | Date only (use `TIMESTAMP` for date+time) |
| `"Identifiers"` | Syntax error | Allows case-sensitive names in double quotes |
| Numeric precision | `DOUBLE PRECISION` | `NUMERIC(18, x)` up to 18 digits |
| Recommendation | ❌ Legacy | ✅ **Mandatory for new projects** |

> ⚠️ **Rule:** Always `SQLDialect := 3`. Dialect 1 is InterBase legacy and causes ambiguities with `DATE`.

## Data Types — Firebird ↔ FreePascal/Lazarus Mapping

| Firebird | FreePascal/Lazarus (SQLdb) | Note |
|----------|------------------|------------|
| `INTEGER` | `ftInteger` / `AsInteger` | 32-bit |
| `BIGINT` | `ftLargeint` / `AsLargeInt` | 64-bit |
| `SMALLINT` | `ftSmallint` / `AsSmallInt` | 16-bit |
| `VARCHAR(N)` | `ftString` / `AsString` | Use with `CHARACTER SET UTF8` |
| `CHAR(N)` | `ftFixedChar` | Pads with spaces — prefer `VARCHAR` |
| `NUMERIC(P,S)` | `ftBCD` / `AsCurrency` | Monetary values |
| `DOUBLE PRECISION`| `ftFloat` / `AsFloat` | Floating point |
| `DATE` | `ftDate` / `AsDateTime` | Date only (Dialect 3) |
| `TIME` | `ftTime` / `AsDateTime` | Time only |
| `TIMESTAMP` | `ftDateTime` / `AsDateTime` | Date + Time |
| `BOOLEAN` (FB3+) | `ftBoolean` / `AsBoolean` | Native `TRUE`/`FALSE` |
| `BLOB SUB_TYPE TEXT` | `ftMemo` / `AsString` | Large text (CLOB) |
| `BLOB SUB_TYPE 0` | `ftBlob` / `AsBytes` | Binary data |

## Generators (Sequences)

### Creating a Generator

```sql
/* Classic generator (all versions) */
CREATE GENERATOR GEN_CUSTOMER_ID;

/* Sequence (Firebird 3+, more modern) */
CREATE SEQUENCE SEQ_CUSTOMER_ID;
```

### Getting the Next Value in FreePascal/Lazarus

```pascal
/// <summary>
///   Gets the next value of a Firebird generator.
/// </summary>
function GetNextGeneratorValue(
  AConnection: TSQLConnection;
  const AGeneratorName: string): Int64;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text := 'SELECT GEN_ID(' + AGeneratorName + ', 1) FROM RDB$DATABASE';
    LQuery.Open;
    Result := LQuery.Fields[0].AsLargeInt;
  finally
    LQuery.Free;
  end;
end;

/// <summary>
///   Modern alternative with NEXT VALUE FOR (Firebird 3+).
/// </summary>
function GetNextSequenceValue(
  AConnection: TSQLConnection;
  const ASequenceName: string): Int64;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text := 'SELECT NEXT VALUE FOR ' + ASequenceName + ' FROM RDB$DATABASE';
    LQuery.Open;
    Result := LQuery.Fields[0].AsLargeInt;
  finally
    LQuery.Free;
  end;
end;
```

### IDENTITY Columns (Firebird 3+)

```sql
/* Native auto-increment — no manual generator needed */
CREATE TABLE customers (
  id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

/* To get the generated ID after INSERT: */
INSERT INTO customers (name) VALUES ('João') RETURNING id;
```

### RETURNING in FreePascal/Lazarus (getting the ID after Insert)

```pascal
procedure TFirebirdCustomerRepository.Insert(ACustomer: TCustomer);
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection;
    LQuery.SQL.Text :=
      'INSERT INTO customers (name, cpf, email) ' +
      'VALUES (:name, :cpf, :email) RETURNING id';
    LQuery.ParamByName('name').AsString := ACustomer.Name;
    LQuery.ParamByName('cpf').AsString := ACustomer.Cpf;
    LQuery.ParamByName('email').AsString := ACustomer.Email;
    LQuery.Open; { Open, not ExecSQL — because RETURNING returns data }
    ACustomer.Id := LQuery.Fields[0].AsInteger;
  finally
    LQuery.Free;
  end;
end;
```

## Stored Procedures in Firebird

### Selectable (returns a resultset — uses SUSPEND)

```sql
CREATE OR ALTER PROCEDURE SP_CUSTOMERS_BY_STATUS (
  P_STATUS SMALLINT
)
RETURNS (
  O_ID       INTEGER,
  O_NAME     VARCHAR(100),
  O_CPF      VARCHAR(14),
  O_STATUS   SMALLINT
)
AS
BEGIN
  FOR SELECT id, name, cpf, status
      FROM customers
      WHERE status = :P_STATUS
      INTO :O_ID, :O_NAME, :O_CPF, :O_STATUS
  DO
    SUSPEND;  /* Returns each row (like a cursor) */
END
```

**Calling it from FreePascal/Lazarus (treated as a SELECT):**

```pascal
LQuery.SQL.Text := 'SELECT * FROM SP_CUSTOMERS_BY_STATUS(:P_STATUS)';
LQuery.ParamByName('P_STATUS').AsSmallInt := Ord(csActive);
LQuery.Open;
```

### Executable (performs an action — does not use SUSPEND)

```sql
CREATE OR ALTER PROCEDURE SP_DEACTIVATE_CUSTOMER (
  P_CUSTOMER_ID INTEGER
)
AS
BEGIN
  UPDATE customers SET status = 1 WHERE id = :P_CUSTOMER_ID;
END
```

**Calling it from FreePascal/Lazarus:**

```pascal
LQuery.SQL.Text := 'EXECUTE PROCEDURE SP_DEACTIVATE_CUSTOMER(:P_CUSTOMER_ID)';
LQuery.ParamByName('P_CUSTOMER_ID').AsInteger := ACustomerId;
LQuery.ExecSQL;
```

## Execute Block (anonymous SQL with PSQL)

```sql
/* Useful for batches and scripts without creating a permanent procedure */
EXECUTE BLOCK (P_LIMIT INTEGER = :P_LIMIT)
RETURNS (O_NAME VARCHAR(100), O_TOTAL INTEGER)
AS
BEGIN
  FOR SELECT name, COUNT(*) FROM orders
      GROUP BY name
      HAVING COUNT(*) > :P_LIMIT
      INTO :O_NAME, :O_TOTAL
  DO
    SUSPEND;
END
```

## Domains (Reusable Types)

```sql
/* Domains centralize validations and types in the schema */
CREATE DOMAIN DM_ID        AS INTEGER NOT NULL;
CREATE DOMAIN DM_NAME      AS VARCHAR(100) NOT NULL;
CREATE DOMAIN DM_CPF       AS VARCHAR(14);
CREATE DOMAIN DM_EMAIL     AS VARCHAR(150);
CREATE DOMAIN DM_MONEY     AS NUMERIC(15, 2) DEFAULT 0;
CREATE DOMAIN DM_STATUS    AS SMALLINT DEFAULT 0 CHECK (VALUE IN (0, 1, 2));
CREATE DOMAIN DM_BOOLEAN   AS SMALLINT DEFAULT 0 CHECK (VALUE IN (0, 1)); /* Firebird 2.5 */
/* Firebird 3+: use native BOOLEAN instead of DM_BOOLEAN */

CREATE TABLE customers (
  id     DM_ID,
  name   DM_NAME,
  cpf    DM_CPF,
  email  DM_EMAIL,
  status DM_STATUS,
  PRIMARY KEY (id)
);
```

## Triggers

```sql
/* Trigger for auto-increment with a Generator */
CREATE OR ALTER TRIGGER TRG_CUSTOMER_BI FOR customers
  ACTIVE BEFORE INSERT POSITION 0
AS
BEGIN
  IF (NEW.id IS NULL OR NEW.id = 0) THEN
    NEW.id = GEN_ID(GEN_CUSTOMER_ID, 1);
END

/* Audit trigger */
CREATE OR ALTER TRIGGER TRG_CUSTOMER_AU FOR customers
  ACTIVE AFTER UPDATE POSITION 0
AS
BEGIN
  INSERT INTO audit_log (table_name, record_id, action, changed_at)
    VALUES ('customers', NEW.id, 'UPDATE', CURRENT_TIMESTAMP);
END
```

## Transactions and Isolation Levels

### Isolation Levels in Firebird

In SQLdb, the isolation level is set in `TSQLTransaction.Params` (Firebird TPB names):

| Level | `TSQLTransaction.Params` | Use |
|-------|---------|-----|
| **Read Committed** | `isc_tpb_read_committed` + `isc_tpb_rec_version` | ✅ Default — reads committed data, no dirty reads |
| **Snapshot** (Concurrency) | `isc_tpb_concurrency` | Reports — consistent view as of the START |
| **Snapshot Table Stability** | `isc_tpb_consistency` | Rare — exclusive table lock |

Add `isc_tpb_nowait` to fail immediately on lock conflicts, or `isc_tpb_wait` to wait.

### Manual Transaction Control

```pascal
type
  { FPC 3.2 has no anonymous methods: the work is a method }
  TTransactionWork = procedure of object;

/// <summary>
///   Runs an operation inside an explicit transaction.
/// </summary>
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

{ Usage: the steps are grouped in a method of the service }
procedure TOrderService.SaveOrderSteps;
begin
  FCustomerRepo.Insert(FCustomer);
  FOrderRepo.Insert(FOrder);
  FStockRepo.DecreaseStock(FOrder.Items);
end;

procedure TOrderService.PlaceOrder;
begin
  ExecuteInTransaction(FTransaction, @SaveOrderSteps);
end;
```

### Transaction with a Specific Isolation Level

```pascal
var
  LTransaction: TSQLTransaction;
  LQuery: TSQLQuery;
begin
  LTransaction := TSQLTransaction.Create(nil);
  LQuery := TSQLQuery.Create(nil);
  try
    LTransaction.DataBase := FConnection;
    LTransaction.Params.Add('isc_tpb_concurrency'); { Consistent read (snapshot) }
    LTransaction.Params.Add('isc_tpb_read');        { Read-only }
    LQuery.DataBase := FConnection;
    LQuery.Transaction := LTransaction;
    LTransaction.StartTransaction;
    try
      { Report queries here — immutable snapshot }
      LTransaction.Commit;
    except
      LTransaction.Rollback;
      raise;
    end;
  finally
    LQuery.Free;
    LTransaction.Free;
  end;
end;
```

## Event Alerter (Database Events)

```sql
/* In Firebird: */
CREATE OR ALTER TRIGGER TRG_ORDER_NOTIFY FOR orders
  ACTIVE AFTER INSERT POSITION 0
AS
BEGIN
  POST_EVENT 'NEW_ORDER';
END
```

```pascal
{ In FreePascal/Lazarus: listen to database events with TFBEventMonitor }
uses
  fbeventmonitor;

procedure TMyService.StartListening;
begin
  FEventMonitor := TFBEventMonitor.Create(nil);  { freed in Destroy }
  FEventMonitor.Connection := FConnection;       { a TIBConnection }
  FEventMonitor.Events.Add('NEW_ORDER');
  FEventMonitor.OnEventAlert := @HandleNewOrderEvent;
  FEventMonitor.Registered := True;              { starts listening }
end;

{ Called in the main thread }
procedure TMyService.HandleNewOrderEvent(Sender: TObject; EventName: string;
  EventCount: Longint; var CancelAlerts: Boolean);
begin
  if EventName = 'NEW_ORDER' then
    RefreshOrderList;
end;
```

## Schema Creation — Migration Script

```sql
/* migration_001_initial_schema.sql */

/* ===== Domains ===== */
CREATE DOMAIN DM_ID       AS INTEGER NOT NULL;
CREATE DOMAIN DM_NAME     AS VARCHAR(100) NOT NULL;
CREATE DOMAIN DM_CPF      AS VARCHAR(14);
CREATE DOMAIN DM_EMAIL    AS VARCHAR(150);
CREATE DOMAIN DM_MONEY    AS NUMERIC(15,2) DEFAULT 0 NOT NULL;
CREATE DOMAIN DM_STATUS   AS SMALLINT DEFAULT 0 CHECK (VALUE BETWEEN 0 AND 2);
CREATE DOMAIN DM_MEMO     AS BLOB SUB_TYPE TEXT SEGMENT SIZE 4096;

/* ===== Generators ===== */
CREATE GENERATOR GEN_CUSTOMER_ID;
CREATE GENERATOR GEN_PRODUCT_ID;
CREATE GENERATOR GEN_ORDER_ID;
CREATE GENERATOR GEN_ORDER_ITEM_ID;

/* ===== Tables ===== */
CREATE TABLE customers (
  id       DM_ID,
  name     DM_NAME,
  cpf      DM_CPF,
  email    DM_EMAIL,
  status   DM_STATUS,
  notes    DM_MEMO,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT PK_CUSTOMER PRIMARY KEY (id),
  CONSTRAINT UQ_CUSTOMER_CPF UNIQUE (cpf)
);

CREATE TABLE products (
  id         DM_ID,
  name       DM_NAME,
  price      DM_MONEY,
  stock_qty  INTEGER DEFAULT 0 NOT NULL,
  status     DM_STATUS,
  CONSTRAINT PK_PRODUCT PRIMARY KEY (id)
);

CREATE TABLE orders (
  id            DM_ID,
  customer_id   INTEGER NOT NULL,
  order_date    TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
  total_amount  DM_MONEY,
  status        DM_STATUS,
  CONSTRAINT PK_ORDER PRIMARY KEY (id),
  CONSTRAINT FK_ORDER_CUSTOMER FOREIGN KEY (customer_id)
    REFERENCES customers (id) ON DELETE RESTRICT ON UPDATE CASCADE
);

CREATE TABLE order_items (
  id          DM_ID,
  order_id    INTEGER NOT NULL,
  product_id  INTEGER NOT NULL,
  quantity    INTEGER NOT NULL CHECK (quantity > 0),
  unit_price  DM_MONEY,
  total_price DM_MONEY,
  CONSTRAINT PK_ORDER_ITEM PRIMARY KEY (id),
  CONSTRAINT FK_ITEM_ORDER FOREIGN KEY (order_id)
    REFERENCES orders (id) ON DELETE CASCADE,
  CONSTRAINT FK_ITEM_PRODUCT FOREIGN KEY (product_id)
    REFERENCES products (id) ON DELETE RESTRICT
);

/* ===== Indices ===== */
CREATE INDEX IDX_CUSTOMER_NAME    ON customers (name);
CREATE INDEX IDX_ORDER_DATE       ON orders (order_date);
CREATE INDEX IDX_ORDER_CUSTOMER   ON orders (customer_id);
CREATE INDEX IDX_ITEM_ORDER       ON order_items (order_id);

/* ===== Triggers (Auto-Increment) ===== */
SET TERM ^;

CREATE TRIGGER TRG_CUSTOMER_BI FOR customers
  ACTIVE BEFORE INSERT POSITION 0
AS
BEGIN
  IF (NEW.id IS NULL OR NEW.id = 0) THEN
    NEW.id = GEN_ID(GEN_CUSTOMER_ID, 1);
END^

CREATE TRIGGER TRG_PRODUCT_BI FOR products
  ACTIVE BEFORE INSERT POSITION 0
AS
BEGIN
  IF (NEW.id IS NULL OR NEW.id = 0) THEN
    NEW.id = GEN_ID(GEN_PRODUCT_ID, 1);
END^

CREATE TRIGGER TRG_ORDER_BI FOR orders
  ACTIVE BEFORE INSERT POSITION 0
AS
BEGIN
  IF (NEW.id IS NULL OR NEW.id = 0) THEN
    NEW.id = GEN_ID(GEN_ORDER_ID, 1);
END^

CREATE TRIGGER TRG_ORDER_ITEM_BI FOR order_items
  ACTIVE BEFORE INSERT POSITION 0
AS
BEGIN
  IF (NEW.id IS NULL OR NEW.id = 0) THEN
    NEW.id = GEN_ID(GEN_ORDER_ITEM_ID, 1);
END^

SET TERM ;^
```

## Schema Migration in FreePascal/Lazarus

```pascal
function TableExists(AConnection: TSQLConnection; const ATableName: string): Boolean;
var
  LQuery: TSQLQuery;
begin
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := AConnection;
    LQuery.SQL.Text :=
      'SELECT COUNT(*) FROM RDB$RELATIONS ' +
      'WHERE RDB$RELATION_NAME = :name AND RDB$SYSTEM_FLAG = 0';
    LQuery.ParamByName('name').AsString := UpperCase(ATableName);
    LQuery.Open;
    Result := LQuery.Fields[0].AsInteger > 0;
  finally
    LQuery.Free;
  end;
end;

/// <summary>
///   Schema version control via a migrations table.
/// </summary>
procedure EnsureMigrationTable(AConnection: TSQLConnection);
begin
  { Firebird has no CREATE TABLE IF NOT EXISTS: check the metadata first }
  if not TableExists(AConnection, 'SCHEMA_MIGRATIONS') then
  begin
    AConnection.ExecuteDirect(
      'CREATE TABLE SCHEMA_MIGRATIONS (' +
      '  version INTEGER NOT NULL PRIMARY KEY,' +
      '  description VARCHAR(200),' +
      '  applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP' +
      ')'
    );
    AConnection.Transaction.Commit; { DDL must be committed before use }
  end;
end;
```

## Backup and Restore via GBak (Command Line)

```bash
# Backup
gbak -b -v -user SYSDBA -password masterkey localhost:C:\Data\MyDatabase.fdb C:\Backup\MyDatabase.fbk

# Restore
gbak -c -v -page_size 16384 -user SYSDBA -password masterkey C:\Backup\MyDatabase.fbk localhost:C:\Data\MyDatabase_Restored.fdb

# Backup via the Services API (no local path)
gbak -b -se localhost:service_mgr C:\Data\MyDatabase.fdb C:\Backup\MyDatabase.fbk -user SYSDBA -password masterkey
```

## Firebird Anti-Patterns to Avoid

```pascal
// ❌ Dialect 1 — ambiguity with DATE
Result.Dialect := 1;

// ✅ Dialect 3 — ALWAYS
Result.Dialect := 3;

// ❌ Concatenating SQL — SQL Injection
LQuery.SQL.Text := 'SELECT * FROM customers WHERE name = ''' + AName + '''';

// ✅ Parameterized queries
LQuery.SQL.Text := 'SELECT * FROM customers WHERE name = :name';
LQuery.ParamByName('name').AsString := AName;

// ❌ Ignoring CharSet — problems with accented characters
Result.DatabaseName := APath;
Result.Open;  // No CharSet!

// ✅ Always set CharSet
Result.CharSet := 'UTF8';

// ❌ ExecSQL with RETURNING — returns nothing!
LQuery.SQL.Text := 'INSERT INTO ... RETURNING id';
LQuery.ExecSQL;  // id LOST!

// ✅ Open with RETURNING — returns the resultset
LQuery.SQL.Text := 'INSERT INTO ... RETURNING id';
LQuery.Open;  // id available in Fields[0]
ACustomer.Id := LQuery.Fields[0].AsInteger;

// ❌ Creating a database without a suitable Page Size
CREATE DATABASE '...' PAGE_SIZE 4096;  // Too small for large tables

// ✅ Optimized Page Size
CREATE DATABASE '...' PAGE_SIZE 16384 DEFAULT CHARACTER SET UTF8;

// ❌ Not handling deadlocks
LQuery.ExecSQL;  // may deadlock under concurrency

// ✅ Handle deadlocks / lock conflicts (EIBDatabaseError, unit ibconnection)
const
  GDS_DEADLOCK      = 335544336; // isc_deadlock
  GDS_LOCK_CONFLICT = 335544345; // isc_lock_conflict
try
  LQuery.ExecSQL;
except
  on E: EIBDatabaseError do
  begin
    if (E.ErrorCode = GDS_DEADLOCK) or (E.ErrorCode = GDS_LOCK_CONFLICT) then
      raise EConflictException.Create('Record locked by another transaction')
    else
      raise;
  end;
end;
```

## Packages (Firebird 3+)

```sql
/* Packages group related procedures and functions */

/* Header (interface) */
CREATE OR ALTER PACKAGE PKG_CUSTOMER
AS
BEGIN
  PROCEDURE DEACTIVATE(P_ID INTEGER);
  FUNCTION GET_FULL_NAME(P_ID INTEGER) RETURNS VARCHAR(200);
END

/* Body (implementation) */
CREATE OR ALTER PACKAGE BODY PKG_CUSTOMER
AS
BEGIN
  PROCEDURE DEACTIVATE(P_ID INTEGER)
  AS
  BEGIN
    UPDATE customers SET status = 1 WHERE id = :P_ID;
  END

  FUNCTION GET_FULL_NAME(P_ID INTEGER) RETURNS VARCHAR(200)
  AS
    DECLARE VARIABLE V_NAME VARCHAR(200);
  BEGIN
    SELECT name FROM customers WHERE id = :P_ID INTO :V_NAME;
    RETURN V_NAME;
  END
END
```

**Calling it from FreePascal/Lazarus:**

```pascal
LQuery.SQL.Text := 'EXECUTE PROCEDURE PKG_CUSTOMER.DEACTIVATE(:ID)';
LQuery.ParamByName('ID').AsInteger := ACustomerId;
LQuery.ExecSQL;

{ Function }
LQuery.SQL.Text := 'SELECT PKG_CUSTOMER.GET_FULL_NAME(:ID) FROM RDB$DATABASE';
LQuery.ParamByName('ID').AsInteger := ACustomerId;
LQuery.Open;
LFullName := LQuery.Fields[0].AsString;
```

## Integration Test with Firebird Embedded

```pascal
uses
  SysUtils, fpcunit, testregistry, sqldb, sqldblib, ibconnection;

type
  TCustomerRepositoryFirebirdTest = class(TTestCase)
  private
    FLoader: TSQLDBLibraryLoader;
    FConnection: TIBConnection;
    FRepository: ICustomerRepository;
    FTestDbPath: string;
  protected
    procedure SetUp; override;
    procedure TearDown; override;
  published
    procedure Insert_ValidCustomer_ShouldReturnGeneratedId;
  end;

procedure TCustomerRepositoryFirebirdTest.SetUp;
var
  LGuid: TGUID;
begin
  CreateGUID(LGuid);
  FTestDbPath := GetTempDir + 'test_' + GUIDToString(LGuid) + '.fdb';

  { Configure the embedded client library }
  FLoader := TSQLDBLibraryLoader.Create(nil);
  FLoader.ConnectionType := 'Firebird';
  FLoader.LibraryName := 'fbclient.dll'; { Embedded in the application path }
  FLoader.Enabled := True;

  { Create the test database }
  FConnection := TIBConnection.Create(nil);
  FConnection.HostName := '';            { embedded: no server }
  FConnection.DatabaseName := FTestDbPath;
  FConnection.UserName := 'SYSDBA';
  FConnection.Password := 'masterkey';
  FConnection.CharSet := 'UTF8';
  FConnection.Dialect := 3;
  FConnection.Params.Values['PAGE_SIZE'] := '16384';
  FConnection.Transaction := TSQLTransaction.Create(FConnection);
  FConnection.CreateDB;                  { Creates the .fdb file }
  FConnection.Open;

  { Create the test schema }
  FConnection.ExecuteDirect('CREATE TABLE customers (id INTEGER PRIMARY KEY, name VARCHAR(100))');
  FConnection.ExecuteDirect('CREATE GENERATOR GEN_CUSTOMER_ID');
  FConnection.Transaction.Commit;

  FRepository := TFirebirdCustomerRepository.Create(FConnection);
end;

procedure TCustomerRepositoryFirebirdTest.TearDown;
begin
  FRepository := nil;
  FConnection.Close;
  FConnection.Free;
  FLoader.Free;

  { Clean up the temporary database }
  if FileExists(FTestDbPath) then
    DeleteFile(FTestDbPath);
end;
```

## Firebird Checklist

- [ ] Dialect 3 configured (`Dialect := 3`)?
- [ ] `CharSet := 'UTF8'` set?
- [ ] Page Size ≥ 8192 (ideal: 16384)?
- [ ] Parameterized queries (no string concatenation)?
- [ ] Generators/Sequences for auto-increment with a BI trigger?
- [ ] `RETURNING` with `Open` (not `ExecSQL`)?
- [ ] A `TSQLTransaction` assigned to the connection, and explicit transactions for compound operations?
- [ ] Deadlocks handled with `EIBDatabaseError.ErrorCode` (`isc_deadlock`, `isc_lock_conflict`)?
- [ ] Correct fbclient.dll (32/64-bit) loaded via `TSQLDBLibraryLoader`?
- [ ] Indexes created for columns used in WHERE and JOIN?
- [ ] Foreign Keys with appropriate `ON DELETE`/`ON UPDATE`?
- [ ] Regular backups via `gbak`?
- [ ] Versioned migration scripts?
