# Words

The primary units of March's syntax are *words* and *literals*. Taken together they can be thought of as the *atoms* of the language --everything else is constructed out of them. Words are *definitions* constructed from other words and literals which perform calculations and take actions. Words are always written as a sequence of case insensitive characters without whitespace. Literals, on the other hand, are direct representations of some thing. For example, a literal might be a number or a bit of text. Literals are distinguished from words  by special syntax patterns (such as numbers) or enclosed by special brackets when white space is allowed.

Mixed alphanumeric-punctuation words are quite common in Forth, e.g. `0=` and `-rot`. Forth needed such difficult words for memory efficiency (it was invented in the 60s) and for its lack of polymorphism. March has no such difficulties so words like these are much less frequent. Words like `0=` have been replaced with more readable words like `zero?`. At this time there are no hard rules about this, and there might never be. It is simply a convention.

# Postfix

Like Forth, March uses [postfix notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation), also known as *reverse polish notation*. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical [infix notation](http://en.wikipedia.org/wiki/Infix_notation):

    2 + 5 * 3    -> 30

Notice that the multiplication occurs first. This is because, by default, the `*` operator always takes precedence over `+`. If we really wanted to add `2` and `5` first and get `21`, we'd have to add parenthesis to indicate this desired precedence.

    (2 + 5) * 3  -> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    -> 21

Of course, this does not seem natural to use. And that is the one unfortunate downside to postfix notation. Let's be completely honest here. Our culture and education has exposed us to infix notation on a daily basis. We simply are not accustomed to it. Thus it feels quite awkward **at first**. Though it takes time to acclimate, doing so will pay dividends many times over.

While our language is like Forth in its use of postfix notation, it still differs from Forth on a few significant accounts.

# Indention

** TODO: we need to carefully consider how this is going to work, if at all. **

March can be indention sensitive. Some words take a trailing lambda argument (a lambda is an anonymous definition), this argument can be satisfied with indented code.

    ( 1 2 3 ) map
        2 +

Is the same as writing:

    ( 1 2 3 ) ( 2 + ) map

Hmmm... what about using a colon to mean "expect this argument on the next line"?

    ( 1 2 3 ) : map
       ( 2 + )

Conceptually think of the code running downward adjunct to `map` rather then thinking of it as indented code coming after `map`.

# Spacing

Another distinction between March and Forth are the rules governing the spacing between words. In Forth words are *always* separated by spaces. In March this rule is relaxed for certain constructs. In particular all brackets can buttress their contents as well as other brackets.

    (1 2 3)    same as  ( 1 2 3 )
    ((1 2 3))  same as  ( ( 1 2 3 ) )
    {[1][2]}   same as  { [ 1 ] [ 2 ] }

The spaces before and after bracket characters, such as `{ }`, `[ ]` and `( )`, are not necessary. And spaces with-in mono-brackets brakets such as `"`, `'` and `\`` are meaningful, so also off limits. This means words made of conjoined brackets cannot be defined. We do this because brackets can be nested, and if words such as `((` could be defined, it could easily be confused with `( (`. Code simply becomes too hard to read if such patterns are allowed. However, some exception may be made (e.g. `"""`) and this doesn't mean other combinations can't be defined. For instance, how about a pair of winky brackets.

    (; 1 2 3 ;)

Another limitation that makes March more readable than Forth, is that alphanumeric words have some limitations on how they can be combined with pronunciation marks. For instance, `on?` is permissible but `on??` is not. The exact rules for this are still being ironed out. **In the end this might not be a hard rule, just a prescribed common practice.**


# Literals 

March has a dozen or so built-in core data types. To express values in these types we define *literal* notations. For example, an integer is expressed as a series of digits. That might seem obvious, but writing `5` sure beats writing `|||||` sticks! And really that's the essential point of literals. They provide a convenient way to represent data. All such representations are composed of some recognizable pattern of characters.

## Numbers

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


## Containers

TODO: Should we use curly brackets instead of parenthesis?

Containers can be thought of as little mini-stacks or sub-stacks. Container are created when the contents are wrapped in parenthesis.

    ( 2 + )

Whatever is inside the parenthesis is not immediately evaluated. Instead the container sits in a kind of limbo state until utilized.

A container can by processed as if it were it's own the stack.

    ( 1 2 + ) eval  --> ( 3 )

TODO: Better term than `eval`?

Note currying is natural to March `( 2 + ) eval  ==> ( 2 + )`.

    ( 1 2 + ) unwrap  --> 3    ?

Containers are very useful structure in March as they allow March to work with higher-order functions.

    ( 1 2 3 ) ( 1 + ) map  --> ( 2 3 4 )

Here we have used a container as a *lambda* to map over another container applying the expression `( 1 + )` onto each element.

Containers also provide the means to build other data types.

    ( 1 2 3 ) list!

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

Hmmm... it just occurred to me that if we have a "smart" analyzer to determine smart types we may not need these compile mode initializers, since the analyzer can see, e.g. `list!` just at would see `insert`. 

March containers ...

Sets are a subtype of collection that limits entries such that they contain no duplicate values. A set is easily made with a closure and the `unique!` word. 

    ( 1 2 3 ) unique!


If you are a mathmatician, you may prefer that sets have a literal notation using curly brackets, `{`...`}` just as they do in mathematics, but the elements are separated by whitespace instead of commas.

    {*}: (*) uniq! ;

    { 1 2 3 4 5 }


