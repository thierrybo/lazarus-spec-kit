---
name: "FreePascal/Lazarus SOLID Patterns"
description: "SOLID implementation patterns for FreePascal/Lazarus projects — Repository, Service, Factory, Strategy with constructor injection and interfaces"
---

# FreePascal/Lazarus SOLID Patterns — Skill

Use this skill when the user asks to create classes, services, repositories or any structure that follows the SOLID principles in FreePascal/Lazarus.

## When to Use

- When creating a new domain **entity**
- When creating a **repository** (data access)
- When creating a **service** (business logic)
- When implementing a **use case**
- When applying any design pattern (Factory, Strategy, Observer)

## Repository Pattern

### Repository Interface

```pascal
unit MyApp.Domain.Customer.Repository.Intf;

{$mode objfpc}{$H+}

interface

uses
  fgl,
  MyApp.Domain.Customer.Entity;

type
  /// <summary>
  ///   Generic list of customers (unit fgl). Use specialize, not TObjectList<T>.
  /// </summary>
  TCustomerList = specialize TFPGObjectList<TCustomer>;

  /// <summary>
  ///   Interface for customer read operations.
  /// </summary>
  ICustomerReadRepository = interface
    ['{A1B2C3D4-E5F6-7890-ABCD-EF1234567890}']
    function FindById(AId: Integer): TCustomer;
    function FindAll: TCustomerList;
    function FindByCpf(const ACpf: string): TCustomer;
  end;

  /// <summary>
  ///   Interface for customer write operations.
  /// </summary>
  ICustomerWriteRepository = interface
    ['{B2C3D4E5-F6A7-8901-BCDE-F12345678901}']
    procedure Insert(ACustomer: TCustomer);
    procedure Update(ACustomer: TCustomer);
    procedure Delete(AId: Integer);
  end;

  /// <summary>
  ///   Full repository interface combining read and write.
  /// </summary>
  ICustomerRepository = interface(ICustomerReadRepository)
    ['{C3D4E5F6-A7B8-9012-CDEF-123456789012}']
    procedure Insert(ACustomer: TCustomer);
    procedure Update(ACustomer: TCustomer);
    procedure Delete(AId: Integer);
  end;

implementation

end.
```

### Implementation with SQLdb

```pascal
unit MyApp.Infra.Customer.Repository;

{$mode objfpc}{$H+}

interface

uses
  SysUtils,
  sqldb,
  MyApp.Domain.Customer.Entity,
  MyApp.Domain.Customer.Repository.Intf;

type
  TCustomerRepository = class(TInterfacedObject, ICustomerRepository)
  private
    FConnection: TSQLConnection;
  public
    constructor Create(AConnection: TSQLConnection);

    { ICustomerReadRepository }
    function FindById(AId: Integer): TCustomer;
    function FindAll: TCustomerList;
    function FindByCpf(const ACpf: string): TCustomer;

    { ICustomerWriteRepository }
    procedure Insert(ACustomer: TCustomer);
    procedure Update(ACustomer: TCustomer);
    procedure Delete(AId: Integer);
  end;

implementation

constructor TCustomerRepository.Create(AConnection: TSQLConnection);
begin
  inherited Create;
  if not Assigned(AConnection) then
    raise EArgumentNilException.Create('AConnection cannot be nil');
  FConnection := AConnection;
end;

function TCustomerRepository.FindById(AId: Integer): TCustomer;
var
  LQuery: TSQLQuery;
begin
  Result := nil;
  LQuery := TSQLQuery.Create(nil);
  try
    LQuery.DataBase := FConnection; // uses the connection's default Transaction
    LQuery.SQL.Text := 'SELECT * FROM customers WHERE id = :id';
    LQuery.ParamByName('id').AsInteger := AId;
    LQuery.Open;

    if not LQuery.IsEmpty then
    begin
      Result := TCustomer.Create(LQuery.FieldByName('name').AsString);
      Result.Id := LQuery.FieldByName('id').AsInteger;
    end;
  finally
    LQuery.Free;
  end;
end;

// ... the other methods follow the same pattern
```

## Service Pattern

### Service Interface

```pascal
unit MyApp.Application.Customer.Service.Intf;

{$mode objfpc}{$H+}

interface

uses
  MyApp.Domain.Customer.Entity;

type
  ICustomerService = interface
    ['{D4E5F6A7-B8C9-0123-DEF0-234567890123}']
    function GetById(AId: Integer): TCustomer;
    procedure CreateCustomer(const AName: string; const ACpf: string);
    procedure UpdateCustomer(ACustomer: TCustomer);
    procedure DeleteCustomer(AId: Integer);
  end;

implementation

end.
```

### Service Implementation

```pascal
unit MyApp.Application.Customer.Service;

{$mode objfpc}{$H+}

interface

uses
  SysUtils,
  MyApp.Domain.Customer.Entity,
  MyApp.Domain.Customer.Repository.Intf,
  MyApp.Application.Customer.Service.Intf;

type
  /// <summary>
  ///   Customer service with validation and dependency orchestration.
  /// </summary>
  TCustomerService = class(TInterfacedObject, ICustomerService)
  private
    FRepository: ICustomerRepository;
    procedure ValidateCpf(const ACpf: string);
  public
    constructor Create(ARepository: ICustomerRepository);
    function GetById(AId: Integer): TCustomer;
    procedure CreateCustomer(const AName: string; const ACpf: string);
    procedure UpdateCustomer(ACustomer: TCustomer);
    procedure DeleteCustomer(AId: Integer);
  end;

implementation

constructor TCustomerService.Create(ARepository: ICustomerRepository);
begin
  inherited Create;
  if not Assigned(ARepository) then
    raise EArgumentNilException.Create('ARepository cannot be nil');
  FRepository := ARepository;
end;

function TCustomerService.GetById(AId: Integer): TCustomer;
begin
  Result := FRepository.FindById(AId);
  if not Assigned(Result) then
    raise EEntityNotFoundException.CreateFmt('Customer not found: %d', [AId]);
end;

procedure TCustomerService.CreateCustomer(const AName: string; const ACpf: string);
var
  LCustomer: TCustomer;
  LExisting: TCustomer;
begin
  ValidateCpf(ACpf);

  LExisting := FRepository.FindByCpf(ACpf);
  if Assigned(LExisting) then
    raise EBusinessRuleException.CreateFmt('CPF already registered: %s', [ACpf]);

  LCustomer := TCustomer.Create(AName);
  try
    LCustomer.Cpf := ACpf;
    FRepository.Insert(LCustomer);
  except
    LCustomer.Free;
    raise;
  end;
end;

procedure TCustomerService.ValidateCpf(const ACpf: string);
const
  CPF_LENGTH = 11;
begin
  if Trim(ACpf) = '' then
    raise EValidationException.Create('CPF cannot be empty');
  if Length(ACpf) <> CPF_LENGTH then
    raise EValidationException.CreateFmt('CPF must have %d digits', [CPF_LENGTH]);
end;

// ... other methods
```

## Factory Pattern

```pascal
unit MyApp.Infra.Factory;

{$mode objfpc}{$H+}

interface

uses
  sqldb,
  MyApp.Domain.Customer.Repository.Intf,
  MyApp.Application.Customer.Service.Intf;

type
  /// <summary>
  ///   Factory for creating service and repository instances.
  /// </summary>
  TServiceFactory = class
  public
    class function CreateCustomerRepository(AConnection: TSQLConnection): ICustomerRepository;
    class function CreateCustomerService(AConnection: TSQLConnection): ICustomerService;
  end;

implementation

uses
  MyApp.Infra.Customer.Repository,
  MyApp.Application.Customer.Service;

class function TServiceFactory.CreateCustomerRepository(AConnection: TSQLConnection): ICustomerRepository;
begin
  Result := TCustomerRepository.Create(AConnection);
end;

class function TServiceFactory.CreateCustomerService(AConnection: TSQLConnection): ICustomerService;
var
  LRepo: ICustomerRepository;
begin
  LRepo := CreateCustomerRepository(AConnection);
  Result := TCustomerService.Create(LRepo);
end;
```

## Strategy Pattern

```pascal
unit MyApp.Domain.Tax.Strategy;

{$mode objfpc}{$H+}

interface

type
  /// <summary>
  ///   Interface for tax calculation strategies.
  /// </summary>
  ITaxCalculator = interface
    ['{E5F6A7B8-C9D0-1234-EF01-345678901234}']
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

  TSimplesTaxCalculator = class(TInterfacedObject, ITaxCalculator)
  public
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

  TLucroPresumidoTaxCalculator = class(TInterfacedObject, ITaxCalculator)
  public
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

implementation

{ TSimplesTaxCalculator }

function TSimplesTaxCalculator.Calculate(ABaseValue: Currency): Currency;
const
  SIMPLES_RATE = 0.06;
begin
  Result := ABaseValue * SIMPLES_RATE;
end;

function TSimplesTaxCalculator.GetDescription: string;
begin
  Result := 'Simples Nacional (6%)';
end;

{ TLucroPresumidoTaxCalculator }

function TLucroPresumidoTaxCalculator.Calculate(ABaseValue: Currency): Currency;
const
  LUCRO_PRESUMIDO_RATE = 0.15;
begin
  Result := ABaseValue * LUCRO_PRESUMIDO_RATE;
end;

function TLucroPresumidoTaxCalculator.GetDescription: string;
begin
  Result := 'Lucro Presumido (15%)';
end;
```

## Checklist for New Implementations

When creating any new feature, check:

- [ ] Interface defined in the Domain?
- [ ] Implementation in the Infrastructure?
- [ ] Service in the Application with constructor injection?
- [ ] Factory method updated?
- [ ] Guard clauses at the start of methods?
- [ ] Try/finally for temporary objects?
- [ ] Names following the conventions (T, I, E, F, A, L)?
- [ ] XMLDoc on public methods?
- [ ] Methods ≤ 20 statements?
- [ ] No `with`, no global variables, no magic numbers?
