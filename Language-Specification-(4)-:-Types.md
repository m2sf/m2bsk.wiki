# Types #

A type is a classification of units of data that determines storage representation, value range and semantics. A type may be instituted within definition, implementation and program modules. The syntax of type definition and declaration clauses differs slightly.

## Type Institution ##

### Type Definition ###

A type definition may specify any type constructor except the indeterminate type constructor.

```antlr
typeDefClause := TYPE ( typeDefinition ’;’ )+ ;
typeDefinition := ident ’=’ ( OPAQUE | type ) ;
type := aliasType | derivedType | subrangeType | enumType |
  setType | arrayType | recordType | pointerType | procedureType ;
```

### Type Declaration ###

A type declaration may specify any type constructor except the `OPAQUE` type constructor.

```antlr
typeDeclClause := TYPE ( typeDeclaration ’;’ )+ ;
typeDeclaration := ident ’=’ ( indeterminateType | type ) ;
```

## Pointer Types ##

A pointer type is a reference type. Its values are references to instances of another type. The type it references is called its target type. The target type is specified within its institution clause

```antlr
pointerTypeInstitution := TYPE ident ’=’ POINTER TO typeIdent ;
```

An instance of a pointer type may store any reference to a value of the target type or the invalid pointer `NIL`.

## Opaque Types ##

An opaque type is a pointer type whose name is public but whose target type is hidden. Its definition is placed in a definition module and has the following syntax

```antlr
opaqueTypeDefinition := TYPE ident ’=’ OPAQUE ;
```

A matching declaration specifying the target type must be placed in the corresponding implementation module. It has the following syntax

```antlr
opaqueTypeCompletion := TYPE ident ’=’ POINTER TO ( targetTypeIdent | indeterminateTarget );
```

where the type identifier in the definition matches that in the declaration.

## Alias Types ##

An alias type is a synonym for another type. The type for which it is a synonym is called its base type. The syntax for its institution is

```antlr
aliasTypeInstitution := TYPE ident ’=’ ALIAS OF typeIdent ;
```

An alias type and its base type are identical and thus interchangeable.

## Derived Types ##

A derived type is a derivative of another type. The type from which it is derived is called its base type. The syntax for its institution is

```antlr
derivedTypeInstitution := TYPE ident ’=’ typeIdent ;
```

The type obtains its properties from its base type, except for its identifier. It has the same semantics as its base type. However, a derived type and its base type are different types and the two are not interchangeable.

## Subrange Types ##

A subrange type is a subtype of an ordinal type. The type of which it is a subtype is called its base type. A subrange type obtains its properties from its base type, except for its identifier and its value range. It has the same semantics as its base type. The value range of a subrange type is a subset, but not necessarily a strict subset of the value range of its base type. The syntax for its institution is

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
VAR colour : Colour; colour := Red; (* unqualified use in assignment *)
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

A set type is a collection type that represents a mathematical set of unique finite values and whose value type is an enumeration type. The syntax for its institution is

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
