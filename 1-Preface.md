I have always thought FORTH to be a vastly under appreciated programming language. The purity, simplicity and power of its underlying concepts certainly put it on a par with LISP. Yet over the decades LISP still receives many accolades and new fully-capable modern implementations such as Scheme, Arc, LFE and Clojure, whereas FORTH has largely languished.

I suppose the reasons are not so mysterious. FORTH has a rather terse syntax, and a very dated appearance. That it is still written in all caps is the first and most obvious archaism. LISP by contrast, while forever suffering from parenthetical overload, seems as clean a syntax as ever. FORTH also holds on to a few arcane approaches, most notably it's handling of strings.

Thankfully its power and simplicity mean it is used widely enough in certain niche venues to keep it from fading away entirely.

In more recent times a few attempts have been made at creating a modern FORTH. [Joy](), [Cat]() and probably the most successful to date [Factor](). I also recently discovered [Kitten](), which shared many of the same intentions as March.

What sets March apart most distinctly from other languages is it's carefully layered design. March can literally be used to program at almost any abstraction level, from low-level Assembly, through a imperative and mutable systems-language level, all the way up to a very high-level pure functional programming level, and ultimately even onward to data-flow for event driven design.
