# Words

The primary units of March's syntax are *words*. Some of these words are *references* and others are *literals*. These are the *atoms* of the language -- everything else is constructed out of them. Often we use the term "word" to mean just a specific type of reference word, a *definition*. Definitions are constructs of other words which perform calculations and perform actions. In other languages these are called functions or procedures. Another type of reference word is the *variable*. Literals, on the other hand, are direct representations of a thing. For example, a literal might be a number or a string of letters. Literals are distinguished from other words by special syntax patterns.

In March, words are always written as a sequence of case insensitive characters without whitespace. Hence it is the whitespace that separates one word from another. There is one exception to this (although technically it is possible to define other exceptions) and these are *text strings*. Text strings are enclosed in pairs of quotes or double-quotes, e.g. `"this and that"`.

Mixed alphanumeric-punctuation words are quite common in Forth, e.g. `0=` and `-rot`. Forth needed such difficult words for memory efficiency (it was invented in the 60s) and for its lack of polymorphism. March has no such difficulties, so words like these are much less frequent. Words like `0>` have been replaced with more readable words like `nat?` (short for "natural"). At this time there are no hard rules about this, and there might never be. It is simply a convention. (And of course at the moment it is very much in flux.)

# Postfix

Like Forth, March uses [postfix notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation), also known as *reverse polish notation*. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical [infix notation](http://en.wikipedia.org/wiki/Infix_notation):

    2 + 5 * 3    --> 30

Notice that the multiplication occurs first. This is because, by convention, multiplication takes *precedence* over `+`. If we really wanted to add `2` and `5` first and get `21`, we'd have to add parenthesis to indicate this desired order of operations.

    (2 + 5) * 3  --> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    --> 21

After years of primary education drilling infix notation into our heads, this seems very unnatural at first. And that is the most unfortunate downside to postfix notation. Let's be completely honest here. Our culture and education has exposed us to infix notation on a daily basis. We simply are not accustomed to it. Thus it feels quite awkward **at first**. Though it takes time to acclimate, doing so will pay dividends many times over. If you have no experience with RPN, you are just going to have to trust us on this for the moment.

While March and Forth are congruent in their use of postfix notation, their syntax still differs on a few significant accounts.

One important distinction between March and Forth are the syntax rules governing the spacing between words. Forth words are *always* separated by spaces. In March this rule is relaxed for *brackets*. In particular all brackets can buttress their contents as well as other brackets.

    (1 2 3)    same as  ( 1 2 3 )
    ((1 2 3))  same as  ( ( 1 2 3 ) )
    {[1][2]}   same as  { [ 1 ] [ 2 ] }

The spaces within bracket pairs, such as `{ }`, `[ ]` and `( )`, are not necessary. And spaces within mono-brackets brackets such as `"`, `'` and `\`` are meaningful, so also off limits. This means words made of conjoined brackets cannot be defined. We do this because brackets can be nested, and if words such as `((` could be defined, it could easily be confused with `( (`. Code simply becomes too hard to read if such patterns are allowed. However, some exception may be made (e.g. `"""`) and this doesn't mean other combinations can't be defined. For instance, how about a pair of winky brackets.

    (; 1 2 3 ;)

Another limitation that makes March more readable than Forth, is that alphanumeric words have some limitations on how they can be combined with pronunciation marks. For instance, `on?` is permissible but `on??` is not. The exact rules for this are still being ironed out. 

**Note: In the end these might not be a hard rules, just prescribed common practice.**

## Literals 

March has a dozen or so built-in core data types. To express values in these types we define *literal* notations. For example, an integer is expressed as a series of digits. That might seem obvious, but writing `5` sure beats writing `|||||` sticks! And really that's the essential point of literals. They provide a convenient way to represent *data*. All such representations are composed of some recognizable pattern of characters.

### Numbers

Numbers are written mainly as one would expect. 

Integers are simply numerals, `1`, `10`, `1000`. To help read large numbers, digits can be separated by `'` without effecting the meaning. Negative numbers are prefixed with a minus sign, `-5`, and positive numbers can optionally be prefixed with a plus sign, `+5`.

Rational numbers are written either as fractions, `1/2`, `10/1000`, etc. or in decimal point notation: `0.1` `0.01`, `0.625`, &c. Repeating decimals can be designated by retyping the repeating numerals at least twice and appending an `_` at the end, e.g. `0.33_`.

Floating point number are similar but use an `e+` or `e-` instead of a decimal point, e.g. `1e-5` is equivalent to `0.00001`. Floating point literals can not have a fractional ?head?. `1.5e-5` is not recognize. Instead we have to write `15e-6`. (Perhaps in the future we can change this.) 

March also understands complex numbers, in the form of `9+9i` where `9` is any type of number.

### Text, Strings and Characters

Text is written between double quotes.

    "HELLO WORLD"

Strings are not the same as Text. Strings are essentially character vectors. They can be written using single quotes.

    'HELLO WORD'

While single characters are the same but with only one code point.

    'H'

Strings are not generally used, unless speed is of paramount importance.


### Containers

TODO: Should we use curly brackets instead of parenthesis?

Containers can be thought of as miniature stacks, or substacks. Container are created when the contents are wrapped in parenthesis.

    ( 2 + )

Whatever is inside the parenthesis is not immediately evaluated. Instead the container sits in a kind of limbo state until utilized. IN Forth lingo these are called *quotations*, a term borrowed from Lisp.

A container can by processed as if it were it's own the stack.

    ( 1 2 + ) eval  --> ( 3 )

TODO: Better term than `eval`?

Note currying is natural to March `( 2 + ) eval  ==> ( 2 + )`.

    ( 1 2 + ) unwrap  --> 3    ?

Containers are very useful structure in March as they allow March to work with higher-order functions.

    ( 1 2 3 ) ( 1 + ) map  --> ( 2 3 4 )

Here we have used a container as a *lambda* to map over another container applying the expression `( 1 + )` onto each element.

Containers also provide the means to construct other sequential data types.

    ( 1 2 3 ) list make

In this example we have created a linked-list using a container and the `list!` constructor word.

It's important to recognize that containers are stacks in the same vein as the main stack. When utilized they are evaluated in the same manner.

    ( 1 2 + ) list!  --> ( 3 ) list!

Under the hood an *evaluated container* is essentially a data structure known as a *tuple*. This stands to reason since the main stack itself is essentially a large tuple.

    1 2 3 () cons  --> 1 2 ( 3 )

    1 2 3 () 3 cons  --> ( 1 2 3 )

    1 2 3 () ( cons ) 3 times  --> ( 1 2 3 )

Containers are a *smart collection* type. March will optimize the concrete data structure based on usage. For example, if all the contents of a container are the same type, it will use an array, called a matrix in March, but if they differ then the data structure is a *tuple*. The difference is that an array keeps all the data in a single memory block, where as a tuple just keeps pointers.

(Implementation Note: Using arrays instead of tuples is purely a speed optimization and is not strictly necessary. Remembering the *premature optimization* adage implement tuples first, and worry about arrays later.)

Further, if certain operations are applied to a container, such as `insert`, then the container is converted to a *tree* (likely a T*-tree, to be specific). This gives the container the most flexibility with the least penalty to overall performance. Search trees are able to do all forms of collection manipulation in reasonable *logarithmic* times, without any limitations on their functionality. For this reason that make the ideal fallback type.

This unique feature of March, to be able to analyze usage at compile time and determine the optimal concrete data structure..... Of course the programmer can still retain complete control by declaring type upfront. The mechanism is the same for initializing custom types and standard library types. For example we can make a linked-list.

    list( 1 2 3 )

The notation `list(` may seem odd at first, since March uses a polish notation, but it is because it is a *compiler command*. It actually put the system in a different mode until the `)` is reached. we could us a conversion word instead.

    ( 1 2 3 ) list!

But this is less efficient because it would require the system to first create a tuple and then convert it into a linked-list. It would also happen solely at runtime and never at compile time (although that might not matter much if you are running the program with the interrupter).

Hmmm... it just occurred to me that if we have a "smart" analyzer to determine smart types we may not need these compile mode initializers, since the analyzer can see, e.g. `list!` just as it would see `insert`. 

March containers ...

Sets are a subtype of collection that limits entries such that they contain no duplicate values. A set is easily made with a closure and the `unique!` word. 

    ( 1 2 3 ) unique!


If you are a mathmatician, you may prefer that sets have a literal notation using curly brackets, `{`...`}` just as they do in mathematics, but the elements are separated by whitespace instead of commas.

    {*}: (*) uniq! ;

    { 1 2 3 4 5 }


## Blocks 

Some words take a lambda argument (a lambda is an anonymous definition), this argument can be satisfied with a quotation.

    ( 1 2 3 ) ( 2 + ) map

But to improve readability it can also be satisfied with a trailing block.

    ( 1 2 3 ) do map
        2 + 
    end



