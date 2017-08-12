## Subject and Intended Audience ##

The subject and purpose of this article is to demonstrate how to use an object oriented programming style in Modula-2, in particular the Oberon style of object oriented programming. The primary audience for this article are practitioners of languages where the dominant paradigm is object oriented programming and OOP terminology is heavily used. The article aims to translate concepts and terminology accordingly. Neither article nor choice of examples are meant to endorse any particular terminology or any particular approach to implementing object oriented concepts.

## Facilities in Support of OOP ##

The designer of classic Modula-2, Prof. Niklaus Wirth of the Swiss Federal Institute of Technology in Zurich, designed a later language called Oberon in which he replaced variant record types with extensible record types. Modula-2 R10 follows this approach by also replacing the unsafe and fragile variant record types of classic Modula-2 with Oberon style extensible record types. Whilst the objective in Oberon appears to have been the facilitation of object oriented programming, the primary objective in Modula-2 R10 is to provide a type safe and non-fragile alternative to variant records.

This objective notwithstanding, the facility of extensible record types is sufficient for the Oberon style of object oriented programming. It supports single inheritance, polymorphism, delegation, both static and dynamic dispatch and even dispatch by proxy such as employed in object request brokers and concurrent object systems. 

The Oberon style OOP is rather spartan without much syntactic sugar nor automatisms that save the programmer mundane tasks such as initialisation of method slots. But the absence of such features also offers choices that are otherwise precluded by such features. Most notably, the ability to implement dynamic dispatch makes the Oberon style more powerful than OOP languages that only support static dispatch.

Unlike Oberon, Modula-2 R10 does not provide any type test operator, nor special type guard syntax. Instead, the `CASE` statement is used to test the type of an instance of an extensible record type and act as a type guard.

## Terminology ##

Like Oberon, Modula-2 neither defines nor uses any OOP specific terminology. Entities are called what they have always been called. A type remains a type. A procedure remains a procedure. A record field remains a record field. A variable remains a variable and once allocated it may be referred to as an instance of a type. No classes, no methods, no members, no member functions, no objects. Instead a class is a record type, a method is a procedure, a member is a field, a member function is a procedure field and an object is an instance of a type.

The following list shows a selection of OOP buzzwords and their translations into conventional terminology used in Modula-2:

* class &rarr; record type
* base class &rarr; base type
* subclass &rarr; extension type
* method, handler &rarr; procedure
* method invocation &rarr; procedure call
* ivar, member &rarr; field
* method slot, member function &rarr; procedure field
* object &rarr; instance

However, given the purpose and intended audience for this article, commonly found OOP terminology will be used, especially in headlines, and then explained in a Modula-2 context. In particular, the Smalltalk metaphor of sending a message when calling a procedure that represents a method will be used when explaining how procedure calls are dispatched for the simple reason that one can dispatch a message or a call, but not a method. Instead the proper English verbs associated with the noun *"method"* are *"to use"* and *"to follow"* which are of no use when explaining the concept of dispatch.

## Defining a Base Class ##

In Modula-2 a class is realised as an extensible record type. A base class is an extensible record type that does not extend another type. The `RECORD` type constructor is used, specifying `NIL` as base type. This is necessary to tell the compiler to insert a hidden type tag field to facilitate type tests at runtime. Without the parentheses the resulting record type would not receive a hidden type tag field and would not be extensible.

```Modula-2
TYPE Point = RECORD ( NIL )
  x, y : REAL
END;
```
In the example above, a new extensible record type `Point` is defined with fields `x` and `y`, both are of type `REAL`.


## Defining a Subclass ##

In Modula-2 a subclass is realised as a record type extension. The `RECORD` type constructor is used, specifying a base type.

```Modula-2
TYPE ColourPoint = RECORD ( Point )
  colour : Colour
END;
```
In the example above, a new extensible record type `ColourPoint` is defined as an extension of type `Point`. The resulting extension type consists of fields `x` and `y` declared by its base type and additionally field `colour` declared by the extension type itself. In common OOP parlance, the extension type inherits the fields of its base type.

## Defining Methods ##

In Modula-2 a method slot is realised as a field of a procedure type.

```Modula-2
TYPE Point = RECORD ( NIL )
  x, y : REAL;
  draw : PROCEDURE ( Point )
END;
```

The method itself is realised as an ordinary procedure. In order to be able to associate it with a method slot, respective signatures must match.

```Modula-2
PROCEDURE Draw ( self : Point );
```

## Instantiating Objects ##

An instance of a record type may either be statically allocated at compile time, or dynamically at runtime.

### Static Allocation ###

To allocate a record statically a variable declaration is used.

```Modula-2
VAR point : Point;
```

In the above example a new instance `point` of type `Point` is statically allocated.

Because the allocation size of an instance of a base type will always differ from that of an extension type, the two are not assignment compatible.

```Modula-2
VAR
  point : Point;
  cPoint : ColourPoint;
...
point := cPoint; (* compile time error: incompatible types *)
cPoint := point; (* compile time error: incompatible types *)
```

However, an instance of an extension type may be passed **by reference** to a formal parameter of the base type.

```Modula-2
VAR  cPoint : ColourPoint;

PROCEDURE Init ( VAR self : Point );
...
Init(cPoint); (* parameter-passing compatible *)
```

A statically allocated instance of an extension type is by-reference parameter passing compatible with its base type, but the reverse is not the case.

```Modula-2
VAR  point : Point;

PROCEDURE SetColour ( VAR self : ColourPoint; colour : Colour );
...
SetColour(point); (* compile time error: NOT downwards compatible *)
```

### Dynamic Allocation ###

To allocate a record dynamically a pointer type whose target is the record type must first be defined.

```Modula-2
TYPE Point : POINTER TO PointDescriptor;

TYPE PointDescriptor = RECORD ( NIL )
  x, y : REAL;
  draw : PROCEDURE ( Point )
END;

VAR point : Point;
...
NEW point;
```

In the above example a new instance `point` of type `Point` is dynamically allocated.

Because the size of a pointer is always the same, a pointer whose target type is an extension type is assignment compatible with a pointer type whose target is its base type, but the reverse is not the case.

```Modula-2
TYPE Point : POINTER TO PointDescriptor;

TYPE PointDescriptor = RECORD ( NIL )
  x, y : REAL;
  draw : PROCEDURE ( Point )
END;

TYPE ColourPoint : POINTER TO ColourPointDescriptor;

TYPE ColourPointDescriptor = RECORD ( PointDescriptor )
  colour : Colour
END;

VAR
  point : Point;
  cPoint : ColourPoint;
...
NEW point;
NEW cPoint;

point := cPoint; (* upwards assignment compatible *)
cPoint := point; (* compile time error: NOT downwards compatible *)
```

A dynamically allocated instance of an extension type is always parameter passing compatible with a pointer type whose target is its base type, regardless of whether it is passed by value or by reference.

```Modula-2
PROCEDURE Draw ( self : Point );
PROCEDURE SetColour ( self : ColourPoint; colour : Colour );

VAR
  point : Point;
  cPoint : ColourPoint;
...
NEW point;
NEW cPoint;

Draw(cPoint); (* upwards parameter passing compatible *)
SetColour(point); (* compile time error: NOT downwards compatible *)
```

## Associating Methods with Objects ##

Methods need to be explicitly associated with their respective method slots. That is, procedures representing methods need to be specifically assigned to their respective procedure fields as part of instance initialisation. This is called procedure installation.

```Modula-2
PROCEDURE Init ( self : Point );
BEGIN
  self^ := { 0.0, 0.0, Draw };
END Init;

VAR point : Point;
...
NEW point;
Init(point); (* point^.draw now points to procedure Draw *)
```

## Invoking Methods ##

Once a procedure has been installed in the designated procedure field of an instance it can be invoked using common Modula-2 syntax.

```Modula-2
VAR point : Point;
...
NEW point;
Init(point);
point^.draw(point); (* invokes Draw(point) *)
```

In Smalltalk OOP parlance, `point` is called the *receiver* and `draw` is called a *message*. The message is said to be sent to the receiver.

## Message Dispatch ##

It is important to note that requests to invoke a method and the actual invocation of the method are not necessarily one and the same. Such a request may take the form of the invocation itself and there is then no practical difference between the two. However, the two may be decoupled and involve separate actions. For a more problem oriented view it helps to consider a generalised abstract model where the actual implementation details are hidden. One such abstraction that has been useful is the Smalltalk metaphor of message dispatch.

Under this metaphor, a request to invoke a method is called a *message*. The message consists of the method that is requested to run and any parameters to be passed. The object whose method is requested to run is called the *receiver* of the message. The handling of such method invocation requests is called *message dispatch*. There are two general approaches: static and dynamic message dispatch.

Under static message dispatch, the request takes the form of the actual procedure call and it is fixed at compile time. In this case sending a message and invoking a method are practically the same even though they are conceptually different.

Under dynamic message dispatch, request and invocation are decoupled. The request is first passed to a dispatcher which may then either immediately initiate the procedure call encoded in the message, or it may schedule it, in which case a scheduler will ultimately pick up the scheduled procedure call and cause the procedure to run. This is called dynamic message dispatch by proxy.

Most OOP languages automatically associate methods with instances upon instantiation or initialisation and there is no explicit method installation. This may seem convenient but it also means that the language determines how messages are dispatched. Some languages use static dispatch, some use dynamic dispatch. In Modula-2 how messages are dispatched is under the control of the programmer. Both static and dynamic dispatch, including dynamic dispatch by proxy can be easily implemented. The most appropriate methodology can be chosen on a case by case basis.

Basic examples of these general approaches to message dispatch are given below.

### Static Dispatch ###

The `draw` field in base type `Point` is an example of static message dispatch.

```Modula-2
TYPE Point : POINTER TO PointDescriptor;

TYPE PointDescriptor = RECORD ( NIL )
  x, y : REAL;
  draw : PROCEDURE ( Point )
END;
```

Although procedure installation takes place at runtime and therefore the installed procedure may also be replaced at runtime, the field itself cannot be changed. Procedure fields cannot be removed nor added at runtime and their signatures may not be changed at runtime. The set of messages that can be sent are determined at compile time. For this reason, the approach of using discrete procedure fields is called static message dispatch.

With static message dispatch, removing, adding or modifying messages can only be done by editing the source code and recompiling the program. If messages are removed from, added to or modified in the base class, then this will affect all client code that uses the base class. This is known as the fragile base class problem. An alternative for adding new messages is subclassing, but this can lead to a plethora of subclasses which obfuscates the true logic hierarchy and client code already using the classes we sought to patch by subclassing will have to be reworked to use the new subclasses instead.

In an ideal world we could remove, add and modify messages at will without making any changes to existing classes nor client code. This is actually possible and the means to achieve it is called dynamic message dispatch.

### Dynamic Dispatch ###

Dynamic message dispatch is the ability to remove, add and modify messages at runtime without changing the classes for which the messages are intended. To implement dynamic message dispatch we require a procedure field for a generic message dispatch procedure.

```Modula-2
TYPE Point : POINTER TO PointDescriptor;

TYPE PointDescriptor = RECORD ( NIL )
  x, y : REAL;
  sendMsg : PROCEDURE ( Point, Message )
END;

PROCEDURE Dispatch ( self : Point; CONST msg : Message );
```

To make the dispatch procedure generic requires it to accept different types of messages without changing its signature. This can be achieved by encoding each message's procedure pointer and parameters in a record type extension of a single base type that represents all messages.

```Modula-2
TYPE Message = RECORD ( NIL ) END;

TYPE DrawMsg = RECORD ( Message )
  draw : PROCEDURE ( Point )
END;

TYPE SetColourMsg = RECORD ( Message )
  setColour : PROCEDURE ( Point, Colour );
  colour : Colour
END;
```

Since extension types are upwards parameter passing compatible with their base type when passed by reference, instances of types `DrawMsg` and `SetColourMsg` can be passed to the formal `Message` parameter of procedure `Dispatch`.

```Modula-2
PROCEDURE Dispatch ( self : Point; CONST msg : Message );
...
VAR
  drawMsg : DrawMsg;
  setColourMsg : SetColourMsg;
...
Dispatch(cPoint, setColourMsg);
Dispatch(cPoint, drawMsg);
```

In the above example, instances of type `DrawMsg` and `SetColourMsg` are both passed to formal parameter `msg` which is of type `Message`. As a result, within the body of procedure `Dispatch` parameter `msg` may refer to different types of messages. To discriminate between different message types, the `CASE` statement is used.

```Modula-2
PROCEDURE Dispatch ( self : Point; CONST msg : Message );
BEGIN
  CASE msg OF
  | DrawMsg : msg.draw(self)
  | SetColourMsg : msg.setColour(self, msg.colour)
  END;
END Dispatch;
```

Note that the message fields `draw`, `setColour` and `colour` are not present in the base type. These fields are only addressable within the scope of the `CASE` statement. At each label of the `CASE` statement, the actual type of `msg` has been determined and within the scope of the label the fields of the actual type can therefore be addressed. If it were not for the `CASE` statement determining the actual type of `msg`, any reference to a field not present in type Message would cause a compile time error.

```Modula-2
PROCEDURE Dispatch ( self : Point; CONST msg : Message );
BEGIN
  msg.draw(self) (* compile time error: undefined field draw *)
```

When new messages are added to a type, a new dispatch procedure needs to be added that will dispatch them but call the previous dispatch procedure for all other messages. The type's dispatch method slot then needs to be initialised with the new dispatch procedure.

```Modula-2
PROCEDURE NewDispatch ( self : Point; CONST msg : Message );
BEGIN
  CASE msg OF
  | NewMessage1 : msg.newMsg1(self, args ...)
  | NewMessage2 : msg.newMsg2(self, args ...)
  ...
  ELSE
    Dispatch(self, msg)
  END (* CASE *)
END NewDispatch;
...
cPoint^.sndMessage := NewDispatch;
```

Under static message dispatch sending a message is a simple thing to do because it is identical to the actual procedure call. By contrast, under dynamic message dispatch a message must first be set up before it can be sent.

```Modula-2
VAR msg : SetColourMsg;
...
(* setting up a message *)
msg := { SetColour, Colour.green };

(* sending the message *)
cPoint^.sndMessage(cPoint, msg);
```

## Shorthand Syntax for Method Invocation ##

In most OOP languages the syntax used for method invocation omits the first parameter of the method in the argument list and uses it instead as a qualifier.

```
firstArg.method(remainingArgs)
```

Modula-2 provides shorthand syntax that follows this form.

A method invocation of the form
```Modula-2
instance^.method(instance, arg2, arg3, ...);
```
may be abbreviated and is equivalent to
```Modula-2
instance.method(arg2, arg3, ...);
```