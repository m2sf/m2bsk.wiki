### Defining a Coroutine Process Type

```modula-2
TYPE Process = COROUTINE ( T1; T2; T3; ... );
```
alternatively
```modula-2
TYPE Process = COROUTINE ( T1; T2; T3; ... ) : ResultType;
```

### Declaring a Procedure for Use as a Coroutine

```modula-2
PROCEDURE [COROUTINE] assocProc ( p1 : T1; p2 : T2; p3 : T3; ... );
```
alternatively
```modula-2
PROCEDURE [COROUTINE] assocProc ( p1 : T1; p2 : T2; p3 : T3; ... ) : Result;
```

### Creating a Coroutine Process

```modula-2
VAR proc : Process;
NEW proc := { assocProc, StackSize, p1, p2, p3 ... };
```
alternatively
```modula-2
VAR proc : Process;
NEW proc := { assocProc, StackSize, p1, p2, p3 ..., PostTermResult };
```

### Activating a Coroutine

```modula-2
AWAKE(proc);
```
alternatively
```modula-2
res := AWAKE(proc);
```


### Suspending a Coroutine

```modula-2
YIELD;
```
alternatively
```modula-2
YIELD result;
```

### Terminating a Coroutine

```modula-2
RETURN;
```
alternatively
```modula-2
RETURN result;
```

### Checking the Termination State of a Coroutine

```modula-2
VAR done : BOOLEAN;

done := TERMINATED(proc);
```

### Destroying a Coroutine

```modula-2
RELEASE proc;
```
