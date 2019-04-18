To be honest Forth is a fairly barbaric language. Not only for its utter lack of types -- at least that merits simplicity, which is arguably it's prime principle. Worse is the inelegance of the symbols and names chosen, such as `,` as an address assignment operation. But this is fixable, though no one yet has set too astray tradition. Worst of all, however, is the disorientating mental gymnastic of stack manipulation. 

This is because the stack is an implementation detail completely ... from the problem set.

One of the goals of March is to find a better approach for aportioning parameters to functions.

Jon Prudy's paper, "The Importance of Concatenative Language, ... but toward the end he ... a formula relatively easy to code in applicative mathematical notation. The concatenative "sucks".

    f(x,y,z) = x^2 + y^2 - |y|

Purdy's solution.


This seemed as good an example of as any, so I set upon to use it as initial fodder for finding a better solution.


Fairly it should be

    f(x,y,z) = x*x + y*y - abs(y)

My first notion was what I termed the *under* adverb. It was a metafunction that took the function that followed it and applied it to the stack parameters below the top. These could further be compounded by repeat invocations.

    2 3 5 _ *
    6 5

    2 3 4 5 _ _ *
    6 4 5

Combined with swapping, Which I notated `~`, any permutation of the stack can be achieved.

With are fodder 

    drop dup _ _ dup _ _ * dup * ~ abs - +

Adding drop and dup, made it even less appealing. 

Mentally conjuring up the actual permutations written as repitions of four operations condensed into 64 or more single character logograms, streched the boundaries of intuition.

Worse it offered little help.

It later occurred to my the *under* was essentially equivalent to the use Forth's return stack as a temporary store.

  drop dup r< r< dup * r> dup * r> abs - +

Forth's ruffian ... shows thru here.

    drop dup < < dup * > dup * > abs - +



    ⊖ ⊕ < < ⊕ × > ⊕ × > || - +

⊖ ⊕ ( ⊕ × , ⊕ × , ABS ) *** - +

⊖ ( ⊕ × , ( ⊕ × , ABS ) ^^ ) ** - +

_ _ ⊖ ⊕
_ ⊕ × _ ⊕ × _ abs
_ _ + _ -

    ⊖ ⊕ | ⊕ × _ ⊕ × _ abs | - +

Another possibility, again utilizing the return stack, is to change a state of the compiler such that all returned values are put on the return stack instead of the main stack. Another operation would flush the return stack back to the main stack, but only up to the point that the state was changed.

    ⊖ ⊕ </ abs ⊕ × ⊕ × /> - +

A caveat of this approach is that the most efficient and straightforward implementation would reverse the order of return parameters. Of course we could implement it to do otherwise, it would simply be a bit less efficient, at least when executed on a standard stack machine.

    ⊖ ⊕ [( ⊕ × )( ⊕ × )( ABS )] * - +

The most amazing thing to notice that these two utterly distinct conceptions for achieving the same effect are essentially syntactically identical, the former being a subset of the later easily discernable from the syntax alone.

    [(   ->  |
    )(   ->  _
    )] * ->  |

The final entry would seem to ... but makes perfect sense when we consider that the first notation has no need for embedded recurrence, thus no need for a distinction between start and stop sentinels, and as the former represents but a single *slot-fill* procedure, the later, in effect, labels `*` 