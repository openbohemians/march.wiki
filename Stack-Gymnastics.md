<i>I always wanted to be a gymnast. I thought there could nothing more freeing and exhilarating than flying through the air doing a twisting triple somersault. Unfortunately such endeavors take a great deal of perseverance, especially from one's parents. As good a provider as my father was, he was always working. And as loving as my mother was, she simply did not have that *driving* personality --the one that drives there kids all over hell and back. If only there had been another way...</i>

Probably the most notorious obstacle to the readability of Forth programs is the extensive use of stack  manipulation operations. March mitigates this problem in a few of ways.

The first approach is simply a matter of convention. When performing a swap or a rotation, do not think of this as a stand-alone operation, but rather as an adjustment to the next non-stack manipulation word. In other words, think of it as as adjective. So a `swap` followed by `foo` is not just a `swap` and a `foo` but a "swap-foo". Unfortunately Forth's naming scheme for these manipulations does not lend itself to this way of thinking, so March offers some alternatives.
### Stack Manipulation
    
TODO: What aliases? 

```
    cross - alias for swap
    shift - alias for -rot
    under -
```

```
    drop       (a --)
    nip        (a b -- b)
    dup        (a -- a a)
    over       (a b -- a b a)
    tuck       (a b -- b a b)
    swap       (a b -- b a)
    rot        (a b c -- b c a)
    rot-       (a b c -- c b a)
    dup?       (a -- a | a --)

    pick       (xn .. x1 x0 n -- xn .. x1 xn)
    roll       (xn .. x1 x0 n -- xn-1 .. x1 xi)
```

In addition it doesn't hurt to arrange the words of a definition with the manipulation words to one side and everything else to the other. For example:

    : foo (int int int -- int)
        swap dup  +    -- "cross-duplicate addition"
            over  /    -- "over-division"

Man, now don't you sound smart!

### Stack Permutations

Stack permutations enumerate the order of a stack. It is easy to work out the permutations, simply order a list of this alphabetically.

    0 $'   (a b c -- a b c)
    1 $'   (a b c -- a c b)
    2 $'   (a b c -- b a c)
    3 $'   (a b c -- b c a)
    4 $'   (a b c -- c a b)
    5 $'   (a b c -- c b a)

Stack permutations probably won't help much for readability, unless you've really committed this table to heart, but the `$'` operator has a another trick up it's sleeve.

### Stack Transforms

Stack transforms are another way to handle stack manipulation, using the same `$'` operator. But instead of a number we give it a symbol table.

    (a b c -- c b a) $'

With a stack permutations and transforms, the arrangement of stack can be adjusted once to meet the needs of all the following words with few, if any, additional stack manipulations to follow. Indeed it is good indication, if difficult to achieve, a word is likely too long and needs re-factoring. 

Stack transformations can get rather clever, thanks to *pattern matching*. This allows transformations to take  into account lists.

    ([x t*] -- x) $'

Take the head of a list and dispose of it's tail. Or conversely,

    ([x t*] -- t) $'

Though probably the more use:

    ([x t*] -- t x) $'

### Stack Pronouns

Now we are really going to blow your mind. Have you ever heard of the artificial language Loglan or it's off-spring Lojban? These are predicate based languages, which means, just like computer languages, the verb of a sentence takes a set of arguments in a prescribed order. But they have a clever way to rearrange that order if necessary using pronouns. These pronouns all follow a very simple pattern, a constant followed by vowel, such that the vowel conveys a position. In Loglan they are `da`, `de`, `di`, `do`, `du` and in Lojban, `la`, `le`, `li`, `lo` and `lu`.

Can we utilize that idea in March? For kicks and giggles, lets just take these words at face value. Lets say that these words refer to a place on the stack starting with `la` and `da` at the top of the stack and moving backward. When we use a `l*` word it simply copies the word from the location and puts it on the top.

    la     (c b a -- c b a a)
    le     (c b a -- c b a b)
    li     (c b a -- c b a c)

Where as `d*` words will do the same but also drop the object from the location; except for `da` which will just remove it (since it is useless to remove it and put it right back).

    da     (c b a -- c b)
    de     (c b a -- c a b)
    di     (c b a -- b a c)

Now we can say awesome things like `la de da`, and have it actually means something straight up technical. I mean how awesome is that! :wink:

Alas, strange terminology aside, there is a problem with this design. Once a word is used the stack changes, subsequently these words no longer correspond to the same objects they would have prior. While logical, it is very difficult for the human mind to keep track of these "shifting sands". This is not how we use pronouns in actual language. Once a pronoun is used in a sentence it sticks to its reference. And there, I believe, in lies the *whole problem with stack manipulation from the outset*.

Okay, so we've had our fun. March won't be implementing loglna/lojban pronouns (at least not until people start speaking those languages commonly). But we have learned a valuable lesson, and fear not, there is a silver lining.

### Local Variables

Now we can get serious about *stack pronouns*. The idea is actually quite similar to stack transforms, but instead of arranging the local stack, we are binding it to variable names. We do this with the `<=` operator.

    : avg (int int -- int)
      (x y) <=
      x y + 2.0 / ;

By the way, if you want to use those lojban pronouns, try

    (lu lo li le la) <=

but only if you "po'u le logji bangu" :wink:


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