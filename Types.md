The language is strongly typed with a type inference system akin to Haskell's. Usually the types can be inferred but they can, and sometimes must, be specified.

## Numerical Types

March represents numbers in ... Numbers are modeled by concrete numeric types that differ in their internal representation or are mutually exclusive according to their coverage. For example, integers are represented by three different concrete types, *positve integers*, *negative integers* and *zero*.

All numeric types have upper and lower bounds, but these limits can be increased to any size necessary to support precision mathematics.

Note that type names are not case-sensitive. So, for example, `Z` and `z` would mean the same thing.


### Zero

The `zero` type simply represent the number `0`. It's notation in code is `zero`. However, literal `0` is almost always used instead which serves the same purpose.

    (zero <- zero fib) (0) :

More commonly written:

    (0 <- 0 fib) (0) :

### Natural

Natural numbers are a non-concrete type consisting of `zero` and `integer.positive`. In reality, natural numbers are the bases of all other numbers. By default natural numbers are limited to 64-bits, starting at 0 and going up to 2^64. Conversely "unnatural" numbers are all negative integers.

### Integer

Integers are integral numbers, meaning they have no fractional part. The integer type itself is a non-concrete type consisting of three concrete types, the positive integers, the negative integers and zero, which we already covered. There are also two other non-concrete integer types, non-positive integers and non-negative integers. Below is table laying them out.

    TYPE                   ABBREVIATIONS       COMPOSITION
    integer                int,  Z             int+ | int- | zero
    integer.positive       int+, Z+ 
    integer.negative       int-, Z- 
    integer.non-negative   int*, Z*            int+ | zero
    integer.non-positive   int~, Z~            int- | zero

On modern systems the default they range or an integer is -2^64 to +2^64.

The notation in code is `integer` or `int` for short, with the concrete forms being `integer+` or `int+` and `integer-` or `int-`, respectively. The mathematical symbols can also be used which is `Z`, `Z+` and `Z-`.


### Rational

Rational numbers, also called quotients, represent the ratio between two integers. This makes it possible to represent any computable number, by default, as large as 2^64 and as fractional as 1/2^64. Rational numbers come in two *concrete* subtypes, *positive* and *negative*. The full type signatures are `rational`, `rational.positive` and `rational.negative`, and can be abbreviated as `ratio`, `ratio+`, `ratio-` or using the concise mathematical notation `Q`, `Q+` and `Q-`.

    (rational queer) (natural) :
        copy denominator numerator + abs

    1/2 queer  -> 3
    7/5 queer  -> 12

### Complex

Complex number are composed of two numbers, calculated by <b>a + b<i>i</i></b>, where *i* is the square root of negative one. Shorthand for complex is simply `C`. Complex numbers are a compound types, which is to say they literally contain two numbers of other types. Complex numbers can be represented literally in the language using compact notation, e.g.

    2+3i
    -1+2i 
    1.5+2.3i
    1/2+10/5i

By compact we mean that no spaces can be present.

### Floating Point

[Floating point numbers](http://en.wikipedia.org/wiki/Floating_point) are used to represent an approximation of a real number. Like integers they have two concrete subtypes, `float.positive` and `float.negative`. Shorthands are `float`, `float+` and `float-`, as well as `F`, `F+` and `F-`.


## Collection Types

### Lists

Lists are an order collection of values. As was discussed in [[I Speak for the Trees]] they are implemented as binary search trees, but that is generally invisible to the programmer.

### Sets

Sets are like lists but they cannot contain duplicate elements. Duplicates are determined by the  equivalence (`==`) function. By definition sets are also not ordered collections, however order is retained in our implementation to address the rare use cases where is would be useful (this saves us from having to have yet another type).

### Sequences & Ranges

Sequences represent an on going stream of values. They can be worked with in almost the exact manner as lists, but they do not have a specific set of elements. Rather the elements are generated. Sequences utilize the `succ` and `pred` functions (short for successor and predecessor, respectively) to determine their iterative values. They are implemented lazily, so they can be worked with without inducing infinite processing. Ranges are a subtype of Sequences that have defined sentinels. Whereas Sequences can go on forever, Ranges have these bounds which they cannot go beyond.

### Trees

Trees are a branching data structure composed of nodes. Nodes contain a value and pointers to one or more other nodes. Nodes with only one value and one link form *linked lists*. (Can we call them *vines*? ^_^)
Nodes can also point backward, at prior nodes along the same branch, to form *graphs*. 

### Dictionaries

Dictionaries are kind of like functions. In fact, it is not a far stretch to say dictionaries are to functions as lists are to sequences. Dictionaries can be thought of as two-column lookup tables. Given a key they will return a value that is associated with that key.

    [['a 1] ['b 2]] dict
    'a lookup  -> 1

### Matrices

Matrices can be thought of simply as a table of values with any number of dimensions. A one dimension matrix is very much like a list, but matrices are not represented in memory in the same way. Unlike lists, matrices are generally small in size. A list could easily have 10,000 items. Matrices, on the other hand, are almost always limited to just a few items in any direction. For this reason they are represented by a doubly cross-linked subtype of a Tree/Graph. Here's a visualization of a 2d 3x3 matrix.

    a - b - c
    | X | X |
    d - e - f
    | X | X |
    g - h - i

Okay, it kind of sucks in ASCIIart, but you can see that each corner node has three links, each side node has five and center nodes have eight. The number of links increases, of course, with each additional dimension.

Matrices can be created syntactically by nesting lists and then casting them to matrix type.

    [ [ 1 2 3 ] [ 4 5 6 ] [ 7 8 9 ] ] matrix


## Other Types

### Name

A name is simply an alphanumeric string of characters. In that sense it is much like a string, but name are represented very concisely as 64-bit numbers. Names are particularly useful for defining words and variables.

### Symbol (or Character?)

A symbol is a code-point of an encoding. For example, UTF-8 is a variable-width encoding that can represent every symbol in the Unicode character set. Its first 7-bit code-points correspond to traditional ASCII. Other languages refer to this type as *character* or *char*. (TODO: Should we also?)

### Text

Text, generally known as *strings* in other languages, provides a way to represent what people type. You know, like the stuff you are reading right now. They are easily created using double-quotes.

    "Hello World"

TODO: We are debating if texts should be a subtype of List, i.e. a list of symbols. Or if they should have their own representation that simply shares many of the same behaviors. In either case strings also have an assigned encoding, such as `utf-8` the default.

### Blob

A blob is simply a raw window to memory. In some ways it can be thought of as a list of bits, or a list of bytes. It is not a list however and supports randomly access.

### Lambdas

Lambdas are blocks of code. They can be invoked and will run with their own "mini" stack.

    \( 1 2 + ) call
    => 3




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
