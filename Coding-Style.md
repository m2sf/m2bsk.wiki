### Control Codes ###

The only control code permitted in source text is *newline*.

**!!! Please set your editor to insert SPACEs for TABs !!!**

### Indentation and Line Wrap ###

We use two-space indentation and a hard line-wrap at column 80.

```modula-2
WHILE NOT Source.eof(source) AND
  ((next = ASCII.SPACE) OR (next = ASCII.TAB) OR (next = ASCII.NEWLINE)) DO
```

### Vertical Spacing ###

We make very generous use of empty lines to create a visual separation between code sections that constitute a task or logical unit.

Two empty lines are used after the import section, to separate it visually from the definition/declaration section.

```modula-2
FROM Source IMPORT SourceT;


(* Dependency Graph Type *)

TYPE DepGraph; (* OPAQUE *)
```

Likewise, two empty lines are used after each definition or declaration section.

```modula-2
(* initial value for incremental hash *)

CONST initialValue = 0;


(* incremental hash function *)

PROCEDURE valueForNextChar ( hash : Key; ch : CHAR ) : Key;
```

Two empty lines are also used after each function or procedure definition or declaration.

```modula-2
(* Print newline to the console. *)

PROCEDURE WriteLn;


(* Print a boolean value to the console. *)

PROCEDURE WriteBool ( value : BOOLEAN );
```

A single empty line is used between a function or procedure header and the local declaration section.

```modula-2
PROCEDURE InitTable;

VAR
  index : CARDINAL;
```

A single empty line is used between the header and body of a function or procedure declaration.

```modula-2
PROCEDURE WriteLn;

BEGIN
  Terminal.WriteLn
END WriteLn;
```

A single empty line is also used between the last local declaration section and body of a function or procedure declaration.

```modula-2
PROCEDURE WriteChar ( char : CHAR );

BEGIN
  IF char > ASCII.US THEN
    Terminal.Write(char)
  END (* IF *)
END WriteChar;
```

