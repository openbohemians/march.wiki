March is a strongly typed language with type inference akin to Haskell's. However, because March also supports polymorphism inference is less useful. Therefore types signatures are required for all words. The inference engine is primary used to check for type errors and provide hints for tools such as IDEs.

In March, many types that are primitive types in other languages, are instead non-primitive types constructed from mutually exclusive primitive subtypes. These primitive subtypes are called *concrete types* because they are directly implemented in the host language (the language in which March is implemented). Where as *non-concrete types* are the mutually exclusive constructions. *Compositional types* in contrast are simply types defined in March composed of any variety of other types. Some languages refer to these as *records* or *structs*.

If you are like me, you prefer to get a quick overview of everything upfront, and then take in the details afterward. So to that end, here is rough cheat-sheet of the all the core language types.

    TYPE                           COMMON NAME           ALIASES             CONSTRUCTION
    number                         number                n                   real | float
    number.integral                integer               z                   int- | zero | int+
    number.integral.zero           zero                  0                   (concrete)
    number.integral.positive       natural               z+, int+, nat, n    (concrete)
    number.integral.negative       unnatural             z-, int-, unt, u    (concrete)
    number.integral.non-negative   ?                     z*, int*            zero | int+
    number.integral.non-positive   ?                     z~, int~            int- | zero
    number.rational                quotient              q ratio             q+ | q0 | q-
    number.rational.zero           quotient-zero         q0 
    number.rational.positive       quotient+             q+ ratio+           
    number.rational.negative       quotient-             q- ratio-
    number.irrational              irrational            ir irrat
    number.real                    real                  r                   ratio | irrat
    number.floating-point          float                 f                   (concrete)
    number.imaginary               imaginary             ix
    number.complex                 complex               c

    collection.set                 set
    collection.list                list
    collection.sequence            sequence
    collection.range               range
    collection.mapping             mapping               map
    collection.dictionary          dictionary            dict
    collection.tree                tree
    collection.matrix              matrix

    boolean
    boolean.true
    boolean.false

    name
    symbol
    text
    blob
    lambda

    nil
    null

## Numerical Types

March represents numbers in a rather unique way. It begins with the natural numbers and extrapolates all the the the other numerical types from them (with the exception of floating point numbers). All numeric types have upper and lower bounds determined by the natural word size of the computer architecture, but these limits can be increased to any size necessary to support precision mathematics.

Note that type names are not case-sensitive. So, for example, `Int` and `int` would mean the same thing.

### Integral Numbers

*Integral numbers* are numbers that have no fractional part. They are commonly called *integers*. Unlike other programming languages integers in March are not a single data type. Rather, they come in a three concrete types and four non-concrete compositional types.

#### Zero

*Zero* is a concrete data type which simply represents the number `0`. The type is referred to in code as `zero`. However, literal `0` is almost always used instead which serves the same purpose.

    (zero <- zero fib) :
        0

Is more commonly written:

    (0 <- 0 fib) :
        0

#### Positive Integers

The *positive integers* are the set of integral numbers we use to count, hence they are sometimes called the counting numbers. Starting at one, they proceed upward in an orderly fashion adding one in natural succession, e.g. 1, 2, 3, &c. For this reason they are also called the *natural numbers*. It's an apropos name since natural numbers, including zero, are the basis for all other numbers. (Note. Modern definitions include zero as part of the natural numbers, but for our purposes it is best to use the old ways and leave it out.) 

In March, the positive integers are a concrete type. On 64-bit systems they are represented by default by a full 64-bit word, and thus can range from 1 to 2^64. In code their full name is `number.integer.positive`, but more commonly referred to as `natural or `int+`.

#### Negative Integers

Conversely, the *negative integers* are the set of integral numbers produced by subtracting each positive integer from zero, i.e. -1, -2, -3, &c. In contrast to the natural numbers, we can also call these *unnatural numbers*. 

Negative integers are represented in the same manner that positive integers are, having a range from -1 to -2^64. In code the formal name is `number.integer.negative` but is more commonly referred to as `unnatural` or `int-`.

#### Integer Compositions

The *integer* type itself is a non-concrete type composed of the three concrete integer types: positive integers, negative integers and zero. There are also two other non-concrete integer types, the non-positive integers and non-negative integers.

Below is table listing all the integer types. To the left is the full canonical name of the type, followed by the common name and then aliases. The common name is what March typically uses in error messages and the like rather then the full name in order to keep messages concise. Notice also that common mathematical alias are provided, which should give mathematicians something to cheer about.


### Rational Numbers

*Rational numbers*, also called *quotients*, represent the ratio between two integers. This makes it possible to represent any computable number. In code rational numbers have a literal notation of `n/d` where `n` is the dividend and `d` is the divisor.

    (rational queer) (natural) :
        copy denominator numerator + abs

    1/2 queer  -> 3
    7/5 queer  -> 12

Rational numbers come in two concrete types, *positive quotients* and *negative quotients*.

#### Positive Quotients

*Positive quotients* are the concrete data type...

By default on 64-bit systems they can be as large as 2^64 and as fractional as 1/2^64. The common name are `ratio`, `ratio+`, `ratio-` or using the concise mathematical notation `Q`, `Q+` and `Q-`.

#### Negative Quotients

...

### Complex Numbers


Complex number are composed of two numbers, calculated by <b>a + b<i>i</i></b>, where *i* is the square root of negative one. Shorthand for complex is simply `C`. Complex numbers are a compound types, which is to say they literally contain two numbers of other types. Complex numbers can be represented literally in the language using a compact notation, e.g.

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
