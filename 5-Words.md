## Word Definitions

March is a [statically typed]() language (unlike Forth which is an [untyped]() language). The advantages of static typing include compile time type checking, faster executables.... All significant advantages. But the main reason static typing was chosen for March is that allows [polymorphism]() -- words can vary behavior depending on the types of data handled.

In Forth new words are defined using the `: name ... ;` syntax. For example the definition of the word `squared`.

```forth
    : squared ( n -- n )
      dup * ;
```

Notice the parenthetical `( n -- n )`. This is akin to a type signature, but for Forth it is simply a comment to help the programmer know what a word expects to be on the stack when called and what it will put on the stack when it is finished. In Forth lingo these are called *stack effects*.

In March the code looks very similar.

```Haskell
    -- n squared -> n
    squared:
       dup * ;
```

The astute programmer might now be wondering, "if March is a statically typed language, where are the type specifications"? And the answer is, March is smart enough to figure out the type signatures from the code. It is fully deterministic and we do not have to specify any parameter types. 

When a March is compiled (or run directly), it starts first does an *analysis* of definitions. It runs through a program simply compiling information about the code. In particular, it collects the full type signature of every word, including the input parameter types, throughput parameters used and output parameter types. It also collects information on which variation of those type signatures are actually used by the program. In this way March will only compile word definitions that are actually used by the program.

Let's consider how this works for our `squared` definition. First, March will see that squared expects the top of the stack to be dup-able. Since `dup` is something that effects the stack in general, regardless of data types, this has no baring to the type signature, except that there will be two of the same type on the top of the stack at this point. The March looks at the next operation `*`, and collect all the definitions of `*` that fit the current type pattern. As it turns out their are a few possible definitions for `*`. We will simplify things for this explanation by limiting are self to only three of them.

    int int -> int
    float float -> float
    string int -> string

Notice that the last one doesn't actually match the possible stack pattern, because `dup` will make the top two items the same type. So March can eliminate that entry. That leaves two type signatures that fit the bill. As March continues it's analysis it will note which of these definitions is actually used by the program, and only compile those which are.

However, there are times when we might want to save the compiler the trouble, or save ourselves from using signatures we do not intend. So we can explicitly limit the types a word will accept.

```
    squared: ( int int ) <#!
      dup * 
      => int!
    ;
```

In this example we have informed the March compiler that this word should only work for integers and no other types. 




```haskell
-- Calculate the average of two numbers.
   avg: -- n n -> n
      + 2 / .
```




      a <- 10




    avg: intop (
      + 2 /
    ) ;


First a label "avg" then a type signature which is instantiated by `::` and put on the stack. Yea weird, type signatures are first class things. Then the definition which is made by `;` word.

This is implemented as a simple two-state state machine. When a Forth program is executed it starts out in *interpret* mode. When it comes to a `:` it grabs the next word, in our example `double`, setting up a definition header, and then switches to *compile* mode. In compile mode words aren't executed, instead they are translated into pointers, which point to the code they represent. These pointers are added to the definition. The `;` word has a special definition. It is flagged as an immediate mode word. This means it executes even when Forth is in compile mode. So `;` finishes up the housekeeping involved with defining the word.

Technically the compilation (i.e. the pointers) are added to wherever a special `HERE` variable points, and one can change `HERE` and use `[` and `]` words to switch between interpret and compile mode. From the vantage of 1960's one can see how this design is really quite clever, because it allows the whole process to be controlled by Forth itself. Which means `:` can be written in Forth, and anyone can customize the compilation system as (dangerously) desired.

But return to present day, the *first-order functions* have taken there proper place high ... Instead of using a special compile state we want to be able to refer to functions, including anonymous functions, which means blocks of code, as things in themselves. So taking this is into account lets look how aForth function would be translated to March.

Here we have simple function that returns the average of two numbers. While Forth uses a compile mode, March can encapsulate code so that will not be executed immediately, but simply held as thing itself. In other language these are called *blocks*. March uses parentheses for this purpose. So in our translation we can expect there to be a block of `(+ 2 /)` to encapsulate the definition.

Also notice the `(n n -- n)` portion of Forth's definition. It describes what the word needs from the stack and what it will return to the stack. In this case is will remove two items from the stack, presumably numbers by the use of the letter `n`, and return one number back to the stack. In Forth anything in parenthesis is just a comment. So Forth doesn't care about this part of the definition at all. It is just there to help the programmer. In March however, this part of the definition is very important and is called the *type interface* of the function. Indeed it *is* the *type* of the function. So we can also expect the we will have to encapsulate this aspect of the definition in a block as well.

And so without further ado, here is the definition in March:

    avg: (n n -- n) (+ 2 /) ;

    avg: ( n n -- n ) (
      + 2 /
    ) def.


Perhaps unsurprisingly there isn't a great deal of difference from the original Forth. The most notable change is the lack of the initial `:`. This is no longer needed, since we no longer have to differentiate between interpretation and compile modes. Another distinction are the braces around the implementation code. These are needed to treat the code as a block. Also notice we still use `--`. This just serves as a marker to tell define where the input arguments end and the output arguments begin. Instead of `--` we can use `->` if we like, which, in this age of functional programming, will probably be the preferred choice.

As you can see we have three blocks, one for the input parameters, one for the output parameters and one for the definition itself. All three of these are passed to a function called `define`. How each block is interpreted is under the discretion of the `define` function. The first two blocks are what we call *stack images*. They are model of what we expect to find on the stack before and after the execution. In our images we use the letter `n`. This is a shorthand notation for `num` or `number` (all three mean the same thing), and it refers to a *type definition*. March uses this type definition to decide if an item on the stack is a match.

This brings us to the last block which defines what the word actually does. The `define` function sees that it is a block and treats it as a `lambda`. Lambda is just another term for anonymous function, that is to say, a function without a name. We could have passed a lambda ourselves like so:

    avg: (n n -- n) (+ 2 /) y define

The the `y` word tells March to create a lambda, as opposed to an non-specific block. (Ideally we could use a real &lambda; sign instead of `y`, but `y` is the closest symbol we have on our *crappy old keyboards*. Notice a `y` is an upside down &lambda;.)

Thanks to blocks and lambdas we can define words in the same fashion as we call any other word. Thus we get all the same control, but with special interpret vs. compile state machine.

We are not quite done here though. March also provides a few other conveniences. First March supports *indented block notation*. This allows a word that takes a block as it's last parameter to get that block from an indented block before the word call, and without the necessity of parentheses. So we can also write:

    avg: (n n -- n) ;
        + 2 /

This is how we typically write word definitions in March programs.

A none about defining words. Since March is multi-dispatch the most significant argument should always be the last put on the stack. This argument is often referred to as the *subject* of a call. This helps reduce the possibility of signature clashing.


## Guards

<i>When I was a child I stole a pair of safety guard badges from the principles office. (What I was doing in the principle's office to begin with is whole other story). The badges were silver and shiny and attached to bright orange shoulder bands. All I could imagine was how awesome it would be to wear such a glorious bit of bling. What eight year old child could resist? Of course, when the principle put out an all points bulletin over the intercom an hour or tow later, the friend I had confided my crime in began to panic. ...While taking a wiz wondering what the hell to do, I hit upon the most simplistic of answers. I would leave them right there, in the stall, divulging myself of any relationship with the stolen goods whatsoever. I knew the badges would be found in short order, returned to their proper place, and no one would be the wiser to who actually did the *transferring* from office to bathroom. .. school kids need cross-guards. Turns out programs benefit from guards too.</i>

Guards stand in place of simple type arguments. They provide a type but in addition they provide a set of conditions to be met.

    : foo ( ( int 0 gt? , 100 lte? ) ( int 0 gt? , 100 lte? ) -- int )
       + 2 / ;

Complex conditions can quickly become unruly and hard to read. To combat such *haskellisms*, guards can be defined separately, and (so :cool:!) like any other word.

    (# define a new type based on an old type with a guard )
    : zero-to-one (float)
      dup 1 lt?
          0 gt? 
    ;

As you can see a type has two parts: the *super type* and it's *guard*. The guard is just a function
that return `true` or `false`.

    : foo (zero-to-one zero-to-one -> zero-to-one)
      + 2 / ;


    {int? int? foo -> int} : 
       + 2 /


Stack image comprehensions differ from other comprehensions in that the swap operator `,` is given a variant definition within their context. If `false` occurs before the swap operator than the comprehension is short-circuited and whole is taken to evaluate to `false`.

    ( int int foo ) :
      + 2 /
      => int

    ( int int foo -> int ) :
      ( x y ) !
      x y + 2 /

    (i i foo -- i i) ::
    (x y foo -- a b) define:
       x y + 2 / 1 ;

    :: foo (i i -- i i) ;
     : foo (x y -- a b)
       x y + 2 / ;

## Adverbs 

Adverbs are *monadic*, though not quite in the same sense as Haskell.

Abverbs effect the behavior of other words by determining how another word gets applied, and what side effects might occur around it.

Let's look at the simplest of monadic words. We can call it the *identity monad* since it essentially does nothing at all --it simply takes the word puts it right back on the stack.

    id: (monad) =
        (yield) monad

    2 2 id +  -> 4

Boring! Now something a little more interesting, the *maybe monad*

    maybe: (any -- monad) ;
         null? if
             monad
         else
             (yield) monad

    9 maybe sqrt      -> (3)
    null maybe sqrt   -> (null)


#### State Monad

For example for a list type the `state-func` is `(cons)`.


    state: (any any -- monad) ;
        (v s) var
        monad
            v yield
            s v type state-func call

    4 [] state sqrt  -> (4 [2])


#### Silly Example

    bi: (monad) ;
        (2 yield) monad

    3 bi +  -> 5
    3 bi *  -> 6
    3 bi ^  -> 9

    [] bi cons -> [2]


#### Debug Monad

    !: (monad) ;
      (str yld) monad
        inspect yield " called." +
        yield

    9 ! sqrt  -> "sqrt called" 3

### Composition of Monads



Note: `name` is a primitive type


