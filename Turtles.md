<b><i><i></b>

    (turtles) use

To draw a square

    4 repeat
      100 forward
      1/4 right

List of available commands

    COMMAND    ALIAS    SIGNATURE

    up                  ( -- )
    down                ( -- )
    width               ( distance )
    color               ( (red green blue) )
    scale               ( distance measure )

    turn                ( angle -- +gui )
    right      rt       ( angle -- +gui )       
    left       lt       ( angle -- +gui )
    move       mv       ( distance -- +gui )
    forward    fd       ( distance+ -- +gui )
    backward   bd       ( distance- -- +gui )
    arc                 ( radius angle -- +gui )

Built in shapes, but if you are new to turtle graphics you should definitely learn how to write these yourself with the above commands.

    circle    (radius)
    ellipse   ( ... )
    rectangle (width height)

Advanced commands

    spawn  - create more turtles!
    image  - change the turtle's image

    ruler ?



