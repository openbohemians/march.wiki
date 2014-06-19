March is a strongly typed language. Types are significant because March is also a highly polymorphic language, which is to say that function definitions differ based on the types of arguments they accept. For this reason type signatures are required for all definitions. 

A type inference engine may be brought to the language at a later time, which would make the type signatures optional.

March has three kinds of type definition. It's primitives are called *concrete types*, because they are directly implemented in the host language (the language in which March is implemented). From these, *abstract types* are defined as specific refinements and sets of concrete types. And, *composite types* are user defined types composed of other types; some languages refer to these as records or structs. When the later two types are referred to in the context of a current project they are sometimes called the project's *custom types*.

If you are like me, you prefer to get a quick overview of everything upfront, and then take in the details afterward. So to that end, here is rough cheat-sheet of the all the core language types. Below is table listing all built-in types. To the left is the full canonical name of the type, followed by the common name and then aliases. The common name is what March typically uses in error messages and the like rather then the full name in order to keep messages concise. Notice also that common mathematical alias are provided, which should give mathematicians something to cheer about.





Note that type names are not case-sensitive. So, for example, `Int` and `int` would mean the same thing.

**NOTE THIS IS A WORK IN PROGRESS**

    TYPE       SHORT ALIASES        LONG NAME                         ABSTRACT CONSTRUCTION

    true       t
    false      f
    bool       b                    boolean                           true | false

    zero       0                    zero
    int+       z+, nat, n           integer.positive
    int-       z-, unt, u           integer.negative
    int        z                    integer                           int- | zero | int+
    int*       z*                   integer.non-negative              zero | int+
    int~       z~                   integer.non-positive              int- | zero

    quo        q                    quotient                          quo- | quo0 | quo+
    quo0       q0                   quotient.zero
    quo+       q+                   quotient.positive
    quo-       q-                   quotient.negative
    quo*       q*                   quotient.non-negative             quo0 | quo+
    quo~       q~                   quotient.non-positive             quo- | quo0

    float      fp                   floating-point

    complex    c                    complex
    imaginary  ix                   imaginary

    real       r                    number                            int  | quo  | complex | float

    money      m, $                 currency

    list       l
    set        s
    map                             mapping
    dict       d                    dictionary
    tree       y                    tree
    matrix     x                    matrix

    seq                             sequence
    rng                             range

    name
    sym                             symbol
    txt                             text
    blob
    lambda     \

    nil
    null

All types can be roughly divided into four groups based on their underlying data structure: binary, tuple, graph and generative. Binary types are single-entity chunks of memory. Numbers are the best example of these. Tuples are ordered collections of other types. And graphs are linked collections of other types. 

## Numerical Types

March represents numbers in a rather unique way. All numeric types have upper and lower bounds and a precision. What is most interesting about specifying numbers in March is that it is unnecessary to specify the underlying data structure used. In other languages, the salient point is to define the bit-size of the numerical type, e.g. `int8`, `uint16` or `float64`, or what have you. Even if not specifically given, a default bit-size remains. In March, the salient point is not the bit-size but the actual requirements of the program. A number type specifies exactly what is needed numerically and March takes care of determining the best underlying structure to provide it.

Numbers come in three basic types, *integral*, *rational* and *complex*. Each of which can also be *rotational* or *non-rotational*. When specifying a specific number type, each form has a beginning and an ending sentinel. In addition, rational and complex number have a precision. So, for example a full type specification:

    {0 5 number}
 
Which means any whole number between zero and five. Likewise, a rational example:

    {-0.1 0.1 0.1 number}

In this case we have specified a rational number between 0 and 1 with a precision of 1/100th. Notice we did not have to specify that the type was rational. We need only specify that it is a number. March can infer that it must be a rational type from the use of the fractional precision. March is also aware of ratios, so the above could also be written:

    {0 1 1/100 number}

In the underlying implementation, a CPU's natural word size is used to represent potentially infinite numbers, and only if the number surpasses the limits of the word size is it then expanded to accommodate the larger size as necessary.

Rotational numbers can be imagined as existing on a circular number line, rather than a linear one. If a number should surpass it's maximum value it will come around to it's minimum value, and vice versa. It thus makes little sense to define a rotational number with an infinite sentinel.

    {0 100 rotation}

TODO: complex numbers

Type specifications can be given a name, thus creating a custom abstract type.

    score: {0 100 number} typedef

So now *scores* can be used as part of the type signatures to define words.

    bump: (score -> score) def
      + 10

Of course, certain number types are commonly used so aliases are provided.

    i - any integer (-infinity to infinity)
    n - any natural number (0 to infinity)
    r - any rational number (-infinity to infinity) w/ infinite precision





### Integral Numbers

*Integral numbers* are numbers that have no fractional part. They are commonly called *integers*. Unlike other programming languages integers in March are not a single data type. Rather, they come in a three concrete types and three abstract types.

#### Zero

*Zero* is a concrete data type which simply represents the number `0`. The type is referred to in code as `zero`. However, literal `0` is almost always used instead which serves the same purpose.

    (zero <- zero fib) :
        0

Is more commonly written:

    (0 <- 0 fib) :
        0

#### Positive Integers

The *positive integers* are the set of integral numbers we use to count, hence they are sometimes called the counting numbers. Starting at one, they proceed upward in an orderly fashion adding one in natural succession, e.g. 1, 2, 3, and so on. For this reason they are also called the *natural numbers*. It's an apropos name since natural numbers, including zero, are the basis for all other numbers. (Note that modern definitions include zero as part of the natural numbers, but for our purposes we use the old ways and leave it out.) 

In March, the positive integers are a concrete type. On 64-bit systems they are represented by default by a full 64-bit word, and thus can range from 1 to 2^64. In code their full name is `number.integer.positive`, but more commonly referred to as `natural` or `int+`.

#### Negative Integers

Conversely, the *negative integers* are the set of integral numbers produced by subtracting each positive integer from zero, i.e. -1, -2, -3, &c. In contrast to the natural numbers, we can also call these *unnatural numbers*. 

Negative integers are represented in the same manner that positive integers are, having a range from -1 to -2^64. In code the formal name is `number.integer.negative` but is more commonly referred to as `unnatural` or `int-`.

#### Abstract Integer Types

The *integer* type itself is an abstract type consisting of the set of the three concrete integer types: positive integers, negative integers and zero. There are also two other abstract integer types, the non-positive integers and non-negative integers consisting of zero and negative integers, and zero and positive integers respectively.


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

[Floating point numbers](http://en.wikipedia.org/wiki/Floating_point) are used to represent an approximation of a real number. Like integers they have two concrete subtypes, `float.positive` and `float.negative`. Shorthand are `float`, `float+` and `float-`, as well as `F`, `F+` and `F-`.


## Collection Types

As with numerical types, collection types are specified in at a higher level. The overarching concept is to describe the type of collection needed and let March determine the best underlying data structure for the job. To do this, we must break down the defining characteristics of a collection.

First and most obvious is *size*. A list with a fixed size can often be implemented with better performance than one with an indefinite size.

Another defining characteristic of collections is *order*. Ordered collections may be *indexable* or simply *successive*. However, in March all ordered collections are also indexable.

Uniqueness is another defining characteristic. List that do now allow duplicate entries (and usually are not ordered) are commonly called *sets*. Uniquness is determined by *hash equality*.

Collections can also be limited by the type of object they may contain. For instance, a program may need a list of scores, so there is no need to allow any other type in the collection than a number.

Finally collections have performance characteristics. These break down into two groups: computation and memory. In addition collections can be characterized by the performance of certain operations, such as access and insertion. These characteristics generally do not need to be specified (and in  the initial versions of the language will not be supported) because March will make educated determinations based on other characteristics and the nature of the underlying implementation.

In most strongly typed languages, collection types come in a variety of forms, all designed to target specific performance criteria. While March likewise can support such specialized types, it goes to great lengths to utilize a single type that is well suited for almost all purposes. This eliminates the need for many of these special types except in the most extreme performance driven cases.

Underneath the hood, collections are implemented as a special type of tree called a *rope*. Ropes are very similar to b-trees. Ropes consist of two parts, a contiguous memory block representing a fixed subset of the collection and a binary search tree linking these segments together. Lets consider an example, take the list `[1 2 3 4 5 6]`. If the segment size of each node is three, then the collection would be represented as:

           (root)
          /        \
    [1 2 3]   [4 5 6]

Why would we want to represent a list this way? In functional languages, lists are typically *linked lists*. Linked lists are easily altered --simply link in another node, but they have terrible access times. Finding an item in a linked list takes O(n) time. Still other languages implement lists as *arrays*. These are very good at access, O(1) time, but alteration falls of a cliff at O(n). March's ropes, on the other hand, are easily altered and yet can still locate items quickly in O(log n/s) time. This strikes a remarkably good balance between access and alteration. Roughly speaking we are getting 80% of the performance without any of the pain.

There's another nice feature about ropes. The programmer need not consider them as anything more than binary search trees. Even though they implemented in segments, this is performance optimization. The general interface is exactly the same as a BST.

### Lists

Lists are an ordered collection of values. As is discussed in [[I Speak for the Trees]] they are implemented as binary search trees instead of the typical linked list used by most other language. This bestows some marked advantages, at the expense of some memory efficiency.

### Sets

Sets are like lists but they cannot contain duplicate elements. Duplicates are determined by *hash equality*. By definition, sets are also not ordered collections, however order is retained in March to address the use cases where is would be useful (this saves us from having to have yet another type).

    {number unique ordered}

### Trees

Trees are a branching data structure composed of nodes. Nodes contain a value and pointers to one or more other nodes. Nodes with only one value and one link form *linked lists*. (Can we call them *vines*? ^_^) Nodes can also point backward, at prior nodes along the same branch forming bidirectional links. These are called *navigational trees* since they allow the structure to be navigated in either direction. ... blah blah ... form *graphs*. 

    {4 tree navigable}

This would define a bidirectional tree with four links per node.

### Keys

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


### Sequences & Ranges

Sequences represent an on going stream of values. They can be worked with in almost the exact manner as lists, but they do not have a specific set of elements. Rather the elements are generated. Sequences utilize the `succ` and `pred` functions (short for successor and predecessor, respectively) to determine their iterative values. They are implemented lazily, so they can be worked with without inducing infinite processing. Ranges are a subtype of Sequences that have defined sentinels. Whereas Sequences can go on forever, Ranges have bounds which they cannot go beyond.


## Other Types

### Name

A name is simply an alphanumeric string of characters. In that sense it is much like a string, but name are represented very concisely as 64-bit numbers. Names are particularly useful for defining words and variables.

### Symbol (or Character?)

A symbol is a code-point of an encoding. For example, UTF-8 is a variable-width encoding that can represent every symbol in the Unicode character set. Its first 7-bit code-points correspond to traditional ASCII. Other languages refer to this type as *character* or *char*. (TODO: Should we also?)

### Text

Text, generally known as *strings* in other languages, provides a way to represent what people type. You know, like the stuff you are reading right now. They are easily created using double-quotes.

    "Hello World"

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