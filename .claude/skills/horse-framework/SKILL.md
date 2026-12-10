---
name: "Horse Framework"
description: "Patterns for developing REST APIs with the Horse framework in FreePascal/Lazarus"
---

# Horse Framework — Skill

Use this skill when creating REST APIs with the **Horse** framework in FreePascal/Lazarus.

## When to Use

- When creating a new REST API project
- When adding routes and endpoints
- When implementing middleware (JWT, CORS, logging)
- When integrating Horse with SQLdb/Zeos

## About Horse

Horse is a minimalist, high-performance REST framework for FreePascal/Lazarus, inspired by Express.js (Node.js). It uses the middleware chain concept and is extremely simple to set up.

- **Repository:** [github.com/HashLoad/horse](https://github.com/HashLoad/horse)
- **Installation:** Boss (`boss install horse`) or manual

## Project Structure

```
src/
├── MyApp.lpr                          ← Main project
├── Controllers/
│   ├── MyApp.Controller.Customer.pas
│   ├── MyApp.Controller.Product.pas
│   └── MyApp.Controller.Health.pas
├── Middleware/
│   ├── MyApp.Middleware.Auth.pas
│   ├── MyApp.Middleware.Logger.pas
│   └── MyApp.Middleware.CORS.pas
├── Domain/
│   ├── MyApp.Domain.Customer.Entity.pas
│   └── MyApp.Domain.Customer.Repository.Intf.pas
├── Application/
│   └── MyApp.Application.Customer.Service.pas
├── Infrastructure/
│   └── MyApp.Infra.Customer.Repository.pas
└── Config/
    └── MyApp.Config.Server.pas
```

## Basic Server Configuration

Horse supports FreePascal/Lazarus with `{$mode delphi}`. In FPC, routes and middleware take **plain procedures** (no anonymous methods) and the third parameter is `ANext: TNextProc`.

```pascal
program MyApp;

{$mode delphi}{$H+}

uses
  {$IFDEF UNIX}
  cthreads,            // mandatory on Linux/macOS: Horse is multi-threaded
  {$ENDIF}
  SysUtils,
  Horse,
  Horse.Jhonson,       // JSON middleware (fpjson)
  Horse.CORS,          // CORS middleware
  Horse.HandleException,
  MyApp.Controller.Customer,
  MyApp.Controller.Health;

procedure OnListen;
begin
  Writeln('Server running on port 9000');
end;

begin
  THorse.Use(Jhonson);
  THorse.Use(CORS);
  THorse.Use(HandleException);

  // Register routes
  TCustomerController.RegisterRoutes;
  THealthController.RegisterRoutes;

  THorse.Listen(9000, OnListen);
end.
```

## Controller Pattern

```pascal
unit MyApp.Controller.Customer;

{$mode delphi}{$H+}

interface

uses
  Horse;

type
  TCustomerController = class
  public
    class procedure RegisterRoutes;
  private
    { Horse callbacks are plain procedures in FPC: class methods must be static }
    class procedure GetAll(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;
    class procedure GetById(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;
    class procedure Insert(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;
    class procedure Update(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;
    class procedure Delete(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;
  end;

implementation

uses
  SysUtils,
  fpjson,
  MyApp.Application.Customer.Service.Intf;

class procedure TCustomerController.RegisterRoutes;
begin
  THorse.Get('/api/customers', GetAll);
  THorse.Get('/api/customers/:id', GetById);
  THorse.Post('/api/customers', Insert);
  THorse.Put('/api/customers/:id', Update);
  THorse.Delete('/api/customers/:id', Delete);
end;

class procedure TCustomerController.GetAll(
  AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);
var
  LService: ICustomerService;
  LResult: TJSONArray;
begin
  LService := TServiceFactory.CreateCustomerService;
  LResult := LService.GetAllAsJSON;
  ARes.Send<TJSONArray>(LResult).Status(THTTPStatus.OK);
end;

class procedure TCustomerController.GetById(
  AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);
var
  LService: ICustomerService;
  LId: Integer;
  LResult: TJSONObject;
begin
  if not TryStrToInt(AReq.Params['id'], LId) then
  begin
    ARes.Send('Invalid id').Status(THTTPStatus.BadRequest);
    Exit;
  end;

  LService := TServiceFactory.CreateCustomerService;
  LResult := LService.GetByIdAsJSON(LId);
  if not Assigned(LResult) then
  begin
    ARes.Send('Customer not found').Status(THTTPStatus.NotFound);
    Exit;
  end;

  ARes.Send<TJSONObject>(LResult).Status(THTTPStatus.OK);
end;

class procedure TCustomerController.Insert(
  AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);
var
  LService: ICustomerService;
  LBody: TJSONObject;
begin
  LBody := AReq.Body<TJSONObject>; { parsed by the Jhonson middleware }
  LService := TServiceFactory.CreateCustomerService;

  try
    LService.CreateFromJSON(LBody);
    ARes.Send('Created').Status(THTTPStatus.Created);
  except
    on E: EValidationException do
      ARes.Send(E.Message).Status(THTTPStatus.BadRequest);
    on E: EBusinessRuleException do
      ARes.Send(E.Message).Status(THTTPStatus.Conflict);
  end;
end;

// ... Update and Delete follow the same pattern

end.
```

## Custom Middleware

```pascal
unit MyApp.Middleware.Auth;

{$mode delphi}{$H+}

interface

uses
  Horse;

procedure AuthMiddleware(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);

implementation

uses
  SysUtils;

procedure AuthMiddleware(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);
var
  LToken: string;
begin
  LToken := AReq.Headers['Authorization'];

  if LToken = '' then
  begin
    ARes.Send('Token not provided').Status(THTTPStatus.Unauthorized);
    Exit;
  end;

  // Validate the JWT token (or use the horse-jwt middleware)
  if not ValidateJWTToken(LToken) then
  begin
    ARes.Send('Invalid token').Status(THTTPStatus.Unauthorized);
    Exit;
  end;

  ANext; // continue to the next handler
end;

end.
```

## Logger Middleware

```pascal
unit MyApp.Middleware.Logger;

{$mode delphi}{$H+}

interface

uses
  Horse;

procedure LoggerMiddleware(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);

implementation

uses
  SysUtils,
  DateUtils;

procedure LoggerMiddleware(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc);
var
  LStartTime: TDateTime;
begin
  LStartTime := Now;
  Writeln(Format('[%s] %s %s',
    [FormatDateTime('hh:nn:ss', Now),
     AReq.RawWebRequest.Method,
     AReq.RawWebRequest.PathInfo]));

  ANext;

  Writeln(Format('[%s] Completed in %dms',
    [FormatDateTime('hh:nn:ss', Now),
     MilliSecondsBetween(Now, LStartTime)]));
end;

end.
```

## Conventions for Horse

| Aspect | Convention |
|---------|-----------|
| **URLs** | Kebab-case, plural: `/api/customers`, `/api/order-items` |
| **HTTP Methods** | GET (list/find), POST (create), PUT (update), DELETE (remove) |
| **Status** | 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 500 Internal |
| **Response** | Always JSON via the `Jhonson` middleware |
| **Controller** | `static` class methods with `RegisterRoutes` (plain procedures in FPC) |
| **Middleware** | Standalone procedures or `static` class methods, with `ANext: TNextProc` |
| **Parameters** | Path: `AReq.Params['id']`, Query: `AReq.Query['search']` |

## Complementary Horse Packages

| Package | Use | Boss Installation |
|--------|-----|-----------------|
| `horse-jhonson` | JSON middleware | `boss install horse-jhonson` |
| `horse-cors` | CORS | `boss install horse-cors` |
| `horse-jwt` | JWT authentication | `boss install horse-jwt` |
| `horse-basic-auth` | Basic Auth | `boss install horse-basic-auth` |
| `horse-handle-exception` | Error handler | `boss install horse-handle-exception` |
| `horse-octet-stream` | Upload/download | `boss install horse-octet-stream` |

## Checklist for Horse Projects

- [ ] `Jhonson` middleware registered for automatic JSON?
- [ ] `CORS` middleware registered?
- [ ] `HandleException` middleware for error handling?
- [ ] Routes follow RESTful conventions (plural, kebab-case)?
- [ ] Controllers use Services (no direct repository access)?
- [ ] Guard clauses in the handlers before the logic?
- [ ] Correct HTTP status codes in the responses?
- [ ] Units compiled with `{$mode delphi}{$H+}` and `cthreads` first in the program's `uses` on Unix?
- [ ] Integration tests with `TFPHTTPClient` (unit `fphttpclient`) simulating calls?
