Just like Forth our new derivative uses [Reverse Polish Notation](). Unlike Forth it adds a few notational differences. 

### Indention

The most significant difference is that it is indention sensitive. Some words can take a trailing function block argument, this argument can be satisfied with indented code. For example:

    [ 1 2 3 ] map
        2 +

Is the same as writing:

    [ 1 2 3 ] ( 2 + ) map

Conceptually think of the code running downward adjunct to `map` rather then thinking the indented code comes after `map`.

### Spacing and Punctuation Words

Another difference is that spacing rules are relaxed for certain constructs. For example, the above can also be written:

    [1 2 3](2 +) map

The spaces before and after brackets are not necessary. We do this because we never want there to be a `((` word in contrast to a `(` word. Code simply becomes too hard to read if such patterns became common place.

Another notation you will see much less of is mixed alphanumeric-with-punctuation words. Words like `0=` would instead have a more readable form such as `zero?`. As of yet there are no hard rules about this, and it may just remain a matter convention only. In time we may make some more stringent rules. At the very least trailing punctuation of `?` and `!` will always be allowed.



Types

The language is strongly typed with a type inference system akin to Haskell's. Usually the types can be inferred but they can also be specified.

In addition our the language adds lists, trees, strings and lambdas.

Strings are lists of characters, with the exception that they can also have an encoding. Of course, as we discussed before, under the hood lists are binary trees, but that is generally invisible to the programmer.

Lambdas are blocks of code. They can be invoked ... and they will run as a mini stack.


    fib 0 : 0
    fib 1 : 1
    fib int :
      copy 1 - swap 2 - +

That last part is a throw back to old school Forth and is a little bit hard to read, so lets see if we can make it easier. Instead of copy and swap we can refer to the stack as it was when we entered the function using $i where n is the index on the stack from 1 to n.

    1 -  $1 2 -  +

Or we could be even more explicit and set the top of stack to a variable.

    ( n ) !
    1 -  n 2 -  +


One of the great benefits of types is that words can be polymorphic/overloaded, so in general many fewer words are needed. For example:

   "1" "2" +
   => "12"

   1 2 +
   3
