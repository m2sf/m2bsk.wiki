## S-Expression Grammar ##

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