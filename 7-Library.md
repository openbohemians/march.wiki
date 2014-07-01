March comes with a sizable collection of standard libraries, with far too many capabilities to cover in full here. For full .. see the API documentation. Here we will simply review the more common functionality available.

## Core

The core (kernel?) library is the one provide by default for every Match program. Without it, March will simply have to idea how to do anything useful. 

We have already seen the stack manipulation words.


## Math

The math library offers a large collection of words for mathematical ...

    pi
    tau

    root
    log
    exp


## I/O

    file
    read
    write


## Macro

Create macros, what Forth calls *defining words* and other low-level tricks.

In reality these words exist in every program, they simply run below the threshold of access to the running program unless explicitly used.


## Meta

Dynamic evaluation. This library affords the programmer a lot of power at the expense of execution speed. Essentially this allows a program to invoke the March compiler at runtime, acting as an immediate language interpreter.

    eval

This library is very handy for creating a REPL.


## Assembly

The assembly library allows a program to dip down to bare metal. The library has a common collection that normalizes common instructions across all architectures, plus individual collections to target specific capabilities. *Using the target libraries will make your application non-portable.*

