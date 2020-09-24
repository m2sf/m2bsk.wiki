## Abstract Syntax Tree ##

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