---
name: "Design Patterns GoF — FreePascal/Lazarus"
description: "Implementation of the 23 GoF (Gang of Four) patterns in Object Pascal / FreePascal/Lazarus with interfaces, TInterfacedObject and SOLID principles. Covers Creational, Structural and Behavioral patterns."
---

# GoF Design Patterns in FreePascal/Lazarus — Skill

Use this skill when the user asks to implement design patterns in FreePascal/Lazarus. Always apply it together with the naming conventions (T/I/E/F/A/L) and memory management (try..finally).

## When to Use

- Create a `Factory`, `Abstract Factory` or `Builder` to create complex objects
- Implement `Strategy` to vary algorithms (shipping cost, taxes, export)
- Use `Observer` for decoupled notifications (Domain Events)
- Apply `Command` for undo/redo, task queues or auditing
- Use `Decorator` to add responsibilities without inheritance
- Implement `Adapter` to integrate with legacy systems
- Use `Facade` to simplify complex subsystems (e.g. NFe issuing)
- Apply `Template Method` for algorithms with variations (reports, exports)
- Use `State` for behavior that changes with the object's state
- Use `Chain of Responsibility` for validation or processing pipelines

---

## 🏗️ Creational Patterns

### Singleton — Global Configuration

```pascal
unit MyApp.Infra.AppConfig;

{$mode objfpc}{$H+}

interface

type
  TAppConfig = class
  private
    FDatabaseUrl: string;
    FApiKey: string;
    class var FInstance: TAppConfig;
    constructor Create;
  public
    class function GetInstance: TAppConfig;
    class procedure ReleaseInstance;
    property DatabaseUrl: string read FDatabaseUrl write FDatabaseUrl;
    property ApiKey: string read FApiKey write FApiKey;
  end;

implementation

uses
  SysUtils;

constructor TAppConfig.Create;
begin
  inherited Create;
  FDatabaseUrl := 'localhost:5432/myapp';
end;

class function TAppConfig.GetInstance: TAppConfig;
begin
  if not Assigned(FInstance) then
    FInstance := TAppConfig.Create;
  Result := FInstance;
end;

class procedure TAppConfig.ReleaseInstance;
begin
  FreeAndNil(FInstance);
end;

initialization
finalization
  TAppConfig.ReleaseInstance;
end.
```

### Factory Method — Creation with Polymorphism

```pascal
unit MyApp.Domain.Report.Factory;

{$mode objfpc}{$H+}

interface

uses
  MyApp.Domain.Report.Intf;

type
  IReportExporter = interface
    ['{5E1C3FBA-7FBD-48E9-8974-6BEE9504134C}']
    procedure Export(const AData: TReportData; const AFilePath: string);
  end;

  // Factory Method — each subclass decides which exporter to create
  TReportExporterFactory = class abstract
  public
    function CreateExporter: IReportExporter; virtual; abstract;
    // Template Method using Factory Method
    procedure ExportReport(const AData: TReportData; const AFilePath: string);
  end;

  TPdfReportFactory = class(TReportExporterFactory)
    function CreateExporter: IReportExporter; override;
  end;

  TExcelReportFactory = class(TReportExporterFactory)
    function CreateExporter: IReportExporter; override;
  end;

implementation

procedure TReportExporterFactory.ExportReport(const AData: TReportData; const AFilePath: string);
var
  LExporter: IReportExporter;
begin
  LExporter := CreateExporter;
  LExporter.Export(AData, AFilePath);
end;
```

### Abstract Factory — Family of Related Objects

```pascal
unit MyApp.Infra.UI.Factory;

{$mode objfpc}{$H+}

interface

type
  IButton = interface ['{01B936CE-3F0C-4D59-B237-9EE2095C46BC}'] procedure Render; end;
  IInputField = interface ['{429D750D-7606-4D72-90EC-9E4F735BA0B0}'] procedure Render; end;
  IDialog = interface ['{6E58CEE4-C676-4F86-8394-66DFB2E78966}'] procedure Show(const AMsg: string); end;

  // Abstract Factory
  IUIComponentFactory = interface
    ['{E572FE61-D69E-4113-A4D2-92DAA749C1A9}']
    function CreateButton(const ACaption: string): IButton;
    function CreateInputField(const APlaceholder: string): IInputField;
    function CreateDialog: IDialog;
  end;

  TLCLComponentFactory = class(TInterfacedObject, IUIComponentFactory) // desktop (LCL)
    function CreateButton(const ACaption: string): IButton;
    function CreateInputField(const APlaceholder: string): IInputField;
    function CreateDialog: IDialog;
  end;

  TWebComponentFactory = class(TInterfacedObject, IUIComponentFactory) // web (e.g. IntraWeb)
    function CreateButton(const ACaption: string): IButton;
    function CreateInputField(const APlaceholder: string): IInputField;
    function CreateDialog: IDialog;
  end;
```

### Builder — Step-by-Step Construction

```pascal
unit MyApp.Infra.Query.Builder;

{$mode objfpc}{$H+}

interface

uses
  SysUtils,
  Classes;

type
  /// <summary>
  ///   Builder for fluent construction of parameterized SQL queries.
  /// </summary>
  TQueryBuilder = class
  private
    FSelect: string;
    FFrom: string;
    FWheres: TStringList;
    FOrderBy: string;
    FLimit: Integer;
  public
    constructor Create;
    destructor Destroy; override;

    function Select(const AFields: string): TQueryBuilder;
    function From(const ATable: string): TQueryBuilder;
    function Where(const ACondition: string): TQueryBuilder;
    function OrderBy(const AField: string; ADesc: Boolean = False): TQueryBuilder;
    function Limit(ACount: Integer): TQueryBuilder;
    function Build: string;
  end;

implementation

constructor TQueryBuilder.Create;
begin
  inherited Create;
  FWheres := TStringList.Create;
  FLimit := 0;
end;

destructor TQueryBuilder.Destroy;
begin
  FWheres.Free;
  inherited Destroy;
end;

function TQueryBuilder.Select(const AFields: string): TQueryBuilder;
begin
  FSelect := AFields;
  Result := Self;
end;

function TQueryBuilder.From(const ATable: string): TQueryBuilder;
begin
  FFrom := ATable;
  Result := Self;
end;

function TQueryBuilder.Where(const ACondition: string): TQueryBuilder;
begin
  FWheres.Add(ACondition);
  Result := Self;
end;

function TQueryBuilder.OrderBy(const AField: string; ADesc: Boolean): TQueryBuilder;
begin
  FOrderBy := AField;
  if ADesc then FOrderBy := FOrderBy + ' DESC';
  Result := Self;
end;

function TQueryBuilder.Limit(ACount: Integer): TQueryBuilder;
begin
  FLimit := ACount;
  Result := Self;
end;

function TQueryBuilder.Build: string;
var
  LSql: TStringBuilder;
  I: Integer;
begin
  LSql := TStringBuilder.Create;
  try
    LSql.Append('SELECT ').Append(FSelect);
    LSql.Append(' FROM ').Append(FFrom);
    for I := 0 to FWheres.Count - 1 do
    begin
      if I = 0 then
        LSql.Append(' WHERE ')
      else
        LSql.Append(' AND ');
      LSql.Append(FWheres[I]);
    end;
    if FOrderBy <> '' then
      LSql.Append(' ORDER BY ').Append(FOrderBy);
    if FLimit > 0 then
      LSql.Append(' LIMIT ').Append(IntToStr(FLimit));
    Result := LSql.ToString;
  finally
    LSql.Free;
  end;
end;
```

---

## 🔧 Structural Patterns

### Adapter — Legacy Integration

```pascal
unit MyApp.Infra.Payment.Adapter;

{$mode objfpc}{$H+}

interface

type
  // Legacy system — cannot be changed
  TLegacyPaymentGateway = class
    procedure ProcessarPagamento(AValor: Double; ACodigoCartao: string);
  end;

  // Interface expected by the modern domain
  IPaymentGateway = interface
    ['{3CE479EF-74F5-447E-8DB1-26DBE5B333CC}']
    procedure ProcessPayment(AAmount: Currency; const ACardToken: string);
  end;

  // Adapter: translates the new call into the legacy one
  TLegacyPaymentAdapter = class(TInterfacedObject, IPaymentGateway)
  private
    FLegacy: TLegacyPaymentGateway;
  public
    constructor Create(ALegacy: TLegacyPaymentGateway);
    destructor Destroy; override;
    procedure ProcessPayment(AAmount: Currency; const ACardToken: string);
  end;

implementation

uses
  SysUtils;

constructor TLegacyPaymentAdapter.Create(ALegacy: TLegacyPaymentGateway);
begin
  inherited Create;
  if not Assigned(ALegacy) then
    raise EArgumentNilException.Create('ALegacy gateway cannot be nil');
  FLegacy := ALegacy;
end;

destructor TLegacyPaymentAdapter.Destroy;
begin
  FLegacy.Free;  // The adapter owns the legacy object
  inherited Destroy;
end;

procedure TLegacyPaymentAdapter.ProcessPayment(AAmount: Currency; const ACardToken: string);
begin
  FLegacy.ProcessarPagamento(AAmount, ACardToken);
end;
```

### Decorator — Extension without Inheritance

```pascal
unit MyApp.Infra.Logger.Decorators;

{$mode objfpc}{$H+}

interface

type
  ILogger = interface
    ['{F5DA617B-2BDF-47F3-B3CA-5E2BD73A4575}']
    procedure Log(const ALevel, AMessage: string);
  end;

  TConsoleLogger = class(TInterfacedObject, ILogger)
    procedure Log(const ALevel, AMessage: string);
  end;

  // Decorator: adds a timestamp
  TTimestampDecorator = class(TInterfacedObject, ILogger)
  private
    FInner: ILogger;
  public
    constructor Create(AInner: ILogger);
    procedure Log(const ALevel, AMessage: string);
  end;

  // Decorator: filters by minimum level
  TLevelFilterDecorator = class(TInterfacedObject, ILogger)
  private
    FInner: ILogger;
    FMinLevel: string;
  public
    constructor Create(AInner: ILogger; const AMinLevel: string);
    procedure Log(const ALevel, AMessage: string);
  end;

implementation

uses
  SysUtils;

procedure TConsoleLogger.Log(const ALevel, AMessage: string);
begin
  Writeln(Format('[%s] %s', [ALevel, AMessage]));
end;

procedure TTimestampDecorator.Log(const ALevel, AMessage: string);
begin
  FInner.Log(ALevel, Format('%s | %s', [FormatDateTime('yyyy-mm-dd hh:nn:ss', Now), AMessage]));
end;

procedure TLevelFilterDecorator.Log(const ALevel, AMessage: string);
begin
  if ALevel >= FMinLevel then // Filters out DEBUG in production
    FInner.Log(ALevel, AMessage);
end;
```

### Facade — Simplifying Subsystems

```pascal
unit MyApp.Application.NFe.Facade;

{$mode objfpc}{$H+}

interface

uses
  MyApp.Domain.NFe.Entity,
  MyApp.Domain.NFe.Repository.Intf;

type
  /// <summary>
  ///   Facade that simplifies the complete NF-e issuing process,
  ///   hiding XML, digital signing and communication with SEFAZ.
  /// </summary>
  TNFeFacade = class
  private
    FXmlBuilder: TNFeXmlBuilder;
    FSigner: TDigitalSigner;
    FTransmitter: TSefazTransmitter;
    FRepository: INFeRepository;
    procedure GenerateXml(ANFe: TNFe);
    procedure SignXml(ANFe: TNFe);
    procedure TransmitToSefaz(ANFe: TNFe);
    procedure PersistResult(ANFe: TNFe);
  public
    constructor Create(ARepository: INFeRepository);
    destructor Destroy; override;
    /// <summary>Issues an NF-e: generates XML → signs → transmits → persists.</summary>
    procedure EmitirNFe(ANFe: TNFe);
    /// <summary>Cancels an already issued NF-e.</summary>
    procedure CancelarNFe(const AChaveAcesso: string; const AMotivo: string);
  end;
```

### Proxy — Access Control

```pascal
unit MyApp.Infra.Customer.Repository.Proxy;

{$mode objfpc}{$H+}

interface

uses
  MyApp.Domain.Customer.Entity,
  MyApp.Domain.Customer.Repository.Intf,
  MyApp.Domain.User.Entity;

type
  /// <summary>
  ///   Security proxy that checks permissions before delegating to the real repository.
  /// </summary>
  TSecureCustomerRepositoryProxy = class(TInterfacedObject, ICustomerRepository)
  private
    FReal: ICustomerRepository;
    FCurrentUser: TUser;
    procedure CheckPermission(const AAction: string);
  public
    constructor Create(AReal: ICustomerRepository; ACurrentUser: TUser);
    function FindById(AId: Integer): TCustomer;
    function FindAll: TCustomerList; { specialize TFPGObjectList<TCustomer> }
    procedure Insert(ACustomer: TCustomer);
    procedure Update(ACustomer: TCustomer);
    procedure Delete(AId: Integer);
  end;

implementation

procedure TSecureCustomerRepositoryProxy.CheckPermission(const AAction: string);
begin
  if not FCurrentUser.HasPermission(AAction) then
    raise EAuthorizationException.CreateFmt(
      'User "%s" does not have permission: %s', [FCurrentUser.Login, AAction]);
end;

procedure TSecureCustomerRepositoryProxy.Delete(AId: Integer);
begin
  CheckPermission('CUSTOMER_DELETE');
  FReal.Delete(AId);
end;
```

---

## 🎭 Behavioral Patterns

### Strategy — Varying Algorithms

```pascal
unit MyApp.Domain.Tax.Strategies;

{$mode objfpc}{$H+}

interface

type
  ITaxStrategy = interface
    ['{99D8A252-BE8D-47DD-91EB-A4C9BBDF4E5F}']
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

  TSimplesTaxStrategy = class(TInterfacedObject, ITaxStrategy)
  public
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

  TLucroPresumidoStrategy = class(TInterfacedObject, ITaxStrategy)
  public
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

  TIsencaoStrategy = class(TInterfacedObject, ITaxStrategy)
  public
    function Calculate(ABaseValue: Currency): Currency;
    function GetDescription: string;
  end;

implementation

const
  SIMPLES_RATE = 0.06;
  LUCRO_PRESUMIDO_RATE = 0.15;

function TSimplesTaxStrategy.Calculate(ABaseValue: Currency): Currency;
begin
  Result := ABaseValue * SIMPLES_RATE;
end;

function TSimplesTaxStrategy.GetDescription: string;
begin
  Result := 'Simples Nacional (6%)';
end;

function TIsencaoStrategy.Calculate(ABaseValue: Currency): Currency;
begin
  Result := 0;
end;

function TIsencaoStrategy.GetDescription: string;
begin
  Result := 'Tax exempt';
end;
```

### Observer — Domain Events

```pascal
unit MyApp.Domain.Order.Events;

{$mode objfpc}{$H+}

interface

uses
  fgl,
  MyApp.Domain.Order.Entity;

type
  IOrderEventObserver = interface
    ['{3FF8A3D8-9CAB-43EF-8520-9D6536AB0877}']
    procedure OnOrderPlaced(AOrder: TOrder);
    procedure OnOrderCancelled(AOrder: TOrder);
  end;

  TOrderEventObserverList = specialize TFPGInterfacedObjectList<IOrderEventObserver>;

  TOrderEventPublisher = class
  private
    FObservers: TOrderEventObserverList;
  public
    constructor Create;
    destructor Destroy; override;
    procedure Subscribe(AObserver: IOrderEventObserver);
    procedure Unsubscribe(AObserver: IOrderEventObserver);
    procedure NotifyOrderPlaced(AOrder: TOrder);
    procedure NotifyOrderCancelled(AOrder: TOrder);
  end;

  // Concrete observers
  TEmailOrderNotifier = class(TInterfacedObject, IOrderEventObserver)
    procedure OnOrderPlaced(AOrder: TOrder);    // sends confirmation by e-mail
    procedure OnOrderCancelled(AOrder: TOrder); // sends cancellation notice
  end;

  TStockReservationObserver = class(TInterfacedObject, IOrderEventObserver)
    procedure OnOrderPlaced(AOrder: TOrder);    // reserves stock
    procedure OnOrderCancelled(AOrder: TOrder); // releases stock
  end;

implementation

constructor TOrderEventPublisher.Create;
begin
  inherited Create;
  FObservers := TOrderEventObserverList.Create;
end;

destructor TOrderEventPublisher.Destroy;
begin
  FObservers.Free;
  inherited Destroy;
end;

procedure TOrderEventPublisher.NotifyOrderPlaced(AOrder: TOrder);
var
  LObserver: IOrderEventObserver;
begin
  for LObserver in FObservers do
    LObserver.OnOrderPlaced(AOrder);
end;
```

### Command — Encapsulated Actions

```pascal
unit MyApp.Application.Commands;

{$mode objfpc}{$H+}

interface

uses
  Generics.Collections, { TStack<T> — FPC 3.2+ }
  MyApp.Domain.Customer.Entity,
  MyApp.Domain.Customer.Repository.Intf;

type
  ICommand = interface
    ['{093DAB04-613F-46BE-A45F-9A8199134CF6}']
    procedure Execute;
    procedure Undo;
    function GetDescription: string;
  end;

  TCommandStack = specialize TStack<ICommand>;

  TCreateCustomerCommand = class(TInterfacedObject, ICommand)
  private
    FRepository: ICustomerRepository;
    FCustomerData: TCustomerDTO;
    FCreatedId: Integer;
  public
    constructor Create(ARepository: ICustomerRepository; AData: TCustomerDTO);
    procedure Execute;
    procedure Undo;
    function GetDescription: string;
  end;

  TDeleteCustomerCommand = class(TInterfacedObject, ICommand)
  private
    FRepository: ICustomerRepository;
    FCustomerId: Integer;
    FBackup: TCustomer;
  public
    constructor Create(ARepository: ICustomerRepository; ACustomerId: Integer);
    destructor Destroy; override;
    procedure Execute;
    procedure Undo;
    function GetDescription: string;
  end;

  // Command history (for Undo/Redo)
  TCommandHistory = class
  private
    FHistory: TCommandStack;
    FRedoStack: TCommandStack;
  public
    constructor Create;
    destructor Destroy; override;
    procedure Execute(ACommand: ICommand);
    procedure Undo;
    procedure Redo;
    function CanUndo: Boolean;
    function CanRedo: Boolean;
  end;
```

### Template Method — Algorithm Skeleton

```pascal
unit MyApp.Application.Report.Generator;

{$mode objfpc}{$H+}

interface

type
  TReportData = record
    Title: string;
    StartDate: TDate;
    EndDate: TDate;
  end;

  /// <summary>
  ///   Abstract base that defines the skeleton of the report generation algorithm.
  ///   Subclasses implement the variable steps.
  /// </summary>
  TReportGenerator = class abstract
  protected
    FData: TReportData;
    procedure LoadData; virtual; abstract;
    procedure ValidateData; virtual;           // hook with a default implementation
    procedure ProcessData; virtual; abstract;
    procedure FormatOutput; virtual; abstract;
    procedure SaveOutput(const APath: string); virtual; abstract;
    procedure SendNotification; virtual;       // optional hook — default: noop
  public
    // Template Method — cannot be overridden (final)
    procedure Generate(AData: TReportData; const ASavePath: string);
  end;

  TSalesReportGenerator = class(TReportGenerator)
  protected
    procedure LoadData; override;
    procedure ProcessData; override;
    procedure FormatOutput; override;
    procedure SaveOutput(const APath: string); override;
    procedure SendNotification; override;
  end;

implementation

uses
  SysUtils;

procedure TReportGenerator.Generate(AData: TReportData; const ASavePath: string);
begin
  FData := AData;
  LoadData;
  ValidateData;
  ProcessData;
  FormatOutput;
  SaveOutput(ASavePath);
  SendNotification;
end;

procedure TReportGenerator.ValidateData;
begin
  if Trim(FData.Title) = '' then
    raise EValidationException.Create('Report title cannot be empty');
  if FData.StartDate > FData.EndDate then
    raise EValidationException.Create('StartDate must be before EndDate');
end;

procedure TReportGenerator.SendNotification;
begin
  // Default hook: empty. Subclasses can override it to send an e-mail, etc.
end;
```

### Chain of Responsibility — Validation Pipeline

```pascal
unit MyApp.Application.Validation.Chain;

{$mode objfpc}{$H+}
{$modeswitch advancedrecords} { methods in records }

interface

uses
  MyApp.Domain.Customer.Entity;

type
  TValidationResult = record
    IsValid: Boolean;
    ErrorMessage: string;
    class function Ok: TValidationResult; static;
    class function Fail(const AMessage: string): TValidationResult; static;
  end;

  IValidationHandler = interface
    ['{92184DDE-21CA-445B-A41C-731D4BC815DF}']
    procedure SetNext(AHandler: IValidationHandler);
    function Validate(ACustomer: TCustomer): TValidationResult;
  end;

  TBaseValidationHandler = class(TInterfacedObject, IValidationHandler)
  private
    FNext: IValidationHandler;
  public
    procedure SetNext(AHandler: IValidationHandler);
    function Validate(ACustomer: TCustomer): TValidationResult; virtual;
  end;

  TNameValidationHandler = class(TBaseValidationHandler)
    function Validate(ACustomer: TCustomer): TValidationResult; override;
  end;

  TCpfValidationHandler = class(TBaseValidationHandler)
    function Validate(ACustomer: TCustomer): TValidationResult; override;
  end;

  TEmailValidationHandler = class(TBaseValidationHandler)
    function Validate(ACustomer: TCustomer): TValidationResult; override;
  end;

implementation

uses
  SysUtils;

function TBaseValidationHandler.Validate(ACustomer: TCustomer): TValidationResult;
begin
  // Delegates to the next handler, if any
  if Assigned(FNext) then
    Result := FNext.Validate(ACustomer)
  else
    Result := TValidationResult.Ok;
end;

function TNameValidationHandler.Validate(ACustomer: TCustomer): TValidationResult;
begin
  if Trim(ACustomer.Name) = '' then
    Exit(TValidationResult.Fail('Name is required'));
  if Length(ACustomer.Name) < 3 then
    Exit(TValidationResult.Fail('Name must have at least 3 characters'));
  Result := inherited Validate(ACustomer);  // continue the chain
end;
```

### State — Behavior by State

```pascal
unit MyApp.Domain.Order.States;

{$mode objfpc}{$H+}

interface

uses
  MyApp.Domain.Order.Entity;

type
  IOrderState = interface
    ['{455E764E-96B8-48C1-B562-792A3439C3A9}']
    procedure Confirm(AOrder: TOrder);
    procedure Ship(AOrder: TOrder);
    procedure Deliver(AOrder: TOrder);
    procedure Cancel(AOrder: TOrder);
    function GetStatusDescription: string;
  end;

  // State: New (awaiting confirmation)
  TNewOrderState = class(TInterfacedObject, IOrderState)
  public
    procedure Confirm(AOrder: TOrder);
    procedure Ship(AOrder: TOrder);   // raises EInvalidOperationException
    procedure Deliver(AOrder: TOrder);
    procedure Cancel(AOrder: TOrder);
    function GetStatusDescription: string;
  end;

  // State: Confirmed (awaiting shipment)
  TConfirmedOrderState = class(TInterfacedObject, IOrderState)
  public
    procedure Confirm(AOrder: TOrder);  // raises EInvalidOperationException
    procedure Ship(AOrder: TOrder);
    procedure Deliver(AOrder: TOrder);
    procedure Cancel(AOrder: TOrder);
    function GetStatusDescription: string;
  end;

  // State: In transit
  TShippedOrderState = class(TInterfacedObject, IOrderState)
  public
    procedure Confirm(AOrder: TOrder);
    procedure Ship(AOrder: TOrder);
    procedure Deliver(AOrder: TOrder);
    procedure Cancel(AOrder: TOrder);  // requires a call to the carrier
    function GetStatusDescription: string;
  end;

implementation

uses
  SysUtils;

procedure TNewOrderState.Confirm(AOrder: TOrder);
begin
  AOrder.ConfirmedAt := Now;
  AOrder.SetState(TConfirmedOrderState.Create);  // transition
end;

procedure TNewOrderState.Ship(AOrder: TOrder);
begin
  raise EInvalidOperationException.Create('Order not confirmed yet. Confirm it before shipping.');
end;

function TNewOrderState.GetStatusDescription: string;
begin
  Result := 'New — awaiting confirmation';
end;
```

---

## 📌 Guide to Choosing the Right Pattern

| Need | Pattern |
|---|---|
| Create objects with varying types | Factory Method / Abstract Factory |
| Build complex objects step by step | Builder |
| Guarantee a single global instance | Singleton |
| Copy objects | Prototype |
| Adapt an incompatible interface | Adapter |
| Add responsibilities dynamically | Decorator |
| Simplify a complex system | Facade |
| Control access to an object | Proxy |
| Compose objects into a tree structure | Composite |
| Vary an algorithm without changing the context | Strategy |
| Notify multiple objects about changes | Observer |
| Encapsulate actions with undo/redo | Command |
| Algorithm with variations | Template Method |
| Pass a request along a chain of handlers | Chain of Responsibility |
| Behavior that changes with state | State |

## ✅ Final Checklist

- [ ] Every dependency injected via the constructor (DIP)
- [ ] Every interface implementation uses `TInterfacedObject` (ARC)
- [ ] No `.Create` without `try..finally` (except for ARC interfaces)
- [ ] Each class has a single responsibility (SRP)
- [ ] FPCUnit tests cover each pattern with Fakes/Stubs
- [ ] XMLDoc in English on public methods
- [ ] Prefixes: `T` class, `I` interface, `E` exception, `F` field, `A` param, `L` local
