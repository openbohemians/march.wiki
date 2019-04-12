March has a single flow control syntax.

    0 #( "doesn't happen" print )
    1 #( "does happen" print )
    2 #( "happens twice" print )

This is a shorthand for

    1 ( "does happen" ) #

The shorthand is simply for readability. When reading code it is immeditatly obvious the code block is a control block, even if the block is lengthy.

Most interestingly, `#` is the map function. 

## If and If Else

    0 #(
        "not this"
       )(
        "but this"
       )

## For Loops 

    5 #( i print )
    
    4..9 #( i print )

## Continous Loops

A continuous loop can be easily created by mapping over infinity, represented by `oo`.

    oo #( "forever" out cr )

## While and Until

While loops are simply contous loops with a *break* condition at the start of the loop code.

    oo #( i 4 = done? "four times" )

Whereas an Until Loop has the condition at the end, so the loop code always runs at least once.

    oo #( "four times" i 4 = done? )

## Conditional Calls

Any function can be made conditional by appending a question mark to it (but only if the function's name isn't predefined with an appended question mark).

    1 2 3 0 +?
    1 2 3 (* or just 1 ? *)

    1 2 3 1 +?
    1 5

