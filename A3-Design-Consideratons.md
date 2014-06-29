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

