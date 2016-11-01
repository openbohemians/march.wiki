I have always thought FORTH to be a vastly under appreciated programming language. 

Forth is one of the Great Languages, standing along side Lisp, APL and Fortran (from which C is descendant).

The purity, simplicity and power of its underlying concepts certainly put it on a par with LISP, APL and C as one of the Great Languages. Yet over the decades LISP still receives many accolades and new fully-capable modern implementations such as Scheme, Arc, and Clojure, whereas FORTH has largely languished.

I suppose the reasons are not so mysterious. FORTH has a rather terse syntax, and a very dated appearance. That it is still often written in all caps is the first and most obvious archaism. LISP by contrast, while forever suffering from parenthetical overload, seems as clean a syntax as ever. FORTH also holds on to a few arcane approaches, most notably it's handling of strings.

Thankfully its power and simplicity mean it is used widely enough in certain niche venues to keep it from fading away entirely.

In more recent times a few attempts have been made at creating a modern FORTH. [Joy](), [Cat]() and probably the most successful to date [Factor](). I also recently discovered [Kitten](), which shared many of the same intentions as March.

What sets March apart most distinctly from other languages is it's carefully layered design. March can literally be used to program at almost any abstraction level, from low-level Assembly, through a imperative and mutable systems-language level, all the way up to a very high-level pure functional programming level, and ultimately even onward to data-flow for event driven design.

A careful analysis of the field of programming languages available to the modern programmer they fall into ... groups, typically called low-level and high-level. 

The primary distinction between languages surrounds two features.

Programming languages are often categorized by the degree to which they provide access to the underlying hardware. In this regard Forth is certainly the epitome, with C following close behind. In their day, of course, they were considered high-level languages simply because they weren't Assembly, which is the lowest practical. On the other end of the spectrum are what we might call *very-high-level* languages. Ironically a very-high-level language predates either Forth or C (though not quite the age of C's grandfather, Fortran). A very-high-level programming language abstracts away from the hardware. Early implementations of these language ran on computers of limited capability, so some concessions had to be made.  Today languages like Haskell and 



I hope you find March a productive and enjoyable language to code in inverse proportion to difficulty I had creating it.