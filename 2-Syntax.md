## Words

The primary units of March's syntax are *words* and *literals*. Taken together they can be thought of as the *atoms* of the language --everything else is constructed out of them. Words are *definitions* constructedfrom other words and literals which perform calculations and take actions. Words are always written a sequence of case insensitive characters without white space. Literals on the other hand, represent something directly in the source code. For example, a literal might be a number or a string of text. Literal are written as numbers, or other distinguishing syntax, or enclosed by special brackets when white space is allowed.

## Postfix

Like Forth, March uses [postfix notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation), also known as *reverse polish notation*. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical [infix notation](http://en.wikipedia.org/wiki/Infix_notation):

    2 + 5 * 3    -> 30

Notice that the multiplication occurs first. This is because, by default, the `*` operator always takes precedence over `+`. If we really wanted to add `2` and `5` first and get `21`, we'd have to add parenthesis to indicate this desired precedence.

    (2 + 5) * 3  -> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    -> 21

Of course, this does not seem natural to use. And that is the one unfortunate downside to postfix notation. Let's be completely honest here. Our culture and education has exposed us to infix notation on a daily basis. We simply are not accustomed to it. Thus it feels quite awkward **at first**. Though it takes time to acclimate, doing so will pay dividends many times over.

While our language is like Forth in its use of postfix notation, it still differs from Forth on a few significant accounts.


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
