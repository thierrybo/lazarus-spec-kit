---
name: "Threading & Multi-Threading"
description: "Threading patterns in FreePascal/Lazarus — TThread, Synchronize, Queue, TCriticalSection, TEvent, thread-safety, Producer-Consumer and cancellation"
---

# Threading & Multi-Threading — Skill

Use this skill when working with threads and asynchronous tasks in FreePascal/Lazarus projects.

## When to Use

- When running long operations without blocking the UI (LCL)
- When creating servers/workers that process concurrent requests
- When synchronizing access to shared resources
- When implementing graceful thread cancellation

## Golden Rule of Threading in Lazarus

> **NEVER access visual components (LCL) directly from a secondary thread.**
> Use `TThread.Synchronize` or `TThread.Queue` to update the UI.

## FPC vs Delphi Incompatibilities

> **IMPORTANT:** The following Delphi primitives do **NOT exist** in FreePascal:
> - `TTask`, `TTask.Run` (PPL)
> - `TParallel.For` (PPL)
> - `IFuture<T>`, `TFuture<T>` (PPL)
> - `TInterlocked` (static class)
> - `TMonitor` (native object lock)
> - `TThreadedQueue<T>` (thread-safe generic queue)
> - `TThread.CreateAnonymousThread` (anonymous methods in threads)
> - `TThread.Current.CheckTerminated`
> - `TThread.NameThreadForDebugging`
>
> Use only `TThread`, `TCriticalSection`, `TEvent`, `TThreadList`,
> `TMultiReadExclusiveWriteSynchronizer` and native atomic functions
> (`InterlockedIncrement`, `InterlockedDecrement`, `InterlockedExchange`).

## Approaches Available in FPC

| Approach | When to Use | Complexity |
|-----------|-------------|--------------|
| `TThread` (inheritance) | Full control, long-running workers | Medium |
| `TThread.Synchronize` | Update the UI (blocking) | Low |
| `TThread.Queue` | Update the UI (non-blocking, PREFER) | Low |
| `TCriticalSection` | Mutual exclusion section (Enter/Leave) | Low |
| `TThreadList` | Thread-safe list with LockList/UnlockList | Low |
| `TEvent` | Signaling between threads (WaitFor/SetEvent) | Medium |
| `TMultiReadExclusiveWriteSynchronizer` | Cache: many reads, few writes | Medium |

## TThread — Main Pattern in FPC

### Thread with Inheritance (Recommended for Workers)

```pascal
uses
  Classes, SysUtils;

type
  /// <summary>
  ///   Worker thread for background processing.
  ///   Demonstrates TThread inheritance with cancellation via Terminated.
  /// </summary>
  TDataProcessorThread = class(TThread)
  private
    FProgressCurrent: Integer;
    FProgressTotal: Integer;
    FErrorMsg: string;
    procedure DoUpdateProgress;
    procedure DoShowError;
  protected
    procedure Execute; override;
  public
    constructor Create;
  end;

constructor TDataProcessorThread.Create;
begin
  inherited Create(True);   // Create suspended
  FreeOnTerminate := True;  // Auto-frees when it finishes
end;

procedure TDataProcessorThread.Execute;
var
  I: Integer;
begin
  FProgressTotal := 100;
  try
    for I := 0 to FProgressTotal - 1 do
    begin
      { Check for cancellation on each iteration }
      if Terminated then
        Exit;

      { Process item }
      ProcessItem(I);
      FProgressCurrent := I + 1;

      { Update the UI via Queue (non-blocking) }
      Queue(@DoUpdateProgress);
    end;
  except
    on E: Exception do
    begin
      FErrorMsg := E.Message;
      Queue(@DoShowError);
    end;
  end;
end;

procedure TDataProcessorThread.DoUpdateProgress;
begin
  // Accesses the LCL safely here (runs in the main thread)
  frmMain.pbrProgress.Max := FProgressTotal;
  frmMain.pbrProgress.Position := FProgressCurrent;
end;

procedure TDataProcessorThread.DoShowError;
begin
  ShowMessage('Error: ' + FErrorMsg);
end;
```

### Using the Dedicated Thread

```pascal
procedure TfrmMain.btnProcessClick(Sender: TObject);
var
  LThread: TDataProcessorThread;
begin
  LThread := TDataProcessorThread.Create;
  LThread.Start;
end;

procedure TfrmMain.btnCancelClick(Sender: TObject);
begin
  { Request graceful cancellation }
  if Assigned(FCurrentThread) then
    FCurrentThread.Terminate;
end;
```

## Synchronize vs Queue

| Method | Behavior | When to Use |
|--------|--------------|-------------|
| `TThread.Synchronize` | **Blocking** — waits for the main thread to process it | When you need the result from the UI |
| `TThread.Queue` | **Non-blocking** — queues it and continues | Progress, logs, visual updates |

```pascal
{ Synchronize: BLOCKS the thread until the main thread processes it }
Synchronize(@DoUpdateUI);
// The thread only continues HERE after the main thread has run it

{ Queue: does NOT BLOCK — queues it and continues immediately }
Queue(@DoUpdateUI);
// The thread continues IMMEDIATELY without waiting
```

> **Recommendation:** Prefer `Queue` whenever possible. Use `Synchronize` only when you need a result from the UI back in the thread.

## Thread-Safety — Protecting Resources

### TCriticalSection (unit `syncobjs`)

```pascal
uses
  syncobjs;

type
  TThreadSafeCounter = class
  private
    FCount: Integer;
    FLock: TCriticalSection;
  public
    constructor Create;
    destructor Destroy; override;
    procedure Increment;
    function GetValue: Integer;
  end;

constructor TThreadSafeCounter.Create;
begin
  inherited;
  FLock := TCriticalSection.Create;
  FCount := 0;
end;

destructor TThreadSafeCounter.Destroy;
begin
  FLock.Free;
  inherited;
end;

procedure TThreadSafeCounter.Increment;
begin
  FLock.Enter;
  try
    Inc(FCount);
  finally
    FLock.Leave;  // ALWAYS in the finally!
  end;
end;

function TThreadSafeCounter.GetValue: Integer;
begin
  FLock.Enter;
  try
    Result := FCount;
  finally
    FLock.Leave;
  end;
end;
```

### Native FPC Atomic Operations

```pascal
{ InterlockedIncrement — native atomic operation }
InterlockedIncrement(FProcessedCount);
InterlockedDecrement(FPendingCount);

{ InterlockedExchange — atomic swap }
InterlockedExchange(FOldValue, LNewValue);

{ InterlockedCompareExchange — compare-and-swap }
InterlockedCompareExchange(FTarget, LNewVal, LExpectedVal);
```

> **Note:** In FPC these are free functions (`InterlockedIncrement`), not class methods (`TInterlocked.Increment`) as in Delphi.

### TThreadList (Thread-Safe List)

```pascal
var
  FSharedList: TThreadList;

{ Thread A: add }
LList := FSharedList.LockList;
try
  LList.Add(LItem);
finally
  FSharedList.UnlockList;
end;

{ Thread B: read }
LList := FSharedList.LockList;
try
  for I := 0 to LList.Count - 1 do
    ProcessItem(LList[I]);
finally
  FSharedList.UnlockList;
end;
```

### TMultiReadExclusiveWriteSynchronizer (MREWS)

```pascal
type
  TThreadSafeCache = class
  private
    FData: TStringList;
    FLock: TMultiReadExclusiveWriteSynchronizer;
  public
    constructor Create;
    destructor Destroy; override;
    function TryGet(const AKey: string; out AValue: string): Boolean;
    procedure Put(const AKey, AValue: string);
  end;

function TThreadSafeCache.TryGet(const AKey: string; out AValue: string): Boolean;
var
  LIdx: Integer;
begin
  FLock.BeginRead;  // Multiple threads can read simultaneously
  try
    LIdx := FData.IndexOfName(AKey);
    Result := LIdx >= 0;
    if Result then
      AValue := FData.ValueFromIndex[LIdx];
  finally
    FLock.EndRead;
  end;
end;

procedure TThreadSafeCache.Put(const AKey, AValue: string);
begin
  FLock.BeginWrite;  // Only one thread can write at a time
  try
    FData.Values[AKey] := AValue;
  finally
    FLock.EndWrite;
  end;
end;
```

## Events and Signaling

### TEvent

```pascal
uses
  syncobjs;

var
  FStopEvent: TEvent;

{ Create }
FStopEvent := TEvent.Create(nil, True, False, ''); // Manual reset, initially unsignaled

{ Thread: wait for the signal }
procedure TWorkerThread.Execute;
begin
  while not Terminated do
  begin
    { Wait up to 500ms for a stop signal }
    if FStopEvent.WaitFor(500) = wrSignaled then
      Break;

    { Do the work }
    DoWork;
  end;
end;

{ Main thread: signal stop }
FStopEvent.SetEvent;
```

## Producer-Consumer Pattern (without TThreadedQueue)

FPC has no `TThreadedQueue<T>`. We implement it with `TThreadList` + `TEvent`:

```pascal
type
  TSimpleWorkQueue = class
  private
    FList: TThreadList;
    FNewItemEvent: TEvent;
  public
    constructor Create;
    destructor Destroy; override;
    procedure Push(AItem: Pointer);
    function Pop(ATimeoutMs: Cardinal): Pointer;
  end;

constructor TSimpleWorkQueue.Create;
begin
  inherited;
  FList := TThreadList.Create;
  FNewItemEvent := TEvent.Create(nil, False, False, '');
end;

destructor TSimpleWorkQueue.Destroy;
begin
  FNewItemEvent.Free;
  FList.Free;
  inherited;
end;

procedure TSimpleWorkQueue.Push(AItem: Pointer);
var
  LList: TList;
begin
  LList := FList.LockList;
  try
    LList.Add(AItem);
  finally
    FList.UnlockList;
  end;
  FNewItemEvent.SetEvent; // Signal that an item is available
end;

function TSimpleWorkQueue.Pop(ATimeoutMs: Cardinal): Pointer;
var
  LList: TList;
begin
  Result := nil;
  if FNewItemEvent.WaitFor(ATimeoutMs) = wrSignaled then
  begin
    LList := FList.LockList;
    try
      if LList.Count > 0 then
      begin
        Result := LList[0];
        LList.Delete(0);
      end;
    finally
      FList.UnlockList;
    end;
  end;
end;
```

## Pattern: Background Worker with Callback

```pascal
type
  /// <summary>
  ///   Generic background worker that runs heavy work
  ///   and notifies the main thread via synchronized methods.
  /// </summary>
  TBackgroundWorkerThread = class(TThread)
  private
    FResult: string;
    FError: string;
    FOnSuccess: TNotifyEvent;
    FOnError: TNotifyEvent;
    procedure DoSuccess;
    procedure DoError;
  protected
    procedure Execute; override;
    function DoWork: string; virtual; abstract;
  public
    property OnSuccess: TNotifyEvent read FOnSuccess write FOnSuccess;
    property OnError: TNotifyEvent read FOnError write FOnError;
    property ResultValue: string read FResult;
    property ErrorMessage: string read FError;
  end;

procedure TBackgroundWorkerThread.Execute;
begin
  try
    FResult := DoWork;
    if Assigned(FOnSuccess) then
      Queue(@DoSuccess);
  except
    on E: Exception do
    begin
      FError := E.Message;
      if Assigned(FOnError) then
        Queue(@DoError);
    end;
  end;
end;

procedure TBackgroundWorkerThread.DoSuccess;
begin
  if Assigned(FOnSuccess) then
    FOnSuccess(Self);
end;

procedure TBackgroundWorkerThread.DoError;
begin
  if Assigned(FOnError) then
    FOnError(Self);
end;
```

### Pattern: Timer Thread (Periodic Execution)

```pascal
type
  TTimerThread = class(TThread)
  private
    FInterval: Cardinal;
    procedure DoTimerTick;
  protected
    procedure Execute; override;
    procedure OnTick; virtual; abstract;
  public
    constructor Create(AIntervalMs: Cardinal);
  end;

constructor TTimerThread.Create(AIntervalMs: Cardinal);
begin
  inherited Create(True);
  FreeOnTerminate := False;
  FInterval := AIntervalMs;
end;

procedure TTimerThread.Execute;
begin
  while not Terminated do
  begin
    Sleep(FInterval);
    if not Terminated then
      Synchronize(@DoTimerTick);
  end;
end;

procedure TTimerThread.DoTimerTick;
begin
  OnTick;
end;
```

## Anti-Patterns to Avoid

```pascal
// ❌ NEVER access the UI directly from a secondary thread
procedure TMyThread.Execute;
begin
  lblStatus.Caption := 'Processing...';  // CRASH or unpredictable behavior!
end;

// ✅ ALWAYS use Synchronize/Queue for the UI
procedure TMyThread.Execute;
begin
  Queue(@DoUpdateLabel);  // Safe!
end;

// ❌ NEVER create a thread with FreeOnTerminate=True and keep a reference
FMyThread := TMyThread.Create(True);
FMyThread.FreeOnTerminate := True;
FMyThread.Start;
FMyThread.WaitFor;  // CRASH! The object may already have been freed!

// ✅ If you need WaitFor, do NOT use FreeOnTerminate
FMyThread := TMyThread.Create(True);
FMyThread.FreeOnTerminate := False;
FMyThread.Start;
FMyThread.WaitFor;
FMyThread.Free;

// ❌ NEVER access shared variables without protection
Inc(FSharedCounter);  // Race condition!

// ✅ ALWAYS protect shared access
InterlockedIncrement(FSharedCounter);  // Atomic!
// or
FLock.Enter;
try
  Inc(FSharedCounter);
finally
  FLock.Leave;
end;

// ❌ NEVER use Sleep() in the main thread
Sleep(5000);  // Freezes the UI for 5 seconds!

// ❌ NEVER use TTask.Run, TParallel.For or IFuture in FPC
// These primitives DO NOT EXIST in FreePascal!

// ✅ Move heavy work to a TThread
LThread := TMyWorkerThread.Create;
LThread.Start;
```

## Threading Checklist

- [ ] Are heavy operations in secondary threads (not in the main thread)?
- [ ] Does every UI update use `Synchronize` or `Queue`?
- [ ] Are shared variables protected with locks (`TCriticalSection` or `InterlockedIncrement`)?
- [ ] Is `FreeOnTerminate` set correctly (True for fire-and-forget, False if you need WaitFor)?
- [ ] Do threads check `Terminated` in loops for graceful cancellation?
- [ ] Are exceptions handled inside the threads (not propagating silently)?
- [ ] Is `TCriticalSection.Leave` always in the `finally`?
- [ ] No `Sleep()` in the main thread?
- [ ] No deadlocks (nested locks acquired in the same order)?
- [ ] No use of Delphi PPL primitives (`TTask`, `TParallel`, `TInterlocked`, `TMonitor`)?
