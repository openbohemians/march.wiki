To be honest Forth is a fairly barbaric language. Not only for its utter lack of types (at least that merits simplicity, which is arguably Forth's prime principle), but worse for the inelegance of the symbols and names chosen for built-in words. Examples such as `,` used as an address assignment operation and .... Yet this is a fixable issue, though few have yet to venture too far from tradition. No, the worst barbarism is the disorientating mental gymnastics of stack manipulation. `swap`, `dup`, `drop`, `-rot`, `rot3`, &c. 

This is because the stack is an implementation detail completely removed from the problems we are actually trying to solve. Yet to retain all the advantages of concatenativity we are forced to accustom ourselves to it.

Jon Prudy's paper, [The Importance of Concatenative Language](http://evincarofautumn.blogspot.com/2012/02/why-concatenative-programming-matters.html) discusses these advantages, but toward the end he admits a formula relatively easy to represent in applicative mathematical notation,

    f(x,y,z) = x^2 + y^2 - |y|

Purdy's stack-based solution is a mouthful.

    drop dup dup × swap abs rot3 dup × swap − +

Purdy says, "sucks".

To be completely fair comparison the original should be written,

    f(x,y,z) = x*x + y*y - abs(y)

Or Purdy's solutions should be written,

        drop dup 2 ^ swap abs rot3 2 ^ swap − +

Nonetheless, it a very clear example of ... 

One of the goals of March is to find a better approach for apportioning parameters to the words that operate on them, in order to avoid, at least the most egregious accounts of, stack manipulations.

Purdy's example seemed as good a sample as any, so I set upon to use it as initial fodder for finding a better solution.

My first notion was what I termed the *under* adverb. It was a *higher-order function* that took the word that followed it and applied it to the stack parameters below the TOS (top of stack). It could be compounded to operate further down the stack by repeat invocations.

    2 3 5 _ *
    6 5

    2 3 4 5 _ _ *
    6 4 5

Combined with swapping, which I notated `~`, any permutation of the stack can be achieved. I originally thought this would be all that is needed to resolve the stack gymnastics issue, so much so that I conceived a neat little notation to condense consecutive calls to *under* and *swap* using Chinese hexagrams.

    EXAMPLE 

Adding drop and dup, made it even less appealing. 

Mentally conjuring up the actual permutations written as repetitions of four operations condensed into 64 or more single character logograms, stretched the boundaries of intuition.

As it turns out the idea of *under* is not a new idea either. In advanced concatenative languages, like Factor and Joy, which have quotations and combinators, it is called `dip`, and is used in more ... manner as a verb.

    2 3 5 [ * ] dip
    6 5

Albeit a bit more awkward for double dipping.

    2 3 4 5 [ [ * ] dip ] dip
    6 4 5

Languages that support this make considerable claims of its utility, but as it turns out it does little to help are prime test sample. Using under (`_`) we get

    drop dup _ _ dup _ _ * dup * ~ abs - +

Or alternatively,

    drop _ dup _ * dup dup * ~ abs - +

With `dip`,

    drop [ [ dup * ] dip dup dup * ] dip ~ abs - +

All of these "suck". They ... stack manipulation and do nothing to elucidate what we are actually trying to do.

It later occurred to my the *under* was very similar to using Forth's return stack as a temporary store.

    drop dup r< r< dup * r> dup * r> abs - +

Forth's barbarous notation stands out here unfortunately. But we can make it read much nicer by simply removing the `r`'s. Of course we sacrifice using `<` ans `>` as the typical less-than and great-than conditionals, but for our purposes we will not concern ourselves with that.

    drop dup < < dup * > dup * > abs - +

This is actually fairly nice representation.

A stickler might argue that it isn't "pure" in that it uses a second stack. Perhaps. But the practical utility of the return stack -- which is there regardless -- I am sure did not go unnoticed by Chuck Moore in the same way. So why not take advantage of it?

    ⊖ ⊕ < < ⊕ × > ⊕ × > || - +

Another possibility. I then considered an idea I call *slotting*. Instead of `_` being an under adverb, we use it as a slot to be filled in, conceptually sliding the stack into the slotted positions. Let say we do this "sliding" process for each given line. Then,

    _ _ drop dup
    _ dup * _ dup * _ abs
    _ _ + _ -


    _ _ ⊖ ⊕
    _ ⊕ × _ ⊕ × _ abs
    _ _ + _ -

A bit long-winded, but given a moment to digest it, it is very readable -- even obvious.

Rather then use carriage-return as a marker, we can use a word. We can also remove any leading slots as these essentially reference the rest of the stack as it is. Also, for the last line, we can change it to `_ _ _ - +` which does the same thing, but allows us to further condense the representation.

    ⊖ ⊕ | ⊕ × _ ⊕ × _ abs | - +

Now, at least, we finally have a fairly readable solution.

A caveat of this approach is that the most efficient and straightforward implementation would reverse the order of return parameters. Of course we could implement it to do otherwise, it would simply be a bit less efficient, at least when executed on a standard stack machine.

Combinators ...

```lisp
    ⊖ ⊕ ( ⊕ × , ⊕ × , ABS ) *** - +

    ⊖ ( ⊕ × , ( ⊕ × , ABS ) ^^ ) ** - +


    ⊖ ⊕ [ ( ⊕ × ) ( ⊕ × ) ( abs ) ] * - +

    ⊖ [ ( ⊕ × ) ( [ ( ⊕ × ) ( ABS ) ] ^ ) ] * - +

    ⊖ [ ( ⊕ × , [ ( ⊕ × , ABS ) ] ^ ) ] * - +
```

The most amazing thing to notice that these two utterly distinct conceptions for achieving the same effect are essentially syntactically identical, the former being a subset of the later easily discernible from the syntax alone.

    [(    =>   |
    )(    =>   _
    )] *  =>   |

The final entry would seem to ... but makes perfect sense when we consider that the first notation has no need for embedded recurrence, thus no need for a distinction between start and stop sentinels, and as the former represents but a single *slot-fill* procedure, the later, in effect, labels `*` 

    square = dup ×
    f = drop [square] [abs] bi − [square] dip +
