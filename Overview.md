# Overview

## Origins

March is a programming language in the Forth family. In fact, so closely is March a relative of Forth that its complete name is *March Forth*.

## Types

March, unlike Forth, is a strongly typed language. Types are represented in that language much the same way words are (see Word Definitions below).

### Labels

Labels are simply alphanumeric names. They are like text strings, and can often be used interchangeably with them. Labels can be represented in code by appending a `:` to the end of a word. For example, `age:`, `x:`, `long-way-around:` would all be labels. Labels are used in a program when things need to be named. Since it only takes a single punctuation mark to designate a label, they are cleaner and more convenient that text strings.

### Text

Texts, or text strings, are encoded blobs of data representing textual letters and other symbols --just like the text you are presently reading. By default text strings are encoded in UTF-8 Unicode. Texts can be designated in encode by encapsulating the letters and symbols in double-quotes.

    "Hello World" say

### Numbers

Strictly speaking March has a larger set of number types then most languages, but for basic usage it is enough to understand that March supports integers, quotients and floating-point numbers. With the math package (TODO: dictionary?), March also provides support for imaginary, complex and irrational numbers.

### Lists

March supports lists in similar fashion to many other functional programming languages. However March lists are implemented as [balanced search trees](). This makes them suitable for use cases where other languages would have to resort to using arrays or tuples. By implementing lists in this way, March allows the programmer to focus on the problem at hand rather than worry about which serial data structure to use.

### Blocks

March barrows a concept from the excellent language [Rebol](), called blocks. Blocks simply are an unevaluated ordered collection of words. It is generally up to the word that accepts a block as a parameter to decide what to do with them. Blocks can be easily transformed into lists, texts and executable code, etc. Blocks are represented in code by wrapping the words in contains in parentheses.
For example, to convert a block to list:

TODO: Hmmm... exactly how it the type specified here?

    (this is a block) label list  -> [this: is: a: block:]




## Word Definitions

In March, like Forth, functions are called *words* and they are organized into *dictionaries*. Words are typically defined with the syntax:

    avg: (n n -- n) ;
        + 2 /

In our example, `avg:` is the name of the word represented as a label; `(n n -- n)` is a block that represents the *type signature* of the word; and `+ 2 /` is the implementation of the word. The `;` word is a convenient alias for *define-word*.


## Context

... March has a *context stack* which holds references to multiple active dictionaries. Sometimes dictionaries can have definitions for the same exact word, in those cases the dictionary on the top of the stack take precedence over the dictionaries below it. At any point in a program, the current state of this stack is called the *context*. We can add and remove dictionaries from the context stack to give or take away additional words.

    math: use
    pi  -> 3.1415...
    context.drop

## Flow Control (Loops)

Do yourself a favor and hold to your chair, because you might believe it when we tell you March has resurrected the goto statement. Yep, you can get back up now ;) It's really not what it seems. It's only used to.

    here: do
      2 +
      20 > break?
      10 > ifso
        here: goto
      1 +
      here: goto

In truth the goto statement is the basis of all loops. In machine code the operator is called `jump`. So it's not really big deal that it is possible to do the same in March. More often than not however other iterative constructs are more convenient. For instance the above can be more easily written as:

    true while
      2 +
      20 > break?
      10 > ifso
        next
      1 +



    
## Signals

March is also a *reactive* programming language. It can bind the execution of words to events in the outside world. For example, lets say that we simply want the computer to output `Hello World!` every time the main mouse button is clicked. We could implement this as follows.

    say-hello: ;
      "Hello World!" say

    say-hello: mouse.click
