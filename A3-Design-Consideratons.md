## To Eval or Not to Eval

Probably the most fundamental question of any programming language is whether it will support *eval*. In other words, will it be a static or dynamic language.

The advantages of a static language are speed. The program can be completely compiled down to it's lowest level, machine code, and executed *stand-alone* --the compiler never to be seen again.

A dynamic language on the other hand must always keep the compiler at hand. While a dynamic program may have it's *surface level* compile to low level byte codes, it's *meta levels* will be still be held in a state of high-level representation, which can only be reduced at runtime via an *eval*. 

The advantages of dynamic languages are an ability to tap into the underlying facilities of the language itself. The most immediately obvious usefulness of this approach is the creation of domain specific languages. DSLs in dynamic languages often need very little boiler plate to function because they can simply harness the host language itself. Whereas static languages would have to create relatively complex parsing and execution routines --effectively writing a whole new language interpreter.

A silver lining for static languages are macros, which can largely be made to emulate the kinds of things coder do with dynamic language features. In addition static languages, if written with it in mind, can always utilize their own compiler as a library, i.e. a *jit*, effectively adding dynamic features in as an option, albeit as a sort of secondary side performance.

I am rather torn on making this decision for March. On the one hand Forth is a dynamic language.

When you run a forth program such as the following:

    : avg (n n -- n)  + 2 /  ;
      
Forth is *compiling* the definition for `avg` in real time. And it doesn't compile it all the way down to it's machine codes, but simply builds a pointer table for each word pointing to each word's definition, which is often a another table of pointers to sill other definitions, until finally they bottom out as pointers to built-in machine code. To some degree this is, of course, the nature of all programs. Programs would be huge if every time an instruction was compiled it's source code was copied in its entirety. Avoiding this sort of redundancy is the very reason for subroutines. But static compilers, unlike interpreters, can optimize code in just this way when it is beneficial to do so.

For March the bottom line seems to be simply this: will it support unevaluated code blocks --essentially blocks of words that are not compiled until the interpreter makes the choice to utilize them. This flexibility would allow such blocks to be interpreted as almost anything. The primary purpose would be to interpret them as code, in either the defining of words or anonymous functions.

  : exec ( words -- )
    2 eval ;

  : main
    (2 +) exec ;


Modal

    poly 2x^2 + 3x + 9 .

vs. uncompile blocks

    (2x^2 + 3x + 9) poly

## To Mutate or Not To Mutate

Ever since the new *concurrency* ride was installed, *immutability* has become big kid on the playground. 

The big advantage of immutability, and the reason it has become so popular, boils down to one simple fact: it circumvents conflicts between *concurrent* processes. As long as process A and process B keep to their own little worlds, no thorny issues of state sharing have to be of concern. When data structures are immutable, either process can rest assured that other process isn't mucking around with data they both may have received.

There is a however a rather large price to pay for immutability. Whenever a data structure is changed, it must create of a whole new copy of the data structure. Imagine a list with a million elements and a procedure that simply changes swaps a single element out for another. Being immutable means that now we have two million elements lists! It's easy to imagine just how quickly this problem can multiply out of hand.

If straight-out copying were the only way to handle immutability, clearly it would never be used. Sophisticated strategies have been developed however to make it possible. Using what I will call *version trees* the memory foot print can be greatly reduced. Instead of copying the whole data structure, only certain necessary parts are copied and the rest are shared. For example, given a linked list:

    a
    |
    b
    |
    c

If we transform it, say be swapping `b` for `d`, we can avoid copying the whole by using a tree structure like so:
     
    a   a
    |   |
    b   d
     \ /
      c

So we only had to copy `a`, link it to our new `d` and link that to the original `c`. On the whole, this works rather well at saving tons of memory. Clojure is a good example of just such a system. In a talk entitled, [Persistent Data Structures and Managed References](http://www.infoq.com/presentations/Value-Identity-State-Rich-Hickey), Richy Hickey explains how Clojure does precisely this using *bit-partioned hash trees* to implement hash tables.

Of course, rarely is any solution to a difficult problem perfect. In this case there still remains some duplication. In our example the element `a` must still be duplicated. But pragmatically, this is unlikely to be a problem. On the large scale, enough duplication is eliminated to make immutable data types practical.

But the question remains, is it worth it? Immutability comes with a lot of overhead. Though much of the overhead can be mitigated, a fair bit remains nonetheless. It is also impossible to get ride of all mutability since programs must still deal with the outside world --databases, file systems, random number and the lot. So some mutability must still be managed regardless.

As it turns out, a Forth-based language doesn't necessarily need immutability, even if the language is a functional language. That may seem impossible, but it stems, like so many of Forth's positive attributes, from the nature of the stack. When a word goes to preform it's operation it gets sole access to the stack at that moment. Since nothing else can access the values on the stack while the word is executing there is no possibility of contention. When a procedure is spawned off as a separate process, it takes with it its own little portion of the stack, only then are any values copied if need be. So the difficulty becomes a more limited one of efficient copying.

As it turns out however, the question of immutable data structures and efficient copying may be one and the same. The structures that can be copied most efficiently also tend to be the ones that are immutable. Nonetheless we have determined that it is not necessary for March's data structures to be strictly immutable if we do not wish them to be so, just so long as they are capable of it.


