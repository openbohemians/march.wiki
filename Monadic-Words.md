Monadic words do not do anything on their own. They just sit there waiting for some other word to act upon them. When that happens the monadic word is going to determine how that word gets applied, and what side effects might occur around it.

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