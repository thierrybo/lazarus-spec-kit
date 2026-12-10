---
description: Strict Test-Driven Development (TDD) with FPCUnit, naming conventions and dependency injection for isolation with fakes and mocks.
globs: *Test*.pas, *.pas
---

# FreePascal TDD and Unit Testing (FPCUnit)

- **Test-First (Red-Green-Refactor):** When implementing new rules under a "TDD" instruction, you MUST first structure the Test Case and its failing assertions (`Assert`), before designing the concrete business-logic algorithms.
- **Expressive Standard Naming:** Test method names must follow the semantic scope `Method_Scenario_Expectation`. Example: `procedure CalculateTax_EmptyOrder_ThrowsException;` declared in the `published` section.
- **Standard Framework:** Use `FPCUnit`. Always make test classes inherit from `TTestCase`, defining methods in the `published` section and setups in `SetUp` / `TearDown`.
- **Total Isolation (Fakes/Mocks):** NEVER write a unit test that involves direct coupling with a `TSQLConnection` Database, external APIs, Network or LCL/Forms. Everything external to the Service or Entity under test must be simulated in the test file in an isolated FAKE subclass implementing the dependency Interface (`IMyRepository`).
- **Exception Validation:** To prove domain Guard Clauses, call `AssertException()` with the expected `Exception` class and a method of the test class (`@MyMethod`). FPC 3.2 has no anonymous methods.
