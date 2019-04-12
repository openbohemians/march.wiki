March has a single flow control syntax.

    0 #( "doesn't happen" print )
    1 #( "does happen" print )
    2 #( "happens twice" print )

Else condition

    0 #(
        "not this"
       )(
        "but this"
       )

For

    5 #( I print )
    
    4..9 #( I print )

Loop

    oo #( "forever" out )

While

    oo #( i 4 = done? "four times" )

Until

    oo #( "four times" i 4 = done? )
