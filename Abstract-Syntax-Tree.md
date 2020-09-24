## AST S-Expression Grammar ##

### Compilation Unit ###

```antlr
compilationUnit :=
  '(' COMPUNIT filenameNode timestampNode digestNode moduleNode ')'
  ;
```

#### Sample ####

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
(FILENAME (ID "Foobar.def"))
```