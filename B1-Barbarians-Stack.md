To be honest Forth is a fairly barbaric language. Not only for its utter lack of types (at least that merits simplicity, which is arguably Forth's prime principle). Nor just the inelegance of many of the symbols and names chosen for built-in words (such as `,` used as an address assignment operation). No, the worst barbarism is the disorientating mental gymnastics of stack manipulation. Ever present words like `swap`, `dup`, `drop`, `-rot`, `rot3` tend to obfuscate code, not clarify it. And the reason for this is quite simple. The stack is an implementation detail completely removed from the problem to be solved. Yet to retain all the advantages of concatenativity, we are forced to deal with it.

Jon Prudy's paper, [Why Concatenative Programming Matters](http://evincarofautumn.blogspot.com/2012/02/why-concatenative-programming-matters.html) discusses these advantages, but toward the end he presents a function relatively easy to represent in applicative mathematical notation.

    f(x,y,z) = x^2 + y^2 - |y|

But proves far from elegant in concatenative form. Purdy's stack-based solution is a mouthful.

    drop dup dup * swap abs rot3 dup * swap − +

Purdy readily admits this "sucks". Although, to be completely fair, the original should be written,

    f(x,y,z) = x*x + y*y - abs(y)

Or Purdy's solution should be written,

    drop dup 2 ^ swap abs rot3 2 ^ swap − +

But it makes little difference. It a very clear example of the stack barbarism.


## Forth's Solution

We might ask ourselves, "What would Chuck do"? Forth has a return stack that can be used for temporary storage.

It later occurred to me that *under* was very similar to using Forth's return stack as a temporary store.

    drop dup r< r< dup * r> dup * r> abs - +

or

    drop r< dup * r> dup dup * swap abs - +

Forth's barbarous notation stands out here unfortunately. But we can make it read much nicer by simply removing the `r`'s. Of course, in doing so, we sacrifice using `<` and `>` as the typical less-than and great-than conditionals, but for our purposes we will not concern ourselves with that.

    drop dup < < dup * > dup * > abs - +

This is actually a fairly nice representation. It ...

A stickler might argue that it isn't "pure" in that it uses a second stack. Perhaps. But the practical utility of the return stack -- which is there regardless -- I am sure did not go unnoticed by Chuck Moore in the same way. So why not take advantage of it?

## Result Stack

Alternative is to have return values go on to a separate result stack, a special word would transfer the result stack back to the main stack (`®`). Stack manipulation words act the same as before.

    drop dup dup * dup * ® + -

We can take this further with a simple trick. When the local stack is empty the result stack automatically moves to the main stack. In this way it acts a bit like a FIFO.

    drop dup dup * dup * + -

We could even have a word that changes the *return mode* such that results of words can go on the main stack or the result stack, then the definition can be simplified.

?

    drop dup * dup * - +


## Going Further

One of the goals of March is to find a better approach for apportioning parameters to the words that operate on them, in order to avoid excessive stack manipulations.

I had determined that if this could not be achieved to reasonable degree, then I would give up and rely on local variables.

Purdy's example seemed as good a sample as any, so I set upon to use it as initial litmus for finding a better solution.

My first idea was what I termed the *under* adverb. It was a *higher-order function* that took the word that followed it and applied it to the stack parameters below the top of stack (TOS). It could be compounded to operate further down the stack by repeat invocations.

    2 3 5 _ *
    6 5

    2 3 4 5 _ _ *
    6 4 5

Combined with swapping, which I notated `~`, any permutation of the stack can be achieved. I originally thought this would be all that is necessary to resolve the stack gymnastics issue, so much so, that I conceived a neat little notation to condense consecutive calls to *under* and *swap* using Chinese hexagrams.

    2 3 5 7 _ 

But this proved a red haring. First, I realized that `drop` and `dup` would also be necessary to truly get all the permutations, and including those did not lend so easily to a snazzy Unicode representation. But more importantly, mentally conjuring up the actual permutations encoded as repetitions of these four operations condensed into 64 or more single character logograms, stretched the boundaries of intuition.

All that aside, it actually doesn't prove a very helpful solution.

As it turns out the idea of *under* is not a new idea either. More advanced concatenative languages, like Factor and Joy, have *quotations* and *combinators*. In these languages under is a combinator called `dip`.

    2 3 5 [ * ] dip
    6 5

Albeit a bit more awkward for double dipping.

    2 3 4 5 [ [ * ] dip ] dip
    6 4 5

Languages that support this make considerable claims of its utility, but as it turns out niether `dip` nor under do much to help Purdy's example. 

Using under (`_`) we get,

    drop dup _ _ dup _ _ * dup * ~ abs - +

Or alternatively,

    drop _ dup _ * dup dup * swap abs - +

With `dip`,

    drop [ [ dup * ] dip dup dup * ] dip swap abs - +

All of these "suck" too. They remain awash in stack manipulation and do nothing to elucidate what we are actually trying to do.


The `dip` combinator is not the only combinator ...

    drop [dup *] [abs] bi − [dup *] dip +

And if we can have `bi`, there's no reason we can't have a combinator that distributes three quotes across the stack. Let's call it `trip`.

    drop dup [ dup * ] [ dup * ] [ abs ] tri* − +

...

    drop [ [dup * ] [ [ dup *] [ abs ] bi ] ] bi* − +

```
    ⊖ ⊕ ( ⊕ × , ⊕ × , ABS ) *** - +

    ⊖ ( ⊕ × , ( ⊕ × , ABS ) ^^ ) ** - +


    ⊖ ⊕ [ ( ⊕ × ) ( ⊕ × ) ( abs ) ] * - +

    ⊖ [ ( ⊕ × ) ( [ ( ⊕ × ) ( ABS ) ] ^ ) ] * - +

    ⊖ [ ( ⊕ × , [ ( ⊕ × , ABS ) ] ^ ) ] * - +
```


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

A slightly different, but similar approach. Imagine each space between stack items, including the space after the top of the stack, as targets. Then the functions given are applied to each of these targets in order.

    dup drop
    ( dup * ) ( dup * ) abs
    + -

    dup , drop
    dup * , dup * , abs
    + , -

To clarify let's insert data.

    2 3 4
    2 3 dup 4 drop
    2 3 3
    2 dup * 3 dup * 3 abs
    4 9 3
    4 9 + 3 -
    10
    

    drop | ( dup  * ) ( dup * + , abs - )

    drop
    dup * ; dup * , abs
    - +


A caveat of this approach is that the most efficient and straightforward implementation would reverse the order of return parameters. Of course we could implement it to do otherwise, it would simply be a bit less efficient, at least wh

    drop ( dup * , ( dup * , abs ) bi ) bi* - +


