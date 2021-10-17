Imagine a concatenative programming language that has no stack. Can you? Is it possible?

Essentially, yes it is. Instead of stack manipulation words carrying a semantic of reorganizing data on a stack, we can imbue them with a new sematic of connectivity between outputs and inputs -- returns and arguments -- of functional word definitions.

Let consider the Purdy example.

    drop dup dup * swap abs rot dup * swap - +

Our usual mental gymnastic for interpreting this muddy mess of words is to proceed one word at a time constructing a mental image of the data stack.

    Z
    Y Y
    Y Y Y
    Y Y^2
    Y^2 Y
    Y^2 |Y|
    Y^2 |Y| X
    Y^2 |Y| X X
    Y^2 |Y| X^2
    Y^2 X^2 |Y|
    Y^2 X^2-|Y|
    Y^2+X^2-|Y|
   
Notice that without reliable documentation we don't even know how many arguments we will need when we start. Hence we could not start with a mental notion of `X Y Z`.

Now instead lets create a mental model of the connectivity. To do this we will work backwords ... creating a tree like structure.

    -drop               .-dup-*-. .--.
    -dup-------. .----. |   `-' swap - -.
       `-dup-, swap.   `|-------' '--'  +--
           `-*-' '-abs--|---------------'
    --------------------'rot

From this, albeit crude, depiction we can clearly see how the stack manipulation words simply facilitate the interconnectivity of the arguments.

    ( ( 2 ^ ) ( ( ( 2 ^ ) ( || ) ) ¶ ) ) € - +

    ( 2 ^ ) ( ( 2 ^ ) ( || ) ¶2 ) €2 - +

    ( 2 ^ , ( 2 ^ , || ) ¶ ) § - +

    ( 2 ^ ; ( 2 ^ , || ) ) - +

But is this really necessary?

    ~ 2 ^ ~ = 2 ^ ~ || - +

    = 2 ^ ~ || - ~ 2 ^ +

    < 2 ^ > = < 2 ^ > || - +


# Arguments

In Forth we *document* arguments.

    : foo ( x y z ) ... ;

Should we follow the same pattern in March?

    : ( x y z ) foo ... ;

...

    : ( x y z ) 
    foo ... ;

But...

    X succ :
      1 +
    X Y succ :
      +

This has to be an error, unless we have a way to specify arity. Not sure I want to do that but will consider it. 

One thing we can do though is define compound *phrases*. For example,

    N succ N pred :
      N

This is very useful for creating optimizations.

# Tag Arguments

    -- p(r(r+1)^t)/((r+1)^t-1)
    : ( principal term rate )
    payment
       = < 1 + ~ ^ = >
       * ~ 1 - ÷ * ;

    100000 180 0.05 12 ÷ payment

    100000 :principal 0.05 12 ÷ :rate 180 :term payment


# ?

    : ( term rate ) 
    payment-growth
      1 + ~ ^

    : ( principal rate )
    payment-interest
      ×

    : ( term rate )
    payment-factor
      = <• payment-growth = 1 - ÷ •> ×

    : ( principal term rate )
    payment
      payment-factor *

      
# ?

    : rate @ number

    : term @ number

    : principal @ number

    : growth
      rate 1 - term *

    : factor
      growth growth 1 - ÷ rate ×

    : payment
      principal factor ×

# ?

    : n @ integer ;

    :: n 1 > ;
    : fib
      n 1 - {| n | fib }
      n 2 - {| n | fib } +

    :: n 0? ;
    : fib 0 ;

    :: n 1? ;
    : fib 1 ;
