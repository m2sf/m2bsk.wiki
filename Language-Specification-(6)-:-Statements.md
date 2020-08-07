# Statements #

A statement represents a computation that causes a transformation of the computational state of a program. Statements are used for their effects only, they do not return values and they may not occur within expressions.

## The Assignment Statement ##

The assignment statement is a value-mutator statement. It assigns a given value to a mutable value.

```antlr
assignment := designator ’:=’ expression ;
```

## The INC/DEC Statement ##

The INC/DEC statement is a value-mutator statement. It consists of a designator followed by a mutator symbol, where `++` increments and `--` decrements the designator by one. The designator is an L-value. It must be mutable and of a whole number type. If these conditions are not met, a compile time error will occur.

```antlr
incOrDecStatement := designator ( ’++’ | ’--’ );
```

## The COPY Statement ##

The COPY statement is a value-mutator statement. It copies values across type boundaries where types have a
common or compatible value type. Its syntax is

```antlr
copyStatement := COPY designator ’:=’ expression ;
```

The designator is called the L-value, the expression is called the R-value. The L-value must be mutable. The R-value must be copy compatible to the L-value. Both must be non-elementary types. If these conditions are not met, a compile time error will occur.

### Copying Sets ###

Variables of different set types are not assignment compatible but they are copy compatible if their value types match or one is an extension or subtype of the other.

Given the declarations

```modula-2
TYPE BaseColour = ( Red, Green, Blue ); ExtColour = ( +BaseColour, Orange, Magenta, Cyan );
TYPE BaseColours = SET OF BaseColour; ExtColours = SET OF ExtColour;
VAR baseColours : BaseColours; extColours : ExtColours;
```

* a statement of the form
```modula-2
COPY extColours := baseColours
```
copies set `baseColours` to set `extColours`