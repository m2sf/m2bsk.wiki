## Compilation Units ##

Modula-2 programs and libraries consist of one or more compilation units called modules. A program consists of exactly one program `MODULE` and any number of library modules. A library module consists of a definition part, called a `DEFINITION` `MODULE`, and an optional implementation part, called an `IMPLEMENTATION` `MODULE`. The definition part defines the client interface of the library. The implementation part implements the library according to the interface. The implementation part is strictly accessible through its definition part only.
