# Type Compatibility #

*Type compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be assigned to, copied to, passed to or used together in an expression with an entity *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>.

Type compatibility thus determines the compatibility of two entities by their associated types. The compatibility relation between any two entities is congruent to the compatibility relation of their types. Any compatibility relation is always transitive, but not necessarily commutative. There are five compatibility relations.

#### Assignment Compatibility ####

*Assignment compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be assigned to an entity *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `=:`&nbsp;symbol, pronounced *"assignment compatible to"*.

* *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> =: *e*<sub>*2*</sub>


#### Copy Compatibility ####

*Copy compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be copied to an entity *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `>:`&nbsp;symbol, pronounced *"copy compatible to"*.

* *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> >: *e*<sub>*2*</sub>


#### By-Value Passing Compatibility ####

*By-value passing compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be passed to a formal by-value parameter *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `≈:`&nbsp;symbol, pronounced *"by-value passing compatible to"*.

* *T*<sub>*1*</sub> ≈: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> ≈: *e*<sub>*2*</sub>


#### By-Reference Passing Compatibility ####

*By-reference passing compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be passed to a formal by-reference parameter *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `^:`&nbsp;symbol, pronounced *"by-reference passing compatible to"*.

* *T*<sub>*1*</sub> ^: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> ^: *e*<sub>*2*</sub>


#### Expression Compatibility ####

*Expression compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether two entities *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> and *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub> may be used together in a binary expression. The relation is commutative. It is denoted by the `○`&nbsp;symbol, pronounced *"expression compatible with"*.

* *T*<sub>*1*</sub> ○ *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> ○ *e*<sub>*2*</sub>


#### Hierarchy of Compatibility Relations ####

Assignment compatibility implies all other compatibility relations. Copy compatibility implies by-value passing compatibility. Passing compatibility implies expression compatibility.

* *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ≈: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ○ *T*<sub>*2*</sub>
* *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ^: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ○ *T*<sub>*2*</sub>


### Type Regimes ###

A type regime is a set of rules that govern type compatibility.

The following type regimes are in use

#### Strict Name Equivalence ####

Under strict name equivalence, types are equivalent if they are identical types.

* *T*<sub>*1*</sub> = *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


#### Super-Type Equivalence ####

Under super-type equivalence, a type is upwards compatible with its super-type, but a super-type is not downwards compatible with its subtype.

* *T*<sub>*1*</sub> **is-subtype-of** *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


#### Value Type Equivalence ####

Under value type equivalence, collection types are copy compatible if their value types are compatible.

* *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; *T*<sub>*collection*</sub> &and; **value-type** *T*<sub>*1*</sub> =: **value-type** *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>


#### Target Type Equivalence ####

Under target type equivalence, pointer types are compatible if their target types are compatible.

* *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; *T*<sub>*pointer*</sub> &and; **target-type** *T*<sub>*1*</sub> =: **target-type** *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub>


#### Structural Equivalence ####

Under structural equivalence, types are compatible if they have identical structure.

* *T*<sub>*1*</sub> &#8792; *T*<sub>*2*</sub> => *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


#### Limited Equivalence ####

A type regime is limited if it only applies to a subset of compatibility relations.


## Compatibility by Type Classification ##

Except for type `OCTETSEQ`, all types follow strict name equivalence by default.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*any*</sub> &#8726; *T*<sub>*octetseq*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

The type regime may further be relaxed depending on the classification of the type.


### Alias Type Compatibility ###

An alias type is always identical to the type of which it is an alias.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*any*</sub> | *T*<sub>*1*</sub> **is-alias-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> &equiv; *T*<sub>*2*</sub>


### Derived Type Compatibility ###

A derived type is by definition incompatible with the type from which it is derived.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*any*</sub> | *T*<sub>*1*</sub> **is-derivative-of** *T*<sub>*2*</sub> } : &not; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Anonymous Type Compatibility ###

Anonymous types with the same canonical type declaration are identical.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*anon*</sub> | *T*<sub>*1*</sub> **is-canonically-equal-to** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> &equiv; *T*<sub>*2*</sub>


### Enumeration Type Compatibility ###

Enumeration types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*enum*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Enumeration types further follow super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*enum*</sub> | *T*<sub>*2*</sub> **is-extension-of** *T*<sub>*1*</sub> &or; *T*<sub>*1*</sub> **is-subtype-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Set Type Compatibility ###

Set types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*set*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Set types further follow value type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*set*</sub> | **value-type** *T*<sub>*1*</sub> = **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>
* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*set*</sub> | **value-type** *T*<sub>*1*</sub> ⊂ **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>


### Array Type Compatibility ###

Array types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*array*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Array types further follow value-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*array*</sub> | **value-type** *T*<sub>*1*</sub> = **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>
* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*array*</sub> | **value-type** *T*<sub>*1*</sub> ⊂ **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>


### Record Type Compatibility ###

Record types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*record*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Extensible record types further follow limited super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*extrec*</sub> | *T*<sub>*2*</sub> **is-extension-of** *T*<sub>*1*</sub> } : *T*<sub>*2*</sub> ^: *T*<sub>*1*</sub> &and; &not; *T*<sub>*1*</sub> ^: *T*<sub>*2*</sub>


### Pointer Type Compatibility ###

Opaque pointer types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*opaque*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Other pointer types follow target type name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*pointer*</sub> &#8726; *T*<sub>*opaque*</sub> | **target-type** *T*<sub>*1*</sub> = **target-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Extensible record pointer types follow super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*recptr*</sub> | *T*<sub>*1*</sub> **is-extension-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Given pointer types *T*<sub>*1*</sub> and *T*<sub>*2*</sub>, *T*<sub>*1*</sub> is a type extension of *T*<sub>*2*</sub> if the target type of *T*<sub>*1*</sub> is a type extension of the target type of *T*<sub>*2*</sub>.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; *T*<sub>*recptr*</sub> : *T*<sub>*1*</sub> **is-extension-of** *T*<sub>*2*</sub> if *T*<sub>*1*</sub>&prime; **is-extension-of** *T*<sub>*2*</sub>&prime; <br> where *T*<sub>*1*</sub>&prime; = **target-type** *T*<sub>*1*</sub> &and; *T*<sub>*2*</sub>&prime; = **target-type** *T*<sub>*2*</sub>


### Procedure Type Compatibility ###

Procedure types follow structural equivalence.

* any two procedure types are compatible if their signatures match
* the type of a procedure is the anonymous procedure type that matches its signature


### Numeric Type Compatibility ###

Numeric types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*scalar*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Numeric subrange types follow super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*scalar*</sub> | *T*<sub>*1*</sub> **is-subtype-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Machine Type Compatibility ###

Machine types follow strict name equivalence only.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*machine*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Address Type Compatibility ###

Address types follow strict name equivalence only.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*address*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Literal Compatibility ###

The compatibility of a literal value cannot be determined by type because literals are not associated with any specific type. Instead, literal compatibility is defined as follows:

A literal value *L* is compatible with type *T* if *L* does not overflow *T* and if
* *L* is a character code literal and *T* is a character type, or
* *L* is a whole number literal and *T* is a machine type, cardinal type or integer type, or
* *L* is a real number literal and *T* is a real number type, or
* *L* is a non-empty structured literal and structurally equivalent to *T*

An empty structured literal *L* is compatible with type *T* if
* *L* is the empty string `""` and *T* &in; *T*<sub>*string*</sub>, or
* *L* is the empty collection `{}` and *T* &in; *T*<sub>*set*</sub> &cup; *T*<sub>*array*</sub> &#8726; *T*<sub>*string*</sub>

*Type compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be assigned to, copied to, passed to or used together in an expression with an entity *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>.

Type compatibility thus determines the compatibility of two entities by their associated types. The compatibility relation between any two entities is congruent to the compatibility relation of their types. Any compatibility relation is always transitive, but not necessarily commutative. There are five compatibility relations.

#### Assignment Compatibility ####

*Assignment compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be assigned to an entity *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `=:`&nbsp;symbol, pronounced *"assignment compatible to"*.

* *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> =: *e*<sub>*2*</sub>


#### Copy Compatibility ####

*Copy compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be copied to an entity *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `>:`&nbsp;symbol, pronounced *"copy compatible to"*.

* *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> >: *e*<sub>*2*</sub>


#### By-Value Passing Compatibility ####

*By-value passing compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be passed to a formal by-value parameter *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `≈:`&nbsp;symbol, pronounced *"by-value passing compatible to"*.

* *T*<sub>*1*</sub> ≈: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> ≈: *e*<sub>*2*</sub>


#### By-Reference Passing Compatibility ####

*By-reference passing compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether an entity *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> may be passed to a formal by-reference parameter *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub>. The relation is denoted by the `^:`&nbsp;symbol, pronounced *"by-reference passing compatible to"*.

* *T*<sub>*1*</sub> ^: *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> ^: *e*<sub>*2*</sub>


#### Expression Compatibility ####

*Expression compatibility* is a relation between two types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> that determines whether two entities *e*<sub>*1*</sub> of type&nbsp;*T*<sub>*1*</sub> and *e*<sub>*2*</sub> of type&nbsp;*T*<sub>*2*</sub> may be used together in a binary expression. The relation is commutative. It is denoted by the `○`&nbsp;symbol, pronounced *"expression compatible with"*.

* *T*<sub>*1*</sub> ○ *T*<sub>*2*</sub> &and; *e*<sub>*1*</sub> &in; *T*<sub>*1*</sub> &and; *e*<sub>*2*</sub> &in; *T*<sub>*2*</sub> &#8658; *e*<sub>*1*</sub> ○ *e*<sub>*2*</sub>


#### Hierarchy of Compatibility Relations ####

Assignment compatibility implies all other compatibility relations. Copy compatibility implies by-value passing compatibility. Passing compatibility implies expression compatibility.

* *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ≈: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ○ *T*<sub>*2*</sub>
* *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ^: *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> ○ *T*<sub>*2*</sub>


### Type Regimes ###

A type regime is a set of rules that govern type compatibility.

The following type regimes are in use

#### Strict Name Equivalence ####

Under strict name equivalence, types are equivalent if they are identical types.

* *T*<sub>*1*</sub> = *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


#### Super-Type Equivalence ####

Under super-type equivalence, a type is upwards compatible with its super-type, but a super-type is not downwards compatible with its subtype.

* *T*<sub>*1*</sub> **is-subtype-of** *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


#### Value Type Equivalence ####

Under value type equivalence, collection types are copy compatible if their value types are compatible.

* *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; *T*<sub>*collection*</sub> &and; **value-type** *T*<sub>*1*</sub> =: **value-type** *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>


#### Target Type Equivalence ####

Under target type equivalence, pointer types are compatible if their target types are compatible.

* *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; *T*<sub>*pointer*</sub> &and; **target-type** *T*<sub>*1*</sub> =: **target-type** *T*<sub>*2*</sub> &#8658; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub>


#### Structural Equivalence ####

Under structural equivalence, types are compatible if they have identical structure.

* *T*<sub>*1*</sub> &#8792; *T*<sub>*2*</sub> => *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


#### Limited Equivalence ####

A type regime is limited if it only applies to a subset of compatibility relations.


## Compatibility by Type Classification ##

Except for type `OCTETSEQ`, all types follow strict name equivalence by default.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*any*</sub> &#8726; *T*<sub>*octetseq*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

The type regime may further be relaxed depending on the classification of the type.


### Alias Type Compatibility ###

An alias type is always identical to the type of which it is an alias.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*any*</sub> | *T*<sub>*1*</sub> **is-alias-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> &equiv; *T*<sub>*2*</sub>


### Derived Type Compatibility ###

A derived type is by definition incompatible with the type from which it is derived.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*any*</sub> | *T*<sub>*1*</sub> **is-derivative-of** *T*<sub>*2*</sub> } : &not; *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Anonymous Type Compatibility ###

Anonymous types with the same canonical type declaration are identical.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*anon*</sub> | *T*<sub>*1*</sub> **is-canonically-equal-to** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> &equiv; *T*<sub>*2*</sub>


### Enumeration Type Compatibility ###

Enumeration types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*enum*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Enumeration types further follow super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*enum*</sub> | *T*<sub>*2*</sub> **is-extension-of** *T*<sub>*1*</sub> &or; *T*<sub>*1*</sub> **is-subtype-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Set Type Compatibility ###

Set types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*set*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Set types further follow value type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*set*</sub> | **value-type** *T*<sub>*1*</sub> = **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>
* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*set*</sub> | **value-type** *T*<sub>*1*</sub> ⊂ **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>


### Array Type Compatibility ###

Array types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*array*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Array types further follow value-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*array*</sub> | **value-type** *T*<sub>*1*</sub> = **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>
* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*array*</sub> | **value-type** *T*<sub>*1*</sub> ⊂ **value-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> >: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> >: *T*<sub>*1*</sub>


### Record Type Compatibility ###

Record types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*record*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Extensible record types further follow limited super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*extrec*</sub> | *T*<sub>*2*</sub> **is-extension-of** *T*<sub>*1*</sub> } : *T*<sub>*2*</sub> ^: *T*<sub>*1*</sub> &and; &not; *T*<sub>*1*</sub> ^: *T*<sub>*2*</sub>


### Pointer Type Compatibility ###

Opaque pointer types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*opaque*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Other pointer types follow target type name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*pointer*</sub> &#8726; *T*<sub>*opaque*</sub> | **target-type** *T*<sub>*1*</sub> = **target-type** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Extensible record pointer types follow super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*recptr*</sub> | *T*<sub>*1*</sub> **is-extension-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Given pointer types *T*<sub>*1*</sub> and *T*<sub>*2*</sub>, *T*<sub>*1*</sub> is a type extension of *T*<sub>*2*</sub> if the target type of *T*<sub>*1*</sub> is a type extension of the target type of *T*<sub>*2*</sub>.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; *T*<sub>*recptr*</sub> : *T*<sub>*1*</sub> **is-extension-of** *T*<sub>*2*</sub> if *T*<sub>*1*</sub>&prime; **is-extension-of** *T*<sub>*2*</sub>&prime; <br> where *T*<sub>*1*</sub>&prime; = **target-type** *T*<sub>*1*</sub> &and; *T*<sub>*2*</sub>&prime; = **target-type** *T*<sub>*2*</sub>


### Procedure Type Compatibility ###

Procedure types follow structural equivalence.

* any two procedure types are compatible if their signatures match
* the type of a procedure is the anonymous procedure type that matches its signature


### Numeric Type Compatibility ###

Numeric types follow strict name equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*scalar*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>

Numeric subrange types follow super-type equivalence.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*scalar*</sub> | *T*<sub>*1*</sub> **is-subtype-of** *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; &not; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Machine Type Compatibility ###

Machine types follow strict name equivalence only.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*machine*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Address Type Compatibility ###

Address types follow strict name equivalence only.

* &forall; *T*<sub>*1*</sub>, *T*<sub>*2*</sub> &in; { *T*<sub>*address*</sub> | *T*<sub>*1*</sub> = *T*<sub>*2*</sub> } : *T*<sub>*1*</sub> =: *T*<sub>*2*</sub> &and; *T*<sub>*2*</sub> =: *T*<sub>*1*</sub>


### Literal Compatibility ###

The compatibility of a literal value cannot be determined by type because literals are not associated with any specific type. Instead, literal compatibility is defined as follows:

A literal value *L* is compatible with type *T* if *L* does not overflow *T* and if
* *L* is a character code literal and *T* is a character type, or
* *L* is a whole number literal and *T* is a machine type, cardinal type or integer type, or
* *L* is a real number literal and *T* is a real number type, or
* *L* is a non-empty structured literal and structurally equivalent to *T*

An empty structured literal *L* is compatible with type *T* if
* *L* is the empty string `""` and *T* &in; *T*<sub>*string*</sub>, or
* *L* is the empty collection `{}` and *T* &in; *T*<sub>*set*</sub> &cup; *T*<sub>*array*</sub> &#8726; *T*<sub>*string*</sub>

The universal set literal `{*}` is compatible with any set type.

**Note** A language processor must not assign any type to a literal value until the value is assigned, copied, passed or used in an expression when the target type is known.
