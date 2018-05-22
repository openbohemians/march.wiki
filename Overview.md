# A Brief Overview of March

## 1 ORIGINS

### 1.1 Conception

### 1.2 Forth

March Forth is a programming language in the heritage of Forth. In fact, March is a true Forth. It is a concatenative stack-based language that ... Howerever it differs from Forth in that it is strongly typed and highly polymorphic, with built-in concurrency.

Why a stack based language? Stack-based programming is the ... simplicity. By it's very nature is memory managements, scoping, naming, ... all moot.

### 1.3 Other Languages

March also borrows from APL. Many of the most common functions are represented by a symbol. This does increase the learning curve somewhat, but the pay-off is substantial, allowing much greater concision of code.


## 2 FEATURES

### 2.1 Concatenative 

March is a *concatenative* programming language, like its predecessor Forth. The primary advantage of concatenative syntax is composability. A valid program in a concatenative language can be split along any (atomically) syntactic boundary to produce two equally valid programs. Likewise, any two valid programs may be concatenated to form another valid program. Concatenative languages behave in a way which looks imperative (like C or Perl), but can be reasoned about in a functional manner (like ML or Haskell). 

### 2.2 Rich Data

March comes with many built-in data structures. The programmer should rarely need to turn to third-party libraries for most well-establish structures.

March is also unique in how it handles numbers. March distinguishes positive numbers from negative numbers as different types. By not utilizing a sign bit, integers, for instance full 64 bits.

March also distinguishes between a character, a string (character array) and a text (tree of characters) with support for various encodings.

In addition March has built-in data types for common such as phone numbers, addresses, etc.

Although March supports so many built-in data types, it doesn't overly burden the programmer with deciding which data type is best for a particular problem and verbosely specifying those types in code -- a feature of the language covered in the next section.

### 2.3 Auto-Optimizing

In most programming languages the programmer either has a limited choice of data types available out-of-the-box (eg, lists, but no arrays), or the programmer has to make predetermined decisions about the best data type to use for a given problem up front. March alleviates both of these problems with an *Analytical Compiler*. It works by analyzing how data is used, and based on that usage determines optimal data types. For example, if we have a collection of integers on which we call `sum`, and that's all,

    [ 1 2 3 ] sum

March will notice that the collection is of a fixed-size, that summation is optimal on arrays, and that the data in the collection all fits an 8-bit unsigned integer. However, if we instead had inserted a new value into the collection,

    [ 1 2 3 ] 0 1 ins

March "knows" that `ins` (insert) is something that is sub-optimal for arrays, as it requires significant copying. It also "knows" that it's isn't particularly optimal for linked-lists either because of excessive traversal. In fact, these collection types might not even have an `insert` word associated with them for this reason (list do, arrays don't). So instead March would likely utilize a BST (binary search tree) instead. This is of course a simplified example. In reality it can get quite a bit more complex.

This functionality is also not hidden away, it is part of the compiler and like Forth, accessible and modifiable by the advanced programmer. And, of course, the programmer can make an "executive decision" and force the use of a particular data type, for either specific instances or for entire swaths of instances.

The advantage of this is the more often than not, March uses the best data-type for the job, which makes the programmer's job much easier and also makes programs more readable, eliminating excessive type declarations, while still giving the programmer all the power necessary when they decide it is necessary.

## ???

### 3.1 The Stack

March programs, like Forth, revolve around the manipulation of a data stack. Data is *pushed* on to the top of the stack and is *popped* off the top of the stack. This is a LIFO (last in, first out) data structure.

For example if we enter `1 2 +`, we are pushing the integer `1` on to the stack, then pushing the integer `2` and then pushing the word `+`. When a word is pushed on to the stack March looks it up in a dictionary. In our case, if it finds a word `+` that takes two integers as input parameters it then executes the word and performs the procedure defined in `+` word's definition. We will see the result, as you may have guessed, is `3`.

    1 2 +
    3

Where there was once a `1` and `2` on the stack, now there is only a `3`.

Common to all stack-based programming languages are stack manipulation operations.
The two most common are `drop` and `swap`. 

    1 2 drop`
    1

    1 2 swap`
    2 1

The primitive, known as *swap* in Forth simply exchanges positions of the top two items. In March we use a lozenge pseudo-symbol.

    1 2 <>
    2 1

Also common in Forth are the ternary operations `rot` and `-rot`.

    1 2 3 rot+    -> 3 1 2
    1 2 3 rot-    -> 2 3 1

To duplicate the object on top of the stack, `dup` in Forth, March uses `(c)`.

    1 2 (c)
    1 2 2

What about a reference copy vs a deep copy?

In Forth, `drop` is used to remove the object on the top of the stack. In March we use `(r)`.

    1 2 (r)
    1

These might seem strange mnemonics, but they have a nice advantage in that translated to UTF8, they are:

    ◊  <>   swap
    ©  (c)  dup
    ®  (r)  drop


One of the most common grievances with stack-based languages is excessive need for stack manipulations. Consider the simple definition of ...

    [ 1 2 3 ] (c) [ + ] |= <> # %

March eliminates much of this with parallel execution.

    [ 1 2 3 ] ( ( << + ) # ) :: %

Another idea `~`/`under` adverb to work below top item

    1 2 3 under swap    -> 2 1 3
    1 2 3 4 under over  -> 3 2 1 4

Actually all we need in `under` and `swap`,

    3 2 1 swap                  -> 3 1 2
    3 2 1 under swap            -> 2 3 1
    3 2 1 swap under swap       -> 1 3 2
    3 2 1 under swap swap       -> 2 1 3
    3 2 1 swap under swap swap  -> 1 2 3

So if me make `_` mean `under` and `~` mean swap,

    3 2 1 ~
    3 2 1 _ ~
    3 2 1 ~ _ ~
    3 2 1 _ ~ ~
    3 2 1 ~ _ ~ ~

Ideally we could use Unicode,

    3 2 1 ~
    3 2 1 ≃
    3 2 1 ~ ≃
    3 2 1 ≃ ~
    3 2 1 ~ ≃ ~

We can go further

    4 3 2 1 ≌ 3 4 2 1

Another operation is `dip` which takes a block and applies it to the stack just below the top item.

    1 2 3 ( swap ) dip    -> 2 1 3


In addition to moving data around on the stack, we can also copy and remove items.

    1 2 3 dup     -> 1 2 3 3
    1 2 3 drop    -> 1 2


TODO: Is there a way to treat a list like a stack?

    { 1 2 3 } enter swap leave


In addition to the data stack, March provides us with a *scratch stack*. This is a separate stack that we can use to store values we do not need at the moment, but may need later. We can push a value onto the scratch stack with the `^` word and pull a value from the top of the scratch stack with the `>` word.

    1 2 m+ 3 + m- div`
    2

In this example, the `2` was moved to the scratch pad, so the stack was just `1 3` after the `<` was processed. Then `+` added the `1` and `3` to give us `4`. The `>` word brought the `2` back from the scratch stack, and we divided `4` by `2`.

In March the typical variable is a stack. This is quite different from other languages where variables are essentially synonymous with functions that return state. Or Forth, where a variable is simply a pointer to a cell in memory. March can, of course, do both of things too, but stack variables are much more flexible.

Say we have a named stack variable `A`, and it has no value. In other languages that might mean A is *nil* or *undefined*. In March it simply means A is *empty*. Assignment is therefore simply a matter of pushing
a value onto/into the variable using `push`.

    A 10 push
    A 10 |<- 
    A 10 ⇤ 

Likewise we can access the variable's value using `peek`.

    A peek
    A |=>
    A @

We can do the same while also emptying the variable with `pull` (also known a `pop`).

    A pull
    A |->
    A ↦

Why are stack variable such a powerful abstraction? Stack variables make it simply to go from scalar valur to vector values. We simply push another value into the variable.

    A 10 ⇤ 20 ⇤ 30 ⇤
 
If you have every programmed in Lisp, this might look somewhat familiar to you. It is essentially the same as `cons`.

### Commutations

In a paper Why Cncatenative Programming Matters by ... notes how "sucks"

    f(x,y,z) = y^2 + x^2 − |y|

In Forth,

    : f ( x y z -- f ) drop dup dup × swap abs rot3 dup × swap + − ;

Thing is, *thinking in forth* you just wouldn't do this. Firstly you would not include `z`. Dropping it would be left to the calling routine.

    : f ( x y -- f ) dup dup × swap abs rot3 dup × swap + − ;

Secondly you organize the stack to best suite the problem *before* computing it.

    : f ( x y -- f ) dup rot3 dup × swap dup × + swap abs − ;

Thirdly you would create additional words for meaningful subroutines.

    : sqr ( x -- s ) dup × ;

Giving us,

    : f ( x y -- f ) dup rot3 sqr swap sqr + swap abs − ;

And also,

    : hyp2 ( x y ) sqr swap sqr + ;

Giving us,

    : f ( x y -- f ) dup rot3 hyp2 swap abs − ;

Still a bit of stack manipulation going on, but a whole lot easier to understand. Also, one could memoize the duplicate y, and bring it back at the end, although this might be slightly less efficient.

    : f ( x y -- f ) dup <r hyp2 r> abs − ;

March simplifies this further with the concept of commutations.

    ¦    swap    c b a -> c a b
    ¦|           c b a -> b c a
    ¦¦           

    ①   c b a -> c a b   swap
    ②   c b a -> a c b   rot
    ③   c b a -> a b c   rot swap
    ④   c b a -> b a c   rot-
    ⑤   c b a -> b c a   swap rot

    : f ( x y -- f ) dup ② hyp2 ① abs − ;

Hmm... or keep it simpler ?

    ①       b a  ->  a b
    ②     c b a  ->  a c b
    ③   d c b a  ->  a d c b

...

    : f ( i i a -- f ) ② ② × ③ ③ × + ② abs − .
 



### 3.2 Control Structures

#### 3.2.1 Boolean Conditions

    { true | false }

    { [ 0 = ] this | [ 1 = ] that | [ 2 = ] other }

#### Switch Cases

    [ = ] { [ 0 ] this | [ 1 ] that | [ 2 ] other }

### Loops

March has a single looping construct, that is actually reminiscent of old-school `goto`.

Until

    0 { 4 eq? ⎇  1 + }

First do `1 +` then ... This is loop-until.

    0 { 1 +  4 eq? ⎇ }

A *while-loop* is simply the inverse of an until-loop.

    0 { 4 eq? ~ ♺  1 + }

    0 { 1 +  4 lt? ~ ♺ }

Hmm... we will have to copy the top of the stack to prevent `lt?` from removing the accumulator.


## 4 TYPES

Unlike Forth, March is a strongly typed language. There a number of built-in types and new types can be defined in the language in much the same way words are defined (see Word Definitions below).

### 2.1 Numbers

March has a larger set of number types then most languges, but for basic usage it is enough to understand that March supports integers, quotients and floating-point numbers. With the math vocabulary, March also provides support for imaginary, complex and irrational numbers.

    integer.zero         quotient.zero         float.zero
    integer.positive     quotient.positive     float.positive
    integer.negative     quotient.negative     float.negative

There are a few pseudo-types as well that encompass groups of these primitive types. These include `number`, `whole`, `natural`, etc.

March does not require a distinction between number sizes, such as single or double, because all numbers have a size feild which allows them to grow to 2^(2^64) bits (32 instead of 64 on 32-bit systems). Of course for practical purposes this is generally limited to a much smaller number!

From reading this you may have realized that numbers are not represented as direct values in March. Like all other objects they are by-reference and consist of a type header and a data body. This will undoubtedly make March a bit slower than other system languages, such a C, when performing numerical calculations. But thanks to modern CPU designs the difference should be marginal, and for what it lacks in speed it makes up for in accuracy. If the need for speed can't wait another Moore's cycle, it is of course possible to use a 3rd-party numerical library.

### 2.2 Tags (TODO: Rename Identifiers or Labels?)

Tags are simply alphanumeric labels. They are used in a program when things need to be named. They are like text strings, and can often be used interchangeably with them, but have a simpler internal representation. Tags can be represented in code by appending a `:` to the end of a word. For example, `age:`, `x:`, `long-way-around:` would all be tags.

### 2.3 Blocks

Blocks are unevaluated segments of code. It is generally up to the word that accepts a block as a parameter to decide what to do with it. Blocks can be easily transformed into lists, text and executable code, etc. Blocks are represented by wrapping the words in contains in parentheses.

    (this is a block)

### 2.4 Arrays

Arrays are *indexable*, which naturally implies they are also *enumerable*.

#### 2.4.1 Matrices

Matrices are allocated chunks of memory that store a collection of ordered values. Every value must be of the same type, consequently and crucially, this means every element is also the same size. Since each element takes up the same amount of memory it is easy to determine the location of any given element by index. In other words, a matrix is quite literally a segment of *random access memory*.

    [ 1 2 3 ]

Two-dimensional matrices are also generally called *vectors*.

#### 2.4.2 Tuples

Tuples are just like matrices with one important exception. Instead of containing the element values, the tuple holds only pointers to those elements. This means each element of a tuple can be a different type.

    [ 1 "two" 1.0e ]

This makes tuples more flexible than matrices, but at a cost of an extra layer of indirect reference to other portions of memory.

In the above two examples, you may have noticed that both matrices and tuples use square brackets for their literal notation. In so far as writing code, there is no difference in syntax. March itself will use the appropriate type according to usage.


#### 2.4.1 Strings

**NOTE: B/c of UTF-8, String might not be an array type.**

Texts, commonly called *strings* in other languages, are encoded chunks of data representing textual letters and other such symbols (just like the text you are presently reading). By default texts are encoded in UTF-8. Texts can be designated in code by encapsulating the letters and symbols in double-quotes.

    "Hello World"

Not representable code points can be designated via escape sequence, using the backslash notation. For example `"\n"` encodes a new line character and `"\\"` produces an actual backslash.

#### 2.4.2 Blobs

March supports binary large objects, aka *blobs* out of the box. These are versatile arrays that can be accessed in any variety of indexed views. Naturally, on a 64-bit architecture blobs are stored as a collection of 64-bit. But they can be easily accessed and manipulated in any sized *bit frame*, including one bit at a time.

  ( 010011111101 ) blob.binary
  ( 2375 ) blob.octal
  ( 4FC ) blob.hexideciaml

Any blob that does not align with the architecture word size is padded by zeros to the nearest word. But the size in bits it kept by the object header to ensure the intended size is preserved.


### 2.5 Sequences

Sequences are ordered collections. March supports three types of sequences: finite sequences, functional sequences and finite functional sequences, called *lists, *streams* and *ranges*, respectively.

#### 2.5.1 Linked Lists

In March, a *list* is a finite sequence. They work much like lists in other functional programming languages. 


Lists can be created from blocks using the `list` word.

    ~ 1 <~ 2 <~ 3 <~
    ( 1 2 3 ) list

But more conveniently the literal notation can be written using braces.

    { 1 2 3 }

Lists ...

#### 2.5.2 Doubly Linked Lists


#### 2.5.3 T*List

However, in March lists are implemented as [balanced search trees](http://). This makes them suitable for use cases where other languages would have to resort to arrays or tuples. Arrays are good as random access, but they are horrid at manipulation. The converse is true for linked lists. Binary search tress, on the other hand, are good for both uses. By implementing lists in this way, March allows the programmer to focus on the problem at hand rather than worry about the precise data structure to use.


#### 2.5.2 Streams

Sequences do not have to be defined as a finite set of values. Instead they can be defined functionally, generating the next value from the previous value. These functional sequences are called *streams*. We can build a stream given a value and a function for computing the next value from it.

    1 ( -1 * ) stream
    => { 1 -1 1 ... }

The can also be defined using the `...` notation.

    { 1 ( -1 * ) ... }


#### 2.5.3 Ranges

Ranges are like streams in that the elements are determined functionally, but they are like lists in that they are finite in extent by having definite terminating sentinels.

    4 8 ( 2 + ) range
    => { 4 6 8 }

Or a predicate block can be used instead of a fixed value.

    4 ( 8 < ) ( 2 + ) range
    => { 4 6 }

Like inferred sequences there is also shorthand for simple ranges.

    {1 .. 3}
    {1 ... 3}

The later excludes the 3, whereas the former includes it.

In all of example we defined *successive* sequences. It is also possible to define *predecessive* sequences which will allow reverse iterations. In fact, in most of the cases above March could automatically infer the predecessor function. But we will leave this for a more in-depth treatment of the subject.

### 2.6 Sets

#### 2.6.1 Simple Sets

Sets are similar to sequences, but they are more restricted. They cannot contain duplicate values and order is irrelevant. Because of these distinctions, sets are also implemented using ... rather than binary search trees in order to optimize their performance. Sets can be created from blocks or list using the `set` word.

    ( 1 2 3 ) set
    { 1 2 3 } set

TODO: Should Mach preserve order nonetheless?

#### 2.6.2 Associative Sets

March has two types of *dictionary* types. Although the terms technically mean the same thing, March differentiates between a *dictionary* and an *associative array*. Both are collections of associations, mapping a key to a value. But in March, a dictionary is *tag map*, whereas as *associative array* is a *hash map*. Dictionaries can only use tags for its keys, where as a hash map can use any value.

    (a: 1 b: 2 c: 3) dict

    ("a" 1 "b" 2 "c" 3) assoc

### 2.7 I/O Protocols

March has a single protocol type and a variety of protocol subtypes which it can recognize via a literal syntax using an infix colon. For example, March recognizes all of the following:

* `http://google.com`
* `ftp://foo.net`
* `file://home/trans`
* `mailto:user@example.com`

Protocols have associated I/O methods corresponding to their type. So for example, it is very easy to pull down an entire web page and put it on the stack.

    http://happdays.com get

And almost as easy to send off an email.

    mailto:trans@mail.com send
      SUBJECT: How You Doing? \n
      Hey man, how are you doing?

Although in this case, some configuration would be required to talk to the SMTP server. 

(Note: Don't confuse `SUBJECT:` for a label. It is just part of the message string which is provided in the form of a block which `send` converts to a text string.)

There a few special literal forms for File I/O objects.

     /root-path
     ./local-path
     ../local-parent-path
     ~/home-path


### 2.8 Records

Custom types are called *records* and are simply compositions of primitive types.

    person: record
      name: text
      age:  int

Record type definitions create constructor words.

    (name: "John" age: 42) person

All records have a small set of words for accessing and manipulating.


### 2.9 Words

Most language use the term *function*, taken from mathematic nomenclature. March and Forth use the term *word*.

Unlike Forth, March words require a stack effect.

    : total ( ( ... Int Name ) )
      price * swap total + ;
 
    > ( 4 soup 3 taco ) total

Functions can be handled as fist-class objects. 

Partials can be defined through a special substitution notation.

    _:int 5 add


## 3 STACK MANIPULATION

## 4 WORDS

#### Definitions

In March functions are called *words* and they are organized into *vocabularies*.

Words are defined using the `def.` word:

    avg: (n n -> n) def.
      + 2 / 

In the future types will be inferred. The type signiture could then be defined optionally
using the `sig.` word.

    avg: (n n -> n) sig.
    avg: def.
      + 2 / 

In our example, `avg:` is a tag that provides the name of the word; `(n n -- n)` is a block that represents the word's *type signature*; and `+ 2 /` is the implementation.

#### Context

March has a *context stack* which holds references to multiple active vocabularies. 

Sometimes different vocabularies can have definitions for the same word, in those cases the vocabulary on the top of the stack take precedence over those below it. At any point in a program, the current state of this stack is called the *context*. We can add and remove vocabularies from the context stack to give or take away additional words.

    math: use
    pi  -> 3.1415...


## 5 CONTROL FLOW

The basis of all control flow is the lowly *goto* --actually called *jump* in assembly language. The operator simply changes the instruction pointer. A conditional form of jump is used to change the instruction pointer when some register is false. From these all other control flow operations derive. Goto is considered a bad practice in higher
level language. It is in fact, why subroutine functions were invented. In March and Forth they the *words*. So March, restricts usage of jumping at the normal level of functional coding. It is possible, of course, to fallback to the systems level and preform such low-level instruction pointer gymnastics, but we won't go in it here. Suffice to say it is possible if necessary.

Instead, March provides a set of easy to use *control flow* immediate words... 

### 5.1 Conditions

In March, `if` is just a word definition like any other. If takes two arguments, the first being the predicate and the later the sub-stack to evaluate if the predicate is true.

    true  ( "does this" ) if
    false ( "doesn't do this" ) if

The result block is only evaluated if the predicate is true. Boolean conditions can also have *else* clauses.

    true-or-false ( "does this" ) ( "otherwise this" ) if

This stack-oriented notation works well for conditions with small result code. When the code blocks become larger, code readability can suffer. The obvious remedy is to place the code on multiple lines and indent it.

    true-or-false (
      multiple
      line of
      code here
    ) (
      and more
      multiple
      lines here
    ) if

But this too is less than ideal for two reasons. First, if the blocks become especially large it is more difficult to recognize a condition, in the order that naturally read code, because the `if` is at the end. Secondly if we have nested if statements, the numerous parenthesis can start to distract from the code. As one of our guiding principle is readability March has an alternative notation.

    true then:
        do this
        stuff if
        it is true
    else:
        do this
        stuff if
        it is not ;

or?

    true ?:
        do this
        stuff if 
        it is true
    else:
        do this
        stuff if
        it is not ;

In indented block notation,

    true ("yes") ("no") ?.

    true ?.
      "does this" : "not this" ;

    true then
      "does this" ;

    false else
      "does this" ;

To perform an if-condition without using `else`, use the `then` word.

    true then
      "It does this!"

This also means `else` can be used by itself to perform if-not conditions.

    false else
      "It does this!"

Chaining these together,

    a if
      "a is truthy"
    b if
      "a is not, but b is truthy"
    else
      "a nor b is truthy"

### 5.2 Case Conditions

March handles case switches in a fairly unique way compared to most other languages. Rather then handle case switches as a syntax construct, March objectifies them as a type, called a *case map*.

    case
      (a) (x)
      (b) (y)
      (...)

A basic if-else condition can be defined as a case type:

    case
      true (...)
      (...)

Once a `case` object is on the stack, we can call methods on it. The simplest being `apply` aliased as `!`.

    case
      true ("Yes!" print)
      ("No!" print)
    true !

Case switch statements are handled via condition types.

    case
      1 ("one") 
      2 ("two")
      3 ("three")
    (2 >) get run
 
The result would leave `"three"` on the stack.


### 5.3 Iteration


    1 2 [
      [ 1 + ]
      [ 2 + ] 
    ] zip-map

Not polish:

    1 2 zip-map [
      [ + 1 ]
      [ + 2 ]
    ]

    1 2 zip-map 
      1 + ,
      2 + ;

Let's start with the simplistic type of iterative control structure, the *do-loop*. The simplicity of the do-loop lies in the fact that the program must manually control the looping using *redo* and *done*. Consider this simple strategy for play blackjack.

    0 do:
      deal +
      16 < then: redo ;
      21 > then: bust done ;
      call done ;

Here we see that `done` breaks from the current do-loop and `redo` repeats it from the beginning. The do-loop is the only kind of *procedural* loop structure in March. There are no `for`, `while` or `until` loops. All the others are instead preformed as iterations over sequences.

    [ 1 2 3 ] 0 ( + ) acc    => 6
    [ 1 2 3 ] ( 1 + ) map    => [ 2 3 4 ]

One of the nicest thing about all March iterators is that index are implicitly provided.

    [ a b c ] ( i ) map   => [ 1 2 3 ]

Notice the little *i* produced the index. As you can see indicies in March start with 1, not 0. What happens if we have nested loops?

    [a1 a2 a3] ea
        [b1 b2 b3] ea
            [c1 c2 c3] ea
                [d1 d2 d3] ea
                    [e1 e2 e3] ea
                        [i ii iii iv v] ; ; ; ; ;

Now if you are brave enough to create a nest of loops five deep like this, well, to be honest, you might want to rethink things a bit. Nonetheless, as you can see, March is just using Roman numerals for the indicies and you can keep on nesting to your heart's content.


## 6 REACTIVITY

#### Signals

March is also a *reactive* programming language. It can bind the execution of words to events in the outside world. For example, lets say that we simply want the computer to output `Hello World!` every time the main mouse button is clicked. We could implement this as follows.

    say-hello: define
      "Hello World!" print

    say-hello: mouse.click


## 7 FROM HERE


