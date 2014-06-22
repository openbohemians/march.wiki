## Words

The primary units of March's syntax are *words* and *data*. If you are familiar with Lisp, these are essentially the same thing as *atoms*. Data are *literals* that represent something directly in the source code. For example, a number or a string of text. Words, on the other hand, are *definitions* that stand-in for other words and perform functions. Words are always a sequence of characters without white space. Where as data can be the same or enclosed by special brackets where white space are allowed. 

## Postfix

Just like Forth. March uses [postfix notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation), also known as *reverse polish notation*. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical [infix notation](http://en.wikipedia.org/wiki/Infix_notation):

    2 + 5 * 3    -> 30

Notice the multiplication occurred first. This is because, by default, the `*` operator always take precedence over `+`. If we really wanted to add `2` and `5` first and get `21`, we'd have to add parenthesis to indicate this desired precedence.

    (2 + 5) * 3  -> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    -> 21

Of course, there is one unfortunate downside to postfix notation. Let's be completely honest here. Our culture and education has exposed us to infix notation on a daily basis. We simply are not accustomed to it. Thus it feels quite awkward at first. Though it takes time to acclimate, doing so will pay dividends many times over.

While our language is like Forth in the use of postfix notation, it differs from Forth's notation on a few significant accounts.


### Indention

March can be indention sensitive. Some words take a trailing lambda argument (a lambda is an anonymous definition), this argument can be satisfied with indented code.

    [ 1 2 3 ] : map
        2 +

Is the same as writing:

    [ 1 2 3 ] ( 2 + ) map

Hmmm... what about using a trailing colon to mean "expect my last argument next and it to be a block upto the semi-colon"?

    [ 1 2 3 ] map:
        2 + ;

    ( int int avg -> quo ) :
        + 0.5 * ;

Conceptually think of the code running downward adjunct to `map` rather then thinking of it as indented code coming after `map`.

### Spacing

(NOTE: Note 100% sure about where the holds and doesn't hold yet).

Another difference is that spacing rules are relaxed for certain constructs. For example, the above can also be written:

    [1 2 3] (2 +) map

The spaces before and after bracket characters, such as `{ }`, `[ ]` and `( )`, are not necessary. We do this because we never want there to be a `((` word in contrast to a `(` word. Code simply becomes too hard to read if such patterns became too common place.

HOWEVER, IT MIGHT NOT NEED TO BE A HARD RULE. A STRONGLY ENCOURAGED CONVENTION MIGHT BE ENOUGH.

### Punctuation Words

Mixed alphanumeric-punctuation words are quite common in Forth. Forth required such difficult to read words for memory efficiency and for its lack of polymorphism. March has no such difficulties so these kinds of words occur much less often. Words like `0=` in Forth have been replaced with more readable words like `zero?`.

At the time of writing there are no hard rules about this, and it may just remain a matter convention. In time we will nail down any restrictions. At the very least trailing punctuation of `?` and `!` will always be allowed.


## Writing Numbers

Numbers are written mainly as one expect. Integers are simply numerals, `1`, `10`, `1000`. To help read large numbers, digits can be separated by `'` without effecting the meaning.

Rational numbers are written either a fractions, `1/2`, `10/1000`, etc. or in decimal point notation: `0.1` `0.01`, `0.625`, &c. Repeating can be designated by type the repeating numerals at least twice and appending a `+`, e.g. `0.33+`.

March also understands complex numbers, in the form of `9+9i` where the `9` is any number.

## Text, Strings and Characters

Text is written between double quotes.

    "HELLO WORLD"

Strings are not the same as Text. Strings are essentially character vectors. They can be written using single quotes.

    'HELLO WORD'

While single characters are the same but with only one code point.

    'H'

Strings are not generally used, unless speed is of paramount importance.
## Code as Data

In March code can be handled as data. To encapsulate code place it between parenthesis.

    (1 2 3)

Whatever is inside the parenthesis will not be immediately evaluated and has no intrinsic meaning until
it some way utilized. For example, a block of code could simply by evaluated.

    (1 2 +) eval  -> 3

Or it might be interpreted as a string.

    (1 2 +) string make  -> '1 2 +'


## Word Definitions

In Forth new words are defined using the `: name ... ;` syntax, e.g.

    : average (n n -- n) + 2 / ;

This is implemented as a simple two-state state machine. When a Forth program is executed it starts out in *interpret* mode. When it comes to a `:` it grabs the next word, in our example `double`, setting up a definition header, and then switches to *compile* mode. In compile mode words aren't executed, instead they are translated into pointers, which point to the code they represent. These pointers added to the definition. The `;` word has a special definition. It is flagged as an immediate mode word. This means it executes even when Forth is in compile mode. So `;` finishes up the housekeeping involved with defining a word.

Technically the compilation (i.e. the pointers) are added to wherever a special `HERE` variable points, and one can change `HERE` and use `[` and `]` words to switch between interpret and compile mode. From the vantage of 1960's one can see how this design is really quite clever, because it allows the whole process to be controlled by Forth itself. Which means `:` can be written in Forth, and anyone can customize the compilation system as (dangerously) desired.

But return in present day, the *first-order functions* have taken there proper place high ... Instead of using a special compile state we want to be able to refer to functions, including anonymous functions, which means blocks of code, as things in themselves. So taking this is into account lets look how aForth function would be translated to March.

Here we have simple function that returns the average of two numbers. While Forth uses a compile mode, March can encapsulate code so that will not be executed immediately, but simply held as thing itself. In other language these are called *blocks*. March uses parentheses for this purpose. So in our translation we can expect there to be a block of `(+ 2 /)` to encapsulate the definition.

Also notice the `(n n -- n)` portion of Forth's definition. It describes what the word needs from the stack and what it will return to the stack. In this case is will remove two items from the stack, presumably numbers by the use of the letter `n`, and return one number back to the stack. In Forth anything in parenthesis is just a comment. So Forth doesn't care about this part of the definition at all. It is just there to help the programmer. In March however, this part of the definition is very important and is called the *type interface* of the function. Indeed it *is* the *type* of the function. So we can also expect the we will have to encapsulate this aspect of the definition in a block as well.

And so without further ado, here is the definition in March:

    avg: (n n -- n) (+ 2 /) ;

Perhaps unsurprisingly there isn't a great deal of difference from the original Forth. The most notable change is the lack of the initial `:`. This is no longer needed, since we no longer have to differentiate between interpretation and compile modes. Another distinction are the braces around the implementation code. These are needed to treat the code as a block. Also notice we still use `--`. This just serves as a marker to tell define where the input arguments end and the output arguments begin. Instead of `--` we can use `->` if we like, which, in this age of functional programming, will probably be the preferred choice.

As you can see we have three blocks, one for the input parameters, one for the output parameters and one for the definition itself. All three of these are passed to a function called `define`. How each block is interpreted is under the discretion of the `define` function. The first two blocks are what we call *stack images*. They are model of what we expect to find on the stack before and after the execution. In our images we use the letter `n`. This is a shorthand notation for `num` or `number` (all three mean the same thing), and it refers to a *type definition*. March uses this type definition to decide if an item on the stack is a match.

This brings us to the last block which defines what the word actually does. The `define` function sees that it is a block and treats it as a `lambda`. Lambda is just another term for anonymous function, that is to say, a function without a name. We could have passed a lambda ourselves like so:

    avg: (n n -- n) (+ 2 /) y define

The the `y` word tells March to create a lambda, as opposed to an non-specific block. (Ideally we could use a real &lambda; sign instead of `y`, but `y` is the closest symbol we have on our *crappy old keyboards*. Notice a `y` is an upside down &lambda;.)

Thanks to blocks and lambdas we can define words in the same fashion as we call any other word. Thus we get all the same control, but with special interpret vs. compile state machine.

We are not quite done here though. March also provides a few other conveniences. First March supports *indented block notation*. This allows a word that takes a block as it's last parameter to get that block from an indented block before the word call, and without the necessity of parentheses. So we can also write:

    avg: (n n -- n) ;
        + 2 /

This is how we typically write word definitions in March programs.