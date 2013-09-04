Monadic words do not do anything on their own. They just sit there waiting for some other word to act upon them. When that happens the monadic word is going to determine how that word gets applied.

Let's look at the simplest of monadic words. We can call the *identity monad* since it does nothing whatsoever.
We could call this the identity monad since all it does is call the function that called it.

    (id) (monad) :
        (yield) monad

    2 2 id +  -> 4

Boring! Now something a little more interesting, the *maybe monad*

```lisp
    (any maybe) (monad) :
         null? if  ; is a null?
             (a) monad
         else
             (yield) monad

    9 maybe sqrt      -> (3)
    null maybe sqrt   -> (null)
```

### State Monad

For example for a list type the `state-func` is `(push)`.

  ;
  ;     4 [] state sqrt  -> (4 [2])
  ;
  (any any state) (monad) :
      (v s) var
      monad
          v yield
          v s type state-func call


###

    (dual) ^ monad :
        2 yield

    3 dual +  -> 5
    3 dual *  -> 6
    3 dual ^  -> 9


### Debug Monad

    (!) (str \) :
      (yield) inspect " called." +
      yield

    9 ! sqrt  -> "sqrt called" 3

Composition ?



Note: `name` is a primitive type