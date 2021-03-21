Due to the philosophy of letting the computer do the heavy lifting, the March type system is relatively simple. While it is completely static, it is also gradual thanks to type inference. So it not always necessary to specify types.

    : sqr ( a -- a' ) = * ;

To understand the type system we must first understand the *stack* versus the *heap*. 

... [explain breifly what a stack is and what the heap is]...

In March the stack can store values with a maximum size supported by the underlying hardware, known as the *word size*. On most systems this is 64 bits worth of data. So types representing values less then this can be stored directly on the stack. Types representing values that are (or could be) larger than this a stored in the *heap* and only a reference pointer to them exists on the stack. However this is not a firm distinction. Exceptions can be made for minimal *sum types*, for example, emulating a 128 bit integer using two consecutive 64 bit integers on the stack. Technically there is no hard rule for this, rather it is made with the consideration that the stack is for computation and the heap is for memory. In fact, the exact choice of where a value resides can depend on the underlying hardware. For instance, a stack machine implemented in hardware may have a relatively small stack and thus it would not be prudent to store extra-large integers as wholes on it. Exactly where to draw the line is an implementation detail, and may even be adjustable bia compiler configuration parameters.


## Cell & Block

In March a *cell* is simply a binary hunk of memory of *any* specific size that holds a value on the stack. It is the simplist data type -- all other data types are, in essence, derivative of cells.

In contrast, for traditional Forth, a cell has a fixed size, usually 16 or 32 bits, dependent on the underlying architecture and implementation.

CPU architectures operate only on specific cell sizes. Typically 8 bits (a byte), 16 bits, 32 bits and/or 64 bits. CPU architects call this the *word size*. Non-modulo sized cells must be rounded to the nearest greatest CPU word size.

## Usage

    : n natural ;

    : fib ( n -- n' )

# Binary

  00010001b2 bin

Larger binaries called blocks?

... Erlang like binary ...

    [] 10 <+  47 <+  96 <+

    [ 10 47 96 ] binary

## Numbers

### Integers

Concrete types of integers are `<8 int>`, `<16 int>`, `<32 int>`, `<64 int>` and in some cases `<128 int>`. All other integer sizes are rounded up to the nearest concrete size.


    16#FF 

    0001

### Reals

    1.2%3  ;; literal decimal precise to 1 in 1,000

    1.2p-3

### Floats

On most systems the concrete floating point types are `Float16`, `Float32`, `Float64`,  and some systems support `Float128`. Float80?

Because of the nature of floating point, floats can only be of the supported concrete sizes -- they cannot have arbitrary sizes. ?

    1200e-3   ;; 1.2
    1200e+3.  ;; 1200000
    

Numbers may also be limited in range.
    
    1-100%1
    5@[1,100]

    1 100 1 %

Concrete subtypes include `8 i`, ...

## Characters

A character (?-gram) is a 32-bit cell representing a Unicode codepoint.

A text string is simply a list of characters.

    "Hello World"

Representing strings as UTF-32 may not be the most efficient, but it is simple.

## Lists

Lists are the abstract data type... an ordered list of datum.

    { 1 2 3 }

Concrete forms of List are:

* Array
* Tuple
* Matrix (?)
* Linked List
* Double Linked List
* Search Tree (BST)

## Named

Three varieties, Records, Structures and Hash Maps.

    { x:10 y:20 }

    { x:10 y:20 } rec

## Trees

    TODO

# Patterns

## Numerical Patterns

    1-100%1  ;; integer from 1 to 100


## Textual Patterns

March supports two types of textual patterns: *Pictures* and *Regular Expressins*.

The first is inspired by Cobol.
Pictures...

    "999-AAA-XXXX" pic

Regular Expressions

    "/[A-Z]?/" rx




One of the powers of patterns are their ability to define constraint types, i.e. type subsets.


# Type Sets

    :: TYPE
    : SCORE
        0 0xFFFFFFFF INTEGER ;

    :: SCORE <= ogre-hp ;
    : ogre-hp
      100 ;

    :: SCORE <= SCORE double-bonus ;
    : double-bonus
        2 * ;
