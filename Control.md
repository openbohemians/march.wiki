March has a single flow control syntax.

    a { ... }

Where `a` is a parameter that shapes the flow of control over the code block. The simplest example of this is true and false conditions. In March `0` is false and `1` is true.

    0 [ "doesn't happen" print ] #
    1 #{ "does happen" print }

This is actually shorthand for

    1 ( "does happen" ) #

The shorthand is simply for readability -- it is immeditatly obvious the block is a control flow block, even if the block is lengthy.

Most interestingly, `#` is the iteration function and works on any type that is iterable.

## If and If Else

So from the example above we have our first form of control flow -- what is commonly called an *if statement*.

    0 = ! ( "this" ) # ( "not this" ) #

Equivalently,

    0 = ( "this" ) # ! ( "not this" ) #

Sugar?

    0 #( "not this" )( "but this" )

    a #( ... )( b #( ... )( ... ) )



## For Loops 

But what happens if the integer is greater than one?

    5 #( i print )
    > 12345

    4..9 #( i print )
    > 456789

## Continous Loops

A continuous loop can be easily created by mapping over infinity, represented by `oo`.

    oo #( "forever" print cr )

## While and Until

While loops are simply continous loops with a *break* condition at the start of the loop code.

    oo #( i 4 = done? "four times" )

    ( i 4 = yield ) #( ... )

In the above example, we see `done?` is the conditional break work.

Whereas an Until Loop has the condition at the end, so in this way the loop code always runs at least once.

    oo #( "four times" i 4 = done? )

## Enumerations

    [ 3 2 3 ] #( print )
    323

    0 [ 1 2 3 ] #( + )
    6

Issue here is that enumerations may need to go in reverse order, si how to denote that?


## Sugar

...

    1..3 ># say
    1
    2
    3


## Case Switches

   1 ( "A" "B" "C" ) ~ @
   "B"

Which is to say we swap the indexable and address it using `@`.

   1 2 ( ( 9 + ) ( 8 + ) ( 7 + ) ) ~ @ exec
   8

Now if we have multiple conditions.

   v [ == ] [
       1 "A"
       2 "B"
     ] #?

? 🤔



