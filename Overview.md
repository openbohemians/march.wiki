# A Brief Overview of March

## ORIGINS

March Forth is a programming language in the heritage of Forth. It is a concatenative language that is strongly typed and highly polymorphic, with built-in concurrency and reactive features.

## TYPES

Unlike Forth, March is a strongly typed language. There a number of built-in types and new types can be defined in the language in much the same way words are defined (see Word Definitions below).

#### Labels

Labels are simply alphanumeric names. They are like text strings, and can often be used interchangeably with them. Labels can be represented in code by appending a `:` to the end of a word. For example, `age:`, `x:`, `long-way-around:` would all be labels. Labels are used in a program when things need to be named. Since it only takes a single punctuation mark to designate a label, they are cleaner and more convenient that text strings.

#### Texts

Texts, or text strings, are encoded blobs of data representing textual letters and other symbols --just like the text you are presently reading. By default text strings are encoded in UTF-8 Unicode. Texts can be designated in encode by encapsulating the letters and symbols in double-quotes.

    "Hello World" print

#### Numbers

Strictly speaking March has a larger set of number types then most languages, but for basic usage it is enough to understand that March supports integers, quotients and floating-point numbers. With the math package (TODO: dictionary?), March also provides support for imaginary, complex and irrational numbers.

### Protocols

March has a single protocol type and a variety of protocol subtypes which is can recognize via a literal syntax using an infix colon. For example, March recognizes all of the following:

* `http://google.com`
* `ftp://foo.net`
* `file://home/trans`
* `mailto:user@example.com`
* `tag:user@example.com,2007-11-02:Tag_URI`

Protocols have associated I/O methods corresponding to their type. So for example, it is very easy to pull down an entire web page and put it one the stack.

    http://happdays.com get

And almost as easy to send off an email.

    mailto:trans@mail.com send
      SUBJECT: How You Doing? \n
      Hey man, how are you doing?

Although in this case, some configuration would be required to talk to the SMTP server. 

(Note: Don't confuse `SUBJECT:` for a label. It is just part of the message string which is provided in the form of a block which `send` converts to a text string.)

#### Lists

March supports lists like many other functional programming languages. However March lists are implemented as [balanced search trees](). This makes them suitable for use cases where other languages would have to resort to using arrays or tuples. By implementing lists in this way, March allows the programmer to focus on the problem at hand rather than worry about which data structure to use.

Lists can be create from a block (see Blocks below) using the `list` word.

    ( 1 2 3 ) list

But more conveniently a literal notation can be written using square `[ ... ]` brackets.

    [ 1 2 3 ]

Lists can also be defined functionally. There are are called list *comprehensions*.

#### Sets

Sets are similar to lists, but they can not contain duplicate values. Set are also implemented differently using ... to optimize their performance. Sets can be created from blocks using the `set` word.

    ( 1 2 3 ) set

And can be represented literally using `{ ... }` notation.

    { 1 2 3 }

Sets do not have to be defined as a fixed set of values. They can also be defined by a formula for generating the next value from the previous value. These type of sets are called *sequences*. We can build a sequence given a value and a code block that can compute the next value from it.

    1 (-1 *) seq
    => {1 -1 1 ...}

It would appear that sequences, unlike sets, can have duplicates elements. But this isn't precisely the case because the elements are just a repetition of the same earlier elements. So it is not that they have duplicates but rather that we can simply iterate over them endlessly.

Like lists, sets and sequences can be filtered.

    2 (2 +) seq (4 >) filter
    => {6 8 10 ...}

Simple sequences can be inferred by March using `...` within set brackets. At least three elements are required to get good results.

    {6 8 10 ...}

The way this works is very simple. March looks for a common difference between the elements, failing that it looks for a common multiple. If neither can be determined it will throw an error.

Sequences can also define *ranges*. Ranges are the same thing except they have definite terminating sentinels.

    4 8 (2 +) range
    => { 4 6 8 }

Or a predicate block can be used instead of a fixed value.

    4 (8 <) (2 +) range
    => { 4 6 }

Like inferred sequences there is also shorthand for simple ranges, `{1 .. 3}` or `{1 ... 3}`. The later excludes the 3, whereas the former includes it.

In all of example we defined *successive* sequences. It is possible to define *predecessive* sequences as will allowing reverse iterations. In fact, in most of the cases above March could automatically infer the predecessor function. But we will leave this for a more in-depth treatment of the subject.

#### Maps

TODO: Maybe it is okay to call these Dictionaries anyway?

Maps are what are known as *hash tables* or *dictionaries*. To avoid confusion with March's word dictionaries, we use the third acceptable term *maps*. Maps are simply a collection of associations, mapping a key to a value. March has two kinds of maps, a *key map* and a *hash map*. Key maps can only use labels for its keys, where as a hash map can use any value.

    (a: 1 b: 2 c: 3) key-map


#### Blocks

March barrows a concept from the excellent language [Rebol](), called blocks. Blocks simply are an unevaluated ordered collection of words. It is generally up to the word that accepts a block as a parameter to decide what to do with them. Blocks can be easily transformed into lists, texts and executable code, etc. Blocks are represented in code by wrapping the words in contains in parentheses.
For example, to convert a block to list:

    (this is a block) label list  -> [this: is: a: block:]

#### Records (Custom Types)

Custom types are called *records* and are compositions of primitive types.

    person: do def.type
      name: text
      age:  int
    end

## WORDS

#### Definitions

In March, like Forth, functions are called *words* and they are organized into *dictionaries*. Words are typically defined with the syntax:

    avg: (n n -- n) do define
      + 2 /
    end

In our example, `avg:` is label that provides the name of the word; `(n n -- n)` is a block that represents the word's *type signature*; and `+ 2 /` is the implementation. The `;` word is a convenient alias for `define-word`.

#### Context

... March has a *context stack* which holds references to multiple active dictionaries. Sometimes dictionaries can have definitions for the same exact word, in those cases the dictionary on the top of the stack take precedence over the dictionaries below it. At any point in a program, the current state of this stack is called the *context*. We can add and remove dictionaries from the context stack to give or take away additional words.

    math: use
    pi  -> 3.1415...


## Stack Manipulation

Common to all concatentive programming languages are stack manipulation operations. 

The most common of these are `swap`, `over`, `dup` and `drop` (also known as `pop`).

    1 2 3 swap    -> 1 3 2
    1 2 3 over    -> 3 2 1
    1 2 3 dup     -> 1 2 3 3
    1 2 3 drop    -> 1 2

And the common trinary operations `rot` and `unrot`.

    1 2 3 rot     -> 3 1 2
    1 2 3 unrot   -> 2 3 1

Another operation is `dip` which takes a block an applies to the stack just below the top item.

    1 2 3 (swap) dip    -> 2 1 3

These are traditional manipulations, but March has a special stack manipulation construct that makes it particularly easy to manipulate the stack order in any way required.

    1 2 3 ..   ; same as `swap`
    1 2 3 ...  ; same as `rot`
    1 2 3 .-.  ; same as `over`
    1 2 3 ..-  ; same as `(swap) dip`

TODO: It's cool, but I wonder if we really need this.


## CONTROL FLOW

### Conditions

In March, `if` is just a word definition like any other. If takes a single argument which can be of any type including a block.

    ok? do if
      "yes" print
    else
      "no"  print
    end

    val if :
      "big" print 
       ~
      "small" print


    true if
      ...
    else
      ...
    ...


The `end-if` word pops the condition stack.

In indented block notation,

    true ? (yes) : (no) ;

    true ("yes") ("no") if


    true then
      "Yes!" print
    else
      "No!" print


    true if
      "It does this!"
    else
      "But not this."

When using `if`, `else` will almost always be used too. This is because `if` does not remove the predicate value from the stack, where as `else` does. To perform an if-condition without using `else`, use the `then` word.

    true then
      "It does this!"

This also means `else` can be used by itself to perform if-not conditions.

    false else
      "It does this!"

Chaining these together 

    true copy then
      "It does this!"
    else
      "It does this!"


March handles conditional branching in a unique way compared to most other languages. Rather then handle conditions as a syntax construct, March objectifies them as a type definition, called a *case map*.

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
    (true?) !

Case switch statements are handled via condition types.

    case
      1 ("one") 
      2 ("two")
      3 ("three")
    (2 >) get run
 
The result would leave `"three"` on the stack.

Cases are great for sophisticated conditions. But for simple conditions March provides a simple set of word definitions that handle the switch definitions and the application on one go.



### Iteration

Brace yourself. You might be shocked to know that March is resurrecting the *goto* statement. But really it's not so surprising. The lowly *goto* has gotten a bad name for itself, but in truth is is the basis all control flow. In assembly code the operator is called *jump*. So it's should not be all that surprising when we consider that March, like Forth, is just as much a low-level language as it is a high-level language. 

The ability to jump is limited to local control flow --within a definition. So there are none of the downsides of the old-school goto. For example, here is a really simplistic blackjack strategy.

```
  blackjack: () def
    0
    hit-me: do
      16 > (stand) if
      deal +
      hit-me
    stand: do
      21 > (bust) if
      call
```

Even so, more often than not other iterative constructs are more convenient. For instance the above can be more easily written as:

    0
    hit-me: do
      16 > (done) if
      deal +
      redo
    21 > (bust) if
    call

Where `done` breaks from the current `do` block and `redo` repeats it. Or better yet,

    0
    (17 <) while
      deal +
    21 > (bust) if
    call

Even more frequently loops occur as iterations over lists and sequences.

    [1 2 3] 0 (+) acc  => 6
    [1 2 3] (1 +) map  => [2 3 4]

One of the nicest thing about all March iterators is that index are implicitly provided.

    [a: b: c:] (i) map  => [1 2 3]

Notice the little *i* produced the index. As you can see indicies in March start with 1, not 0. What happens if we have nested loops?

    [a1 a2 a3] ea
        [b1 b2 b3] ea
            [c1 c2 c3] ea
                [d1 d2 d3] ea
                    [e1 e2 e3] ea
                        [i ii iii iv v]

Now if you are brave enough to create a nest of loops five deep like this, well, to be honest, you might want to rethink things a bit. Nonetheless, as you can see March is just using Roman numerals for the indicies and you can keep on nesting til your heart's content.


## REACTIVITY

#### Signals

March is also a *reactive* programming language. It can bind the execution of words to events in the outside world. For example, lets say that we simply want the computer to output `Hello World!` every time the main mouse button is clicked. We could implement this as follows.

    say-hello: define
      "Hello World!" say

    say-hello: mouse.click
