FORTH is traditional considered an *untyped language*. And that is so, but it does not mean the Forth programmer could just forget about types. Instead the programmer had to decide what word to use up front that would tell the program how to interpret the data sitting on the stack. For instance, (in GForth) to add two integers the word needed is `+`, but to add two floating-point numbers the word required is `f+`. In effect then, FORTH is a *statically typed* language, it just shifts the burden of specifying types from the function arguments to the function name. Forth's approach is very beneficial in terms of explicitness and for simplifying the interpreter, but conversely the verbosity and readability of programs is negatively effected.

March takes the opposite approach. This feature more than any other sets March apart from FORTH. But it also expands the capabilities of the language with improving readability. By recognizing the types of arguments the language can be polymorphic, which is to say that word definitions are distinguished from one another not just by name, but also by the types of their arguments. These are called *type signatures* and are required for all March definitions.

**NOTE** *A type inference engine may be added to the language at a later time, which would make the type signatures optional. However even with an inference engine type signatures are not always optional. Moreover the help clarify the intent of a program, it's good to have them explicitly given in any case.*

**TODO: Need a better name for derived types ?**

In March, like any typed language, there are *concrete types* and *abstract types*. 

There are three kinds of *concrete types*. *Primitive types* are directly implemented in the host language, that is the language in which March is implemented. *Derived types* are defined as specific constraints or union sets of other types. And, *composite types* are defined as compositions of other types. In March the later are created from the *tuple* and *struct* (or *record*?) concrete types. 

Concrete types are also categorized by how they are represented in memory. They are either *value types* or *reference types*. Value types contain no memory references. They are self contained chucks of data. Where as referential types contain pointers to other objects in memory. The former are sometimes just called *values*, in contrast to to the more general term *objects*.

In contrast to concrete types there are also *abstract types*. An abstract type defines a general behavior for concrete types to follow. In other languages these are called *protocols*, *interfaces* or *type classes*. 

If you are like me, you prefer to get a quick overview of everything upfront, and then take in the details afterward. If so check out the [[A5 Cheetsheet]] before continuing.

# Primitive Types

## None

**TODO: Do we need none?**

The `none` type simply represents the concept of *nothing*, *not applicable* or *void*. In boolean comparisons it is treated the same as `false`.

## Boolean

**TODO: One type with two states or just two static types, a la Ruby?**

The `boolean` type is a core type with two states, `true` or `false`. In type signatures it is abbreviated as `bool` or simply `b`.

## Name (or Label?)

A name is an alphanumeric string of characters which has been assigned a number and stored in a global look-up table. They are used to name things such as arguments, variables and words. Labels are written as alphanumeric words followed or proceeded with a colon, `:`.

    10 :height jump

**TODO: Do we really need labels?** Derived types might be enough. For instance in the example above, instead using a label `:height` which must accounted for as the type signature of jump, e.g.`: jump (int :height -- ) ... ;` the api could instead define a type called `height`, e.g. `: height (int) ;`, define the word as `: jump (height --) ... ;` and then call `10 height jump`.

## Composite Types

Composite types are very similar to collections in that they contain instances of other types and partake of many the same type classes. But they are unlike collections they are *value types* rather then *reference types*.


## Functional Types

### Sequences

Sequences represent an on going stream of values. They're interfaces are almost exactly the same as lists, but they do not have a specific set of elements, rather the elements are generated. Sequences utilize the `succ` and `pred` functions (short for successor and predecessor, respectively) to determine their iterative values. They are implemented lazily to prevent infinite processing.

### Ranges

Ranges are simply a sub-type of sequences that have defined sentinels. Whereas sequences can go on indefinitely, ranges have bounds which they cannot go beyond.

  0..1 0...10

### Closures

Closures are ... To create a closure wrap the content in parenthesis.

    ( 2 + )

Whatever is inside the parenthesis is not immediately evaluated. It sits a kind of *stack snapshot* until utilized. For example, a closure can by processed as if it were it's own mini-stack.

    (1 2 +) call  -> 3

For this reasons they can be thought of as *substacks*.

Closures are very useful structures in March as they provide the means to build any collection type and also allow March to work with higher order functions.

    ( collections.list ) use 
    ( 1 2 3 ) list ( 1 + ) map  -> ( 2 3 4 ) list

In this example we have loaded the linked-list collection type available in the secondary libraries. Then created a linked-list using a stack and the `list` constructor word. We then map over the list applying a closure as a lambda expression `( 1 + )` to each element in the list to create a new list.

### Lambdas

Lambdas are blocks of code. They can be invoked and will run with their own "mini" stack.

    \( 1 2 + ) call
    => 3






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














### Key Maps

    ( 100 50 ) ( x' y' ) key

### Tables

Tables are a generalized type often called hashes or hash maps in other languages.
 
The simplest kind of table, consisting of one scalar value per label is generally called a *key-set* or *key-map* to differentiate it from more elaborate tables. Key-sets are easily formed using closure of alternating keys and values.

    ( a' 1  b' 2  c' 3 ) table

Mutli-column tables can be created using tuples for values.

    ( a' ( 1 2 3 ) b' ( 4 5 6 ) c' ( 7 8 9 ) ) table

Tables can have column headers too, just put a tuple of labels at the start.

    ( ( x' y' z' ) a' ( 1 2 3 ) b' ( 4 5 6 ) c' ( 7 8 9 ) ) table

Want to see something pretty cool? There is no reason we can't write a table in tabular format.

     ( ( x' y' z' ) 
    a' ( 1  2  3  )
    b' ( 4  5  6  )
    c' ( 7  8  9  ) ) table

Tables can be easily pivoted using the `pivot` word. After a pivot the above table would be equivalent to:

     ( ( a' b' c' ) 
    x' ( 1  4  7  )
    y' ( 2  5  8  )
    z' ( 3  6  9  ) ) table

PROBLEM: Can keys be anything but labels? That should be possible, other languages allow it. But then out column header form is problematic b/c that could be a key.







## Linked Lists

Many languages provide data structures for reference-based data types. March has them too. But March provided something more fundamental as well which makes designing custom constructs easy.

What is a linked list? 

    [  A  |  B* -]--[-> B  |  C* -]--[-> C  |  ~  ]

As it turns out a tuple is a generalization of a unidirectional link node. So we can make a linked-list as follows.

    { A { B { C ~ } } }

Of course, that isn't optimal for two reasons. It's type is still a tuple and it can report the proper size without writing a special and rather slow routine to calculate it. Nonetheless it is interesting to note.

    { A B C }

    () A cons B cons   --> ( A B )

    (:) A : B :

    {: A B C :}

    < A X Y { Z Q U V } >

    A ( X Y Z ) ( <- ) map-cons

         A
       ↙ ↓ ↘
      X  Y  Z

    1 ( X Y Z | + 1 ) #

         A
       ↙ ↑ ↘
      X  Y  Z


Trees are probably the most powerful of the special data types. Almost any other kind of data type can be implemented with a tree with vary features and efficiencies. As mentioned above all the general purpose collection types are implemented using trees. But sometimes you need just need an actual tree.

    ( r a b c ) tree
    ( r ( a a1 a2 ) ( b b1 b2 ) ( c c1 c2 ) ) tree

You might wonder why we can't just create a tree in the fashion of Lisp, e.g.

    [ [ a1 a2 ] [ b1 b2 ] [ c1 c2 ] ]

In fact we can create such a tree, but it is not exactly the same thing. These are *leafy-trees*. They only contain values at their extremities. All the tree nodes in between are simply branching nodes. Which accounts for the obvious fact that `r`, `a`, `b' and `c` are missing from the example.

### Graphs

Because March supports this flexible notation for the construction of trees. It is also as easy to create graphs. Graphs are a generalization on trees that allow branches to point backward --which is simply to say that nodes can be used more than once. Here than is the simplest of graphs:

    [ r -> r ]






## Bitmap

A bitmap is a raw window to memory. In some ways it can be thought of as an array of bits, or an array of bytes, but it is more flexible then this in that it can handle any segment size very easily.




## Special Types

When efficiency is of up-most importance, whether for speed or memory footprint, the smart collection types might be inadequate to the job. March provides a set of special purpose collection types. Keeping in mind each of these special types strengths and weaknesses is vital to proper usage. In return for their increased efficiencies, is a hefty sacrifice in features.

All data types can be initialized using the types associated `name(` compile-mode word.

    matrix( 1 2 3 )

## Custom Data Types

### Structs

    (name: string age: int+) struct

    ( str int ) ( 'name 'age ) struct

    ( "Tom" 50 ) assign

### Records












# CODE EXAMPLES

    fib 0 : 0
    fib 1 : 1
    fib int :
      copy 1 - swap 2 - +

That last part is a throw back to old school Forth and is a little bit hard to read, so lets see if we can make it easier. Instead of copy and swap we can refer to the stack as it was when we entered the function using $i where n is the index on the stack from 1 to n.

    1 -  $1 2 -  +

Or we could be even more explicit and set the top of stack to a variable.

    ( n ) !
    1 -  n 2 -  +


One of the great benefits of types is that words can be polymorphic/overloaded, so in general many fewer words are needed. For example:

    "1" "2" +
    => "12"

    1 2 +
    3



