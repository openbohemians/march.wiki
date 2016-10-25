## Stack Images

**REJECTED**

It occurred to me today that it might be possible to have a Forth that is not purely postfix. In fact in need not be prefix or infix either. It would simply be based on *stack images*. For example,

    x:int avg y:int :
      x + y / 2 ;

    3 avg 5  -> 4
    
It works simply enough -- `3` is first put on the stack, then `avg` and finally `5`. With each addition the interpreter is looking for a *stack match*. When `5` finally makes it on the stack it matches our definition of an integer followed by a literal `avg` followed by another integer. So it preforms the calculation resulting in `4`.

It is even possible to handle precedence with this in a very simple way. When the interpreter encounters an open paren, it actually calls the `(` definition, which puts the current stack aside, and begins working on the stack after the open paren, call it the *parenthetical stack*, until it gets to a close paren `)`. At which point it goes back to the original data stack and adds the results of the paren stack to it, then continues processing. To illustrate consider the break down of `4 * ( 5 + 2 )`.

    4 * (            put stack "4 *" aside
    5 + 2            work the paren stack
    7 )              put paren stack "7" aside
    4 *                bring back original
    4 * 7              bring back parenthetical 
    28               and carry on

That's pretty cool -- how basic the process is while still being purely stack based. 

One downside is that it pretty much makes local variables a must have, which should be clear from the first example. Consider how to take a stack, say of two numbers `2 5`, and then do addition if the only match is `2 + 5`? How do we get the `+` in between the numbers? So local variables become rather essential, although it is technically possible to treat definition words like any other element on the stack -- then we could swap it.

    2 5 + swap

But this begins to make code fairly difficult to read if there is a lot of mixed postfix, infix and prefix notations flying around. Consider another example.

    : x:int op ... ;
    : x:int op y:int ... ;
    : x:int op y:int z:int ... ;

    5 4 op swap 3

So is it `5 op`, `5 op 4`, or `5 op 4 3` after the `swap` is done? We'd have to make a rule, either the shortest match wins, or the match last added to the dictionary wins. In any case, it starts to become a rather messy affair.

So as cool and as doable as the idea is, it is perhaps *too flexible* for it's own good. But please correct me if I am wrong.

**ADDENDUM** Someone mentioned to me that it might be possible to use a marker to distinguish between the various interpretations.

    5 4 op swap . 3 .   --> 5 op 4 3 .
    5 4 op swap . . 3   --> 5 op 4 . 3

So the period here acts as sort of *match* operator. However the first form `5 op . 4 3` doesn't appear to be achievable. We would need some special words to fix this. So it's just getting even messier.

When you get down to brass tax. The only way to really do this is with parenthesis, local variables, and tossing stacks to the curb. Hmm... Pattern matching Lisp anyone?


## Stack Pronouns

Now we are really going to blow your mind. Have you ever heard of the artificial language Loglan or it's off-spring Lojban? These are predicate based languages, which means, just like computer languages, the verb of a sentence takes a set of arguments in a prescribed order. But they have a clever way to rearrange that order if necessary using pronouns. These pronouns all follow a very simple pattern, a constant followed by vowel, such that the vowel conveys a position. In Loglan they are `da`, `de`, `di`, `do`, `du` and in Lojban, `la`, `le`, `li`, `lo` and `lu`.

Can we utilize that idea in March? For kicks and giggles, lets just take these words at face value. Lets say that these words refer to a place on the stack starting with `la` and `da` at the top of the stack and moving backward. When we use a `l*` word it simply copies the word from the location and puts it on the top. Where as `d*` words will do the same but also drop the object from the location; except for `da` which will just remove it (since it is useless to remove it and put it right back).

| Pronoun | Image              |
|---------|--------------------|
| `la`    | (c b a -- c b a a) |
| `le`    | (c b a -- c b a b) |
| `li`    | (c b a -- c b a c) |
| `da`    | (c b a -- c b)     |
| `de`    | (c b a -- c a b)   |
| `di`    | (c b a -- b a c)   |

Now we can say awesome things like `la de da`, and have it actually means something technical. I mean how awesome is that! :wink:

Alas, strange terminology aside, there is a problem with this design. Once a word is used the stack changes, subsequently these words no longer correspond to the same objects they would have prior. While logical, it is very difficult for the human mind to keep track of these "shifting sands". This is not how we use pronouns in actual language. Once a pronoun is used in a sentence it sticks to its reference. And there in, I believe, lies the **whole problem with stack manipulation**.

Okay, so we've had our fun. March won't be implementing loglna/lojban pronouns (at least not until people start speaking those languages commonly). But we have learned a valuable lesson, and fear not, there is a silver lining.

* `this` - top of the local stack
* `that` -  bottom of the local stack
* `these` -  top to bottom, but excluding the bottom
* `those` -  top to bottom, but excluding the top

The nice thing about these pronouns, it that even if you clear the local stack, they refer to the original.

By the way, if you want to use those lojban pronouns, you can use local variables to get something fairly close.

    (lu lo li le la) <=

but only if you "po'u le logji bangu" :wink:



## Stack Permutations

Stack permutations enumerate the order of a stack. It is easy to work out the permutations, simply order a list of this alphabetically.

|        |                  |
|--------|------------------|
| `0 $'` | (a b c -- a b c) |
| `1 $'` | (a b c -- a c b) |
| `2 $'` | (a b c -- b a c) |
| `3 $'` | (a b c -- b c a) |
| `4 $'` | (a b c -- c a b) |
| `5 $'` | (a b c -- c b a) |

Stack permutations probably won't help much for readability, unless you've really committed this table to heart, but the `$'` operator has a another trick up it's sleeve.


## Hold-and-Release Notation

One idea for a stack manipulation short-hand. Where `.` means rotate left and `-` hold in position. The number of dots or dashes indicates the number of positions effected. If a value rotates left pass this number it rotates to the beginning.

    3 2 1 0 ..      --> 3 2 0 1  ( swap )
    3 2 1 0 ...     --> 3 1 0 2  ( rot )
    3 2 1 0 .-.     --> 3 0 1 2 
    3 2 1 0 ..-     --> 3 1 2 0

This notation is easily extended to as many positions as needed.

    3 2 1 0 ..--    --> 2 3 1 0

Unfortunately, `-rot` equivalent is a bit long.

    3 2 1 0 .-. ..  --> 3 0 2 1

Also, the notation can't be compacted, `.-...` is not the same as `.-. ..`.


## Pick Notation

    3 2 1 0 .    --> 3 2 0 1
    3 2 1 0 :    --> 3 1 0 2

    3 2 1 0 .:   --> 3 0 1 2
    3 2 1 0 :.   --> 3 1 2 0

    3 2 1 0 .:.  --> 3 0 2 1

Or,

    3 2 1 0 ,    --> 3 2 0 1
    3 2 1 0 ;    --> 3 1 0 2

    3 2 1 0 ,;   --> 3 0 1 2
    3 2 1 0 ;,   --> 3 1 2 0

    3 2 1 0 ,;,  --> 3 0 2 1

This notation can be compacted and is very concise. However it is not expendable to deeper positions with out additional symbols.
