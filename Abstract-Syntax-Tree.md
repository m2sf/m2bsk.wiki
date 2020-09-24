## Abstract Syntax Tree &mdash; S-Expression Grammar ##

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