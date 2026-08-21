# Pragma Facilities

Pragmas are non-semantic directives &mdash; instructions to the language processor to control or influence the compilation process but do not alter the semantics of the compiling source code.

## Portable Pragma Specification

Modula-2 R10 incorporates the portable pragma specification for Modula-2 and other Wirthian languages at

[Portable Pragmas for Pascal, Modula-2 and Oberon](https://github.com/trijezdci/M2-Pragmas/wiki)

However, some of the pragmas specified do not apply to Modula-2 R10

[`RANGE`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#range)
[`RELEASE`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#release)
[`RETAIN`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#retain)


## Mandatory Pragmas

The Bootstrap Kernel (BSK) subset requires support for the following pragmas

[`DEPRECATED`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#deprecated)
[`FFI`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-ffi)
[`FFIDENT`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-ffident)
[`INLINE`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-inline)
[`PRIVATETO`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-privateto)

Implementations that support Unicode are further required to support pragma

[`ENCODING`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-encoding)


## Implementation Defined Pragmas

Implementations may provide implementation defined pragmas in compliance with the portable pragma specification. The compiler ID prefix shall match `Impl.ShortName`. To facilitate portability, implementations that provide implementation defined pragmas shall further support pragmas

[`PRESETS`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-presets)
[`UNSET`](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-unset)
