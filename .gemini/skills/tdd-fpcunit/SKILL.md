---
name: FreePascal/Lazarus Test-Driven Development (TDD) and FPCUnit
description: Guidelines for how the AI must act and code when the user asks for TDD, unit tests, FPCUnit or fakes/mocks using Interfaces in FreePascal/Lazarus.
---

# Test-Driven Development (TDD) in FreePascal/Lazarus with FPCUnit

This skill sets the behavioral expectations for test-driven development (TDD) using the modern FreePascal/Lazarus ecosystem.

When operating under a TDD scope, the AI MUST ALWAYS prioritize the **Red-Green-Refactor** cycle. If the user asks for TDD, do NOT write the business implementation before writing the test that will fail.

## The Red-Green-Refactor Cycle (Interaction Rules)

1. **Red (Failing Test):** Start by declaring the skeleton of the target class/interface in the `interface` section just so it compiles. Then immediately write a complete FPCUnit Test Case calling the non-existent behavior or asserting an expected result. The test will logically fail.
2. **Green (Minimal Code):** Write the minimal, raw real implementation, just enough to make the test's `Assert` pass.
3. **Refactor (Cleanup):** Improve the code (Clean Code, removing duplication, optimizations) while making sure the test does not break.

## FPCUnit Best Practices

### Test Structure
- **Test Class:** The test case inherits from `TTestCase` (unit `fpcunit`) and is registered with `RegisterTest` (unit `testregistry`). FPCUnit does not use attributes such as `[TestFixture]`.
- **Test Methods:** Tests are parameterless methods declared in the `published` section.
- **SetUp and TearDown:** Override `SetUp` to instantiate the Classes and Fakes. Override `TearDown` to clean up instances that do not use ARC (Interfaces).
- **No Memory Leaks in Tests:** `TearDown` and Interface injection (ARC) are mandatory to keep the suite watertight.

### Test Method Naming
Embrace context conventions such as **Action_Condition_ExpectedResult**:
```pascal
published
  procedure ComputeDiscount_LoyalCustomer_ReturnsTenPercent;
```

### Specific Assertions
Replace manual boolean checks (`AssertTrue(A = B)`) with specific FPCUnit assertions:
- `AssertEquals(100.0, FInvoice.Total, 0.001)`
- `AssertNotNull(FCustomer)`
- `AssertException(EBusinessRuleException, @DoInvalidCall)` — `DoInvalidCall` is a method of the test class (FPC 3.2 has no anonymous methods)
- `AssertTrue(Pos('Error', LMessage) > 0)`

### Dependency Injection and Mocks (Test Doubles)
To isolate the class under test (SUT - System Under Test) from the infrastructure (Database, APIs, View), apply **Strict Dependency Inversion (DIP)** by injecting `Interfaces` into the SUT via the constructor.

Since FreePascal/Lazarus has no built-in Mocking Framework in the RTL, write local "Fake/Mock" Classes implementing the Interface to simulate the dependency inside the test's `implementation` section.

```pascal
// The Fake is created only in the test file
TFakeEmailService = class(TInterfacedObject, IEmailService)
public
  SentCount: Integer;
  procedure Send(const AMsg: string);
end;
```

## AntiPatterns the AI Must Avoid

1. ❌ Direct coupling to the database (`TSQLQuery`) in the class under test. Always abstract database access behind an `IRepository` and create a `TFakeRepository` for FPCUnit.
2. ❌ Testing the UI. Restrict FPCUnit's scope to the Domain Layer and Application Services.
3. ❌ Writing the whole class together with the tests. The user must be guided step by step in TDD. If the AI is required to provide everything, output the Tests first.
4. ❌ Swallowing Exceptions (`try..except on E: Exception do`) in methods under test, as this breaks `AssertException()`.
