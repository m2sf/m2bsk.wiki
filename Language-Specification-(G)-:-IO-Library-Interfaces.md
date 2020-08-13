# IO Library Interfaces #

## Group IO Aggregators ##

Group IO aggregators are modules that import and re-export the IO library modules for a given group of types. They represent the top user-level of the type specific IO library. The standard library defines two group IO aggregator modules:

### PervasiveIO ###

IO aggregator `PervasiveIO` imports and re-exports the IO library modules for the pervasive types.

```Modula-2
DEFINITION MODULE PervasiveIO;
IMPORT BooleanIO+, CharIO+, UnicharIO+,
  OctetIO+, CardinalIO+, LongCardIO+, IntegerIO+, LongIntIO+, RealIO+, LongRealIO+;
END PervasiveIO.
```

### MachineTypeIO ###

IO aggregator `MachineTypeIO` imports and re-exports the IO library modules for the machine types.

```Modula-2
DEFINITION MODULE MachineTypeIO;
IMPORT ByteIO+, WordIO+, LongWordIO+, AddressIO+;
END MachineTypeIO.
```

## Type Specific IO Aggregators ##

The standard library defines 14 type specific IO aggregator modules, one for each pervasive type and one for each machine type. Each type specific IO aggregator imports and re-exports the IO modules for values and arrays of a given type.

The module identifier of a type specific IO aggregator for a given type `T` is composed from the titlecase transformed identifier of type `T`, followed by suffix `IO`. Type identifiers with prefix `LONG` are considered two words, others are considered one word. Thus, the titlecase transformation of `UNICHAR` is `Unichar`, but that of `LONGCARD` is `LongCard`.

The IO aggregator for a given type `T` may be generated from the template* below by replacing
* all occurrences of `<#TypeIdent#>` with the identifier of type `T`, and
* all occurrences of `<#TitleCasedTypeIdent#>` with the titlecase transformation of the identifier of type `T`.

Common template for pervasive types and machine types
```Modula-2
DEFINITION MODULE <#TitleCasedTypeIdent#>IO;
IMPORT Sole<#TypeIdent#>IO+, Array<#TypeIdent#>IO+;
END <#TitleCasedTypeIdent#>IO.
```

[*] Template expansion may easily be automated using the Unix ```awk``` or ```sed``` utilities.


## Type Specific Value IO Modules ##

The standard library defines 14 type specific value IO modules, one for each pervasive type and one for each machine type. Each type specific value IO module provides IO bindings for reading and writing sole values of a given type.

The module identifier of a type specific value IO module for a given type `T` is composed from prefix `Sole`, followed by the titlecase transformed identifier of type `T`, followed by suffix `IO`.

The interface of a value IO module for a given type `T` may be generated from one of the two templates below by replacing
* all occurrences of `<#TypeIdent#>` with the identifier of type `T`, and
* all occurrences of `<#TitleCasedTypeIdent#>` with the titlecase transformation of the identifier of type `T`.

Template for pervasive types
```Modula-2
DEFINITION MODULE Sole<#TitleCasedTypeIdent#>IO;
IMPORT IOChannel;
PROCEDURE [READ] Read ( chan : IOChannel; VAR value : <#TypeIdent#> );
PROCEDURE [WRITE] Write ( chan : IOChannel; value : <#TypeIdent#> );
PROCEDURE [WRITE#] WriteF ( chan : IOChannel; CONST fmtStr : ARRAY OF CHAR; value : <#TypeIdent#> );
END Sole<#TitleCasedTypeIdent#>IO.
```

Template for machine types
```Modula-2
DEFINITION MODULE Sole<#TitleCasedTypeIdent#>IO;
IMPORT UNSAFE, IOChannel;
PROCEDURE [READ] Read ( chan : IOChannel; VAR value : UNSAFE.<#TypeIdent#> );
PROCEDURE [WRITE] Write ( chan : IOChannel; value : UNSAFE.<#TypeIdent#> );
PROCEDURE [WRITE#] WriteF
  ( chan : IOChannel; CONST fmtStr : ARRAY OF CHAR; value : UNSAFE.<#TypeIdent#> );
END Sole<#TitleCasedTypeIdent#>IO.
```

## Type Specific Array IO Modules ##

The standard library defines 14 type specific array IO modules, one for each pervasive type and one for each machine type. Each type specific array IO module provides IO bindings for reading and writing arrays of a given type.

The module identifier of a type specific array IO module for a given type `T` is composed from prefix `ArrayOf`, followed by the titlecase transformed identifier of type `T`, followed by suffix `IO`.

The interface of an array IO module for a given type `T` may be generated from one of the two templates below by replacing
* all occurrences of `<#TypeIdent#>` with the identifier of type `T`, and
* all occurrences of `<#TitleCasedTypeIdent#>` with the titlecase transformation of the identifier of type `T`.

Template for pervasive types
```Modula-2
DEFINITION MODULE ArrayOf<#TitleCasedTypeIdent#>IO;
IMPORT IOChannel;
PROCEDURE [READ] Read ( chan : IOChannel; VAR array : ARRAY OF <#TypeIdent#> );
PROCEDURE [WRITE] Write ( chan : IOChannel; CONST array : ARRAY OF <#TypeIdent#> );
PROCEDURE [WRITE#] WriteF
  ( chan : IOChannel; CONST fmtStr : ARRAY OF CHAR; CONST array : ARRAY OF <#TypeIdent#> );
END ArrayOf<#ModuleIdent#>IO.
```

Template for machine types
```Modula-2
DEFINITION MODULE ArrayOf<#TitleCasedTypeIdent#>IO;
IMPORT UNSAFE, IOChannel;
PROCEDURE [READ] Read ( chan : IOChannel; VAR array : ARRAY OF UNSAFE.<#TypeIdent#> );
PROCEDURE [WRITE] Write ( chan : IOChannel; CONST array : ARRAY OF UNSAFE.<#TypeIdent#> );
PROCEDURE [WRITE#] WriteF
  ( chan : IOChannel; CONST fmtStr : ARRAY OF CHAR; CONST array : ARRAY OF UNSAFE.<#TypeIdent#> );
END ArrayOf<#TitleCasedTypeIdent#>IO.
```

## Channel Based IO ##

### StdIO ###

```Modula-2
DEFINITION MODULE StdIO;
IMPORT IOChannel, IOStatus;
PROCEDURE [@STDIN] in : IOChannel <*INLINE*>;
PROCEDURE [@STDOUT] out : IOChannel <*INLINE*>;
PROCEDURE err : IOChannel <*INLINE*>; (* for use by RTS *)
PROCEDURE SetStdIn ( chan : IOChannel; VAR status : IOStatus );
PROCEDURE SetStdOut ( chan : IOChannel; VAR status : IOStatus );
PROCEDURE SetStdErr ( chan : IOChannel; VAR status : IOStatus );
END StdIO.
```

### IOChannel ###

```Modula-2
DEFINITION MODULE IOChannel;
(* Generic IO Channel Type *)
IMPORT IOStatus, IOAccessMode, IOSize;
TYPE IOChannel = POINTER TO Descriptor;
TYPE Descriptor = RECORD ( NIL )
  (* method slots for status handling *)
  statusOf : PROCEDURE ( Channel ) : IOStatus;
  StatusMsg : PROCEDURE ( Channel, IOStatus );
  SetStatus : PROCEDURE ( Channel, IOStatus, BOOLEAN );
  (* method slots for access mode query *)
  isReadable : PROCEDURE ( Channel ) : BOOLEAN;
  isWritable : PROCEDURE ( Channel ) : BOOLEAN;
  (* method slots for generic input *)
  dataReady : PROCEDURE ( Channel, IOSize ) : BOOLEAN;
  ReadOctet : PROCEDURE ( Channel, VAR OCTET );
  ReadBlock : PROCEDURE ( Channel, VAR ARRAY OF OCTET );
  insertReady : PROCEDURE ( Channel ) : BOOLEAN;
  Insert : PROCEDURE ( Channel, OCTET );
  (* method slots for generic output *)
  WriteOctet : PROCEDURE ( Channel, OCTET );
  WriteBlock : PROCEDURE ( Channel, ARRAY OF OCTET, VAR IOSize );
  isFlushable : PROCEDURE ( Channel ) : BOOLEAN;
  Flush : PROCEDURE ( Channel )
END; (*Descriptor*)
END IOChannel.
```