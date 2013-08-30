Just like Forth our new derivative uses Reverse Polish Notation.

In addition our the language adds lists, trees, strings and lambdas.

Strings are lists of characters, with the exception that they can also have an encoding. Of course, as we discussed before, under the hood lists are binary trees, but that is generally invisible to the programmer.

Lambdas are blocks of code. They can be invoked ... and they will run as a mini stack.

The language is strongly typed with a type inference system akin to Haskell's. Usually the types can be inferred but they can also be specified.

    fib ( int -- int ) :
      0 = ( 0 return ) if
      1 = ( 1 return ) if
      copy 1 - swap 2 - +

That last part is a throw back to old school Forth and is a little bit hard to read, so lets see if we can make it easier. Instead of copy and swap we can refer to the stack as it was when we entered the function using $i where n is the index on the stack from 1 to n.

    1 -  $1 2 -  +

Or we could be even more explicit and set the top of stack to a variable.

    ( n ) !
    1 -  n 2 -  +
