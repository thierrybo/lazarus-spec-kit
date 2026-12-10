---
name: "FPCUnit Testing Patterns"
description: "Unit testing patterns with FPCUnit for FreePascal/Lazarus — fixtures, mocking, integration tests"
---

# FPCUnit Testing Patterns — Skill

Use this skill when creating or organizing unit tests in FreePascal/Lazarus projects.

## When to Use

- When creating tests for new features
- When applying TDD (Test-Driven Development)
- When creating integration tests with a database
- When refactoring existing tests

## Test Project Structure

```
tests/
├── MyApp.Tests.lpr                 ← Test project
├── Domain/
│   ├── MyApp.Tests.Customer.Entity.pas
│   └── MyApp.Tests.Order.Entity.pas
├── Application/
│   ├── MyApp.Tests.Customer.Service.pas
│   └── MyApp.Tests.Order.Service.pas
├── Infrastructure/
│   └── MyApp.Tests.Customer.Repository.pas
└── Helpers/
    ├── MyApp.Tests.Helpers.Database.pas
    └── MyApp.Tests.Helpers.Mocks.pas
```

## Basic Test Fixture

FPCUnit tests inherit from `TTestCase` (unit `fpcunit`), are declared in the `published` section and are registered with `RegisterTest` (unit `testregistry`). FPCUnit uses no attributes (`[TestFixture]`, `[Test]`): those belong to DUnitX for Delphi.

```pascal
unit MyApp.Tests.Customer.Service;

{$mode objfpc}{$H+}

interface

uses
  SysUtils,
  fpcunit,
  testregistry,
  MyApp.Domain.Customer.Entity,
  MyApp.Domain.Customer.Repository.Intf,
  MyApp.Application.Customer.Service,
  MyApp.Tests.Helpers.Mocks;

type
  TCustomerServiceTest = class(TTestCase)
  private
    FService: TCustomerService;
    FMockRepo: ICustomerRepository;
    { Calls that must raise: FPC 3.2 has no anonymous methods,
      so they are methods passed to AssertException with @ }
    procedure CreateWithEmptyName;
    procedure CreateWithDuplicateCpf;
    procedure GetWithUnknownId;
  protected
    procedure SetUp; override;
    procedure TearDown; override;
  published
    procedure CreateCustomer_WithValidData_ShouldSucceed;
    procedure CreateCustomer_WithEmptyName_ShouldRaiseException;
    procedure CreateCustomer_WithDuplicateCpf_ShouldRaiseException;
    procedure GetById_WithExistingId_ShouldReturnCustomer;
    procedure GetById_WithInvalidId_ShouldRaiseNotFoundException;
  end;

implementation

{ TCustomerServiceTest }

procedure TCustomerServiceTest.SetUp;
begin
  FMockRepo := TMemoryCustomerRepository.Create;
  FService := TCustomerService.Create(FMockRepo);
end;

procedure TCustomerServiceTest.TearDown;
begin
  FService.Free;
  // FMockRepo is an interface — freed automatically
end;

procedure TCustomerServiceTest.CreateWithEmptyName;
begin
  FService.CreateCustomer('', '12345678901', 'joao@email.com');
end;

procedure TCustomerServiceTest.CreateWithDuplicateCpf;
begin
  FService.CreateCustomer('Maria', '12345678901', 'maria@email.com');
end;

procedure TCustomerServiceTest.GetWithUnknownId;
begin
  FService.GetById(999);
end;

procedure TCustomerServiceTest.CreateCustomer_WithValidData_ShouldSucceed;
begin
  { Any exception raised here makes the test fail }
  FService.CreateCustomer('João Silva', '12345678901', 'joao@email.com');
  AssertNotNull(FMockRepo.FindByCpf('12345678901'));
end;

procedure TCustomerServiceTest.CreateCustomer_WithEmptyName_ShouldRaiseException;
begin
  AssertException(EValidationException, @CreateWithEmptyName);
end;

procedure TCustomerServiceTest.CreateCustomer_WithDuplicateCpf_ShouldRaiseException;
begin
  FService.CreateCustomer('João', '12345678901', 'joao@email.com');
  AssertException(EBusinessRuleException, @CreateWithDuplicateCpf);
end;

procedure TCustomerServiceTest.GetById_WithExistingId_ShouldReturnCustomer;
var
  LCustomer: TCustomer;
begin
  FService.CreateCustomer('João', '12345678901', 'joao@email.com');

  LCustomer := FService.GetById(1);
  AssertNotNull(LCustomer);
  AssertEquals('João', LCustomer.Name);
  { The in-memory repository owns its items: do not free LCustomer here }
end;

procedure TCustomerServiceTest.GetById_WithInvalidId_ShouldRaiseNotFoundException;
begin
  AssertException(EEntityNotFoundException, @GetWithUnknownId);
end;

initialization
  RegisterTest(TCustomerServiceTest);

end.
```

## Mock Repository (in memory)

```pascal
unit MyApp.Tests.Helpers.Mocks;

{$mode objfpc}{$H+}

interface

uses
  SysUtils,
  MyApp.Domain.Customer.Entity,
  MyApp.Domain.Customer.Repository.Intf; { declares TCustomerList (fgl) }

type
  TMemoryCustomerRepository = class(TInterfacedObject, ICustomerRepository)
  private
    FItems: TCustomerList;
    FNextId: Integer;
  public
    constructor Create;
    destructor Destroy; override;

    function FindById(AId: Integer): TCustomer;
    function FindAll: TCustomerList;
    function FindByCpf(const ACpf: string): TCustomer;
    procedure Insert(ACustomer: TCustomer);
    procedure Update(ACustomer: TCustomer);
    procedure Delete(AId: Integer);
  end;

implementation

constructor TMemoryCustomerRepository.Create;
begin
  inherited Create;
  FItems := TCustomerList.Create(True); { owns the customers }
  FNextId := 1;
end;

destructor TMemoryCustomerRepository.Destroy;
begin
  FItems.Free;
  inherited Destroy;
end;

procedure TMemoryCustomerRepository.Insert(ACustomer: TCustomer);
begin
  ACustomer.Id := FNextId;
  Inc(FNextId);
  FItems.Add(ACustomer);
end;

function TMemoryCustomerRepository.FindById(AId: Integer): TCustomer;
var
  LCustomer: TCustomer;
begin
  Result := nil;
  for LCustomer in FItems do
    if LCustomer.Id = AId then
      Exit(LCustomer);
end;

// ... the other methods follow the same pattern
```

## Test Naming Conventions

```
MethodName_Scenario_ExpectedBehavior
```

| Example | Meaning |
|---------|-------------|
| `CreateCustomer_WithValidData_ShouldSucceed` | Happy path |
| `CreateCustomer_WithEmptyName_ShouldRaiseException` | Validation |
| `GetById_WithInvalidId_ShouldRaiseNotFoundException` | Not found |
| `Delete_WhenItemHasDependencies_ShouldRaiseException` | Business rule |

## Common FPCUnit Assertions

```pascal
// Equality (optional message as the first parameter)
AssertEquals(Expected, Actual);
AssertEquals('João', LCustomer.Name);
AssertEquals('Total', 150.0, LOrder.Total, 0.001); // floats: with a tolerance

// Nullity
AssertNotNull(LCustomer);
AssertNull(LResult);

// Booleans
AssertTrue(LCustomer.IsActive);
AssertFalse(LOrder.IsCancelled);

// Exceptions: a method of the test class, passed with @
AssertException(EValidationException, @CreateWithEmptyName);

// Count
AssertEquals(3, LList.Count);
```

## Integration Test with In-Memory SQLite

```pascal
uses
  SysUtils, fpcunit, testregistry, sqldb, sqlite3conn;

type
  TCustomerRepositoryIntegrationTest = class(TTestCase)
  private
    FConnection: TSQLite3Connection;
    FTransaction: TSQLTransaction;
    FRepository: ICustomerRepository;
  protected
    procedure SetUp; override;
    procedure TearDown; override;
  end;

procedure TCustomerRepositoryIntegrationTest.SetUp;
begin
  FConnection := TSQLite3Connection.Create(nil);
  FTransaction := TSQLTransaction.Create(nil);
  FConnection.Transaction := FTransaction;
  FConnection.DatabaseName := ':memory:';
  FConnection.Open;

  // Create the schema
  FConnection.ExecuteDirect(
    'CREATE TABLE customers (' +
    '  id INTEGER PRIMARY KEY AUTOINCREMENT,' +
    '  name TEXT NOT NULL,' +
    '  cpf TEXT NOT NULL,' +
    '  email TEXT,' +
    '  status INTEGER DEFAULT 0' +
    ')'
  );
  FTransaction.Commit;

  FRepository := TCustomerRepository.Create(FConnection);
end;

procedure TCustomerRepositoryIntegrationTest.TearDown;
begin
  FRepository := nil; { release the repository before the connection }
  FConnection.Close;
  FTransaction.Free;
  FConnection.Free;
end;
```

## Testing Checklist

- [ ] Does the test name follow `MethodName_Scenario_ExpectedBehavior`?
- [ ] Are Setup and TearDown clean and free of side effects?
- [ ] Does the test check ONE thing?
- [ ] Are objects freed correctly in TearDown and in try/finally?
- [ ] Is the test class registered with `RegisterTest` in the `initialization` section?
- [ ] Is a mock repository used for Service tests?
- [ ] Is SQLite `:memory:` used for Repository integration tests?
- [ ] Does it test the happy path AND the error scenarios?
