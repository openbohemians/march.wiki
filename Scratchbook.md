# Dynamic Typing

With the feature of sub-stacks, there are difficulties that arise with pure static typing. Let's say we define a method that returns a sub-stack.

    : plus-two ( -- stack )
       ( 2 + )

And then we define another that takes the sub-stack and applies it.

    : foo
        1 plus-two apply

The problem here is that the compiler can't figure out the type signature of `+` because it doesn't know what the bottom argument is going to be when applied. And in case you are thinking that it can know because `1` is statically defined, let's add another word definition to hammer it home.

    : bar
        1.00 plus-two apply

So how is the compiler suppose to know which `+` to use? The one with the signature `(fp int)` or the one with the signature `(int int)`?

So what do we do?

We could support *flow typing*, which means that the compiler uses static typing when possible, but dynamic typing where it is not possible. That would certainly work, but it means allowing for code that would run slower than per usual.  Although, perhaps not as slow as we might imagine, as the compiler could optimize the runtime lookup based on the fact that it already knows one argument, in this case the `2`. 

On the other hand we could just make this kind of type ambiguity illegal. That would hamper the language flexibility, or course, but that's the trade-off.

A third option is to allow this kind of construct *if* additional type information is given. For example we could define `plus-two` with a more complete signature.

    : plus-two ( int -- stack )
        $1 ( 2 + )

Now there's no problem for the compiler and we basically still get the behavior we want.

Also, keep in mind this is not an either or choice. We could support both flow typing and the ability to clarify the interface (which is actually just part of the language as is). I am leaning toward this "all-in" option, but we might not implement the dynamic typing feature initially.






# CODE EXAMPLES

    0 fib : 0
    1 fib : 1
    n fib :
      dup 1 - swap 2 - fib swap fib +

That last part is a throw back to old school Forth and is a hard to read, so lets see if we can make it easier. Instead of copying and swapping we can refer to the stack as it was when we entered the function using `$i` where `i` is the index of the item on the stack starting from 1, top to bottom.

    1 - $1 2 - fib swap fib +

Or we could be even more explicit and give names to specific points in the stack.

    n1: 1 -
    n2: $1 2 -
    n1 fib n2 fib +


One of the great benefits of types is that words can be polymorphic/overloaded, so in general many fewer words are needed. For example:

    "1" "2" +
    => "12"

    1 2 +
    3



