---
name: ACBr Project Patterns
description: Architectural, dependency injection and UI patterns for the ACBr Project ecosystem (Brazilian Commercial Automation) in FreePascal/Lazarus.
---

# Patterns for the ACBr Project

The **ACBr Project** is vital for issuing NFe, CTe, NFCe, SAT, TEF and for controlling scales and fiscal/non-fiscal printers in Brazil. It contains fantastic components, but because of its legacy and history of strong LCL coupling carried over by long-time developers, the best practices below ensure maintainability during modernization.

## 1. Golden Rule: No Strong Visual Coupling

Do not instantiate `TACBrNFe`, `TACBrCTe`, `TACBrPosPrinter`, etc. components directly in the interface's View Forms (`.dfm`/`.LCL`). This breaks clean architecture and MVC, and makes unit testing immensely harder.

### What to Do?

Create Service "Wrapper" classes or Infrastructure Repositories that inject (via constructor or Service Locator) the system configuration into the Fiscal Engine.

```pascal
type
  INFeEmissor = interface
    ['{GUID}']
    function EmitirNota(ANota: TBaseNFeModel): TEmissionResult;
  end;

  TNFeEmissorACBr = class(TInterfacedObject, INFeEmissor)
  private
    FAcbrNFe: TACBrNFe;
    FConfig: IAppConfig;
    procedure ConfigureComponent;
  public
    constructor Create(AConfig: IAppConfig);
    destructor Destroy; override;
    function EmitirNota(ANota: TBaseNFeModel): TEmissionResult;
  end;
```

## 2. Abstracting Signing and Cryptography Libraries (OpenSSL vs WinCrypt)

It is a documented best practice to also isolate the libraries for each OS version if the project is cross-platform or supports VMs (e.g. Linux Docker vs Windows).
Configure this *Always via code*, dynamically, inside the wrapper referenced in Section 1, never fixed at design time, using `LAcbrNFe.Configuracoes.Geral.SSLLib := libWinCrypt;` (or OpenSSL).

## 3. Handling Callbacks and Events (e.g. TEF)

ACBrTEFD relies heavily on LCL events (OnExibeMensagem, OnAguardaDigitacao). Implement them by sending native bus events or by defining a generic UI "Handler" injected into the class, so that the component code stays in the Business / Gateway Layer, delegating only the "Draw on Screen" part to specific interfaces that can be replaced in Headless / REST API scenarios.

```pascal
  ITefPresentationHandler = interface
    procedure ShowTefMessage(const Msg: string);
    procedure ClearTefMessage;
  end;
```

## 4. Dynamic Memory Management

If you instantiate sub-function components (e.g. ACBrCEP) dynamically, avoid memory leaks.

```pascal
function RetrieveAddress(const AZipCode: string): TAddressResponse;
var
  LCepComponent: TACBrCEP;
begin
  LCepComponent := TACBrCEP.Create(nil);
  try
    LCepComponent.WebService := wsViaCep;
    // Performs the logic
    LCepComponent.BuscarPorCEP(AZipCode);
    Result := MapToResponse(LCepComponent.Enderecos[0]);
  finally
    LCepComponent.Free;
  end;
end;
```

## 5. Component Prefixes

When dealing with design-time components in `DataModules` created to simplify event handling, use these mappings:

| ACBr Component | Description | Typical Prefix |
|-----------------|-----------|----------------|
| `TACBrNFe` | Electronic Invoice (NF-e) | `acbrNfe` |
| `TACBrNFCe`| Consumer Invoice | `acbrNfce` |
| `TACBrCTe` | Electronic Bill of Lading | `acbrCte` |
| `TACBrBoleto`| Boletos (bank slips) | `acbrBoleto` |
| `TACBrTEFD`| TEF | `acbrTef` |
| `TACBrPosPrinter`| Printers (EscPOS) | `acbrPosPrinter`|
| `TACBrSAT` | SAT CF-e Device | `acbrSat` |
