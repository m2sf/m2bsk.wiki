# Types #

A type is a classification of units of data that determines storage representation, value range and semantics. A type may be instituted within definition, implementation and program modules. The syntax of type definition and declaration clauses differs slightly.

## Type Institution ##

### Type Definition ###

A type definition may specify any type except indeterminate types.

```antlr
typeDefClause := TYPE ( typeDefinition ’;’ )+ ;
typeDefinition :=
  ident ’=’ ( aliasType | derivedType | subrangeType | enumType |
  setType | arrayType | recordType | pointerType | procedureType ) ;
```

### Type Declaration ###

A type declaration may specify any type except opaque pointer types.

```antlr
typeDeclClause := TYPE ( typeDeclaration ’;’ )+ ;
typeDeclaration :=
  ident ’=’ ( aliasType | derivedType | subrangeType | enumType |
  setType | arrayType | recordType | privatePointerType | procedureType ) ;
```

## Alias Types ##

An alias type is a synonym for another type. The type for which it is a synonym is called its base type.

```antlr
aliasTypeInstitution := TYPE ident ’=’ ALIAS OF typeIdent ;
```

An alias type and its base type are identical and thus interchangeable.

## Derived Types ##

A derived type is a derivative of another type. The type from which it is derived is called its base type.

```antlr
derivedTypeInstitution := TYPE ident ’=’ typeIdent ;
```

The type obtains its properties from its base type, except for its identifier. It has the same semantics as its base type. However, a derived type and its base type are different types and the two are not interchangeable.

## Subrange Types ##

A subrange type is a subtype of an ordinal type. The type of which it is a subtype is called its base type. A subrange type obtains its properties from its base type, except for its identifier and its value range. It has the same semantics as its base type. The value range of a subrange type is a subset, but not necessarily a strict subset of the value range of its base type.

```antlr
subrangeTypeInstitution := TYPE ident ’=’ ’[’ lowerBound ’..’ upperBound ’]’ OF ordinalType ;
alias lowerBound, upperBound = constExpression ;
alias ordinalType = typeIdent ;
```

A subrange type is always upwards compatible with its base type, but a base type is not downwards compatible with its subtypes. This restriction exists because any value of a subrange type is always a legal value of its base type but a value of a base type is not necessarily a legal value of its subrange type.

## Enumeration Types ##

An enumeration type is an ordinal type whose values are determined by an identifier list given in its institution clause.

```antlr
enumTypeInstitution := TYPE ident ’=’ ’(’ ( ’+’ enumTypeToExtend ’,’ )? identList ’)’ ;
alias enumTypeToExtend = typeIdent ;
```

The identifier list is automatically enumerated, that is, each identifier is assigned an enumeration value. The enumeration value assigned to the leftmost identifier is always zero. The enumeration value assigned to any following identifier is the enumeration value of its predecessor incremented by one.

A type institution clause of the form

```modula-2
TYPE Colour = ( Red, Green, Blue );
```

institutes an enumeration type `Colour` with three enumerated values `Red`, `Green` and `Blue` whose enumeration values are 0, 1 and 2 respectively.

The maximum number of values in an enumeration type is defined by constant `Impl.MaxEnumValues`. Its value is implementation defined but must not be less than 4096.

Enumerated values must generally be qualified by their type identifier to avoid name conflicts. However, they may be referenced unqualified in an assignment to a designator whose type matches the enumeration type.

```modula-2
VAR colour : Colour;
colour := Red; (* unqualified use in assignment *)
```

### Enumeration Type Extension ###

An enumeration type may be instituted as an extension of another enumeration type. Such a type is called a type extension and the type it extends is called its base type. To institute a type extension of an enumeration type, the identifier list within the institution clause is preceded with the identifier of the base type marked by prefix `+`. An extension type inherits all the enumerated values of its base type along with their enumeration values.

A type institution clause of the form

```modula-2
TYPE MoreColour = ( +Colour, Orange, Magenta, Cyan );
```

institutes an enumeration type as an extension of enumeration type with six enumerated values `Red` , `Green` , `Blue` , `Orange`, `Magenta` and `Cyan` whose enumeration values are 0 to 5 respectively.

An enumeration type is always downwards compatible with any of its type extensions, but an enumeration type extension is not upwards compatible with its base type. This restriction exists because any value of a base type is always a legal value of its extension type but the reverse is not necessarily the case.

## Set Types ##

A set type is a collection type that represents a mathematical set of unique finite values and whose value type is an enumeration type.

```antlr
setTypeInstitution := TYPE ident ’=’ SET OF enumTypeIdent ;
```

The value type determines the finite values of the set type. Each value may be stored in the set at most once. Value constructor `{*}` denotes the universal set. The maximum number of elements in a set type is defined by constant `Impl.MaxSetElements`. Its value is implementation defined but must not be less than 128.

Enumerated values may be referenced unqualified when passed to procedures `INSERT` and `REMOVE`, in a membership test expression, within an explicitly typed structured value or within an untyped structured value in an assignment to a set, provided that the value type of the target set matches the enumeration type.

## Array Types ##

An array type is an indexed collection type with a non-zero capacity limit and a value type. Capacity limit and value type are specified in its institution clause.

```antlr
arrayTypeInstitution := TYPE ident ’=’ ARRAY capacityLimit OF valueTypeIdent ;
```

The capacity limit determines the maximum number of values that can be stored in an instance of the type. The value type is the type of its storable values. The index type is always `[0..capacityLimit-1] OF LONGCARD`.

Values are stored contiguously from the lowest index which is always zero, up to the highest index which is dynamically bounded. Values are addressed by their indexed position within the array using subscript notation.

Character arrays are always and implicitly terminated by an ISO646 NUL control character `0u0`.

### Dynamic Bounding ###

The number of values stored in an array may change at runtime within the capacity limit of its type. To this end, arrays are internally represented by a record that consists of a value count field and a payload field. The value count field holds the number of values and the payload field holds the values stored in the array.

* pervasive function `COUNT()` returns the value count of a non-character array
* pervasive function `LENGTH()` returns the length of a character array, not counting its NUL terminator

## Record Types ##

A record type is a compound type whose components are of arbitrary types. It may be extensible or non- extensible. Its components are called fields. The number of fields is arbitrary.

```antlr
recordTypeInstitution :=
  TYPE ident ’=’ RECORD ( '(' recTypeToExtend ')' )? fieldList ( ';' fieldList )* END ;
fieldList := identList ':' ( typeIdent | arrayType | subrangeType | procedureType ) ;
recTypeToExtend = NIL | recordTypeIdent ;
```

An extensible record type is instituted by specifying a base type enclosed in parentheses following reserved word `RECORD` in the institution clause. A record type whose institution lacks a base type specification is non-extensible. An extensible record type that specifies `NIL` instead of a base type is called a root type.

Any extensible record type inherits all the fields from its base type, including any fields the base type may have inherited. A type so defined is also called a type extension of the base type. A type extension is up- wards passing compatible to its base type, but the base type is not downwards compatible with its type extensions. A pointer to a type extension is upwards compatible with a pointer to its base type.

### Records with an Indeterminate Field ###

An indeterminate field is an open array field whose capacity limit cannot be determined from its declaration. Instead it is determined during allocation at runtime. A pointer type whose target type is a record type whose last field is indeterminate at compile time is called an indeterminate type.

```antlr
indeterminateType := POINTER TO RECORD ( fieldList ';' )* indeterminateField END ;
indeterminateField := '+' ident ':' ARRAY capacityField OF typeIdent ;
alias capacityField = ident ;
```

An indeterminate type contains an embedded field of type `LONGCARD` to hold the capacity limit of the indeterminate field. The capacity field must be initialised when an instance of the type is allocated at runtime.

When allocating an instance using the `NEW` statement, the capacity field is initialised implicitly. When allocating an instance using library procedure `Storage.Allocate` directly, the capacity field must be initialised explicitly.

```modula-2
TYPE Foo = POINTER TO RECORD (* arbitrary fields *) + bar : ARRAY capacity OF Bar END;
Storage.Allocate(foo, TSIZE(Foo, 1000)); foo^.capacity := 1000; (* explicit initialisation *)
```

An instance of an indeterminate type is assignment and copy compatible to another if both are of the same type, regardless of their allocated capacity. However, when copying one instance to another, the operation may overflow the target instance’s capacity. When such an overflow is detected, a runtime fault will occur.


## Pointer Types ##

A pointer type is a reference type. Its values are references to instances of another type. The type it references is called its target type.


```antlr
pointerTypeDefinition := TYPE ident '=' POINTER TO typeIdent ;
```

An instance of a pointer type may store any reference to a value of the target type or the invalid pointer `NIL`.


## Opaque Types ##

An opaque type is a type whose structure is accessible within the implementation module that contains its declaration, but inaccessible within the corresponding definition module that contains its definition and as a consequence also inaccessible to any client module importing it.

There are two kinds: (1) static opaque types and (2) opaque pointer types.


### Static Opaque Types ###

A static opaque type is an opaque type that permits static allocation of instances of the type.
To facilitate static allocation, the allocation size must be specified in the type's declaration clause.
The declaration is placed in an interface module.

```antlr
staticOpaqueTypeDeclaration := TYPE ident '=' OPAQUE '[' allocSize ']' ;
alias allocSize = constExpression ; /* specified in octets */
```

A matching definition must be placed in the corresponding implementation module.

```antlr
staticOpaqueTypeCompletion := TYPE ident '=' privateType ;
```

where the type identifier and allocation size of the definition match those of the declaration.

 
### Opaque Pointer Types ###

An opaque type is a pointer type whose name is public but whose target type is hidden. Its declaration is placed in an interface module.

```antlr
opaquePointerTypeDefinition := TYPE ident '=' OPAQUE ;
```

A matching definition specifying the target type must be placed in the corresponding implementation module.

```antlr
opaquePointerTypeCompletion := TYPE ident '=' POINTER TO ( determinateTarget | indeterminateTarget );
```

where the type identifier in of the definition matches that of the declaration.


## Procedure Types ##

A procedure type is a reference type whose legal values are references to procedures or functions that match the signature associated with the type. The signature is specified within its institution clause.

```antlr
procedureTypeInstitution :=
  TYPE ident ’=’ PROCEDURE ( ’(’ formalType ( ’;’ formalType )* ’)’ )? ( ’:’ returnedType )? ;
```

The instance of a procedure type may store any reference to a procedure or function whose signature matches the procedure signature associated with the procedure type or the invalid pointer `NIL`. The signatures of a procedure and a procedure type match if their respective formal types exactly match, that is, including any formal type attributes and including any return type.

## Formal Types ##

A type specification for a procedure parameter is called a formal type. It may be associated with a formal type attribute. A formal type attribute determines the parameter passing convention of parameters of the formal type.

```antlr
formalType := ( CONST | VAR )? nonAttrFormalType ;
```

A formal type may be a type identifier, an open array type, a casting formal type or a variadic formal type.

```antlr
nonAttrFormalType := simpleFormalType | castingFormalType | variadicFormalType ;
simpleFormalType := ( ARRAY OF )? typeIdent ;
```

### Formal Open Array Types ###

An open array type is an array type whose capacity limit is indeterminate at compile time. The capacity and value count of a parameter of a formal open array type are determined at runtime when an argument is passed to it.

```antlr
formalOpenArrayType := ARRAY OF typeIdent ;
```

### Casting Formal Types ###

A casting formal type is a formal type with implicit cast semantics. An argument that is passed to a parameter of a casting formal type is implicitly cast to the formal type. The use of casting formal type syntax must be enabled by import of special module `UNSAFE`.

There are two casting formal types: `CAST` `ADDRESS` and `CAST` `OCTETSEQ`.

```antlr
castingFormalType := CAST ( ADDRESS | OCTETSEQ ) ;
```

#### Formal Type CAST ADDRESS ####

Formal type `CAST` `ADDRESS` imposes an implicit cast to type `UNSAFE.ADDRESS`.

For semantics, see
[Casting Formal Types](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(11)-:-Low-Level-Facilities#casting-formal-types)
in chapter Low-Level Facilities.

#### Formal Type CAST OCTETSEQ ####

Formal type `CAST` `OCTETSEQ` imposes an implicit cast to a sequence of octets.

For semantics, see
[Casting Formal Types](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(11)-:-Low-Level-Facilities#casting-formal-types)
in chapter Low-Level Facilities.

### Variadic Formal Types ###

A variadic formal type is a formal list type whose arity is indeterminate. Its argument count cannot be determined from its declaration and may vary. A parameter of a formal variadic type may be passed a variable number of arguments. The argument count is determined when a procedure with a variadic formal parameter is invoked.

```antlr
variadicFormalType := ARGLIST OF typeIdent ;
```

## Alignment ##

Alignment of components within compound types is implementation dependent, and under certain circumstances target platform dependent. There are however four exceptions for which alignment is language defined.

The following data are always packed
* the values of arrays of type `CHAR` or a subrange thereof are always octet aligned
* the values of arrays of type `OCTET` or a subrange thereof are always octet aligned
* the values of sequences of type `OCTETSEQ` or `CAST` `OCTETSEQ` are always octet aligned
* enumerated values in enumerated sets are always bitmapped, their bit index is their ordinal value
