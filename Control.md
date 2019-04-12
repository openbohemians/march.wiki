March has a single flow control syntax: `a #( ... )` where `a` is a parameter that shapes the flow of control over the code block. The simplest example is true and false conditions. In March `0` is false and `1` is true.

    0 #( "doesn't happen" print )
    1 #( "does happen" print )

This is actually shorthand for

    1 ( "does happen" ) #

The shorthand is simply for readability -- it is immeditatly obvious the block is a control flow block, even if the block is lengthy.

Most interestingly, `#` is the iteration function and works on any type that is iterable.

## If and If Else

So from the example above we have our first form of control flow -- what is commonly called an *if statement*.

    0 #( "not this" )( "but this" )

    a #( ... )( b #( ... )( ... ) )



## For Loops 

But what happens if the integer is greater than one?

    5 #( i print )
    
    4..9 #( i print )

## Continous Loops

A continuous loop can be easily created by mapping over infinity, represented by `oo`.

    oo #( "forever" out cr )

## While and Until

While loops are simply continous loops with a *break* condition at the start of the loop code.

    oo #( i 4 = done? "four times" )

In the above example, we see `done?` is the conditional break work.

Whereas an Until Loop has the condition at the end, so in this way the loop code always runs at least once.

    oo #( "four times" i 4 = done? )

## Conditional Calls

Any function can be made conditional by appending a question mark to it (but only if the function's name isn't predefined with an appended question mark).

    1 2 3 0 +?
    1 2 3 (* or just 1 ? *)

    1 2 3 1 +?
    1 5

