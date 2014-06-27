March is a strongly typed language. Types are significant because March is also a highly polymorphic language, which is to say that word definitions are distinguished from one another not just by name, but also by the types of arguments they accept. For this reason type signatures are required for all definitions. 

**NOTE** *A type inference engine may be brought to the language at a later time, which would make the type signatures optional. However even with an inference engine type signatures are not always optional. Moreover the help clarify the intent of the program, so it's good to have them explicitly given in either case.*

March has three kinds of types. *Primitives*, also called *concrete types* because they are directly implemented in the host language (the language in which March is implemented). From these, *abstract types* are defined as specific refinements or exclusive sets of concrete types. And, *composite types* are types defined in March as compositions of other types, which some languages refer to as *records* or *structs*.

If you are like me, you prefer to get a quick overview of everything upfront, and then take in the details afterward. So to that end, here is rough cheat-sheet of the all the core language types. Below is table listing all built-in types. To the left is the full canonical name of the type, followed by the common name and then aliases. The common name is what March typically uses in error messages and the like rather then the full name in order to keep messages concise. Notice also that common mathematical alias are provided, which should give mathematicians something to cheer about.





Note that type names are not case-sensitive. So, for example, `Int` and `int` would mean the same thing.

**NOTE THIS IS A WORK IN PROGRESS**

    COMMON NAME    ABBREVIATION  FULL NAME       ABSTRACT CONSTRUCTION

    nil            ~
    null

    true           t             boolean.true
    false          f             boolean.false
    boolean        b             boolean         true | false

    num            n             number
    int            z             number.integer
    quo            q             number.quotient
    float          f             number.float
    complex        c             number.complex

    matrix         x             collection.matrix
    list           l             collection.list

    set            s             collection.set
    keyset         ks            collection.keyset
    map            m             collection.map
    dict           d             collection.dictionary

    tree           tr            graph.tree

    sequence       seq                             
    range          rng                             

    name
    symbol         sym
    text           txt
    blob
    lambda         \


All types can be roughly divided into four groups based on their underlying data structure: binary, tuple, graph and generative. Binary types are single-entity chunks of memory. Numbers are the best example of these. Tuples are ordered collections of other types. And graphs are linked collections of other types. 

## Basic Types

### Error


### Nil

The `nil` type simply represents the concept of *not applicable* or *void*. In boolean comparisons it is treated the same as `false`.

### Boolean

The `boolean` type is an abstract enumeration of `true` and `false`. In type signatures it is abbreviated as `bool` or simply `b`.

### Name

A name is simply an alphanumeric string of characters which has been assigned a number and stored in a look-up table. They are used ... Names should only be used as necessary.

### Bitfield

A bitfield is simply a raw window to memory. In some ways it can be thought of as an array of bits, or an array of bytes, but it is more flexible then this in that it can handle any segment size very easily.


## Numerical Types

March represents numbers in a rather unique way. All numeric types have upper and lower bounds and a precision. What is most interesting about specifying numbers in March is that it is unnecessary to specify the underlying data structure used. In other languages the salient point is to define the bit-size of the numerical type, e.g. `int8`, `uint16` or `float64`. Even if not specifically given, a default bit-size remains. In March, the salient point is not the bit-size but the actual requirements of the program. A number type specifies exactly what is needed numerically and March takes care of determining the best underlying structure to provide it.

Numbers come in four basic types: *integral*, *rational*, *floating point* and *complex*. Each of these can  can also be *rotational*.

TODO: Move these next five sections to [[Syntax]]

### Integral Numbers

*Integral numbers* are the numbers we use to count, hence they are sometimes called the counting numbers. Starting at one, they proceed upward in an orderly fashion in natural succession, i.e. 1, 2, 3, and so on. For this reason, along with the number zero, they are also called the *natural numbers*. It's an apropos name since natural numbers are the basis for all other numbers. In March natural number are represented as one would expect.

    0 1 100 1,000 1_000

Since spacing is significant in March, commas and underscores are acceptable ways to make numbers easier to read without altering their meaning.

### Rational Numbers

*Rational numbers*, also called *quotients*, represent the ratio between two integers. This makes it possible to represent any computable number. In code rational numbers have a literal notation of `n/d` where `n` is the dividend and `d` is the divisor. Unlike almost all other languages, March favors rational numbers over floating point numbers, favoring precision over speed.

    1/1 1/3 5/2 10.2 .25

### Floating Point

[Floating point numbers](http://en.wikipedia.org/wiki/Floating_point) are used to represent an approximation of a real number. Precision for a floating point is only an minimum average, because floating point numbers do not have uniform spacing. Floating point numbers are useful when an *approximation* is satisfactory. Floating point number's are always specified with subtending `f`, e.g. `10.5f`. If the `f` is not given the number will be interpreted as a rational number instead.

    1.0f 10f 10,000f .02f

### Complex Numbers

Complex number are composed of two numbers, calculated by <b>a + b<i>i</i></b>, where *i* is the square root of negative one. Shorthand for complex is simply `c`. Complex numbers are a compound types, which is to say they literally contain two numbers of other types. Complex numbers can be represented literally in the language using a compact notation (by compact we mean that no spaces can be present), e.g.

    2+3i
    -1+2i 
    1.5+2.3i
    1/2+10/5i

### Alternate Base

Numbers can be given in different bases by prefacing the number with a the base followed by the letter `b`. March supports up to base 36. (We may try to support up 64 in the future.)

    8b00011111  6b51  8b57  16b1F

Alternately the traditional approach of a zero followed by a base letter can be used: `b` for binary, `t` for ternary, `q` for quaternary, `s` for senary, `o` for octal and `x` for hexadecimal.

    0b00011111  0s51  0o57  0x1F

(The `o` was always optional for octal, should we support that too?)

### Specifying Number Types

When specifying a specific number type, each form has a beginning and an ending sentinel. In addition, they have an optional precision. So, for example a full type specification:

    0 5 number
 
Which means any whole number between zero and five. Likewise, a rational example:

    -0.1 0.1 0.1 number

In this case we have specified a rational number between 0 and 1 with a precision of 1/100th. Notice we did not have to specify that the type was rational. We need only specify that it is a number. March can infer that it must be a rational type from the use of the fractional precision. March is also aware of ratios, so the above could also be written:

    0 1 1/100 number

In the underlying implementation, a CPU's natural word size is used to represent potentially infinite numbers, and only if the number surpasses the limits of the word size is it then expanded to accommodate the larger size as necessary.

### Rotations

Rotational numbers can be imagined as existing on a circular number line, rather than a linear one. If a number should surpass it's maximum value it will come around to it's minimum value, and vice versa. It thus makes little sense to define a rotational number with an infinite sentinel.

    0 100 rotation

### Currency

Currency is a sub-type of rational that always uses factors of ten in the denominator. Currency, unlike floating point is perfectly precise for currency transactions. Currencies are recognized by a proceeding currency symbol. In the United States, for example, the symbol is `$`, e.g. `$9.95` and `$10,000`. The type name is simply `currency`, but can be abbreviated by an isolated currency symbol.

    withdraw: (account $ -> $) :
      ...

### Built-in Numerical Abstractions

Of course, certain number types are commonly used so aliases are provided.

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

    quo        q                    quotient                          -N.N  N.N  0.N
    quo+       q+                   quotient.positive                  1    N.N  0.N
    quo-       q-                   quotient.negative                 -N.N -1    0.N
    quo*       q*                   quotient.non-negative              0    N.N  0.N
    quo~       q~                   quotient.non-positive             -N.N  0    0.N

    float      fp                   floating-point

    complex    c                    complex
    imaginary  ix                   imaginary

    real       r                    number                            int  | quo  | complex | float

    money      m, $                 currency






## Collection Types

There are far too many collection types in existence and far too many nuances in their implementations to provided anything approaching a comprehensive selection of collection types. So March does the next best thing. March's primary library provides a very small set of general purpose data structures that are well suited to the vast majority of use cases, while secondary and third-party libraries provide special purpose data structures when specific performance characteristics are paramount.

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

In most strongly typed languages, collection types come in a variety of forms, all designed to target specific performance criteria. While March likewise can support such specialized types, it goes to great lengths to utilize a single type that is well suited for almost all purposes. This eliminates the need for many of these special types except in the most extreme performance driven cases.

    20 number collection indexable sortable

Underneath the hood, collections are implemented conceptually as *Binary Search Trees*. Practically however they are implemented as B-Trees. Lets consider an example, take the list `[1 2 3 4 5 6]`. If the segment size of each node is two, then the collection would be represented as:

          [3 4]
         /     \
      [1 2]   [5 6]

Why would we want to represent a list this way? In functional languages, lists are typically *linked lists*. Linked lists are easily altered --simply link in another node, but they have terrible access times. Finding an item in a linked list takes O(n) time. Still other languages implement lists as *arrays*. These are very good at access, O(1) time, but alteration falls of a cliff at O(n). March's ropes, on the other hand, are easily altered and yet can still locate items quickly in O(log n/s) time. This strikes a remarkably good balance between access and alteration. Roughly speaking we are getting 80% of the performance without any of the pain.

There's another nice feature about ropes. The programmer need not consider them as anything more than binary search trees. Even though they implemented in segments, this is performance optimization. The general interface is exactly the same as a BST.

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

### Lists

Lists are an ordered collection of values. As is discussed in [[I Speak for the Trees]] they are implemented as binary search trees instead of the typical linked list used by most other language. This bestows some marked advantages, at the expense of some memory efficiency.

### Sets

Sets are like lists but they cannot contain duplicate elements. Duplicates are determined by *hash equality*. By definition, sets are also not ordered collections, however order is retained in March to address the use cases where is would be useful (this saves us from having to have yet another type).

    {number collection unique sortable}

### Keysets

Keysets are kind of like functions. In fact, it is not a far stretch to say dictionaries are to functions as lists are to sequences. Keysets can be thought of as two-column look-up tables. Given a key they will return a value that is associated with that key.

    [[a: 1] [b: 2]] dict
    :a lookup  -> 1


## Graph Types

### Trees

Trees are a branching data structure composed of nodes. Nodes contain a value and pointers to one or more other nodes. Nodes with only one value and one link form *linked lists*. (Can we call them *vines*? ^_^) Nodes can also point backward, at prior nodes along the same branch forming bidirectional links. These are called *navigational trees* since they allow the structure to be navigated in either direction. ... blah blah ... form *graphs*. 

    {4 tree navigable}

This would define a bidirectional tree with four links per node.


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


## Functional Types

### Sequences

Sequences represent an on going stream of values. They're interfaces are almost exactly the same as lists, but they do not have a specific set of elements, rather the elements are generated. Sequences utilize the `succ` and `pred` functions (short for successor and predecessor, respectively) to determine their iterative values. They are implemented lazily to prevent infinite processing.

### Ranges

Ranges are simply a sub-type of sequences that have defined sentinels. Whereas sequences can go on indefinitely, ranges have bounds which they cannot go beyond.

### Lambdas

Lambdas are blocks of code. They can be invoked and will run with their own "mini" stack.

    \( 1 2 + ) call
    => 3


## Creating Abstract Types

 specifications can be given a name, thus creating a custom abstract type.

    score: 0 100 number type

So now *scores* can be used as part of the type signatures to define words.

    bump: (score -- score) def
       + 10



## Protocols

Protocols define interfaces that types must support to... Protocols make it possible to substitute one type for another, so long as the same protocol is supported. Protocols are similar to abstract types in that they can stand for more than one actual type, .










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

