---
description: "Threading patterns in FreePascal/Lazarus — TThread, Synchronize/Queue, TCriticalSection, thread-safety"
globs: ["**/*.pas"]
alwaysApply: false
---

# Threading & Multi-Threading — Cursor Rules

Use these rules when working with threads in FreePascal/Lazarus.

## Golden Rule

> **NEVER access visual components (LCL) from a secondary thread.**
> Use `TThread.Synchronize` (blocking) or `TThread.Queue` (non-blocking).

## Approaches Available in FPC

| Approach | When to Use |
|-----------|-------------|
| `TThread` (inheriting `Execute`) | Full control, long-running workers, servers |
| `TThread.Synchronize` | Update the UI in a blocking way |
| `TThread.Queue` | Update the UI in a non-blocking way (PREFER) |
| `TCriticalSection` | Classic critical section (Enter/Leave in finally) |
| `TThreadList` | Thread-safe list with LockList/UnlockList |
| `TEvent` | Signaling between threads (WaitFor/SetEvent) |
| `InterlockedIncrement`/`InterlockedDecrement` | Atomic operations on Integer |
| `TMultiReadExclusiveWriteSynchronizer` | Cache: many reads, few writes |

> **FPC Note:** Delphi's PPL primitives (`TTask`, `TParallel.For`, `IFuture`, `TInterlocked`, `TMonitor`, `TThreadedQueue`) do **NOT exist in FreePascal**. Use only `TThread`, `TCriticalSection`, `TEvent` and native atomic functions (`InterlockedIncrement`).

## Updating the UI from a Thread

```pascal
{ Queue: non-blocking (PREFER) }
TThread.Queue(nil, @AtualizarLabel);

{ Synchronize: blocking (when you need the result) }
TThread.Synchronize(nil, @AtualizarLabel);
```

## Thread with Inheritance (Recommended Pattern)

```pascal
type
  TDataLoaderThread = class(TThread)
  protected
    procedure Execute; override;
  end;

procedure TDataLoaderThread.Execute;
begin
  while not Terminated do
  begin
    // Process data
    DoWork;

    // Update the UI via Queue
    Queue(@NotificarProgresso);
  end;
end;
```

## Thread-Safety

```pascal
{ TCriticalSection — ALWAYS Leave in finally }
FLock.Enter;
try
  Inc(FSharedCounter);
finally
  FLock.Leave;
end;

{ InterlockedIncrement — Native FPC atomic operation }
InterlockedIncrement(FProcessed);
```

## Cancellation

```pascal
{ Via Terminated em TThread }
while not Terminated do
begin
  DoWork;
end;
```

## TEvent — Signaling between threads

```pascal
uses syncobjs;

FStopEvent := TEvent.Create(nil, True, False, '');

{ Thread: wait for the signal }
if FStopEvent.WaitFor(500) = wrSignaled then
  Break;

{ Main thread: signal stop }
FStopEvent.SetEvent;
```

## Threading Prohibitions in Lazarus

- ❌ Accessing the LCL directly from a secondary thread
- ❌ `Sleep()` in the main thread (freezes the UI!)
- ❌ `FreeOnTerminate := True` + `WaitFor` (crash!)
- ❌ Accessing shared variables without a lock
- ❌ Ignoring exceptions in threads (they are silent!)
- ❌ Nested locks acquired in different orders (deadlock!)
- ❌ `TCriticalSection.Leave` outside of `finally`
- ❌ Using `TTask`, `TParallel` or `IFuture` (they don't exist in FPC!)
