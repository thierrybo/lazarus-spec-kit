---
description: "Horse REST API patterns — routes, middleware, controllers, JSON responses"
globs: ["**/*.pas"]
alwaysApply: false
---

# Horse Framework — Cursor Rules

Use these rules when developing REST APIs with the Horse framework.

## Controller Structure

- A controller is a class with `class procedure RegisterRoutes`
- Each handler: `class procedure Name(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;`
- In FPC, Horse callbacks are plain procedures: class methods used as handlers must be `static`
- Units that use Horse are compiled with `{$mode delphi}{$H+}`
- Controllers do NOT access the database directly — they delegate to Services

## Route Conventions

| Verb | Route | Handler | Status |
|-------|------|---------|--------|
| GET | `/api/customers` | `GetAll` | 200 |
| GET | `/api/customers/:id` | `GetById` | 200 / 404 |
| POST | `/api/customers` | `Insert` | 201 |
| PUT | `/api/customers/:id` | `Update` | 200 |
| DELETE | `/api/customers/:id` | `Delete` | 204 |

## Mandatory Middleware

```pascal
THorse.Use(Jhonson);           // Automatic JSON
THorse.Use(CORS);              // Cross-Origin
THorse.Use(HandleException);   // Error handler global
```

## Response Patterns

```pascal
// Success with JSON
ARes.Send<TJSONObject>(LResult).Status(THTTPStatus.OK);

// Creation
ARes.Send('Created').Status(THTTPStatus.Created);

// Not found
ARes.Send('Not found').Status(THTTPStatus.NotFound);

// Validation error
ARes.Send(E.Message).Status(THTTPStatus.BadRequest);
```

## Prohibitions in Horse

- ❌ Accessing `TSQLConnection` directly in the controller
- ❌ Business logic in the handler
- ❌ Routes without error handling
- ❌ Concatenating SQL in the controller
- ❌ Ignoring HTTP status
