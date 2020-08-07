## Compilation Units ##

Modula-2 programs and libraries consist of one or more compilation units called modules. A program consists of exactly one program `MODULE` and any number of library modules. A library module consists of a definition part, called a `DEFINITION` `MODULE`, and an optional implementation part, called an `IMPLEMENTATION` `MODULE`. The definition part defines the client interface of the library. The implementation part implements the library according to the interface. The implementation part is strictly accessible through its definition part only.

## Identifier Visibility ##

Identifiers that are predefined by the language are pervasive, that is, they are visible in every scope without import. Identifiers provided by a special built-in module are visible only within a scope into which they are explicitly imported. Identifiers defined within a definition module are visible within the definition module in which they are defined, within the corresponding implementation module and any scope into which they are imported. Identifiers declared within an implementation or program module are visible only within the scope in which they are declared.

### Visibility of Constants and Aliases ###

Constants and aliases are visible in the scope in which they are defined or declared from the point forward where they are defined or declared. That is, they must be defined or declared before they are referenced.

### Visibility of Types, Procedures and Variables ###

Types, procedures and variables are visible in the entire scope in which they are defined or declared. That is, they may be referenced before they are defined or declared.