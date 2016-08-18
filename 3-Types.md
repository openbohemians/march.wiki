March is a strongly typed language. This feature more than any other sets March apart from FORTH. By recognizing types the language can be polymorphic, which is to say that word definitions are distinguished from one another not just by name, but also by the types of their arguments. These are called *type signatures* and are required for all definitions.

**NOTE** *A type inference engine is planned for the language at a later time, which would make the type signatures optional. However even with an inference engine type signatures are not always optional. Moreover the help clarify the intent of a program, it's good to have them explicitly given in any case.*

**TODO: Need a better name for derived types ?**

In March, like any typed language, there are *concrete types* and *abstract types*. 

There are three kinds of *concrete types*. *Primitive types* are directly implemented in the host language, that is the language in which March is implemented. *Derived types* are defined as specific constraints or union sets of other types. And, *composite types* are defined as compositions of other types. In March the later are created from the *tuple* and *struct* (or *record*?) concrete types. 

Concrete types are also categorized by how they are represented in memory. They are either *value types* or *reference types*. Value types contain no memory references. They are self contained chucks of data. Where as referential types contain pointers to other objects in memory. The former are sometimes just called *values*, in contrast to to the more general term *objects*.

In contrast to concrete types there are also *abstract types*. An abstract type defines a general behavior for concrete types to follow. In other languages these are called *protocols*, *interfaces* or *type classes*. 

If you are like me, you prefer to get a quick overview of everything upfront, and then take in the details afterward. If so check out the [[A5 Cheetsheet]] before continuing.

# Primitive Types

## Nil

**TODO: Do we need nil?**

The `nil` type simply represents the concept of *not applicable* or *void*. In boolean comparisons it is treated the same as `false`.

## Boolean

**TODO: One type with two states or just two static types, a la Ruby?**

The `boolean` type is a core type with two states, `true` or `false`. In type signatures it is abbreviated as `bool` or simply `b`.

## Name (or Label?)

A name is an alphanumeric string of characters which has been assigned a number and stored in a global look-up table. They are used to name things such as arguments, variables and words. Labels are written as alphanumeric words followed or proceeded with a colon, `:`.

    10 :height jump

**TODO: Do we really need labels?** Derived types might be enough. For instance in the example above, instead using a label `:height` which must accounted for as the type signature of jump, e.g.`: jump (int :height -- ) ... ;` the api could instead define a type called `height`, e.g. `: height (int) ;`, define the word as `: jump (height --) ... ;` and then call `10 height jump`.

## Bitmap

A bitmap is a raw window to memory. In some ways it can be thought of as an array of bits, or an array of bytes, but it is more flexible then this in that it can handle any segment size very easily.

# Numerical Types

March represents numbers in a rather unique way. All numeric types have upper and lower bounds and a precision. What is most interesting about specifying numbers in March is that it is unnecessary to specify the underlying data structure used. In other languages the salient point is to define the bit-size of the numerical type, e.g. `int8`, `uint16` or `float64`. Even if not specifically given, a default bit-size remains. In March, the salient point is not the bit-size but the actual requirements of the program. A number type specifies exactly what is needed numerically and March takes care of determining the best underlying structure to provide it.

Numbers come in four basic types: *integral*, *rational*, *floating point* and *complex*. Each of these can  can also be *rotational*. In March it is common to create abstract types to ensure 

## Integral Numbers

*Integral numbers* are the numbers we use to count, hence they are sometimes called the counting numbers. Starting at one, they proceed upward in an orderly fashion in natural succession, i.e. 1, 2, 3, and so on. For this reason, along with the number zero, they are also called the *natural numbers*. It's an apropos name since natural numbers are the basis for all other numbers. In March natural number are represented as one would expect.

    0 1 100 1,000 1_000

Since spacing is significant in March, commas and underscores are acceptable ways to make numbers easier to read without altering their meaning.

    integer.positive
    integer.negative
  
### Fractions

March natively supports fractions, often called *quotients* or *rationals* by other languages, but there are some important distinctions. First, in March fractions are always less than one (which is why we call them fractions). Secondly March supports varying sizes of this data structure where-by the word size is divided into two, one part for the denominator and another for the numerator. So for instance a 16-bit fraction can track a unit as small as 1/256th parts, a 32-bit fraction, 1 in 4,294,967,296 and a 64-bit fraction 1 in 18,446,744,073,709,551,616.

Fractions are written in `n/d` notation.

    1/2 3/4 99/100

Type names for fractions are:

    fraction.positive
    fraction.negative


### Mixed Numbers

Now that we have Integers and Fractions, March combines these two to form a new type called a *Mixed Number*. These have an easy to understand literal form of `w+n/d`.

    1+1/2 99+99/100 0+1/4 

The types names

    number           (abstract)
    number.positive
    number.negative


## Imaginary Numbers

Imaginary numbers are ...

    3i  -2i  1/2i  3.2i


## Complex Numbers

Complex number are composed of two numbers, calculated by <b>a + b<i>i</i></b>, where *i* is the square root of negative one. Shorthand for complex is simply `c`. Complex numbers are a compound types, which is to say they literally contain two numbers of other types. Complex numbers can be represented literally in the language using a compact notation (by compact we mean that no spaces can be present), e.g.

    2+3i
    -1+2i 
    1.5+2.3i
    1/2+10/5i

Types names

    complex
    complex.positive
    complex.negative


### Floating Point

**TODO: Not too keen on the `f` suffix. Better way?**

[Floating point numbers](http://en.wikipedia.org/wiki/Floating_point) are used to represent an approximation of a real number. Precision for a floating point is only a minimum average, because floating point numbers do not have uniform spacing. Floating point numbers are useful when an *approximation* is satisfactory. Floating point number's are in decimal format using a `.` and must end with an extraneous zero.

    1.00 10.00 1,000.00 .020

Notice that all of these numbers end with a mathematically unnecessary zero. This is how March knows to use a floating-point data structure instead of a quotient. These examples are all standard precision float-point numbers -- a 32 bit data structure. To increase precision to a 64-bit *double* add another zero.

    1.000 10.000 1,000.000 0.0200

Add yet another zero for *long double* or *double double* precision (80 or 128 bits depending on underlying hardware). 

    1.0000 10.0000 1,000.0000 0.02000

Technically this could be allowed to continue indefinitely to support any precision. But in practice precision beyond 80 bits, and especially 128 bits, are more precise than almost any practical application, and thus are the limits of support in FPUs. To be clear, the 80 bit standard, used by Intel, has about 18 decimal digits of precision, and the 128 bit standard has around 33 to 36 decimal digits of precision, depending on the specific implementation.

**NOTE: We might go as far as to support 256-bits in the future, but certainly there can't be any good reason to go beyond that. Also, we should point out the March does not support the 16-bit *half* standard, as it limitations are too severe for most cases.**


### Currency

** TODO: Currency might be a better as a separate library. The reason is because we should probably support a wide variety of currencies, in their various intricacies. i.e. U.S. currency will understand dollars and cents vs UK currency in pounds and pence, etc. Perhaps this in not necessary and decimal system is enough. We shall see. **
 
Currency is a sub-type of rational that always uses factors of ten in the denominator. Currency, unlike floating point is perfectly precise for currency transactions. Currencies are recognized by a proceeding currency symbol. In the United States, for example, the symbol is `$`, e.g. `$9.95` and `$10,000`. The type name is simply `currency`, but can be abbreviated by an isolated currency symbol.

    withdraw: (account $ -> $) :
      ...


### Bases

Numbers can be given in different bases by prefacing the number with a the base followed by the letter `b`. March supports up to base 36. (We may try to support up 64 in the future.)

    8b00011111  6b51  8b57  16b1F

Alternately the traditional approach of a zero followed by a base letter can be used: `b` for binary, `t` for ternary, `q` for quaternary, `s` for senary, `o` for octal and `x` for hexadecimal.

    0b00011111  0s51  0o57  0x1F

(The `o` was always optional for octal, should we support that too?)


### Built-in Numerical Abstractions

Certain abstract number types are commonly used, so built-in.

  * `i` / `int` / `integer` - Integral numbers from -infinity to +infinity.

  * `n` / `nat` / `natural` - Integral numbers from 1 to +infinity.

  * `w` / `whole` - Whole numbers are integral numbers from 0 to +infinity.

  * `r` / `ratio` / `rational` - Any rational number from -infinity to infinity w/ arbitrary precision.

Here is a list of all the abstract numeric types:

    NAME       SHORT NAME           LONG NAME                          RANGE & PRECISION

    zero       0                    zero                               0  0  1

    nat        n                    natural                            0  N  1
    unt        u                    unnatural                         -N  0  1

    int        z                    integer                           -N  N  1
    int+       z+,                  integer.positive                   1  N  1
    int-       z-                   integer.negative                  -N -1  1
    int*       z*                   integer.non-negative               0  N  1
    int~       z~                   integer.non-positive              -N  0  1

                                    fraction                          -1  1  0.N

    quo        q                    quotient                          -N.N  N.N  0.N
    quo+       q+                   quotient.positive                  1    N.N  0.N
    quo-       q-                   quotient.negative                 -N.N -1    0.N
    quo+0      q+0                  quotient.non-negative              0    N.N  0.N
    quo-0      q-0                  quotient.non-positive             -N.N  0    0.N

    float      fp                   floating-point

    imaginary  ix                   imaginary
    complex    c                    complex

    real       r                    number                            int  | quo  | complex | float

    money      m, $                 currency


## Collection Types

There are far too many collection types in existence and far too many nuances in their implementations to provided anything approaching a comprehensive selection of collection types. So March does the next best thing. March's primary library provides a very small set of general purpose data structures that are well suited to the vast majority of use cases, while secondary and third-party libraries provide special purpose data structures when specific performance characteristics are paramount.

Underneath the hood, collections are implemented either as HATs or BSTs. Conceptually as *Binary Search Trees*. Practically however they are implemented as <i>T*-Trees</i>. Lets consider an example, take the list `[1 2 3 4 5 6]`. If the segment size of each node is two, then the collection would be represented as:

          [3 4]
         /     \
      [1 2]   [5 6]

Why would we want to represent a list this way? In functional languages, lists are typically *linked lists*. Linked lists are easily altered --simply link in another node, but they have terrible access times. Finding an item in a linked list takes O(n) time. Still other languages implement lists as *arrays*. These are very good at access, O(1) time, but alteration falls of a cliff at O(n). March's HATs and BSTs, on the other hand, are easily altered and yet can still locate items quickly, O(d) for HATs and O(log n/s) for BSTs. This strikes a remarkably good balance between access and alteration. Roughly speaking we are getting 80% of the performance without any of the pain.

**TODO: I am up in the air about what to about arrays and lists. I want near O(1) for everything but it doesn't seem possible.**

### Arrays

Arrays are a randomly accessible ordered collection of objects. They are essentially the same as Tuples, but are by reference rather than by value. This means they can contain any type of object, not just value types. 

Arrays are useful for integer indexed lookup tables. But arrays are not dynamic and have terrible performance for for adding new elements once created. For this reason March's arrays do not even allow it. Instead that privilege of left to the HAT.

Arrays have no literal notation in the language so they must be expressed as closures or HATs followed by the `array` constructor word,

    ( 1 2 3 ) array

The simply reason arrays have no literal notation is that HATs are almost always the better choice, and can be easily converted to arrays if required.

### Hats (Stacks)

Hats are the mainstay of collection types. They can hold any type and be easy scale to large sizes. 
Stacks are written with square brackets, `[`...`]`, e.g.

    [ 1 2 3 2 1 ]


### Sets

Sets are like lists but they cannot contain duplicate elements. Duplicates are determined by *hash equality*. By definition, sets are also not ordered collections, however order is retained in March to address the use cases where is would be useful (this saves us from having to have yet another type).

Sets are collection of values that contain no duplicates. They have a literal notation using curly brackets, `{`...`}` just as they do in mathematics, but the elements are separated by whitespace instead of commas.

    { 1 2 3 4 5 }

### Tables

Tables (also called *key sets*) are also written with curly brackets but arrows are used to separate keys from values.

    { a -> 1  b -> 2  c -> 3 }

TODO: Maybe we just use `{: a 1  b 2  c 3 :}` instead?

Tables are somewhat like functions. In fact, it is not a far stretch to say tables are to functions as lists are to sequences. Given a key they will return a value that is associated with that key.

    [(a 1) (b 2)] table
    a get  -> 1




## Textual Types

### Character

A character is a code-point of an encoding. For example, UTF-8 is a variable-width encoding that can represent every character in the Unicode character set, whose first 7-bit code-points correspond to traditional ASCII. Every character therefore has two pieces of information: the encoding and the code-point. Characters are refereed to as `char` in March.

### String

March has two types of strings, the first string type is nothing more than a char vector. This is very similar to how c/c++. The other string type is the same with the exception of an additional designation of a special encoding. However, for March the char vector is almost entirely handled beyond the purview of the programmer. Instead a `text` type is used.

### Encoding

An encoding is a simply a special linked header that has a enumerated type and a reference to a String (or Bitmap).

### Text

Text is an abstraction on top of strings and encodings that place them into a tree structure. These are sometimes called *ropes*. When ever literal double-quote notation is used in March a Text instance is created.

    "Hello World"

Text, unlike char vectors also have an encoding. So it is possible to work a different encoding from the primary encoding.


TODO: How to handle text styles? A style mask? Or one style set per text node?

## Graph Types

### Trees

Trees are also written with square brackets but use arrows to separate roots from their branches.

    [ r -> a b c ]
    [ r -> [ a -> a1 a2 ] [ b -> b1 b2 ] [ c -> c1 c2 ] ]

You might wonder why we can't just create a tree in the fashion of Lisp, e.g.

    [ [ a1 a2 ] [ b1 b2 ] [ c1 c2 ] ]

In fact we can create such a tree, but it is not exactly the same thing. These are *leafy-trees*. They only contain values at their extremities. All the tree nodes in between are simply branching nodes. Which accounts for the obvious fact that `r`, `a`, `b' and `c` are missing from the example.

Trees are a branching data structure composed of nodes. Nodes contain a value and pointers to one or more other nodes. Nodes with only one value and one link form *linked lists*. (Can we call them *vines*? ^_^) Nodes can also point backward, at prior nodes along the same branch forming bidirectional links. These are called *navigational trees* since they allow the structure to be navigated in either direction. ... blah blah ... form *graphs*. 

    {4 tree navigable}

This would define a bidirectional tree with four links per node.

### Graphs

Because March supports this flexible notation for the construction of trees. It is also as easy to create graphs. Graphs are a generalization on trees that allow branches to point backward --which is simply to say that nodes can be used more than once. Here than is the simplest of graphs:

    [ r -> r ]


## Composite Types

Composite types are very similar to collections in that they contain instances of other types and partake of many the same type classes. But they are unlike collections they are *value types* rather then *reference types*.

### Tuples

Tuples can contain any type of element but their size is part of their type signature. So a 2-tuple is not considered the same type as a 3-tuple. Tuples are designed to be relatively small. If you need a collection with 100 elements, unless it will be only be used for look-up, the tuple is not the appropriate type. Typically tuples are used for pairs and triplets, e.g. map coordinates or RGB color codes.

    1:2:3

TODO: How are tuples written?

Tuples are akin to anonymous Structs --where a structs elements are all given reference labels, a tuple's elements are simply ordered.

### Structs (or Records?)

...

### Matrices

To speed numerical calculations March can handle numerical collections with a special type of collection called a matrix. Matrices have a fixed size, fixed number of dimensions and are immutable. One dimensional matrices are also called *vectors*, however one dimensional matrices can also have an orientation. Row matrices are the default. To convert a row matrix to a column matrix call the `transpose` word on it, or just `t` for short. 

    | 1 2 3 | t

    | 1 2 3 || 3 4 5 ||| 1 2 3 || 3 4 5 | t

Multiple dimensions are specified via nesting

    [ [ 1 2 3 ] [ 6 7 8 ] ]

    [ [ [ 1 2 3 ] [ 6 7 8 ] ] [ [ 1 2 3 ] [ 6 7 8 ] ] ]

Because of the specific limitations compared to arbitrary collections, it is sometimes better to use a different collection type even if it contains only numbers.

Matrices can be thought of simply as a table of values with any number of dimensions. A one dimension matrix is very much like a list, but matrices are not represented in memory in the same way. Unlike lists, matrices are generally small in size. A list could easily have 10,000 items. Matrices, on the other hand, are almost always limited to just a few items in any direction. Here's a visualization of a 3 x 3 matrix.

   | a b c |
   | d e f |
   | g h i |

Matrices can be created syntactically by nesting lists and then casting them to matrix type.

    [ [ 1 2 3 ] [ 4 5 6 ] [ 7 8 9 ] ] matrix

Matrices can contain any type the is represented by a fixed size number. So symbols and characters can also be used.

    [ :a :b :b ]

    [ 'a' 'b' 'c' ]

Matrices are a very specialized type of collection. They can only hold *value types* and they must all be of the same type. Matrices can be multi-dimensional. One-dimension matrices are typically called *vectors*. Vectors can be of two kinds, `column` or `row`.

    [ 1 2 3 ]

    [| a b | b c |]

    [ a:b x:y:z ]  -> error: type mismatch

Matrices are very fast at numerical calculations.


## Functional Types

### Sequences

Sequences represent an on going stream of values. They're interfaces are almost exactly the same as lists, but they do not have a specific set of elements, rather the elements are generated. Sequences utilize the `succ` and `pred` functions (short for successor and predecessor, respectively) to determine their iterative values. They are implemented lazily to prevent infinite processing.

### Ranges

Ranges are simply a sub-type of sequences that have defined sentinels. Whereas sequences can go on indefinitely, ranges have bounds which they cannot go beyond.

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



## Structs

    (name: string age: int+) struct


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





### Writing Numbers

Numbers are written mainly as one expect. Integers are simply numerals, `1`, `10`, `1000`. To help read large numbers, digits can be separated by `'` without effecting the meaning.

Rational numbers are written either a fractions, `1/2`, `10/1000`, etc. or in decimal point notation: `0.1` `0.01`, `0.625`, &c. Repeating can be designated by type the repeating numerals at least twice and appending a `+`, e.g. `0.33+`.

March also understands complex numbers, in the form of `9+9i` where the `9` is any number.

### Characters

  char: a

  `a

### Text, Strings and Characters

Text is written between double quotes.

    "HELLO WORLD"

Strings are not the same as Text. Strings are essentially character vectors. They can be written using single quotes.

    'HELLO WORD'

While single characters are the same but with only one code point.

    'H'

Strings are not generally used, unless speed is of paramount importance.


----

Collections are the staple collection types that will typically be used in the development of a March program. But if there are very specific performance requirements, other collection types may come into play.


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



## Special Types

When efficiency is of up-most importance, whether for speed or memory footprint, the smart collection types might be inadequate to the job. March provides a set of special purpose collection types. Keeping in mind each of these special types strengths and weaknesses is vital to proper usage. In return for their increased efficiencies, is a hefty sacrifice in features.

All data types can be initialized using the types associated `name(` compile-mode word.

    matrix( 1 2 3 )



## Custom Data Types

### Structs

    ( str int ) ( 'name 'age ) struct

    ( "Tom" 50 ) assign

### Records


### Others


-------

**MOVE THESE TO A DATA STRUCTURES / TYPES PAGE**

### Matrices

Matrices are high-performance collections suited to mathematical calculation and large data storage. They are limited in that they can only hold *value types* and those types must all be the same. Matrices are provided for cases when speed is of greatest significance. 

Containers/Tuples can be transformed in matrices with the `matrix!` word.

    matrix( 1 2 3 )

However matrices are more efficiently written using square brackets.

    [ 1 2 3 ]

One-dimension matrices are generally called *vectors*. 

Vectors by default are *row vectors*. To create a *column vector* simply transpose the vector with the `transpose` word, or it's shorthand alias `t`.

    [ 1 2 3 ] transpose
    [ 1 2 3 ] t

Matrices can also be multi-dimensional.

    [ [ 1 2 3 ] [ 4 5 6 ] [ 7 8 9 ] ]

This mathematically equivalent to the matrix:

    | 1 2 3 |
    | 4 5 6 |
    | 7 8 9 |

Matrices are very fast and particularly useful for numerical calculations because they are implemented as single chunks of memory. For example, the memory image of a `( 1 2 3 ) matrix` looks something like the following.

    | matrix | int | 1 | 3 | 1 | 2 | 3 |

It might also be interesting to know the tuples are simply matrices whose elements are pointers.

    [ 1 2 3 ] ( @ ) map

    [ 1 2 3 ] ( -> ) 2 map

### Tuples

Tuples are similar to matrices, but are not limited to a single type of content -- they can contain any type. A tuples size is part of their type signature. So a 2-tuple is not considered the same type as a 3-tuple. Tuples are designed to be relatively small. If you need a collection with 100 elements, unless it will be only be used for look-up, the tuple is not the appropriate type. Typically tuples are used for pairs and triplets, e.g. map coordinates or RGB color codes.

    ( 1 2 3 ) tuple!

The structure of a tuple in memory is similar to a matrix except that it stores pointers to values instead of the values themselves -- which is what allows it to contain any type element.

    | tuple | 3 | 5* | 6* | 7* | 1 | 2 | 3 | 


### Links, Lists and Trees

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

