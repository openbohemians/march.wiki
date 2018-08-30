FORTH is considered an *untyped language*. Even so, this does not mean the Forth programmer can simply forget about types. Rather the programmer has to decide what words to use that properly handles the data sitting on the stack based on the type of data it represents. For instance, in GForth, to add two integers together the word needed is `+`, but to add two floating-point numbers the word required is `f+`. In effect then, FORTH is a *statically typed* language, it just shifts the burden of specifying types from the function arguments to the function names. Forth's approach is beneficial in terms of simplifying the code of the interpreter/compiler itself, but conversely the verbosity and readability of programs is negatively impacted.

March takes the opposite approach and embraces typed arguments. This feature more than any other sets March apart from Forth. And though it makes the interpreter/compiler more complicated, it so greatly expands the capabilities of the language while improving readability, it is well worth the extra overhead. By recognizing the types of arguments the language can be polymorphic, which is to say that word definitions can be distinguished from one another not just by name, but also by the types of their arguments. These are called *type signatures* and are required for all March definitions.

**NOTE** *A type inference engine may be added to the language at a later time, which would make the type signatures optional. However even with an inference engine type signatures are not always optional. Moreover they help clarify the intent of a program, it's good to have them explicitly given in any case.*

## What is a Type?

Fundamentally a type is a name given to a data structure which itself is defined by the word definitions that are defined to work with that data structure. It is possible to have different types utilizing the same data structure but differing only in name, this is not uncommon, but therere often new .

It may be surprising to learn that a type is little more than a label, or a "tag" in compiler parlance. It provides a name for what a piece of data is, but nothing more. It is only through implementation, via word definitions (functions), does a type take on a semantic significance and concrete substantiation.

```
: hour` <- int` hour
  24 mod

: minute` <- int` minute
  60 mod

: time` <- hour` minute` time
  pair ;
```

```
:: hour <- int
 : hour
     24 mod ;


:: minute <- int
 : minute
     60 mod ;


:: time <- hour minute
 : time ( hour minute -- time )
     pair ;


```



```
> 13 45 time
[ 13 14 ] :: time
```

Note `pair` returns a two element array or tuple.

...

```
    << 8#int 3#ary >> [ 1 2 3 ]

    << sym 25#str map >> { name: "Bob" }
```


...

In March, like any typed language, there are *concrete types* and *abstract types*. 

There are three kinds of *concrete types*. *Primitive types* are directly implemented in the host language, that is the language in which March is implemented. *Derived types* are defined as specific constraints or union sets of other types. And, *composite types* are defined as compositions of other types. In March the later are created from the *tuple* and *struct* (or *record*?) concrete types. 

Concrete types are also categorized by how they are represented in memory. They are either *value types* or *reference types*. Value types contain no memory references. They are self contained chucks of data. Where as referential types contain pointers to other objects in memory. The former are sometimes just called *values*, in contrast to to the more general term *objects*.

In contrast to concrete types there are also *abstract types*. An abstract type defines a general behavior for concrete types to follow. In other languages these are called *protocols*, *interfaces* or *type classes*. 

If you are like me, you prefer to get a quick overview of everything upfront, and then take in the details afterward. If so check out the [[A5 Cheetsheet]] before continuing.


## The Cell

The most fundamental data type in March is the *cell*. A cell is simply a *word* of memory. In Forth this is typically the CPU's word size, i.e. 32 bits on as 32-bit processor, 64 bits on a 64-bit processor, etc. Forth also has a the concept of a double-cell, for certain data that require twice the bit space. But March, being a strongly typed language, can handle any word size a CPU can support. On modern processors these are 8, 16, 32, 64 and 128 (limtedly). When targeting GPUs the cell sizes can be even larger. Essentially a cell is a unit of data with a size that the processor can handle per instruction call. Anything larger has to be handled over multiple instructions.

Memory chunks larger than the given cell size used to process them, we call *blocks*. Blocks are relative. A larger block can contain smaller blocks and/or a block can be composed of cells. It is simply a matter to perspective. For instance, an array of 16-bit integers is a block which contains N cells of 16 bits. (Technically *block* is a more general term than *cell*, as a cell can be considered a block too sans the context of processor word size.)

One the most fundamental types of cells is a *reference cell*, sometimes called a *link cell* or *pointer cell*. Reference cells are 32 bits in size (in most systems) and store a memory pointer. Reference cells allow for the construction of *linked data types*. A *node* cell is a cell that contains one or more reference cells and a value cell.

There are the elemental types that March works with. All other concrete types are built from these.

## Data Structures

    struct person
      name str50
      age int8
    ;



## Built-In Types

### Numbers

    Type           Concrete Sub-Types              Description                    

     Z             Z8 Z16 Z32 Z64      Z00        Integers          -∞ to ∞
     U             U8 U16 U32 U64      U00        Whole Numbers      0 to ∞
     I             I8 I16 I32 I64      I00        Positive Integers  1 to ∞
     F                F16 F32 F64 F128 F00        Floating Point             
     R                R16 R32 R64 R128 R00        Rational Numbers           
     C                    C32 C64 C128 C00        Complex Numbers            

### Symbols

Symbols are used ... Any word ending in a back-tick is a symbol.

    f`
    123`
    a1`
    RED`
    I64`

Symbols are useful for naming ...

March keeps a symbol table and assigns a unique number to each symbol upon first usage.





## Maps

Mappings, otherwise known as Hash Maps, have a literal notation of:

    { name1` value1 name2` value2 ... }

## Structures

    : person ( map -> struct )
      ( name` STRING
        age`  Z8
      ) struct ;

When creating a collection of records, there are two options for memory layout. They can be stored as multi-arrays, where each field is in it's own indexed collection, or they can be stored whole, with all the data in a unified block. 
The later notation is,

    50 # PERSON
 
To create an index-field,

    50 # PERSON i

???



## Pointers

A name is an alphanumeric string of characters which has been assigned a number and stored in a global look-up table. They are used to name things such as arguments, variables and words. Labels are written as alphanumeric words followed or proceeded with a colon, `:`.

    10 :height jump

**TODO: Do we really need pointes labels?** Derived types might be enough. For instance in the example above, instead using a label `:height` which must accounted for as the type signature of jump, e.g.`: jump (int :height -- ) ... ;` the api could instead define a type called `height`, e.g. `: height (int) ;`, define the word as `: jump (height --) ... ;` and then call `10 height jump`.


## Collections

An Array is a fixed size 

Literal notation...

    [ 1 2 3 ]

Linked list

    [· 1 2 3 ·]

Doubly-linked list 

    [: 1 2 3 :]

Binary Sort Tree

    [> 1 2 3 <]

### Boolean

True and false are handled uniquely by March. Like Forth 0 if false, and 1 is true,
and in March this is true for any type of number. However, all primitive-types have
true/false evaluations. This is generally called an objects falsey or truthy value.
For example, a collection is falsey if it is empty and truthy if not empty. Likewise
for String and Text types.

As a convenience `#f` and `#t` are 8-bit unsigned integers of 0 and 1.


## Dependent Types

New dependent types are often easily built from existing types.

    : TURN ( TYPE )
      0 3 N= ;

It is a simple word definition. The key distinction is in the *signature*, `( TYPE )`. This tells the March compiler that `TURN` is a new type.

## Composite Types

Composite types are very similar to collections in that they contain instances of other types and partake of many the same type classes. But they are unlike collections they are *value types* rather then *reference types*.

### Domain Language

**DEPRECATED: a domain language for type creation is an interesting idea, but I think it might be too complex for what we really need. Instead we are considering a automatic system, where March determines concrete types merely by usage.**

The idea of a domain language for type definitions is that one could use general characteristics, such as `sortable` or `unique` and the language would pick a concrete type that best matches these requirements. Because the programmer is not specifying a concrete type directly, there can be some flexibility as too what concrete types are actually chosen. For instance, if one specified `linkable`, then a linked-list is the obvious choice, but it would be possible to override this so a tree is used -- just so long as it meets the requirements of a "linkable" type. In other words, the idea is a DSL for abstract data types that March translates into actual concrete types.

All of these data structures can partake of the same specification language, and the interfaces of the resulting objects will be the same. The difference lies only in the underlying implementation based on the criteria given and the data types available.

Lets consider an example before we get into the details of the specifications. Lets say our program requires list.

    collection linkable

March's primary library would translate that type specification into a *binary search tree*. A tuple is an indexed array. It can hold any type of object, but is limited to a predetermined size. However, if March's secondary `linked-list` library was imported, then the same specification would instead result in a *linked-list* type. This list, unlike a tuple, is not

We could analyze the major characteristics of collection types and offer a small subset of general purpose collection types that do conform to such a system. In general collections have but a few major characteristics:

  * *size* - Collections with a fixed size can often be implemented with better performance than one with an indefinite size. 

  * *order* - Collections that are orderable may also be *indexable* and/or sortable. They also can be *successive*, i.e. the current node knows which node is next, and precessive, which is the opposite.

  * *uniqueness* - Collections that do now allow duplicate entries and are not ordered we know as sets.

  * *type* - Collections can also be limited by the type of object they may contain. For instance, a program may need a list of scores, so there is no need to allow any other type in the collection than a number. Still others may allow multiple types or any type at all.

  * *performance* - Collections may vary by prioritization of performance characteristics in memory and compute efficiency. Performance can vary for different operations such as access, insertion, deletion, duplication, etc.

In most strongly typed languages, collection types come in a variety of forms, all designed to target specific performance criteria. While March likewise can support such specialized types, it tries to utilize a common type that is well suited to most purposes. This eliminates the need for many of these special types except in the most extreme performance driven cases.

    type( collection of-integer indexable 1-10 sortable )

    type( collection of-number unique sortable )














## Special Types

When efficiency is of up-most importance, whether for speed or memory footprint, the smart collection types might be inadequate to the job. March provides a set of special purpose collection types. Keeping in mind each of these special types strengths and weaknesses is vital to proper usage. In return for their increased efficiencies, is a hefty sacrifice in features.

All data types can be initialized using the types associated `name(` compile-mode word.

    matrix( 1 2 3 )
