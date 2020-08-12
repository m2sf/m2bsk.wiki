# Syntax Binding #

**Note:** This page has not yet been synchronised with the authoritative PDF version.

Syntax Binding is the process of mapping library defined procedures to built-in syntax. A library defined procedure is bound to a given built-in syntax form by including a binding specifier within the procedure’s header. The binding specifier determines to which syntax form the procedure is bound, and it must be included in both the procedure’s definition and declaration.

```antlr
procedureHeader :=
  PROCEDURE ( '[' bindingSpecifier ']')? procedureSignature
  ;

bindingSpecifier :=
  NEW ( '+' | '#' )? | RETAIN | RELEASE |
  READ ( '*' )? | WRITE ( '#' )? | ( '@' )? StdIdent ;
  ;
```
A syntax form to which library defined procedures may be bound is said to be bindable. Procedures bound to it are called its bindings. While bindable syntax forms are type agnostic, their bindings are type specific, that is to say, each binding supports arguments of a specific type. For each type to be supported by a bindable syntax form, a binding specific to arguments of the type is required.

A bindable syntax form `S` is said to have a binding for type `T` when a library procedure `p` that supports arguments of `T` has been bound to `S`. Procedure `p` is said to be bound to `S` in respect of `T`.


### Syntax Transformation ###

Bindable syntax forms act as [[Wirthian macro|Language-Description#wirthian-macro]]s. A syntax form `S` with binding `p` for type `T`, an occurrence of `S` with a primary argument or argument list `a` of type `T` is resolved into a procedure call to `p`, passing `a`.

`S a ...` &longrightarrow; `T.p(a...)`


### Memory Management Bindings ###

#### Binding to NEW ###

Statement `NEW` has three bindable syntax forms.

### NEW without Arguments ###

An ADT module `Foo` with a binding

```Modula-2
PROCEDURE [NEW] New ( VAR p : Foo );
```
binds ADT library procedure `Foo.New()` to the `NEW` statement in respect of type `Foo`.

Any use of the `NEW` statement with a designator of type `Foo` and without initialiser nor capacity specifier is then
replaced by a call to procedure `Foo.New()`.

Given the following import and declaration within a client module

```Modula-2
IMPORT Foo; VAR foo : Foo;
```
a statement of the form

```Modula-2
NEW foo;
```
is resolved into a library call

```Modula-2
Foo.New(foo);
```

### NEW with Initialiser ###

An ADT module `Foo` with the binding

```Modula-2
PROCEDURE [NEW+] NewWithArgs ( VAR p : Foo; initVal : ARGLIST OF Value );
```
bind ADT library procedure `Foo.NewWithArgs()` to the `NEW` statement in respect of type `Foo`.

Any use of the `NEW` statement with a designator of type `Foo` and an initialiser is then resolved into a call to
procedure `Foo.NewWithArgs()`.

Given the following import and declaration within a client module
```Modula-2
IMPORT Foo; VAR foo : Foo;
```
a statement of the form
```Modula-2
NEW foo := { a, b, c };
```
is resolved into a library call
```Modula-2
Foo.NewWithArgs(foo, a, b, c);
```


### NEW with Capacity ###

An ADT module `Foo` with a binding

```Modula-2
PROCEDURE [NEW#] NewWithCapacity ( VAR p : Foo; capacity : LONGCARD );
```
binds ADT library procedure `Foo.NewWithCapacity()` to the `NEW` statements in respect of type `Foo`.

Any use of the `NEW` statement with a designator of type `Foo` and a capacity specifier is then resolved into a call to procedure `Foo.NewWithCapacity()`.

Given the following import and declaration within a client module

```Modula-2
IMPORT Foo; VAR foo : Foo;
```

a statement of the form
```Modula-2
NEW foo CAPACITY n;
```
is resolved into a library call
```Modula-2
Foo.NewWithCapacity(foo, n);
```


### Binding to RETAIN ###

An ADT module Foo with a binding
```Modula-2
PROCEDURE [RETAIN] Retain ( p : Foo );
```
binds ADT library procedure `Retain()` to the `RETAIN` statement in respect of type `Foo`.

Any use of `RETAIN` with a designator of type `Foo` is then resolved into a call to procedure `Foo.Retain()`.


Given the following import and declaration within a client module
```Modula-2
IMPORT Foo; VAR foo : Foo;
```
a statement of the form
```Modula-2
RETAIN foo;
```
is resolved into a library cal
```Modula-2
Foo.Retain(foo);
```


#### Binding to RELEASE ###

An ADT module `Foo` with a binding
```Modula-2
PROCEDURE [RELEASE] Release ( VAR p : Foo );
```
binds ADT library procedure `Release()` to the `RELEASE` statement in respect of type `Foo`.

Given the following import and declaration within a client module
```Modula-2
IMPORT Foo; VAR foo : Foo;
```
a statement of the form
```Modula-2
RELEASE foo;
```
is resolved into a library cal
```Modula-2
Foo.Release(foo);
```


### I/O Bindings ###

#### Binding to READ ####

For each designator in a `READ` statement, the language processor generates an appropriate I/O library call. Read procedures and default input channels are defined by the I/O library.

Each designator `d` in a designator list of a `READ` statement generates a library call to procedure `Read` qualified by the identifier of the I/O library of the type of&nbsp;`d`. An I/O library identifier for a type `T` is derived by appending `IO` to the type identifier of `T`.

Given the bindings
```Modula-2
PROCEDURE [READ] Read ( ch : Chan; VAR value : Foo ); (* in module FooIO *)
PROCEDURE [READ] Read ( ch : Chan; VAR value : Bar ); (* in module BarIO *)
PROCEDURE [READ] Read ( ch : Chan; VAR value : Baz ); (* in module BazIO *)
```
and declarations
```Modula-2
VAR foo : Foo; bar : Bar; baz : Baz;
```
a statement of the form
```Modula-2
READ @file : foo, bar, baz;
```
is replaced by the following I/O library calls:
```Modula-2
FooIO.Read(file, foo);
BarIO.Read(file, bar);
BazIO.Read(file, baz);
```

Each designator `p` in a designator list prefixed by `NEW` generates a library call to procedure `ReadNew` qualified by the identifier of the I/O library of the target type of&nbsp;`p`.

Given the binding
```Modula-2
PROCEDURE [READ*] ReadNew ( ch : Chan; VAR p : FooPtr ); (* in module FooIO *)
```
and the declarations
```Modula-2
TYPE FooPtr : POINTER TO Foo;
VAR fooPtr : FooPtr;
```
a statement of the form
```Modula-2
READ @file : NEW fooPtr;
```
is replaced by the following I/O library call:
```Modula-2
FooIO.ReadNew(file, fooPtr);
```

#### Binding to WRITE ####

For each output value in a `WRITE` statement, the language processor generates an appropriate I/O library call. Write procedures, default output channels and the syntax of format specifiers are defined by the I/O library.

Each unformatted output value `v` in a `WRITE` statement generates a library call to procedure `Write`, qualified by the identifier of the I/O library of the type of&nbsp;`v`. An I/O library identifier for a type `T` is derived by appending `IO` to the type identifier of `T`.

Given the bindings
```Modula-2
PROCEDURE [WRITE] Write ( ch : Chan; value : Foo ); (* in module FooIO *)
PROCEDURE [WRITE] Write ( ch : Chan; value : Bar ); (* in module BarIO *)
PROCEDURE [WRITE] Write ( ch : Chan; value : Baz ); (* in module BazIO *)
```
and declarations
```Modula-2
VAR foo : Foo; bar : Bar; baz : Baz;
```
a statement of the form
```Modula-2
WRITE @file : foo, bar, baz;
```
is replaced by the following I/O library calls:
```Modula-2
FooIO.Write(file, foo);
BarIO.Write(file, bar);
BazIO.Write(file, baz);
```

Each formatted output value `v` in a `WRITE` statement generates a library call to procedure `WriteF`, qualified by the identifier of the I/O library of the type of&nbsp;`v`.

Given the bindings
```Modula-2
(* in module FooIO *)
PROCEDURE [WRITE] Write ( ch : Chan; value : Foo );
(* in module BarIO *)
PROCEDURE [WRITE#] WriteF
  ( ch : Chan; fmt : ARRAY OF CHAR; values : ARGLIST OF Bar );
```
and declarations
```Modula-2
VAR foo : Foo; bar : Bar;
```
a statement of the form
```Modula-2
WRITE @file : foo, #(">10", bar);
```
is replaced by the following I/O library calls:
```Modula-2
FooIO.Write(file, foo);
BarIO.WriteF(file, ">10", bar);
```

Consecutive formatted output values of the same type that share a format specifier are passed in a single call to procedure `WriteF` for the type.

Given the declarations
```Modula-2
VAR foo1, foo2, foo3 : Foo;
```
a statement of the form
```Modula-2
WRITE @file : foo1, #(">10", foo2, foo3);
```
is replaced by the following I/O library calls:
```Modula-2
FooIO.Write(file, foo1);
FooIO.WriteF(file, ">10", foo2, foo3);
```
