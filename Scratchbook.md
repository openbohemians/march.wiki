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






# Stack Gymnastics 

    0 fib : 0
    1 fib : 1
    n fib :
      dup 1 - swap 2 - fib swap fib +

That last part is a throw back to old school Forth and is a hard to read, so lets see if we can make it easier. Instead of copying and swapping we can refer to the stack as it was when we entered the function using `$i` where `i` is the index of the item on the stack starting from 1, top to bottom.

    1 - $1 2 - fib swap fib +

The problem with there references is that they can change, say if we rewrite our method later we may need to reevaluate all the references to make sure they actually point to the write place.

Another possibility are labels. We can be explicit and give names to specific points in the stack.

    n1: 1 -
    n2: $1 2 -
    n1 fib n2 fib +

This could be a little tricky, as we have to determine the rules for labels as the stack is processed, but it should be quite doable. We could even use indirect reference, and then these labels could be jumped to in execution. Then again, does *goto* make any sense in a stack based language?

What about array processing? See APL, J and APROL languages for the basic ideas. There are a few options here. We could make all arguments be a sub-stack. In other words everything is always in an implicit sub-stack --at least I think that can work. It would mean that `( (1) (2) (3) )` is equivalent to `( 1 2 3 )`. In that case the above could be as intuitive as:

    (n) fib:
      rep (1 2) (-) each (fib) map sum

Where `rep` replicates the sub-stack's contents, e.g. `(1) rep -> `(1 1)`. That's pretty nice, to say the least. But we would really need to examine this thesis. Does it really make sense for every value to be in an implicit container?

Another option is to just have a hybrid approach, and we could do everything the same as above except first we need to get the number on the top of the stack into a container.

    n fib:
      dup 2 enclose
      (1 2) (-) each (fib) map sum

Here we dup the number first and then enclose the top two items into a container. With stack references we could also do it a bit more elegantly, perhaps,

    n fib:
      ( _ dup ) ...

We could also make the end of the stack implicitly close all open containers. 

    n fib:
      dup ) ...

On the other hand, something about containers has continued to nag at me because they don't readily flow with the notion of manipulating a stack. Would it make more sense is if the brackets were *actual* symbols placed on the stack?
If so, we could manipulate the placement of brackets using standard stack manipulation. 

    [ 1 2 3 ] 4 swap  --> [ 1 2 3 4 ]

In addition, monoids (what a stupid fucking name) could be defined based on these symbols, via pattern matching. The definition of map itself would look something like:

    [ * ] map:
        ...

or

    map: ( [ * ] -- [ * ] )
        ...

**UPDATE: I realize this isn't a good idea. We have other data types that will need map too, like a linked-list. We can't just depend on symbol manipulation of the stack to handle arrays. It would makes sense for a Turing machine, and maybe it would have been a great idea for Forth itself (with some adjustments).**

Another problem here is we would still need sub-stacks to work as lambdas to prevent operators from being immediately evaluated, e.g. `[ 1 2 3 ] - map` wouldn't work because `-` would evaluate before `map`. So we would still have to do this:

    n fib:
      dup ] 1 2 (-) each (fib) map sum

We could make `map` work like `:` and the lambda comes *after* the word and closed by a `;`. But if we did that we would have to do it for anything that takes such a lambda as an argument.

    dup ] [ 1 2 ] each - ; map fib ; sum

This is pretty cool in the sense of how well it seems to fit the traditional stack, but it has a couple of problems. For one, it's going to a bit awkward for words that require more than one lambda. We might need another type of break to handle it, or not allow such words at all. Though rare, that seems extreme. The bigger problem though is nested constructs. They get pretty hard to read.

    [ 1 2 3 ] map [ 1 2 3 ] map 1 + ; sum + ; sum

Yeah, I'd loose my mind trying understand stuff like this. However this notation does allow for easy indention, which would relieve some of the readability issue.

    [ 1 2 3 ] map 
      [ 1 2 3 ] map
        1 + ;
      sum
      + ;
    sum

Another downside is that it limits our ability to treat lambdas as any other object. Then again, I suppose a `lambda` word would do the trick here too.

    lambda + 1 ;


 



# Polymorphism

One of the great benefits of types is that words can be polymorphic/overloaded, so in general many fewer words are needed. For example:

    "1" "2" +
    => "12"

    1 2 +
    3



## Stack Register Machine

Say we have eight registers to work with, a program counter and a return counter.

    main()
      avg( 10e 20e )

    avg( r1 r2 r4:2e )
     + r1 r2 => r3
     / r3 r4 => r1
     = r1



 

