# S-Expression Grammar #

## Compilation Units ##

### Compilation Unit Node ###

```antlr
compilationUnit :=
  '(' COMPUNIT filenameNode timestampNode digestNode moduleNode ')'
  ;
```

#### Generic Sample ####

```
(COMPUNIT
  (FILENAME ...)
  (COMPILED ...)
  (DIGEST ...)
  (DEFMOD ...))
```

### Filename Node ###

```antlr
filenameNode :=
  '(' FILENAME quotedLiteral ')'
  ;
```

#### Sample ####

```
(FILENAME "Foobar.def")
```

### Timestamp Node ###

```antlr
timestampNode :=
  '(' COMPILED quotedLiteral ')'
  ;
```

#### Sample ####

```
(COMPILED "202009242016000+900")
```

### Digest Node ###

```antlr
digestNode :=
  '(' DIGEST quotedLiteral ')'
  ;
```

#### Sample ####

```
(DIGEST "9E107D9D372BB6826BD81D3542A419D6")
```

### Module Node ###

```antlr
moduleNode :=
  defModNode | impModNode | progNode
  ;
```

## Definition Modules ###

### Definition Module Node ###

```antlr
defModNode :=
  '(' DEFMOD idNode importNode* reExportNode* declarationNode* ')'
  ;
```

#### Generic Sample ####

```
(DEFMOD (ID "Foobar")
  (IMPORT ...)
  (REEXPORT ...)
  (CONST ...)
  (VAR ...)
  (TYPE ...)
  (PROC ...)
  (BIND ...))
```

### Identifier Node ###

```antlr
idNode :=
  '(' ID quotedLiteral ')'
  ;
```

#### Sample ####

```
(ID "Foobar")
```

### Import Node ###

```antlr
importNode :=
  '(' IMPORT quotedLiteral+ ')'
  ;
```

#### Sample ####

```Modula-2
IMPORT Foo, Bar, Baz;
```
#### compiles to ####
```
(IMPORT "Foo" "Bar" "Baz")
```

### Re-Export Node ###

```antlr
reExportNode :=
  '(' REEXPORT quotedLiteral+ ')'
  ;
```

#### Sample ####

```Modula-2
IMPORT Foo+, Bar+;
```
#### compiles to ####
```
(IMPORT "Foo" "Bar")
(REEXPORT "Foo" "Bar")
```

### Declaration Node ###

```antlr
declarationNode :=
  constDeclNode | varDeclNode | typeDeclNode | procDeclNode
  ;
```

### Constant Declaration Node ###

```antlr
constDeclNode :=
  '(' CONST idNode exprNode typeIdNode? ')'
  ;
alias typeIdNode = idNode ;
```

#### Samples ####

```Modula-2
CONST Foo = 42;
CONST Bar : INTEGER = -1;
```
#### compiles to ####
```
(CONST (ID "Foo") (EXPR (NUM 42)))
(CONST (ID "Bar") (EXPR (NEG (NUM 1))) (ID "INTEGER"))
```

### Variable Declaration Node ###

```antlr
varDeclNode :=
  '(' VAR idListNode typeIdNode ')'
  ;
```

#### Samples ####

```Modula-2
VAR foo : Foo;
VAR i, j : INTEGER;
```
#### compiles to ####
```
(VAR (ID "foo") (ID "Foo"))
(VAR (ID "i" "j") (ID "INTEGER"))
```

### Identifier List Node ###

```antlr
idListNode :=
  '(' ID quotedLiteral+ ')'
  ;
```

#### Sample ####

```
(ID "foo" "bar" "baz")
```

### Type Declaration Node ###

```antlr
typeDeclNode :=
  '(' TYPE idNode typeConstructorNode ')'
  ;
typeConstructorNode :=
  aliasTypeNode | derivedTypeNode | subrangeTypeNode |enumTypeNode |
  setTypeNode | arrayTypeNode | recordTypeNode | pointerTypeNode |
  opaqueTypeNode | procTypeNode
  ;
```

#### Generic Sample ####

```
(TYPE (ID "TypeIdent") ...)
```

### Alias Type Node ###

```antlr
aliasTypeNode :=
  '(' ALIAS baseTypeNode ')'
  ;
alias baseTypeNode = typeIdNode ;
```

#### Sample ####

```Modula-2
TYPE Foo = ALIAS OF Bar;
```
#### compiles to ####
```
(TYPE (ID "Foo") (ALIAS (ID "Bar)))
```

### Derived Type Node ###

```antlr
alias derivedTypeNode = typeIdNode ;
```

#### Sample ####

```Modula-2
TYPE Foo = Bar;
```
#### compiles to ####
```
(TYPE (ID "Foo") (ID "Bar))
```

### Subrange Type Node ###

```antlr
subrangeTypeNode :=
  '(' SUBR baseTypeNode lowerBound upperBound ')'
  ;
alias lowerBound, upperBound = exprNode ;
```

#### Sample ####

```Modula-2
TYPE Hour = [0..23] OF INTEGER;
```
#### compiles to ####
```
(TYPE (ID "Hour") (ID "INTEGER") (SUBR (EXPR (NUM 0))(EXPR (NUM 23))))
```

### Enumeration Type Node ###

```antlr
enumTypeNode :=
  '(' ENUM valueListNode baseTypeNode? ')'
  ;
alias valueListNode = idListNode ;
```

#### Samples ####

```Modula-2
TYPE Colour = ( Red, Green, Blue );
TYPE MoreColour = ( +Colour, Orange, Magenta );
```
#### compiles to ####
```
(TYPE (ID "Colour") (ENUM (ID "Red" "Green" "Blue")))
(TYPE (ID "MoreColour") (ENUM (ID "Orange" "Magenta") (ID "Colour")))
```

### Set Type Node ###

```antlr
setTypeNode :=
  '(' SET enumTypeIdNode ')'
  ;
alias enumTypeIdNode = typeIdNode ;
```

#### Sample ####

```Modula-2
TYPE ColourSet = SET OF Colour;
```
#### compiles to ####
```
(TYPE (ID "ColourSet") (SET (ID "Colour")))
```

### Array Type Node ###

```antlr
arrayTypeNode :=
  '(' ARRAY capacity baseTypeNode ')'
  ;
alias capacity = exprNode ;
```

#### Sample ####

```Modula-2
TYPE Str80 = ARRAY 80 OF CHAR;
```
#### compiles to ####
```
(TYPE (ID "Str80") (ARRAY (EXPR (NUM 80)) (ID "Colour")))
```

### Record Type Node ###

```antlr
recordTypeNode :=
  '(' RECORD baseTypeNode fieldListNode+ ')'
  ;
```

#### Samples ####

```Modula-2
TYPE Point = RECORD ( NIL )
  x, y : REAL
END; (*RECORD*)

TYPE ColourPoint = RECORD ( Point )
  colour : Colour
END; (*RECORD*)
```
#### compiles to ####
```
(TYPE (ID "Point")
  (RECORD (ID "NIL")
    (FIELD (ID "x" "y") (ID "REAL"))))
(TYPE (ID "ColourPoint")
  (RECORD (ID "Point")
    (FIELD (ID "colour") (ID "Colour"))))
```

### Field List Node ###

```antlr
fieldListNode :=
  '(' FIELD idListNode fieldTypeNode ')'
  ;
```

### Field Type Node ###

```antlr
fieldTypeNode :=
  typeIdNode | arrayTypeNode | pointerTypeNode | procTypeNode
  ;
```

### Pointer Type Node ###

```antlr
pointerTypeNode :=
  '(' POINTER targetTypeIdNode ')'
  ;
alias targetTypeIdNode = typeIdNode;
```

#### Sample ####

```Modula-2
TYPE FooPtr = POINTER TO Foo;
```
#### compiles to ####
```
(TYPE (ID "FooPtr") (POINTER (ID "Foo")))
```

### Opaque Type Node ###

```antlr
opaqueTypeNode :=
  '(' OPAQUE allocSize? ')'
  ;
alias allocSize = exprNode ;
```

#### Samples ####

```Modula-2
TYPE String = OPAQUE POINTER;
TYPE HashKey = OPAQUE [KeyBits DIV 8];
```
#### compiles to ####
```
(TYPE (ID "String") (OPAQUE))
(TYPE (ID "HashKey") (OPAQUE (EXPR (DIV (ID "KeyBits") (NUM 8)))))
```

### Procedure Type Node ###

```antlr
procTypeNode :=
  '(' PROCTYPE formalTypeList returnTypeNode ')'
  ;
formalTypeList :=
  formalTypeNode+ | emptyNode
  ;
alias returnTypeNode = typeIdNode ;
```

#### Samples ####

```Modula-2
TYPE BoolFunc = PROCEDURE () : BOOLEAN;
TYPE FooFunc = PROCEDURE ( Foo ) : INTEGER;
TYPE BarProc = PROCEDURE ( Bar; VAR Status );
TYPE WriteProc = PROCEDURE ( CONST ARRAY OF CHAR );

```
#### compiles to ####
```
(TYPE (ID "BoolFunc") (PROCTYPE () (ID "BOOLEAN")))
(TYPE (ID "FooFunc") (PROCTYPE (FT (ID "Foo")) (ID "INTEGER")))
(TYPE (ID "BarProc") (PROCTYPE (FT (ID "Bar")) (FT (VARP) (ID "Status"))))
(TYPE (ID "WriteProc") (PROCTYPE (FT (CONSTP) (ARRAYP) (ID "CHAR"))))
```

### Formal Type Node ###

```antlr
formalTypeNode :=
  '(' FT attrNode? idListNode+ structNode? typeIdNode ')'
  ;
attrNode :=
  '(' ( CONSTP | VARP ) ')'
  ;
structNode :=
  '(' ( ARRAYP | ARGLIST | CASTSEQ | CASTPTR ) ')'
  ;
```

### Procedure Declaration Node ###

```antlr
procDeclNode :=
  '(' PROC formalParamList returnTypeNode ')'
  ;
formalParamList :=
  formalParamNode+ | emptyNode
  ;
```

#### Samples ####

```Modula-2
PROCEDURE isFoo () : BOOLEAN;
PROCEDURE length ( str : String ) : LONGCARD;
PROCEDURE Open ( f : File; VAR s : Status );
PROCEDURE Write ( CONST s : ARRAY OF CHAR );

```
#### compiles to ####
```
(PROC (ID "isFoo") () (ID "BOOLEAN"))
(PROC (ID "length") (FP (ID "str") (ID "String")) (ID "LONGCARD"))
(PROC (ID "Open") (FP (ID "f") (ID "File")) (FP (VARP) (ID "s") (ID "Status")))
(PROC (ID "Write") (FP (CONSTP) (ID "s") (ARRAYP) (ID "CHAR")))
```
 
### Formal Parameter Node ###

```antlr
formalParamNode :=
  '(' FP attrNode idListNode+ structNode typeIdNode ')'
  ;
```

### Binding Declaration Node ###

```antlr
bindDeclNode :=
  '( BIND idToBind targetToBindTo ')'
  ;
alias idToBind, targetToBindTo = idNode ;
```

#### Samples ####

```Modula-2
CONST [TLIMIT] Capacity = 100;
PROCEDURE [LENGTH] length ( str : String ) : LONGCARD;
```
#### compiles to ####
```
(CONST (ID "Capacity) (EXPR (NUM 100)))
(BIND (ID "Capacity) (ID "TLIMIT"))
(PROC (ID "length") (FP (ID "str") (ID "String")) (ID "LONGCARD"))
(BIND (ID "length) (ID "LENGTH"))
```

## Implementation and Program Modules ###

### Program Module Node ###

```antlr
progNode :=
  '(' PROG idNode importNode* declarationNode* blockNode ')'
  ;
```

#### Generic Sample ####

```
(PROG (ID "Foobar")
  (IMPORT ...)
  (CONST ...)
  (VAR ...)
  (TYPE ...)
  (PROC ...)
  (BIND ...)
  (UNQ ...)
  (BLOCK ...))
```

### Implementation Module Node ###

```antlr
impModNode :=
  '(' IMPMOD idNode importNode* declarationNode* blockNode? ')'
  ;
```

#### Generic Sample ####

```
(IMPMOD (ID "Foobar")
  (IMPORT ...)
  (CONST ...)
  (VAR ...)
  (TYPE ...)
  (PROC ...)
  (BIND ...)
  (UNQ ...)
  (BLOCK ...))
```
