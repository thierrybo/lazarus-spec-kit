---
description: "ACBr Project - Best practices, prefixes, dependency injection and isolation of fiscal components"
globs: ["**/*.pas", "**/*.lfm"]
alwaysApply: false
---

# ACBr Project — Cursor Rules

Use these rules when working with components of the **ACBr Project** suite (Brazilian Commercial Automation) in FreePascal/Lazarus applications.

## Isolation and Patterns (SOLID)

- ❌ **Do not instantiate or couple ACBr components directly in UI forms** (e.g. placing a `TACBrNFe` inside `TfrmEmissao.lfm`).
- ✅ **Create abstractions or Service classes** (e.g. `TNFeService`) in Domain/Infra Modules that encapsulate `TACBrNFe`.
- The form should only call an interface, for example: `INFeService.Emitir(Nota)`.

## Memory Management

- ACBr components created dynamically in Services must **always** be released properly (Try/Finally or created as Children of DataModules held via injection).
  
```pascal
// Example of encapsulated dynamic creation
var
  LAcbrNFe: TACBrNFe;
begin
  LAcbrNFe := TACBrNFe.Create(nil);
  try
    // Configuration and usage
    LAcbrNFe.Configuracoes.Certificados.NumeroSerie := 'XYZ';
  finally
    LAcbrNFe.Free;
  end;
end;
```

## Dynamic Configuration

- Avoid reading `.ini` files via the UI. Load the configuration through a system configuration layer (`IConfiguration`) and inject it into the service that encapsulates ACBr.

## Error Handling and Return Values

- Catch ACBr-specific exceptions when possible.
- Convert long component return values (e.g. status, rejection reasons) into application Object Results/Records instead of tying the application to the component's natural string formatting.

## Prefix Conventions (UI/Design Time)

If you need to drop the component or instantiate it at runtime, follow these naming conventions:
- **TACBrNFe:** `acbrNFe`
- **TACBrCTe:** `acbrCTe`
- **TACBrBoleto:** `acbrBoleto`
- **TACBrTEFD:** `acbrTef`
- **TACBrPosPrinter:** `acbrPosPrinter`
- **TACBrECF:** `acbrEcf`
- **TACBrCEP:** `acbrCep`
