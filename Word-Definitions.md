As in Forth words are defined with the *docolon* construction. 

    : hello-world
       "Hello, World" say ;

... Are not just comments ...

    : name as string ;
    : hello ( name )
      "Hello, " print
      print ;


March avoids the complications of the stack gymnastics used in traditional Forths in a few different ways, one of these is by allowing local variables.




VOID

 However the variables are preassigned by default to the letters of the alphabet in stack order. Hence `a` is the top of the stack, `b` is the second item on the stack, and so on. For example, the definition of square would be:

    : sqr
      a a × ;

This rids the programmer of the need to name local variables, as with Forth, but makes it much simpler to formulate, and read, more complex algorithms.

Implementaion wise it is fairly easy for the compiler to substitute references on a register machine. For a true stack machine the compiler has to translate the variables into the appropriate stack manipulations.

    f x y z = y^2 + x^2 − |y|

    drop dup dup × swap abs rot3 dup × swap − +

    © © × , abs ,, © × , - +

    < © × > © © × >< abs - +

    , © × , © © × , abs - +

    ( © × ),( © × ).abs - +

    sqr` ( sqr` abs` • ) ∆ - + 

    b b × a a × a abs - +



