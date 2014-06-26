Pattern matching and comprehensions are all the rage in modern functional languages. While powerful, the downside can be complex, hard to read argument signatures. Take this example in Haskell:

```haskell
  foo :: int -> int -> int
  foo = x y
    x + y / 2
```

## Stack Maniputlation

Probably the most notorious obstacle to the readability of Forth programs is the extensive use of stack  manipulation operations. March mitigates this problem in a few of ways.

The first approach is simply a matter of convention. When performing a swap or a rotation, do not think of this as a stand-alone operation, but rather as an adjustment to the next non-stack manipulation word. In other words, think of it as as adjective. So a `swap` followed by `foo` is not just a `swap` and a `foo` but a "swap-foo". Unfortunately Forth's naming scheme for these manipulations does not lend itself to this way of thinking, so March offers some alternatives.
     
    TODO: What aliases? 

    cross - alias for swap
    shift - alias for -rot
    under -

In addition it doesn't hurt to arrange the words of a definition with the manipulation words to one side and everything else to the other. For example:

    : foo (int int int -- int)
        swap dup  +    -- "cross-duplicate addition"
            over  /    -- "over-division"

Man, now don't you sound smart!

### Stack Transforms

Stack transforms are another way to handle stack manipulation, using the `<$>` operator:

    (a b c -- c b a) <$>

With a stack transform, the arrangement of the stack can generally be arranged to meet the needs of all the following words with few if any additional stack transforms to follow. Indeed it is good indication that if it is difficult to achieve, a word is likely too long and needs refactoring. 

You may notice that this is very similar alternative to creating local variables using the `!` operator.


```
drop       w --       core       ``drop''

nip       w1 w2 -- w2       core-ext       ``nip''

dup       w -- w w       core       ``dup''

over       w1 w2 -- w1 w2 w1       core       ``over''

tuck       w1 w2 -- w2 w1 w2       core-ext       ``tuck''

swap       w1 w2 -- w2 w1       core       ``swap''

rot       w1 w2 w3 -- w2 w3 w1       core       ``rote''

-rot       w1 w2 w3 -- w3 w1 w2       gforth       ``not-rote''

?dup       w -- w       core       ``question-dupe''

pick       u -- w       core-ext       ``pick''

roll       x0 x1 .. xn n -- x1 .. xn x0         core-ext       ``roll''
```

## Guards

When I was a child I stole a pair of safety guard badges from the principles office. (What I was doing in the principle's office to begin with is whole other story). The badges were silver and shiny and attached to bright orange shoulder bands. All I could imagine was how awesome it would be to wear such a glorious bit of bling. What eight year old child could resist? Of course, when the principle put out an all points bulletin over the intercom an hour or tow later, the friend I had confided my crime in began to panic. ...While taking a wiz wondering what the hell to do, I hit upon the most simplistic of answers. I would leave them right there, in the stall, divulging myself of any relationship with the stolen goods whatsoever. I knew the badges would be found in short order, returned to their proper place, and no one would be the wiser to who actually did the *transferring* from office to bathroom. .. school kids need cross-guards. Turns out programs benefit from guards too.

Guards stand in place of simple type arguments. They provide a type but in addition they provide a set of conditions to be met.

    : foo ( ( int 0 gt? , 100 lte? ) ( int 0 gt? , 100 lte? ) -- int )
       + 2 / ;

Complex conditions can quickly become unruly and hard to read. To combat such *haskellisms*, guards can be defined separately, and (so :cool:!) like any other word.

    ;; define a new type based on an old type with a guard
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

### Processing multiple point on the stack,

    : between-zero-and-one? (int)
      $ 1 lt?
      $ 0 gt?
      and?

The $ represents the current local stack. It is as if the the whole local stack is copied there. One can also get a specific point in the local stack by giving a number.

    ;; 1 2 3 -> 1 2 3 1 2 3
    : foo (int int int)
      $1 $2 $3

Running concurrently

    : between-zero-and-one? (int)
      ($ 1 lt?) go
      ($ 0 gt?) go
      and?


