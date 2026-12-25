# Tasks: [Feature Name]

## Legend

- `[ ]` — Pending
- `[/]` — In progress
- `[x]` — Done

## 1. Domain Layer

- [ ] Create entity `T[Name]` in `*.Domain.[X].Entity.pas`
  - [ ] Define properties and domain validations
  - [ ] Create enum `T[Name]Status` or related types
  - [ ] Document key properties

- [ ] Create contract interface `I[Name]Repository` in `*.Domain.[X].Repository.Intf.pas`
  - [ ] Declare standard CRUD methods (FindById, FindAll, Insert, Update, Delete)
  - [ ] Include specific queries required by the engine

## 2. Application Layer

- [ ] Create service interface `I[Name]Service` in `*.Application.[X].Service.Intf.pas`
  - [ ] Map the UI-shielded signatures

- [ ] Create concrete service `T[Name]Service` in `*.Application.[X].Service.pas`
  - [ ] Mandatory Constructor Injection with a dependency on `I[Name]Repository`
  - [ ] Implement isolated business validations
  - [ ] Focused guard clauses
  - [ ] Blocks ≤ 20 statements (Clean Code)

## 3. Infrastructure Layer

- [ ] Create repository `T[Name]Repository` in `*.Infra.[X].Repository.pas`
  - [ ] Code the `I[Name]Repository` implementation targeting SQLdb / ZeosLib
  - [ ] Protect native temporary Queries (`TSQLQuery`/`TZQuery`) with Try/Finally in local use
  - [ ] Parameterize SQL strings, 100% shielded against SQL Injection, never concatenating strings

- [ ] Update the Factory registration in `*.Infra.Factory.pas`
  - [ ] Configure the `Create[Name]Repository` method
  - [ ] Configure natural injection in `Create[Name]Service`

- [ ] Database Setup
  - [ ] Prepare the migration
  - [ ] Run it against the dev schema

## 4. Presentation Layer

- [ ] Create the LCL Form for the List `Tfrm[Name]List` in `*.Presentation.[X].List.pas`
  - [ ] PageControl and tab navigation
  - [ ] Formatted display in a native DBGrid or custom StringGrid
  - [ ] Base LCL state-flow buttons

- [ ] Create the LCL Form for Editing (CRUD) `Tfrm[Name]Edit` in `*.Presentation.[X].Edit.pas`
  - [ ] Bind logic purely to the Service response via Interface
  - [ ] Lock persistence through the base Form events
  - [ ] Report errors separately through typed Exception blocks

## 5. Tests

- [ ] Initialize the FPCUnit unit test suite in the corresponding Tests project
  - [ ] Validate default behavior (happy path)
  - [ ] Validate the behavior of exceptions raised by the domain Service
  - [ ] Catch Memory Leaks in the LCL TestRunner Suite

- [ ] Infrastructure Mock
  - [ ] Fake Repository implementing `I[Name]Repository` for the tests

## 6. Final Review

- [ ] Register access to the new form
  - [ ] Code review focused on LCL independence
  - [ ] Commit and Push to finalize the Spec
