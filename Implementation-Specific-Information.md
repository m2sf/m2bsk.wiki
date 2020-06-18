# Implementation Specific Information #

*This section belongs to the Language Description but Github's Wiki Software SUCKS SO BADLY
that it is unable to render it all contiguously. A perfect example what happens when using
inadequate inefficient egg-laying-woolmilk-sow languages like Python.*

Each implementation is required to supply an informational module `Implementation`. The module must provide constants with implementation specific information. Where any of the required constants are dependent on user selectable compiler options, implementors may choose to implement the module as a special built-in module.

Module `Implementation` must provide the following constants:

### Implementation Identity ###

|Constant         |Type           | Meaning                                     |
|-----------------|---------------|---------------------------------------------|
|ShortName        |String literal |short name of the language processor         |
|LongName         |String literal |long name of the language processor          |
|VersionMajor     |Whole number   |major version of the language processor      |
|VersionMinor     |Whole number   |minor version of the language processor      |
|HostEnvironment  |String literal |name of host environment or operating system |

### Implementation Capability Flags ###

|Boolean Constant           |indicates whether language processor supports ...  |
|---------------------------|---------------------------------------------------|
|SupportsBSK                |Modula-2 R10 Bootstrap Kernel (M2BSK) subset       |
|SupportsFullSpec           |Modula-2 R10 (M2R10) full specification            |
|SupportsUtf8Source         |source files encoded in UTF-8                      |
|SupportsMsgPragma          |`MSG` pragma                                       |
|SupportsInlinePragma       |`INLINE`/`NOINLINE` pragmas                        |
|SupportsBlockingPragma     |`BLOCKING` pragma                                  |
|SupportsNoReturnPragma     |`NORETURN` pragma                                  |
|SupportsOutPragma          |`OUT` pragma                                       |
|SupportsForwardPragma      |`FORWARD` pragma                                   |
|SupportsEncodingPragma     |`ENCODING` pragma                                  |
|SupportsAlignPragma        |`ALIGN` pragma                                     |
|SupportsPadBitsPragma      |`PADBITS` pragma                                   |
|SupportsPurityPragma       |`PURITY` pragma                                    |
|SupportsSingleAssignPragma |`SINGLEASSIGN` pragma                              |
|SupportsLowLatencyPragma   |`LOWLATENCY` pragma                                |
|SupportsVolatilePragma     |`VOLATILE` pragma                                  |
|SupportsDeprecationPragma  |`DEPRECATED` pragma                                |
|SupportsGenTimestampPragma |`GENERATED` pragma                                 |
|SupportsAddrPragma         |`ADDR` pragma                                      |
|SupportsCFFI               |C foreign function interface and `FFI="C"` pragma  |
|SupportsFortranFFI         |Fortran FFI and `FFI="Fortran"` pragma             |
|SupportsCLRFFI             |Microsoft CLR FFI and `FFI="CLR"` pragma           |
|SupportsJVMFFI             |Java Virtual Machine FFI and `FFI="JVM"` pragma    |
|SupportsTCE                |Tail call elimination                              |

### Implementation Target Flags ###

|Boolean Constant       |indicates whether language processor ...               |
|-----------------------|-------------------------------------------------------|
|TargetsC               |generates C source, may or may not support TCE         |
|TargetsLegacyM2        |generates legacy Modula-2 source, may or may not support TCE |

### Implementation Limits ###

|Whole Number Constant    |indicates ...                                      |required   |
|-------------------------|---------------------------------------------------|-----------|
|MaxIdentLength           |maximum significant length of identifiers          |&ge; 32    |
|MaxNumLiteralLength      |maximum length of number literals                  |&ge; 40    |
|MaxStrLiteralLength      |maximum length of string literals                  |&ge; 120   |
|MaxLineCounter           |maximum value of line counter for error messages   |&ge; 32000 |
|MaxColumnCounter         |maximum value of column counter for error messages |&ge; 160   |
|MaxEnumValues            |maximum number of values of an enumeration type    |&ge; 4096  |
|MaxSetElements           |maximum number of elements in an enumerated set    |&ge; 128   |
|MaxProcNestLevel         |maximum nesting level of local procedures          |&ge; 4     |
